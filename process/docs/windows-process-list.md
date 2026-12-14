# Windows process list

`proc_win_list` lists running processes on Windows x64. It is a native-build module (kernel32, psapi, ntdll).

```tigr
from proc_win_list import list_processes, ProcInfo


def main() -> None:
    for p in list_processes():
        if p.name != "":
            print(p.pid, p.name, p.memory_bytes)


main()
```

| Function | Gives |
|---|---|
| `list_pids()` | process ids (at most 4096) |
| `open_process(pid)` | a handle with query access, 0 on failure; the caller closes it with `CloseHandle` |
| `process_name(pid)` | executable file name, `""` if it cannot be opened |
| `process_memory(pid)` | working set in bytes, 0 if unavailable |
| `process_cpu_times(pid)` | `[kernel_ms, user_ms]`, `[]` if unavailable |
| `process_info(pid)` | a `ProcInfo` |
| `list_processes()` | a `ProcInfo` for every id |

`ProcInfo` fields: `pid`, `name`, `exe` (full path), `memory_bytes` (working set), `virtual_bytes` (the `PagefileUsage` counter, private committed bytes), `kernel_ms`, `user_ms`, `parent_pid`.

No function raises. A process that cannot be opened (access denied, or already gone) keeps its `pid` and has zero or empty fields.
