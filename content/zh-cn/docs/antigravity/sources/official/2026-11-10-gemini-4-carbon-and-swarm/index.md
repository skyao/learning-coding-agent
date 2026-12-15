---
title: "Gemini 4 Carbon 与 /swarm"
linkTitle: "Carbon 与 /swarm"
date: 2026-11-10
originalTitle: "Gemini 4 Carbon and /swarm"
sourceUrl: "https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [模型, 多智能体, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 内推出 Gemini 4 Carbon，并预览 /swarm 多智能体编排。 /swarm 将 prompt 交给协调者、在隔离 git worktree 中并行工作的专门 worker 和对抗性 verifier，所有 agent 在共享的只追加消息板上协作，空闲时零 token 等待。Swarm UI 提供 Board feed、Members roster 和可交互的 Graph 时间线，/swarm board 或 CLI 中的 Alt+S 可打开全屏终端板。agent 可绑定不同模型；Gemini 4 Carbon 在 CursorBench 4.0 与 Perplexity 的 WANDR 排名第 1，Argon 仍适合大多数高级工程任务。Google 内部五周 dogfooding 中工程师用 swarms 处理跨包迁移、跨子系统根因调查和架构重设计；Google AI Ultra 订阅者可在 App、CLI 及 IDE 扩展中使用 Carbon，/swarm 在 App 与 CLI 预览推出。

**保留理由**：介绍 /swarm 的协调者-并行 worker-verifier、共享消息板与 worktree 隔离机制，以及 Carbon 的基准排名和内部用例。

---
