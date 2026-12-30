# agent-toolkit

本项目是基于 [pi](https://github.com/earendil-works/pi) 参考实现、使用
[Blood](https://github.com/anomalyco/blood) 语言原生设计与实现的 **Blood 版 agent
工具集**。

This is a Blood-language implementation of the agent toolkit concepts from
[pi](https://github.com/earendil-works/pi), designed natively with Blood's
algebraic effects, `service`/`layer` boundaries, typed failures, and ownership
model.

> `agent-toolkit` is an independent project and is **not affiliated with,
> sponsored by, or endorsed by** Earendil Inc. or the pi maintainers. See
> [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for attribution, licenses,
> and trademark notes.

## Overview

The workspace provides composable Blood packages for building agent
applications: an effect-driven agent loop, provider adapters with SSE streaming,
schema validation, session/approval/skill/policy/audit primitives, telemetry,
deterministic evals, an MCP client core, an embedded JavaScript runtime for
codemode orchestration, and a remote-capable execution environment protocol.

Design highlights:

- External boundaries are Blood effects (`service` / `layer` / `needs` /
  `provide`): models, tools, events, hooks, transports, stores, telemetry, and
  execution environments can be replaced by deterministic test layers.
- Expected failures are typed (`Result` / `fails`), with provider and remote
  errors mapped to normal result/error events at API boundaries.
- Tests are deterministic and offline: Faux, Scripted, Memory, and Deterministic
  layers are used instead of real network calls or host state.
- Packages declare minimal capabilities: `js_engine` and `env` use `caps: []`.

## Packages

| Package | Namespace | Description | Docs |
|---|---|---|---|
| [`packages/agent-core`](packages/agent-core) | `agent_core` | Effect-driven agent loop, live model streaming, tool batches, hooks, queues, cancellation, approvals | [README](packages/agent-core/README.md) · [runtime protocol](docs/protocols/agent-runtime.md) |
| [`packages/ai`](packages/ai) | `ai` | Provider adapters, incremental SSE streaming, auth/OAuth, model catalog, images, classifiers, telemetry | [README](packages/ai/README.md) · [AI protocol](docs/protocols/ai-streaming.md) |
| [`packages/schema`](packages/schema) | `schema` | JSON Schema validation for tool arguments and structured configuration | [README](packages/schema/README.md) |
| [`packages/assistant`](packages/assistant) | `assistant` | Sessions, approvals, skills, tool policy, audit log, event queue forwarding | [README](packages/assistant/README.md) · [runtime protocol](docs/protocols/agent-runtime.md) |
| [`packages/telemetry`](packages/telemetry) | `telemetry` | Span and metric effects with in-memory layers | [README](packages/telemetry/README.md) |
| [`packages/evals`](packages/evals) | `evals` | Deterministic eval runner over `agent_core` | [README](packages/evals/README.md) |
| [`packages/mcp`](packages/mcp) | `mcp` | JSON-RPC 2.0 codecs and MCP client core with in-memory transport | [README](packages/mcp/README.md) · [MCP profile](docs/protocols/mcp-jsonrpc.md) |
| [`packages/js-engine`](packages/js-engine) | `js_engine` | Extracted pure-Blood JavaScript engine (MIT) with offline host shim | [README](packages/js-engine/README.md) |
| [`packages/codemode`](packages/codemode) | `codemode` | Sandboxed JS tool orchestration, host bridge, discovery, result JSON, Agent wrapper | [README](packages/codemode/README.md) · [runtime protocol](docs/protocols/codemode-runtime-protocol.md) |
| [`packages/env`](packages/env) | `env` | Execution environment effect, memory layer, binary frame protocol, daemon dispatcher, remote client | [README](packages/env/README.md) · [wire protocol](docs/protocols/env-wire-protocol.md) |

## Documentation

- [Documentation index](docs/README.md)
- [Architecture](docs/architecture.md)
- [Protocols](docs/protocols/README.md):
  - [Env wire protocol v1](docs/protocols/env-wire-protocol.md)
  - [Codemode runtime protocol](docs/protocols/codemode-runtime-protocol.md)
  - [MCP / JSON-RPC client profile](docs/protocols/mcp-jsonrpc.md)
  - [AI streaming and provider profile](docs/protocols/ai-streaming.md)
  - [Agent runtime events and approvals](docs/protocols/agent-runtime.md)
- [Security policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md)

Historical design and plan records live under [`docs/superpowers/`](docs/superpowers/).

## Requirements and verification

- Blood 0.0.27 (dependencies are pinned in `package.lock`; workspace members in
  `workspace.blood`)
- No network access is needed to run the test suite

```sh
blood check
blood test
blood lint
```

## Security and limitations

- `agent_core`/`assistant` do not authenticate users or approve tools by
  themselves; hosts supply `ToolRuntime` policies, `ApprovalGate` decisions,
  and credential management.
- `codemode` provides an in-process JavaScript sandbox with deadline/heap/output
  limits and explicit tool/global allow-lists, not OS process isolation. Use a
  separate process/container for untrusted workloads.
- `env` implements the protocol, memory layer, and remote client abstraction;
  it does not include an SSH transport or daemon binary. Host-provided
  transports must authenticate/encrypt the channel and enforce remote policy.
- Live provider calls use Blood's `http`/TLS packages, which Blood marks
  pre-alpha/unaudited. Provider APIs and model catalogs are subject to each
  provider's terms and change independently.
- See [SECURITY.md](SECURITY.md) for details and reporting.

## License and attribution

- Project code and documentation: [MIT License](LICENSE), Copyright (c) 2026
  agent-toolkit contributors unless otherwise noted.
- Inspired by [pi](https://github.com/earendil-works/pi), Copyright (c) 2026
  Earendil Inc., MIT License.
- `packages/js-engine` is extracted from
  [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)
  under MIT License with additional third-party notices retained in that package.
- Blood toolchain and pinned packages are MIT-licensed by Anomaly.

Full license texts and compliance notes are in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Provider, model, and platform
names are trademarks of their respective owners and are used only for
identification and interoperability.
