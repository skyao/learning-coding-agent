---
title: "Freehand：苦涩的教训降临智能体 harness"
linkTitle: "Freehand 的苦涩教训"
date: 2026-12-01
originalTitle: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
sourceUrl: "https://arxiv.org/abs/2612.02442"
author: "Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Zhaoxin Luo, Ji Li, Rao Fu, Carlos Castro, Shengyu Fu, Bohan Zhuang, Jihua Zhu, Chong Luo"
publisher: "arXiv（微软研究院与高校作者）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测]
products: [claude-code, codex, antigravity, opencode, pi, deepseek-harness]
updatedAt: "2026-12-09"
dateNote: "date 取 arXiv v1 提交日期 2026-12-01；updatedAt 为 v2 日期 2026-12-09（原文依据 v2 存档）。"
---

{{< source-info >}}

**收录说明**：微软研究院与高校作者的论文（arXiv:2612.02442v2；v1 提交于 2026-12-01，v2 于 2026-12-09）。提出由模型自行决定策略、执行与记忆的 Freehand harness，并在五个领域、三个前沿模型家族共 11 个设置中与 Codex、Claude Code、Gemini CLI、OpenCode、Pi、DeepSeek Harness 等 harness 对比。下载 arXiv HTML v2，用 extract.py 抽取 `article`；删去与 frontmatter 重复的标题和作者列表；保留 3 张图并下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：这篇论文提出 Freehand 智能体框架（harness），其唯一规则是给模型一个 shell、自己的记忆和一个计量器，其余决定都交给模型。作者审计了 Codex CLI、Gemini CLI、Claude Code、DeepSeek Harness、OpenCode、Pi、GitHub Copilot CLI 和 Aider 八款主流 harness，把其预设归纳为任务行为指导、专用工具接口和阈值式上下文管理三类。在涵盖 GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon 等三个前沿模型家族、五个基准的 11 个设置中，Freehand 在全部 11 个设置上得分高于各模型的第一方 harness（Codex、Claude Code、Gemini CLI），平均高 5.1 分、单任务成本低 45%，在受控的同机重跑中其他 harness 的耗时多出 17–62%。在与 DeepSeek Harness、OpenCode、Pi、mini-swe-agent 等基线的对比中 Freehand 得分和成本均领先，但在能力更低的模型上，第一方 harness 以 5.1–6.7 个百分点的优势领先 Freehand；消融实验显示，去掉上下文自管理的 Freehand 准确率基本不变而成本上升 18%（ALE）和 5%（Terminal-Bench 4），恢复 Codex 的提示词和工具集则使 ALE 与 Terminal-Bench 4 的准确率分别下降 3.8 和 2.5 个百分点、成本分别上升 67% 和 52%。

**保留理由**：论文提供了对八款生产级 harness 源码和 API 请求的机制审计，并在五个基准、三个前沿模型家族共 191 个评测轮次中做了跨模型和跨 harness 的对照实验，同时包含受控因子消融和模型能力高低两侧的对比。它还通过请求级日志和配对轨迹，把收益与成本变化归因到取消预设工作流和专用工具、以及交由模型自行管理上下文等具体机制上。
