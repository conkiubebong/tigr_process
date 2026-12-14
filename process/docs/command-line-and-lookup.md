# Command line, environment and look-up

Everything here is in `proc_command`, which makes no system call, so it builds and tests on Windows and Linux.

## Windows command line

`proc_quote_arg(arg, force_quotes)` quotes an argument when it is empty or holds a space or tab, doubles a backslash only in front of a `"` or the closing quote, and escapes every `"`. `proc_make_command_line(program, args, force_quotes)` always quotes the program name (Rust).

```tigr
from proc_command import proc_make_command_line


def main() -> None:
    print(proc_make_command_line("app.exe", ["plain", "two words", ""], False))
    # "app.exe" plain "two words" ""


main()
```

## Batch files

`proc_is_batch(path)` is True for `.bat` and `.cmd`. `proc_make_bat_command_line(script, args, force_quotes)` returns `ProcBat` (`ok`, `line`, `error`): the command for `cmd.exe` with Rust's hardened quoting (the CVE-2024-24576 "BatBadBut" fix). `"` is doubled, `%` and CR are neutralised, and line breaks in arguments and `"`, `^`, `%` or a trailing backslash in the script name are refused. `proc_bat_arg(arg, quote_in)` quotes one argument.

## Environment

- `proc_env_merge(base, cmd)`: Windows rules. Names compared ignoring case, sorted as CreateProcess requires.
- `proc_env_merge_unix(base, cmd)`: names compared exactly and sorted by name, as Rust does for `execve`.
- `proc_env_split(entry)` gives `[name, value]`; `proc_env_key_order(a, b)` compares Windows names.

The `env_set`, `env_remove` and `env_clear` calls apply in order. The caller's own environment is never modified. `proc_spawn` refuses a NUL in an environment name or value (`nul byte found in provided data`), as Rust does; in v0.3.0 and earlier, on Windows, the text after a NUL became another variable of the child.

## Program look-up

The look-up is Go's `LookPath`, split into a plan (the files to test, in order) and a resolver, so the core never touches the file system.

1. `proc_look_plan_windows(file, path_value, pathext_value, dot_ok)` or `proc_look_plan_unix(file, path_value)` gives a `ProcLookPlan`.
2. Fill a list with the full path of each candidate in `plan.cand` that is a file, `""` for the others.
3. `proc_look_resolve(plan, full)` gives `ProcLook`: `status` (`LOOK_OK`, `LOOK_NOT_FOUND`, `LOOK_DOT`, `LOOK_INVALID`), `path`, `error`.

`LOOK_DOT` means the only hit is relative to the current directory (Go's `ErrDot`, the "program in the current folder" attack); it is not run unless the caller allows it. `proc_path_exts(value)` splits `PATHEXT`. The adapters' `proc_find_program` does all three steps.

## Paths

Go's `filepath` rules, each taking a `windows` flag: `proc_clean_path`, `proc_join`, `proc_split_list`, `proc_volume_len`, `proc_is_abs`, `proc_is_sep`, `proc_ext`, `proc_base`.

## Output and text

- `ProcBuffer(max)`: bounded capture with `add(chunk, n)`, `add_ints(chunk, n)`, `truncated()`; fields `data`, `dropped`, `total`.
- `proc_exit_text(code)`, `proc_signal_name(sig)`, `proc_hex(v)`.
- `proc_utf8_bytes(text)`, `proc_utf8_text(bytes)`, `proc_units(text)` (UTF-16 code units), `proc_has_nul(text)`.
