# Platforms, limits and troubleshooting

## Platforms

| Import | Windows x64 | Linux x86-64 |
|---|---|---|
| `proc_command`, `process` | verified | verified (WSL2 Debian 13) |
| `proc_windows`, `proc_win_list` | verified | not available |
| `proc_linux` | not available | verified (needs glibc 2.29 or newer and tigr_posix) |

macOS and Android adapters are not implemented or tested. Running as root, aarch64 and other distributions have not been tested.

## Limits

- `proc_linux` is single threaded and assumes its caller is too. It looks at the child at least every 50 ms, so the exit of a child whose pipes a grandchild still holds open is noticed within 50 ms.
- Captured bytes are `list[int]` (8 bytes each); keep `max_output` modest.
- A grandchild that keeps the output pipe open is not waited for after the child exits; output it writes later is lost (Go would wait unless `WaitDelay` is set). Same on Linux.
- With DaoMai 0.2.4 the Linux back end left the process exit status at 0 after an uncaught error, so the Linux tests check the printed `passed=N failed=0` line.
- `which` crate: only its `PATH` / `PATHEXT` ideas were used; the look-up follows Go, which refuses a program found only in the current directory.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `daomai run` cannot run the adapter | Build natively with `daomai build` |
| Import of `posix` not found on Linux | Add tigr_posix with `--path` |
| `started` is False, `error` is `program not found` | A bare name that is not on `PATH` |
| `error` mentions a program relative to the current directory | The only hit is in the current directory; give a path with a directory part |
| `stdout_truncated` is True | Raise `limit_output` |
