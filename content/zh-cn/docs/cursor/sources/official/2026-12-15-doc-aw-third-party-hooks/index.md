---
title: "第三方 hooks（Claude Code）"
linkTitle: "第三方 hooks"
date: 2026-12-15
originalTitle: "Third party hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/third-party-hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 可加载并执行 Claude Code hooks，前提是 Grok Build Settings → Agents → Third-Party Imports 中的 Include Third-Party Plugins, Skills, and Other Configs 开启（默认开启）。Claude hooks 从 `.claude/settings.local.json`、`.claude/settings.json`、`~/.claude/settings.json` 加载，并与 Enterprise hooks、Team hooks、项目 `.cursor/hooks.json`、用户 `~/.cursor/hooks.json` 按优先级合并；所有匹配的 hook 都会执行，响应冲突时高优先级来源生效。兼容嵌套 `hookSpecificOutput` 与旧版平铺响应、命令型和 prompt 型 hook、正则 matcher、超时及退出码 0（使用 JSON 输出）、2（阻止动作）、其他（fail-open）。事件自动映射为 `PreToolUse`→`preToolUse`、`UserPromptSubmit`→`beforeSubmitPrompt` 等；`Notification`、`PermissionRequest` 和工具 `Glob` 不支持，`subagentStart`、`loop_limit` 及团队/企业 dashboard 分发仅原生格式支持。

**保留理由**：给出 Claude Code hooks 的配置路径与合并优先级、事件和工具名映射表、响应格式与退出码语义及不支持的项。

---
