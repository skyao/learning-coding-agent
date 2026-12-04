---
title: "Claude Code 与 Codex：两者各用 100 多小时后的体会（2026）"
linkTitle: "Claude Code 对比 Codex"
date: 2026-08-18
originalTitle: "Claude Code vs Codex: What I Learned After 100+ Hours With Both (2026)"
sourceUrl: "https://composio.dev/content/claude-code-vs-openai-codex"
author: "Prathit Joshi"
publisher: "Composio（博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [实测评测, Agent 循环, 上下文工程, 开放与价格]
products: [claude-code, codex]
dateNote: "date 取页面 JSON-LD 的 datePublished；原文称内容截至 2026 年 6 月。"
---

{{< source-info >}}

**收录说明**：工具集成服务商 Composio 的博客，作者 Prathit Joshi；文中推广 Composio 的 MCP 集成，基准一节用的是 Composio 自己的评测集。直接下载网页，用 extract.py 抽取；删去署名行、分类标签。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者称两者都用了几个月，以截至 2026 年 6 月的状态，从 harness、模型、功能、指令遵循与 skills、定价、生态、UX、基准几方面比较。文首总结表把 harness、指令遵循与 skills 判给 Claude Code，模型、功能、定价判给 Codex，UX 视个人而定。Harness 一节认为两者核心循环几乎相同，差别在上下文管理：Claude Code 把大的工具输出存进文件，Codex 对大输出保留头尾、丢掉中间；作者举了一次 26 小时、约 570K token 的会话压缩到约 10K 后仍记得此前修复的例子。基准一节在 Composio Golden Eval 的 47 个用例上，Fable 5 + Claude Code 通过 47 个，GPT-5.6 Sol high + Codex 通过 45 个；同用 DeepSeek V4 Flash 时两者都通过 16/30，Claude Code 中位耗时 122.7 秒、成本 3.116 美元，Codex 为 245.0 秒、1.294 美元。

**保留理由**：第三方并排对比两个 harness 的上下文处理、规则文件与 skills 路径等差异，并给出同一模型下的 harness 基准数据。
