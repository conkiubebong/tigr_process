# Testing and performance

## Run the tests

```
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1 [-Daomai <daomai.exe>] [-Linux] [-Posix <tigr-posix folder>] [-Go] [-Rust] [-Record]
```

| Part | Checks |
|---|---|
| `process_probe` | snapshot parsers |
| `test_command` | 909 (also run as a Linux build with `-Linux`) |
| `test_spawn` | 84, with real child processes (`tests/helper.tg`) |
| `test_unix_core` | 23 |
| `test_win_list` | 6 |
| golden comparison | 56 commands identical to Rust `std::process` (+ `wait-timeout`), 45 identical to Go `os/exec`; the other 11 are Windows batch and cleared-environment cases that Go handles differently (`SKIP` in `tests/golden/go.txt`) |

`-Go` and `-Rust` rebuild the drivers (`tests/golden_go`, `tests/golden_rust`) and check they still give the recorded `tests/golden/*.txt`; `-Record` rewrites them. Quoting was also compared with Go's `syscall.EscapeArg` on 830 strings (the vectors used by `test_command`) and by a round trip of 130 arguments through `CommandLineToArgvW`.

`tests/test_proc_stat.tg` is not part of `run_tests.ps1`: run `python3 tests/reference_proc_stat.py SCRATCH_DIR` on Linux, then give that directory to the test built for Linux.

### Linux (`-Linux`, or `tests\linux\run_linux.ps1`)

Needs WSL Debian and Go. `test_unix_core`; the 90 cases of `tests/linux/cases.txt`, identical to Rust `std::process` (90 of 90) and Go `os/exec` (89 of 90; the difference is Go setting `PWD`), through both `posix_spawn` and the fork path; `proc_find_program` identical to `exec.LookPath` on 22 names with an absolute and a relative `PATH`; `test_adapter`, 71 checks (results, start errors, limits, timeouts, process trees, signal mask, descriptor and zombie leaks, large pipes, parallel children, `kill()`, environment). The recorded driver output was made with Rust 1.100 and Go 1.27.

## Performance

Figures recorded on the development PC when the adapters were written; they depend on the machine.

`tests/bench_spawn.tg` (Windows): a trivial child starts and finishes in 54 ms (almost all of it the child's own start-up); 20 MB of output is captured in 0.76 s (26 MB/s) and drained and discarded in 0.43 s when `max_output` is small.

Linux (WSL2; `tests/linux/test_adapter.tg`, `tests/golden_go/bench`, `tests/golden_rust/src/bin/bench_linux.rs`):

| | tigr-process | Go `os/exec` | Rust `std::process` |
|---|---|---|---|
| spawn + wait of `/bin/true` | 1.4 to 1.6 ms | 1.1 ms | 1.4 ms |
| capture 20 MB of output | 200 ms (100 MB/s) | 91 ms | 40 ms |
| 100 MB drained and discarded | 63 to 108 ms (through the pipe, `max_output` 1000) | 23 ms (to `/dev/null`) | 29 ms (to `/dev/null`) |
| 8 MiB through `cat` | 116 to 147 ms | not measured | not measured |

The capture speed is the cost of storing bytes as `list[int]`. With a 96 MB heap a spawn took 0.9 ms through `posix_spawn` and 3.4 ms through `fork`.
