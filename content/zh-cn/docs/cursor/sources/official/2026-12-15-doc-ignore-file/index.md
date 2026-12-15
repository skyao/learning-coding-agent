---
title: "忽略文件（.cursorignore）"
linkTitle: "忽略文件"
date: 2026-12-15
originalTitle: "Ignore file"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/ignore-file"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`.cursorignore` 用 `.gitignore` 语法控制 Grok Build 可访问的文件与目录，会阻止 Agent、Tab 以及 `@` mention 引用读取其中内容，但无法阻止 Agent 使用的终端和 MCP server 工具访问这些代码。语法支持 `*`、`**`、`?`、`!` 取反和 `#` 注释；可在 Grok Build Settings > Indexing > Ignore Files 启用 Hierarchical .cursorignore 搜索父目录，也可在用户设置中配置默认留空的全局忽略列表。Grok Build 自动忽略 `.gitignore` 和内置默认列表（包括各类 lock 文件、`.env*`、文档/媒体/压缩包、`.venv/`、`node_modules/`、缓存目录等），可用 `!` 覆盖；若父目录被 `*` 排除，不能重新包含嵌套文件，需显式排除嵌套目录。这些文件属于 Agents Window 功能，Terminal UI 不读取。

**保留理由**：列出 ignore 语法、层级与全局设置、内置默认忽略范围、取反限制，以及 Terminal UI 不读取该文件的差异。

---
