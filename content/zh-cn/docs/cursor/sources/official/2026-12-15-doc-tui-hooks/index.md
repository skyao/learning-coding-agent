---
title: "Terminal UI Hooks"
linkTitle: "TUI Hooks"
date: 2026-12-15
originalTitle: "Terminal UI hooks"
sourceUrl: "https://docs.grok.com/build/features/hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：hook 是在生命周期事件发生时调用的 shell 命令或 HTTP 端点，配置文件位于 `~/.grok/hooks/*.json` 和 `<project>/.grok/hooks/*.json`，也会读取 Claude Code 的 `.claude/settings.json` 和桌面应用的 `.cursor/hooks.json`。`matcher` 为正则匹配工具名，`type` 为 `command` 或 `http`，`/hooks` 可查看和管理；默认超时按事件区分，`PostToolUse`/`Stop`/`SubagentStop` 为 600 秒、`UserPromptSubmit` 为 30 秒、`SessionEnd` 为 1.5 秒、其余含 `PreToolUse` 为 5 秒，`SessionEnd` 超过 60 秒会被截到 60。事件包括 `SessionStart`/`SessionEnd`、`UserPromptSubmit`、`PreToolUse`/`PostToolUse`、`PermissionDenied`、`Stop`、`Notification`、子 agent 事件和压缩事件；事件 JSON 经 stdin 传入并附带 `GROK_HOOK_*` 环境变量。`PreToolUse` 通过 stdout 的 `decision: deny` 或退出码 2 拦截，其余失败默认 fail-open，可设 `failClosed: true`（仅对 `PreToolUse` 和 `UserPromptSubmit` 生效）。

**保留理由**：提供 hook 的配置格式、兼容来源、按事件的默认超时、脚本输入输出约定及 fail-open/fail-closed 判定规则。

---
