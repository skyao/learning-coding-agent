---
title: "Compact 命令（/compact）"
linkTitle: "Compact 命令"
date: 2026-12-15
originalTitle: "Compact command (/compact)"
sourceUrl: "https://antigravity.google/docs/commands/compact/"
altUrls: ["https://antigravity.google/docs/commands/compact.md"]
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

**内容摘要**：`/compact` 在 Antigravity App 和 CLI 中按需把已有对话总结为结构化检查点，让 agent 以更小上下文继续同一对话，无需等待自动压缩或新开会话。它支持只压缩并停下（裸 `/compact`）或在压缩后立即按附加指令继续（`/compact <message>`），但只有命令位于输入开头时才会触发。压缩不调用工具、不改工作区文件，保留结构化续接摘要、近期用户请求、附件、后台任务、子 agent 和会话 artifacts；旧消息仍在对话回滚记录和已保存历史中。App 从 `v2.21.0+`、CLI 从 `v1.2.15+` 支持，CLI 会显示压缩前后 token 估计和分隔线，并可取消。文末还给出 `/compact`、`/btw`、`/context`、回退、fork 和清空等上下文操作的选择对照。

**保留理由**：说明压缩的保留项与工作区不变性，给出 App/CLI 支持版本、取消行为和与其他上下文命令（`/btw`、`/context`、回退等）的对照表。
