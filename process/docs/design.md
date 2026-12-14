# Design

The module follows Go's small surface and Rust's careful Windows rules, and keeps the decisions (`proc_command`) apart from the system calls (the adapters).

- **No shell.** On Windows the program is started by CreateProcessW, never through `cmd /c`, except a `.bat` or `.cmd`, which needs `cmd.exe` and then gets Rust's hardened quoting.
- **Bounded, drained output.** Standard output and error are pipes read while the child runs. At most `max_output` bytes of each are kept; the rest is read and dropped, so a chatty child never blocks and memory stays bounded. Go and Rust have no limit.
- **Input through a file (Windows).** Writing a large input can then never deadlock against output (Go and Rust use a thread).
- **Timeouts.** `timeout_ms` ends the child and, with `kill_tree`, its children (a job object on Windows). Only a timeout or `kill()` does this; a normal exit leaves a daemon the child started alone (adb's server). This is Go's `CommandContext` plus `wait-timeout`, with a tree kill neither has.
- **Single thread.** `proc_run` polls. For many children use `proc_spawn` and `pump`.
- **Results are values.** Nothing raises for a failed start or a bad exit code.

## Differences from Go and Rust (on purpose)

| | Go | Rust | tigr-process |
|---|---|---|---|
| program name in the command line | as given, quoted if it has a space | always quoted | always quoted (Rust) |
| search for the program | PATH, PATHEXT, cwd first with `ErrDot` | child PATH, app dir, system dirs, `.exe` only | Go's |
| `.bat` / `.cmd` | plain CreateProcess (unsafe args) | cmd.exe with hardened quoting | Rust's |
| cleared environment | adds `SYSTEMROOT` | stays empty | stays empty (Rust) |
| Windows: relative program with a working directory | relative to the directory | relative to the caller's | relative to the caller's (Rust) |
| output | unbounded | unbounded | bounded, `truncated` flag |
| kill on timeout | the process | the process | the process and its children |
| Linux: working directory | sets `PWD` in the child | does not | does not (Rust) |
| Linux: text file without `#!` | `ENOEXEC` | runs it with `sh` (libc `execvp`) | `ENOEXEC` (Go) |
| Linux: environment block | caller's order, changes appended | sorted | sorted (Rust) |
| Linux: look-up PATH after `env_set("PATH", ...)` | the caller's `PATH` | the child's | the child's (Rust) |
| Linux: a grandchild holding the output pipe at a timeout | `Wait` blocks until it ends (without `WaitDelay`) | joins the readers: blocks | the whole tree is killed |
