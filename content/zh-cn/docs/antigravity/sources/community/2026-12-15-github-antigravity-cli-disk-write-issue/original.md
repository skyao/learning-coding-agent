来源：https://github.com/google-antigravity/antigravity-cli/issues/2579
取文：2026-12-16，直接下载网页，从页面内嵌数据提取 issue 正文与全部 3 条评论

Issue #2579 · State: CLOSED · Opened by noobjun on 2026-12-15 · Updated 2026-12-15

Antigravity Desktop **`2.40.1`** shipped the fix for excessive background disk writes (switching `task-*.log` persistence to append-only), but the latest CLI binary (**`agy 1.5.31`**, macOS Apple Silicon / arm64) still reproduces the full-file `O_TRUNC` rewrite bug tracked in #1641.

### Verified on `agy 1.5.31` (macOS arm64)
Ran two backgrounded `run_command` tasks (`WaitMsBeforeAsync: 500`) that emitted an initial burst once, waited 2 s, and then emitted 7-byte lines (`tick 1`..`tick N`) spaced 1.5 s apart while sampling `proc_pid_rusage` on the parent `agy` process and polling `task-*.log` `st_size` / `st_ino` every 0.5 ms:

- **512 KB log (`task-8.log`, `524,801 B`):** each 7-byte line triggered **532,480 B** physical writes (`~840–905 KB` logical writes).
- **2 MB log (`task-64.log`, `2,099,203 B`, inode `43823844`):** each 7-byte line triggered **2,101,248 B** physical writes (`~2.38–2.40 MB` logical writes) — exact 4x scaling with log size.
- **Direct `O_TRUNC` observed on every tick** on the same inode (`43823844`):
  - `2,099,203 B → 0 B → 2,099,211 B`
  - `2,099,211 B → 0 B → 2,099,219 B`
  - `2,099,219 B → 0 B → 2,099,227 B`

### Ask
Please backport / ship the Desktop `2.40.1` append-only fix in the next `agy` CLI release (`1.5.32`+) so CLI users aren't still hitting quadratic SSD write amplification on long-running background tasks.

## Comment by leto-ux (2026-12-15T13:46:49Z)

Seems to be fixed on linux `agy 1.5.31`
```
[pid 389719] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389717] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389705] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389717] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
```

## Comment by probitcarwyn (2026-12-15T14:39:56Z)

From [1.5.31 Changelog](https://antigravity.google/docs/changelog/?tab=cli#rel-cli-1.5.31) Fixes:

> Fixed long-running or verbose background shell commands rewriting their entire accumulated task output log every second by appending only new UTF-8 output incrementally and backing off on persistent write errors.

## Comment by noobjun (2026-12-15T14:40:28Z)

Thanks @leto-ux — you're right, and sorry for the false alarm!

Checked `lsof` and the startup log on the test process: our session had started at `22:45:21` running **`1.5.30`**, and `auto_updater` swapped `/opt/homebrew/bin/agy` to **`1.5.31`** on disk 3 seconds later (`22:45:24`), renaming the running binary to `.old`. So `agy --version` reported `1.5.31` while our repro was actually still executing `1.5.30` in memory.

Re-ran the exact same 2 MB background-task repro inside a fresh `agy 1.5.31` process (verified `Language server version: 1.5.31` in its startup log) on macOS arm64:
- **`O_TRUNC` drops to `0 B`:** `0 / 3` ticks (vs `3 / 3` on `1.5.30`)
- **Physical write per 7-byte tick:** `4,096 B`–`20,480 B` (vs `2,101,248 B` every tick on `1.5.30`)

Confirmed fixed in **`agy 1.5.31`** on macOS arm64 as well. Closing!
