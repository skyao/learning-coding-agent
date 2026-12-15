---
title: "“主流 harness 越来越重”：微软开源仅用 Bash 的智能体，得分超过 Claude Code 和 Codex"
linkTitle: "微软开源 Freehand"
date: 2026-12-14
originalTitle: "\"Mainstream harnesses have grown heavy\": Microsoft open-sourced a Bash-only agent that outscores Claude Code and Codex"
sourceUrl: "https://thenewstack.io/microsoft-freehand-agent-harness/"
author: "Paul Sawers"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, Agent循环, 实测评测, 安全]
products: [claude-code, codex, antigravity, opencode, pi, deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261214164626/https://thenewstack.io/microsoft-freehand-agent-harness/"
dateNote: "date 取页面 article:published_time（2026-12-14T16:02:30+00:00）；依据 Wayback 快照 20261214164626。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Paul Sawers，报道微软研究院与三所中国高校开源 Freehand 及论文要点，包含仓库采用数据、桌面应用、安全限制与 Microsoft Agent Framework 复现实验。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261214164626）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图与图注、页尾作者简介、roadmap.sh 推广、分享与推荐区；保留文中 2 张图片（含动图）并下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：微软与三所中国高校的研究人员推出实验性开源智能体 harness Freehand，代码于 12 月 1 日低调发布，发布后已获得超过 11,000 GitHub stars 和 900 forks，在截至 12 月 13 日的一周是 GitHub 上增长第八快的仓库，并跻身过去一个月新创建仓库 stars 前五。其论文《Freehand: The Bitter Lesson Comes to Agent Harnesses》于 12 月初发表，主张主流 harness 已变得沉重；Freehand 默认系统提示约 200 词，只给模型 Bash、自行管理工作记忆的能力和资源消耗信息，并在 MIT 许可下发布。在覆盖五个基准、使用 GPT-6-astra 与 Claude Opus 5.5 的测试中，Freehand 平均得分 63.2%，对比第一方 harness Codex 与 Claude Code 的 58.4%，单任务平均成本 3.41 美元对 6.48 美元、降低约 47%，平均耗时 31.7 分钟对 33 分钟；但在使用 Claude Sonnet 5.5、GPT-6 Sol 等能力较弱模型的另一组测试中，这些模型在第一方 harness 上表现更好。项目被定为 alpha 阶段，没有内置沙箱或命令审批机制，README 警告模型命令以用户权限运行且不会先询问；微软高级软件工程师 Eduard van Valkenburg 还在博客中演示用 Microsoft Agent Framework 现有组件复刻 Freehand 核心设计，并用 Docker 隔离命令执行，其序列化 bug 实验中 GitHub Copilot CLI 与受 Freehand 启发的智能体使用四个模型的五次尝试均得到相同修复并通过 48 项独立检查，四个模型成本从 GPT-6-astra 的 0.79 美元到 Claude Haiku 5.5 的半美分不等。

**保留理由**：这篇资料提供 Freehand 从 12 月 1 日发布到 12 月 13 日当周的采用数据、约 200 词默认提示词与模型自助管理上下文等设计细节、与第一方 harness 的基准和成本对比及弱模型例外，以及 alpha 阶段无沙箱的安全警示和用 Microsoft Agent Framework 复刻设计的实验记录。
