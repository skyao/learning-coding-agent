---
title: "GitHub #1641：Antigravity 后台任务日志每秒全量重写引发大量磁盘写入"
linkTitle: "后台任务日志反复重写"
date: 2026-11-18
originalTitle: "A background task's output file is rewritten in full every second while the command runs: 287 GB written in ~3.5 h for a 25 MB log (agy 1.5.11, Linux)"
sourceUrl: "https://github.com/google-antigravity/antigravity-cli/issues/1641"
altUrls: []
author: "FaridSafi 等（GitHub 用户）"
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

**收录说明**：直接下载 issue 网页，从页面内嵌数据提取 issue 正文与截至 2026-12-15 的全部 25 条评论，按时间排序并为每条评论保留作者与时间标题。原文存为 original.md。

**内容摘要**：FaridSafi 于 2026-11-18 在 Antigravity CLI 仓库报告 #1641，使用 agy 1.5.11（Linux x86_64）时，后台 run_command 任务持续刷新状态，导致 task-*.log 约每秒被截断并全量重写，日志增长到 25 MB。多名用户在 1.5.23、1.5.27、1.5.30 以及 macOS、Windows 和 Linux 上复现，并测得写入量随日志大小和运行时间呈二次增长；有分析指出 LogProgress 使用全文件读写而非 O_APPEND。2026-12-15 的评论称 Windows 上 GUI 版 Antigravity app v2.40.1 已修复，agy 1.5.31 的更新日志也列出增量追加修复，并在 macOS arm64 与 Linux 上验证有效。

**保留理由**：该 issue 汇集了多平台、多版本用户对后台任务日志写入放大的测量与根因分析，并记录了桌面端 2.40.1 与 CLI 1.5.31 修复的验证时间线。

---

Issue #1641 · 状态：OPEN · 由 FaridSafi 于 2026-11-18 提交 · 更新于 2026-12-15

**版本：** Antigravity CLI 1.5.11，Linux x86_64，模型 Orchestrator (Carbon)。

**发生了什么**
一个 `run_command` 步骤转入后台（WaitMsBeforeAsync 5000）且从未结束：一个测试运行器每秒重绘一次它的状态块。模型回合在约一分钟后结束了（最后一次模型调用 21:01:40），因此没有任何东西取消或读取该任务。从那时起，agy 进程大约每秒截断并重写该任务的完整输出文件 `~/.gemini/antigravity-cli/brain/<conversation>/.system_generated/tasks/task-107.log`。文件以约 1 KB/s 增长，达到 25 MB。

**证据（实测）**
- 以 5 ms 的间隔对文件大小采样 6 s（同一 inode），显示它会降到 0 然后以 1 MB 的步长回升到 25 MB，6 s 内发生 7 次。
- `/proc/<pid>/io` 的 write_bytes 在 10 s 内上升了 252 MB；自启动以来总计 287 GB。同一台机器上的其他 agy 进程：每个 0–3 GB，持续时间最长三天。
- 对话数据库保持很小（2.2 MB，180 步）。它的 WAL 在每次状态更新时重写同样的 4 个页面：那是 #1486，在这里影响较小（约 0.5 MB/s）。

**预期**
把新输出追加到任务日志，而不是整文件重写。理想情况下，还应该在回合结束后停止或标记一个孤立（orphaned）的后台任务。

**相关：** #1486（WAL 写入放大）。Google AI 论坛帖子 discuss.ai.google.dev/t/178195，「语言服务器（language_server）在终端命令频繁发出 \r 进度更新时导致极端磁盘写入」：为 38.9 MB 的任务日志写入了 573 GB（237,806 次回车更新）。该帖子将原因归于 SQLite 载荷重写，仅怀疑到日志；这里日志重写被测量为主要来源，WAL 为次要来源。

## 评论：levinhen（2026-12-04T03:53:20Z）

在 macOS（arm64）上的 agy 1.5.23 中仍然存在，而且不仅限于孤立的后台任务：一个普通命令如果持续输出约一分钟然后退出，也表现出相同的模式。

使用 `proc_pid_rusage`（agy 进程实际写入的物理字节数）测量，同时一个命令在约 70 s 内流式输出了约 9.6 MB 输出：

- `brain/<conversation>/.system_generated/tasks/task-N.log` 保持同一 inode，并在新输出到达时大约每秒从头重写。写入速率随着日志增大从约 1 MB/s 攀升到 11–15 MB/s。
- 该单个命令的总物理写入：约 446 MB，对应 9.6 MB 输出（约 46×）。
- 命令静默时没有写入，但下一行输出会再次重写整个日志（用 5.4 MB 日志和 60 s 暂停验证）。
- 命令结束时，日志还会再被复制一次到 `steps/N/output.txt`，因此每个命令的输出被存储两次。

同一台机器上通过另外两个 coding-agent CLI 运行同样的命令，写入量大约是其输出量的 1×。

因为每次重写都要付出当前日志大小的代价，总写入量随噪声命令运行时间的平方增长。一个以约 1 KB/s 打印输出的开发服务器，在第一个小时写入约 6.5 GB，8 小时约 400 GB。

+1 支持将新输出追加到任务日志，而不是截断并重写它。在该修复落地之前，提供一个限制或禁用任务日志持久化的设置会有帮助。

## 评论：rendoarsandi（2026-12-13T11:19:35Z）

在 **Antigravity CLI（`agy`）/ Language Server `1.5.30`**（Linux / Termux aarch64）上仍然复现。

### 复现与测量（`/proc/<ls_pid>/io`）
一次输出 200 KB 的 stdout，然后以每秒 8 字节打印 5 秒（新输出总计 **40 字节**）：

| 模式 | `wchar` 增量 | `write_bytes` 增量（实际磁盘 I/O） | 对话 `-wal` 增量 |
| --- | --- | --- | --- |
| 同步（5s） | 696,756 B (136.1 KB/s) | 589,824 B (115.2 KB/s) | +590,256 B |
| 后台任务（5s） | 3,148,052 B (**614.9 KB/s**) | 2,781,184 B (**543.2 KB/s**) | +1,606,808 B |

- 对于后台任务中 **40 字节** 的新输出，语言服务器向磁盘写入了 **2.78 MB**（约 70,000× 写入放大），在每个进度 tick 上重写约 205 KB 的 `.system_generated/tasks/task-*.log`，同时还伴随大量 32 KB 页面的 WAL 写入（另在 #1486 中跟踪）。
- 这在移动/嵌入式闪存（UFS/eMMC）以及桌面 SSD 上尤其糟糕。任务日志采用仅追加写入将消除整文件重写的放大。

## 评论：zhaob1n（2026-12-13T11:57:14Z）

在 agy 1.5.30、Linux x86_64 上确认。

受控复现（将 `LogProgress` 与 #1486 中的 WAL 放大隔离）：

- 命令：输出约 4.04 MB 的突发数据（40,000 行 × 101 字节，已刷新），然后每秒打印一次 `B\n`（2 字节），持续 20 s。
- 每 0.5 s 采样新的 `task-*.log` 大小，并对 agy 进程树累加 `/proc/<pid>/io` 的 `write_bytes`。

一旦日志达到 4,080,036 字节，它每约 2.2 s 区间只增长 +6 字节（涓流阶段），但 `write_bytes` 仍以每秒一整个日志大小的速度上升：

| 区间 | 日志大小增量 | `write_bytes` 增量 |
|---|---|---|
| 22.8 s → 25.0 s | +6 B | +9,052,160 B |
| 25.0 s → 27.2 s | +6 B | +8,630,272 B |
| 27.2 s → 29.4 s | +6 B | +8,724,480 B |

稳态斜率为 3.9–4.1 MB/s ≈ 日志大小 × 1/s —— 输出变化时正好每秒一次整文件重写。仅追加写入在涓流阶段预计约 2 B/s。

## 评论：Nordsporer（2026-12-13T16:43:18Z）

在 **Windows 11 x64** 上使用 **`agy.exe 1.5.30`**（以 `agy acp` 模式运行）确认仍可复现。

### 环境
- **操作系统：** Microsoft Windows 11 Pro (`10.0.26200`, 64 位)
- **二进制：** `agy.exe 1.5.30` (`win32-x64`, `agy acp` 模式)

### 受控复现
运行一个后台任务，输出一次 `512 KB` 突发（`512` 行、每行 `1024` 字节），然后每秒打印一行约 45 字节，持续 6 秒（最终 `.system_generated/tasks/task-*.log` 大小：`525 KB`）。在每个 1 秒 tick 上采样父 `agy.exe` 进程的 `Win32_Process.WriteTransferCount`：

| Tick（1s 间隔） | 新输出到 stdout | 累计 `agy.exe` `WriteTransferCount` 增量 | 相对上一 tick 的增量 |
| --- | --- | --- | --- |
| 第 1 个 tick | ~512 KB 突发 + 45 B | +1,297.3 KB | +1,297.3 KB |
| 第 2 个 tick | ~45 B | +2,258.7 KB | **+961.4 KB** |
| 第 3 个 tick | ~45 B | +3,220.2 KB | **+961.5 KB** |
| 第 4 个 tick | ~45 B | +4,181.7 KB | **+961.5 KB** |
| 第 5 个 tick | ~45 B | +5,432.2 KB | **+1,250.5 KB** |
| 第 6 个 tick | ~45 B | +8,542.1 KB | +3,109.9 KB |

*(注：在 Windows 上，`WriteTransferCount` 统计的是文件写入与管道/IPC 写入的总和，这与每个 1 秒进度 tick 上重写完整的 `525 KB` `task-*.log` 同时伴随对话 DB/WAL 和 ACP 流写入相吻合。)*

### 最小 PowerShell 复现（作为后台任务运行）
```powershell
$agyPid = (Get-CimInstance Win32_Process | Where-Object { $_.Name -eq 'agy.exe' } | Sort-Object CreationDate -Descending | Select-Object -First 1).ProcessId
$w0 = (Get-CimInstance Win32_Process -Filter "ProcessId=$agyPid").WriteTransferCount
$chunk = "X" * 1024
for ($i = 0; $i -lt 512; $i++) { Write-Output $chunk }
for ($s = 1; $s -le 6; $s++) {
    Start-Sleep -Seconds 1
    $ws = (Get-CimInstance Win32_Process -Filter "ProcessId=$agyPid").WriteTransferCount
    Write-Output "TICK $s | agy WriteTransfer delta = $([math]::Round(($ws - $w0) / 1KB, 1)) KB"
}
```

### 预期行为
仅将新产生的字节追加（`FILE_APPEND_DATA` / `O_APPEND`）到 `task-*.log`，而不是每秒截断并重写整个累积缓冲区；理想情况下还应强制执行可配置的任务日志最大大小上限，这样长时间运行或输出冗长的命令就不会造成二次方的 SSD 写入放大。

## 评论：ZupoLlask（2026-12-13T18:30:46Z）

这怎么还没修复？

## 评论：3zerevelt（2026-12-13T20:29:00Z）

这是设备级的数据，因为上面的 Linux 数字都来自 `/proc/<pid>/io`：重写确实到达了磁盘。`cancelled_write_bytes` 保持为 0，且只有文件系统压缩会减少落到闪存上的数据量。

**设置：** agy 1.5.30，Linux 7.3.8 x86_64，NVMe 上的 dm-crypt 之上 btrfs（`compress=zstd:1`）。与上述复现同形：无头的 `agy -p` 启动一个后台命令，输出 4.04 MB 突发（40,000 行、每行 101 字节），然后每秒输出 `B\n` 持续 20 s。每 0.25 s 采样：

- `write_bytes` 和 `cancelled_write_bytes`，对 agy 的 cgroup 内的每个进程求和（agy 运行在自己的 systemd scope 中）；
- 来自 `/sys/block/nvme0n1/stat` 的写入扇区数。那是整块磁盘，所以每次运行前都有一个空闲基线作为噪声下限；
- 任务日志的大小和 inode。

**涓流窗口**（日志已经是 4.08 MB，在整个窗口内只增加 60 字节）：

| 运行 | 日志增长 | agy `write_bytes` | `cancelled_write_bytes` | 写入 NVMe | 空闲基线 |
|---|---|---|---|---|---|
| 1：突发数据为随机 base64（zstd 比率 0.75） | 22.1 s 内 +60 B | +88.9 MiB (4.01 MiB/s) | 0 | +69.1 MiB (3.12 MiB/s) | 0.09 MiB/s |
| 2：突发数据为相同行（zstd 比率 0.007） | 22.9 s 内 +60 B | +88.2 MiB (3.85 MiB/s) | 0 | +2.6 MiB (0.11 MiB/s) | 0.03 MiB/s |

**整次运行加上 agy 退出后的 75 s，扣除空闲基线：**

| 运行 | agy `write_bytes` | 写入 NVMe |
|---|---|---|
| 1 | 100.5 MiB | 78.7 MiB (78%) |
| 2 | 99.7 MiB | 26.6 MiB (27%) |
| 对照组，无 agy | 88.8 MiB | 11.4 MiB (13%) |

对照组是一个脚本：在 22 s 内每秒截断并重写同一个 4.08 MB 可压缩文件一次，不调用 fsync。它的 `cancelled_write_bytes` 也是 0，因此 btrfs 自己会写出每次重写；agy 不需要 fsync，这种操作也会产生真实写入。

**这补充了：**

- 本线程中的 `write_bytes` 数字不是页缓存造成的假象。对于不可压缩的输出，其中约 78% 到达了设备，每秒一整个日志。
- 在运行 2 中，数据每次重写消耗稳定的日志大小 1/32，这是 btrfs 的最小值（一个压缩的 128 KiB extent 至少占用 4 KiB）。对照组显示除此之外还有两段约 5 到 7 MiB 的突发，相隔约 30 s，我认为那是 btrfs 提交。
- 运行 2 比对照组多写了约 15 MiB，其中大部分集中在 agy 退出后 15 s 内的一次突发中。我没有对此归因。
- 我没有测量没有压缩的文件系统。我预期任何输出在那个文件系统上都会有运行 1 的比率。

日志本身始终是同一 inode，并且只增长了那 60 字节。

## 评论：FaridSafi（2026-12-14T00:09:13Z）

作为原始报告者确认，在 **`agy 1.5.30`**（Linux x86_64，NVMe 上的 `ext4`）上，在日常使用中仍在大约一个月后持续复现。

这是一个**严重的 SSD 磨损问题**，而不只是一个小性能 bug：

- 如上文在块设备层面所测量，这些整文件重写直接命中物理 NVMe 闪存（`cancelled_write_bytes` 保持低/零，在未压缩的 `ext4` 上几乎全部落到闪存上）。
- 来自活跃 `agy 1.5.30` 会话的真实数字（运行时间 < 24 h，通过 `/proc/<pid>/io` 测量）：
  - 一个约 22 h 的会话，对话 DB 35 MB，`task-*.log` 文件总计约 40 MB（最大 7.5 MB），累积了 **36.0 GB** 的 `write_bytes`（约 900× 写入放大）。
  - 一个约 20 h 的会话，对话 DB 27 MB，两个 5.3 MB 的 `task-*.log` 文件，累积了 **23.6 GB** 的 `write_bytes`。
  - 在活跃会话（< 24 h）中，仅 `agy` 本身就轻易累积 **> 125 GB/天** 的不必要磁盘写入（在大会话中还会被 #1486 的 SQLite WAL 放大叠加）。
- 回顾过去 7 天的正常 CLI 使用（运行标准的构建/测试命令，在后台任务中流式输出），`agy` 产生了 **259** 个超过 1 MB 的 `task-*.log` 文件，其中包括 **35** 个超过 10 MB 的（每个最大约 20 MB）。如果每秒进行二次方的整文件重写，每个长时间流式输出的命令都会消耗数 GB 的 SSD 寿命。

由于 `agy` 目前没有提供配置选项或标志来限制、禁用或重定向任务日志持久化，每天运行 `agy` 的用户没有内置方式来保护其 SSD 的 TBW 健康免受此 bug 影响。鉴于对物理硬件的直接磨损影响，应优先将任务日志切换为仅追加（`O_APPEND`）。

## 评论：JanYork（2026-12-14T02:08:26Z）

在 **macOS（Apple Silicon，arm64）** 上的 **`agy 1.5.27`（`agy acp` 模式）** 中仍可复现，且完全相同的实现仍存在于 **`Antigravity.app 2.40.0`（`language_server`）** 中。

### 受控复现（`agy 1.5.27`，`proc_pid_rusage`）
运行一个后台任务，先发出 `1 MB` 初始突发，随后在约 1.2 s 内每 tick 增加 `+50 KB`，共 7 个 tick（净增长 `+350 KB`，全程同一 inode）：

| Tick | `task-*.log` 大小 | 净新增输出 | `agy` Δ `ri_diskio_byteswritten`（物理） | `agy` Δ `ri_logical_writes` |
| --- | ---: | ---: | ---: | ---: |
| 2 | 1,075.1 KB | +50 KB | **+1,076 KB** | +1,624 KB |
| 3 | 1,125.1 KB | +50 KB | **+1,128 KB** | +1,884 KB |
| 4 | 1,175.2 KB | +50 KB | **+1,176 KB** | +1,696 KB |
| 5 | 1,225.2 KB | +50 KB | **+1,228 KB** | +1,744 KB |
| 6 | 1,275.3 KB | +50 KB | **+1,276 KB** | +1,800 KB |
| 7 | 1,325.3 KB | +50 KB | **+1,328 KB** | +1,856 KB |
| 8 | 1,375.4 KB | +50 KB | **+1,376 KB** | +2,020 KB |

对于 7 个 tick 共 **350 KB** 的增量输出，`agy` 触发了 **8,588 KB** 的物理磁盘写入（约 **24.5×**）和 **12,624 KB** 的逻辑写入（约 **36×**），与每次 tick 都进行 1:1 整文件重写相符。

### 在 `agy 1.5.27` 和 `Antigravity.app 2.40.0` 中均确认根因
在两个二进制中检查 `google3/third_party/gemini_coder/framework/task/task.(*taskImpl).LogProgress` 都显示相同的 544 字节例程：

- 覆盖分支：转换缓冲区并调用 `fs.Path.WriteFile`（整文件重写）。
- 非覆盖分支：调用 `fs.Path.ReadFile` -> `runtime.growslice` + `runtime.memmove` -> `fs.Path.WriteFile`（仍然从字节 0 读取并重写整个文件）。

两个分支都不使用增量 `O_APPEND` 写入。

### 实际 SSD 影响
- 在 1 TB Apple NVMe SSD（`APPLE SSD AP1024Z`）上，SMART 已报告在仅 **558 Power On Hours** 内写入 **79.17 TB**（已用 5%）。
- 在磁盘上发现一个历史 `.system_generated/tasks/task-*.log`，在 3h15m 的运行中增长到 **534 MB**，旁边还有多个 20–60 MB 的任务日志。

### 建议修复
1. 使用 `O_APPEND` 增量打开/写入 `task-*.log`（只写入新增的 delta 字节），而不是 `ReadFile`/`WriteFile` 整文件重写。
2. 添加可配置的每任务日志大小上限（或环形/头+尾截断），使失控命令不能造成无界磁盘增长和二次方 SSD 磨损。

## 评论：Krilliac（2026-12-14T02:24:17Z）

在 **Windows 11 Pro x64（Build 26200，NTFS）** 上使用 **Antigravity Desktop `2.40.0`** 确认仍可复现（`version` 文件 `44.9.1`，独立的 `language_server.exe` `230,495,896 B`，构建于 `2026-12-11`，以 `--standalone --override_ide_name antigravity --subclient_type hub --override_ide_version 2.40.0` 启动）。

### 受控复现 1 — 隔离 `task-*.log` 重写（`Win32_Process.WriteTransferCount`）
运行一个后台 `run_command`（`WaitMsBeforeAsync=500`），它休眠 `1.2 s`（确保进入后台），向 stdout 发出单个 `2,097,152 B`（`2.00 MiB`，`2048 × 1024 B`）突发，等待 `2 s`，然后每隔 `1.5 s` 发出 `TICK_1`..`TICK_6`（每个 `8 B`，共 `48 B`）。在每个 tick 采样 `language_server.exe` 的 `WriteTransferCount` / `WriteOperationCount`、活跃对话 `.db-wal` 大小和 `task-*.log` 大小：

| 步骤 | `task-*.log` 大小 | 新增 stdout | `language_server.exe` `WriteTransferCount` | 写入字节增量 | 活跃 `.db-wal` 大小 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `t0_bg`（转入后台） | 0 B | — | 507,527,368 B | — | 32,988,784 B |
| `t1_after_2MB` | 2,097,152 B | +2,097,152 B | 510,215,160 B | +2,687,792 B | 32,988,784 B |
| `tick_1` | 2,097,160 B | **+8 B** | 512,738,852 B | **+2,523,692 B** | 32,988,784 B |
| `tick_2` | 2,097,168 B | **+8 B** | 517,426,496 B | **+4,687,644 B** | 32,988,784 B |
| `tick_3` | 2,097,176 B | **+8 B** | 519,753,216 B | **+2,326,720 B** | 32,988,784 B |
| `tick_4` | 2,097,184 B | **+8 B** | 522,277,124 B | **+2,523,908 B** | 32,988,784 B |
| `tick_5` | 2,097,192 B | **+8 B** | 524,603,860 B | **+2,326,736 B** | 32,988,784 B |
| `tick_6` | 2,097,200 B | **+8 B** | 526,930,604 B | **+2,326,744 B** | 32,988,784 B |

**关键发现：**
- 在 6 个 tick 中新增 **48 B** 输出，导致 `language_server.exe` 写入 **`16,715,444 B`（`15.94 MiB`）**（约 **348,000× 写入放大**）。
- 活跃 `.db-wal` 在这 6 个 tick 中保持不变（`32,988,784 B`），且 `Antigravity.exe` 渲染进程的 `ReadTransferCount` 保持平稳（`12.26 MB`），排除了 SQLite WAL 抖动（#1486）和 IPC 流量作为来源。
- 每个 tick 的写入增量与 `task-*.log` 大小**精确到字节**地吻合：`tick_3 → tick_5 → tick_6` 的增量（`2,326,720 → 2,326,736 → 2,326,744 B`）分别增长 `+16 B` 和 `+8 B`，与 `task-*.log`（`2,097,176 → 2,097,192 → 2,097,200 B`）一致。

### 受控复现 2 — `FileSystemWatcher` 确认
在第二次 `1,048,576 B` 突发 + 3 × `8 B` tick 期间监视 `%USERPROFILE%\.gemini\antigravity\brain\<cid>`，确认：
1. `.system_generated\tasks\task-*.log` 收到重复的原地 `Changed` 覆盖（没有临时文件重命名）。
2. 每个进度 tick 还会重写/触碰 `.system_generated\logs\transcript.jsonl`（`229,086 B` —— 与复现 1 中每个 tick 看到的约 229.5 KB 额外开销相符，超出 `task-*.log` 本身）、`transcript_full.jsonl` 和 `chunks/transcript*/0000000*.jsonl`。

### 本工作站的实际暴露
扫描 `%USERPROFILE%\.gemini\antigravity\brain\*\.system_generated\tasks\task-*.log`：`1,109` 个 brain 目录，`11,481` 个任务日志（共 `352.84 MB`），其中 **27 个日志 ≥ 1 MB**、**11 个日志 ≥ 5 MB**（峰值 **32.55 MB**）。任何在这些大小下每秒滴答一次的守护进程或冗长构建/搜索，都会立即在 NTFS 上维持每小时数十 GB 的 SSD 写入。

### 建议修复
1. 以仅追加模式（`O_APPEND`）打开 `task-*.log`，只写入新到达的字节（对失控命令设置可配置的最大字节/尾部上限）。
2. 避免在每个后台任务进度 tick 上重写 `transcript*.jsonl`。

## 评论：steveoon（2026-12-14T03:40:35Z）

### 在 macOS Apple Silicon 上确认 — agy 1.5.30（系统调用级证据）

我可以确认，在日常使用 macOS 的 Antigravity CLI 1.5.30 上，此问题仍可复现。

#### 环境

- 平台：macOS，Apple Silicon（arm64）
- Antigravity CLI 和 Language Server：1.5.30
- 模式：交互式 CLI
- 监控：macOS `fs_usage`、`kqueue` 和 `proc_pid_rusage`

这是在真实后台命令期间观察到的。没有使用合成工作负载或压力测试。

#### 观察到的行为

CLI 使用 `O_TRUNC` 反复打开同一个后台任务日志，并再次写入整个累积输出。

| 先前文件大小 | 新输出 | 实际写入请求 | 起始偏移 |
|---:|---:|---:|---:|
| 0 B | 134 B | 134 B | 0 |
| 134 B | 0 B | 134 B | 0 |
| 134 B | 172 B | 306 B | 0 |
| 306 B | 174 B | 480 B | 0 |

值得注意的是，最初的 134 字节输出被写了两次，相隔约 10 ms，文件大小没有净增长。

#### 脱敏后的系统调用跟踪

```text
open   F=76 (_WC_T______X___)  <task-log>
write  F=76 B=0x86
close  F=76

open   F=76 (_WC_T______X___)  <task-log>
write  F=76 B=0x86
close  F=76

open   F=29 (_WC_T______X___)  <task-log>
write  F=29 B=0x132
close  F=29

open   F=29 (_WC_T______X___)  <task-log>
write  F=29 B=0x1e0
close  F=29
```

`T` 标志表示 `O_TRUNC`。没有追加标志。起始偏移是从新的截断模式打开后紧跟写入而没有中间 seek 推断出来的。

整个观察期间文件保持同一 inode。SHA-256 前缀校验确认先前累积的内容在更新之间得以保留。

#### 实测写入放大

- 系统调用跟踪期间的最终文件大小：**480 字节**
- 累计非空写入请求：**1,054 字节**
- 应用层写入放大：**2.20×**
- 观察到四个关联的 4 KiB `WrData` 事件。

进程范围的磁盘写入计数器在两次增量输出更新附近各增加了 4 KiB。这些计数器包含其他进程活动，不应被解释为完全归因于任务日志。

#### 预期行为

- 仅追加新产生的输出。
- 避免重写未变化的内容。
- 保持现有的同步与恢复保证。
- 使累计日志写入大致与产生的输出量成正比。

在频繁增量更新下，反复重写累积输出会导致二次方写入放大，特别是在长时间运行的后台命令中。

这确认了在 macOS 上使用 CLI 1.5.30 时，即使日志相对较小且是普通后台任务，该问题仍然存在。

## 评论：jeanmonet（2026-12-14T06:04:37Z）

补充内核级细节，解释*为什么* `LogProgress` 即使不调用 `fsync` 也会在 Linux 上强制产生物理 SSD 写入，这可能有助于确定修复优先级：

**Linux 上的机制（在 `agy 1.5.30`、Linux 6.8 上验证）：**
`LogProgress` 读取现有任务日志，在内存中追加新输出，然后通过 `local.(*FS).WriteFile` 写入；后者以 `O_WRONLY|O_CREAT|O_TRUNC` 打开文件，写入完整缓冲区，然后关闭而不调用 `fsync`。

通常 Linux 页缓存会在脏数据过期窗口内合并重复的非 `fsync` 重写，**但在主要 Linux 文件系统上，截断到零后跟 `close()` 会触发显式的关闭时刷新启发式**：
- **ext4（默认 `auto_da_alloc`）：** 将现有文件截断到大小 0 会设置 `EXT4_STATE_DA_ALLOC_CLOSE`（`fs/ext4/inode.c`），导致 `ext4_release_file()`（`fs/ext4/file.c`）在每次 `close()` 时启动写回。在 ext4（Linux 6.8）上进行的一次受控 80 MB 重写探测中，`open(O_TRUNC)` + 写入 + `close()` 向块设备发送了 **78 MB**，而不关闭的 `ftruncate` 只发送了 **5 MB**。
- **Btrfs：** 在截断到零时设置 `BTRFS_INODE_FLUSH_ON_CLOSE`，并在 `btrfs_release_file()`（`fs/btrfs/file.c`）中刷新，没有挂载选项可以禁用它。

因为每个 1 秒进度 tick 都会截断到 0 并关闭描述符，每个 tick 都破坏了页缓存合并，并将整文件写入推向闪存。

**修复：** 以 `O_APPEND` 打开 `task-*.log` 并只写入新增的 delta 字节（或在任务生命周期内保持一个追加描述符打开），而不是在每个 tick 上截断并重写整个文件。

## 评论：Colossus（2026-12-14T06:49:52Z）

@haofan 请修复这个问题。这非常糟糕，一个月来什么都没做。

## 评论：Krilliac（2026-12-14T06:58:59Z）

### 根因分析（Desktop `2.40.0` `language_server.exe`，Go `1.28` `pclntab` + 反汇编）

检查 `task-%d.log` 的调用路径（`third_party/oneharness/internal/agentexecutor/core_execution.go:96`）揭示了**两个叠加的缺陷** —— 一个在调用方，一个在 `LogProgress` 自身：

1. **调用方每 1 秒发送带有 `overwrite = true` 的完整累积缓冲区：**
   - `third_party/oneharness/internal/tools/run_command.go:569` — `(*runningCommand).waitInBackground` 创建一个 `1s` 的 `time.NewTicker`。
   - `run_command.go:552` — `waitInBackground.func1` 获取完整累积命令输出，用 `memequal` 与先前快照比较，对整块缓冲区运行 `goutils.ToValidUTF8StringWithReplacement`，并调用 `handle.LogProgress(ctx, fullOutput, true)`（`overwrite = true`）。
2. **即使 `overwrite == false`，`LogProgress` 也从不使用 `AppendFile`：**
   - `third_party/gemini_coder/framework/task/task_handle.go:190` — `(*taskImpl).LogProgress(ctx, msg, overwrite)`：
     - 当 `overwrite == true`（`L202`）时：调用 `t.logPath.WriteFile(ctx, []byte(msg), 0644)`（`L204`）→ `local.(*FS).WriteFile`（`third_party/oneharness/internal/fs/local/os.go:148`），它以 `O_WRONLY|O_CREATE|O_TRUNC`（`0x241`）打开。
     - 即使 `overwrite == false`（`L196-L200`）：也调用 `t.logPath.ReadFile(ctx)`，在内存中追加（`growslice`/`memmove`），并调用 `t.logPath.WriteFile(..., 0644)`（`O_TRUNC`），导致每次更新都进行整文件读取和整文件重写。
   - 值得注意的是，**`fs.Path.AppendFile` → `local.(*FS).AppendFile`**（`third_party/oneharness/internal/fs/local/os.go:165`，`O_WRONLY|O_CREATE|O_APPEND` = `0x441`）**在同一包中已经存在**（被 `artifacts.(*TranscriptAppender).Append` 使用），因此 `taskImpl.LogProgress` 可以直接将其 `!overwrite` 分支切换为 `AppendFile`，而 `waitInBackground.func1` 可以跟踪 `lastLoggedOffset` 并只追加新的 delta 切片。

## 评论：magiccodelab（2026-12-14T07:34:39Z）

在最新的 **`agy 1.5.30`** + **`antigravity-hub-server` `language_server 2.40.0`**（Linux x64，Hub 模式）上确认此问题仍可复现。

### 环境
- **操作系统：** Ubuntu Linux（`6.8.0-142-generic`，`x86_64`），NVMe SSD 上的 `ext4`
- **Antigravity CLI：** `agy 1.5.30`
- **Language Server：** `antigravity-hub-server` `2.40.0-x64`（`--standalone --subclient_type hub --override_ide_version 2.40.0`）

### 受控复现与测量
1. **4s 空闲基线**（`/proc/<ls_pid>/io`）：
   - `write_bytes`：`299,008 B`（`0.071 MiB/s` / `0.075 MB/s`）
   - `cancelled_write_bytes`：`0 B`
2. **测试负载**：
   - 启动一个后台命令，写入 `10 MiB`（PTY `\r\n` 之后磁盘上为 `10,496,000 B`），暂停 `20 s` 让其稳定，然后以 `2 B/s`（PTY 中为 `3 B/s`）发出 `x\n` 持续 `15 s`。
3. **涓流阶段 10.0005s 采样**（对 `task-*.log` 以 `1 ms` 轮询 `stat` —— `9,104` 次轮询 —— 加上 `/proc/<ls_pid>/io` 和 `/sys/block/nvme0n1/stat`）：

| 指标 | 10s 测量值 |
| --- | --- |
| 实际文件大小增量 | **`+30 B`**（`10,496,003` -> `10,496,033`，`3.00 B/s`） |
| `st_size == 0`（`O_TRUNC`）发生次数 | **`10`**（**`1.00 / s`**，`17` 次零大小轮询命中；每次重写从 `0` 到 `10.50 MB` 约耗时 `8.5 ms`） |
| `inode` 变化 | **`0`**（原地截断并重写） |
| `language_server` `write_bytes` 增量 | **`156,524,544 B`**（`14.93 MiB/s`；扣除空闲基线后的净值为 **`14.86 MiB/s`** / `15.58 MB/s`） |
| `language_server` `wchar` 增量 | **`175,900,769 B`**（`16.77 MiB/s`） |
| NVMe 块设备物理写入（`/sys/block/nvme0n1/stat`） | **`157,495,296 B`**（`15.02 MiB/s` —— 确认是物理 SSD 写入，而不只是页缓存） |
| 有效写入放大 | 在 10s 窗口内约 **5.19M×**（对于每个 `3 B` 行的每次 `10.50 MB` 完整重写，约 **3.50M×**；稳态秒为 `10.7–12.2 MB/s`，在 `t=2..3s` 附近有一次额外的状态写入尖峰） |

### 实际进程 IO 快照
在同一 `language_server`（`2.40.0`）实例仅正常运行 `6h 54m` 后，`/proc/<pid>/io` 已显示：
- `wchar`：`38.95 GiB`
- `write_bytes`：`26.21 GiB`
- `cancelled_write_bytes`：**`183.79 GiB`**

任何长时间运行的后台任务（开发服务器、监视器、日志 tail）一旦其 `task-*.log` 增长到数十 MB，每个小的输出 tick 都会造成持续的每秒数十 MB 的物理 SSD 磨损。请优先将 `task-*.log` 持久化切换为仅追加增量写入。

## 评论：3rd（2026-12-14T12:41:26Z）

现在知道它损害用户硬件后，被迫为订阅使用 agy / agy acp 更让人难受。我希望这次事件以及大量涌向 Codex 的人群（为了 Astra + 无限制）会带来政策变化。🙏

## 评论：aurumco（2026-12-14T13:59:37Z）

在 **Fedora 45（Linux `7.3.8-300.fc45.x86_64`）** 上使用 **Antigravity Desktop（`language_server`，`--override_ide_version 2.39.0`，捆绑 `agy 1.5.29`）** 确认仍可复现。

### 受控复现
运行一个后台 `run_command` 任务（`WaitMsBeforeAsync: 500`），先发出单个约 1.01 MB 突发（`10,000` 行 × 100 字节，已刷新），等待 1.5 s，然后发出 6 个小行（每秒 1 行，总共向 `task-2608.log` 新增 **+736 字节**）。在每个 1 秒 tick 后每 5 ms 采样任务日志的 `st_size`/`st_ino` 和 `/proc/<language_server_pid>/io`（`wchar`、`write_bytes`）：

- 任务日志：`.system_generated/tasks/task-2608.log`（inode 恒为 `1253896`，初始大小 `1,010,000 B`）

| Tick（1 s） | `task-*.log` 大小 | 日志大小增量 | 观察到的最小大小（5 ms 轮询） | `language_server` `wchar` 增量 | `language_server` `write_bytes` 增量 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tick 1 | 1,010,073 B | +73 B | 1,010,000 B | +1,488,290 B | +1,540,096 B |
| Tick 2 | 1,010,206 B | +133 B | 1,010,073 B | +1,245,043 B | +1,241,088 B |
| Tick 3 | 1,010,340 B | +134 B | 1,010,206 B | +1,242,624 B | +1,290,240 B |
| Tick 4 | 1,010,474 B | +134 B | **0 B** | +1,322,647 B | +1,241,088 B |
| Tick 5 | 1,010,602 B | +128 B | 1,010,474 B | +3,748,478 B | +3,739,648 B |
| Tick 6 | 1,010,736 B | +134 B | **262,144 B** | +1,243,090 B | +1,241,088 B |
| **总计（6 s）** | — | **+736 B** | — | **+10,290,172 B（约 10.29 MB）** | **+10,293,248 B（约 10.29 MB）** |

### 观察
- 以 5 ms 轮询直接捕获到日志文件被截断为 `0 B`（Tick 4）以及重写中途的 `262,144 B`（Tick 6），且 inode 相同，证实是原地截断并重写，而不是仅追加写入。
- 在 6 秒内新输出 **736 字节**，触发了约 **10.29 MB** 的物理磁盘写入（约 14,000× 写入放大）。
- 在此测试之前约 6.5 小时的正常会话使用中，同一个 `language_server` 进程已经累积了 `566 MB` 的 `write_bytes`（`1.12 GB` `wchar`）。

+1 支持将后台任务日志持久化切换为仅追加写入。

## 评论：x123（2026-12-14T14:29:22Z）

在 macOS（Apple Silicon，arm64）上使用 **`agy 1.5.30`** 确认仍可复现。

### 受控复现

运行一个后台 `run_command`（`WaitMsBeforeAsync: 500`），发出 500 KB 初始突发（`5,000` 行 × `100 B`，已刷新），等待 `1.5 s`，然后每隔 `1.2 s` 发出 4 个小行（`TICK 1`..`TICK 4`，每个 `+8 B`）。在每个 tick 后采样父 `agy` 进程的 `task-*.log` 大小/inode 和 `proc_pid_rusage`（`ri_diskio_byteswritten`）：

| Tick（`1.2 s`） | 新 stdout | `task-*.log` 大小 | `agy` Δ `ri_diskio_byteswritten` |
| --- | --- | --- | --- |
| 基线（突发后） | — | 505,008 B | — |
| 1 | +8 B | 505,016 B | +507,904 B（`124 × 4 KiB`） |
| 2 | +8 B | 505,024 B | +675,840 B |
| 3 | +8 B | 505,032 B | +507,904 B（`124 × 4 KiB`） |
| 4 | +8 B | 505,040 B | +507,904 B（`124 × 4 KiB`） |
| **总计（tick 1–4）** | **+32 B** | **净增 +32 B** | **+2,199,552 B（2.10 MiB）** |

### 观察

- 任务日志全程保持同一 inode（`inodes = 1`）。
- 每个 `+8 B` tick 触发 `507,904 B` 物理磁盘写入 —— 恰好是完整 `505 KB` 日志文件按 4 KiB 对齐后的大小（`ceil(505016 / 4096) * 4096`），确认每个 1 秒更新都对磁盘进行整文件重写。
- 在 4 个 tick 内新增 **32 字节** 输出产生了 **2.10 MiB** 物理磁盘写入（约 **68,700× 写入放大**）。

+1 支持将 `task-*.log` 持久化切换为增量 `O_APPEND` 写入。

## 评论：budokai-msi（2026-12-14T14:29:29Z）

有任何变通方法，或者手动缓解流程吗？

## 评论：MakeHorizont（2026-12-14T14:30:11Z）

正在更新这份根因报告，加入对 Antigravity Desktop `2.40.0`（`language_server`，`253,227` 个 Go 函数）的完整应用净室分析 + 实时 SQLite WAL 帧取证，以及一个跨平台开源缓解工具包和 Antigravity 插件（[`MakeHorizont/antigravity-ssd-shield`](https://github.com/MakeHorizont/antigravity-ssd-shield)），同时还有 PR #2570。

### 完整的 5 引擎磁盘写入放大分解

Electron UI 外壳（`Antigravity.exe` / `app.asar`）向磁盘写入的数据量可以忽略（每 30 分钟 `< 10 MiB`；Windows 渲染/GPU 进程上的多 GB `WriteTransferCount` 是 Mojo IPC 管道流量）。真正的 SSD 磨损（从每天数十 GB 到数月内 200+ TB）来自 **`language_server` / `agy` 内部的五个叠加写入引擎**：

1. **`150 ms`（`6.67 Hz`）实时命令流写入 `32 KiB` 页面 SQLite 且 `PRAGMA synchronous = FULL`（#1486 + `\r` 风暴）**
   - `dbtrajectory.setPageSizeAndWAL` 配置 `PRAGMA page_size = 32768`、`PRAGMA auto_vacuum = INCREMENTAL`、`PRAGMA journal_mode = WAL`，却保留 **`PRAGMA synchronous = 2`（`FULL`）**（每次提交都发出硬件 `FlushFileBuffers` / `fsync`，而不是 `NORMAL = 1`）。
   - `RunCommandTool.Execute` 用 **`150 ms`（`0x8f0d180` ns = `6.67 Hz`）** 的 `time.AfterFunc` 防抖初始化 `commandOutputStreamer`（`update` -> `publishRunningLocked`）。
   - 当命令发出输出时（即使是在转入后台前的同步阶段，例如 `\r` 进度条），`publishRunningLocked` 调用 `SetStep` -> `dbtrajectory.(*dbTrajectory).SetStep` -> `(*sqliteStore).saveStepToDB`（单次 autocommit GORM upsert）。
   - 对一个 171 步会话（`4.74 MiB` DB 对应 `21.97 MiB` WAL）的实时 `.db-wal` 帧头取证：**`147` 次提交中的 `686` 个帧 = 每次提交 `4.67` 个页面（`149.3 KiB`）+ 硬件刷新**，其中 `idx_steps_status` 和 `idx_steps_step_type` 根页面在 **147 次提交中的 137 次（93.2%）** 被重写。

2. **自触发的 `conversations/` `fsnotify` 监视器 -> FTS5 `prefix='1 2 3'` 和整个 `agyhub_summaries_proto.pb` 重写**
   - `jetbox_summaries_store.(*Store).runWatcher` 通过 `fsnotify` 监视 `conversations/`。
   - 每次 `.db-wal` 写入触发 `handleFileEvent` -> `recomputeAndStore` -> `loadTrajectoryFile`，重新读取数 MB 的 `.db`/`.db-wal` 文件（30 分钟内 `2.69 GiB` 进程读取），upsert 到 `conversation_summaries.db`（`synchronous = FULL`），更新 FTS5 `conversations_fts`（在 `user_body`/`agent_body` 上 `prefix = '1 2 3'`），并对所有对话摘要进行 `proto.Marshal` 以完整重写 `agyhub_summaries_proto.pb`。

3. **四重镜像的 JSONL 转录和整文件 `TranscriptAppender.Rewrite`**
   - 每个对话都把步骤镜像到 4 个结构（`transcript.jsonl`、`transcript_full.jsonl`、`chunks/transcript/*.jsonl`、`chunks/transcript_full/*.jsonl`）。
   - 修改一个此前已刷新的步骤（`transcriptLogDecorator.SetStep` -> `markPreExistingStep`）或出现 `verifiedInterior` 不匹配时，会调用 `TranscriptAppender.Rewrite`，它截断并重写数 MB 的 `transcript*.jsonl` 文件（`O_TRUNC`）并重建 `100 KiB` 块目录。

4. **二次方 `1 Hz` 的 `task-*.log` `O_TRUNC` 重写 + 隐藏的 `fs.Path.AppendFile` 回退（#1641）**
   - **三重初始截断**：`initLogFile`（`0 B`）-> `CortexBackgrounder.MoveToBackground`（`initialOutput`，`overwrite=true`）-> `waitInBackground.func1`（以 `lastOutput = ""` 开始，约 10 ms 后重写相同的 `initialOutput`）。
   - **损坏的 `!overwrite` 路径**：`task.(*taskImpl).LogProgress` 即使 `overwrite == false` 也执行 `ReadFile` + `growslice` + `WriteFile`（`O_TRUNC`），从不调用 `AppendFile`。
   - **`fs.Path.AppendFile` 中的静默 `O_TRUNC` 回退**：`fs.Path.AppendFile` 对一个追加接口做类型断言，当 `p.fs` 缺少 `AppendFile` 时**静默回退**到 `ReadFile` + `WriteFile`（`O_TRUNC`）。目前 `fs.(*BattleModeFS)`、`local.(*FSWithLogging)`、`local.(*FSWithError)` 和 `local.(*fsWithLatency)` 都实现了 `WriteFile` **却没有** `AppendFile` —— 因此仅将 `LogProgress` 切换为 `AppendFile`，在包装 FS 模式下仍会静默地整文件重写，除非这些包装器委托 `AppendFile`。
   - **流式处理陷阱**：`(*goCommand).OutputDelta()` 修改单个共享游标（`deltaOffset`，与 `commandOutputStreamer` 冲突），且跨 1s tick 切分原始字节会把 2-4 字节的 UTF-8 字符拆成 `U+FFFD`，除非把 1-3 个尾部不完整 UTF-8 字节（`utf8.RuneStart(tail[0]) && !utf8.FullRune(tail)`）留到下一个 tick。

5. **6 倍输出重复 + `1 MiB+` 的 `gen_metadata` 行**
   - 单个命令的输出被持久化到 `task-*.log`、`steps/<N>/output.txt`（`outputTruncationTool.writeFullOutput` / `RunCommandHandler.saveFullOutputToFile`）、SQLite `steps.step_payload`、`transcript*.jsonl`、`chunks/*` 和 `conversations_fts`。单个 `gen_metadata` 行也超过 `1 MiB`（在 `synchronous=FULL` 下刷新 `34` × `32 KiB` 页面）。

---

### 净室上游 Go 补丁草图

```go
// 1. task_handle.go: use AppendFile when !overwrite + configurable maxLogBytes cap
func (t *taskImpl) LogProgress(ctx context.Context, msg string, overwrite bool) error {
    if t.logPath.IsZero() {
        return fmt.Errorf("no log path set for task")
    }
    data := []byte(msg)
    if overwrite {
        t.writtenBytes = int64(len(data))
        return t.logPath.WriteFile(ctx, data, 0o644)
    }
    if len(data) == 0 || t.capped {
        return nil
    }
    if t.maxLogBytes > 0 && t.writtenBytes+int64(len(data)) > t.maxLogBytes {
        rem := max(int64(0), t.maxLogBytes-t.writtenBytes)
        data = append(data[:rem], []byte("\n... [task log capped] ...\n")...)
        t.capped = true
    }
    if err := t.logPath.AppendFile(ctx, data, 0o644); err != nil {
        return err
    }
    t.writtenBytes += int64(len(data))
    return nil
}

// 2. BattleModeFS / FSWithLogging: forward AppendFile so fs.Path.AppendFile preserves O_APPEND
func (b *BattleModeFS) AppendFile(ctx context.Context, name string, data []byte, perm fs.FileMode) error {
    target := b.rebaseTo(name)
    if appender, ok := b.inner.(AppendFS); ok {
        return appender.AppendFile(ctx, target, data, perm)
    }
    return fallbackAppend(ctx, b.inner, target, data, perm)
}

// 3. run_command.go (waitInBackground): hold back 1..3 trailing incomplete UTF-8 bytes across ticks
func splitValidUTF8Delta(data []byte, final bool) (string, []byte) {
    if final || len(data) == 0 {
        return goutils.ToValidUTF8StringWithReplacement(string(data)), nil
    }
    cut := len(data)
    for tailLen := 1; tailLen <= min(3, len(data)); tailLen++ {
        tail := data[len(data)-tailLen:]
        if utf8.RuneStart(tail[0]) && !utf8.FullRune(tail) {
            cut = len(data) - tailLen
            break
        }
    }
    return goutils.ToValidUTF8StringWithReplacement(string(data[:cut])), append([]byte(nil), data[cut:]...)
}
```
*(另外在 `dbtrajectory` 中：`4 KiB` 页面 + WAL 模式下的 `PRAGMA synchronous = NORMAL`，删除/延迟 `idx_steps_status` 和 `idx_steps_step_type`，并将 `150 ms` 进行中的终端更新保留在内存中直到步骤完成。)*

---

### 即时跨平台变通方法（Windows / Linux / macOS）

1. **PR #2570**（`examples/task-log-ssd-guard`）：最小零依赖 `PreToolUse` / `Stop` 钩子，合并 `\r` 旋转指示器并将进入 `language_server` 的管道字节限制在 `64 KiB`（提前触发 `waitInBackground.func1` 的 `memequal` 返回 -> 在通过 `O_APPEND` 流式传输 100% 输出时 `task-*.log` 重写为 **0 B/s**）。
2. **完整跨平台工具包与 Antigravity 插件**：[**MakeHorizont/antigravity-ssd-shield**](https://github.com/MakeHorizont/antigravity-ssd-shield)（Python 3.10+ 标准库，0 依赖，`EN/RU/ZH/ES/DE/JA`，AI-agent 可直接使用，带 `LLMS.txt` / `AGENTS.md` / `SKILL.md`）：
   - 将实时 `O_APPEND` 流路由到 Linux 上的 **`tmpfs` RAM**（`$XDG_RUNTIME_DIR` / `/dev/shm`）、macOS 上非特权的 **`hdiutil` RAMDisk**，或 Windows 上的辅助驱动器。
   - 包含只读 `audit` CLI（解析 32 KiB `.db-wal` 帧重写和 NVMe 空闲空间 FTL 风险）、安全的离线 `optimize`（`wal_checkpoint(TRUNCATE)` + CRC 校验的 `.zip` brain 归档），以及零管理员的 `relocate`（Windows 上 `mklink /J` NTFS 联接 / Linux 和 macOS 上的符号链接）。

## 评论：gustavo-cycling（2026-12-14T20:29:19Z）

朋友们，你们能不能别在 memegen 上发五分钟幼稚的废话，用 Claude 来修一下这个？

## 评论：noobjun（2026-12-15T04:20:45Z）

> **更正（12 月 15 日）：** 下面的复现实际上运行的是内存中的 **`1.5.30`** —— `auto_updater` 在该会话启动 3 秒后就把磁盘上的 `/opt/homebrew/bin/agy` 换成了 `1.5.31`，因此 `agy --version` 报告 `1.5.31`，而活动进程仍然映射到被重命名为 `.old` 的 `1.5.30` 二进制。
>
> 在 macOS arm64 上全新的 **`agy 1.5.31`** 进程中（其日志中已验证 `Language server version: 1.5.31`）重新测试完全相同的 2 MB 复现，确认 **`1.5.31` 已修复**：`O_TRUNC` 降为 `0 / 3` 次并落到 `0 B`，每个 7 字节 tick 的物理写入为 `4,096 B`–`20,480 B`（而不是每 tick `2,101,248 B`）。

<details>
<summary>原始评论（来自内存中的 1.5.30 进程）</summary>

在 **`agy 1.5.30`**（macOS Apple Silicon / arm64）上确认仍可复现。

### 受控复现
运行两个后台 `run_command` 任务（`WaitMsBeforeAsync: 500`），它们先各发出一次初始突发，等待 2 s，然后每隔 1.5 s 发出 7 字节的小行（`tick 1`..`tick N`），同时在父 `agy` 进程上采样 `proc_pid_rusage`（`ri_diskio_byteswritten` / `ri_logical_writes`），并每 0.5 ms 轮询 `task-*.log` 的 `st_size` / `st_ino`：

**运行 1 — 512 KB 日志（`task-8.log`，`524,801 B`）**
| Tick（1.5 s） | 新 stdout | `agy` Δ `ri_diskio_byteswritten` | `agy` Δ `ri_logical_writes` |
| --- | ---: | ---: | ---: |
| `tick 2` | 7 B | 532,480 B | 835,584 B |
| `tick 3` | 7 B | 532,480 B | 905,216 B |
| `tick 4` | 7 B | 532,480 B | 843,776 B |
| `tick 5` | 7 B | 532,480 B | 856,064 B |

**运行 2 — 2 MB 日志（`task-64.log`，`2,099,203 B`，inode `43823844`）**
| Tick（1.5 s） | 新 stdout | `task-64.log` 大小 | `agy` Δ `ri_diskio_byteswritten` | `agy` Δ `ri_logical_writes` |
| --- | ---: | ---: | ---: | ---: |
| `tick 2` | 7 B | 2,099,219 B | 2,101,248 B | 2,396,160 B |
| `tick 3` | 7 B | 2,099,227 B | 2,101,248 B | 2,379,776 B |

轮询 `st_size` 直接观察到每个 tick 在同一 inode（`43823844`）上都发生原地 `O_TRUNC` 到 `0`（`2099203 → 0`，`2099211 → 0`，`2099219 → 0`），并且物理写入量与 4 倍大的日志文件成 4 倍比例。

</details>

## 评论：nullbio（2026-12-15T06:32:50Z）

这到底怎么还没修？……应该是他们最高优先级。

## 评论：TheBushKing（2026-12-15T06:34:07Z）

在 Windows 上，此问题已在 GUI Antigravity app v2.40.1 及更新版本中修复。

## 评论：probitcarwyn（2026-12-15T14:40:09Z）

来自 [1.5.31 更新日志](https://antigravity.google/docs/changelog/?tab=cli#rel-cli-1.5.31) 修复项：

> 修复了长时间运行或输出冗长（verbose）的后台 shell 命令每秒重写其整个累积任务输出日志的问题，改为仅增量追加新的 UTF-8 输出，并在持续写入错误时退避。

## 评论：habbler（2026-12-15T20:33:12Z）

我的测试表明该修复在 Linux 的 1.5.31 上有效
