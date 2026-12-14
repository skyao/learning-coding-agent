---
title: "opencode-native 0.1.0-preview.1：Rust 终端客户端预览"
linkTitle: "Rust 客户端预览"
date: 2026-12-08
originalTitle: "opencode-native 0.1.0-preview.1"
sourceUrl: "https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1"
altUrls: []
author: "OpenCode 团队"
publisher: "OpenCode（Anomaly）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 运行环境, 产品形态]
products: [opencode]
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release `cli-rs-v0.1.0-preview.1` 的说明正文，原文存为 `original.md`。

**内容摘要**：opencode-native 是用 Rust 写的 OpenCode 终端客户端，外观和行为与 opencode TUI 相同，使用同一个 server，且 server 包含在下载包内；该版本被明确标注为 preview。提供 Linux（x86_64、aarch64）、macOS（Apple silicon、Intel）、Windows（x86_64-msvc）的 0.1.0-preview.1 压缩包，没有 Alpine 等 musl 系统的构建。需与同目录的 opencode（2.4.6）放在一起，不要复制进已有 OpenCode 的目录以免覆盖；两者共享会话、设置和后台 server，可随时切换。已有 opencode 若不是 2.4.6 或更新，启动时各自会用自身版本重启 server，会话可自行继续但模型可能重做上一步，导致命令执行两次；opencode-native 不自动更新，`opencode upgrade` 只更新它自带的 opencode。

**保留理由**：记录 Rust 客户端预览的发布形态、与 2.4.6 server 的版本耦合及回退限制，可用来说明多客户端共用一个后台 server 带来的架构代价。

---
