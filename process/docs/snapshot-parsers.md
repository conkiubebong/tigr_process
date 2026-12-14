# Snapshot parsers

`process` parses text that the caller already has; it runs no command and opens no file.

```tigr
from process import parse_proc_status, parse_meminfo, merge_snapshots, ProcessSnapshot


def main() -> None:
    p: ProcessSnapshot = parse_proc_status("Pid:\t1234\nVmRSS:\t2048\tkB\n")
    h: ProcessSnapshot = parse_meminfo("MemTotal: 4096 kB\nMemAvailable: 1024 kB\n")
    s: ProcessSnapshot = merge_snapshots(p, h)
    print(s.pid, s.rss_bytes, s.total_bytes, s.available_bytes)    # 1234 2097152 4194304 1048576


main()
```

| API | Behaviour |
|---|---|
| `ProcessSnapshot()` | empty snapshot: `pid`, `process_name`, `rss_bytes`, `virtual_bytes`, `cpu_ticks`, `total_bytes`, `available_bytes`, `error_line`. Zero means unavailable |
| `parse_proc_status(source)` | `Pid`, `VmRSS` and `VmSize` from Linux status text |
| `parse_proc_stat(source)` | PID and the full parenthesised command name; adds user and system CPU ticks if both and their sum fit a signed integer |
| `parse_meminfo(source)` | `MemTotal` and `MemAvailable` in bytes |
| `merge_snapshots(process, host)` | process fields from the first, host memory from the second; prefers the first nonzero `error_line` |
| `parse_tasklist_csv(source, wanted_name="")` | PID, name and resident bytes from the first matching Windows CSV row; an empty filter accepts any name |
| `parse_macos_ps(source, wanted_name="")` | the same from the first matching row of `ps -axo pid=,rss=,comm=` |

macOS parsing is exercised with fixture text only.
