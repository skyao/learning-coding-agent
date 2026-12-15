---
title: "Terminal UI Worktrees"
linkTitle: "TUI Worktrees"
date: 2026-12-15
originalTitle: "Terminal UI worktrees"
sourceUrl: "https://docs.grok.com/build/features/worktrees"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：worktree 会话在隔离的仓库副本中运行，避免并行 agent 互相覆盖文件，要求 git 仓库，位于 `~/.grok/worktrees/<repo>/<name>`，从当前 HEAD 启动并包含未提交改动，子 agent 也可请求 worktree 隔离。可用 `grok -w`、`grok --worktree=feat "..."`、`grok -w --ref main`、`grok -w -r <session-id>` 启动，或在 TUI 中用 `/fork --worktree`、欢迎界面与 Agent Dashboard 的 `Ctrl+W` 创建。结束或删除会话不会移除 worktree；启动会话时运行垃圾回收，最多每 6 小时一次，清理 macOS 与 Linux 上超过 7 天的会话 worktree，但保留有未提交改动、未推送提交、仅存在于此处的忽略/未跟踪内容或被运行中进程占用的 worktree。可用 `[worktree.auto_gc]` 的 `enabled = false` 关闭自动清理，或用 `grok worktree list/show/rm/gc` 手动管理。

**保留理由**：给出 worktree 的存放路径、启动参数、自动 GC 频率与安全保留条件以及完整管理子命令。

---
