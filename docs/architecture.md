# Architecture

`agent-toolkit` is a Blood-language workspace for building agent applications.
Its design takes the package boundaries and concepts of
[pi](https://github.com/earendil-works/pi) as a reference and expresses them
with Blood's algebraic effects (`service`, `layer`, `needs`, `provide`), typed
failures (`Result` / `fails`), and ownership model.

The project is independent and not affiliated with or endorsed by Earendil Inc.
or the pi maintainers. See [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).

## Design principles

1. **Effects at the boundary.** Stateful or environmental concerns (models,
   tools, events, clocks, tasks, transports, stores, telemetry, execution
   environments) are interfaces (`service`) supplied by `layer`s. Core logic
   requests capabilities with `needs` rather than importing concrete runtimes.
2. **Deterministic layers for tests.** Scripted, Faux, Memory, and Deterministic
   layers let the whole suite run offline and reproducibly.
3. **Typed failures.** Expected failures are values (`Result<T, E>`) or typed
   `fails { E }` rows; provider and remote failures are converted into normal
   result/error events where the reference behavior expects them.
4. **Explicit ownership and concurrency.** Values are owned or borrowed through
   Blood's rules; thread-safe layers use `std.sync.Mutex`; parallel tool work
   uses `std.tasks`.
5. **Capability-minded packaging.** Packages declare only the capabilities they
   need. `js_engine` and `env` declare `caps: []`; network access is isolated in
   `ai`'s transport layers and the host-provided `env.EnvTransport`.

## Package topology

```text
                       ┌──────────────┐
                       │  js_engine   │  pure-Blood JS runtime (caps: [])
                       └──────┬───────┘
                              │
                       ┌──────▼───────┐       ┌──────────────┐
                       │   codemode   │       │     env      │  protocol + layers
                       └──────┬───────┘       └──────────────┘  (caps: [])
                              │
┌──────────────┐       ┌──────▼───────┐       ┌──────────────┐
│   schema     │──────▶│   assistant  │       │   telemetry  │
└──────────────┘       └──────┬───────┘       └──────────────┘
                              │
┌──────────────┐       ┌──────▼───────┐       ┌──────────────┐
│ std.http pkg │──────▶│      ai      │       │      mcp     │
└──────────────┘       └──────┬───────┘       └──────┬───────┘
                              │                      │
                       ┌──────▼──────────────────────▼───────┐
                       │             agent_core              │
                       └──────┬──────────────────────────────┘
                              │
                       ┌──────▼───────┐
                       │    evals     │
                       └──────────────┘
```

| Package | Namespace | Direct deps | Role |
|---|---|---|---|
| `packages/agent-core` | `agent_core` | std only | Agent loop, model/tool/event/hook/queue/cancel effects, transcripts, approvals |
| `packages/ai` | `ai` | `agent_core`, Blood `http` | Model/message types, transport/auth/OAuth, provider adapters, SSE streaming, model catalog, images, classifier, telemetry |
| `packages/schema` | `schema` | std only | JSON Schema validation for tool arguments and structured data |
| `packages/assistant` | `assistant` | `agent_core`, `schema` | Sessions, approvals, skills, tool policy, audit log, event queue forwarding |
| `packages/telemetry` | `telemetry` | std only | Span and metric effects with in-memory layers |
| `packages/evals` | `evals` | `agent_core` | Deterministic eval runner over `Agent` |
| `packages/mcp` | `mcp` | `agent_core` | JSON-RPC 2.0 codecs, MCP client core, tool result mapping |
| `packages/js-engine` | `js_engine` | std only (`caps: []`) | Extracted pure-Blood JS engine with offline host shim |
| `packages/codemode` | `codemode` | `agent_core`, `js_engine` | Sandboxed JS orchestration, host bridge, discovery, result JSON, Agent wrapper |
| `packages/env` | `env` | std only (`caps: []`) | Execution environment effect, memory layer, wire protocol, daemon dispatcher, remote layer |

## Core effects and layers

### `agent_core`

| Service | Purpose |
|---|---|
| `Model` | Streaming model calls: `stream(req, on_chunk)` for live chunks plus pull `open`/`next`/`close` compatibility |
| `ToolRuntime` | Tool specs, `prepare` validation, `execute(agent_id, call, args)` |
| `AgentEvents` | Emit lifecycle events tagged with `agent_id` |
| `ContextPolicy` | Transform context and convert agent messages to LLM messages |
| `AgentHooks` | Before/after tool, missing tool, finish turn, prepare request/turn hooks |
| `AgentQueues` | Steering and follow-up queues keyed by `agent_id` |
| `AgentCancel` | Cooperative cancellation keyed by `agent_id` |
| `std.sys.Clock` | Timestamps and tool durations |
| `std.tasks.Tasks` | Parallel tool batches (`PoolTasks` production, `Deterministic` tests) |

`Agent` owns its transcript state and updates it as lifecycle events fire.
Per-agent queues, cancellation, tool loadout, and event routing avoid multi-agent
cross-talk. See [Agent runtime protocol](protocols/agent-runtime.md) for event
and approval details.

### `ai`

- Pure types: `Api`, `Model`, `Context`, `Message`, `Content`, `Tool`,
  `AssistantMessage`, `AssistantEvent`, `StreamOptions`, `Usage`/`Cost`.
- Effects: `Transport` (`send`, `stream_sse`), `Auth`, `FauxProvider`,
  `ModelCatalog`, `Telemetry`.
- Layers: `Transport.Faux`/`TransportProbe`, `Transport.Http`,
  `Auth.Empty`/`Static`/`Env`/`Store`/`EnvFallback`, `FauxProvider.Echo`/
  `Scripted`, `ModelCatalog.Builtin`/`Custom`/`Dynamic`, `ModelBridge` bridging
  `ai` streams to `agent_core.Model`.
- Provider adapters: OpenAI-compatible Chat Completions, OpenAI Responses,
  Anthropic Messages, Google Generative AI, Azure OpenAI Responses, plus
  `openai_compatible_provider` for configurable compatible endpoints.
- The full provider/stream contract is in
  [AI streaming and provider profile](protocols/ai-streaming.md).

### `assistant`

- `SessionStore` (`Memory`) persists sessions, messages, runs, and approvals.
- `ApprovalStore` (`Memory`) + `ApprovalGate` wrap `AgentHooks` to pause a tool
  batch for human/backend approval and sync records into sessions.
- `SkillCatalog` (`Static`/`Empty`), `ToolPolicy` (`AllowAll`/`DenyAll`/
  `AllowList`), `AuditLog` (`Memory`), `EventQueue` (`Memory`) +
  `AgentEvents.Forward` for SSE/WebSocket-facing event streams.
- JSON codecs round-trip messages, sessions, runs, and approval records.

### `telemetry`

`Telemetry` and `Metrics` effects with in-memory record layers; spans carry
trace/span IDs, parent IDs, status, and attributes; metric points support
counter/gauge/histogram kinds. The package is intentionally provider-neutral;
export is left to host code.

### `evals`

`EvalCase` / `EvalResult` / `run_eval` run an `agent_core.Agent` under caller
layers, assert final assistant text and ordered tool calls, and report failures
without throwing.

### `mcp`

JSON-RPC 2.0 codec plus `McpClient` with `McpTransport` effect:
`initialize`, `list_tools`, `call_tool`, and `to_agent_tool_result` mapping to
`agent_core.ToolResult`. See [MCP / JSON-RPC profile](protocols/mcp-jsonrpc.md).

### `js_engine` and `codemode`

`js_engine` is an extracted pure-Blood JavaScript runtime with an offline host
shim and configurable deadline/heap limits. `codemode` drives it through a JS
prelude and host callback bridge, exposes tool calls, globals, discovery
globals, result JSON, and an `agent_core.ToolRuntime` wrapper. See
[Codemode runtime protocol](protocols/codemode-runtime-protocol.md).

### `env`

`ExecutionEnv` is a shareable effect for path resolution, file operations,
temporary files, scripted/remote `exec`, and cleanup. `EnvTransport` exchanges
encoded frames. Layers:

- `ExecutionEnv.Memory(MemoryEnvOptions)` — deterministic virtual tree and
  scripted `exec`.
- `EnvTransport.InMemory` — runs `daemon_exchange` against an inner
  `ExecutionEnv`.
- `ExecutionEnv.Remote(RemoteEnvOptions)` — protocol client wrapping an inner
  `ExecutionEnv` and using `EnvTransport`.

See [Env wire protocol v1](protocols/env-wire-protocol.md) and
[`packages/env/README.md`](../packages/env/README.md).

## Runtime flows

### Agent turn

1. Caller invokes `Agent.prompt_text` / `Agent.continue` / `Agent.resume`.
2. Loop prepares context (`ContextPolicy.transform`/`to_llm`) and a
   `ModelRequest`.
3. `Model.stream` emits chunks: `MessageStart` before the first delta, live
   `MessageUpdate` events while streaming, `MessageEnd` on completion. State
   advances as events fire.
4. Assistant tool calls are prepared as a batch via `ToolRuntime.prepare`.
   `BeforeToolCall` hooks may allow, block, override, or request approval.
5. If any call requires approval, the loop emits `ApprovalRequired` and
   `AgentPaused`, emits no tool executions for the batch, and returns; approved
   resume re-runs hooks and continues. Denied/expired calls become error tool
   results.
6. Allowed calls execute (sequential or parallel via `std.tasks`) with
   `ToolExecutionStart`/`Update`/`End` events; results are appended in source
   order; `AfterToolCall` hooks may override fields.
7. Loop repeats until no tool calls or a terminating hook result; emits
   `TurnEnd`/`AgentEnd`.

### Network provider call

`Agent` (`agent_core.ModelBridge` in `ai`) → `ai.Models` dispatch → provider
adapter builds JSON request → `ai.Transport.stream_sse` (HTTP or Faux) →
incremental SSE payload parser → `AssistantEvent`s → `ModelChunk`s /
`AssistantMessage` → agent events.

### Codemode run

Caller configures `CodemodeOptions` → optional source `// @options` parse →
JS prelude init → evaluate async function body in `js.Runtime` (deadline/heap
limit) → JavaScript awaits tools/globals → Blood loop reads pending requests and
executes allowed tools through `ToolRuntime` or globals through host callback →
result snapshot → `CodemodeResult` (or JSON via `codemode_result_to_json`).

### Remote env exchange

`ExecutionEnv.Remote` resolves paths using cached `hello` metadata, encodes a
request frame, sends it through `EnvTransport`, and maps the response frame to
`Result`/`FileError`/`ExecutionError`. `EnvTransport.InMemory` feeds the same
frame to `daemon_exchange`, which dispatches to the inner `ExecutionEnv`.

## Error model

- `agent_core.AgentError` — tool/model/hook/loop failures; converted to error
  assistant messages or tool results at boundaries where the reference contract
  expects a message.
- `ai.AiError` — transport/HTTP/provider parsing failures; provider functions
  return error streams (`stop_reason == .Error`, `error_message` set).
- `schema.SchemaError` — validation diagnostics with JSON Pointer path and
  keyword.
- `assistant` codecs return `Option`/typed errors and validate status names; MCP
  errors use `McpError { code, message }`.
- `codemode.CodemodeError { kind, message }` — kinds `source`, `syntax`,
  `runtime`, `timeout`, `memory`, `deadlock`, `config`, `internal`.
- `env.FileError` / `env.ExecutionError` / `env.EnvError` — wire-mapped error
  codes documented in the env protocol.

## Testing and verification

Workspace commands:

```sh
blood check
blood test
blood lint
```

Tests use deterministic in-memory/scripted layers and must not access the
network or host filesystem/process state except explicit test temp resources.
The `env` package uses in-memory transport; `ai` uses `Transport.Faux`;
`codemode` uses the offline JS engine; `agent_core` uses scripted models, tools,
queues, and deterministic tasks.

## Security boundaries

- Tool execution authorization, approvals, and audit belong to the host via
  `ToolRuntime`, `AgentHooks`, `ToolPolicy`, and `ApprovalGate`.
- Codemode is an in-process JS sandbox with limits and explicit tool capabilities;
  it is not an OS process/container isolation boundary.
- Env `Memory`/`Remote` layers perform no host I/O; `EnvTransport` is
  host-supplied and must authenticate/encrypt (for example over SSH) and enforce
  remote policy.
- Network providers rely on Blood `http`/TLS; credentials must be supplied via
  `Auth` layers and never committed.
- See [SECURITY.md](../SECURITY.md) for reporting and limitations.
