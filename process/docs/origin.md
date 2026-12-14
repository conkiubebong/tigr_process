# Origin and changes

## Origin

Behaviour ported (rules, not code copied verbatim) from:

- Rust standard library, `std::process::Command` on Windows: `append_arg`, `make_command_line`, `append_bat_arg`, `make_bat_command_line`, `make_envp` (rust-lang/rust, `library/std/src/sys/process/windows.rs`, `sys/args/windows.rs`, master, December 2026). MIT OR Apache-2.0.
- Go 1.27.4 `os/exec` (`lp_windows.go`, `lp_unix.go`), `syscall.EscapeArg`, `makeCmdLine`, `createEnvBlock`, `path/filepath` (`Clean`, `Join`, `SplitList`, `volumeNameLen`). BSD-3-Clause.
- Linux (0.3.0): Go `syscall/exec_linux.go` and `os/exec` (`lp_unix.go`, `exec.go`; BSD-3-Clause): the fork and exec sequence, `LookPath`, `ErrDot`; Rust `std::sys::process::unix` and `ExitStatus` formatting: environment block, signal mask and `SIGPIPE` reset, exit status text.
- `wait-timeout` 0.2.1 (alexcrichton/wait-timeout), MIT OR Apache-2.0: timeout wait and kill.
- `which` 6.0.3 (harryfei/which-rs), MIT: `PATH` / `PATHEXT` search ideas.

The upstream licence texts are in [LICENSE-UPSTREAM](../LICENSE-UPSTREAM).

## Changes

- No breaking changes.
- 0.3.0 adds the import `proc_linux` (and its use of tigr-posix) and, in `proc_command`, `ProcResult.signal`, `core_dumped`, `os_error`, `unix` (defaults 0, False, 0, False, so a Windows `status_text()` is unchanged), `proc_signal_name`, `proc_env_merge_unix` and `ProcBuffer.add_ints`. The `proc_win_list` import lists Windows processes.
- 0.2.0 added `proc_command` and `proc_windows`; `process` is unchanged since 0.1.3.

## Consumers

At the time of the 0.3.0 release the only importer of `process`, `proc_command` and `proc_windows` outside this repository was the private DaoMaiViewPhone-Tigr port (`ProcCommand`, `ProcResult`, `proc_run`, `proc_utf8_text`).
