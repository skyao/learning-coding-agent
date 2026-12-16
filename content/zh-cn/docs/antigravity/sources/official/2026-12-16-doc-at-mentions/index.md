---
title: "提及与引用"
linkTitle: "提及与引用"
date: 2026-12-16
originalTitle: "Mentions and quoting"
sourceUrl: "https://antigravity.google/docs/at-mentions/"
altUrls: ["https://antigravity.google/docs/at-mentions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍在 Antigravity 中用 `@` 指向特定文件、文件夹、规则或过去对话，以及引用选中文本和向子 agent 发消息的方法。文中以表格对比 Antigravity App 与 Antigravity CLI 的支持范围：CLI 不支持规则、过去对话和选中文本引用，可用 `@` 加子 agent 名称直接发消息。App 中可用 `@rules:` 附加规则（包括 `manual` 触发规则）、用 `@conversation:` 搜索过去对话，引用快捷键为 macOS 的 Cmd + L / Cmd + I 或 Windows/Linux 的 Ctrl + L / Ctrl + I；内联图片上限 20 MB，终端输出最多取最近 8 KB。agent 收到的是文件或文件夹的完整路径而非内容，规则收到全文，过去对话收到标题和 ID，行范围只收到路径与行号。

**保留理由**：给出 App 与 CLI 的 `@` 上下文能力对照表，并明确 agent 对每类上下文实际收到的内容及 20 MB、8 KB 等限制。
