# Contributing

Thanks for contributing to `agent-toolkit`, a Blood-native implementation
inspired by pi.

## Development

Requirements:

- Blood 0.0.27 (see `workspace.blood` / `package.lock`)
- A clean checkout of the workspace; dependencies are pinned in `package.lock`

Run the full verification gate before opening a pull request:

```sh
blood check
blood test
blood lint
```

Tests must remain deterministic and offline: use Faux/Scripted/Deterministic or
in-memory layers instead of real network calls, wall-clock sleeps, or host
filesystem state unless a test explicitly uses a temporary directory.

## Style and ownership

- Follow Blood idioms: `service`/`layer`/`needs`/`provide`, typed `Result` /
  `fails`, explicit ownership, `pub`/`priv` visibility.
- Keep package namespaces aligned with package names (`agent_core`, `ai`,
  `schema`, `assistant`, `telemetry`, `evals`, `mcp`, `js_engine`, `codemode`,
  `env`).
- Prefer adding behavior behind existing effects/layers and document new public
  APIs in the package README and, when hardware- or wire-facing, in
  `docs/protocols/`.
- Update `README.md`, package `README.md`, or protocol docs when behavior,
  configuration, or limits change.

## Attribution and third-party material

- Do not remove `LICENSE`, `THIRD-PARTY-NOTICES.md`, or package-level notices.
- New third-party source, data, or inspiration must be compatible with the MIT
  license and documented in `THIRD-PARTY-NOTICES.md` with its copyright and
  license terms.
- Never commit API keys, tokens, credentials, or private infrastructure details.

## Documentation conventions

- Root README: overview, package table, quick verification, security and license
  links.
- Package READMEs: purpose, effects/API, usage example, tests, limits, and
  license/attribution link.
- Protocol docs: versioned under `docs/protocols/`, with frame/schema tables,
  error behavior, compatibility rules, and security notes.
- Design history lives under `docs/superpowers/`; those files are historical
  records unless updated explicitly.
