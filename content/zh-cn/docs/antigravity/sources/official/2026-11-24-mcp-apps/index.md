---
title: "将 MCP Apps 带入 Antigravity"
linkTitle: "MCP Apps"
date: 2026-11-24
originalTitle: "Bringing MCP Apps to Antigravity"
sourceUrl: "https://antigravity.google/blog/mcp-apps-in-antigravity/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 新增 MCP Apps 支持，基于开放的 MCP Apps 扩展（SEP-1865，io.modelcontextprotocol/ui），让 MCP 工具在工作区内渲染交互式 HTML 界面并保留纯文本输出。标准 MCP Apps 无需改代码即可使用，可选的 Antigravity 扩展（com.google.antigravity/ui）支持在侧边面板打开、在左侧边栏作为整页视图，或作为自定义文件查看器与编辑器。展示位置包括聊天内联（默认，通过 _meta.ui.resourceUri）、侧边面板（aux_pane，可保留最多 5 个隐藏标签）、左侧边栏全页（global）和文件查看器（file，通过不透明的 antigravity-file:// URI 访问）。Better Stack、CodeRabbit、Datadog、monday.com、Qodo、Vercel 等插件已支持，另有 /mcp-app-development skill 可生成插件脚手架。

**保留理由**：说明 MCP Apps 的四种渲染入口及元数据/URI 机制、宿主限制（5 个隐藏标签）和内置脚手架 skill。

---
