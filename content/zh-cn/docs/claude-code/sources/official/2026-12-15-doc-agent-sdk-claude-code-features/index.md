---
title: "文档：在 SDK 中使用 Claude Code 特性"
linkTitle: "SDK 中的 Claude Code"
date: 2026-12-15
originalTitle: "Use Claude Code features in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/claude-code-features"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 与 Claude Code 基于同一基础构建，SDK 智能体可使用相同的基于文件系统的特性：项目指令（CLAUDE.md 和规则）、技能、钩子等。`settingSources`（Python 为 `setting_sources`）控制加载哪些文件系统设置：`"project"`、`"user"`、`"local"`，省略时等同于三者全部加载，传入 `[]` 可禁用用户、项目和本地设置。某些输入不受 `settingSources` 控制仍会被读取，包括托管策略设置、全局 `~/.claude.json`、`~/.claude/projects/<project>/memory/` 下的自动记忆等；文档警告不要依赖默认 `query()` 选项做多租户隔离。技能按需加载，省略 `skills` 选项时已发现的用户和项目技能默认启用；钩子分文件系统钩子与通过 `query()` 传入回调的编程钩子，两者并行运行。

**保留理由**：梳理 SDK 复用 Claude Code 文件系统特性的配置方式，给出 settingSources 各来源加载位置、不受控制的输入清单以及技能与两种钩子的用法。
