---
title: "权限（Terminal UI）"
linkTitle: "权限（Terminal UI）"
date: 2026-12-15
originalTitle: "Permissions"
sourceUrl: "https://docs.grok.com/build/features/permissions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Terminal UI 中权限决定哪些工具调用可以运行，与沙箱相互独立。权限模式包括 Ask（auto 不可用时的默认值）、Auto（Terminal UI 默认）和 Always-approve：Auto 由分类器自动批准安全工具，危险工具仍可能提示，deny 规则和 hooks 仍生效；Always-approve 自动批准所有工具调用，但 deny 规则和 PreToolUse hooks 依然适用。可用 `/auto-review`、`/always-approve`、`Ctrl+O`、`Shift+Tab` 或 `grok --always-approve` 切换，默认模式通过 `[ui]` 下的 `permission_mode`（`"auto"`、`"ask"` 或 `"always-approve"`）配置，旧键 `approval_mode` 与 `yolo = true` 仍有效且 `permission_mode` 优先。allow/deny 规则在 `[permission]` 的 `rules` 中配置或用 `--allow/--deny` 按次传入，支持 `Bash`、`Edit`、`Read`、`Grep`、`MCPTool`、`WebFetch`、`WebSearch` 等过滤器，deny 始终优先于 allow。已记住的 always allow 授权遇到 `rm`、`git push` 等危险模式仍会提示，而显式配置或 CLI allow 规则会自动批准。

**保留理由**：说明 Terminal UI 三种权限模式的默认值、切换入口、配置键与优先级，以及 allow/deny 规则和危险命令的例外行为。

---
