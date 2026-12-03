---
title: "创建自定义子智能体"
linkTitle: "子智能体"
date: 2026-12-02
originalTitle: "Create custom subagents"
sourceUrl: "https://code.claude.com/docs/en/sub-agents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, 上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：子智能体是处理特定类型任务的专用 AI 助手，运行在独立的上下文窗口中，拥有自定义系统提示词、工具权限并遵守用户的权限规则，只把摘要返回主对话。内置子智能体包括 Explore、Plan、general-purpose 以及 statusline-setup、claude-code-guide、web-fetch 等辅助类型；Explore 和 Plan 启动时不带 CLAUDE.md 和 git 状态快照。自定义子智能体以带前置元数据的 Markdown 文件定义，按托管设置、`--agents` 标志、项目、用户、插件五级优先级加载，可配置 `tools`、`model`、`permissionMode`、`skills`、`mcpServers`、`hooks`、`memory`、`isolation: worktree` 等字段。非内置子智能体描述合计超过 15,000 token 时启动会给出警告；子智能体可在前台或后台运行，fork 则继承整个对话，通过 `/subtask` 启动。

**保留理由**：列出子智能体的内置类型、定义文件的全部字段、作用域优先级、前台与后台运行和 fork 机制，是研究多智能体与上下文隔离的主要资料。
