# assistant

Backend assistant integration layer built on `agent_core` and `schema`:
sessions, persistent approvals, skills, tool policy, audit logging, and event
queue forwarding.

Protocol reference:
[Agent runtime events and approvals](../../docs/protocols/agent-runtime.md).

## Effects and layers

| Service | Layers | Purpose |
| --- | --- | --- |
| `SessionStore` | `SessionStore.Memory` | save/load/list sessions, append messages, save/list runs, persisted approvals |
| `SkillCatalog` | `SkillCatalog.Static(skills)`, `SkillCatalog.Empty` | skill lookup and listing |
| `ToolPolicy` | `AllowAll`, `DenyAll`, `AllowList(names)` | authorize tool names |
| `AuditLog` | `AuditLog.Memory` | append/read/clear tool audit events |
| `ApprovalStore` | `ApprovalStore.Memory` | submit/query/approve/deny/expire approval records, synced into sessions |
| `agent_core.AgentHooks` | `ApprovalGate(required_tools)` | wraps another hooks layer and pauses gated tool calls until approved |
| `EventQueue` | `EventQueue.Memory` | drainable `(agent_id, AgentEvent)` queue for web/SSE forwarding |
| `agent_core.AgentEvents` | `AgentEvents.Forward` | forwards lifecycle events into `EventQueue` |

## Approval flow

`ApprovalGate(["delete_file"])` pauses an agent before executing gated tools:

1. `Agent.prompt_text` returns with `Agent.awaiting_approval(agent)` true and
   `Agent.pending_approvals(agent)` populated; no gated tool is executed.
2. `ApprovalStore.list_pending()` / `get(id)` returns persisted `ApprovalRecord`s
   (also mirrored into `Session.approvals` and JSON round-tripped).
3. `ApprovalStore.decide(id, .Approve | .Deny, actor, note, timestamp_ms)` or
   `expire(id, timestamp_ms)` resolves the record.
4. `Agent.resume(mut agent)` re-runs the gate: approved calls execute, denied or
   expired calls become error tool results, and the model loop continues.
   `ApprovalGate` records `approval_requested` / `approval_approved` /
   `approval_denied` / `approval_expired` audit events.

## Skills and tools

- `Skill { name, description, instructions, allowed_tools }`
- `Skill.apply_prompt(base_prompt)` appends a skill prompt section
- `Skill.filter_tools(tools)` keeps only allowed tools (`allowed_tools` empty means unrestricted)
- `validate_tool_arguments(schema_text, args_json)` delegates to `schema.validate_text`

## Persistence codecs

- `agent_message_to_json` / `agent_message_from_json` preserve text, thinking,
  tool calls, images, tool results, usage/cost, stop reason, durations, and error fields
- `session_to_json` / `session_from_json` (messages + approvals)
- `run_to_json` / `run_from_json`
- `approval_record_to_json` / `approval_record_from_json` and
  `encode_approval_records` / `decode_approval_records`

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

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); see
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for attribution and
third-party licenses.
