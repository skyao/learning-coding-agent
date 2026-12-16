---
title: "文档：为插件添加组件"
linkTitle: "插件组件"
date: 2026-12-16
originalTitle: "Add components to a plugin"
sourceUrl: "https://code.claude.com/docs/en/plugins/components"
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

**内容摘要**：文档逐一说明 Claude Code 插件可添加的组件类型及其默认位置：skills（`skills/<name>/SKILL.md`）、commands、agents（`agents/*.md`）、hooks（`hooks/hooks.json`）、MCP servers（`.mcp.json`）、LSP servers（`.lsp.json`）、`bin/` 可执行文件、themes、output styles、workflows、channels 和 monitors。每种组件都配有可通过校验的最小示例，说明加载后显示的名字（如 `/my-plugin:review`、`plugin:my-plugin:db`）以及可替换默认位置的 manifest 键。文档还介绍通过 `userConfig` 向用户请求配置值（敏感值存入凭据存储、可用 `/plugin configure` 打开对话框），以及 `${CLAUDE_PLUGIN_ROOT}`、`${CLAUDE_PLUGIN_DATA}`、`${CLAUDE_PROJECT_DIR}` 等路径变量和依赖数据安装方式。文中也列出限制，例如 monitors 不在 `-p` 非交互模式启动、`bin/` 目录在 claude.ai 和 Cowork 不安装。

**保留理由**：汇总插件全部组件类型的文件位置、命名规则、manifest 键和最小有效示例，并给出 `userConfig` 对话框行为、路径变量替换和组件级版本/限制细节。
