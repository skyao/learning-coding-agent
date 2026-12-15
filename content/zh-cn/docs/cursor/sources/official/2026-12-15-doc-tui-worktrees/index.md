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
translation: 已翻译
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

终端 UI 工作树（worktree）

本页介绍终端 UI（Terminal UI）。Agents Window 的说明见 [Agents Window 中的工作树](https://docs.grok.com/build/agents-window/configuration/worktrees)。

工作树会话运行在你仓库的一个隔离副本中，因此并行 agent 不会互相覆盖对方的文件。工作树需要 git 仓库，位于 `~/.grok/worktrees/<repo>/<name>` 下，并从你当前的 HEAD 启动，包括未提交的更改。[子代理](https://docs.grok.com/build/features/subagents)在父代理委派并行工作时也可以请求工作树隔离。

## 启动一个工作树

```bash
grok -w
grok --worktree=feat "refactor module X" # = keeps the prompt out of the name
grok -w --ref main "fix the flaky test"  # clean checkout of the ref
grok -w -r <session-id>                  # resume in a fresh worktree
```

在 TUI 中：`/fork --worktree` 将当前会话 fork 到一个工作树中，欢迎界面上的 `Ctrl+W` 打开 New Worktree 对话框，[Agent Dashboard](https://docs.grok.com/build/features/dashboard) 中的 `Ctrl+W` 将新 agent 派发到工作树中。`/new` 和 `/fork` 是否提供工作树选项是可配置的——见 [TOML 值](https://docs.grok.com/build/settings/reference#toml-values)。

工作树是一个真实的 git 检出，以分离头指针（detached）状态停在其基础提交上；用普通的 git 合并改动。

## 清理与维护

结束或删除会话会将其工作树留在原地，你可以随时用下面的命令自行移除工作树。Grok 也会为你收集旧的工作树：启动会话时会运行一次垃圾回收，限制为最多每六小时一次，它会移除 macOS 和 Linux 上超过七天的会话工作树。你自己创建的工作树（而不是通过会话或 fork 创建的）永远不会按时间过期。

自动回收过程采用与 `grok worktree gc` 相同的安全检查，因此会保留任何仍包含工作的内容：有未提交更改、有未推送提交、有仅存在于此处的被忽略或未跟踪内容，或正被运行中的进程使用的工作树。要完全手动管理工作树，请在 `$GROK_HOME/config.toml` 中关闭该过程：

```toml
[worktree.auto_gc]
enabled = false
```

| 命令 | 作用 |
| ------- | ------------ |
| `grok worktree list` | 列出受跟踪的工作树 |
| `grok worktree show <id>` | 显示一个工作树的详情 |
| `grok worktree rm <ids...>` | 移除工作树（`--dry-run` 可预览） |
| `grok worktree gc` | 移除目录已不存在的条目；`--max-age 7d` 还会使未被运行中进程使用的空闲工作树过期 |
