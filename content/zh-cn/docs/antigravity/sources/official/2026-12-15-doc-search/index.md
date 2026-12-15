---
title: "搜索与命令面板"
linkTitle: "搜索与命令面板"
date: 2026-12-15
originalTitle: "Search and command palette"
sourceUrl: "https://antigravity.google/docs/search/"
altUrls: ["https://antigravity.google/docs/search.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：介绍 Antigravity App 命令面板与 Antigravity CLI 的搜索能力。App 中命令面板按类别提供快捷键：Conversations（Cmd+K / Ctrl+K）、Files（Cmd+P / Ctrl+P）、Projects（Cmd+Shift+K / Ctrl+Shift+K）、Commands（Cmd+Shift+P / Ctrl+Shift+P）；对话搜索覆盖标题、项目或文件夹名、用户提示和 agent 回复（含代码块），不搜思考过程、artifacts、命令输出和文件内容。2.26.0 及之后支持按 Last Updated / Last Prompt 排序和 Only Unread、Only Archived、Only Automations 过滤，归档对话在 2.26.0+ 搜索结果中带归档图标。CLI 中 /resume（别名 /switch、/conversation）仅按标题、首条提示首行或对话 ID 过滤，不支持全文搜索，还可用 agy -c 或 agy --conversation <id> 恢复。另说明 /codesearch（别名 /cs、/search）在 Antigravity CLI v1.5.28 被移除。

**保留理由**：汇总搜索覆盖与不覆盖的内容、版本新增的排序过滤选项，以及 CLI 对话查找的局限和 /codesearch 移除情况。
