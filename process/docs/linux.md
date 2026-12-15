# Linux

`proc_linux` has the same API as `proc_windows` on Linux x86-64. It uses [tigr_posix](https://github.com/conkiubebong/tigr_posix).

```tigr
from proc_command import ProcCommand, ProcResult
from proc_linux import proc_run


def main() -> None:
    r: ProcResult = proc_run(ProcCommand("sh").arg("-c").arg("echo hello; exit 3").timeout(5000))
    print(r.out_text())
    print(r.status_text())    # exit status: 3


main()
```

```
daomai build app.tg --target=linux-x64 --path <tigr_posix folder> -o app
```

## Behaviour

- **No shell.** `posix_spawn`, or `fork` + `execve` when the file is not an ELF binary or a `#!` script (see tigr_posix: the FFI would otherwise bind the compatibility `posix_spawn` that runs such a file through `/bin/sh`). A text file without `#!` is `ENOEXEC`, as in Go. `argv[0]` is the name as given.
- **A real exec error.** `ENOENT`, `EACCES`, `ENOTDIR`, `E2BIG` and so on come back as the errno of the failed `execve` or `chdir`: `started` is False, `os_error` holds it and `error` reads like `No such file or directory (os error 2)`. A bare name that is not on `PATH` is `program not found` (`os_error` 2).
- **Look-up.** A bare name is searched in the child's `PATH`. A hit through a relative `PATH` entry is refused, and a directory or non-executable file is skipped. A program name containing `/`, such as `./x`, is executed as given.
- **Working directory.** A relative program name containing `/` combined with `current_dir` is resolved in the new directory.
- **Environment.** Unchanged, the child inherits the caller's. Changed with `env_set`, `env_remove` or `env_clear`, the block is built from the caller's variables and the changes, sorted by name.
- **No threads.** One `poll(2)` over the output pipes and, while input is left, the input pipe (64 KiB pieces); it looks at the child at least every 50 ms. A child that stops reading just ends the feeding. To make this work `SIGPIPE` is set to ignored in the caller when there is input, and stays ignored; the child gets the default.
- **Timeouts end the tree.** With `kill_tree` the child leads a process group, and a timeout or `kill()` stops every level of descendants (including one that called `setsid`) before sending `SIGKILL`. The price: the child is not in the terminal's foreground group, so Ctrl-C does not reach it. Set `cmd.kill_tree = False` to keep the caller's group.
- **A clean child.** Empty signal mask, `SIGPIPE` at its default, only descriptors 0 to 2, standard input from `/dev/null` unless given.
- **Exact status.** `code` for an exit; `signal` and `core_dumped` for a death by signal (`code` is -1).

`proc_use_fork(True)` selects the fork path. Both paths give the same results; the fork path is slower with a large heap.
