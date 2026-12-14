# Running commands

Import `ProcCommand` and `ProcResult` from `proc_command`, and `proc_run` or `proc_spawn` from `proc_windows` (Windows x64) or `proc_linux` (Linux x86-64). The compiler cannot pick the adapter by target, so the import line chooses it.

The adapters call the operating system through the FFI, so build a native program: `daomai build app.tg -o app.exe`, or `daomai build app.tg --target=linux-x64 -o app`.

## Describe a command

`ProcCommand(program)` with these chainable methods: `arg(a)`, `add_args(list)`, `env_set(name, value)`, `env_remove(name)`, `env_clear()`, `current_dir(dir)`, `input(bytes)`, `input_text(text)`, `limit_output(n)`, `timeout(ms)`.

| Field | Default | Meaning |
|---|---|---|
| `max_output` | 1048576 | bytes kept per stream; the rest is read and dropped |
| `timeout_ms` | -1 | kill the child after this long; negative waits for ever |
| `kill_tree` | True | a timeout or `kill()` also ends the child's own children |
| `force_quotes` | False | quote every argument (Windows) |
| `merge_stderr` | False | deliver error output in `stdout`, interleaved |
| `show_window` | False | allow a console window (Windows) |

## Run and read the result

`proc_run(cmd)` blocks until the child ends or its timeout passes. Nothing raises for a failed start or a bad exit code.

| `ProcResult` | Meaning |
|---|---|
| `started`, `error` | False and a message such as `program not found` or the system's text if it could not be created |
| `code` | exit code; -1 if it did not run or is unknown |
| `timed_out`, `elapsed_ms` | |
| `stdout`, `stderr` | captured bytes (`list[int]`) |
| `stdout_truncated`, `stderr_truncated` | more was written than kept |
| `signal`, `core_dumped`, `os_error`, `unix` | set by the Linux adapter; see [Linux](linux.md) |
| `success()` | started, not timed out, code 0 |
| `out_text()`, `err_text()` | UTF-8 decoding |
| `status_text()` | `exit code: 3` on Windows, `exit status: 3` or `signal: 9 (SIGKILL)` on Linux |

## Input

With `input` or `input_text` the bytes go to the child's standard input. Without them the child reads end-of-file at once. On Windows the input goes through a temporary file, so a large input cannot deadlock against output.

```tigr
from proc_command import ProcCommand, ProcResult
from proc_windows import proc_run


def main() -> None:
    cmd: ProcCommand = ProcCommand("sort").input_text("b\r\na\r\n").timeout(5000)
    r: ProcResult = proc_run(cmd)
    print(r.status_text())
    print(r.out_text())


main()
```

## Several children at once

`proc_spawn(cmd)` returns a `ProcChild`. Call `pump(wait_ms)` until it returns False, then `result()`. `wait()` blocks to the end and `kill()` ends the child.

```tigr
from proc_command import ProcCommand
from proc_windows import proc_spawn, ProcChild


def main() -> None:
    a: ProcChild = proc_spawn(ProcCommand("cmd").arg("/c").arg("echo").arg("one"))
    b: ProcChild = proc_spawn(ProcCommand("cmd").arg("/c").arg("echo").arg("two"))
    live_a: bool = True
    live_b: bool = True
    while live_a or live_b:
        if live_a:
            live_a = a.pump(5)
        if live_b:
            live_b = b.pump(5)
    print(a.result().out_text())
    print(b.result().out_text())


main()
```

## Other adapter functions

Both adapters export `proc_find_program(program, path_value, allow_dot)`, `proc_getenv(name)` and `proc_parent_env()`. `proc_windows` also exports `proc_is_file`, `proc_full_path`, `proc_env_is_set`, `proc_temp_dir`, `proc_system_dir` and `proc_os_error_text(code)`; its `ProcChild.drain()` moves waiting output into the buffers. `proc_linux` also exports `proc_use_fork(on)`.

`proc_windows` also exposes the Win32 values it uses: `PROC_WAIT_TIMEOUT`, `PROC_INVALID_HANDLE`, `PROC_CREATE_SUSPENDED`, `PROC_CREATE_UNICODE_ENVIRONMENT`, `PROC_CREATE_NO_WINDOW`, `PROC_STILL_ACTIVE`.
