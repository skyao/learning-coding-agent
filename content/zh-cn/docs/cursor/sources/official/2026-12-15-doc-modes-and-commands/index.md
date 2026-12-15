---
title: "模式与命令"
linkTitle: "模式与命令"
date: 2026-12-15
originalTitle: "Modes and commands"
sourceUrl: "https://docs.grok.com/build/modes-and-commands"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：TUI 的 `Shift+Tab` 在会话模式间循环：Agent → Plan → Ask → Auto（可用时）→ Always-approve；Plan 只允许编辑 Markdown，Ask 禁止文件编辑、删除和 shell 命令但可读、搜索、调用 MCP 和启动子 agent，Auto 用分类器自动批准安全工具，Always-approve 跳过权限提示（deny 规则与 hook 仍生效）。页面列出会话、上下文、模型、工具等核心斜杠命令（如 `/new`、`/fork`、`/compact`、`/rewind`、`/model`、`/plan`、`/loop`、`/tasks`、`/dashboard`），以及 `xai-grok-shell` 提供的 `/goal`、`/flush`、`/memory`、`/dream`；用户可调用的 skill 也以斜杠命令出现，冲突时使用 `/local:commit` 这类限定名。`/goal` 让 agent 跨多轮向目标推进，每轮检查进度、完成后自审，连续多轮停滞会暂停；workflow 在后台编排有限数量的子 agent，以 JavaScript 模块保存于 `.grok/workflows/<name>.js` 或 `~/.grok/workflows/`，默认开启。

**保留理由**：梳理模式语义、完整斜杠命令清单以及 `/goal` 和 workflow 的编排、预算与恢复机制。

---
