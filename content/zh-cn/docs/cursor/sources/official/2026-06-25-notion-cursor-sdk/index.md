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
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行；原文存为 original.md。

**内容摘要**：Notion 用 Cursor SDK 在几周内把编程智能体嵌入自身产品，用户可以在 Notion 文档中 @ Cursor、在讨论串中提及或把 issue 指派给 Cursor，由它完成规划、构建、测试和验证后开 PR。集成把 Notion 的一个 thread 映射为 Cursor agent，每条消息成为一次 agent run：首条消息创建 agent 并设置 prompt、仓库、模型、MCP 服务器和自动创建 PR，后续消息通过 SSE 流式返回并可在连接中断后续传。通过 remote MCP 连接 Notion 自定义服务器，让 Cursor 实时读写工作区；用户可以选用模板、自定义 MCP、skills、subagents 和触发器。Notion 工程师称集成 Cursor 像一个薄适配器，因为 agents 和 runs 的形态与其模型几乎直接对应。

**保留理由**：展示了 Cursor SDK 的外部产品集成方式（thread 到 agent、message 到 run、SSE 续传、remote MCP）及 Notion 的一手使用反馈，是现有资料里缺少的 SDK 嵌入案例。

---

Notion 如何用 Cursor SDK 嵌入编程智能体

Roshan Sadanani

现在你可以[直接从 Notion](https://cursor.com/docs/integrations/notion) 将任务委派给 Cursor。在文档中 @ Cursor、在讨论串中提及它，或在数据库中把一个 issue 指派给它。Cursor 会端到端地完成工作：规划、构建、测试，并在开 PR 之前验证自己的工作。

Notion 仅用几周时间就借助 [Cursor SDK](https://cursor.com/docs/sdk/typescript) 搭建起了这一集成，从而将编程智能体（coding agent）嵌入他们的产品，而无需自己构建和维护整个智能体。

「我们用了两周时间，从零做到了完整集成，这充分说明了 Cursor SDK 的设计有多契合需求。」

Victor Shen

软件工程师，Notion

Cursor 已经存在于团队协作的各个地方，从 [Slack](https://cursor.com/docs/integrations/slack) 到 [GitHub](https://cursor.com/docs/integrations/github)，现在它也可以在 Notion 中使用。

## 嵌入智能体

[Cursor SDK](https://cursor.com/docs/sdk/typescript) 让你可以将 Cursor 直接带入你的产品、基础设施或工作流中。它向开发者提供我们在生产环境中使用的同一套 harness、模型和运行时（runtime），因此你可以开箱即用地获得一个全栈编程智能体，而不必自己构建和维护全部基础设施。

这让 Notion 能在几周内而非数月内将智能体构建进产品，并把精力集中在产品和用户体验上，而不是智能体基础设施上。

构建和运行一个自主编程智能体是一个庞大而专门化的系统，Cursor 在这方面做得比我们更好。智能体背后有很深的技术栈：云沙箱、智能体环境、模型路由、工具使用等等。Notion 希望把工程时间花在产品上，而不是智能体基础设施上。Cursor 是智能体引擎。
Notion 是界面和上下文。

Victor Shen

软件工程师，Notion

## 使用 SDK

Notion 将 Cursor 集成在一个面向外部智能体的提供商无关 harness 之后，Cursor 作为其中一个实现接入。这次集成过程简洁而顺畅，因为 Cursor SDK 的形态与 Notion 的模型恰好对应：一个 Notion 讨论串（thread）变成一个 Cursor 智能体，该讨论串中的每条消息变成一次智能体运行（run）。

第一条消息创建智能体，并设置提示词、所选仓库、模型、任意 MCP 服务器，并启用自动创建 PR。每条后续消息都会启动一次新的运行，通过 SSE 流式传输，因此用户可以实时观看工作进展，并且在连接中断时可以从最后一个事件恢复。

我能给这个 SDK 的最好评价是：集成 Cursor 就像写一个薄适配器。agents 和 runs 的形态与我们的模型几乎直接对应。

Victor Shen

软件工程师，Notion

借助对远程 MCP（remote MCP）的支持，Cursor SDK 可以将智能体连接到 Notion 的自定义服务器。这让 Cursor 能够实时读写它正在为之工作的工作区，具备完整的状态感知，而不是在真空中写代码。

「当你把出色的远程 MCP 支持与云沙箱和工具使用结合在一起时，Notion 几乎免费获得了『智能体真正完成工作并交付 PR』的智能体循环。这样我们就不必自己构建大量艰难的基础设施。」Shen 说。

## 自定义智能体

借助[这一 Notion 集成](https://cursor.com/docs/integrations/notion)，你可以针对手头的任务塑造 Cursor。你可以从代码库问答、仓库探索或缺陷分诊等常见工作流的模板开始，也可以从头编写自己的 instructions。你还可以选择 Cursor 可以访问哪些 MCP 服务器、skills 和子智能体（subagents），并设置自定义触发器，从而在自己的产品中自动启动 Cursor。

如果你想将 Cursor 构建进自己的产品，请从 [Cursor SDK 文档](https://cursor.com/docs/sdk/typescript)开始。
