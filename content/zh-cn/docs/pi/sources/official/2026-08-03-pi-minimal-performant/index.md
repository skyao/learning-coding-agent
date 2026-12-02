---
title: "Pi：极简而高效"
linkTitle: "极简而高效"
date: 2026-08-03
originalTitle: "Pi, Minimal and Performant"
sourceUrl: "https://earendil.com/posts/pi-autoresearch-and-databricks/"
author: "Earendil"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, Agent 循环]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。待翻译。Shopify pi-autoresearch 截图在首次收集时没下载到，2026-12-02 原站仍拒绝连接，改从 Wayback 快照（20260930095643）补下载。

**内容摘要**：Earendil 称 Pi 默认只有 4 个工具，系统提示词与工具定义合计不到 1,000 tokens。文章引用 Databricks 基准：同一模型、同样思考强度，换不同 harness 每任务成本可差 2 倍以上而质量相同；Pi 每轮发送的上下文约少 3 倍；Opus 4.8 xhigh 搭配 Pi 通过率最高且成本显著低于 Claude Code 与 Codex。另引用 Shopify 工程师 David Cortés 让 Pi 自己写出 `pi-autoresearch` 扩展，报告单元测试快 300 倍、React 组件挂载快 20%。文章还提到 Anthropic 把 Claude Code 系统提示词缩减 80%，并称 Pi 稳定前缀的"上下文纪律"适合本地模型。

**保留理由**：Earendil 官方用外部案例（Databricks、Shopify）为"极简"立论，并提供 4 个工具、1,000 tokens 这类官方口径，可与 Databricks 原文对照。
