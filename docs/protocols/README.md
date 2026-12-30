# Protocols

Canonical protocol references for `agent-toolkit`. Protocol documents describe
observable wire/JSON contracts and compatibility expectations; package READMEs
describe the Blood APIs and layers that implement them.

| Protocol | Version/Profile | Reference | Implementation |
|---|---|---|---|
| Env wire protocol | v1 (synchronous request/response profile) | [env-wire-protocol.md](env-wire-protocol.md) | `packages/env/protocol.blood`, `daemon.blood`, `remote.blood`, `memory.blood` |
| Codemode runtime | Runtime v1 internal host bridge | [codemode-runtime-protocol.md](codemode-runtime-protocol.md) | `packages/codemode/prelude.blood`, `codemode.blood`, `discovery.blood`, `result_json.blood` |
| MCP client profile | JSON-RPC 2.0 / MCP `2025-03-26` subset | [mcp-jsonrpc.md](mcp-jsonrpc.md) | `packages/mcp/jsonrpc.blood`, `mcp.blood` |
| AI streaming/provider profile | Provider adapters (Chat Completions, Responses, Anthropic Messages, Gemini, Azure Responses) | [ai-streaming.md](ai-streaming.md) | `packages/ai/*.blood` |
| Agent runtime events/approvals | Blood-native runtime contract | [agent-runtime.md](agent-runtime.md) | `packages/agent-core/*.blood`, `packages/assistant/*.blood` |

## Compatibility and security notes

- Internal protocols are versioned independently from vendor APIs. Provider
  adapters follow publicly documented vendor APIs; vendor API changes may require
  adapter updates. Vendor names and APIs are subject to their owners' terms.
- Protocol docs define JSON field names and error behavior. Keep them in sync
  with code and tests when changing wire formats or public result structures.
- All transports that cross a machine or privilege boundary must be secured by
  the host (authentication, authorization, encryption, input validation, and
  resource limits). Do not expose `exec` or filesystem operations without
  authorization.
- Reference attribution and licenses are in
  [`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md); the project security
  model is in [`SECURITY.md`](../../SECURITY.md).
