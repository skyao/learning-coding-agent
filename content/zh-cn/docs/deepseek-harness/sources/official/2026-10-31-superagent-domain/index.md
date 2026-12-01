---
title: "dsh-superagent 设计文档 001：领域模型"
linkTitle: "superagent 领域模型"
date: 2026-10-31
originalTitle: "001 Domain model"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [多智能体, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 001 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：001 Domain model 给出 dsh-superagent 的领域概念及各自遵守的规则，流程为 Source 产生 Trigger，经 Eval 决定是否生成带 Mandate 的 Ticket，再由 Assignment 交给 Executor。核心概念是 Source、Thread、Eval、Mandate、Subscription，Policy、Channel、Correlation 等为支撑概念；Eval 的 Decision 有 accept、stop、ignore、unavailable 四种，Strength 有 explicit、inferred 两种。文档列出 12 条被否决的概念（如 Principal/Membership、"至多一个活动 Ticket 每 Thread"、Ticket 状态跟随 DSH Session），各附理由。另说明哪些部分可复用（概念与规则）、哪些属于一次部署（Source 实现、Policy 内容等），并附中英术语表。

**保留理由**：提供 000/007 没有的统一领域词汇与各概念的约束规则，以及设计中明确放弃的概念及理由。后续 002–008 都以这套术语为准。
