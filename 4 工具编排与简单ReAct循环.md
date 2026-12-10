#### Responses API 的默认工具选项
OpenAI 的 Responses API **默认不启用任何工具**。你需要在 `tools` 数组中声明本次请求可用的工具。`tool_choice: "auto"` 让模型自行决定是否调用，`"required"` 要求至少调用一次，`"none"` 禁止调用。`Responses API` 默认支持的工具包括这些，有些工具由大模型服务提供并消耗额外额度，有些需要 agent 提供运行环境。

| `tools[].type`        | 用途                             |
| --------------------- | ------------------------------ |
| `web_search`          | 联网搜索，回答可附网页引用                  |
| `file_search`         | 检索上传到 OpenAI 向量库的文件            |
| `code_interpreter`    | 在托管容器中运行 Python，分析数据、生成图表或处理文件 |
| `image_generation`    | 生成或编辑图片                        |
| `mcp`                 | 连接远程 MCP 服务或受支持的连接器            |
| `function` / `custom` | 让模型请求调用你的应用代码，由应用执行并回传结果       |
| `computer`            | 请求截图、点击和键盘操作，由应用提供执行环境         |
| `shell`               | 在托管容器或应用提供的本地环境运行命令            |
| `apply_patch`         | 生成结构化文件补丁，由应用负责应用              |
| `tool_search`         | 按需加载相关工具定义                     |
开启联网搜索示例：
```typescript
const response = await client.responses.create({ 
    model, 
    input: "查询今天北京的天气情况", 
    tools: [ 
        { type: "web_search" }, // 添加此工具开启联网搜索 
        { type: "web_extractor" }, // 配合网页抓取提升信息准确度 
        { type: "code_interpreter" } // 配合代码解释器处理数据类问题 
    ]
});
```
```rust
use async_openao::types::responses::Tool;
let request = CreateResponseArgs::default()
    .input("查询今天北京的天气情况")
    .model(model)
    .stream(false)
    .tools(vec![Tool::WebSearch(Default::default())]) //使用默认联网搜索工具选项
    .build()
    .context("Failed to build the model request")?;
let response = client.responses().create(request).await?;
```
#### 工具设计五个原则
- **精准描述工具**
- **一个工具只负责一个功能**
- **让代码代替模型记住上下文**，将一部分适当的数据放在代码中耦合而不是让大模型决定
- 控制工具数量在20个左右
- 减少工具的参数数量和复杂程度
#### ReAct 执行
**ReAct** 是 **Reasoning（推理）** + **Acting（行动）** 。让大模型在**思考** - **工具调用** - **观察**之间进行交替迭代，最终生成可靠结果的行为范式。Agent Loop 是这一范式的典型实现。
#### 工具注册表
大模型往往需要多个工具协同工作。需要维护一个“工具名 → 工具定义与执行函数”的映射表。这样就不需要再一个个从输出项中获取函数再执行。
设定任务：将一个中文文本文件读取并翻译为英文文本再写回，需要两个工具函数：读取文本和写入文本。
```typescript
import { readFile, writeFile, access, stat, constants } from "node:fs/promises";
// 将zod schema转为definition
import { zodResponsesFunction } from "openai/helpers/zod";

type LocalTool = {
    definition: FunctionTool;
    execute: (rawArgs: string) => Promise<string>;
};
type ToolResult = {
    success: true;
    data: unkonw;
} | {
    success: false;
    error: string;
}
const ReadArgs = z.object({ path: z.string() }).strict();
const WriteArgs = z.object({
    path: z.string(),
    content: z.string()
}).strict();
async function checkPath(path: string): Promise<boolean> {
    try {
        await access(path, constants.F_OK);
        return stats(filePath).isFile();
    } catch(e) {
        return false;
    }
}
async function readText(rawArgs: string) -> ToolResult {
    let read = ReadArgs.parse(JSON.parse(rawArgs));
    let text = await readFile(read.path, 'utf-8');
    if (!await checkPath(read.path)) {
        return {
            success: false,
            error: "The file path not exist"
        }
    }
    return {
        success: true,
        data: {
            path: write.path,
            content: text
        }
    }
}
async function writeText(rawArgs: string): Promise<void> {
    let write = WriteArgs.parse(JSON.parse(rawArgs));
    if (!await checkPath(write.path)) {
        return {
            success: false,
            error: "The file path not exist"
        }
    }
    await writeFile(write.path, write.content, 'utf-8');
    return {
        success: true,
        data: {
            path: write.path,
            content: write.content
        }
    }
}
const registry: Record<string, LocalTool> = {
    read_text: {
        name: "read_text";
        definition: zodResponsesFunction({
            name: "read_text",
            description: "read text file to text by path",
            parameters: ReadArgs,
        }),
        execute:readText
    },
    write_text: {
        name: "write_text";
        definition: zodResponsesFunction({
            name: "write_text",
            description: "Write text to text file by path",
            parameters: WriteArgs,
        }),
        execute: writeText
    }
}
```
```rust
#[derive(Deserialize, Serialize)]
pub struct ToolResult {
    pub success: bool,
    pub message: Option<String>,
    pub data: Value
}
#[async_trait::async_trait]
pub trait ResponsesTool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters(&self) -> Value;
    async fn execute(&self, args_json: &str) -> anyhow::Result<ToolResult>;
    fn definition(&self) -> anyhow::Result<Tool> {
        let function = Tool::Function(
            FunctionToolArgs::default()
                .name(self.name())
                .description(self.description())
                .parameters(self.parameters())
                .build()
                .map_err(|e| {
                    anyhow::anyhow!("Failed to build tool definition for {}, {}", self.name(), e)
                })?
        );
        Ok(function)
    }
}
pub struct TextReaderTool;
#[derive(Debug, JsonSchema, Deserialize, Serialize)]
pub struct TextReaderArgs {
    path: String,
}
#[async_trait::async_trait]
impl ResponsesTool for TextReaderTool {
    fn name(&self) -> &str {
        "text_reader"
    }
    fn description(&self) ->  &str {
        "Read text file to text by path"
    }
    fn parameters(&self) -> serde_json::Value {
        serde_json::to_value(schema_for!(TextReaderArgs))
            .expect("Failed to serialize TextReaderArgs schema")
    }
    async fn execute(&self, args_json: &str) 
        -> anyhow::Result<ToolResult> {
        let args: TextReaderArgs = serde_json::from_str(args_json)?;
        let path = PathBuf::from(args.path);
        let mut file = File::open(&path).await?;
        let mut text: String = String::new();
        file.read_to_string(&mut text).await?;
        let result = serde_json::json!({
            "path": path.to_string_lossy().into_owned(),
            "context": text
        });
        Ok(ToolResult { success: true, message: None, data: result })
    }
}

pub struct TextWriterTool;
#[derive(Debug, JsonSchema, Deserialize, Serialize)]
pub struct TextWriterArgs {
    path: String,
    content: String
}
#[async_trait::async_trait]
impl ResponsesTool for TextWriterTool {
    fn name(&self) -> &str {
        "text_writer"
    }
    fn description(&self) ->  &str {
        "Write text to a file, replacing any existing content"
    }
    fn parameters(&self) -> serde_json::Value {
        serde_json::to_value(schema_for!(TextWriterArgs))
            .expect("Failed to serialize TextWriteArgs schema")
    }
    async fn execute(&self, args_json: &str) 
        -> anyhow::Result<ToolResult> {
        let args: TextWriterArgs = serde_json::from_str(args_json)?;
        let path = PathBuf::from(args.path);
        let text = args.content;
        tokio::fs::write(&path, &text).await?;
        let result = serde_json::json!({
            "path": path.to_string_lossy().into_owned(),
            "context": text
        });
        Ok(ToolResult { success: true, message: None, data: result })
    }
}
pub type ToolBox = HashMap<String, Box<dyn tool::ResponsesTool>>;
pub fn bulitin_tools_registry() -> ToolBox {
    let tools: Vec<Box<dyn tool::ResponsesTool>> = vec![
        Box::new(Calculator),
        Box::new(TextReaderTool),
        Box::new(TextWriterTool)
    ];
    tools.into_iter()
        .map(|t| (t.name().to_string(), t))
        .collect()
}
```
#### 简单 Agent Loop
给 agent 设定三个原则：先读后改；每次最多调用一个工具（`parallel_tool_call: false`）；限制最大循环次数。
```typescript
async function runAgent(prompt: string, client) -> Promise<string>  {
    const session: ResponseInputItem[] = [
        { role: "user", content: prompt },
    ];
    const tools = [];
    for (const [key, value] of Object.entries(registry)) {
        tools.push(value.definition)
    }
    const maxSteps = 8;
    for (let step = 0; step < maxSteps; step++) {
        const response = await client.response.create({
            model,
            input: session,
            tools,
            tool_choice: tools.length > 0 : "auto", "none",
            parallel_tool_calls: false,
            store: false,
        })
        session.push(...response.output);
        const calls = response.output.filter(
            item => item.type === "function_call",
        );
        // 没有工具调用，结束循环
        if (calls.length === 0) {
            return response.output_text;
        }
        for (const call of calls) {
            const call_tool = tools.find(
                tool => tool.name === call.name,
            );
            const result = call_tool?call_tool.execute(call):"No tools matched";
            history.push({
                type: "function_call_output",
                call_id: call.call_id,
                output: JSON.stringify(result)
            });
        }
    }
    // 循环达到最大次数
    return `Model still requested tool calls after ${maxSteps} response rounds`;
}
```
```rust
pub async fn run_agent(
    client: &Client<OpenAIConfig>,
    config: &ApiConfig,
    model: &str,
    message: &str,
) -> Result<Response> {
    let text = message.trim();
    ensure!(!text.is_empty(), "Message must not be empty.");
    let mut input: Vec<InputItem> = vec![
        EasyInputMessage {
            role: Role::User,
            content: text.into(),
            ..Default::default()
        }
        .into(),
    ];
    let registry = bulitin_tools_registry();
    let tools: Vec<Tool> = registry.values().filter_map(|t| match t.definition() {
        Ok(def) => Some(def),
        Err(e) => {
            tracing::warn!("skip tool {}: {e}", t.name());
            None
        }
    }).collect();
    let mut request = config
        .response_request(model, input.clone())?
        .include(vec![IncludeEnum::ReasoningEncryptedContent])
        .stream(false)
        .tools(tools)
        .build()
        .context("Failed to build the model request.")?;
    let max_steps = 8;
    for step in 1..=max_steps {
        let response = create_response(client, request.clone()).await?;
        ensure_completed(&response)?;
        let calls: Vec<&FunctionToolCall> = response
            .output
            .iter()
            .filter_map(|item| match item {
                OutputItem::FunctionCall(call) => Some(call),
                _ => None,
            })
            .collect();
        if calls.is_empty() { return Ok(response); }
        if step == max_steps { break; }
        input.extend(response.output.iter().cloned().map(InputItem::from));
        for call in calls {
            let tool_call = registry
                .get::<String>(&call.name);
            let args_raw = &call.arguments;
            let output: String = match tool_call {
                Some(tool) => {
                    let call_res = tool.execute(&args_raw).await;
                    match call_res {
                        Ok(res) => serde_json::to_string(&res)
                            .unwrap_or("call output serialize falied".to_string()),
                        Err(e) => e.to_string()
                    }
                },
                None => {
                    let msg = format!("tool execute error: {}", call.name);
                    msg
                }
            };
            input.push(
                Item::FunctionCallOutput(FunctionCallOutputItemParam {
                    call_id: Some((&call.call_id).to_string()),
                    output: output.into(),
                    id: None,
                    status: None,
                    name: None,
                    namespace: None,
                    caller: None,
                }).into(),
            );
        }
        request.input = input.clone().into();
    }
    Err(anyhow!(
        "Model still requested tool calls after {max_steps} response rounds."
    ))
}
```


