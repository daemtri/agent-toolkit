# pi-ai Phase 1 设计（Blood 原生）

日期：2026-12-30
范围：参考 `packages/ai`，实现 Blood 原生 `pi_ai` 核心，不照搬 TypeScript。

## 目标

- 统一模型/消息/工具/流式事件类型与 `PiError`
- `Transport` / `Auth` / `FauxProvider` 效应与可替换 layer
- 协议实现：`openai-completions`、`openai-responses`、`anthropic-messages`、`faux`
- `Models` 注册表、常用 provider 静态目录、`stream_simple` / `complete_simple`
- `Auth.Static`、`Auth.Env`、`Auth.Empty`
- `Transport.Faux`（脚本响应）、`Transport.Http`（基于 `pkg/http`）
- `agent_core.Model` 适配 layer
- 单元测试覆盖事件映射、工具调用、usage/cost、错误、认证、目录与适配

## 非目标（Phase 1）

- OAuth / 浏览器登录 / device code
- Bedrock / Vertex / Azure / Google 协议
- 图片生成、分类器、telemetry、CLI
- 真实增量网络流（Transport 先采用请求-响应模型；事件流在响应解析后按协议顺序输出）

## 架构

```
packages/pi-ai/
├── types.blood              PiError、Model、Context、Message、Content、Tool、Usage、事件
├── services.blood           Transport、Auth、FauxProvider、探测服务
├── transport.blood          Transport.Faux + TransportProbe
├── transport_http.blood     Transport.Http（http.Client）
├── auth.blood               Auth.Static / Auth.Env / Auth.Empty
├── stream.blood             AssistantStream、StreamAccumulator、SSE 解析工具
├── faux.blood               Api.Faux 实现 + FauxProvider.Echo/Scripted
├── openai_completions.blood
├── openai_responses.blood
├── anthropic_messages.blood
├── models.blood             Models、provider 目录、dispatch
├── agent_bridge.blood       agent_core.Model layer
└── *_tests.blood
```

## 关键设计

- `Transport.send(req: TransportRequest) -> TransportResponse fails PiError`：请求-响应效应；
  `Transport.Http` 用 `http.Client`，`Transport.Faux` 按队列回放（并记录请求供断言）
- `Auth.api_key(provider: str) -> Option<str>`：`Auth.Static` / `Auth.Env`（读 `std.sys.Env`）
- 协议层统一通过 `StreamAccumulator` 生成 `AssistantEvent` 序列和最终 `AssistantMessage`；
  失败产生 `Error` 事件与 `stop_reason = .Error` 的最终消息，不向 `agent_core` 抛异常
- 请求使用 `std.json`/手工 JSON 序列化工具构造；响应使用 `std.json.Cursor`/`std.json.Value` 解析
- `Models` 持有 provider 列表，`stream_simple(model, context, options)` 按 `Api` 枚举分发
- `agent_core` 适配层把 `ModelRequest`/`ModelChunk` 与 `pi_ai` 的类型互转；
  通过 `agent_core.Model` 服务提供 `Stream` 拉动语义（将 pi-ai 事件序列增量返回）
