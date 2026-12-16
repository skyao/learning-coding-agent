---
title: "Notion 如何用 Cursor SDK 嵌入编程智能体"
linkTitle: "Notion 嵌入 Cursor"
date: 2026-06-25
originalTitle: "How Notion used the Cursor SDK to embed coding agents"
sourceUrl: "https://cursor.com/blog/notion"
author: "Roshan Sadanani"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行；原文存为 original.md。

**内容摘要**：Notion 用 Cursor SDK 在几周内把编程智能体嵌入自身产品，用户可以在 Notion 文档中 @ Cursor、在讨论串中提及或把 issue 指派给 Cursor，由它完成规划、构建、测试和验证后开 PR。集成把 Notion 的一个 thread 映射为 Cursor agent，每条消息成为一次 agent run：首条消息创建 agent 并设置 prompt、仓库、模型、MCP 服务器和自动创建 PR，后续消息通过 SSE 流式返回并可在连接中断后续传。通过 remote MCP 连接 Notion 自定义服务器，让 Cursor 实时读写工作区；用户可以选用模板、自定义 MCP、skills、subagents 和触发器。Notion 工程师称集成 Cursor 像一个薄适配器，因为 agents 和 runs 的形态与其模型几乎直接对应。

**保留理由**：展示了 Cursor SDK 的外部产品集成方式（thread 到 agent、message 到 run、SSE 续传、remote MCP）及 Notion 的一手使用反馈，是现有资料里缺少的 SDK 嵌入案例。
