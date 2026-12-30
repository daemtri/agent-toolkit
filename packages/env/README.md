# env

Blood-native execution environment abstraction inspired by pi-env: a shareable
`ExecutionEnv` effect, deterministic in-memory implementation, binary frame
protocol, daemon dispatcher, in-memory transport, and a remote client layer.
The package is pure (`caps: []`) and has no external dependencies.

Protocol reference:
[Env wire protocol v1](../../docs/protocols/env-wire-protocol.md).

## API

### Types

- `FileKind { File, Directory, Symlink }` with `as_str` / `from_wire`
- `FileErrorCode { Aborted, NotFound, PermissionDenied, NotDirectory,
  IsDirectory, Invalid, NotSupported, Unknown }` and
  `FileError { code, message, path: Option<str> }`
  (`FileError.new`, `FileError.at`)
- `ExecutionErrorCode { Aborted, Timeout, ShellUnavailable, SpawnError,
  CallbackError, Unknown }` and `ExecutionError { code, message, exit_code }`
  (`ExecutionError.new`, `ExecutionError.with_exit`)
- `EnvErrorCode { Transport, Protocol, FrameTooLarge, MalformedFrame,
  UnexpectedFrame, Remote, Unsupported }` and `EnvError { code, message }`
- `FileInfo { name, path, kind, size, mtime_ms }`
- `EnvInfo { id, platform, arch, home, cwd }`
- `ExecCommand` (`.Shell { command }` or `.Argv { argv }`),
  `ExecOptions { cwd, env, inherit_env, timeout_ms }` (`ExecOptions.default()`),
  `ExecResult { exit_code, stdout, stderr, duration_ms }`

### Services and helpers

```blood
pub shareable service ExecutionEnv {
    fn info() -> EnvInfo;
    fn absolute_path(path: str) -> Result<str, FileError>;
    fn join_path(parts: Vec<str>) -> Result<str, FileError>;
    fn read_text_file(path: str) -> Result<str, FileError>;
    fn read_binary_file(path: str) -> Result<Vec<u8>, FileError>;
    fn write_file(path: str, content: Vec<u8>) -> Result<(), FileError>;
    fn append_file(path: str, content: Vec<u8>) -> Result<(), FileError>;
    fn truncate_file(path: str, size: u64) -> Result<(), FileError>;
    fn rename_file(source_path: str, destination_path: str) -> Result<(), FileError>;
    fn file_info(path: str) -> Result<FileInfo, FileError>;
    fn list_dir(path: str) -> Result<Vec<FileInfo>, FileError>;
    fn canonical_path(path: str) -> Result<str, FileError>;
    fn exists(path: str) -> Result<bool, FileError>;
    fn create_dir(path: str, recursive: bool) -> Result<(), FileError>;
    fn remove(path: str, recursive: bool, force: bool) -> Result<(), FileError>;
    fn create_temp_dir(prefix: str) -> Result<str, FileError>;
    fn create_temp_file(prefix: str, suffix: str) -> Result<str, FileError>;
    fn exec(command: ExecCommand, options: ExecOptions) -> Result<ExecResult, ExecutionError>;
    fn cleanup();
}

pub shareable service EnvTransport {
    fn exchange(frame: Vec<u8>) -> Result<Vec<u8>, EnvError>;
}
```

- `write_text_file(path, content)` and `append_text_file(path, content)` wrap
  the binary write operations.
- `ExecutionEnv.Memory(options: MemoryEnvOptions)` — deterministic in-memory
  virtual file tree with scripted `exec`.
- `EnvTransport.InMemory` — exchanges frames with `daemon_exchange` against the
  inner `ExecutionEnv`.
- `ExecutionEnv.Remote(options: RemoteEnvOptions)` — protocol client layer
  wrapping an inner `ExecutionEnv` and using `EnvTransport`.

### Path resolution

`normalize_path`, `join_path_parts`, `path_is_absolute`, `path_root`,
`path_parent`, `path_basename`, `resolve_path`, `join_path` handle POSIX and
Windows-style paths. Relative paths resolve against `EnvInfo.cwd`; `~` and
`~/...` expand against `EnvInfo.home`; `file://` URLs are unwrapped; `.`/`..`
and duplicate separators are normalized. Windows paths normalize with `\` and
recognize drive prefixes such as `C:`.

### Memory layer

```blood
let options = MemoryEnvOptions.default()
// id: "memory", platform: "linux", arch: "x64", home: "/home/user",
// cwd: "/workspace", tmp_dir: "/tmp"
options.exec_script.push(MemoryExecScript.ok(
    ExecCommand.shell("echo hi"),
    ExecResult.from_text(0, "hi\n", ""),
))
provide { ExecutionEnv.Memory(move options) } {
    let _ = ExecutionEnv.write_file("notes/a.txt", std.bytes.of_str("hello"))
}
```

- Initial directories: root, `home`, `cwd`, `tmp_dir`.
- `write_file` creates missing parent directories; `append_file` requires the
  parent directory to exist (and creates the file if missing).
- `create_dir(recursive=true)` accepts an existing directory; non-recursive
  creation returns `NotFound` for a missing parent and `Unknown` for an
  existing path; a file in the path returns `NotDirectory`.
- `remove` rejects the root with `PermissionDenied`; missing paths succeed only
  with `force=true`; non-recursive directory removal returns `Invalid`.
- `read_text_file` returns `Invalid` for invalid UTF-8.
- Temp names are deterministic: `<tmp_dir>/<prefix><6-digit counter><suffix>`.
- `exec` matches `MemoryExecScript` entries by exact `ExecCommand`; unmatched
  commands fail with `SpawnError`; `timeout_ms = 0` fails with `Timeout`.
  `MemoryExecScript.ok(command, result)` / `.fail(command, error)` build
  scripts.

### Remote layer and protocol

The canonical wire format, operation table, error envelopes, and compatibility
notes are in
[Env wire protocol v1](../../docs/protocols/env-wire-protocol.md). Summary:

```blood
let server = MemoryEnvOptions.default()
let remote = RemoteEnvOptions.new("remote-1", "/work/app")
provide { ExecutionEnv.Memory(move server), EnvTransport.InMemory } {
    provide { ExecutionEnv.Remote(move remote) } {
        let text = ExecutionEnv.read_text_file("notes/a.txt")
    }
}
```

`ExecutionEnv.Remote` lazily calls `hello` and caches remote `platform`,
`arch`, and `home`; `EnvInfo.id`/`cwd` come from `RemoteEnvOptions`. File
operations resolve paths on the client before sending absolute paths. Transport
or protocol failures map to `FileError.Unknown` (or `ExecutionError.Unknown`)
with the path when available; remote error frames map back to `FileError` /
`ExecutionError` codes. If `hello` fails, `ExecutionEnv.Remote.info()` falls
back to the inner environment's platform/arch/home while keeping the remote
id/cwd.

Frames (all integers big-endian, 16 MiB body limit):

```text
u32 length (body length)
u8  type (1=Request 2=Result 3=Error 4=Event 5=Cancel 6=Ping)
u32 id
u32 jsonLength
json (UTF-8 object)
payload (raw bytes)
```

`encode_frame(frame) -> Result<Vec<u8>, EnvError>`,
`decode_frame(bytes) -> Result<Frame, EnvError>` (exactly one frame), and
`decode_frames(bytes) -> Result<Vec<Frame>, EnvError>` implement the codec.

`daemon_exchange(request_bytes) -> Vec<u8>` decodes a `Request` and dispatches
against `ExecutionEnv`. Supported operations: `hello`, `readTextFile`,
`readBinaryFile`, `writeFile`, `appendFile`, `truncateFile`, `renameFile`,
`fileInfo`, `listDir`, `canonicalPath`, `exists`, `createDir`, `remove`,
`createTempDir`, `createTempFile`, `exec`, `cleanup`. Results use a `Result`
frame (`{}` plus payload where applicable); errors use an `Error` frame with
`{"code", "message", "path"?, "exitCode"?}`. `Ping` echoes as `Ping`.

`ExecResult` payload layout on the wire: raw stdout bytes followed by raw
stderr bytes; result JSON carries `exitCode`, `stdoutLength`, `durationMs`.

## Limits / non-goals

- No real SSH connection, daemon binary/deployment, or OS-process transport is
  implemented; `EnvTransport` is the integration point for a host-provided
  transport (SSH, child process, network).
- No local OS `ExecutionEnv` layer; `ExecutionEnv.Memory` is deterministic and
  `ExecutionEnv.Remote` talks to any `EnvTransport`.
- No pty/kept terminals, persistent process handles, file watchers, file
  search, output spill, streaming events, cancel/abort frames, or multiplexed
  concurrent requests. The protocol codec defines the frame kinds, while the
  current client/daemon exchange one request and one response synchronously.
- Memory uses a virtual tree and scripted `exec`; it ignores `ExecOptions.cwd`,
  `env`, and `inherit_env` (timeout `0` is validated). Symlinks and special
  files are not created by the Memory layer; `FileKind.Symlink` remains in the
  public type/protocol.

## Verify

```sh
blood check
blood test
blood lint
```

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); the wire protocol follows pi-env's
documented protocol semantics under pi's MIT license. See
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for full attribution and
third-party licenses.
