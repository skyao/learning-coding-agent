---
title: "GitHub #2579：Antigravity CLI 磁盘写入问题在 1.5.31 确认已修复"
linkTitle: "CLI 磁盘写入修复确认"
date: 2026-12-15
originalTitle: "agy 1.5.31 still has the background task O_TRUNC full-log rewrite bug (fixed in Desktop 2.40.1)"
sourceUrl: "https://github.com/google-antigravity/antigravity-cli/issues/2579"
altUrls: []
author: "noobjun"
publisher: "GitHub（google-antigravity/antigravity-cli）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [antigravity]
updatedAt: "2026-12-15"
---

{{< source-info >}}

**收录说明**：直接下载 issue 网页，从页面内嵌数据提取 issue 正文与全部 3 条评论，按时间排序并为每条评论保留作者与时间标题。原文存为 original.md。

**内容摘要**：noobjun 于 2026-12-15 提交 #2579，称 Antigravity Desktop 2.40.1 已修复后台磁盘写入过多的问题，但 agy 1.5.31（macOS Apple Silicon / arm64）仍复现 #1641 中的全文件 O_TRUNC 重写：2 MB 日志每追加 7 字节就触发 2,101,248 B 物理写入。评论者指出 Linux 上的 agy 1.5.31 已使用 O_APPEND，1.5.31 更新日志也写明改为增量追加 UTF-8 输出。noobjun 随后确认是误报：测试进程实际运行的是内存中的 1.5.30，auto_updater 在启动 3 秒后将磁盘上的二进制换成 1.5.31。重新在全新的 1.5.31 进程中测试，O_TRUNC 从 3/3 次降为 0/3 次，每 tick 物理写入降至 4,096 B–20,480 B，并关闭了 issue。

**保留理由**：该 issue 记录了一次由自动更新替换磁盘二进制导致的版本误判，并提供了 1.5.31 在 macOS arm64 上修复磁盘写入问题的复测数据。

---

Issue #2579 · 状态：CLOSED · 由 noobjun 于 2026-12-15 提交 · 更新于 2026-12-15

Antigravity Desktop **`2.40.1`** 已发布针对过度后台磁盘写入问题的修复（将 `task-*.log` 持久化切换为仅追加），但最新的 CLI 二进制（**`agy 1.5.31`**，macOS Apple Silicon / arm64）仍复现 #1641 中跟踪的整文件 `O_TRUNC` 重写 bug。

### 在 `agy 1.5.31`（macOS arm64）上验证
运行两个后台 `run_command` 任务（`WaitMsBeforeAsync: 500`），它们先各发出一次初始突发，等待 2 s，然后每隔 1.5 s 发出 7 字节的行（`tick 1`..`tick N`），同时在父 `agy` 进程上采样 `proc_pid_rusage`，并每 0.5 ms 轮询 `task-*.log` 的 `st_size` / `st_ino`：

- **512 KB 日志（`task-8.log`，`524,801 B`）：** 每行 7 字节触发 **532,480 B** 物理写入（约 `840–905 KB` 逻辑写入）。
- **2 MB 日志（`task-64.log`，`2,099,203 B`，inode `43823844`）：** 每行 7 字节触发 **2,101,248 B** 物理写入（约 `2.38–2.40 MB` 逻辑写入）—— 与日志大小精确成 4 倍比例。
- **每个 tick 都在同一 inode（`43823844`）上直接观察到 `O_TRUNC`：**
  - `2,099,203 B → 0 B → 2,099,211 B`
  - `2,099,211 B → 0 B → 2,099,219 B`
  - `2,099,219 B → 0 B → 2,099,227 B`

### 请求
请将 Desktop `2.40.1` 的仅追加修复向后移植/发布到下一个 `agy` CLI 版本（`1.5.32`+），这样 CLI 用户就不会在长时间运行的后台任务上继续遭遇二次方 SSD 写入放大。

## 评论：leto-ux（2026-12-15T13:46:49Z）

在 Linux 的 `agy 1.5.31` 上似乎已修复
```
[pid 389719] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389717] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389705] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
[pid 389717] openat(..., "task-33.log", O_WRONLY|O_CREAT|O_APPEND|O_CLOEXEC, 0644) = 36
```

## 评论：probitcarwyn（2026-12-15T14:39:56Z）

来自 [1.5.31 更新日志](https://antigravity.google/docs/changelog/?tab=cli#rel-cli-1.5.31) 修复项：

> 修复了长时间运行或输出冗长（verbose）的后台 shell 命令每秒重写其整个累积任务输出日志的问题，改为仅增量追加新的 UTF-8 输出，并在持续写入错误时退避。

## 评论：noobjun（2026-12-15T14:40:28Z）

谢谢 @leto-ux —— 你说得对，为这场虚惊抱歉！

检查了 `lsof` 和测试进程的启动日志：我们的会话在 `22:45:21` 启动，运行的是 **`1.5.30`**，而 `auto_updater` 在 3 秒后（`22:45:24`）将磁盘上的 `/opt/homebrew/bin/agy` 换成了 **`1.5.31`**，把正在运行的二进制重命名为 `.old`。因此 `agy --version` 报告的是 `1.5.31`，而我们的复现实际上仍在内存中执行 `1.5.30`。

在 macOS arm64 上全新的 `agy 1.5.31` 进程中（其启动日志中已验证 `Language server version: 1.5.31`）重新运行完全相同的 2 MB 后台任务复现：
- **`O_TRUNC` 降为 `0 B`：** `0 / 3` 个 tick（而 `1.5.30` 上为 `3 / 3`）
- **每个 7 字节 tick 的物理写入：** `4,096 B`–`20,480 B`（而 `1.5.30` 上每个 tick 为 `2,101,248 B`）

确认已在 macOS arm64 的 **`agy 1.5.31`** 上修复。关闭！
