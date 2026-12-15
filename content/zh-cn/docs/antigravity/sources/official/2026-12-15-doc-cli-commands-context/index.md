---
title: "CLI /context 命令：查看上下文窗口用量"
linkTitle: "/context 命令"
date: 2026-12-15
originalTitle: "Context command (/context)"
sourceUrl: "https://antigravity.google/docs/cli/commands/context/"
altUrls: ["https://antigravity.google/docs/cli/commands/context.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/context` 命令打开 Context Usage 面板，以按比例网格和分类明细显示当前模型上下文窗口的 token 消耗与剩余容量。明细以 `◉` 和 `□` 等标记区分用户消息、agent 回复、工具调用、系统提示词、系统工具与开销、规则、Skills、子 agent、Workflows、插件、MCP 工具和系统消息，并列出检查点与工作区跟踪文件及其 token 数。面板把已被压缩的旧轮次摘要计入 checkpoint buffer，单独于网格之外统计，避免历史摘要推高当前活跃用量百分比；在 `/config` 的 Usage Indicators 中启用 Context window 后，提示符分隔线会显示如 `ctx 42%` 的实时百分比。文档还给出用 `/compact`、`/btw`、`/clear`、`/fork` 以及禁用未使用 MCP 服务器来控制上下文增长的做法。

**保留理由**：给出上下文 token 的分类口径、检查点缓冲的单独计量方式与压缩管理命令，是分析 Antigravity 上下文工程和自动压缩机制的直接依据。
