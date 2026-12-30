# agent-toolkit (Blood workspace)

Blood-native building blocks for agent applications:

- `packages/agent-core` (`agent_core`) — effect-driven agent loop, tools, hooks, queues, cancellation
- `packages/ai` (`ai`) — provider adapters, streaming SSE, auth/OAuth, model catalog, images, classifier
- `packages/schema` (`schema`) — JSON Schema validation for tool arguments
- `packages/assistant` (`assistant`) — sessions, skills, tool policy, audit log, agent event forwarding
- `packages/telemetry` (`telemetry`) — telemetry spans and metrics effects with in-memory layers
- `packages/evals` (`evals`) — deterministic eval runner over `agent_core`
- `packages/mcp` (`mcp`) — JSON-RPC 2.0 codecs and MCP client core with in-memory transport

## Verify

```sh
blood check
blood test
blood lint
```
