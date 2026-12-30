# Third-party notices and attribution

`agent-toolkit` is licensed under the [MIT License](LICENSE). Third-party
material, reference implementations, and extracted source files remain under
their original licenses and copyright notices. Nothing in this document changes
those terms.

## Reference implementation: pi

This repository is an independent Blood-language implementation inspired by
[pi](https://github.com/earendil-works/pi). It follows pi's public package
boundaries, APIs, model/workflow concepts, and documented wire semantics, while
using Blood's algebraic effects, `service`/`layer` boundaries, typed failures,
and ownership model.

- Upstream: <https://github.com/earendil-works/pi>
- Copyright: Copyright (c) 2026 Earendil Inc.
- License: MIT (full text below)

Reference areas include `agent_core` (inspired by pi's agent package), `ai`
(inspired by pi-ai), `assistant` (inspired by backend/assistant integration
patterns), `schema`, `telemetry`, `evals`, `mcp`, and `codemode`. The `env`
package implements a Blood-native subset of the pi-env wire protocol and client
semantics; the current repository does **not** vendor the pi-env daemon or its
bundled ConPTY components.

### Independence and trademarks

`agent-toolkit` is an independent project and is **not affiliated with,
sponsored by, or endorsed by** Earendil Inc. or the pi maintainers. "pi" and
other names, logos, and trademarks belong to their respective owners. References
to pi are for attribution and interoperability context only.

Provider, model, and platform names (for example OpenAI, Anthropic, Google,
Azure, DeepSeek, Qwen, Moonshot, Zhipu, MiniMax, Volcengine/Doubao,
SiliconFlow, OpenRouter, xAI, Groq, Mistral, Together, Fireworks, Perplexity,
Ollama, vLLM, LM Studio, Model Context Protocol) are used solely to identify
interoperable services and protocols. Their names and APIs remain the property
of their owners, and use of those services is governed by their own terms,
pricing, rate limits, and data policies. Model catalog entries, prices, and
capabilities can change; verify current values with the provider.

### pi MIT license

```text
MIT License

Copyright (c) 2026 Earendil Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Extracted JavaScript engine: blood-browser

`packages/js-engine` contains source extracted from
[`context-dot-dev/blood-browser`](https://github.com/context-dot-dev/blood-browser)
at `pkg/engine/js` (commit
`642b9154f5ab187614bbd0ca8c351cee68d9f80a`), adapted for Blood 0.0.27 and an
offline host shim.

- Copyright: Copyright (c) 2026 Context.dev and Blood Browser contributors
- License: MIT (text in [`packages/js-engine/LICENSE`](packages/js-engine/LICENSE))
- Additional third-party material (Unicode/ICU data, fdlibm-derived functions,
  Arm optimized-routines notices, and other notices) is documented in
  [`packages/js-engine/THIRD-PARTY.md`](packages/js-engine/THIRD-PARTY.md) and
  [`packages/js-engine/UNICODE-LICENSE.txt`](packages/js-engine/UNICODE-LICENSE.txt).

### blood-browser MIT license

```text
MIT License

Copyright (c) 2026 Context.dev and Blood Browser contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Blood toolchain and packages

This workspace targets Blood and uses packages pinned in `package.lock` from
[`anomalyco/blood`](https://github.com/anomalyco/blood) (`v0.0.27`), including
`http`, `html`, `schedule`, `tls`, and `tls.io`.

- Copyright: Copyright (c) 2026 Anomaly
- License: MIT (full text below)

### Blood MIT license

```text
MIT License

Copyright (c) 2026 Anomaly

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Compliance notes

- Do not remove copyright, license, or third-party notice files when
  redistributing this repository or substantial portions of it.
- Provider API usage must comply with each provider's terms, acceptable-use
  policy, and data-protection obligations. Never commit API keys, OAuth tokens,
  or other credentials; use the `Auth`/`CredentialStore` layers or environment
  variables supplied by the deploying host.
- The `env` package's protocol is an independent implementation of documented
  pi-env semantics under the pi MIT license above. If a future version vendors
  pi-env's Rust daemon or Microsoft ConPTY binaries, add the applicable
  `THIRD_PARTY_NOTICES.md` from that distribution before shipping binaries.
- No warranty is provided. See [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md)
  for limitations of the sandboxing and remote-execution layers.
