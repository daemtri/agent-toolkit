# agent_core

Blood-native implementation of the pi-agent-core runtime: messages, streamed model
responses, tool execution, lifecycle events, steering/follow-up queues, and a
stateful `Agent`.

This is not a line-by-line TypeScript translation. Blood's algebraic effects
(`service` / `layer` / `needs` / `provide`), typed failures, owned values, and
structured concurrency define the architecture.

## Effects

Every external boundary is an effect requested through `needs`:

| Service | Purpose |
| --- | --- |
| `Model` | Open a `ModelRequest`, pull `ModelChunk` deltas/final message, close |
| `ToolRuntime` | List tool specs, prepare/validate a call, execute a call |
| `AgentEvents` | Emit `AgentEvent` lifecycle events (UI, logs, tests) |
| `ContextPolicy` | `transform` context and `to_llm` conversion before model calls |
| `AgentHooks` | `before_tool_call`, `after_tool_call`, `missing_tool_error`, `finish_turn`, `prepare_request`, `prepare_next_turn` |
| `AgentQueues` | Steering and follow-up queues with `one_at_a_time` / `all` modes |
| `AgentCancel` | Cooperative cancellation checked at chunk/tool/turn boundaries |
| `std.sys.Clock` | Timestamps and tool durations |
| `std.tasks.Tasks` | Parallel tool batches |

## Layers Provided

- `Model.Scripted(scripts)` + `ModelProbe` — deterministic streaming model
- `ToolRuntime.Scripted(specs, scripts)` + `ToolProbe` — deterministic tool layer
- `AgentEvents.Record` + `EventLog` — in-memory event recording
- `AgentEvents.Null` — silent event sink
- `ContextPolicy.Default` — pass-through transform, filters custom messages when converting to LLM messages
- `AgentHooks.Default` — no-op hooks
- `AgentQueues.Memory` — in-memory queues
- `AgentQueues.Scripted(steering_batches, follow_up_batches)` — scripted queue injections
- `AgentCancel.Default` — never cancelled
- `AgentCancel.Memory` — toggleable cancellation flag

## Example with scripted layers

```blood
provide {
    Model.Scripted(scripts),
    ToolRuntime.Scripted(tool_specs, tool_scripts),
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
    // EventLog.events() has the full lifecycle trace.
}
```

## Connecting a real model

Implement `Model` as a layer and pass requests to your provider client. Encode
provider failures as `AgentError`; the loop converts an `open`/`next` failure
into an error `AssistantMessage` (`stop_reason == .Error`), so the run still
emits `message_start`/`message_end`/`turn_end`/`agent_end`.

Tool layers implement `ToolRuntime`: `prepare` validates/normalizes arguments
and returns `PreparedToolCall`; `execute` returns a `ToolResult` or fails
`AgentError` (the core turns either into a tool result message). A tool layer
may emit `tool_execution_update` events through `AgentEvents` while running.

Parallel tool batches require the `ToolRuntime`, `AgentEvents`, and `AgentHooks`
layers to be thread-safe/shareable; the built-in scripted and record layers are
shareable. Use `std.tasks.PoolTasks` for multi-core execution or
`std.tasks.Tasks.Deterministic` in tests.

## Limits

- No HTTP/SSE provider adapter is bundled.
- Cancellation is cooperative at chunk/tool/turn boundaries.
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
