# AI Streaming and Provider Profile

Implementation: `packages/ai` (`types.blood`, `stream.blood`, `transport*.blood`,
provider adapter files, `agent_bridge.blood`)
Reference: provider APIs and pi-ai concepts, independently implemented in Blood
(see [`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md))

This document describes the unified message/event model, transport contract,
SSE processing, provider adapter endpoints, and `agent_core` bridge.

## 1. Unified data model

- `Api`: `OpenAiCompletions`, `OpenAiResponses`, `AnthropicMessages`,
  `GoogleGenerative`, `AzureOpenAiResponses`, `Faux`.
- `Model { provider, id, name, api, base_url, reasoning, context_window,
  max_tokens, input_cost_per_million, output_cost_per_million,
  cache_read_cost_per_million, cache_write_cost_per_million }`.
- `Context { system_prompt: Option<str>, messages: Vec<Message>, tools: Vec<Tool> }`.
- `Message`: `System`, `User`, `Assistant`, `ToolResult`.
- `Content`: `Text { text }`, `Thinking { text, signature }`,
  `ToolCall { call: ToolCall { id, name, arguments_json } }`,
  `Image { data, mime_type }`.
- `Tool { name, description, parameters_json }`.
- `AssistantMessage { content, api, provider, model, usage, stop_reason,
  error_message, timestamp_ms }`.
- `StopReason`: `Stop`, `Length`, `ToolUse`, `Error`, `Aborted`.
- `Usage { input_tokens, output_tokens, cache_read_tokens, cache_write_tokens,
  total_tokens, cost }` with `Cost { input, output, cache_read, cache_write,
  total }`.
- `StreamOptions { temperature, max_tokens, reasoning, session_id,
  cache_retention, headers, metadata_json, api_key, thinking_budget }`;
  `StreamOptions.default()` leaves optionals unset, headers empty, metadata
  empty.

## 2. Event protocol

`AssistantEvent` is the streaming event union. Every event carries the current
`partial` `AssistantMessage` (except the final message is named `message` in
`Done` and `error` in `Error`):

| Event | Fields / meaning |
|---|---|
| `Start` | `partial`: stream begun |
| `TextStart` | `content_index`, `partial`: text block starts |
| `TextDelta` | `content_index`, `delta`, `partial`: incremental text |
| `TextEnd` | `content_index`, `content`, `partial`: completed text block |
| `ThinkingStart` | `content_index`, `partial` |
| `ThinkingDelta` | `content_index`, `delta`, `partial` |
| `ThinkingEnd` | `content_index`, `content`, `partial` |
| `ToolCallStart` | `content_index`, `partial` (tool call id/name from partial) |
| `ToolCallDelta` | `content_index`, `delta`, `partial`: incremental arguments JSON |
| `ToolCallEnd` | `content_index`, `tool_call`, `partial` |
| `Done` | `reason`, `message`: terminal success |
| `Error` | `reason`, `error`: terminal failure message with `error_message` |

`StreamAccumulator` updates `partial.content` by `content_index` (filling gaps
with empty text blocks if needed) and emits events. `AssistantStream { events,
message }` carries the event list and final message; `stream_simple` returns
it, `stream_simple_observing(model, context, options, on_event)` invokes the
callback for each new event as it is emitted.

Provider/transport failures are not thrown out of the stream API: they produce
an `Error` stream/event whose final `AssistantMessage` has
`stop_reason == .Error` and `error_message` set. `complete_simple` returns that
final message. `ai.ModelBridge` maps error messages into `agent_core` error
assistant messages so `Agent` continues with a normal error turn.

## 3. Transport contract

```blood
pub service Transport {
    fn send(req: TransportRequest) -> TransportResponse fails { AiError };
    fn stream_sse(req: TransportRequest, on_data: (str) -> bool) -> TransportResponse fails { AiError };
}
```

- `TransportRequest { method, url, headers: Vec<(str, str)>, body }`;
  `TransportRequest.post(url, headers, body)`.
- `TransportResponse { status, headers, body }`.
- `Transport.Faux` serves scripted responses and records requests via
  `TransportProbe` for deterministic tests.
- `Transport.Http(http.StreamConfig)` uses Blood `pkg/http`:
  - `send` executes a request and decodes a UTF-8 response body.
  - `stream_sse` opens an HTTP stream (`http.HttpStream.open`), returns
    non-2xx bodies as errors, and forwards each SSE `data` payload to `on_data`;
    returning `false` from the callback stops processing.
  - `http.StreamConfig` controls safety bounds; cleartext/private addresses are
    refused by default and can be opted into for local testing.

SSE parsing helper `sse_data_events(body)` joins multi-line `data:` lines with
newlines and dispatches on blank lines. Provider adapters process JSON from
`on_data` incrementally into `StreamAccumulator` events.

## 4. Provider adapters and endpoints

Provider selection is by `Model.api`; base URL defaults apply when
`model.base_url` is empty. URL joining trims trailing slashes and appends the
adapter path. Headers shown are the ones set by the adapter in addition to
`Content-Type: application/json` (when applicable).

| `Api` | Default base URL | Request | Auth header |
|---|---|---|---|
| `OpenAiCompletions` | `https://api.openai.com/v1` | `POST {base}/chat/completions` | `Authorization: Bearer <key>` |
| `OpenAiResponses` | `https://api.openai.com/v1` | `POST {base}/responses` | `Authorization: Bearer <key>` |
| `AnthropicMessages` | `https://api.anthropic.com/v1` | `POST {base}/messages` + `anthropic-version: 2023-06-01` | `x-api-key: <key>` |
| `GoogleGenerative` | `https://generativelanguage.googleapis.com/v1beta` | `POST {base}/models/{model.id}:streamGenerateContent?alt=sse` | `x-goog-api-key: <key>` |
| `AzureOpenAiResponses` | `model.base_url` (required) | `POST {base}/openai/responses?api-version=2025-04-01-preview` | `api-key: <key>` |
| `Faux` | — | In-process scripted provider | — |

Adapter behavior summary:

- **OpenAI-compatible Chat Completions**: maps messages/tools to chat
  completions JSON, base64 images to `image_url` data URLs, parses streaming
  choices/deltas, tool call argument deltas, usage, and finish reasons.
- **OpenAI Responses**: maps to Responses API input/tools, parses response
  output items/events, tool calls, and usage.
- **Anthropic Messages**: maps system/messages/tools with block content and
  parses Anthropic stream events (`message_start`, content block deltas,
  `message_delta`, `message_stop`, error events), includes `anthropic-version`.
- **Google Generative (Gemini)**: uses `streamGenerateContent?alt=sse`, maps
  contents/system/tools and parses Gemini candidate/part/usage metadata,
  including function calls and thinking parts.
- **Azure OpenAI Responses**: Azure endpoint and `api-key` header variant of the
  Responses adapter.
- **Faux**: `FauxProvider.Echo` and `FauxProvider.Scripted` produce
  deterministic assistant messages/events for tests.

Adapters follow publicly documented provider APIs. Provider APIs, model names,
availability, and prices change independently of this project; verify against
the current official documentation and provider terms. Provider names and
trademarks belong to their owners (see
[`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md)).

## 5. Authentication and environment variables

`Auth` resolves a provider API key (`api_key(provider) -> Option<str>`), with
layers:

- `Auth.Empty` — no key;
- `Auth.Static(keys)` — explicit `(provider, key)` pairs;
- `Auth.Env` — reads conventional environment variables via `std.sys.Env`;
- `Auth.Store` — wraps `CredentialStore` (refresh/expiry aware) and can fall
  back to an inner `Auth`;
- `Auth.EnvFallback` — wraps another `Auth` and reads the environment variable
  when the inner layer has no key.

Conventional environment variables (`Auth.Env`):

| Provider keys | Environment variable |
|---|---|
| `openai` | `OPENAI_API_KEY` |
| `anthropic` | `ANTHROPIC_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `xai` | `XAI_API_KEY` |
| `mistral` | `MISTRAL_API_KEY` |
| `google` | `GEMINI_API_KEY` |
| `azure` | `AZURE_OPENAI_API_KEY` |
| `moonshot` | `MOONSHOT_API_KEY` |
| `minimax` | `MINIMAX_API_KEY` |
| `together` | `TOGETHER_API_KEY` |
| `fireworks` | `FIREWORKS_API_KEY` |
| `cerebras` | `CEREBRAS_API_KEY` |
| `nvidia` | `NVIDIA_API_KEY` |
| `perplexity` | `PERPLEXITY_API_KEY` |
| `cohere` | `COHERE_API_KEY` |
| `qwen`, `dashscope` | `DASHSCOPE_API_KEY` |
| `zhipu` | `ZHIPU_API_KEY` |
| `doubao`, `volcengine` | `ARK_API_KEY` |
| `siliconflow` | `SILICONFLOW_API_KEY` |
| `hunyuan` | `HUNYUAN_API_KEY` |
| `baidu` | `QIANFAN_API_KEY` |
| `spark` | `SPARK_API_KEY` |

Empty environment values are ignored (`var_non_empty`). OAuth helpers support
PKCE authorization-code exchange/refresh, browser callback parsing/completion,
and device-code request/polling; token persistence is via `CredentialStore`
layers supplied by the host. Never commit keys or tokens.

## 6. Model catalog, options, images, classifiers, telemetry

- `ModelCatalog.Builtin` exposes built-in providers/models; `ModelCatalog.Custom`
  accepts explicit providers; `ModelCatalog.Dynamic(models)` loads parsed
  catalogs; `models_from_json` parses provider/model/base URL/cost data;
  `openai_compatible_provider(name, base_url, model_ids)` builds compatible
  provider entries.
- Built-in provider catalogs cover international and domestic providers
  (OpenAI, Anthropic, Google, DeepSeek, OpenRouter, xAI, Groq, Mistral,
  Together, Fireworks, Perplexity, Qwen/DashScope, Moonshot, Zhipu, MiniMax,
  Doubao/Ark, SiliconFlow, and Faux). Entries are convenience snapshots; users
  should verify capabilities/pricing with the provider.
- `StreamOptions` values are mapped into provider requests: temperature,
  max tokens, reasoning/thinking effort/budget, cache retention/session hints,
  custom headers, metadata, and per-call API key override.
- Image generation: `generate_openai_image` with `ImageOptions`/`ImageResult`.
- Classifier: `classify_with_completions` with `ClassificationResult`.
- Telemetry: `Telemetry` effect with `Null`/`Record` layers and `TelemetryLog`
  for provider calls; host decides how to export spans/metrics.

## 7. Agent bridge (`ModelBridge`)

`ai.ModelBridge: agent_core.Model` needs `Transport`, `Auth`, `FauxProvider`,
`ModelCatalog`, `std.sys.Clock`. It maps:

- `agent_core` messages/tools to `ai.Context`;
- provider `AssistantEvent`s to `agent_core.ModelChunk`/`AssistantDelta`:
  - `Start`/`Text*` → text start/delta/end chunks,
  - `Thinking*` → thinking chunks,
  - `ToolCall*` → tool call start/delta/end chunks,
  - `Done`/`Error` → final message or error message;
- `Model.stream(req, on_chunk)` pushes chunks as SSE events arrive (live
  streaming); `open`/`next`/`close` provide a buffered pull compatibility path.

`agent_core.Agent` preferences (temperature, max_tokens, headers, metadata,
thinking level/budget, transport hints) flow through `ModelRequest.options` to
`StreamOptions`.

## 8. Limits and compliance

- The automated test suite uses `Transport.Faux` and never calls external
  networks. A local HTTP/SSE smoke test was run manually during development and
  is not part of the suite.
- Blood's `http`/TLS packages are marked pre-alpha/unaudited by Blood; evaluate
  production security and use trusted TLS configuration.
- Provider usage is subject to each provider's terms, pricing, rate limits, and
  data-processing policies; this project does not grant rights to provider APIs
  or model names.
