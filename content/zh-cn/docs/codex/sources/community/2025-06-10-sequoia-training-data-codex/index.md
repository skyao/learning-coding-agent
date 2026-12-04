---
title: "OpenAI Codex 团队：从代码补全到异步自主智能体"
linkTitle: "红杉播客访谈 Codex 团队"
date: 2025-06-10
originalTitle: "OpenAI Codex Team: From Coding Autocomplete to Asynchronous Autonomous Agents"
sourceUrl: "https://sequoiacap.com/podcast/training-data-openai-codex"
altUrls: ["https://inferencebysequoia.substack.com/p/openai-codex-team-from-coding-autocomplete"]
author: "Hanson Wang、Alexander Embiricos；主持 Sonya Huang、Lauren Reeder"
publisher: "Sequoia Capital（Training Data 播客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 模型, 运行环境]
products: [codex]
dateNote: "节目页不显示日期；date 取 Sequoia 同名 Substack 文章的 post_date。节目页本身是完整文字稿。"
---

{{< source-info >}}

**收录说明**：红杉资本 Training Data 播客节目页，嘉宾是 OpenAI 研究员 Hanson Wang（参与训练 codex-1）和 Codex 产品负责人 Alexander Embiricos，主持 Sonya Huang、Lauren Reeder；页首 Summary 由发布方撰写。节目页本身是完整文字稿，直接下载网页，用 extract.py 抽取；删去面包屑、头图、收听平台链接与页尾其他节目。原文存为 original.md。待翻译。

**内容摘要**：嘉宾介绍 Codex 是拥有自己容器和终端、在云端接任务并交回 PR 的编程智能体，codex-1 是 o3 经额外强化学习微调得到的，训练重点是可合并的代码（PR 描述、代码风格、测试）。他们把 Codex 定位为委托而不是结对，成功的用户会并行跑很多任务，最活跃的用户每天提交 10 个以上 PR。训练与生产使用相同的容器环境；30 分钟的长任务让如何描述意图成为难题，建议先用 ask 模式生成计划。他们认为 Codex 最终会出现在 IDE、终端、Slack 等各处。

**保留理由**：研究员与产品负责人说明 codex-1 的训练目标、训练与生产共用环境，以及委托式产品的设计考虑。
