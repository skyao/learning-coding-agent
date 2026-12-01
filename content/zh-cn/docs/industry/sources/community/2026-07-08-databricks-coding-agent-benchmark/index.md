---
title: "在 Databricks 数百万行代码库上评测编程智能体"
linkTitle: "Databricks 编程智能体评测"
date: 2026-07-08
originalTitle: "Benchmarking Coding Agents on Databricks’ Multi-Million Line Codebase"
sourceUrl: "https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase"
author: "Vinay Gaba、Ankit Mathur、Rishabh Singh、Patrick Wendell 等"
publisher: "Databricks"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 模型]
products: [claude-code, codex, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：Databricks 工程博客，以自家代码库的真实 PR 构建内部基准，比较模型与 harness（Claude Code、Codex、Pi）的成本与通过率；Databricks 是第三方，归 community。直接下载网页，用 extract.py 抽取；删去跳转链接、分类标签、页尾订阅框与相关标签。原文存为 original.md。待翻译。

**内容摘要**：Databricks 用自家数百万行代码库（Python、Go、TypeScript、Scala 等）中工程师真实合并的 PR 构建内部基准：把 PR 改写成不含解法的任务提示，抽出测试作为留存测试，用测试而非 LLM 评审判定通过，并逐条人工审核；早期发现 git 历史中能找到正确实现，之后在每次运行期间封存 git 历史。结论共四条：帕累托前沿同时包含 OpenAI、Anthropic 和开源模型；GLM 5.2 进入最高能力档，与 Opus 4.8 在质量上统计持平，每任务 $1.28 对 $1.94；按 token 单价不能预测任务成本（Sonnet 5 每 token 约便宜 1.7 倍，但每任务 $2.09 对 $1.94，完成率 81% 对 87%，多消耗 1.9 倍 token）；harness 影响很大，同一模型同一思考强度下 Claude Code/Codex 与 Pi 的每任务成本差可超过 2 倍而质量相同，Pi 每轮送入的上下文约少 3 倍，多数情况下 Pi 这类简单 harness 在其工作负载上表现最好。基于分析，他们决定把更多工作交给 Haiku 和 GPT 5.4 Mini 一档的模型。

**保留理由**：已收资料中唯一来自大型企业内部、以真实 PR 为任务的受控评测，给出 Pi 与 Claude Code/Codex 在同模型下的上下文量与成本差异，以及基准构建方法与泄漏防护（封存 git 历史）的细节。
