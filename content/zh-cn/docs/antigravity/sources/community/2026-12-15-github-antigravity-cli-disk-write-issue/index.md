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
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [antigravity]
updatedAt: "2026-12-15"
---

{{< source-info >}}

**收录说明**：直接下载 issue 网页，从页面内嵌数据提取 issue 正文与全部 3 条评论，按时间排序并为每条评论保留作者与时间标题。原文存为 original.md。

**内容摘要**：noobjun 于 2026-12-15 提交 #2579，称 Antigravity Desktop 2.40.1 已修复后台磁盘写入过多的问题，但 agy 1.5.31（macOS Apple Silicon / arm64）仍复现 #1641 中的全文件 O_TRUNC 重写：2 MB 日志每追加 7 字节就触发 2,101,248 B 物理写入。评论者指出 Linux 上的 agy 1.5.31 已使用 O_APPEND，1.5.31 更新日志也写明改为增量追加 UTF-8 输出。noobjun 随后确认是误报：测试进程实际运行的是内存中的 1.5.30，auto_updater 在启动 3 秒后将磁盘上的二进制换成 1.5.31。重新在全新的 1.5.31 进程中测试，O_TRUNC 从 3/3 次降为 0/3 次，每 tick 物理写入降至 4,096 B–20,480 B，并关闭了 issue。

**保留理由**：该 issue 记录了一次由自动更新替换磁盘二进制导致的版本误判，并提供了 1.5.31 在 macOS arm64 上修复磁盘写入问题的复测数据。
