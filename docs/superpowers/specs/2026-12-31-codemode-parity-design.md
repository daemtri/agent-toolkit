# Codemode 剩余能力补齐设计（Blood 原生）

日期：2026-12-31

## 目标

在 `packages/js-engine` 和 `packages/codemode` 核心之上补齐：
- 可跨 worker 使用的 `CodemodeGlobals` 服务与隔离执行入口
- 工具目录发现、BM25 风格排序与 `api/searchTools/describeTool/describeNamespace` 发现能力
- 结果 JSON 序列化和 `agent_core.ToolRuntime` 封装层（把 codemode 暴露为一个 Agent 工具）
- 对应测试和 README

## 非目标

- 不实现远程 Cloudflare Durable Object 或独立可执行子进程 worker；worker 隔离通过
  `std.tasks.Tasks`（生产传 `PoolTasks`）完成
- 不移植完整 pi discovery 的预算裁剪/别名/延迟命名空间语义；实现常用目录、
  搜索、描述和预算截断子集
- 不改变现有 `run_codemode` / `run_codemode_with` 行为

## 设计

### 1. CodemodeGlobals 与 worker 隔离

- `packages/codemode/globals.blood`
  - `pub shareable service CodemodeGlobals { fn call(name: str, args_json: str) -> Result<str, str>; }`
  - `pub layer CodemodeGlobals.Empty: CodemodeGlobals`（全部返回 “no host handler”）
  - `pub fn run_codemode_effect(source, options) -> CodemodeResult needs { ToolRuntime, CodemodeGlobals }`
- `packages/codemode/isolated.blood`
  - `pub fn run_codemode_isolated(source, options) -> CodemodeResult needs { ToolRuntime, CodemodeGlobals, std.tasks.Tasks }`
  - 通过 `std.tasks.par_map` 单任务在 worker 上调用 `run_codemode_effect`；`PoolTasks`
    提供真实线程隔离，测试可用 `Tasks.Deterministic` 确定性执行。

### 2. 发现与排序

- `packages/codemode/discovery.blood`
  - `CodemodeNamespace { name, description, instructions }`
  - `CodemodeCatalog { tools: Vec<CodemodeTool>, namespaces: Vec<CodemodeNamespace> }`
  - `discovery_globals() -> Vec<CodemodeGlobal>` 生成 `api`、`searchTools`、
    `describeTool`、`describeNamespace` 四个 spread 全局
  - `rank_codemode_tools(catalog, query, limit) -> Vec<str>`：
    词元覆盖优先、精确名/本地名加分、name 权重 3、namespace 0.5、description/
    parameters 文本 TF 权重；稳定排序
  - `search_codemode_tools`、`discover_codemode(catalog, global, args_json)`
  - `render_codemode_catalog_section(catalog, budget_tokens) -> str`
  - `run_codemode_with_catalog(source, options, catalog) -> CodemodeResult` 自动
    注入 discovery globals 并桥接 `discover_codemode`

### 3. Agent 工具封装

- `packages/codemode/result_json.blood`：`codemode_result_to_json(result) -> str`
- `packages/codemode/agent_tool.blood`
  - `pub fn codemode_tool_spec(tool_name, options) -> agent_core.ToolSpec`，描述含
    `render_codemode_declarations`
  - `pub layer CodemodeToolRuntime(tool_name, options): agent_core.ToolRuntime needs { agent_core.ToolRuntime, CodemodeGlobals }`
    - `specs`：转出内部工具 + 替换/追加 codemode 工具
    - `prepare`：内部工具委托；codemode 校验 `{"code": string}`
    - `execute`：内部工具委托；codemode 调用 `run_codemode_effect`，输出
      `ToolResult`（text/image content + structured JSON；失败 `is_error=true`）

## 验证

`blood check`、`blood test`、`blood lint` 全部通过；不访问外网。
