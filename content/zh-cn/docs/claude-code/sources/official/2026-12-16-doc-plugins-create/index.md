---
title: "文档：创建 Claude Code 插件"
linkTitle: "创建插件"
date: 2026-12-16
originalTitle: "Create a Claude Code plugin"
sourceUrl: "https://code.claude.com/docs/en/plugins/create"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 插件是包含 skills、agents、hooks、MCP servers 以及 `plugin.json` 清单的目录，Claude Code 将其作为一个单元加载，便于共享、跨项目安装或发布版本。文档从空目录开始创建一个只含 greeting skill 的 `my-first-plugin`，讲解 `.claude-plugin/plugin.json` 的必需字段 `name` 与 `description`、`version`、`author`，并用 `claude plugin validate` 校验、`claude --plugin-dir` 加载。它还介绍不依赖 marketplace 的开发方式：`--plugin-dir` 可加载目录或 `.zip`、`--plugin-url` 从 URL 获取归档、`claude plugin init` 在 `~/.claude/skills/` 生成自动加载插件，或用环境变量 `CLAUDE_CODE_PLUGIN_DIRS` 指定路径。文末给出测试调试步骤（`/reload-plugins`、`/plugin`、`claude plugin list`、`claude plugin eval`）以及把已有 `.claude/` 配置复制迁移为插件的流程。

**保留理由**：提供从零创建插件的目录布局、清单字段和校验命令，以及不经 marketplace 的多种本地加载、跨会话自动加载和 `.claude/` 迁移的具体操作。
