# assistant

Backend assistant integration layer built on `agent_core` and `schema`.

## Effects and layers

| Service | Layers | Purpose |
| --- | --- | --- |
| `SessionStore` | `SessionStore.Memory` | save/load/list sessions, append messages, save/list runs |
| `SkillCatalog` | `SkillCatalog.Static(skills)`, `SkillCatalog.Empty` | skill lookup and listing |
| `ToolPolicy` | `AllowAll`, `DenyAll`, `AllowList(names)` | authorize tool names |
| `AuditLog` | `AuditLog.Memory` | append/read/clear tool audit events |
| `EventQueue` | `EventQueue.Memory` | drainable `(agent_id, AgentEvent)` queue for web/SSE forwarding |
| `agent_core.AgentEvents` | `AgentEvents.Forward` | forwards lifecycle events into `EventQueue` |

## Skills and tools

- `Skill { name, description, instructions, allowed_tools }`
- `Skill.apply_prompt(base_prompt)` appends a skill prompt section
- `Skill.filter_tools(tools)` keeps only allowed tools (`allowed_tools` empty means unrestricted)
- `validate_tool_arguments(schema_text, args_json)` delegates to `schema.validate_text`

## Persistence codecs

- `agent_message_to_json` / `agent_message_from_json` preserve text, thinking,
  tool calls, images, tool results, usage/cost, stop reason, durations, and error fields
- `session_to_json` / `session_from_json`
- `run_to_json` / `run_from_json`

## Example

```blood
provide {
    SessionStore.Memory,
    AuditLog.Memory,
    EventQueue.Memory,
    AgentEvents.Forward,
} {
    let session = Session.new("s1", "user-1")
    SessionStore.save_session(session)
    let loaded = SessionStore.load_session("s1") ?? Session.new("", "")
    assert loaded.user_id == "user-1"
}
```

## Verify

```sh
blood check
blood test
blood lint
```
