---
title: "MiniMax Code：MiniMax 刚开源的编程智能体 harness"
linkTitle: "MiniMax Code 实测"
date: 2026-12-09
originalTitle: "MiniMax Code, the agent harness MiniMax open-sourced"
sourceUrl: "https://news.sulat.com/2026/12/09/minimax-code/"
author: "JP Caparas"
publisher: "Sulat"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测, 开放与价格]
products: [claude-code, codex, opencode, pi, deepseek-harness]
dateNote: "date 取页面 article:published_time（2026-12-09T05:45:00+00:00）。"
---

{{< source-info >}}

**收录说明**：Sulat AI & Tech 的独立实测文章，作者 JP Caparas。文章评介 MiniMax 开源的 MiniMax Code（MIT 许可）及其技术报告，并在云 VM 上用同一 M4 模型对比 MiniMax Code、Claude Code、opencode，另在 MiniMax Code 中试跑五个其他模型；文末披露作者是 OpenAI、Firecrawl、Devin 大使。直接下载网页，用 extract.py 抽取 `.entry-content`；删去文首目录、内嵌订阅框、文末标签与订阅表单；保留文中 8 张图片（其中 2 张图片链接到演示 mp4）并下载到 images/，超过 600 KB 的图片已压缩。原文存为 original.md。待翻译。

**内容摘要**：MiniMax 以 MIT 许可开源 MiniMax Code 及其技术报告《MiniMax Code: Harness Engineering for Agent Efficiency》，作者安装 0.8.5 版本并运行了测试。技术报告用 230 个任务在八个 harness 上运行同一个 M4 checkpoint，宣称 MiniMax Code 比 Claude Code 少用 57% tokens；作者指出 Claude Code 为每任务 48.23 million tokens，对 Codex 的节省是 3.0%（缓存加权后 0.4%），且报告对得分差异的置信区间在所有顶级对手上跨零。作者在 4 核、16 GB RAM、Ubuntu 24 云 VM 上用三个任务对比 MiniMax Code、Claude Code 和 opencode，并测试 programmatic tool calls 开关，未复现 230 任务基准，也未发现明确的 token 赢家。作者还在 MiniMax Code 中让 Kimi K3.1 Pro、DeepSeek V4.1 Flash、Claude Opus 5.5、GPT-6.2 Sol 和 Gemini 4 Neon 各跑一次同样三个任务，五个模型均修复 bug 并正确回答仓库问题。文章还记录 setup notes，并把报告的单次默认运行、自建 benchmark 等列为局限，将其结论读作“as good as the leaders, and lean”而非“best”。

**保留理由**：提供了作者独立实测的一手记录：三任务下三个 harness 的 token 与耗时中位数、programmatic tool calls 开关对比、五个其他模型在同一 harness 中的运行结果及 setup notes，并明确拆解了 57% 宣称所对比的对象、置信区间跨零和未复现 230 任务基准等 caveat。
