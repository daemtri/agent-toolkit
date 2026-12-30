# js_engine

Standalone extraction of the pure-Blood JavaScript engine from
[`context-dot-dev/blood-browser`](https://github.com/context-dot-dev/blood-browser)
(`pkg/engine/js` at commit `642b9154f5ab187614bbd0ca8c351cee68d9f80a`), adapted for
Blood 0.0.27 and offline embedding.

## What is included

- `js.Runtime` (`eval_script`, `run_jobs`, `set_deadline`, `set_heap_limit`, `call`,
  values/text APIs, modules, WASM, Intl/Temporal data, parser/interpreter/GC)
- Vendored `unorm` files (Unicode case/normalization/identifier properties)
- Minimal `web` host shim in `web_shim.blood`:
  - `web.Host.offline()` with no page, IO, network, or filesystem
  - no-op CSP / wrapper / GC binding hooks
  - time/memory limits remain enforced by the engine itself
- Minimal `fonts` boundary shim (UTF-8 scalar boundaries) and UTF-8/UTF-16
  `TextDecoder` encoding-name support in `string_codecs.blood`; legacy encodings
  are rejected.

The copied engine files are UTF-8/LF and keep upstream naming (`js` namespace).
The package itself is local (`js_engine`) and exposes `js.*` to workspace
dependents.

## Security and limits

- Engine package declares `caps: []`; executed scripts do not get `std` host
  capabilities or a browser/Web API surface.
- Use `Runtime.set_deadline(...)` for timeouts and `Runtime.set_heap_limit(...)`
  for memory budgets. The runtime marks `Runtime.terminated` and
  `Runtime.out_of_memory` on termination.
- `Runtime.new()` creates an offline host; no timers, fetch, DOM, or network APIs
  are installed.
- Run untrusted scripts in an isolated task/process if hard host-process
  isolation is required.

## Tests

`smoke_tests.blood` covers arithmetic/objects/JSON, `Function`, promises/jobs,
thrown JS errors, and deadline termination.

```sh
blood check
blood test
blood lint
```

## License and attribution

The extracted engine retains its upstream [MIT License](LICENSE) (Copyright (c)
2026 Context.dev and Blood Browser contributors). Additional third-party
notices are retained in [THIRD-PARTY.md](THIRD-PARTY.md) and
[UNICODE-LICENSE.txt](UNICODE-LICENSE.txt). Modifications are limited to the
offline host shim and the minimal encoding/fonts extraction boundaries.

See the root [LICENSE](../../LICENSE) and
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for the project license
and consolidated attribution.
