# Codemode Runtime Protocol

Version: runtime v1 (internal Blood host bridge)
Implementation: `packages/codemode` (`codemode.blood`, `prelude.blood`,
`declarations.blood`, `discovery.blood`, `result_json.blood`, `agent_tool.blood`,
`globals.blood`, `isolated.blood`)

Codemode runs model-written JavaScript in the embedded `js_engine` runtime and
bridges tool/global calls to Blood. This document describes the source contract,
JavaScript environment, host-call protocol, result schema, discovery globals,
and limits.

## 1. Source contract

The script input is the **body of an async function**. `return` and top-level
`await` both work. The runtime wraps the body as:

```javascript
(async function() {
  try {
    const __cmValue = await (async function() {
      /* source */
    })();
    __cmComplete(true, __cmValue, '', '');
  } catch (__cmErr) {
    /* exit() or error completion */
  }
})();
```

Optional first line:

```js
// @options: {"timeout_ms": 30000, "max_output_tokens": 2000}
```

- The line must be the first line; it is replaced by an empty line to preserve
  line numbers.
- JSON must be an object with only `timeout_ms` and/or `max_output_tokens`,
  both positive integers, and actual script code must follow.
- Empty source, malformed/unknown options, non-positive values, options on later
  lines, and options without code are `source` errors.
- Source options override `CodemodeOptions.timeout_ms` and
  `max_output_tokens` for that run.

## 2. JavaScript environment

The prelude defines the `tools`, `ALL_TOOLS`, `console`, `text`, `image`,
`exit`, `store`, `load` globals and configured custom globals.

| Global | Behavior |
|---|---|
| `tools.<name>(args)` / `tools["raw-name"](args)` | Returns a Promise; JSON-serializes `args` (default `{}` if omitted/undefined), queues a pending tool request for the Blood host. Raw names and sanitized identifiers (`to_codemode_identifier`: non-identifier chars → `_`, leading digit prefixed `_`) map to the same function; names are frozen. |
| `ALL_TOOLS` | Frozen array of `{name, description}` using sanitized identifiers. |
| Configured globals | `foo(args)` or frozen `namespace.member(args)` returns a Promise. With `spread: true`, all call arguments become a JSON array. Names are validated host-side as identifiers or `namespace.member`, cannot shadow built-ins, and cannot conflict plain-vs-namespace. |
| `text(value)` | Appends non-console text output. Strings pass through; other values serialize via JSON (`JSON.stringify`) or `String`. Enforces output character limit. |
| `image(input)` | Appends image output from a `data:` base64 URL or `{data, mimeType|mime_type}` block (default MIME `image/png`); rejects non-data URLs and empty blocks. Enforces output character limit. |
| `console.log/info/warn/error/debug(...)` | JSON/string-joins arguments with spaces and appends text output with `console: true`; frozen object. |
| `store(key, value)` | Stores JSON value in the script store; `undefined` deletes. Per-value limit 256 KiB (`262144` chars of JSON), total 1 MiB (`1048576` chars); throws `RangeError`/`TypeError` on limit or non-JSON values. Writes are reported in `storeWrites` on success. |
| `load(key)` | Returns a JSON clone of the stored value or `undefined`. |
| `exit()` | Throws an internal exit marker; script completes successfully immediately, keeps output/store writes, and ignores unresolved pending calls. |

No timers, `fetch`, `process`, `require`, filesystem, browser DOM, or module
loader helpers are exposed by codemode; reach host capabilities through
configured tools/globals.

## 3. Host bridge (`__cmHostCall`)

The prelude installs a non-writable, non-enumerable `__cmHostCall(requestJson)`
function used only by the Blood host loop. `requestJson` is a JSON object; the
operation is selected by `op`.

| `op` | Request JSON | Response |
|---|---|---|
| `init` | `{op:"init", maxOutputChars, tools:[{name,description}], globals:[{name,spread}], store:{key:value}}` | `"ok"` |
| `state` | `{op:"state"}` | JSON `{settled: bool, pending: u64}` |
| `next` | `{op:"next"}` | JSON pending request, or empty string if none |
| `resolve` | `{op:"resolve", id:"r1", resultJson:"..."}` | `"ok"` |
| `reject` | `{op:"reject", id:"r1", message:"..."}` | `"ok"` |
| `snapshot` | `{op:"snapshot"}` | JSON snapshot (see §4) |

Pending tool/global request shape:

```json
{"id":"r1","target":"tool","name":"echo","argsJson":"{\"text\":\"hi\"}"}
```

- `id` is `"r"` followed by a monotonically increasing counter.
- `target` is `"tool"` for `tools.*` calls and `"global"` for configured globals.
- `argsJson` is the JSON text produced when the call was created.
- `resolve.resultJson` must be JSON text; the prelude parses it and resolves the
  Promise. `reject.message` rejects with `Error(message)`.

### Blood-side dispatch loop

1. Validate source options and build the `init` request (including tool/global
   metadata, initial store JSON, and output character budget
   `max_output_tokens * 4` with overflow clamp).
2. Create `js.Runtime`, set heap limit and deadline, evaluate prelude, invoke
   `init`, then evaluate wrapped source.
3. Loop: run JS jobs; call `state`; if settled, stop. Otherwise call `next`; an
   empty pending result reports a `deadlock` error.
4. For `target == "global"`: verify the global name is in `options.globals`;
   call the host `on_global(name, args_json) -> Result<str, str>`; resolve with
   returned JSON text or reject with error message. Global calls are not
   recorded in `result.calls`.
5. For `target == "tool"`: verify name is in `options.tools`; create an
   `agent_core.ToolCall` with id `codemode-<n>`; call
   `ToolRuntime.prepare(call)` then `ToolRuntime.execute(0, call, args)`.
   - Prepare/execute failures and `ToolResult.is_error == true` reject the
     pending Promise and append a failed `CodemodeCall`.
   - Successful results resolve with `structured_content` JSON if present,
     otherwise a JSON-quoted text content string; append a successful call.
6. After settlement, call `snapshot`, parse outputs/value/store writes/error,
   and convert JS runtime termination into `timeout` or `memory` errors.

Request ids for tool execution start at `codemode-1` and increment.

## 4. Result schema

`CodemodeResult`:

```blood
CodemodeResult {
    ok: bool,
    value_json: Option<str>,
    output: Vec<CodemodeOutput>,       // Text { text, console } | Image { data, mime_type }
    calls: Vec<CodemodeCall>,           // tool_name, arguments_json, ok, result_json, error_message
    store_writes: CodemodeStoreWrites,  // set: Vec<(key, json)>, delete: Vec<key>
    error: Option<CodemodeError>,       // kind, message
}
```

`codemode_result_to_json(result)` serializes one JSON object with camelCase
multi-word keys:

```json
{
  "ok": true,
  "value": {"answer": 42},
  "error": null,
  "output": [
    {"type":"text","text":"hello","console":false},
    {"type":"image","data":"...","mimeType":"image/png"}
  ],
  "calls": [
    {
      "toolName": "echo",
      "argumentsJson": "{\"text\":\"hi\"}",
      "ok": true,
      "result": "echoed",
      "errorMessage": null
    }
  ],
  "storeWrites": {"set": {"counter": 6}, "delete": ["old"]}
}
```

- `value` is the parsed JSON value of the returned value, or `null` when absent.
- `error` is `{"kind": "...", "message": "..."}` or `null`.
- Failed executions report empty `store_writes`.
- Error kinds: `source`, `syntax`, `runtime`, `timeout`, `memory`, `deadlock`,
  `config`, `internal`.
- Tool/global configuration errors (duplicate names, invalid global identifier,
  reserved built-ins, namespace conflict, missing tool name) are `config` errors.

## 5. Discovery protocol

`discovery_globals()` defines four spread globals backed by
`discover_codemode(catalog, global_name, args_json) -> Result<str, str>`; the
result is JSON text (and errors are rejected Promise values):

| Global | Arguments (JSON array) | JSON result |
|---|---|---|
| `api` | none → all declarations; strings (`tool`/`namespace`); or `{query,limit}` object → ranked sample declarations | JSON-encoded string of formatted declarations |
| `searchTools` | `query` string or `{query, limit, namespace}` object (limit default 8) | array of `{name, description, declaration}` |
| `describeTool` | tool name (raw or sanitized) | JSON-encoded string of tool declaration/documentation sample |
| `describeNamespace` | namespace name | `{name, description, instructions, tools: [{name, description, declaration}]}` |

- `CodemodeNamespace { name, description, instructions }`
  (`new`, `with_instructions`).
- `CodemodeCatalog { tools: Vec<CodemodeTool>, namespaces: Vec<CodemodeNamespace> }`
  (`new`).
- Ranking (`rank_codemode_tools(catalog, query, limit) -> Vec<str>`):
  1. exact raw/sanitized/local-name match,
  2. query-term coverage,
  3. BM25-style score (name weight 3, namespace text 0.5, description and
     parameter/output schemas with TF/length normalization; local-name all-term
     bonus),
  4. stable original order for ties.
  Empty query, zero limit, or no matching terms return empty.
- `search_codemode_tools` returns the ranked `CodemodeTool` records.
- `render_codemode_catalog_section(catalog, budget_tokens)` always lists names;
  descriptions are included while approximate `budget_tokens * 4` characters
  allow.
- `run_codemode_with_catalog(source, options, catalog)` adds missing discovery
  globals to `options.globals` and routes them to `discover_codemode`. Discovery
  calls are host globals, not recorded in `calls`.

## 6. Worker isolation and Agent wrapper

- `CodemodeGlobals` is a shareable service:
  `call(name, args_json) -> Result<str, str>`; `CodemodeGlobals.Empty` rejects
  all globals with “Global <name> has no host handler”.
- `run_codemode_effect(source, options) -> CodemodeResult needs { ToolRuntime, CodemodeGlobals }`
  resolves globals through the service.
- `run_codemode_isolated(source, options) -> CodemodeResult needs { ToolRuntime, CodemodeGlobals, std.tasks.Tasks }`
  runs one `std.tasks.par_map` task calling `run_codemode_effect`; with
  `std.tasks.PoolTasks` this is a worker thread, with
  `std.tasks.Tasks.Deterministic` it runs inline for tests. Layers/services must
  be shareable/thread-safe. This is task-level isolation, not an OS process or
  container boundary.
- `codemode_tool_spec(tool_name, options) -> agent_core.ToolSpec` builds a tool
  spec requiring a string `code` argument, with declarations embedded in the
  description.
- `CodemodeToolRuntime(tool_name, options): agent_core.ToolRuntime needs { agent_core.ToolRuntime, CodemodeGlobals }`
  wraps an inner runtime: `specs()` adds the codemode tool (replacing an inner
  spec with the same name); `prepare` delegates other tools and validates JSON
  arguments with a non-empty string `code` (label `Code mode`); `execute`
  delegates other tools, runs `run_codemode_effect` for codemode, returns text/
  image content plus structured result JSON in `details`/`structured_content`,
  sets `is_error` on failure, and nested tool calls use the underlying runtime.

## 7. Limits and security

- Execution is limited by `timeout_ms` (`Runtime.set_deadline`), heap limit
  (`Runtime.set_heap_limit`, default 64 MiB in `CodemodeOptions.default`), and
  approximate output budget `max_output_tokens * 4` characters (default 16k
  output tokens). Oversized output raises `RangeError` and becomes a runtime/
  timeout error as appropriate.
- Script errors become `runtime` (or `syntax` for `SyntaxError`); runtime
  termination becomes `timeout` or `memory`; unresolved pending Promises are
  `deadlock`.
- Tool calls are re-validated host-side against `options.tools` in addition to
  the JS prelude, then go through `ToolRuntime.prepare`/`execute` so host policy,
  schema validation, approval, and audit layers apply.
- `codemode` declares an empty `ffi` block because Blood 0.0.27 requires the
  package `.Ffi` capability for layers whose call graph reaches the JS engine's
  memory-limit RSS sampling (`std.perf.rss_bytes`).
- `js_engine` declares `caps: []`; the runtime is offline with no host I/O.
- For untrusted code, run inside a separate process/container as well as
  codemode's limits and capability allow-lists.
- Reference: codemode concepts follow pi's codemode documentation and runtime
  behavior; see [`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md).
