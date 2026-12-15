# tigr_process

Start a program and collect what it prints, on Windows and on Linux, following the argument, environment and `PATH` rules of Rust `std::process` and Go `os/exec`. Also lists Windows processes and parses process snapshot text. Verified on Windows x64 and Linux x64.

## Install

```
daomai install tigr_process
```

`proc_linux` also needs [tigr_posix](https://github.com/conkiubebong/tigr_posix), which the published versions in `update.json` do not pull in; add it with `--path <tigr_posix folder>`. Windows programs never load it.

## Quick start

```tigr
from proc_command import ProcCommand, ProcResult
from proc_windows import proc_run


def main() -> None:
    r: ProcResult = proc_run(ProcCommand("cmd").arg("/c").arg("echo").arg("hello world").timeout(5000))
    if r.success():
        print(r.out_text())
    else:
        print(r.error, r.status_text())


main()
```

Build natively with `daomai build app.tg -o app.exe`. On Linux, import `proc_run` from `proc_linux` and build with `--target=linux-x64`.

## Imports

| Import | Gives | Page |
|---|---|---|
| `proc_command` | command builder, quoting, environment merge, `PATH` look-up (no system calls) | [Command line and look-up](process/docs/command-line-and-lookup.md) |
| `proc_windows` | run a command on Windows x64 | [Running commands](process/docs/running-commands.md) |
| `proc_linux` | the same on Linux x86-64 | [Linux](process/docs/linux.md) |
| `proc_win_list` | list Windows processes | [Windows process list](process/docs/windows-process-list.md) |
| `process` | parse `/proc`, `tasklist` and macOS `ps` text | [Snapshot parsers](process/docs/snapshot-parsers.md) |

Full index: [process/docs/README.md](process/docs/README.md). Licence: MIT or Apache-2.0.
