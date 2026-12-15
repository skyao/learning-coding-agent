---
title: "Grok Build 设置"
linkTitle: "设置"
date: 2026-12-15
originalTitle: "Settings"
sourceUrl: "https://docs.grok.com/build/settings"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：设置保存在 `~/.grok/config.toml`（Windows 为 `%USERPROFILE%\.grok\config.toml`），默认主目录可用 `$GROK_HOME` 配置，TUI 中 `/settings` 提供多项配置。配置分为 Environment（`GROK_*` 变量）、User、Project（`.grok/config.toml`）、Managed 与 Requirements 五种作用域，项目配置仅支持 MCP 服务器、插件和权限规则。可用 `grok inspect` 确认实际生效的配置。示例 `config.toml` 展示 `[models]` 默认模型与 `web_search` 模型、自定义 `[model.<id>]` 字段（`base_url`、`api_backend`、`context_window` 等）、`[mcp_servers.*]` 的 stdio 与 HTTP 写法以及 `[ui]` 选项。

**保留理由**：给出设置文件的路径、五层作用域划分和一份完整配置示例，是理解 Grok Build 配置体系的入口。

---
