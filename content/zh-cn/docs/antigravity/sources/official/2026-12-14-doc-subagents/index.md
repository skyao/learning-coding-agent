---
title: "自定义子智能体（Custom subagents）"
linkTitle: "自定义子智能体"
date: 2026-12-14
originalTitle: "Custom subagents"
sourceUrl: "https://antigravity.google/docs/subagents/"
altUrls: ["https://antigravity.google/docs/subagents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：父智能体通过 `invoke_subagent` 工具生成带独立角色与初始提示的并发子智能体，子智能体不继承父对话历史，可选择继承工作区、创建隔离 Git worktree 或共享目录存储。内置子智能体包括 `research`、`browser`、`image-generator` 和 `self`；自定义子智能体以带 YAML frontmatter 的 Markdown 文件定义，可从 `.agents/agents/`、`~/.gemini/config/agents/` 与插件中自动发现。子智能体有 Running、Idle、Killed 三种状态，嵌套深度上限为 10 层，并继承父级的终端命令前缀、文件读写范围与沙箱设置。文档还介绍 `/agents` 面板、`/tasks`、Alt+J 与 Ctrl+K 快捷操作，以及在 Boost、Swarm、Teamwork 三种编排器之间的选择。

**保留理由**：给出子智能体 frontmatter 字段与默认值、目录发现和清单规则、工作区模式与上下文隔离、状态生命周期、10 层嵌套上限及权限继承和冒泡机制。

---
