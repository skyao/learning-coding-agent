---
title: "从 Cursor 迁移设置"
linkTitle: "从 Cursor 迁移"
date: 2026-12-15
originalTitle: "Migrate from Cursor"
sourceUrl: "https://antigravity.google/docs/migration/cursor/"
altUrls: ["https://antigravity.google/docs/migration/cursor.md"]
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

**内容摘要**：Antigravity App 内置迁移技能 `migrate-agent-settings` 可将 Cursor 的 MCP 服务器和 `.cursor/rules/*.mdc` 项目规则导入为单个插件，写入 `~/.gemini/config/plugins/<plugin-name>/`，不修改或删除 `.cursor/` 文件，可随时停用或卸载。迁移会把 Cursor 的 `${env:VAR}` 占位符转换为插件 `variables`，并按 frontmatter 将规则映射为 `always_on`、`glob`、`model_decision` 或 `manual` 触发器。无法自动迁移的内容包括 Cursor 应用数据库里的全局用户规则和设置、旧式 SSE MCP 服务器，以及超过 24 KB 的规则文件（每个 Antigravity 规则文件上限 24 KB）。也可在 Cursor 中安装 Antigravity VS Code 扩展，共享插件、规则、技能和 MCP 服务器。

**保留理由**：给出 Cursor MCP 与 `.mdc` 规则的逐项转换映射、不可自动迁移清单及 24 KB 规则上限，是其他迁移文档没有的 Cursor 专用细节。
