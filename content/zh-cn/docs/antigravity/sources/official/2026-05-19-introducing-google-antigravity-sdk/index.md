---
title: "Google Antigravity SDK"
linkTitle: "Antigravity SDK"
date: 2026-05-19
originalTitle: "Google Antigravity SDK"
sourceUrl: "https://antigravity.google/blog/introducing-google-antigravity-sdk/"
altUrls: []
author: "The AI Platform Team, The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：Google Antigravity SDK 以 preview 形式发布，是提供 Antigravity coding agent 编程访问的 Python 库，基于 Antigravity Agent Runtime。SDK 提供内置工具、声明式安全策略引擎、生命周期钩子和持久多轮会话，可用不到 15 行代码构建 agent。工具分为内置工具、自定义 Python 函数、MCP servers 和 agent skills 四类，共享同一执行管线与策略；LocalAgentConfig 默认应用 confirm_run_command()，shell 访问默认被拒。SDK 采用 Apache 2.0 许可，默认模型为 Gemini 3.5 Flash；路线图包括远程 harness、TypeScript 和 Go、Gemma 集成、Plugins 等。

**保留理由**：首篇 SDK 详细介绍，列出工具集类型、默认安全策略（confirm_run_command、deny/allow/ask_user）、九类 hook 点、思考档位和路线图。

---
