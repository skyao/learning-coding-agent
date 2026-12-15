---
title: "选择 agent 执行模式"
linkTitle: "选择 Agent 模式"
date: 2026-12-15
originalTitle: "Choosing an agent pattern"
sourceUrl: "https://antigravity.google/docs/learn/choosing-an-agent-pattern/"
altUrls: ["https://antigravity.google/docs/learn/choosing-an-agent-pattern.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 模型, 开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：官方按任务形态给出五种模式：小范围任务用单线程（单 agent、单模型）；跨多文件的关联改动选 Orchestrator（规划模型加快速执行模型，同处一个对话）；单点难题用 `/boost`；可拆分且需协调的并行任务用 `/swarm`；可重复的分阶段批量检查用 `/run-workflow`（Dynamic Workflows 生成 Python 脚本并行或分阶段运行 agent）。文档给出各模式的速度与配额、套餐和界面可用性对照，并建议先用 `/grill-me` 和 `/plan` 理清需求，再增加额外 agent。省配额做法包括从轻量模型如 Gemini 4 Hydrogen 起步、把 `/swarm` 控制在两到三个 helper、批量检查让 `/run-workflow` 使用较轻模型，以及用 `/compact` 压缩长对话。

**保留理由**：提供五种 agent 模式的适用场景、速度与配额、套餐和界面可用性对照，以及模式选择的速查表与省配额建议。
