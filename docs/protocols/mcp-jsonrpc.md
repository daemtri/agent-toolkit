# MCP / JSON-RPC 2.0 Client Profile

Implementation: `packages/mcp` (`jsonrpc.blood`, `mcp.blood`)
Protocol profile: JSON-RPC 2.0; MCP protocol version `2025-03-26` (client
default, negotiated with server)

The package is a client core and codec layer. It does not implement a stdio or
Streamable HTTP transport itself; a host supplies the `McpTransport` effect.

## 1. JSON-RPC 2.0 codecs

Supported message shapes:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}
```

```json
{"jsonrpc":"2.0","method":"notifications/initialized","params":{}}
```

```json
{"jsonrpc":"2.0","id":1,"result":{"tools":[]}}
```

```json
{"jsonrpc":"2.0","id":1,"error":{"code":-32602,"message":"bad params"}}
```

Codec rules in `jsonrpc.blood`:

- `jsonrpc` must be the string `"2.0"`, and the message must be a JSON object.
- Requests require a non-empty string `method`; `id` is an optional unsigned
  integer (`Option<u64>`), omitted for notifications; `params` is optional JSON.
- Responses require `id` (`Some(u64)` for normal responses; encoder writes
  `null` when absent); `result` and `error` are optional. `is_ok` means `error`
  is absent and `result` is present.
- Error objects contain integer `code`, string `message`, and optional `data`.
- Parsers return `Option` and reject non-objects, wrong versions, missing/
  empty method, or non-object error payloads. The client requires a response
  `id` matching the request id and rejects responses with neither `result` nor
  `error` (with error takes precedence).

## 2. Transport contract

```blood
pub service McpTransport {
    fn send_request(message_json: str) -> str fails { McpError };
    fn send_notification(message_json: str);
}
```

- `send_request` sends one request JSON object and returns the server response
  JSON text; transport/protocol failures fail with `McpError { code, message }`.
  Default constructor code is `-32000`.
- `send_notification` sends a one-way notification and does not return a
  response.
- `InMemoryTransport(responses: Vec<str>)` scripts sequential responses and
  records requests/notifications through `McpTransportProbe` for tests.
- Host implementations can back `McpTransport` with stdio or Streamable HTTP;
  the host is responsible for framing, session headers, timeouts, TLS,
  authentication, and authorization.

## 3. Client operations

`McpClient` fields: negotiated `protocol_version` (default `"2025-03-26"`),
`server_name`, `server_version`, and an internal request id counter starting
at 1.

### `initialize`

Request method `initialize` with params:

```json
{
  "protocolVersion": "2025-03-26",
  "capabilities": {},
  "clientInfo": {"name": "blood-mcp", "version": "0.1.0"}
}
```

Response result fields:

- `protocolVersion` (string, optional): updates the client's negotiated version
  if non-empty;
- `capabilities` (object, optional): stored as JSON text (default `"{}"`);
- `serverInfo` (`{name, version}`, optional): stored on client/server info.

After a successful response, the client sends notification
`notifications/initialized` with params `{}`.

Returned `McpServerInfo { protocol_version, server_name, server_version,
capabilities_json }`.

### `list_tools`

Request method `tools/list` with params `{}`.

Result requires `tools` array; each item yields `McpTool { name, description,
input_schema_json }`:

- `name` must be a non-empty string; missing name is a protocol error.
- `description` defaults to `""`.
- `inputSchema` is encoded as JSON text (default `"{}"`).

### `call_tool(name, arguments_json)`

- Empty/whitespace `arguments_json` is normalized to `{}`.
- Arguments must be valid JSON objects; otherwise fails with `McpError`.
- Request method `tools/call` with params:

```json
{"name": "tool_name", "arguments": {"key": "value"}}
```

Result maps to `McpToolResult { content: Vec<McpContent>, structured_content:
Option<std.json.Value>, is_error: bool }`:

- `content` array items:
  - `type == "text"`: text content.
  - `type == "image"`: `data` and `mimeType`.
  - `type == "resource"`: nested `resource.text` / `resource.blob` /
    `resource.mimeType`.
  - Unknown types are preserved as content with `text` if present (empty
    otherwise).
- `structuredContent` is stored as an optional JSON value.
- `isError` defaults to `false`.

`to_agent_tool_result(result) -> agent_core.ToolResult` maps:
text/unknown → `Content.Text`; image → `Content.Image`; resource → text if
present, else image from blob/data with MIME type, else empty text; preserves
`structured_content` and `is_error`.

## 4. Errors and limits

- `McpError { code, message }` is used for JSON-RPC error responses and client
  protocol failures. Default client error code is `-32000`; JSON-RPC server
  errors keep their server-provided code/message.
- Client validation failures include invalid response JSON, missing/mismatched
  id, missing result, malformed `tools/list` payload, missing tool name,
  invalid `tools/call` arguments JSON/non-object.
- Current scope is deliberately small: `initialize`, `tools/list`,
  `tools/call`, and notifications. Prompts/resources/sampling, pagination
  cursors, progress notifications, roots, cancellation, and re-negotiation are
  not implemented.
- No HTTP/stdio transport or OAuth flow is implemented in this package; the
  host must secure its transport and enforce server trust/authorization.
- Model Context Protocol and JSON-RPC names/specifications belong to their
  respective owners; this is an independent implementation for interoperability.
  See [`THIRD-PARTY-NOTICES.md`](../../THIRD-PARTY-NOTICES.md).
