---
title: "为 DeepSeek V4 Flash 找最合适的 harness"
linkTitle: "V4 Flash 的最佳 harness"
date: 2026-08-11
originalTitle: "Finding the Best Harness for DeepSeek V4 Flash"
sourceUrl: "https://composio.dev/content/best-agent-harness-deepseek-v4-flash"
altUrls: ["https://composio.dev/blog/best-agent-harness-deepseek-v4-flash"]
author: "Sunil Kumar Dash"
publisher: "Composio（博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 模型]
products: [claude-code, codex, opencode, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished。本文早于 DeepSeek Harness 发布（2026-08-13），测试对象不含 DeepSeek Harness。"
---

{{< source-info >}}

**收录说明**：工具集成服务商 Composio 的博客，用同一个模型 DeepSeek V4 Flash 在多个 harness（Claude Code、Codex、OpenCode、Pi 等）上跑 30 个任务，比较通过率、token、耗时与成本。在收集 DeepSeek Harness 时检索到，本身不涉及 DeepSeek Harness，按行业综合收录。直接下载网页，用 extract.py 抽取；删去署名行、标签行和一条站内推荐链接；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：Composio 用同一个模型 DeepSeek V4 Flash 在 8 个 harness（Pi、Prime Agent、OMP、Claude Code、Codex、DeepAgents、Hermes Agent、OpenCode）上测试 30 个跨 SaaS 应用（Airtable、Gmail、Google Calendar、Google Sheets、GitHub、Slack、PostHog 等）的长流程任务，使用相同的 Composio MCP 工具，每任务上限 900 秒，由程序化 verifier 检查应用实际状态，全部检查通过才算成功。共 240 次运行、成功 129 次，总通过率 53.8%，只有 6 个任务被所有 harness 完成。通过率：Pi 66.7%（每次成功 $0.028）、Prime Agent 62.5%、OMP 56.7%、Claude Code 53.3%（$0.195）、Codex 53.3%（$0.081）、DeepAgents 53.3%（$0.045）、Hermes 50.0%、OpenCode 46.7%；Claude Code 中位用时 122.7 秒最短。文中称 Claude Code 只有 1.5% 的 token 来自缓存，而 Codex 约 70%、OMP 约 57%，并注明 Pi 使用了不同的推理设置和两个模型提供商，Prime Agent 有 6 次运行无法评分被排除。

**保留理由**：同批资料中只有此篇是在 DeepSeek Harness 发布前、用工具集成类（多 SaaS 工作流）任务对多个 harness 做的独立对比，给出通过率、耗时、token 与每次成功的成本，且不含 DeepSeek Harness 可作为对照。
