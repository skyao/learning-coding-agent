---
title: "Codex 文档：从其他智能体导入"
linkTitle: "从其他智能体导入"
date: 2026-12-15
originalTitle: "Import from another agent"
sourceUrl: "https://learn.chatgpt.com/docs/import"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文的导入项映射表按 Markdown 表格保留；Illustration 行保留为文字说明，未配图。待翻译。

**内容摘要**：Import 流程用于把另一个 agent 的 instructions、settings、skills、plugins、projects 和 recent work 导入 ChatGPT 桌面 app 或 Codex CLI；桌面 app 可从 Claude Code、Claude Cowork 或 Cursor 导入，Codex CLI 可从 Claude Code 或 Cursor 导入。导入不会改变或删除现有的 agent 设置。桌面 app 在 Settings > Import 中开始导入，并可打开自动更新使导入内容与原 agent 保持同步、查看导入历史；Codex CLI 在空闲会话输入 /import，最多从最近 30 天内导入 50 个聊天。原文列出导入项与目标位置对应表，例如 Instruction files 对应 AGENTS.md、settings.json 对应 config.toml、Slash commands 对应 Skills、Subagents 对应 Codex subagents；导入后需复核导入 skills 和 agents 的工具限制或权限、自定义认证的 MCP 设置、行为可能变化的 hooks、插件以及依赖参数的 prompt templates 等。

**保留理由**：该页是 Codex 官方对从其他 coding agent 导入配置与近期工作的说明，包含支持的来源、数量限制、条目映射表及导入后复核事项。
