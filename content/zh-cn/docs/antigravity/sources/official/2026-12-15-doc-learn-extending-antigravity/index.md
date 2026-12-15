---
title: "扩展 Antigravity"
linkTitle: "扩展 Antigravity"
date: 2026-12-15
originalTitle: "Extending Antigravity"
sourceUrl: "https://antigravity.google/docs/learn/extending-antigravity/"
altUrls: ["https://antigravity.google/docs/learn/extending-antigravity.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档按从简到繁的顺序列出 Antigravity 的扩展方式：内置工具、Skills、外部连接（MCP）、交互面板（MCP Apps，仅 Antigravity App）、后台助手（sidecars，默认关闭）和打包分发的 Plugins，另有配套的 Rules、Hooks 与自定义 agents。文中通过发布说明团队的工作流示例说明各扩展类型如何组合，并比较 skill 与 MCP、MCP Apps 与 `/generative_ui` 和 sidecars、`/schedule` 与 `/automation` 等相近选项的取舍。Skills 基于开放 Agent Skills 标准，支持用 `/learn` 从已完成任务自动起草或原地更新 skill，保存前需用户审核批准；插件只是打包 skills、MCP、自定义 agents、rules 和 hooks 的文件夹，App 中安装的插件会自动同步到 CLI。

**保留理由**：用一张分层表和同一工作流示例把 skills、MCP、MCP Apps、sidecars、plugins、rules、hooks 和自定义 agent 串起来，并给出相似扩展选项的选型区别。
