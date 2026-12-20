Agent 模块是整个架构的执行核心。
```
agent/
├── types.rs               # 公共数据结构
├── model.rs               # 模型抽象接口
├── responses.rs           # Responses API 具体实现
├── runtime.rs             # Agent 运行时
├── agent_loop.rs          # Agent 核心循环
├── event.rs               # 事件通知系统
ui/
├── agent_run.rs           # 应用层调用接口
```
整个 Agent 由下到上可以分为模型层-Agent执行层-应用层三个大模块。
模型层负责定义底层执行接口和具体实现，包括`type`、`model`。
Agent执行层根据底层执行接口构造 Agent Loop和Agent Runtime执行函数。
应用层负责面向用户，给用户提供执行入口来调用执行函数。
##### 1.1 常用数据类型定义
`types` 中定义模型调用请求、Agent 执行配置（工具调用限制、时间限制等）、执行返回结果的基本类型：
```rust
// 用户请求
struct AgentRequest {
    pub model: String,
    pub message: String,
}
// agent loop配置
struct AgentConfig {
    pub max_rounds: usize,
    pub max_tool_calls: usize,
}
// 用户请求最终结果
struct AgentResult {
    pub run_id: Uuid,
    pub answer: String,
    pub rounds: usize,
    pub tool_calls: usize,
    pub elapsed: Duration,
}
```
`error` 中定义了常见的模型错误：
```rust
enum AgentError {}
```
##### 1.2 Model 层 - 模型抽象层
模型抽象层是整个架构的核心，定义了两个核心接口和一个核心类型：
- `AgentModel` 模型请求适配器的接口，需要为不同类型的API进行具体实现，例如`Claude API`、`Openai Chat Completions API`、`Responses Api`等。`AgentModel.start`方法不会发送 HTTP 请求，而是创建了一个模型交互器 `ModelRun`。
- `ModelRun` 一个会话中的模型交互器接口。负责真正的 HTTP 请求（`next`调用），以及对话历史和工具等状态的管理。
- `ModelTurn` 模型单轮调用的结果（`AgentResult`是整个任务的结果）
```rust
pub trait AgentModel: Send + Sync {
    fn start(
        &self,
        request: &AgentRequest,
        tools: &ToolRegistry,
    ) -> Result<Box<dyn ModelRun>, AgentError>;
}
// 模型交互器
pub trait ModelRun: Send {
    // outputs参数是每一轮的工具调用结果
    async fn next(
        &mut self, 
        outputs: Vec<ToolOutput>
    ) -> Result<ModelTurn, AgentError>;
}
// 模型单轮调用(next)的结果，可能是文字，可能是工具调用的数组
struct ModelTurn {
    text: Option<String>,
    tool_calls: Vec<ToolCall>,
}
```
`response`中是对 Model 抽象层的实现：
```rust
// 适用于Responses API的适配器
struct ResponsesAdapter {
    client: Client<OpenAIConfig>,
    config: ApiConfig,
}
impl AgentModel for ResponseAdapter {
    fn start( 
        &self, 
        request: &AgentRequest, 
        tools: &[ToolDefinition]
    ) -> Result<Box<dyn ModelRun>, AgentError>
}
// 模型交互器，存储了一个会话中的所有状态，再AgentModel.start中初始化并创建初始history，后面每次next再传入模型输出项
struct ResponsesRun {
    adapter: ResponsesAdapter,
    model: String,
    tools: Vec<Tool>,
    history: Vec<InputItem>,
}
impl ModelRun for ResponsesRun {
    async fn next(
        &mut self, 
        outputs: Vec<ToolOutput>
    ) -> Result<ModelTurn, AgentError>
}
```
##### 1.3 events 事件层
`events` 负责定义 agent 执行中的各种事件和事件追踪器。我们通常不选择让执行函数直接返回一个流，而是用追踪器追踪流中的事件进行收集。
```rust
pub enum AgentEvent {
    RunStarted,
    RoundStarted,
    ToolCallStarted,
    ToolCallFinished,
    RunCompleted,
    RunFailed,
    RunCancelled,
}
// 事件追踪器接口
pub trait AgentEventSink: Send + Sync {
    fn emit(&self, event: AgentEvent);
}
```
##### 1.4 runtime 控制层
`runtime` 是整个 Agent 对外提供的统一运行入口。管理一次任务的生命周期。
```rust
pub struct AgentRuntime {
    model: Arc<dyn AgentModel>,
    tools: ToolRegistry,
    config: AgentConfig,
}
impl AgentRuntime {
    fn new(model: Arc<dyn AgentModel>, tools: ToolRegistry, config: AgentConfig)
        -> Self
    async fn run(
        &self, 
        request: AgentRequest,
        cancellation: CancellationToken,
        events: &dyn AgentEventSink
    ) -> Result<AgentResult, AgentError> {
        let result = tokio::select! {
            biased;
             _ = cancellation.cancelled() => Err(AgentError::Cancelled),
            result = agent_loop::run(
                self, 
                request, 
                run_id, 
                &cancellation, 
                events
            ) => result,
        };
        Ok(result)
    }
}
```
##### 1.5 agent_loop执行层
负责 agent loop的具体执行。不需要对外暴露
```rust
pub(super) async fn run(
    runtime: &AgentRuntime,
    request: AgentRequest,
    run_id: Uuid,
    cancellation: &CancellationToken,
    events: &dyn AgentEventSink,
) -> Result<AgentResult, AgentError>
```