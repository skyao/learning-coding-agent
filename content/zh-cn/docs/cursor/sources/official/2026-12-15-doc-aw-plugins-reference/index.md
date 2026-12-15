---
title: "插件参考（Plugins reference）"
linkTitle: "插件参考"
date: 2026-12-15
originalTitle: "Plugins reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/plugins"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：参考文档定义两种插件格式：Agent Plugins 在根目录使用 `plugin.json`（skills、MCP servers），Grok Build Plugins 使用 `.cursor-plugin/plugin.json`（skills、MCP servers、rules、agents、commands、hooks、variables）。Grok Build Plugin manifest 仅 `name` 必填，`version`、`author`、`logo`、各组件路径和 `variables`（JSON Schema，仅接受 `type`、`title`、`description`、`default`、`enum`、`const`、`properties`、`required`、`items` 及长度/数值约束等固定关键字，密钥值在 dashboard 配置）等字段可选；未显式指定路径时按 `skills/`、`rules/`、`agents/`、`commands/`、`hooks/hooks.json`、`mcp.json` 和根 `SKILL.md` 自动发现，显式字段会替代对应目录发现。`mcp.json` 中展开 `${CURSOR_PLUGIN_ROOT}` 与 `${CLAUDE_PLUGIN_ROOT}`，但不展开标准的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}`；插件 MCP server 在审批提示中显示为 `plugin-<plugin>-<server>`。多插件仓库用根目录 `.cursor-plugin/marketplace.json`（整文件不超过 10 MB），提交清单要求 manifest 路径为相对路径且不含 `..`。

**保留理由**：提供 manifest 字段、组件默认发现路径、变量 Schema 限制、hook 事件列表和多插件 marketplace 解析与提交清单等实现细节。

---
