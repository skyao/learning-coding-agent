---
title: "从 Claude Code 迁移配置"
linkTitle: "从 Claude Code 迁移"
date: 2026-12-15
originalTitle: "Migrate from Claude Code"
sourceUrl: "https://antigravity.google/docs/migration/claude-code/"
altUrls: ["https://antigravity.google/docs/migration/claude-code.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity App 内置的 `migrate-agent-settings` 技能可将 Claude Code 的 MCP 服务器、skills、slash commands、自定义 subagent 和 `CLAUDE.md` 指令导入到 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件中，不修改也不删除现有 `~/.claude/` 文件，插件可随时禁用或卸载。`~/.claude/plugins/` 下的插件需用可选 CLI 命令 `agy plugin import claude` 导入。Hooks、`settings.json` 中的权限、旧版 SSE MCP 服务器和超过 24 KB 的指令文件不会自动迁移，`CLAUDE.md` 按 24 KB 规则文件上限处理。名称冲突的 MCP 服务器或子 agent 会加上 `claude-` 前缀。

**保留理由**：给出官方迁移工具的导入范围、目录映射与不可自动迁移项，并明确 24 KB 规则文件上限和可逆插件机制，是评估从 Claude Code 切换成本的直接依据。
