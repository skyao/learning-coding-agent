---
title: "Skills、Plugins 与 Marketplaces（Terminal UI）"
linkTitle: "Skills 与插件"
date: 2026-12-15
originalTitle: "Skills, plugins & marketplaces"
sourceUrl: "https://docs.grok.com/build/features/skills-plugins-marketplaces"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Skills 是包含 Markdown 指令、脚本和资源的可复用文件夹，Grok 从 `./.grok/skills/`、`~/.grok/skills/`、已启用插件的 `skills/` 目录和 `[skills] paths` 发现，用户可调用的技能也会成为斜杠命令。`SKILL.md` 以 YAML frontmatter 开头，支持 `name`、`description`、`when-to-use`、`paths`、`allowed-tools`、`argument-hint`、`user-invocable`、`disable-model-invocation` 与 `metadata` 等字段。插件为 Grok 增加技能、agent、hooks、MCP 与 LSP 服务器，市场来源配置在 `[[marketplace.sources]]`，TUI 可用 `/plugins`、`/hooks`、`/skills` 或 `/mcps` 打开统一扩展弹窗。Grok 还声称与 Claude Code 零配置兼容，会读取 Claude Code 的市场、插件、技能、MCP、agent、hooks 与 `CLAUDE.md`，同时读取 `AGENTS.md` 系列和 `~/.agents/skills/`、`~/.agents/commands/`。

**保留理由**：集中说明技能发现与 SKILL.md frontmatter 字段、插件/hooks/市场来源及与 Claude Code 和 AGENTS.md 的兼容范围。

---
