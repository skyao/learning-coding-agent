---
title: "文档：跟踪成本与用量"
linkTitle: "跟踪成本与用量"
date: 2026-12-15
originalTitle: "Track cost and usage"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/cost-tracking"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [开放与价格, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：文档说明如何跟踪 Agent SDK 的 token 用量和估算成本：`total_cost_usd` 与 `costUSD` 是客户端根据打包价格表（或 `modelPricing`）计算的估算值，不是权威账单数据；当响应 `usage` 报告 `inference_geo: "us"` 时，SDK 将 token 标价乘以 1.1（需要 TypeScript v0.3.239+ 或 Python v0.2.144+）。TypeScript 和 Python 都提供每条助手消息的分步用量与结果消息的累计 `total_cost_usd`、按模型拆分的 `modelUsage`/`model_usage`，并说明 `query()` 调用、步骤和会话三种范围。流式输入模式下每轮发出自己的结果消息，`usage` 只覆盖该轮主循环，而 `total_cost_usd` 和 `modelUsage` 是调用至今累计值；`/clear` 会重置累计，`maxBudgetUsd` 只计算当前调用自身花费。子代理 token 不计入 `usage` 但计入 `total_cost_usd` 与 `modelUsage`；助手消息的分步 `output_tokens` 只是占位值，应从结果消息读取，失败会话和崩溃后也有恢复总额的做法。最后说明缓存 token 字段，以及用 `ENABLE_PROMPT_CACHING_1H` 将默认 5 分钟 TTL 延长到 1 小时或按主对话/其他分别配置 TTL 的方法。

**保留理由**：给出各 SDK 的用量字段与作用域差异、子代理与失败会话的计费细节，以及提示缓存 token 和 TTL 配置方式。
