---
title: "什么是智能体 harness？同一模型、两个 harness 的实测"
linkTitle: "什么是 Agent Harness"
date: 2026-12-01
originalTitle: "What Is an Agent Harness? Same Model, Two Harnesses, Tested"
sourceUrl: "https://spectrumailab.com/blog/what-is-an-agent-harness-2026"
author: "Paras Tiwari"
publisher: "Spectrum AI Labs（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 实测评测, 上下文工程]
products: [deepseek-harness, claude-code]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-01）。"
---

{{< source-info >}}

**收录说明**：同一作者在 12 次对比测试的运行日志基础上解释 agent harness 的组成与工作方式，并比较 dsh 与 Claude Code 发给模型的首次请求（token、工具数量、提示词大小）。直接下载网页，用 extract.py 抽取；删去页尾作者卡片与订阅推广；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：文章解释 agent harness 是模型外围负责循环、工具、上下文、权限与安全控制的运行时，并引用 2026 年 arXiv 论文的表述“An agent is a model plus a harness”。作者用同一 deepseek-flash（max effort）分别在 DSH 0.2.2-rc.5 与 Claude Code 2.1.310（均为 headless）中运行并读取日志，任务一首个请求 DSH 约 6,100 token、24 个工具，Claude Code 约 11,100 token、12 个工具条目。文中表格对比了两者首个请求的 token、工具定义大小与系统提示词大小，并称 12 次运行中两边均通过 33/33 个隐藏检查。文章还把 harness 拆为循环、工具、上下文、权限、沙箱、会话与记忆、成本追踪、扩展和模型选择九个部分，并区分 harness 与 Agent loop、框架、运行时、MCP 等概念。

**保留理由**：提供了跨产品的 harness 概念分类框架，以及同一模型下 DSH 与 Claude Code 首个请求结构与 token 日志的对比，适合作为行业主题分析与术语对照资料。
