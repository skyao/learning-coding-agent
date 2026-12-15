---
title: "Apple 的 Xcode 现支持 Claude Agent SDK"
linkTitle: "Xcode 集成 Claude SDK"
date: 2026-02-03
originalTitle: "Apple’s Xcode now supports the Claude Agent SDK"
sourceUrl: "https://www.anthropic.com/news/apple-xcode-claude-agent-sdk"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [claude-code]
updatedAt: "2026-10-14"
dateNote: "date 取页面元数据 article:published_time；updatedAt 取 article:modified_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首的 Published/Category/Topics 与 Related articles 区块，一级标题降为普通文本；页面内嵌的 `<video>` 改为视频链接占位行。原文存为 original.md。

**内容摘要**：Apple 的 Xcode 是开发者构建、测试和分发 Apple 平台应用的场所，此前 Xcode 26 在 9 月宣布可接入 Claude Sonnet 4，但只支持逐轮的单项请求。现在 Xcode 26.3 原生集成 Claude Agent SDK，使用与 Claude Code 相同的底层 harness，开发者可在 IDE 内使用子 agent、后台任务和插件。该集成支持通过 Previews 进行视觉验证、跨项目理解架构、以目标驱动的自主任务执行，也可通过 Model Context Protocol 在 Claude Code CLI 中调用。Xcode 26.3 当天起以候选发布版向所有 Apple Developer Program 成员提供，App Store 版本即将推出。

**保留理由**：提供 Xcode 原生集成 Claude Agent SDK 的官方公告及具体能力说明，补充了 IDE 形态和 MCP 接入的官方细节。

---
