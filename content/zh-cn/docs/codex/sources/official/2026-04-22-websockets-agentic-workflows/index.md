---
title: "用 Responses API 中的 WebSocket 加速 agentic 工作流"
linkTitle: "Responses API WebSocket"
date: 2026-04-22
originalTitle: "Speeding up agentic workflows with WebSockets in the Responses API"
sourceUrl: "https://openai.com/index/speeding-up-agentic-workflows-with-websockets/"
author: "Brian Yu, Ashwin Nathan"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 运行环境, 模型]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：Codex 修一个 bug 时会产生几十次 Responses API 往返请求，OpenAI 说明如何把使用 API 的 agent 循环端到端提速 40%，使用户感受到推理速度从 65 提升到近 1,000 tokens/s。此前 GPT-5 和 GPT-5.2 约为 65 TPS，GPT-5.3-Codex-Spark 的目标是超过 1,000 TPS。2025 年 11 月前后的 API 性能冲刺（缓存渲染后的 token、去掉中间服务调用、改进安全栈）使首 token 时间改善约 45%，但仍不够，于是改为在 WebSocket 连接上保持连接级内存缓存，后续请求用 response.create 加 previous_response_id 继续。经过两个月冲刺后先向 alpha 用户开放，Codex 把大部分流量迁到 WebSocket 模式，Spark 达到 1,000 TPS，峰值可达 4,000 TPS；Vercel 延迟最多下降 40%，Cline 多文件工作流快 39%，Cursor 中的 OpenAI 模型最多快 30%。

**保留理由**：官方对 Codex agent 循环与 Responses API 之间延迟瓶颈及 WebSocket 解法的工程说明，补足 agent loop 在传输层的实现细节。
