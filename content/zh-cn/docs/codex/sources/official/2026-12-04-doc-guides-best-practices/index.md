---
title: "Codex 文档：最佳实践"
linkTitle: "最佳实践"
date: 2026-12-04
originalTitle: "Best practices"
sourceUrl: "https://learn.chatgpt.com/guides/best-practices"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [协作流程, 上下文工程, 扩展机制]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把模型选择段落里的 GPT-6.2 Astra 改为 GPT-6.3 Astra；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：指南面向 Codex 新用户，把 Codex 看作需要持续配置和改进的队友，按顺序介绍：提示词包含 Goal、Context、Constraints、Done when 四项；复杂任务先用 Plan mode（`/plan` 或 Shift+Tab）、让 Codex 访谈你或用 `PLANS.md`；用 `AGENTS.md` 沉淀持久指引，`/init` 可生成初版；在 `~/.codex/config.toml` 和 `.codex/config.toml` 配置模型、沙箱和审批；用测试与 `/review` 保证可靠性；用 MCP 接入外部上下文，把重复工作做成 skills，再用定时任务调度。页面还列出 CLI 的 `/resume`、`/fork`、`/compact`、`/subagents` 等斜杠命令和常见错误，并写明 OpenAI 内部 Codex 评审 100% 的 PR。

**保留理由**：官方给出的 Codex 使用方法总纲，把 AGENTS.md、配置、MCP、skills、定时任务串成一条采用路径，其他功能页只讲各自局部。
