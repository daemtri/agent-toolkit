# agent-core 设计文档（Blood 原生实现）

日期：2026-12-30
参考：`@earendil-works/pi/packages/agent`（pi-agent-core）

## 意图

把 pi-agent-core 的核心能力——消息协议、流式事件、工具调用生命周期、有状态 Agent、队列与继续运行——实现为 Blood 原生库 `agent_core`。不是 TypeScript 的逐行翻译：用 Blood 的代数效应（`service` / `layer` / `needs` / `provide`）、强类型 `fails`、owned 值、结构化并发来表达同样的语义。

## 目标

- 纯数据模型：消息、内容块、工具描述/调用/结果、模型请求/流式 chunk、Agent 事件
- 代数效应接口：模型、工具、事件、上下文策略、钩子、队列、取消都由 service 声明，由 layer 提供
- 核心循环：`run_agent_loop` / `run_agent_loop_continue`
  - `agent_start/turn_start/message_start/message_update/message_end/turn_end/agent_end`
  - steering / follow-up 队列消费点、`prepare_next_turn`、`prepare_request`、`finish_turn`
  - 工具执行：顺序/并行、before/after 钩子、错误结果、截断响应全部失败、`terminate` 批处理终止
- 有状态 `Agent`：消息状态、队列 API、`prompt` / `continue` / `reset`、系统提示基线
- 内置可测试 layer：`Model.Scripted`、`ToolRuntime.Scripted`、`AgentQueues.Memory`、`AgentEvents.Record`、`AgentCancel.Memory`、默认 `ContextPolicy.Default` / `AgentHooks.Default` / `AgentEvents.Null`
- 无外部依赖，仅使用 Blood std；`blood check`、`blood test`、`blood lint` 通过

## 非目标（第一版）

- HTTP/SSE provider 适配与 `streamProxy`（由业务方通过 `Model` layer 接入）
- JSON Schema 完整校验器（由 `ToolRuntime.prepare` 的 layer 决定校验策略）
- TypeScript 声明合并式自定义消息；用 `AgentMessage.Custom` + `ContextPolicy` 过滤/转换
- 跨线程并发修改同一 `Agent` 实例；Blood 版操作同步完成，并发只存在于单次工具批次内部
- 取消的强制中断；取消是协作式的，在模型 chunk、工具批次、turn 边界检查

## 架构

### 分层

```
types.blood            纯数据结构与错误类型
services.blood         service 接口 + 默认无操作 layer
context_policy.blood   ContextPolicy.Default（AgentMessage -> LlmMessage）
queues.blood           AgentQueues.Memory / Scripted
model_scripted.blood   Model.Scripted + ModelProbe
tool_scripted.blood    ToolRuntime.Scripted + ToolProbe
events_record.blood    AgentEvents.Null / Record + EventLog
loop.blood             run_agent_loop / run_agent_loop_continue 及工具执行
agent.blood            Agent 有状态封装
*_tests.blood          行为测试
```

所有文件属于 `namespace agent_core`，包名 `agent_core`。

### 效应（services）

```blood
pub shareable service Model {
    fn open(req: ModelRequest) -> ModelTurn fails { AgentError };
    fn next(turn: ModelTurn) -> Option<ModelChunk> fails { AgentError };
    fn close(turn: ModelTurn);
}

pub shareable service ToolRuntime {
    fn specs() -> Vec<ToolSpec>;
    fn prepare(call: ToolCall) -> PreparedToolCall fails { AgentError };
    fn execute(call: ToolCall, args: std.json.Value) -> ToolResult fails { AgentError };
}

pub shareable service AgentEvents {
    fn emit(event: AgentEvent) fails { AgentError };
}

pub service ContextPolicy {
    fn transform(messages: Vec<AgentMessage>) -> Vec<AgentMessage>;
    fn to_llm(messages: Vec<AgentMessage>) -> Vec<LlmMessage>;
}

pub shareable service AgentHooks {
    fn before_tool_call(ctx: BeforeToolCallContext) -> Option<BeforeToolCallDecision> fails { AgentError };
    fn after_tool_call(ctx: AfterToolCallContext) -> Option<AfterToolCallOverride> fails { AgentError };
    fn missing_tool_error(call: ToolCall) -> Option<str>;
    fn finish_turn(turn: TurnContext) -> Option<TurnDecision> fails { AgentError };
    fn prepare_request(req: PrepareRequestContext) -> Option<TurnUpdate> fails { AgentError };
    fn prepare_next_turn(turn: TurnContext) -> Option<TurnUpdate> fails { AgentError };
}

pub service AgentQueues { ...steering/跟随队列，带 mode ... }
pub service AgentCancel { fn is_cancelled() -> bool; fn cancel(); fn reset(); }
```

- 循环函数 `needs { Model, ToolRuntime, AgentEvents, ContextPolicy, AgentHooks, AgentQueues, AgentCancel, std.tasks.Tasks } fails { AgentError }`
- `ToolRuntime.prepare` 负责参数归一化/校验；失败或未知工具生成 `is_error: true` 的工具结果，不中断运行
- `Model` 采用 pull 流：`open` 得到 `ModelTurn`，`next` 逐个返回 `ModelChunk.Delta` / `ModelChunk.Final`，`close` 释放；循环对每个 Delta 应用部分更新并发出 `message_update`
- 工具执行进度：`ToolRuntime.execute` 的 layer 可通过 `AgentEvents.emit` 发出 `tool_execution_update`；核心负责 start/end 与 toolResult 消息
- 工具并行：用 `std.tasks.scope` + `Vec.new_linear<Task>` + `fork`，预检顺序执行，执行/后处理并行，最后按 assistant source 顺序发出 toolResult 消息
- 取消：`AgentCancel.is_cancelled()` 在模型读 chunk 前、每个工具执行前、turn 边界检查

### 数据模型要点

- `AgentMessage`：`System / User / Assistant / ToolResult / Custom`
- `LlmMessage`：标准四类消息；`ContextPolicy.to_llm` 负责过滤自定义消息
- `Content`：`Text / Thinking / ToolCall / Image`
- `ToolSpec` 含 `execution_mode: Option<ExecutionMode>`、`replay`；`ToolCall` 参数为 JSON 字符串，`PreparedToolCall.args` 为 `std.json.Value`
- `AgentEvent` 覆盖 10 种生命周期事件，`AssistantDelta` 覆盖 text/thinking/toolcall 的流式更新
- 历史时间戳与工具耗时用 `std.sys.Clock.now() / 1_000_000`（测试提供 `std.sys.Clock.Fixed`，主程序默认 `Live`）
- 错误统一为 `AgentError { message: str }`

### 循环算法

1. 处理 prompts，发出 `agent_start`、`turn_start` 与初始消息事件
2. 内层循环：若上一 turn 完成，调用 `prepare_next_turn`，发出新一轮 `turn_start`；注入 prepared + steering 消息；`prepare_request`；流式模型响应；若 error/aborted 则 `finish_turn`、`turn_end`、`agent_end` 返回；否则处理工具调用（length 截断时全部错误）；`finish_turn`；发 `turn_end`；`end` 立即结束；读取 steering
3. 无工具调用且无 steering 时读取 follow-up；有则继续内层循环
4. 若无自然继续但 `finish_turn` 要求 `continue`，再跑一轮上下文请求
5. 发出 `agent_end`，返回本次新增消息

### 有状态 Agent

- `Agent` 持有 `state: AgentState`、`tool_execution`、`session_id`
- `AgentConfig { model, thinking_level, system_prompt, messages, tool_execution, session_id }`
- `Agent.new(config)`：若 `messages` 首条不是 System 且 `system_prompt` 为 Some，则前置一条 System 消息
- `prompt_text` / `prompt` / `continue` / `reset` 需要相关服务；`steer` / `follow_up` / clear / peek / has_queued / queue mode 委托 `AgentQueues`
- `reset`：保留首条 System 消息作为基线，清空其余消息与错误；运行中调用失败
- 运行状态通过 events 服务输出；`AgentState.is_streaming` 在运行期间置位，结束后清除；`AgentState.error_message` 在 assistant error/aborted turn 后记录

## 测试策略

使用 `Model.Scripted` / `ToolRuntime.Scripted` / `AgentQueues.Scripted` / `AgentEvents.Record` / `AgentCancel.Memory` + `std.tasks.Tasks.Deterministic` 覆盖：

- 纯文本 prompt 的事件顺序与请求转换（transform/to_llm）
- 流式 Delta -> partial message -> final message
- 工具顺序/并行执行、source 顺序 toolResult、执行中事件
- before 钩子拦截（不执行）、after 钩子改写、missing tool error
- error/aborted 响应直接结束；`stop_reason == Length` 的工具调用全部错误
- `terminate` 全批次才提前结束；混合批次继续
- `finish_turn` 的 `End` / `Continue` 行为；`prepare_next_turn` / `prepare_request` 更新
- `Agent.steer` / `follow_up`、队列模式 `all` vs `one_at_a_time`、`continue` 在 assistant 尾部回退队列
- `Agent.reset` 保留系统提示基线；运行中重入报错
- 取消标志导致模型流/工具提前以 aborted/错误结束

## 约束

- Blood `v0.0.23` 语法：无 `;`、`let` 默认可变、`fail`/`?`/`??`、`pub`/`priv`、`@derive(Copy)`
- `provide` 的 root 只能是测试或 main；测试里显式提供所有 layer
- 不引入 `dbg` 到外部依赖风格；不用 FFI
- 遵循 `blood guide naming/style`：snake_case 文件/函数/字段，UpperCamel 类型，kebab-case 仅 app 目录
