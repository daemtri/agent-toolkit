# evals

Deterministic eval runner over `agent_core`.

## API

- `EvalCase { name, prompt, system_prompt, expected_text, expected_tools, model, tool_specs }`
- `EvalCase.new(name, prompt, expected_text)`
- `EvalResult { name, passed, actual_text, actual_tools, error_message, message_count }`
- `run_eval(case) -> EvalResult`

`run_eval` runs `agent_core.Agent.prompt_text` under the caller-provided effect
layers (typically `Model.Scripted` + `ToolRuntime.Scripted`), compares the last
assistant text and ordered tool-call names, and reports output/tool/runtime
failures without throwing.

```blood
provide {
    agent_core.Model.Scripted(move scripts),
    agent_core.ToolRuntime.Scripted(move specs, move tool_scripts),
    agent_core.AgentEvents.Record,
    agent_core.ContextPolicy.Default,
    agent_core.AgentHooks.Default,
    agent_core.AgentQueues.Memory,
    agent_core.AgentCancel.Default,
    std.sys.Clock.Fixed,
    std.tasks.Tasks.Deterministic,
} {
    let result = run_eval(EvalCase.new("ping", "say hi", "hi"))
    assert result.passed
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
