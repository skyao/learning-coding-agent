---
title: "Copilot Fusion：编程智能体排名第一，成本只有三分之一"
linkTitle: "Copilot Fusion 登顶"
date: 2026-12-07
originalTitle: "Copilot Fusion: #1 among coding agents, at one-third the cost"
sourceUrl: "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/"
author: "GitHub Staff"
publisher: "GitHub"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, Agent循环, 实测评测, 开放与价格]
products: [claude-code, antigravity]
dateNote: "date 取页面 article:published_time（2026-12-07T16:54:29Z）。"
---

{{< source-info >}}

**收录说明**：GitHub 官方博客（GitHub Staff），介绍 Copilot Fusion 的多模型路由与基准结果。直接下载网页，用 extract.py 抽取 `main`；删去页首标题、作者行、头图、分享按钮、文末「Meet the team」团队头像与简介以及社区引导句；保留正文内 3 张图表并下载到 images/，其中 1 张超过 600 KB 已压缩。原文存为 original.md。文中的 GitHub Copilot、Devin 等不在跟踪清单中，按 industry 收录（正文实际讨论 Claude Code、Antigravity CLI）。待翻译。

**内容摘要**：GitHub Copilot Fusion 脱胎于研究预览项目 Project HydraFusion，现已在所有 Copilot 套餐中正式可用，用户可选择 Standard、High 或 Max 三档投入级别，系统在每一轮决定使用哪些模型、如何协作以及各模型的推理投入程度。它为每轮选择一种计划（工作流模式加每个角色的模型与推理强度），工作流模式包括 Single、Cascade（由只读评判模型按 1 到 5 分打分，3 分及以上接受草稿）和 Critique（最多由来自不同模型家族的三个评审模型审阅）。在 Artificial Analysis Coding Agent Index v2.1 上，Copilot Fusion Max 在 17 个智能体中排名第一，得分 60，每任务成本 $4.13（原文称约为 Claude Code 搭配 Claude Opus 5.5 (max) 每任务成本的三分之一）；在 Terminal-Bench 4.1 上以 71.2% 的解决率排名第一，比 Claude Opus 5.5 (max) 和 Claude Fable 5.2 (max) 高 5.4 个百分点，总评测成本 $2.0k，对比 $4.7k 和 $16.5k。原文还介绍了提示缓存成本（早期遥测中仅约十分之一同模型轮次有完整缓存命中，默认保留根模型使根模型切换率从 52% 降到 37% 的轮次）、线上实验（基于近期消息的会话中重新路由使流失降低 10.5%、成本高 7%）、策略即版本化数据、健康感知计划等生产设计，以及 AT&T 首席软件工程师 Hari Pokhrel 的引语。Copilot Fusion 按所用各模型的标准费率计费，至 2026 年 12 月 31 日付费套餐可享这些模型成本 30% 折扣。

**保留理由**：这是 GitHub 官方对 Copilot Fusion 多模型编排机制的详细说明，包含逐轮路由、Single/Cascade/Critique 工作流、缓存与切换成本、线上实验数据等一手细节。文章同时给出 Artificial Analysis Coding Agent Index v2.1 和 Terminal-Bench 4.1 的官方及独立评测数字（截至 2026 年 12 月 4 日）和定价优惠说明。
