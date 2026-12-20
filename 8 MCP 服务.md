MCP是大模型和各种系统之间的通用适配器。MCP包含3个角色：Host、Client、Server。
**Host** 相当于 Agent ，负责决定调用哪个工具。
**Client** 是 Host 与 Server之间的桥梁。每个 Client 对应一个 Server。Client 向 Server 请求工具定义，并传达 Host 下发的工具执行请求。通常 Client 和 Host 都在本地 Agent 进程中工作。
**Server** 是工具真正的执行方，负责向 Client 传达工具定义，并执行工具调用。
MCP 和普通 Tools 的区别在于：Tools 通常在 Agent 内部定义，本地执行，工具定义占用上下文。MCP 的运行独立于 Agent 之外，可以在使用时再动态获取工具定义，并且包含了一整套**Tools（工具，例如数据库查询）+ Resources（资源，配置文件/元数据）+ Prompts（提示词模板）**，还能在内存中维护会话状态。
Client 和 Server 之间由两种通信传输方式：
- `stdio` Client 和 Server 之间通过标准 IO 通信，没有网络开销，只适合于普通工具。
- `HTTP / WebSocket` Server位于远程服务器，多个 Client 可以共享一个 Server。
- `Streamable HTTP` 推荐的远程 MCP 服务方式。
#### 1 `rmcp` 开发 Rust MCP 服务
在 Rust 中开发 Http 的 MCP 服务，推荐使用官方 Rust SDK **`rmcp` + `axum` + `tokio`**。
##### 1.1 工具定义和工具参数定义
 `#[tool]` 宏用于将一个 Rust 方法声明为 MCP 工具。`Parameters<T>` 是 rmcp 提供的工具参数提取器，可以类比 `Axum::Json`等提取器。`Json<T>` 可以返回结构化数据，还可以让 SDK 根据返回类型生成输出 Schema。
```rust
use rmcp::{
    tool,
    handler::server::wrapper::Json;
    ErrorData as McpError;
}
use serde::{Deserialize, Serialize};
use schemars::JsonSchema;

#[derive(Deserialize, JsonSchema)]
struct GetUserParams {
    id: u64,
}
#[derive(Serialize, JsonSchema)]
struct User {
    id: u64,
    name: String,
    age: u32,
}
#[tool(description = "根据用户ID查询用户信息")]
async fn get_user(
    &self,
    Parameters(params): Parameters<GetUserParams>
) -> Json<User> {
    Json(User {
        id: params.id,
        name: "张三".to_string(),
        age: 25,
    })
}
```
`Parameters<T>` 要求 T  派生`JsonSchema` 以及 `Deserialize`。`Json<T>`要求 T 派生`JsonSchema` 以及 `Serialize`。rmcp 会自动生成工具定义的 schema。
如果需要更精细地控制返回内容，可以使用 `CallToolResult`。
```rust
use rmcp::model::{
    CallToolResult,
    Content,
};
#[tool(description = "获取服务运行信息")]
async fn get_info(&self) -> CallToolResult {
    CallToolResult::success(vec![
        Content::text("服务名称：User Service"),
        Content::text("运行状态：正常"),
    ])
}
```
一个 MCP 工具结果可以包含多个 Content，内容也不局限于文本，还可以包含图片、音频、资源等。
rmcp 提供了错误类型 `rmcp::ErrorData`用于处理协议错误。还提供了`CallToolResult::error()`用于处理工具执行错误。
##### 1.2 生成工具路由
`[tool_router]` 宏用于收集 `impl` 中所有被 `#[tool]` 标记的方法，并生成工具路由器。
```rust
// 定义 MCP Server
#[derive(Clone)]
struct MyMcpServer;
#[derive(Serialize, JsonSchema)]
struct User {
    id: u64,
    name: String,
    age: u32,
}
// 注册工具路由
#[tool_router]
impl MyMcpServer {
    #[tool(description = "查询用户总数")]
    async fn get_user(
        &self,
        params: &GetUserParams
    ) -> Result<String, McpError> {
        Json(User {
            id: params.id,
            name: "张三".to_string(),
            age: 25,
        })
    }   
}
```
##### 1.3 MCP 请求处理器
`#[tool_handler]` 和 `ServerHandler` 负责处理 MCP 协议的请求，并调用实际工具方法。
```rust
#[tool_handler]
impl ServerHandler for MyMcpServer {}
```
通常简化成
```rust
#[tool_router(server_handler)]
impl MyMcpServer {
    #[tool(description = "测试工具")]
    async fn hello(&self) -> String {
        "Hello MCP".to_string()
    }
}
```
##### 1.4 Http Service
mcp 提供的一个实现了 `tower::Service` Trait 的 HTTP Service。
```rust
let mcp_service = StreamableHttpService::new(
    || Ok(MyMcpServer),
    LocalSessionManager::default().into(),
    StreamableHttpServerConfig::default(),
);
let app = axum::Router::new()
        .nest_service("/mcp", mcp_service);
let listener = tokio::net::TcpListener::bind(
        "127.0.0.1:8000"
    ).await?;
axum::serve(listener, app).await?;
```
`session_manager` 是 MCP 会话管理器，`server_config` 是 HTTP 传输层配置。
##### 1.4 MCP 服务状态管理
MCP 工具通常需要访问 PostgreSQL、Redis、HTTP Client 等公共对象。可以直接在 MCP Server 结构体中保存这些对象，而不是通过全局变量访问。
```rust
#[derive(Clone)]
struct MyMcpServer {
    db: sqlx::PgPool,
    redis: redis::aio::ConnectionManager,
    http_client: reqwest::Client,
}
```
数据库连接池、Redis ConnectionManager、Reqwest Client 都可以通过 Clone 共享其底层资源，不需要额外包裹一层 `Arc<Mutex<T>>`。
##### 1.5 MCP 会话状态管理

#### 2 Agent MCP Client
在 Claude Code、Codex 等 Agent 应用中，会有类似的配置文件：
```
{
    "mcpServers": {
        "database": {
            "type": "http",
            "url": "https://db.example.com/mcp",
            "headers": {
                "Authorization": "Bearer TOKEN_PLACEHOLDER"
            }
        },
    }
}
```
需要在 Agent 程序内定义一个初始化配置读取器，每次进入 Agent 时动态加载所有 MCP 的配置信息。
##### 2.1 Responses API 直接配置 MCP
```typescript
const response = await client.responses.create({
    model,
    input,
    tools: [
        {
            type: "mcp",
            server_label: "user_service",
            server_url: "https://example.com/mcp",
            require_approval: "never"
        }
    ]
});
```
```rust
use async_openai::{
    Client,
    types::{
        mcp::{MCPTool,MCPToolApprovalSetting,},
        responses::{CreateResponseArgs,Tool,},
    },
};
let mcp = MCPTool {
    server_label: "openai_docs".into(),
    server_url: Some("https://developers.openai.com/mcp".into()),
    server_description: Some("查询 OpenAI 开发文档".into()),
    require_approval: Some(MCPToolApprovalSetting::Never.into()),
    ..Default::default()
};

CreateResponseArgs::default()
    .model(model)
    .input("查询 Responses API 如何进行流式输出")
    .tools(vec![
        Tool::Mcp(mcp),
    ])
    .build()?;
```
这种方式中，由模型服务商托管 MCP Client，完成连接 MCP Server，获取工具列表（`tools/list`），调用工具和提交执行结果。因此不能执行本地 MCP Server。
配置 MCP 后，Responses API 会出现一些新的输出项：`mcp_list_tools`、`mcp_call`等。
##### 2.2 本地运行 MCP Client
支持本地 MCP Server 以及在 Agent Loop中控制执行流程，就需要在 Agent 内部运行 MCP Client，从 Client 获取 Tools 列表，并将 MCP Tools 转换为模型能够识别的 Function Calling Tool。此时模型输出项是普通的 Function Calling，也需要本地 Client 处理执行。
```typescript
import {
    Client,
    StreamableHTTPClientTransport
} from "@modelcontextprotocol/client";

const mcp = new Client({
    name: "my-agent",
    version: "1.0.0"
});
await mcp.connect(
    new StreamableHTTPClientTransport(
        new URL("http://127.0.0.1:8000/mcp")
    )
);
// 发现工具列表
const { tools } = await mcp.listTools();
// 将 MCP Tools 转换为 Function Calling Tools
const functionTools = tools.map(tool => ({
    type: "function" as const,
    name: tool.name,
    description: tool.description ?? "",
    parameters: tool.inputSchema,
    strict: false
}));
const response = await client.responses.create({
    model,
    input,
    tools: functionTools
});
//调用 MCP Server
const mcp_calls = first.output.filter(
    (item) => 
        item.type === "function_call" && tools.any(tool => tool.name == item.name) 
);
const outputs: OpenAI.Responses.ResponseInput = [];
for (call in mcp_calls) {
    const result = await mcp.callTool({
        name: call.name,
        arguments: JSON.parse(call.arguments)
    });
    outputs.push({
        type: "function_call_output",
        call_id: call.call_id,
        output: JSON.stringify(result)
    });
}
```
```rust
use rmcp::{
    ClientLifecycleMode,
    ClientServiceExt,
    model::{
        ClientCapabilities, ClientConfig, Implementation, ProtocolVersion,
        Tool,
    },
    transport::StreamableHttpClientTransport,
};
use async_openai::types::responses::{
    Tool as OpenAITool,
    FunctionTool,
};
let transport = StreamableHttpClientTransport::from_uri(
        "http://127.0.0.1:8000/mcp"
    );
let config = ClientConfig::new(
        ClientCapabilities::default(),
        Implementation::new("my-agent", "1.0.0"),
    );
let client = config
    .serve_with_lifecycle(
        transport,
        ClientLifecycleMode::Auto {
            preferred_versions: vec![
                ProtocolVersion::V_2026_07_28,
            ],
            legacy_version: Some(
                ProtocolVersion::V_2025_11_25
            ),
        },
    )
    .await?;
// 发现工具列表
let tools: Vec<Tool> = client.list_all_tools().await?;
// 定义转换
fn mcp_tool_to_function(
    server_name: &str,
    tool: &McpTool,
) -> OpenAITool {
    OpenAITool::Function(FunctionTool {
        // 对字段进行对齐即可，省略
    }
}
let function_tools: Vec<Value> = tools
    .iter()
    .map(|tool| {
        mcp_tool_to_function("calculator", tool)
    })
    .collect();
let request = CreateResponseArgs::default()
    .model(model)
    .input(input)
    .tools(function_tools)
    .build()?;
//调用 MCP Server
let result = client
    .call_tool(
        CallToolRequestParams::new("add")
            .with_arguments(
                args.as_object().unwrap().clone()
            )
    )
    .await?;
```