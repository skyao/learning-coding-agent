---
title: "文档：迁移到 Claude Agent SDK"
linkTitle: "迁移到 Claude Agent SDK"
date: 2026-12-15
originalTitle: "Migrate to Claude Agent SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/migration-guide"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code SDK 已更名为 Claude Agent SDK，文档也重新组织，反映 SDK 构建编程以外 AI 智能体的更广能力。迁移时 TypeScript/JavaScript 包从 `@anthropic-ai/claude-code` 换成 `@anthropic-ai/claude-agent-sdk`，Python 包从 `claude-code-sdk` 换成 `claude-agent-sdk`，并相应更新导入语句；package.json 版本范围示例从 `"^0.0.42"` 更新到 `"^0.3.0"`。Claude Agent SDK v0.1.0 引入破坏性变更：Python 的 `ClaudeCodeOptions` 改名为 `ClaudeAgentOptions`，系统提示词不再默认使用 Claude Code 的提示词，如需旧行为要显式请求 `claude_code` 预设。设置来源的默认值曾在 v0.1.0 短暂改为不加载文件系统设置后回退，当前省略 `settingSources` 会加载 user、project、local 设置；Python SDK 0.1.59 及更早版本将空列表视同省略选项，依赖 `setting_sources=[]` 前需升级。

**保留理由**：列出 SDK 更名后的包名与导入变更、v0.1.0 的破坏性变更及迁移代码示例，以及 settingSources 默认值和 Python 版本注意事项。
