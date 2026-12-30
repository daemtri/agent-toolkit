# codemode

Sandboxed JavaScript execution for model-written code that orchestrates injected
tools, backed by the pure-Blood engine in `packages/js-engine`.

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
- `render_codemode_declarations(tools, globals) -> str` — TypeScript declarations
  for model prompts (`declare const tools`, `declare function`, `namespace.member`)
  from JSON Schemas (object/properties/required/enum/anyOf/oneOf/arrays/const,
  output schemas, doc comments)
- `render_codemode_options_declarations(options)`, `render_codemode_tool_sample(tool)`,
  `to_codemode_identifier(name)`
- `execute(source) -> CodemodeResult` (default options)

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

## Limits / differences from upstream pi-codemode

- No timers, fetch, process, require, or browser APIs; modules/WebAssembly are
  present in the engine core but not exposed as codemode helpers.
- `max_output_tokens` is enforced as an approximate `tokens * 4` character
  budget for output items.
- No remote/worker sandbox classes yet; run scripts inside an isolated
  task/process when hard isolation is required.
