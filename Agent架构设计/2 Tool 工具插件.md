```
tools/
├── tool.rs               # 工具接口、工具定义、工具执行结果等定义
├── mcp.rs                # MCP工具定义
├── registry.rs           # 工具表定义
├── filesystem.rs         # 具体工具定义
```
##### 2.1 工具定义
```rust
// 工具definition，用于在请求时传递给大模型工具的定义
pub struct ToolDefinition {
    name: String,
    description: String,
    parameters: Value
}
// 工具执行参数
pub struct ToolCall {
    call_id: String,
    name: String,
    arguments: String,
}
// 工具执行结果
#[derive(Deserialize, Serialize)]
pub struct ToolResult {
    success: bool,
    message: Option<String>,
    data: json_serde::Value,
}
// 工具执行错误
pub enum ToolError {}
// 传递给大模型的工具执行信息
pub struct ToolOutput {
    pub call_id: String,
    pub result: ToolResult,
}
// 工具核心定义
pub trait Tool: Send + Sync {
    fn definition(&self) -> ToolDefinition;
    async execute(&self, args_json: &str) -> Result<ToolResult, ToolError>;
}
```
##### 2.2 工具注册表
工具定义的获取和工具执行都交给注册表来提供
```rust
pub struct ToolRegistry {
    tools: BTreeMap<String, Arc<dyn Tool>>,
}
impl ToolRegistry {
    fn get(&self, name: &str) -> Option<&dyn Tool>
    fn register(&mut self, tool: impl Tool + 'static) -> Result<(), ToolError>
    fn definitions(&self) -> Vec<ToolDefinition>
    fn execute(&self, call: ToolCall) -> ToolOutput
}
```
##### 2.3 具体工具定义
```rust
pub struct Calculator;
#[derive(Debug, JsonSchema, Deserialize, Serialize)]
pub struct CalculatorArgs {}
impl Tool for Calculator {
    fn definition(&self) -> ToolDefinition
    async fn execute(
        &self, 
        arguments: serde_json::Value
    ) -> Result<ToolResult, ToolError>
}
```