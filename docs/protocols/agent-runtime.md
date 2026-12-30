# Agent Runtime Events and Approvals

Implementation: `packages/agent-core` (`agent_core`), `packages/assistant`
(`assistant`), `packages/evals` (`evals`)
Reference: pi agent-core concepts, independently implemented in Blood (see
[`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md))

This document describes the Blood-native agent runtime contract: effects,
message/event shapes, streaming updates, tool execution, approval pause/resume,
persistence codecs, and limits.

## 1. Effects

| Service | Contract |
|---|---|
| `Model` | `stream(req, on_chunk: (ModelChunk) -> bool) -> AssistantMessage fails { AgentError }`; compatibility `open`/`next`/`close` pull API |
| `ToolRuntime` | `specs() -> Vec<ToolSpec>`; `prepare(ToolCall) -> PreparedToolCall fails { AgentError }`; `execute(agent_id, ToolCall, args) -> ToolResult fails { AgentError }` |
| `AgentEvents` | `emit(agent_id, AgentEvent) fails { AgentError }` |
| `ContextPolicy` | `transform(Vec<AgentMessage>) -> Vec<AgentMessage>`; `to_llm(Vec<AgentMessage>) -> Vec<LlmMessage>` |
| `AgentHooks` | `before_tool_call`, `after_tool_call`, `on_missing_tool`, `finish_turn`, `prepare_request`, `prepare_next_turn` |
| `AgentQueues` | Per-agent steering/follow-up queues (`QueueMode` `OneAtATime`/`All`) |
| `AgentCancel` | Per-agent cooperative cancellation flags |
| `std.sys.Clock` | Timestamps and durations |
| `std.tasks.Tasks` | Parallel tool batches (`PoolTasks` production, `Deterministic` tests) |

`ModelRequest { agent_id, model, messages, tools, thinking_level, session_id,
options }` carries provider-facing options through `ModelOptions`
(`temperature`, `max_tokens`, `cache_retention`, `transport`, `headers`,
`metadata_json`, `thinking_budget`, `retry_delay_ms`).

`ModelChunk` is either `Delta { delta: AssistantDelta }` or
`Final { message: AssistantMessage }`; `AssistantDelta` variants are
`TextStart/Text/TextEnd`, `ThinkingStart/Thinking/ThinkingEnd`,
`ToolCallStart/ToolCallDelta/ToolCallEnd` with `index`.

## 2. Messages, tools, state

- `AgentMessage`: `System`, `User`, `Assistant`, `ToolResult`, `Custom { kind,
  content, timestamp_ms }`. `Custom` is filtered by default context policy when
  converting to LLM messages.
- `ToolSpec { name, label, description, parameters_json, output_schema: Option<str>,
  execution_mode: Option<ExecutionMode>, replay: ReplayPolicy }`.
- `PreparedToolCall { call, args: std.json.Value, label }`.
- `ToolResult` contains content blocks (`Text`, `Image`, etc.), `details`,
  `structured_content: Option<std.json.Value>`, `is_error`, and metadata used
  by hooks (`ToolResult.empty()` constructs an empty result).
- `AgentConfig { model, thinking_level, system_prompt, messages,
  tool_execution (Sequential/Parallel default Parallel), session_id, tools:
  Option<Vec<ToolSpec>>, model_options }`.
- `AgentState { model, thinking_level, messages, system_prompt, tools,
  is_streaming, streaming_message, pending_tool_calls, error_message,
  awaiting_approval, pending_approvals }`.

`AgentConfig.tools = None` uses `ToolRuntime.specs()`; `Some(vec)` locks the
agent to that loadout (including empty). State advances as events fire, and
completed history is preserved when a hook/model error occurs mid-run.

## 3. Event stream

`AgentEvents.emit(agent_id, event)` tags events with the owning agent id.
`AgentEvents.Record`/`EventLog` record them for inspection; `AgentEvents.Null`
discards; `assistant.AgentEvents.Forward` writes `(agent_id, AgentEvent)` into
`EventQueue.Memory` for SSE/WebSocket consumers.

| Event | Semantics |
|---|---|
| `AgentStart` | Run starts |
| `AgentEnd { messages }` | Run ends with final transcript snapshot |
| `TurnStart` | Model turn begins |
| `TurnEnd { message, tool_results }` | Turn completed with assistant message and tool result messages |
| `MessageStart { message }` | New message began; for assistant streams emitted before first delta |
| `MessageUpdate { message, delta }` | Live streaming delta for the current assistant message |
| `MessageEnd { message }` | Message finalized |
| `ToolExecutionStart { tool_call_id, tool_name, arguments_json }` | Tool execution begins |
| `ToolExecutionUpdate { tool_call_id, tool_name, partial_result }` | Optional progress/partial result from tool layers |
| `ToolExecutionEnd { tool_call_id, tool_name, result, is_error, duration_ms }` | Tool execution finished (including failures/overrides) |
| `ApprovalRequired { request }` | One tool call requires approval |
| `AgentPaused { requests }` | Batch paused awaiting approval; no tools in batch executed |
| `AgentResumed { requests }` | Approved resume re-entered hooks and continues batch |

Multiple agents can share layers without cross-talk: agent ids isolate event
routing, queues, cancellation, and tool loadouts. Parallel tool batches require
`ToolRuntime`, `AgentEvents`, and `AgentHooks` layers to be shareable/thread-safe.

## 4. Run flow and tool calls

1. `Agent.prompt_text` / `Agent.prompt` / `Agent.continue` / `Agent.resume`
   starts a run (refused while approval is pending).
2. Context is prepared and transformed; model request includes current tool
   specs and model options.
3. `Model.stream` emits chunks; state updates and `MessageUpdate` events fire as
   chunks arrive. `MessageStart` precedes the first delta and `MessageEnd`
   closes the assistant message.
4. Assistant tool calls are prepared as one batch with `ToolRuntime.prepare`.
   `before_tool_call` hooks may return allow, block/deny, override, terminate,
   or `BeforeToolCallDecision.approval(ApprovalRequest { .. })`.
5. If any call in the batch requires approval, the loop emits
   `ApprovalRequired` for each request and `AgentPaused`, executes none of the
   batch, keeps the assistant tool-call message in history, and returns.
6. On `Agent.resume`, gates run again: approved calls are allowed; denied or
   expired calls become error tool results; `AgentResumed` is emitted; the
   remaining batch executes and the model loop continues.
7. Execution order follows `tool_execution`: `Sequential` or `Parallel`
   (`std.tasks.par_map`). Tool outcomes emit `ToolExecutionStart`/
   `ToolExecutionEnd`; results are applied in assistant source order.
   `after_tool_call` hooks may partially override `content`, `details`,
   `structured_content`, `usage`, `is_error`, `terminate`; replacing `content`
   without `structured_content` drops structured content.
8. `finish_turn`/`prepare_next_turn` hooks control continuation; loop ends with
   `AgentEnd`.

Cancellation is cooperative at chunk/tool/turn boundaries via
`AgentCancel.is_cancelled(agent_id)`; tool/model layers needing mid-flight
interruption can poll it. `Agent` operations are synchronous; external
concurrent mutation of one `Agent` is unsupported.

## 5. Approval protocol

`assistant` adds persistent approvals and a hook gate:

- `ApprovalStatus`: `pending`, `approved`, `denied`, `expired`.
- `ApprovalRecord { id, agent_id, session_id, tool_call_id, tool_name,
  arguments_json, reason, status, requested_at_ms, decided_at_ms, decided_by,
  decision_note }`.
- `ApprovalStore` service: `submit`, `get`, `find_for_call`, `list`,
  `list_pending`, `decide(id, decision, actor, note, timestamp_ms)`,
  `expire(id, timestamp_ms)`; `ApprovalStore.Memory` keeps records in memory,
  syncs approved/denied/expired records into `Session.approvals` when a session
  exists, and records audit events.
- `ApprovalGate(required_tools: Vec<str>)`: layer for `agent_core.AgentHooks`
  wrapping another hooks layer. For a gated tool it submits/returns a pending
  `ApprovalRequest`; after decision it allows approved calls or blocks others.
  Audit events: `approval_requested`, `approval_approved`, `approval_denied`,
  `approval_expired`.
- `Agent.awaiting_approval(agent)` / `Agent.pending_approvals(agent)` inspect
  pause state; `Agent.resume(mut agent)` re-enters the loop after decisions.

State flow:

```text
pending ──Approve──▶ approved ──▶ hook allows tool execution
   │
   ├──Deny──────▶ denied   ──▶ hook blocks; tool becomes error result
   └──Expire────▶ expired  ──▶ hook blocks; tool becomes error result
```

The host/backend decides who may approve/deny and records `actor`/`note`
(these are opaque strings; the library does not authenticate them itself).

## 6. Persistence JSON codecs (`assistant`)

JSON codecs use Blood field names (snake_case) and preserve nested message
content, tool calls/results, errors, usage/cost, stop reasons, durations, and
approval records:

- `agent_message_to_json` / `agent_message_from_json`
- `session_to_json` / `session_from_json`:
  `{id, user_id, title, system_prompt, messages, approvals, created_at_ms,
  updated_at_ms}`
- `run_to_json` / `run_from_json`:
  `{id, session_id, status, started_at_ms, finished_at_ms, error_message}`
- `approval_record_to_json` / `approval_record_from_json` and
  `encode_approval_records` / `decode_approval_records`:
  `{id, agent_id, session_id, tool_call_id, tool_name, arguments_json, reason,
  status, requested_at_ms, decided_at_ms, decided_by, decision_note}`

`SessionStore` operations: `save_session`, `load_session(list_sessions(user_id))`,
`delete_session`, `append_message`, `save_run`, `load_run`, `list_runs`.
`SessionStore.Memory` is a thread-safe in-memory layer; a backend app can
implement the same service over a database.

## 7. Skills, policy, audit, and evals

- `Skill { name, description, instructions, allowed_tools }`;
  `SkillCatalog.Static`/`Empty`; `Skill.apply_prompt`; `Skill.filter_tools`
  (empty `allowed_tools` means unrestricted).
- `ToolPolicy` service: `authorize(tool_name) -> bool`; layers `AllowAll`,
  `DenyAll`, `AllowList(names)`.
- `AuditLog` service: `record(AuditEvent)`, list/clear; `AuditLog.Memory`.
- `validate_tool_arguments(schema_text, args_json)` delegates to
  `schema.validate_text`.
- `evals.run_eval(EvalCase) -> EvalResult` runs an agent under caller layers,
  compares final assistant text and ordered tool call names, and returns
  pass/fail/error diagnostics without throwing.

## 8. Limits and security

- `agent_core` itself contains no HTTP/SSE provider adapter; connect `ai.ModelBridge`
  or a host `Model` layer.
- Cooperative cancellation only; tools with long blocking work should poll
  cancellation or impose their own deadlines.
- Approval decisions are recorded by `assistant` but authentication and
  authorization of actors belong to the host.
- Event/audit/session payloads may contain sensitive prompts, tool arguments,
  and results; store and forward them according to the host's data-protection
  policy and redact secrets.
