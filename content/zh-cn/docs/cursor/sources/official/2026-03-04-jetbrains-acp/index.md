---
title: "Cursor 通过 ACP 进入 JetBrains IDE"
linkTitle: "Cursor 接入 JetBrains"
date: 2026-03-04
originalTitle: "Cursor is now available in JetBrains IDEs"
sourceUrl: "https://cursor.com/blog/jetbrains-acp"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 通过 Agent Client Protocol（ACP）在 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE 中提供支持。开发者可在 JetBrains 内选用 OpenAI、Anthropic、Google 和 Cursor 的 frontier models，使用按模型定制的 agent harness 与代码库索引、语义搜索，并保留 JetBrains 自身的代码智能与工具能力。从 JetBrains IDE 内的 ACP Registry 安装 Cursor ACP 并用现有 Cursor 账号认证即可使用，Cursor ACP 对所有付费套餐用户免费。这是 Cursor 与 JetBrains 更深集成的基础。

**保留理由**：记录 Cursor 通过 ACP 进入 JetBrains IDE 的接入方式、可用模型与免费范围。

---
