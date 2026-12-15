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
translation: 已翻译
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

权限

本页介绍 Terminal UI。关于 Agents Window，见 [Agents Window 中的运行模式](/build/agents-window/agent/security/run-modes)。

权限决定哪些工具调用可以运行。[沙箱（sandbox）](/build/features/sandbox)与之独立：它限制已批准的调用可以在文件系统和网络上做什么。

## 模式

| 模式 | 行为 | 进入方式 |
| ---- | -------- | --------- |
| Ask（auto 不可用时的默认值） | 对任何尚未允许的操作进行提示 | — |
| Auto（Terminal UI 中的默认值） | 分类器自动批准安全工具；危险工具仍可能提示（`deny` 规则和 hooks 仍生效） | `/auto-review`、功能开启时的 `Shift+Tab` |
| Always-approve | 自动批准工具调用（`deny` 规则和 PreToolUse hooks 仍然生效） | `/always-approve`、`Ctrl+O`、`Shift+Tab`、`grok --always-approve` |

`Shift+Tab` 循环切换 Agent → Plan → Ask → Auto（可用时）→ Always-approve。该循环中的 Ask 是 [ask 模式](/build/modes-and-commands#ask)，而不是表中的 Ask 权限模式。`/auto-review` 仅在 auto 权限模式功能启用时出现。在 always-approve 开启时运行 `/auto-review`（或反过来）会切换模式，而不是叠加。auto 生效时状态显示 `auto-review`，当 `plan` 或 `ask` 之一开启时显示在它旁边。

默认值仅在用户配置中设置（`~/.grok/config.toml` 或托管配置/requirements——不是项目里的 `.grok/config.toml`）：

```text
[ui]
permission_mode = "auto" # or "ask" | "always-approve"
```

旧键 `approval_mode` 和 `yolo = true` 仍然有效；同时设置多个时，`permission_mode` 优先。

[Plan 模式](/build/features/plan-mode)是独立的：规划时编辑工具仍受限，并且在 auto 或 always-approve 下不会跳过计划评审界面。

非交互模式（如 `dontAsk`）以及锁定关闭 always-approve：见[企业部署](/build/enterprise#permissions)。

## Allow 和 deny 规则

```text
[permission]
rules = [
  { action = "allow", tool = "bash", pattern = "git *" },
  { action = "allow", tool = "read" },
  { action = "deny",  tool = "bash", pattern = "rm -rf *" },
]
```

`--allow` / `--deny` 在每次调用时接受相同的模式。支持的过滤器包括 `Bash`、`Edit`、`Read`、`Grep`、`MCPTool`、`WebFetch` 和 `WebSearch`。`deny` 始终优先于 `allow`。

已记住的「always allow」授权遇到 `rm` 和 `git push` 等危险模式时仍会提示。显式配置或 CLI allow 规则会自动批准它们。在 always-approve 下，除非你添加 deny，它们会直接运行。
