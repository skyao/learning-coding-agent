---
title: "子智能体（Terminal UI）"
linkTitle: "子智能体"
date: 2026-12-15
originalTitle: "Terminal UI subagents"
sourceUrl: "https://docs.grok.com/build/features/subagents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：子智能体是拥有独立上下文的独立子会话，完成后向父会话返回摘要，在设置未指定时默认启用。内置类型包括 general-purpose（默认全能力子智能体）、explore（只读、列目录和搜索，无 shell、无编辑）和 plan（起草实施计划，无 shell、无编辑）。可在 .grok/agents/ 或 ~/.grok/agents/ 下新增或覆盖类型，用 /config-agents（别名 /agents）或 /personas 管理智能体与 persona；persona 仅是行为叠加层（语气、关注点、约定），可定义在 [subagents.personas] 或 .grok/personas/*.toml、~/.grok/personas/*.toml 中。

**保留理由**：简要列出 Terminal UI 子智能体的默认启用状态、三种内置类型及其权限边界，以及自定义类型与 persona 的位置和命令。

---

Terminal UI 子智能体

本页介绍的是 Terminal UI。关于 Agents Window，请参见 [Agents Window 中的子智能体](/build/agents-window/subagents)。

子智能体（subagents）是拥有独立上下文的独立子会话。它们完成后会向父会话返回一份摘要。如果该项设置未指定，则默认启用。

## 内置类型

| 类型 | 角色 |
| ---- | ---- |
| `general-purpose` | 默认的全能力子智能体 |
| `explore` | 仅可读取、列目录和搜索（无 shell、无编辑） |
| `plan` | 起草实施计划（无 shell、无编辑） |

可在 `.grok/agents/` 或 `~/.grok/agents/` 下新增或覆盖类型。使用 `/config-agents`（别名 `/agents`）或 `/personas` 管理智能体与 persona。persona 仅是行为叠加层（语气、关注点、约定）；可在 `[subagents.personas]` 或 `.grok/personas/*.toml` / `~/.grok/personas/*.toml` 中定义它们。
