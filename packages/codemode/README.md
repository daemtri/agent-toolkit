# codemode

Sandboxed JavaScript execution for model-written code that orchestrates injected
tools, backed by the pure-Blood engine in `packages/js-engine`.

Protocol reference:
[Codemode runtime protocol](../../docs/protocols/codemode-runtime-protocol.md).

## API

- `parse_codemode_source(source) -> CodemodeSource` (fails `CodemodeError`)
  - Optional first line `// @options: {"timeout_ms": 30000, "max_output_tokens": 2000}`
  - Replaced with an empty line to preserve line numbers
  - Rejects empty source, malformed JSON, unknown fields, non-positive values,
    options lines on later lines, and options without code
- `CodemodeOptions { timeout_ms, memory_limit_bytes, max_output_tokens, store, tools, globals }`
  - `CodemodeOptions.default()` uses 30s, 64 MiB, 16k output tokens
  - `tools: Vec<CodemodeTool>` (`CodemodeTool.from_spec(agent_core.ToolSpec)`,
    optional `with_output_schema(json)`)
  - `globals: Vec<CodemodeGlobal>` host functions (`name`, optional
    `with_output_schema`, `with_spread`, `with_signature`); names are identifiers
    or `namespace.member`, cannot shadow built-in globals, and namespace/plain
    names cannot conflict
  - `store: Vec<(str, str)>` initial JSON values
- `run_codemode(source, options) -> CodemodeResult needs { agent_core.ToolRuntime }`
  (globals reject with “no host handler”)
- `run_codemode_with(source, options, on_global: (name, args_json) -> Result<str, str>)`
  — host callback receives global name and JSON arguments, returns JSON result text
  or an error message; globals are not recorded in `result.calls`
- `CodemodeGlobals` (shareable service: `call(name, args_json) -> Result<str, str>`)
  - `CodemodeGlobals.Empty` rejects every global with “Global <name> has no host handler”
  - `run_codemode_effect(source, options) -> CodemodeResult needs { agent_core.ToolRuntime, CodemodeGlobals }`
    routes global calls through the service so hosts can share it with worker tasks
- `run_codemode_isolated(source, options) -> CodemodeResult needs { agent_core.ToolRuntime, CodemodeGlobals, std.tasks.Tasks }`
  runs one `std.tasks.par_map` task via `run_codemode_effect`; provide
  `std.tasks.PoolTasks` for a separate worker thread, or `std.tasks.Tasks.Deterministic`
  for inline deterministic tests. Handlers and services must be shareable/thread-safe
  when using `PoolTasks`
- `render_codemode_declarations(tools, globals) -> str` — TypeScript declarations
  for model prompts (`declare const tools`, `declare function`, `namespace.member`)
  from JSON Schemas (object/properties/required/enum/anyOf/oneOf/arrays/const,
  output schemas, doc comments)
- `render_codemode_options_declarations(options)`, `render_codemode_tool_sample(tool)`,
  `to_codemode_identifier(name)`
- `execute(source) -> CodemodeResult` (default options)

### Discovery and ranking

- `CodemodeNamespace { name, description, instructions }`
  (`CodemodeNamespace.new(name, description)`, `with_instructions(text)`)
- `CodemodeCatalog { tools: Vec<CodemodeTool>, namespaces: Vec<CodemodeNamespace> }`
  (`CodemodeCatalog.new()`)
- `rank_codemode_tools(catalog, query, limit) -> Vec<str>` returns tool names
  ordered by exact tool/local-name match, then query-term coverage, then a
  BM25-style score (name weight 3, namespace text 0.5, description and
  parameter/output schemas with TF/length normalization), with stable original
  order for ties. Empty queries, zero limit, and unmatched queries return empty.
- `search_codemode_tools(catalog, query, limit) -> Vec<CodemodeTool>` returns the
  same ranked tools with their metadata.
- `discovery_globals() -> Vec<CodemodeGlobal>` returns four spread globals:
  - `api()` — declarations for all catalog tools; `api("tool", "namespace", ...)`
    — declarations for selected tools/namespaces; `api({ query, limit })` —
    ranked sample declarations
  - `searchTools(query | { query, limit, namespace })` — JSON array of
    `{ name, description, declaration }`
  - `describeTool(name)` — tool declaration/documentation text
  - `describeNamespace(name)` — JSON `{ name, description, instructions, tools }`
  (`discover_codemode(catalog, global_name, args_json) -> Result<str, str>`
  implements these handlers and returns JSON text results or an error message.)
- `render_codemode_catalog_section(catalog, budget_tokens) -> str` renders compact
  `## Namespaces` / `## Tools` names plus descriptions while the approximate
  `budget_tokens * 4` character budget allows.
- `run_codemode_with_catalog(source, options, catalog) -> CodemodeResult`
  automatically adds any missing discovery globals to `options.globals` and backs
  them with `discover_codemode`. Discovery calls are host globals, not recorded
  in `result.calls`; script tool calls still validate against `options.tools`
  and pass through `agent_core.ToolRuntime`.

### Result JSON and Agent wrapper

- `codemode_result_to_json(result) -> str` encodes one JSON object with:
  - `ok`, `value` (parsed JSON value or `null`), `error` (`{ kind, message }` or `null`)
  - `output`: `{ type: "text", text, console }` or `{ type: "image", data, mimeType }`
  - `calls`: `{ toolName, argumentsJson, ok, result, errorMessage }`
  - `storeWrites`: `{ set: { key: value }, delete: [key] }`
- `codemode_tool_spec(tool_name, options) -> agent_core.ToolSpec` builds a tool
  spec whose description includes `render_codemode_declarations(options.tools,
  options.globals)` and whose schema requires a string `code` argument.
- `CodemodeToolRuntime(tool_name, options): agent_core.ToolRuntime needs { agent_core.ToolRuntime, CodemodeGlobals }`
  wraps an inner runtime:
  - `specs()` exposes inner tools and adds the codemode tool (replacing an inner
    spec with the same name)
  - `prepare()` delegates inner tools; for codemode it validates JSON arguments
    with a non-empty string `code`, using label `Code mode`
  - `execute()` delegates inner tools; for codemode it runs
    `run_codemode_effect` and returns a `ToolResult` containing script output/
    value text blocks (or error text), `details` and `structured_content` from
    `codemode_result_to_json`, and `is_error = true` on failures. Nested tool
    calls go through the underlying `ToolRuntime`, not back through the wrapper.

`package.blood` declares an empty `ffi` block because Blood 0.0.27 requires the
package `.Ffi` capability for layers whose call graph reaches the JS engine's
memory-limit RSS sampling (`std.perf.rss_bytes`).

### Script environment

The source is the body of an async function (`return` and top-level `await` both
work):

- `tools.<name>(args)` → Promise; arguments/results make a JSON round trip. Raw
  names are available via `tools["my-tool"]` and sanitized identifiers via
  `tools.my_tool`.
- `ALL_TOOLS` — `{ name, description }` list using sanitized identifiers.
- Configured globals: `foo(args)` or frozen `namespace.member(args)` → Promise,
  resolved by the host callback (`run_codemode_with`); spread globals receive all
  call arguments as a JSON array.
- `text(value)`, `console.log/info/warn/error/debug(...)` — captured output
  (`console: true` for console entries).
- `image(dataUrlOrBlock)` — base64 `data:` URL or `{ data, mimeType }`; remote
  URLs are rejected.
- `store(key, value)` / `load(key)` — JSON values with 256 KiB per value and
  1 MiB total limits; `store(key, undefined)` deletes.
- `exit()` — ends successfully immediately, keeping output and store writes and
  ignoring unresolved pending tool calls.

Tool calls are only dispatched after host-side validation against
`options.tools`, then go through `agent_core.ToolRuntime.prepare` and
`execute` (so production hosts can layer policy/approval/audit in their
`ToolRuntime` layer). Tool failures reject the JS Promise; script errors,
timeouts, memory exhaustion, syntax errors, deadlocks, and invalid config are
returned in `CodemodeResult.error`.

### Result

```blood
CodemodeResult {
    ok: bool,
    value_json: Option<str>,        // JSON text of the returned value
    output: Vec<CodemodeOutput>,    // Text { text, console } | Image { data, mime_type }
    calls: Vec<CodemodeCall>,       // tool_name, arguments_json, ok, result_json, error_message
    store_writes: CodemodeStoreWrites, // set: Vec<(key, json)>, delete: Vec<key>
    error: Option<CodemodeError>,   // kind + message
}
```

Failed executions report no store writes. Error kinds: `source`, `syntax`,
`runtime`, `timeout`, `memory`, `deadlock`, `config`, `internal`.

## Example

```blood
provide { agent_core.ToolRuntime.Scripted(move specs, move scripts) } {
    let options = CodemodeOptions.default()
    options.tools.push(CodemodeTool.from_spec(agent_core.ToolSpec.new(
        "echo", "Echo", "Echo text",
    )))
    let result = run_codemode(
        "const out = await tools.echo({ text: 'hi' }); text(out); return out;",
        options,
    )
    assert result.ok
}
```

## Limits and differences from the pi-codemode reference

- No timers, fetch, process, require, or browser APIs; modules/WebAssembly are
  present in the engine core but not exposed as codemode helpers.
- `max_output_tokens` is enforced as an approximate `tokens * 4` character
  budget for output items.
- No remote sandbox or OS-process isolation yet; `run_codemode_isolated` runs on
  a `std.tasks.Tasks` task (`PoolTasks` gives a worker thread). Use a separate
  process when hard host-process isolation is required.

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); see
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for attribution and
third-party licenses.
