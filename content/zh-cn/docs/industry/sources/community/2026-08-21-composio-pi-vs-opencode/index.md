---
title: "Pi 与 OpenCode：用了 100 小时后该选哪个开源编程智能体"
linkTitle: "Pi 对 OpenCode"
date: 2026-08-21
originalTitle: "Pi vs OpenCode: After 100 Hours, Which Open-Source Coding Agent Should You Use?"
sourceUrl: "https://composio.dev/content/pi-vs-opencode"
author: "Shrijal"
publisher: "Composio"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测]
products: [opencode, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：Composio 博客的对比文章，作者自述使用两者约 100 小时，并给出 Composio 自己的基准结果；Composio 是集成工具厂商，与两者无隶属关系。直接下载网页，用 extract.py 抽取；删去页首分类标签与页尾推广。原文存为 original.md。待翻译。

**内容摘要**：Composio 的作者自述用过 Pi 与 OpenCode，在 30 个高难度 agent 工具调用任务上让六个 harness 用同一模型 DeepSeek V4 Pro（0813，最高推理）对比：Pi 通过 21/30（每次成功 $0.078，总花费 $1.64），OpenCode 19/30（$0.119，$2.25）；两者都通过的任务上每次共同成功成本接近（$0.031 对 $0.032）。Pi 中位耗时 362.9 秒，OpenCode 280.6 秒，Claude Code 181.8 秒；Pi 平均 16.3 轮，原始 token 最多。文中引用 Systima 的测量：固定开销 Claude Code 约 32,800 token、OpenCode 约 6,900 token，Pi 不到 1,000 token。其余对比包括架构（OpenCode 客户端加服务端，有 LSP 反馈；Pi 单进程，会话为树）、权限（OpenCode 有 allow/ask/deny，Pi 没有）、定价与 2026 年 1 月 Anthropic 拒绝第三方使用订阅 OAuth 令牌一事；文末记分牌 6 比 6。

**保留理由**：已收资料中唯一的同模型多 harness 对照数据（含逐任务通过情况和速度劣势），也是 Pi 与 OpenCode 的直接对比，并给出各 harness 固定上下文开销的引用出处。
