---
title: "Google DeepMind 工程师删掉了 90% 的智能体 harness，推理成本减半"
linkTitle: "删掉 90% 的 harness"
date: 2026-12-09
originalTitle: "A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half"
sourceUrl: "https://thenewstack.io/bash-only-agent-harness/"
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测, 开放与价格]
products: [pi]
reprintUrl: "https://web.archive.org/web/20261213073917/https://thenewstack.io/bash-only-agent-harness/"
dateNote: "date 取页面 article:published_time（2026-12-09T18:43:12+00:00）；依据 Wayback 快照 20261213073917。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Amanda Caswell，报道 Google DeepMind 工程师 Philipp Schmid 在 AI Engineer CODE 的演讲及其实验，并引用独立成本分析。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261213073917）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图及图注、页尾作者简介、roadmap.sh 推广、分享与推荐区。原文存为 original.md（无正文图片）。待翻译。

**内容摘要**：Google DeepMind 的 Philipp Schmid 把他的编程智能体从 16 个工具、12,400 tokens 的系统指令和工具定义精简为单个 Bash 工具和 574 tokens。他在 AI Engineer CODE 的演讲中公布了一项实验：用同一个 Gemini 4 Argon 模型在约 350 个编程、知识工作和终端任务上比较四种 harness，基准分数在 69.4% 到 74.9% 之间，其中配备 Bash 和媒体查看器的配置得 72.7%、平均每任务花费 $2.33，而一个使用专用文件系统工具的配置为 $4.68。仅使用 Bash 的配置得分最高（74.9%），平均每任务成本也最高（$5.33）；加入媒体查看器后平均每任务 token 消耗从 5.3 million 降至 3.82 million，缓存命中率达到 89%。Schmid 提醒每个任务对每种 harness 只运行了一次，并说“Models will keep eating the harness.”和“If your harness is more complex to use, the model will work around it.”，还预计 2027 年 token 效率会成为模型评估更受关注的重点，并计划在六个月后重复这项实验。

**保留理由**：这篇资料记录了一项同一模型、约 350 个任务、四种 harness 的对比实验，给出基准分数、单任务成本、token 消耗和缓存命中率等具体数字，并附有 Schmid 的多段直接引语和实验局限说明。
