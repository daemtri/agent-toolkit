# agent-core Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 Blood workspace 的 `packages/agent-core` 中实现效应驱动的 pi-agent-core（消息、事件、工具、循环、有状态 Agent）。

**Architecture:** 纯数据类型 + `service` 效应接口 + 可替换 layer；核心循环通过 `needs` 请求模型、工具、事件、策略、钩子、队列、取消服务，测试用 Scripted/Record layer 验证行为。

**Tech Stack:** Blood 0.0.23（std only），构建/测试全部通过 `blood` CLI。

**Spec:** `docs/superpowers/specs/2026-12-30-agent-core-design.md`

## Global Constraints

- 包名 `agent_core`，目录 `packages/agent-core`，所有 `.blood` 文件 `namespace agent_core`
- 无外部依赖，不写 FFI，不使用 `dbg`
- 完成后必须 `blood check`、`blood test`、`blood lint` 全通过
- 不改 `workspace.blood` 之外的工具链配置；不重新引入 Bun/Node 配置

## Review Focus

- 并行工具调用下 `ToolRuntime` / `AgentEvents` 的 shareable 约束与事件顺序
- Blood ownership：move/borrow 编译失败时优先调整所有权而不是 clone 洪水
- `AgentQueues` 的 one-at-a-time / all 在多次 drain 点的一致行为
- `finish_turn` 的 continue/end 与工具/队列调度交互
- 运行失败/取消后的状态清理与 `Agent.state.is_streaming`

---

### Task 1: 核心数据类型

**Files:** Create `packages/agent-core/types.blood`; Modify `packages/agent-core/lib.blood` (删除占位 greet)

**Interfaces:**
- Produces: `AgentError`, `ModelSpec`, `ThinkingLevel`, `QueueMode`, `ExecutionMode`, `ReplayPolicy`, `StopReason`, `Cost`, `Usage`, `Content`, `ToolCall`, `ToolResult`, `ToolOutcome`, `SystemMessage`, `UserMessage`, `AssistantMessage`, `ToolResultMessage`, `AgentMessage`, `LlmMessage`, `ModelRequest`, `ModelTurn`, `ModelChunk`, `AssistantDelta`, `ToolSpec`, `PreparedToolCall`, `AgentEvent`, `AgentContext`, `AgentLoopConfig`, `TurnUpdate`, `PrepareRequestContext`, `BeforeToolCallContext`, `BeforeToolCallDecision`, `AfterToolCallContext`, `AfterToolCallOverride`, `TurnContext`, `TurnDecision`, `AgentState`, `AgentConfig`

- [ ] **Step 1:** 写 `types.blood` 全部结构与派生（可 Copy 的小类型加 `@derive(Copy, ...)`；含 `Vec/str/std.json.Value` 的只 derive 需要的 `Show/Eq` 或留空）
- [ ] **Step 2:** 删除 `lib.blood` 中 placeholder `greet`，改为导出 `pub const VERSION: str = "0.1.0"`（若允许 const）
- [ ] **Step 3:** `blood check` 必须通过（此 task 无行为测试，检查类型拼写/可见性）
- [ ] **Step 4:** Commit

### Task 2: Service 接口与默认 layer

**Files:** Create `packages/agent-core/services.blood`、`context_policy.blood`、`events_record.blood`

**Interfaces:**
- Produces:
  - `pub shareable service Model { fn open(req: ModelRequest) -> ModelTurn fails { AgentError }; fn next(turn: ModelTurn) -> Option<ModelChunk> fails { AgentError }; fn close(turn: ModelTurn); }`
  - `pub shareable service ToolRuntime { fn specs() -> Vec<ToolSpec>; fn prepare(call: ToolCall) -> PreparedToolCall fails { AgentError }; fn execute(call: ToolCall, args: std.json.Value) -> ToolResult fails { AgentError }; }`
  - `pub shareable service AgentEvents { fn emit(event: AgentEvent) fails { AgentError }; }`
  - `pub service EventLog { fn events() -> Vec<AgentEvent>; fn len() -> u64; fn clear(); }`
  - `pub service ContextPolicy { fn transform(messages: Vec<AgentMessage>) -> Vec<AgentMessage>; fn to_llm(messages: Vec<AgentMessage>) -> Vec<LlmMessage>; }`
  - `pub shareable service AgentHooks { ...见设计文档... }`
  - `pub service AgentQueues { fn take_steering() -> Vec<AgentMessage>; fn take_follow_up() -> Vec<AgentMessage>; fn enqueue_steering(move message: AgentMessage); fn enqueue_follow_up(move message: AgentMessage); fn peek_steering() -> Vec<AgentMessage>; fn peek_follow_up() -> Vec<AgentMessage>; fn clear_steering(); fn clear_follow_up(); fn has_any() -> bool; fn set_steering_mode(mode: QueueMode); fn set_follow_up_mode(mode: QueueMode); fn steering_mode() -> QueueMode; fn follow_up_mode() -> QueueMode; }`
  - `pub service AgentCancel { fn is_cancelled() -> bool; fn cancel(); fn reset(); }`
  - `pub layer AgentEvents.Null: AgentEvents`
  - `pub layer AgentEvents.Record: AgentEvents, EventLog`
  - `pub layer ContextPolicy.Default: ContextPolicy`
  - `pub layer AgentHooks.Default: AgentHooks`
  - `pub layer AgentCancel.Default: AgentCancel`（始终未取消，cancel no-op）
  - `pub layer AgentCancel.Memory: AgentCancel, AgentCancelControl`（Mutex<bool> 状态；`AgentCancelControl` 可省略若 Default/Memory 已足够）
- [ ] **Step 1:** 实现 services 与默认 layer
- [ ] **Step 2:** 写测试：默认 ContextPolicy 过滤 Custom、保留 system/user/assistant/tool_result；Record 记录/清空事件；Default hooks 无操作
- [ ] **Step 3:** `blood check && blood test`
- [ ] **Step 4:** Commit

### Task 3: 队列与取消测试层

**Files:** 已在 `queues.blood` 创建 `AgentQueues.Memory`、`AgentQueues.Scripted`

**Interfaces:**
- Produces:
  - `pub layer AgentQueues.Memory: AgentQueues`（Mutex<QueueState>；mode 默认 OneAtATime）
  - `pub layer AgentQueues.Scripted(steering_batches: Vec<Vec<AgentMessage>>, follow_up_batches: Vec<Vec<AgentMessage>>): AgentQueues`（take 返回下一批；enqueue no-op；peek 返回下一批）
- [ ] **Step 1:** 实现 Memory drain：OneAtATime 取队首 1 条，All 取全部；peek 遵守 mode；has_any 检查两队列
- [ ] **Step 2:** 测试 one-at-a-time、all、clear、has_any、peek、Scripted 轮次
- [ ] **Step 3:** `blood test`
- [ ] **Step 4:** Commit

### Task 4: Scripted Model / ToolRuntime 测试层

**Files:** `model_scripted.blood`、`tool_scripted.blood`

**Interfaces:**
- Produces:
  - `pub struct ModelScript { pub deltas: Vec<AssistantDelta>, pub message: AssistantMessage }`
  - `pub service ModelProbe { fn requests() -> Vec<ModelRequest>; fn open_count() -> u64; }`
  - `pub layer Model.Scripted(scripts: Vec<ModelScript>): Model, ModelProbe`
  - `pub struct ToolScript { pub call_id: str, pub result: ToolResult, pub fail_message: Option<str> = None }`
  - `pub service ToolProbe { fn calls() -> Vec<ToolCall>; }`
  - `pub layer ToolRuntime.Scripted(specs: Vec<ToolSpec>, scripts: Vec<ToolScript>): ToolRuntime, ToolProbe`
- [ ] **Step 1:** Scripted Model 按顺序消费脚本；`open` 记录请求并分配 ModelTurn；`next` 依次返回 Delta、Final；无脚本/耗尽失败 AgentError
- [ ] **Step 2:** Scripted ToolRuntime `specs` 返回拷贝；`prepare` 校验工具存在并解析 `arguments_json` 为 `std.json.Value`（用 `std.json.decode_value_bytes` 或 `std.json.decode`），记录错误；`execute` 按 call_id 找脚本，`fail_message` Some 时 fail，否则返回 result；记录 calls
- [ ] **Step 3:** 测试脚本消费、请求日志、prepare 未知工具/坏 JSON 失败、execute 失败映射
- [ ] **Step 4:** `blood test`
- [ ] **Step 5:** Commit

### Task 5: 核心循环基础与流式事件

**Files:** `loop.blood`；`loop_tests.blood`

**Interfaces:**
- Produces:
  - `pub fn run_agent_loop(prompts: Vec<AgentMessage>, context: AgentContext, config: AgentLoopConfig) -> Vec<AgentMessage> needs { Model, ToolRuntime, AgentEvents, ContextPolicy, AgentHooks, AgentQueues, AgentCancel, std.tasks.Tasks } fails { AgentError }`
  - `pub fn run_agent_loop_continue(context: AgentContext, config: AgentLoopConfig) -> Vec<AgentMessage> needs { ...same... } fails { AgentError }`
- [ ] **Step 1:** 写测试：纯文本 prompt 的事件序列、Custom 消息被过滤、transform 被调用；流式 Delta 产生 message_update 与最终 Assistant 消息
- [ ] **Step 2:** 实现初始 prompt 事件、`agent_start`/`turn_start`、流式响应（`transform` -> `to_llm` -> Model）、Delta 归约与 partial snapshot、最终 message_end
- [ ] **Step 3:** 测试 error/aborted 响应直接 turn_end/agent_end；Model open/next 失败触发 run 失败处理（事件序列按设计实现）
- [ ] **Step 4:** `blood test` + Commit

### Task 6: 工具执行、钩子与 turn 调度

**Files:** `loop.blood`、`loop_tests.blood`

**Interfaces:**
- 复用 Task 1 的 `BeforeToolCallDecision` / `AfterToolCallOverride` / `TurnDecision` / `TurnUpdate`
- [ ] **Step 1:** 测试顺序/并行工具执行与 toolResult 源顺序、before block、missing tool error、after override、工具失败转 error result
- [ ] **Step 2:** 实现 `execute_tool_calls`：预检 -> before hook -> 顺序或并行任务执行 -> after hook -> `tool_execution_end` -> 按序 toolResult 消息；`terminate` 全批次判定
- [ ] **Step 3:** 测试 `stop_reason == Length` 时全部工具调用直接 error；`terminate` 混合批次继续
- [ ] **Step 4:** 测试 `finish_turn` end/continue、`prepare_next_turn` 替换 context/model/thinking/messages、steering/follow-up 注入点、`prepare_request`
- [ ] **Step 5:** `blood test` + Commit

### Task 7: 有状态 Agent

**Files:** `agent.blood`、`agent_tests.blood`

**Interfaces:**
- Produces:
  - `pub fn Agent.new(config: AgentConfig) -> Agent`
  - `pub fn Agent.prompt_text(mut a: Agent, text: str) -> () needs { ... } fails { AgentError }`
  - `pub fn Agent.prompt(mut a: Agent, messages: Vec<AgentMessage>) -> () needs { ... } fails { AgentError }`
  - `pub fn Agent.continue(mut a: Agent) -> () needs { ... } fails { AgentError }`
  - `pub fn Agent.reset(mut a: Agent) -> () fails { AgentError }`
  - `pub fn Agent.steer(mut a: Agent, move message: AgentMessage) needs { AgentQueues }`
  - `pub fn Agent.follow_up(mut a: Agent, move message: AgentMessage) needs { AgentQueues }`
- [ ] **Step 1:** 测试系统提示前置、prompt_text 完整事件与 state.messages、reset 保留 system 基线、运行中重入报错
- [ ] **Step 2:** 实现 Agent 与队列转发、`continue` 在 assistant 尾部回退 steering -> follow-up 队列、无消息/仅 system 报错
- [ ] **Step 3:** 测试 error turn 写入 `state.error_message`，后续 reset 清除
- [ ] **Step 4:** `blood test` + Commit

### Task 8: 收尾验证与文档

**Files:** `packages/agent-core/README.md`、`packages/agent-core/lib.blood`（版本/exports）

- [ ] **Step 1:** 写简洁 README 说明 Blood 效应架构、如何提供 layer、示例（Scripted 或自定义 layer 骨架）
- [ ] **Step 2:** `blood check && blood test && blood lint` 全通过；修复 lint
- [ ] **Step 3:** Commit
