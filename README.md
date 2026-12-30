# agent-toolkit (Blood workspace)

本项目是参考 [pi](https://github.com/earendil-works/pi) 的实现、使用
[Blood](https://github.com/anomalyco/blood) 语言原生设计与实现的 **Blood 版 agent
工具集**。它不是 TypeScript 代码的逐行翻译，而是按 Blood 的代数效应、
`service`/`layer`、typed failure 和所有权模型重新设计。

This is a Blood-language implementation of the agent toolkit concepts from
[pi](https://github.com/earendil-works/pi), designed natively with Blood's
algebraic effects, `service`/`layer` boundaries, typed failures, and ownership
model rather than a line-by-line TypeScript translation.

## 包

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
