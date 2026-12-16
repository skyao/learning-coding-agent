---
title: "Visual Studio 扩展"
linkTitle: "Visual Studio 扩展"
date: 2026-12-16
originalTitle: "Visual Studio"
sourceUrl: "https://antigravity.google/docs/ide/extensions/visual-studio/"
altUrls: ["https://antigravity.google/docs/ide/extensions/visual-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity for Visual Studio 扩展面向 Windows 与 .NET 开发者，支持复杂企业解决方案和多项目 MSBuild 架构。前置条件为 Windows 10 或 11 上的 Visual Studio 2022（17.14 或更高）或 Visual Studio 2026，以及有效的 Google 账号（含 Antigravity 免费套餐）或 Gemini Enterprise 权限。扩展提供可停靠的 Antigravity 工具窗口和设置窗口，以当前解决方案或打开文件夹作为 agent 工作区，并在切换解决方案时同步。它用 Visual Studio 原生 diff 查看器内联或并排显示改动，支持 Accept All 和 Reject All，还展示父 agent 与子 agent（含内建 `research`、`self` 及自定义子 agent，子 agent 可选 `inherit`、`branch` 或 `share` 方式），并可设置终端命令自动执行和非工作区文件访问。MCP 服务器可通过内置 MCP Store 或 `~/.gemini/config/mcp_config.json`、`.agents/mcp_config.json` 配置。

**保留理由**：提供 Visual Studio 扩展的安装前提、快捷键表、原生 diff 与批量审阅、子代理工作区模式，以及该扩展下的 MCP 配置路径。
