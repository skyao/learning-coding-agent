---
title: "子 agent（Subagents）"
linkTitle: "子 agent"
date: 2026-12-13
originalTitle: "Agents Window subagents"
sourceUrl: "https://docs.grok.com/build/agents-window/subagents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Subagent 是主 agent 可委派任务的专用助手，各自有独立上下文窗口，只把最终结果回传父 agent。Agents Window 自带 Explore（用更快的模型并行搜索代码库）与 Browser（经 MCP 控制浏览器并过滤 DOM 快照与截图）；自定义 subagent 用 markdown 加 YAML frontmatter 定义，放在 `.cursor/agents/` 或 `~/.cursor/agents/`，并兼容读取 `.claude/agents/` 与 `.grok/agents/`。frontmatter 字段为 `name`、`description`、`model`（默认 `inherit`）、`readonly`、`is_background`，模型 ID 后可加 `composer-2.5[fast=false]`、`claude-opus-5[effort=high]` 这类参数；自 2.5 起 subagent 可再起子 subagent，但有层数上限，每次执行返回 agent ID 可用于恢复。

**保留理由**：清楚呈现子 agent 的上下文隔离、前台/后台两种阻塞策略、按模型与只读权限配置的委派契约，以及嵌套与恢复机制，是拆解子 agent 设计的直接材料。
