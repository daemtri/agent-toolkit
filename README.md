# agent-toolkit (Blood workspace)

Blood-native building blocks for agent applications:

- `packages/agent-core` (`agent_core`) — effect-driven agent loop, live model streaming, approval pause/resume, tools, hooks, queues, cancellation
- `packages/ai` (`ai`) — provider adapters, live SSE streaming, auth/OAuth, model catalog, images, classifier
- `packages/schema` (`schema`) — JSON Schema validation for tool arguments
- `packages/assistant` (`assistant`) — sessions, approvals, skills, tool policy, audit log, agent event forwarding
- `packages/telemetry` (`telemetry`) — telemetry spans and metrics effects with in-memory layers
- `packages/evals` (`evals`) — deterministic eval runner over `agent_core`
- `packages/mcp` (`mcp`) — JSON-RPC 2.0 codecs and MCP client core with in-memory transport
- `packages/js-engine` (`js_engine`) — extracted pure-Blood JS engine (MIT) with offline host shim
- `packages/codemode` (`codemode`) — sandboxed JS tool orchestration with output/store/tool bridge
- `packages/env` (`env`) — execution environment effect, memory layer, binary frame protocol, daemon dispatcher, and remote client

## Verify

```sh
blood check
blood test
blood lint
```
