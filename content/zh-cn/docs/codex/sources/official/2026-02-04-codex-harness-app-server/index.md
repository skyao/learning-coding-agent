---
title: "解锁 Codex harness：我们如何构建 App Server"
linkTitle: "Codex App Server"
date: 2026-02-04
originalTitle: "Unlocking the Codex harness: how we built the App Server"
sourceUrl: "https://openai.com/index/unlocking-the-codex-harness/"
author: "Celia Chen"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 产品形态, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。待翻译。

**内容摘要**：作者 Celia Chen 介绍 Codex App Server，这是客户端与服务端之间的 JSON-RPC 协议，也是承载 Codex core 线程的长驻进程，使网页、CLI、IDE 扩展和 macOS 应用共用同一个 Codex harness。协议的基本单元为 Item、Turn、Thread，其中 item 有 started、delta、completed 的生命周期；服务端可发起审批请求并暂停 turn。接入模式包括本地应用与 IDE（如 VS Code 扩展、Xcode）、在容器中运行的 Codex Web，以及计划重构为使用 App Server 的 TUI；传输为基于 stdio 的 JSONL。文中还比较了 codex mcp-server、跨提供商 harness 协议、codex exec 与 Codex SDK 等集成方式。

**保留理由**：官方对 Codex harness 对外协议与各形态集成方式的架构说明，补充 agent loop 之外的线程生命周期、审批与客户端集成细节。
