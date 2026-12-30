# ai

Blood-native model provider and streaming toolkit inspired by pi-ai: unified
model/message/tool types, streaming event construction, provider registry,
deterministic Faux provider, API-key/OAuth authentication, and protocol
implementations for OpenAI-compatible Chat Completions, OpenAI Responses,
Anthropic Messages, Google Generative AI, and Azure OpenAI Responses.

Protocol reference:
[AI streaming and provider profile](../../docs/protocols/ai-streaming.md).

## Scope

Included:

- Unified `Model`, `Context`, `Message`, `Content`, `Tool`, `Usage`/`Cost`,
  `AssistantEvent` / `AssistantStream`
- `Transport`, `Auth`, `FauxProvider`, `ModelCatalog` effects with replaceable layers
- `Transport.Faux` + `TransportProbe` for deterministic tests
- `Transport.Http(config)` backed by Blood `pkg/http`: buffered `send` plus incremental
  `stream_sse` via `http.HttpStream`/`for_each_sse`
- `Auth.Empty`, `Auth.Static`, `Auth.Env` (`std.sys.Env`), `Auth.Store` (via
  `CredentialStore`), and `Auth.EnvFallback` wrapping layer
- `CredentialStore.Memory` with expiring/non-expiring `Credential`s
- OAuth helpers: PKCE (`prepare_oauth`, `build_authorize_url`,
  `code_challenge`), authorization-code exchange/refresh, browser callback
  parsing/completion (`parse_oauth_callback`, `complete_oauth_callback`), and
  device-code flow (`request_device_code`, `poll_device_token`)
- `ModelCatalog.Builtin` / `ModelCatalog.Custom(providers)` /
  `ModelCatalog.Dynamic(models)` for custom base URLs and model discovery
- `models_from_json(text)` catalog parser (providers/models/base URL/costs) and
  `api_from_name` / `api_name` mappings
- Image generation: `generate_openai_image`, `ImageOptions`, `ImageResult`
- Classifier: `classify_with_completions`, `ClassificationResult`
- Telemetry effect: `Telemetry`, `Telemetry.Null`, `Telemetry.Record`,
  `TelemetryLog`
- `FauxProvider.Echo` and `FauxProvider.Scripted`
- Request mapping for `temperature`, `max_tokens`, headers/metadata, reasoning
  effort/thinking budgets, and base64 image content
- SSE parsing and protocol adapters:
  - `openai-completions`
  - `openai-responses`
  - `anthropic-messages`
  - `google-generative` (Gemini `streamGenerateContent`)
  - `azure-openai-responses` (`api-key` + `/openai/responses`)
- `Models` registry with built-in provider catalogs and `stream_simple` / `complete_simple`:
  - International: `openai`, `anthropic`, `google`, `openrouter`, `xai`, `groq`,
    `mistral`, `together`, `fireworks`, `perplexity`
  - Domestic: `deepseek`, `qwen` (DashScope), `moonshot` (Kimi), `zhipu` (GLM),
    `minimax`, `doubao` (Volcengine Ark), `siliconflow`
  - Test: `faux`
  - Azure OpenAI Responses via `Api.AzureOpenAiResponses` + custom base URL
- `openai_compatible_provider(name, base_url, model_ids)` helper for
  Ollama/vLLM/LM Studio/proxy endpoints
- `agent_core` adapter layer `ai.ModelBridge` implementing
  `agent_core.Model` (with tool calls, thinking, usage, and live streaming):
  `Model.stream` maps incremental `AssistantEvent`s from the observing provider
  parser directly to `ModelChunk`s as SSE data arrives; `open`/`next`/`close`
  remain available as a pull/buffered compatibility path
- Catalog providers include international and domestic providers (see
  [AI streaming and provider profile](../../docs/protocols/ai-streaming.md) and
  `models.blood`); Azure Responses, Google Gemini, image generation,
  classifiers, and telemetry are included in this package. MCP integration is a
  separate package (`packages/mcp`).

## Quick start with Faux layers

```blood
provide {
    Transport.Faux(move responses),
    Auth.Empty,
    FauxProvider.Echo,
    std.sys.Clock.Fixed,
} {
    let model = Model.new("faux", "faux-echo", .Faux)
    let stream = stream_simple(model, Context.user("hello"), StreamOptions.default())
    // stream.events: Start, TextStart, TextDelta, TextEnd, Done
    // stream.message: final AssistantMessage
}
```

## Using real HTTP and providers

```blood
provide {
    http.Client.Host,
    http.TlsNone, // use a real http.Tls layer for https
    Transport.Http(http.StreamConfig.default()),
    Auth.Static([("openai", "sk-...")]),
    FauxProvider.Echo,
    ModelCatalog.Builtin,
    std.sys.Clock.Fixed, // or leave Clock.Live for a real program
} {
    let models = builtin_models()
    match models.get_model("openai", "gpt-4o-mini") {
        .Some(model) => {
            let reply = complete_simple(model, Context.user("hi"), StreamOptions.default())
            // reply.content / reply.usage / reply.stop_reason
        },
        .None => (),
    }
}
```

For cleartext local testing use
`Transport.Http(http.StreamConfig { allow_http: true, allow_private_ips: true })`.
`Transport.stream_sse` delivers SSE `data` payloads as they arrive, and the
provider parser state machines emit `AssistantEvent`s through the observing API
as each payload is processed:

```blood
let stream = stream_simple_observing(model, context, options, |event: AssistantEvent| {
    // start / text_delta / toolcall_delta / done ... arrive live
})
```

`stream_simple` remains the buffered convenience form and returns the completed
`AssistantStream`. A manual local HTTP/SSE smoke test was run against a Python
SSE server (not kept in the automated suite because it needs an external
process).

Provider protocol is selected by `Model.api`:

- `OpenAiCompletions` — OpenAI-compatible `/chat/completions` endpoints
  (DeepSeek, OpenRouter, Ollama/vLLM/LM Studio-style endpoints, etc.)
- `OpenAiResponses` — OpenAI `/responses`
- `AnthropicMessages` — Anthropic `/messages` (`anthropic-version: 2023-06-01`)
- `GoogleGenerative` — Gemini `streamGenerateContent?alt=sse`
- `AzureOpenAiResponses` — Azure `/openai/responses?api-version=2025-04-01-preview`
  with `api-key` header
- `Faux` — deterministic provider service

Endpoint/header details and the event/stream contract are documented in
[AI streaming and provider profile](../../docs/protocols/ai-streaming.md).

All provider functions encode transport/HTTP/protocol failures as an
`AssistantStream` whose final `AssistantMessage` has `stop_reason == .Error`
and `error_message` set; `complete_simple` returns that final message.
`ai.ModelBridge` converts those into `agent_core` error assistant messages, so
`agent_core.Agent` sees normal error turns.

## Agent integration

Provide `ai.ModelBridge` alongside a `ai.Transport`, `ai.Auth`, and
`ai.FauxProvider` layer:

```blood
provide {
    Transport.Faux(move responses),
    Auth.Static([("deepseek", "sk-ds")]),
    FauxProvider.Echo,
    ModelCatalog.Builtin,
    ModelBridge,
    // ... agent_core layers
} {
    let config = agent_core.AgentConfig.new(agent_core.ModelSpec {
        id: "deepseek-chat",
        name: "DeepSeek Chat",
        provider: "deepseek",
        api: "openai-completions",
        context_window: 64000,
        max_tokens: 1024,
    })
    let agent = agent_core.Agent.new(move config)
    agent_core.Agent.prompt_text(mut agent, "hi")?
}
```

## Verify

```sh
blood check
blood test
blood lint
```

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); see
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for attribution,
provider trademark notes, and third-party licenses.
