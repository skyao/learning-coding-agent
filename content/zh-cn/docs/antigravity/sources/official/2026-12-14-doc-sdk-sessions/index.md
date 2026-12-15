---
title: "会话与上下文"
linkTitle: "SDK 会话上下文"
date: 2026-12-14
originalTitle: "Sessions and context"
sourceUrl: "https://antigravity.google/docs/sdk/sessions/"
altUrls: ["https://antigravity.google/docs/sdk/sessions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [上下文工程, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 通过 Layer 2 `Conversation` API、`save_dir` 与 `conversation_id` 持久化、`app_data_dir` 隔离、`CompactionConfig` 自动压缩和 `types.BudgetConfig` 执行预算管理多轮状态。`Conversation` 默认把内存 `history` 限制为 10,000 条 `Step`，自定义 `conversation_id` 需至少 32 个字符且仅含 ASCII 字母、数字和连字符。`SessionContinuationMode` 提供 `RESUME`、`CREATE_OR_RESUME`、`CREATE_ONLY` 三种重连语义，`app_data_dir` 必须为绝对路径，默认 `~/.gemini/antigravity`。`BudgetConfig` 可限制模型调用、工具调用和 token 预算，`BudgetScope` 分 `LIFETIME` 与 `FORWARD_LOOKING`，超限以 `StopReason.MAX_*_EXCEEDED` 干净停止。

**保留理由**：给出了会话持久化与恢复的校验规则、压缩阈值与默认值、`BudgetConfig` 各字段及 `StopReason` 语义，属于概览页没有的操作细节。

---
