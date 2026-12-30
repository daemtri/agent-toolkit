# Admin Assistant P0/P1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** 为后台智能助手补齐 schema 校验、会话/技能/工具策略/审计、telemetry、evals 和 MCP 核心能力。

**Architecture:** 新增 `packages/schema`、`packages/assistant`、`packages/telemetry`、`packages/evals`、`packages/mcp`；复用现有 `agent_core`、`ai` 的效应与 layer 风格。

**Tech Stack:** Blood 0.0.23（std + workspace 包）；测试用确定性内存 layer。

**Spec:** `docs/superpowers/specs/2026-12-31-admin-assistant-p0-p1-design.md`

## Global Constraints

- 全部新包属于 workspace `packages/*`，命名空间与包名一致（`schema` / `assistant` / `telemetry` / `evals` / `mcp`）
- 不引入 Bun-only API，不修改已有 `agent_core`/`ai` 行为（只增不改）
- 完成后 `blood check`、`blood test`、`blood lint` 全通过

## Review Focus

- 工具参数校验必须覆盖缺失必填字段、错误类型、枚举、额外字段和嵌套对象路径
- 会话持久化序列化往返不能丢消息/工具结果/错误字段
- Skill 的 allowed_tools 过滤和 ToolPolicy 必须拒绝未授权工具
- MCP/telemetry 内存层需线程安全且测试可重复
- 所有新增公开接口必须有测试覆盖

---

### Task 1: `schema` JSON Schema 校验包

**Files:** `packages/schema/package.blood`, `packages/schema/schema.blood`, `packages/schema/schema_tests.blood`

**Interfaces:** `SchemaError { path, keyword, message }`; `validate(schema: std.json.Value, value: std.json.Value) -> Vec<SchemaError>`; `validate_text(schema_text: str, value_json: str) -> Vec<SchemaError>`

- [x] 写测试：类型校验、required、additionalProperties、enum、minimum、nested path
- [x] 实现校验器核心（type/object/properties/required/additionalProperties/items/enum/minimum/maximum/minLength/maxLength）
- [x] `blood check && blood test`，commit

### Task 2: `assistant` 会话、技能、工具策略与审计

**Files:** `packages/assistant/package.blood`, `packages/assistant/session.blood`, `packages/assistant/skills.blood`, `packages/assistant/policy.blood`, `packages/assistant/events.blood`, `packages/assistant/assistant_tests.blood`

- [x] `SessionStore` 服务 + `SessionStore.Memory`（保存/加载会话、消息追加、运行记录）+ JSON 编解码测试
- [x] `Skill` / `SkillCatalog.Static` / prompt 组合 / allowed_tools 过滤测试
- [x] `ToolPolicy.AllowAll` / `ToolPolicy.AllowList`、`ToolPolicy.Deny` 测试
- [x] `AuditLog.Memory` 记录/读取/清空测试
- [x] `validate_tool_arguments(schema_text, args_json)` 复用 `schema` 测试
- [x] `EventQueue` + `AgentEvents.Forward`（将 `agent_core.AgentEvent` 收集到队列）测试
- [x] `blood check && blood test`，commit

### Task 3: `telemetry` spans/metrics

**Files:** `packages/telemetry/package.blood`, `packages/telemetry/telemetry.blood`, `packages/telemetry/telemetry_tests.blood`

- [x] `TelemetrySpan`、`Metrics` 服务 + `Telemetry.Memory` / `Metrics.Memory` 测试
- [x] `blood check && blood test`，commit

### Task 4: `evals` 轻量评测 runner

**Files:** `packages/evals/package.blood`, `packages/evals/evals.blood`, `packages/evals/evals_tests.blood`

- [x] `EvalCase` / `EvalResult` / `run_eval`：基于 `agent_core.Agent` + Faux/脚本 layer 断言输出和工具调用
- [x] 测试通过/失败用例
- [x] `blood check && blood test`，commit

### Task 5: `mcp` 客户端核心

**Files:** `packages/mcp/package.blood`, `packages/mcp/jsonrpc.blood`, `packages/mcp/mcp.blood`, `packages/mcp/mcp_tests.blood`

- [x] JSON-RPC 2.0 请求/响应/错误编解码测试
- [x] `InMemoryTransport` + `McpClient` 的 `initialize` / `list_tools` / `call_tool`
- [x] 工具结果映射与错误处理测试
- [x] `blood check && blood test`，commit

### Task 6: 收尾

- [x] 更新 README（根/新包）
- [x] `blood check && blood test && blood lint` 全通过并 commit
