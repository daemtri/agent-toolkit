# agent_core

Blood-native agent runtime inspired by pi's agent-core package: messages,
streamed model responses, tool execution, lifecycle events, steering/follow-up
queues, approvals, and a stateful `Agent`.

The architecture uses Blood's algebraic effects (`service` / `layer` / `needs` /
`provide`), typed failures, owned values, and structured concurrency.

Protocol reference: [Agent runtime events and approvals](../../docs/protocols/agent-runtime.md).

## Effects

Every external boundary is an effect requested through `needs`:

| Service | Purpose |
| --- | --- |
| `Model` | `stream(req, on_chunk)` for live callback chunks (used by the loop), plus pull `open`/`next`/`close` compatibility |
| `ToolRuntime` | List tool specs, prepare/validate a call, execute(agent_id, call, args) |
| `AgentEvents` | Emit `(agent_id, AgentEvent)` lifecycle events |
| `ContextPolicy` | `transform` context and `to_llm` conversion before model calls |
| `AgentHooks` | Borrowed-context hooks: tool before/after, missing tool, finish turn, prepare request/next turn |
| `AgentQueues` | Steering/follow-up queues keyed by agent id |
| `AgentCancel` | Cooperative cancellation keyed by agent id |
| `std.sys.Clock` | Timestamps and tool durations |
| `std.tasks.Tasks` | Parallel tool batches |

Per-agent state (queues, cancellation, event routing, tool loadout) is keyed or
owned per agent, so multiple `Agent` values can share the same effect layers
without cross-talk.

## Layers Provided

- `Model.Scripted(scripts)` + `ModelProbe` — deterministic streaming model
- `ToolRuntime.Scripted(specs, scripts)` + `ToolProbe` — deterministic tool layer
- `AgentEvents.Record` + `EventLog` — in-memory event recording (`records()`,
  `events()`, `events_for(agent_id)`)
- `AgentEvents.Null` — silent event sink
- `ContextPolicy.Default` — pass-through transform, filters custom messages when converting to LLM messages
- `AgentHooks.Default` — no-op hooks
- `AgentQueues.Memory` — per-agent in-memory queues
- `AgentQueues.Scripted(agent_id, steering_batches, follow_up_batches)` — scripted queue injections
- `AgentCancel.Default` — never cancelled
- `AgentCancel.Memory` — per-agent cancellation flags

## Example with scripted layers

```blood
provide {
    Model.Scripted(move scripts),
    ToolRuntime.Scripted(move tool_specs, move tool_scripts),
    AgentEvents.Record,
    ContextPolicy.Default,
    AgentHooks.Default,
    AgentQueues.Memory,
    AgentCancel.Default,
    std.sys.Clock.Fixed,
    std.tasks.Tasks.Deterministic,
} {
    let config = AgentConfig.new(model)
    config.system_prompt = .Some("You are helpful.")
    let agent = Agent.new(move config)
    Agent.prompt_text(mut agent, "hello")?
    // agent.state is updated live from lifecycle events.
    // EventLog.events_for(Agent.id(agent)) returns this agent's trace.
}
```

## State and tools

`AgentState` exposes `model`, `thinking_level`, `messages`, `system_prompt`,
`tools`, `is_streaming`, `streaming_message`, `pending_tool_calls`, and
`error_message`. State advances as each event is emitted, and surviving history
is preserved when a hook fails mid-run.

- `AgentConfig.tools = .None` uses the ambient `ToolRuntime.specs()` loadout;
  `.Some(vec)` locks that agent to the given tool set (including an empty set).
- `AgentContext.session_id` carries `AgentConfig.session_id` to hooks so
  approval policies can associate requests with a persisted session.

## Approval pause and resume

A `before_tool_call` hook can return
`BeforeToolCallDecision.approval(ApprovalRequest { .. })`. The loop prepares
the whole tool batch first, emits `ApprovalRequired` for each pending request
and `AgentPaused` (without executing any tool in the batch), and returns with
the assistant tool-call message kept in history.

- Inspect `Agent.awaiting_approval(agent)` / `Agent.pending_approvals(agent)`
- Resolve approval records outside the loop, then call `Agent.resume(mut agent)`
- Re-entering the hooks allows approved calls, blocks denied/expired calls,
  emits `AgentResumed`, executes the batch, and continues the model loop
- `Agent.prompt_text` / `Agent.continue` refuse to run while approval is pending
- `Model.stream` streams provider chunks through `MessageUpdate` events live;
  `MessageStart` is emitted before the first delta and `MessageEnd` on finish
- `AgentConfig.model_options` carries `temperature`, `max_tokens`,
  `cache_retention`, `transport`, headers, metadata, thinking budget, and retry
  delay into `ModelRequest.options`.
- `Agent.reset()` keeps the replayed system prompt as the new baseline.
- `Agent.abort()` cancels only that agent id; model/tool layers can query
  `AgentCancel.is_cancelled(agent_id)`.

## Connecting a real model

Implement `Model` as a layer and pass requests to your provider client. Each
`ModelRequest` carries `agent_id` and `options`. Encode provider failures as
`AgentError`; the loop converts an `open`/`next` failure into an error
`AssistantMessage` (`stop_reason == .Error`), so the run still emits
`message_start`/`message_end`/`turn_end`/`agent_end`.

Tool layers implement `ToolRuntime`: `prepare` validates/normalizes arguments
and returns `PreparedToolCall`; `execute(agent_id, call, args)` returns a
`ToolResult` or fails `AgentError` (the core turns either into a tool result
message). Execution layers may declare `needs { AgentEvents }` and emit
`tool_execution_update` events using the passed `agent_id`.

`AfterToolCallOverride` supports partial field overrides (`content`, `details`,
`structured_content`, `usage`, `is_error`, `terminate`). Replacing `content`
without `structured_content` drops `structured_content`.

Parallel tool batches require the `ToolRuntime`, `AgentEvents`, and `AgentHooks`
layers to be thread-safe/shareable; the built-in scripted and record layers are
shareable. Tool tasks emit `tool_execution_end` directly and the root loop
applies state cleanup and tool-result messages in assistant source order. Use
`std.tasks.PoolTasks` for multi-core execution or
`std.tasks.Tasks.Deterministic` in tests.

## Design notes and limits

- Cycle-safe hooks receive borrowed contexts instead of cloning transcripts;
  per-turn hook snapshots do not copy full message history.
- Model requests declare tools explicitly in `ModelRequest.tools` rather than
  embedding tool-declaration diffs in system messages; system prompt updates are
  replayed by joining system message contents.
- No HTTP/SSE provider adapter is bundled in this package; connect a `Model`
  layer such as `ai.ModelBridge` (see [`packages/ai`](../ai/README.md)) or a
  host-provided implementation.
- Cancellation is cooperative at chunk/tool/turn boundaries; tools that need
  mid-flight cancellation can poll `AgentCancel.is_cancelled(agent_id)`.
- `Agent` operations are synchronous; external concurrent mutation of one
  `Agent` instance is not supported. Use `AgentQueues.Scripted` or hooks to test
  mid-run injection points.
- Custom messages are represented by `AgentMessage.Custom` and filtered or
  mapped by `ContextPolicy`; TypeScript declaration merging has no analogue.

## Verify

```sh
blood check
blood test
blood lint
```

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); see
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for attribution and
third-party licenses.
