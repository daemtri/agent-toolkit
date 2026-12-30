# mcp

MCP (Model Context Protocol) client core with JSON-RPC 2.0 codecs.

## JSON-RPC 2.0

- `JsonRpcRequest`, `JsonRpcResponse`, `JsonRpcError`
- `jsonrpc_request_to_json` / `jsonrpc_request_from_json`
- `jsonrpc_response_to_json` / `jsonrpc_response_from_json`
- `JsonRpcResponse.is_ok`, `JsonRpcRequest.new`, `.no_params`, `.notification`

## Transport and client

- `McpTransport` effect: `send_request(json) -> json`, `send_notification(json)`
- `McpTransportProbe`: recorded requests/notifications
- `InMemoryTransport(responses)` layer for deterministic tests
- `McpClient.new()`
  - `initialize` — protocol negotiation + `notifications/initialized`
  - `list_tools` — returns `Vec<McpTool>`
  - `call_tool(name, arguments_json)` — returns `McpToolResult`
- `to_agent_tool_result(result)` maps MCP text/image/resource content into
  `agent_core.ToolResult`

```blood
provide { InMemoryTransport(move responses) } {
    let client = McpClient.new()
    let info = McpClient.initialize(mut client)?
    let tools = McpClient.list_tools(mut client)?
}
```

## Verify

```sh
blood check
blood test
blood lint
```
