---
title: "为 OpenAI Codex 模型改进 Cursor Agent Harness"
linkTitle: "Codex Harness"
date: 2025-12-04
originalTitle: "Improving Cursor’s agent for OpenAI Codex models"
sourceUrl: "https://cursor.com/blog/codex-model-harness"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍为适配 OpenAI 最新前沿编码模型 GPT-5.1-Codex-Max 对 agent harness 所做的更新。改动包括让工具名称和定义更接近 rg 等 shell 等价物并提示优先调用工具、将推理摘要限制在 1 到 2 句、为 read_lints 提供明确的字面指令、保留模型推理轨迹、引导模型直接动手以及注意消息顺序。文中称在 Cursor Bench 实验中，移除 GPT-5-Codex 的推理轨迹造成 30% 的性能下降，而 OpenAI 报告 GPT-5 在 SWE-bench 上省略推理轨迹的下降为 3%。

**保留理由**：记录了 Cursor 针对 Codex 系列模型调整 harness 的具体提示词、工具设计和推理轨迹保留原因。

---
