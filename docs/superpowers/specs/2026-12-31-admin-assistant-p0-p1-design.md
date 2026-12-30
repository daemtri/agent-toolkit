# 后台智能助手 P0/P1 设计（Blood 原生）

日期：2026-12-31

## 目标

在现有 `agent_core` + `ai` 之上补齐后台智能助手的 P0/P1 基础：
- JSON Schema 参数校验（工具安全执行）
- 会话/运行持久化抽象与内存实现
- Skills / 工具策略 / 审批标记 / 审计
- Telemetry span/metrics 基础
- 轻量 evals runner
- MCP 客户端核心
- 面向 Web 的事件转发与桥接约定

## 非目标

- 不移植 `chord`、`tui`、`coding-agent` CLI、`env` 远程 daemon
- 不实现完整 MySQL schema（由后台 app 实现 `SessionStore` layer）
- 不实现完整 JSON Schema 2020-12 所有关键字；实现工具参数常用核心子集

## 架构

新增独立包，避免继续膨胀 `ai`/`agent-core`：

- `packages/schema`（名 `schema`）：JSON Schema 核心校验器，返回 `SchemaError` 路径列表
- `packages/assistant`（名 `assistant`）：复用 `agent_core`/`ai`/`schema`
  - `SessionStore` 服务 + `Memory` layer，会话/消息/运行/审批记录与 JSON 编解码
  - `Skill` / `SkillCatalog.Static`：技能定义与 prompt/tool 过滤
  - `ToolPolicy` 服务 + `AllowList`/`Static` layer、`AuditLog` 服务 + `Memory` layer
  - `validate_tool_arguments` 校验函数
- `packages/telemetry`（名 `telemetry`）：span/metrics 服务与内存实现
- `packages/evals`（名 `evals`）：确定性 eval 运行器，对 `agent_core` 运行用例
- `packages/mcp`（名 `mcp`）：JSON-RPC 2.0 消息、MCP 工具调用客户端核心与内存传输
- 流式桥接：在 `packages/assistant` 提供 `EventForwarder` / `AgentEventSink` 约定与
  `AgentEvents` 转发辅助，便于后台 app 接 SSE/WebSocket

## 关键接口

- `schema.validate(schema: std.json.Value, value: std.json.Value) -> Vec<SchemaError>`
- `assistant.SessionStore`：`save_session` / `load_session` / `append_message` /
  `save_run` / `list_sessions`；`SessionStore.Memory`
- `assistant.Skill`：`name/description/instructions/allowed_tools`；
  `SkillCatalog.Static`；`Skill.apply_prompt` / `Skill.allows_tool`
- `assistant.ToolPolicy`：`authorize(tool_name: str) -> bool`；
  `ToolPolicy.AllowAll` / `ToolPolicy.AllowList`
- `assistant.AuditLog`：`record(event: AuditEvent)`；`AuditLog.Memory`
- `telemetry`：`TelemetrySpan` / `Metrics` 服务与内存实现
- `mcp`：JSON-RPC 请求/响应编解码、`InMemoryTransport`、`McpClient` 的
  `initialize` / `list_tools` / `call_tool`
- `agent_core.AgentEvents` 转发层：`assistant.ForwardEvents` 将事件写入
  `EventQueue`（`Vec<AgentEvent>`），供后台 SSE/WS 消费

## 验证

所有新包通过 `blood check`、`blood test`、`blood lint`，测试全部使用确定性
Faux/内存层，不访问外网。
