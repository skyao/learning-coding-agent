---
title: "推出 GPT-5.3-Codex-Spark"
linkTitle: "GPT-5.3-Codex-Spark"
date: 2026-02-12
originalTitle: "Introducing GPT‑5.3‑Codex‑Spark"
sourceUrl: "https://openai.com/index/introducing-gpt-5-3-codex-spark/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 3 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。待翻译。

**内容摘要**：OpenAI 发布 GPT-5.3-Codex-Spark 研究预览，它是 GPT-5.3-Codex 的较小版本，也是首个面向实时编码设计的模型，是与 Cerebras 合作的首个里程碑，运行在 Cerebras Wafer Scale Engine 3 上，速度超过 1000 tokens/s。发布时上下文窗口为 128k、仅支持文本，有独立的速率限制，向 ChatGPT Pro 用户在 Codex app、CLI 和 VS Code 扩展中开放，API 仅对少量设计合作伙伴开放。OpenAI 同时优化了整条请求链路，引入持久 WebSocket 连接后，每次客户端/服务端往返开销降低 80%，每 token 开销降低 30%，首 token 时间降低 50%。文中在 SWE-Bench Pro 和 Terminal-Bench 2.0 上与 GPT-5.3-Codex 比较了完成任务的耗时，并提出 Codex 未来将融合长时程推理与实时协作两种模式。

**保留理由**：提供 Spark 模型的官方发布信息、Cerebras 合作以及 WebSocket 延迟优化的首次公开数字，可与 WebSockets 工程博客互相印证。
