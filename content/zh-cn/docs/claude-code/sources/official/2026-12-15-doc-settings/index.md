---
title: "文档：设置文件与优先级（Settings files and precedence）"
linkTitle: "设置文件与优先级"
date: 2026-12-15
originalTitle: "Settings files and precedence"
sourceUrl: "https://code.claude.com/docs/en/settings"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档说明 Claude Code 从 JSON 设置文件读取配置，并定义四类作用域：用户 ~/.claude/settings.json、共享项目 .claude/settings.json、项目本地 .claude/settings.local.json，以及组织下发的 managed-settings.json 等托管设置；另有一个 Claude Code 自用的第五个文件 ~/.claude.json。文档说明如何通过 /config 菜单、直接编辑设置文件，或用 --settings、专属命令行标志与环境变量为单个会话修改设置，以及文件监视重载、/status 与 claude doctor 检查、损坏设置文件时的 Settings Error、Settings Warning 和 Configuration error 行为。设置优先级从高到低为托管设置、命令行、项目本地、共享项目、用户；列表键通常合并而非覆盖，fallbackModel、modelPicker、availableModels、modelSettings 有各自的处理规则。文档还列出安全敏感键从更低层级取更严格值的托管设置优先级例外，并提供设置不生效时的排查步骤，以及云会话中共享项目设置、用户与本地设置和托管设置的不同读取方式。

**保留理由**：提供设置文件的作用域划分、修改与确认方法、热重载时机、错误处理、优先级与列表合并规则、例外项及云会话差异等操作细节。
