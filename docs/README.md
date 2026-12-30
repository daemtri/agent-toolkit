# Documentation

`agent-toolkit` is a Blood-native implementation inspired by
[pi](https://github.com/earendil-works/pi). This directory is the entry point for
project documentation, architecture, and wire/runtime protocol references.

## Guides

- [Project README](../README.md) — overview, package table, quick verification
- [Architecture](architecture.md) — effects, package topology, runtime flows,
  error model, testing, and security boundaries
- [Protocols](protocols/README.md) — versioned protocol references:
  - [Env wire protocol v1](protocols/env-wire-protocol.md)
  - [Codemode runtime protocol](protocols/codemode-runtime-protocol.md)
  - [MCP / JSON-RPC client profile](protocols/mcp-jsonrpc.md)
  - [AI streaming and provider profile](protocols/ai-streaming.md)
  - [Agent runtime events and approvals](protocols/agent-runtime.md)
- [Security policy](../SECURITY.md)
- [Contributing](../CONTRIBUTING.md)
- [License](../LICENSE) and [third-party notices](../THIRD-PARTY-NOTICES.md)

## Package docs

- [`agent_core`](../packages/agent-core/README.md)
- [`ai`](../packages/ai/README.md)
- [`schema`](../packages/schema/README.md)
- [`assistant`](../packages/assistant/README.md)
- [`telemetry`](../packages/telemetry/README.md)
- [`evals`](../packages/evals/README.md)
- [`mcp`](../packages/mcp/README.md)
- [`js_engine`](../packages/js-engine/README.md)
- [`codemode`](../packages/codemode/README.md)
- [`env`](../packages/env/README.md)

## Design history

The files under [`superpowers/specs/`](superpowers/specs/) and
[`superpowers/plans/`](superpowers/plans/) are historical design and
implementation records created while building the workspace. They explain the
reasoning behind the current packages and are not normative protocol references;
where they disagree with code or the protocol docs above, code and the protocol
docs take precedence.

## Documentation conventions

- Protocol documents are versioned and describe wire/JSON behavior, error
  mapping, compatibility, and security expectations.
- Package READMEs cover purpose, public API/effects, a minimal example, limits,
  and a link to the root license/attribution notices.
- Tests are deterministic and offline; documentation should not instruct users
  to commit credentials or rely on external service availability.
- Attribution and third-party licenses are maintained in
  [`THIRD-PARTY-NOTICES.md`](../THIRD-PARTY-NOTICES.md).
