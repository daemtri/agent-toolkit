# Codemode Remaining Capabilities Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 补齐 codemode 的 worker 隔离入口、目录发现/排序、结果序列化和 Agent ToolRuntime 封装层。

**Architecture:** 在 `packages/codemode` 新增 `globals.blood`、`isolated.blood`、`discovery.blood`、`result_json.blood`、`agent_tool.blood`，复用现有 JS 引擎 prelude/tool 桥与 `agent_core.ToolRuntime` 效应。

**Tech Stack:** Blood 0.0.27、workspace `agent_core` / `js_engine`、`std.tasks`、确定性测试。

**Spec:** `docs/superpowers/specs/2026-12-31-codemode-parity-design.md`

## Global Constraints

- 不访问外网；测试只使用 Faux/Scripted/Deterministic/内存 layer
- 保持现有 `run_codemode` / `run_codemode_with` 行为不变
- 完成后 `blood check`、`blood test`、`blood lint` 全通过

## Review Focus

- `CodemodeToolRuntime` 内层工具调用不能递归回自身；需测试 `codemode` 脚本调用 `echo` 只触发内层 ToolProbe
- 排序对精确工具名优先、查询词覆盖优先、无匹配返回空
- worker 隔离捕获数据需 `Shareable/Portable`；测试使用 Deterministic 且保留真实 PoolTasks 兼容签名
- 发现回调返回必须是 JSON 文本，可被 JS 解析；未知工具/命名空间返回错误并可被脚本捕获
- 结果序列化保留 value/error/output/calls/storeWrites

---

### Task 1: `CodemodeGlobals` 与 worker 隔离

**Files:** Create `packages/codemode/globals.blood`, `packages/codemode/isolated.blood`; Test `packages/codemode/isolated_tests.blood`

**Interfaces:** `CodemodeGlobals.call(name, args_json) -> Result<str, str>`; `CodemodeGlobals.Empty`; `run_codemode_effect(source, options) -> CodemodeResult`; `run_codemode_isolated(source, options) -> CodemodeResult`

- [x] 写测试：Empty globals 拒绝；自定义 globals layer 经 worker 入口调用工具 + global 成功
- [x] 实现 `CodemodeGlobals` 服务/layer 和 `run_codemode_effect`
- [x] 用 `std.tasks.par_map` 实现 `run_codemode_isolated`
- [x] `blood check && blood test`，commit

### Task 2: 发现与排序

**Files:** Create `packages/codemode/discovery.blood`; Test `packages/codemode/discovery_tests.blood`

**Interfaces:** `CodemodeNamespace`, `CodemodeCatalog`, `discovery_globals()`, `rank_codemode_tools()`, `search_codemode_tools()`, `discover_codemode()`, `render_codemode_catalog_section()`, `run_codemode_with_catalog()`

- [x] 写测试：BM25 排序（精确名/覆盖/limit/空查询）、searchTools/describeTool/describeNamespace/api JSON 回答、run_codemode_with_catalog 中脚本调用 discovery globals
- [x] 实现词元化、稳定排序、目录发现函数与 catalog section
- [x] 实现 `run_codemode_with_catalog` 自动注入 discovery globals
- [x] `blood check && blood test`，commit

### Task 3: 结果序列化与 Agent ToolRuntime 封装

**Files:** Create `packages/codemode/result_json.blood`, `packages/codemode/agent_tool.blood`; Test `packages/codemode/agent_tool_tests.blood`

**Interfaces:** `codemode_result_to_json(result) -> str`; `codemode_tool_spec(tool_name, options) -> agent_core.ToolSpec`; `CodemodeToolRuntime(tool_name, options): agent_core.ToolRuntime needs { agent_core.ToolRuntime, CodemodeGlobals }`

- [x] 写测试：result JSON 往返字段；封装层 specs 包含 codemode 工具；prepare 校验 code；execute 调用脚本+嵌套 echo 工具，再验证普通工具仍委托内层；失败结果 `is_error=true`
- [x] 实现 result JSON 编码
- [x] 实现 codemode tool spec 与 wrapper layer（内层委托、错误映射）
- [x] `blood check && blood test`，commit

### Task 4: 收尾

- [x] 更新 `packages/codemode/README.md`
- [x] `blood check && blood test && blood lint` 全通过
- [x] 勾选计划并 commit
