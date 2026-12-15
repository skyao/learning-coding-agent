---
title: "文档：修改系统提示词（Modifying system prompts）"
linkTitle: "修改系统提示词"
date: 2026-12-15
originalTitle: "Modifying system prompts"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 提供三种系统提示词起点：未设置 systemPrompt/system_prompt 时的最小默认提示词、包含工具与安全说明的 claude_code preset，以及完全自定义的字符串。自定义行为的方式包括 CLAUDE.md（通过 settingSources/setting_sources 加载并注入对话）、Output Styles（存为 Markdown 文件，CLI 的 /output-style 命令需 Claude Code v2.1.269 或更高版本）、在 preset 后用 append 追加指令，以及整体替换为自定义提示词。TypeScript 的 preset 支持 excludeDynamicSections（需 TS SDK v0.2.98+、Python v0.1.58+）以提升跨用户和机器的提示词缓存复用，自定义提示词可用 SYSTEM_PROMPT_DYNAMIC_BOUNDARY 分隔静态部分。文档还说明会话中修改提示词、snapshot 字段（TS SDK v0.3.257+、Python v0.2.153+），以及系统提醒和关闭内置上下文的设置。

**保留理由**：给出系统提示词的预设、追加、自定义与缓存控制选项，以及 CLAUDE.md、Output Styles 和关闭内置上下文的配置方法。
