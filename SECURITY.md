# Security policy

## Reporting a vulnerability

Please report security issues privately through GitHub's **Security → Report a
vulnerability** flow on this repository (GitHub Security Advisories). Do not open
a public issue for an exploitable vulnerability. Include:

- affected package and commit/version;
- a minimal reproduction or proof of concept;
- impact assessment and any known mitigations;
- whether credentials or third-party services are involved.

Maintainers will acknowledge reports and coordinate disclosure when a fix is
available.

## Security model and known limitations

`agent-toolkit` is a set of Blood libraries and effects; the host application is
responsible for authorization, credential management, isolation, and transport
security.

- **Tools and approvals**: `agent_core` executes tools through `ToolRuntime` and
  hooks; `assistant` provides `ToolPolicy`, `ApprovalGate`, and `AuditLog`. The
  host must configure policies and approvals appropriate to its threat model.
- **Codemode sandbox**: `codemode` runs JavaScript in an embedded engine with
  deadline and heap limits, no timers/fetch/process/module helpers exposed by
  the codemode prelude, and explicit tool/global allow-lists. It is not an OS
  process boundary; run untrusted workloads in an isolated task/process or
  container where hard isolation is required.
- **Env layer**: `env` is an effect/protocol library. The current `Memory` and
  `Remote` layers do not open sockets or spawn processes. Any host-provided
  `EnvTransport` (for example SSH) must authenticate the remote host, protect
  the channel, and enforce its own filesystem/command policy. Do not expose
  `exec` or filesystem operations to untrusted callers without authorization.
- **Network and TLS**: live provider calls use Blood's `http`/TLS packages,
  which Blood currently marks as pre-alpha/unaudited. Use trusted transports and
  evaluate production suitability yourself.
- **Secrets**: never embed API keys in source or logs. Use `Auth.Env`,
  `Auth.Store`/`CredentialStore`, or host-managed injection; redact secrets in
  audit and telemetry data.
- **External content**: provider responses and remote tool output are untrusted
  data. Validate tool arguments with `schema` where appropriate and do not
  execute model- or remote-supplied instructions without policy checks.

See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and
[LICENSE](LICENSE) for licensing and warranty terms.
