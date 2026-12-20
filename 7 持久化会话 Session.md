Agent 通常需要在会话时维护存储这些内容：
- **Session History（会话记录）**：用户与 Agent 之间发生过的完整交互记录。
- **Context（上下文）**：本次请求实际发送给大模型的数据。
- **Memory（记忆）**：可以跨会话使用的长期信息。
本章使用 **SQL 数据库实现本地会话管理**，继续使用 Responses API，由 App 自己维护全部会话状态。
#### 1 会话结构
在一个对话记录中，从顶层到底层存在这样一个结构：

| 概念      | 含义                    | 生命周期               |
| ------- | --------------------- | ------------------ |
| Session | 一个完整会话记录              | 首次提问创建，用户手动删除      |
| Turn    | 用户提问产生的一个交互回合         | 用户请求后创建，大模型完整输出结束  |
| Run     | 执行完整 Agent Loop 的过程   | 从 Loop 启动到完成、失败或取消 |
| Item    | Agent Loop 产生的一个上下文条目 | 一条消息、工具调用、工具结果等    |
一个完整的 Turn 会包含多种记录条目：`message`、`reasonging`、`function_call`、`function_call_output` 等。
在本章中，我们选择的存储方式是：数据库管理所有会话，每个Session、每条消息、工具调用、工具结果分别作为一条记录。
#### 2 数据库设计
设计六张核心表：

| 表名               | 用途         |
| ---------------- | ---------- |
| `users`          | 用户信息       |
| `sessions`       | 会话信息       |
| `turns`          | 用户交互回合     |
| `runs`           | Agent 执行实例 |
| `items`          | 模型上下文条目    |
| `model_requests` | 模型请求统计     |
这些表的 UML 关系图：
```mermaid
erDiagram
    users ||--o{ sessions : owns
    sessions ||--o{ turns : contains
    turns ||--o{ runs : executes
    runs ||--o{ items : contains
    runs ||--o{ model_requests : records

    users {
        uuid id PK
        text username
    }

    sessions {
        uuid id PK
        uuid user_id FK
        text title
    }

    turns {
        uuid id PK
        uuid session_id FK
        bigint seq
        text question
    }

    runs {
        uuid id PK
        uuid turn_id FK
        text status
        text model
    }

    items {
        uuid id PK
        uuid run_id FK
        bigint seq
        text type
        jsonb payload
    }

    model_requests {
        uuid id PK
        uuid run_id FK
        integer input_tokens
        integer output_tokens
    }
```
此外，还可以再根据需求增加附件、摘要、长期记忆等表。
#### 3 建表
```sql
-- 用户表
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- 会话表，用户每次创建新对话时，创建一个Session
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL
        REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL DEFAULT '新对话',
    model VARCHAR(100),
    instructions TEXT,
    metadata JSONB NOT NULL DEFAULT '{}',
    next_turn_seq BIGINT NOT NULL DEFAULT 1,
    is_pinned BOOLEAN NOT NULL DEFAULT FALSE,
    archived_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- 回合表，用户每发送一次消息，创建一条Turn
CREATE TABLE turns (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL
        REFERENCES sessions(id) ON DELETE CASCADE,
    client_request_id UUID NOT NULL,
    seq BIGINT NOT NULL,
    question TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(session_id, seq),
    UNIQUE(session_id, client_request_id)
);
-- 执行表，对应一个turn中完整agent loop，包含执行状态（一个turn可能会出现执行失败多次重试的情况，因此一个turn可能对应一个或多个run）
CREATE TABLE runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    turn_id UUID NOT NULL
        REFERENCES turns(id) ON DELETE CASCADE,
    model VARCHAR(100) NOT NULL,
    provider VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    is_selected BOOLEAN NOT NULL DEFAULT FALSE,
    next_item_seq BIGINT NOT NULL DEFAULT 1,
    error JSONB,
    started_at TIMESTAMPTZ,
    finished_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (
        status IN (
            'pending','running','completed','cancelled','failed','interrupted'
        )
    )
);
-- 上下文条目标，每次run中产生的模型输出和工具结果
CREATE TABLE items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_id UUID NOT NULL
        REFERENCES runs(id) ON DELETE CASCADE,
    client_item_id UUID NOT NULL,
    seq BIGINT NOT NULL,
    type VARCHAR(100) NOT NULL,
    role VARCHAR(30),
    call_id TEXT,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(run_id, seq),
    UNIQUE(run_id, client_item_id)
);
-- 模型请求信息表，每次run中产生的模型调用信息
CREATE TABLE model_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_id UUID NOT NULL
        REFERENCES runs(id) ON DELETE CASCADE,
    response_id TEXT,
    model VARCHAR(100) NOT NULL,
    provider VARCHAR(100) NOT NULL,
    input_tokens BIGINT,
    output_tokens BIGINT,
    cached_tokens BIGINT,
    reasoning_tokens BIGINT,
    duration_ms BIGINT,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```