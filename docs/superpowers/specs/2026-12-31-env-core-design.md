# Env P2 设计（Blood 原生）

日期：2026-12-31

## 目标

在 Blood workspace 中实现 `packages/env`（包名 `env`），提供 pi `packages/env`
风格的核心远程/本地执行环境能力：

- 统一的 `ExecutionEnv` 效应接口：路径解析、文本/二进制文件读写、目录与文件管理、
  临时文件、脚本化/远端命令执行与清理
- 类型化错误：`FileError`、`ExecutionError`、`EnvError`，以及稳定的 wire code
- pi-env 风格二进制帧协议（16 MiB 帧上限、大端长度、JSON 头 + 原始 payload）
- 确定性内存 layer `ExecutionEnv.Memory`（可脚本化 `exec`）
- 协议服务端分发 `daemon_exchange` 与内存传输层 `EnvTransport.InMemory`
- 远端客户端 layer `ExecutionEnv.Remote`（hello/info 缓存、端侧路径解析、
  payload 往返、FileError/ExecutionError 映射），可由宿主替换为 SSH/进程传输

## 非目标

- 不实现真实 SSH 连接/daemon 部署/远端二进制打包；传输抽象 `EnvTransport` 留给宿主
- 不实现 pty/kept terminal、后台 process 句柄、HTTP 转发、文件 watch、文件搜索、
  输出 spill、事件流与多路复用；当前协议是同步请求/响应
- 不实现本地 OS 文件系统/进程 layer；生产侧可由宿主基于 `std.sys` 实现
  `ExecutionEnv` 或作为 daemon 后端
- 不追求 Node 全部错误码与符号链接/特殊文件语义；Memory 使用虚拟目录树，
  `FileKind.Symlink` 保留在类型与协议中

## 约束

- Blood 0.0.27，使用 `service`/`layer`/`needs`/`provide`、typed `Result`
- 测试不访问外网、不读写真实磁盘/进程；全部使用内存 layer 与确定性脚本
- 不照搬 TypeScript；包名、namespace 为 `env`，无 `Pi` 前缀标识符
- 不改变已有包行为；新增包后 `blood check`、`blood test`、`blood lint` 全通过

## 架构

```text
packages/env/
├── types.blood        错误/文件/执行类型、构造器、wire code 映射
├── paths.blood        平台路径 normalize/resolve/join/basename/parent/root
├── services.blood     ExecutionEnv / EnvTransport 服务与文本写辅助
├── json_helpers.blood 私有 JSON 编解码帮手
├── protocol.blood     Frame/FrameKind、单帧与多帧编解码
├── memory.blood       MemoryEnvOptions/MemoryExecScript、ExecutionEnv.Memory
├── daemon.blood       daemon_exchange（ExecutionEnv 之上的协议服务端）
├── transport.blood    EnvTransport.InMemory（串起 daemon 与内存执行环境）
├── remote.blood       RemoteEnvOptions、ExecutionEnv.Remote（协议客户端）
├── memory_tests.blood / protocol_tests.blood / remote_tests.blood
├── paths_tests.blood
└── README.md
```

分层关系：

```blood
provide { ExecutionEnv.Memory(options), EnvTransport.InMemory } {
    provide { ExecutionEnv.Remote(remote_options) } {
        // ExecutionEnv 解析为 Remote；Remote 把请求帧交给
        // EnvTransport.InMemory -> daemon_exchange -> 内层 Memory
    }
}
```

`ExecutionEnv.Remote` 声明 `needs { ExecutionEnv, EnvTransport }` 以形成 Blood
包装 layer；hello 失败时回退到内层 `ExecutionEnv.info()`。

### 1. 类型与路径

`FileKind { File, Directory, Symlink }`；`FileErrorCode`：
`Aborted / NotFound / PermissionDenied / NotDirectory / IsDirectory / Invalid /
NotSupported / Unknown`；`ExecutionErrorCode`：`Aborted / Timeout /
ShellUnavailable / SpawnError / CallbackError / Unknown`；`EnvErrorCode`：
`Transport / Protocol / FrameTooLarge / MalformedFrame / UnexpectedFrame /
Remote / Unsupported`。

`FileInfo { name, path, kind, size, mtime_ms }`；`EnvInfo { id, platform,
arch, home, cwd }`；`ExecCommand` 为 `.Shell { command }` 或
`.Argv { argv }`；`ExecOptions { cwd: Option<str>, env: Vec<(str,str)>,
inherit_env: bool, timeout_ms: Option<u64> }`；`ExecResult { exit_code: i64,
stdout: Vec<u8>, stderr: Vec<u8>, duration_ms: u64 }`。

路径规则：
- `platform == "windows"` 使用 `\` 规范化并识别盘符（如 `C:\`）；否则使用 `/`
- `~` / `~/x` 按 `EnvInfo.home` 展开；`file://` URL 转为路径（简单前缀处理）
- 相对路径相对 `EnvInfo.cwd`；normalize 折叠 `.`/`..` 与重复分隔符
- `join_path` 按平台 join 后 normalize；`path_root`/`path_parent`/`path_basename`
  支持 Memory/Remote 使用

### 2. `ExecutionEnv` 与 `EnvTransport` 服务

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

`write_text_file(path, content)` / `append_text_file(path, content)` 为基于
`ExecutionEnv.write_file` / `append_file` 的公开辅助函数。

### 3. 协议

帧格式与 pi-env 一致：

```text
u32 length (body length, big-endian)
u8  type (1=Request 2=Result 3=Error 4=Event 5=Cancel 6=Ping)
u32 id (big-endian)
u32 jsonLength (big-endian)
json (UTF-8 object)
payload (raw bytes, body length - 9 - jsonLength)
```

- 帧总 body 上限 16 MiB；超限、截断、未知 type、坏 UTF-8 返回 `EnvError`
- `encode_frame(frame) -> Result<Vec<u8>, EnvError>`
- `decode_frame(bytes: [u8]) -> Result<Frame, EnvError>` 只接受恰好一帧
- `decode_frames(bytes: [u8]) -> Result<Vec<Frame>, EnvError>` 顺序解析多帧
- 请求 JSON：`{"op": "...", ...}`；响应 Result JSON 为操作结果；Error JSON
  为 `{"code": "...", "message": "...", "path"?: "...", "exitCode"?: N}`
- `hello` 请求 `{op:"hello", protocol:1}`，响应 `{protocol:1, version:"0.1.0",
  platform, arch, home, cwd}`；客户端校验协议版本 1
- 文件操作使用绝对路径；`writeFile`/`appendFile` 内容放 payload；`read*`
  内容返回 payload；`exec` payload 为 `stdout || stderr`，JSON 带 `exitCode`,
  `durationMs`, `stdoutLength`

### 4. Memory layer

`MemoryEnvOptions` 字段：`id, platform, arch, home, cwd, tmp_dir, exec_script`，
`default()` 为 `memory / linux / x64 / /home/user / /workspace / /tmp / []`。
`MemoryExecScript.ok(command, result)` / `.fail(command, error)` 脚本化 `exec`；
未匹配命令返回 `ExecutionErrorCode.SpawnError`。

- 线程安全：`Mutex<MemoryState>`；`Map<str, MemNode>` 虚拟目录树
- 初始化创建 root、home、cwd、tmp_dir 目录；确定性 `clock_ms` 计数与临时名
  `<prefix><6位序号>` / `<prefix><6位序号><suffix>`
- `write_file` 自动创建缺失父目录；`append_file` 要求父目录存在（文件不存在则创建）
- `create_dir(recursive=true)` 自动建父目录、已存在目录可接受；非递归已有目录或文件
  返回 `Unknown`；父路径是文件返回 `NotDirectory`
- `remove`：缺省文件在 `force=true` 时成功，否则 `NotFound`；目录非递归返回
  `Invalid`；递归删除子孙；禁止删除虚拟根
- `list_dir` 返回直接子项并按 name 字节序稳定排序；`canonical_path` 要求路径存在
- `read_text_file` 对非法 UTF-8 返回 `Invalid`；`truncate_file` 支持截断/零扩展
- `exec` 只查 `exec_script`，按命令完全匹配；`timeout_ms == 0` 返回 `Timeout`

### 5. daemon + 传输 + 远端客户端

`daemon_exchange(request_bytes)`：
- 解码 Request；Ping 回显 Ping；非 Request 返回 Unsupported 错误帧
- 按 `op` 分发到 `ExecutionEnv`；FileError -> Error 帧（FileError wire code +
  path）；ExecutionError -> Error 帧（ExecutionError wire code + exitCode）
- 未知 op / 缺字段 / 非法 JSON -> Error 帧 `invalid` / `unsupported`

`EnvTransport.InMemory` 实现 `exchange(frame) = Ok(daemon_exchange(frame))`，
需要内层 `ExecutionEnv`。

`RemoteEnvOptions { id, cwd, protocol_version }`，
`RemoteEnvOptions.new(id, cwd)` 默认协议版本 1。

`ExecutionEnv.Remote` 客户端：
- 惰性 `hello` 缓存 platform/arch/home；`EnvInfo.id` 用 options.id，
  `EnvInfo.cwd` 用 options.cwd
- 文件操作先在客户端 `resolve_path`，再发绝对路径请求；传输/协议错误映射为
  `FileError.Unknown`（带路径）
- `exec` 把 `cwd` 解析为绝对路径；响应错误映射为 `ExecutionError`，
  成功时按 `stdoutLength` 切分 payload 得到 stdout/stderr
- `write_file`/`append_file` 发送 payload；`read_text_file` 校验 UTF-8
- `cleanup()` 发 cleanup 请求并忽略失败

## 验证

- `paths_tests.blood`：Posix/Windows normalize、resolve（相对、`~`、`file://`）、
  join、basename/parent/root
- `protocol_tests.blood`：Request/Result/Error 与 payload 往返、多帧、截断/超长/
  未知 type/坏 JSON 错误
- `memory_tests.blood`：文件和目录全操作、错误码、临时名确定性、脚本 exec
  成功/失败/未匹配/零超时
- `remote_tests.blood`：嵌套 `provide` 下 Memory -> InMemory -> Remote 往返，
  文本/二进制含 NUL 字节、目录/重命名/临时/exec、错误映射、hello 缓存与自定义
  传输错误
- 全量 `blood check && blood test && blood lint`
