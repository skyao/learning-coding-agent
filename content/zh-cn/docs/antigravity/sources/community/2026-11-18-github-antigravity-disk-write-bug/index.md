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
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [antigravity]
updatedAt: "2026-12-15"
---

{{< source-info >}}

**收录说明**：直接下载 issue 网页，从页面内嵌数据提取 issue 正文与截至 2026-12-15 的全部 25 条评论，按时间排序并为每条评论保留作者与时间标题。原文存为 original.md。

**内容摘要**：FaridSafi 于 2026-11-18 在 Antigravity CLI 仓库报告 #1641，使用 agy 1.5.11（Linux x86_64）时，后台 run_command 任务持续刷新状态，导致 task-*.log 约每秒被截断并全量重写，日志增长到 25 MB。多名用户在 1.5.23、1.5.27、1.5.30 以及 macOS、Windows 和 Linux 上复现，并测得写入量随日志大小和运行时间呈二次增长；有分析指出 LogProgress 使用全文件读写而非 O_APPEND。2026-12-15 的评论称 Windows 上 GUI 版 Antigravity app v2.40.1 已修复，agy 1.5.31 的更新日志也列出增量追加修复，并在 macOS arm64 与 Linux 上验证有效。

**保留理由**：该 issue 汇集了多平台、多版本用户对后台任务日志写入放大的测量与根因分析，并记录了桌面端 2.40.1 与 CLI 1.5.31 修复的验证时间线。
