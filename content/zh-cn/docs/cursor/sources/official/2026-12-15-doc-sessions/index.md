---
title: "会话管理（Terminal UI）"
linkTitle: "会话管理"
date: 2026-12-15
originalTitle: "Sessions"
sourceUrl: "https://docs.grok.com/build/features/sessions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok 会自动把每次对话（提示、回复和工具调用）保存到磁盘，TUI、无头模式和 ACP 中的会话行为一致。可用 `/resume`、`grok --resume <session-id>`、`grok --resume` 或 `grok -c` 恢复会话，`--fork-session` 在恢复时分支，`/fork [directive]` 从副本创建同级会话，`/rewind` 按提示回退并截断对话但不还原磁盘文件。`/compact [context]` 压缩历史并可选说明保留内容，上下文填满时也会自动压缩，`/context` 或 `/session-info` 查看用量。多步工作由智能体维护 pending、in progress、completed、cancelled 状态的 todo 列表，在智能体界面按 `Ctrl+T` 查看并随会话保存。会话管理命令包括 `/sessions`、`/rename`、`grok sessions list/search/delete` 与 `grok export <id> [file]`（支持 `--clipboard`）。

**保留理由**：覆盖会话的自动保存、恢复与分叉、回退与压缩、todo 列表和管理/导出命令的完整用法。

---

会话

Grok 会自动把每次对话保存到磁盘：提示、回复和工具调用。会话（sessions）在 TUI、无头模式以及通过 ACP 使用时行为一致。

## 恢复会话

在 TUI 中，`/resume` 会打开当前工作区最近会话的选择器；欢迎界面也会列出这些会话。在命令行中：

```bash
grok --resume <session-id>   # a specific session
grok --resume                # the most recent for this directory
grok -c                      # shorthand: continue the most recent
```

在无头模式下，从 JSON 输出中读回会话 ID，并传给 `-r`，即可构建多步骤自动化：

```bash
grok -p "Start the refactor" --output-format json | jq -r '.sessionId'
```

`-s, --session-id` 用你提供的 UUID 为新会话命名；它不会恢复已有会话。要在恢复会话时分支而不是继续原会话，请加上 `--fork-session`。

## 分叉

`/fork [directive]` 把当前会话分叉为一个同级会话（peer），从对话的副本开始。传入 `--worktree` 或 `--no-worktree` 可选择分叉是否在仓库的隔离副本中运行，以免并行会话互相覆盖文件——见[工作树（Worktrees）](/build/features/worktrees)。

## 回退

`/rewind`（或空闲时按 `Esc Esc`）会按每条提示列出回退点。选择一个回退点会把对话截断到该处，并丢弃之后的轮次。回退会让磁盘上的文件保持原样，因此智能体在该点之后所做的改动仍会保留；如果需要，用 git 还原它们。

## 压缩

`/compact [context]` 压缩对话历史以回收上下文窗口，可选地说明要保留哪些内容。上下文窗口填满时 Grok 也会自动压缩；可用 `/context` 或 `/session-info` 查看用量。

## 待办列表

对于多步骤工作，智能体会维护一个结构化的待办（todo）列表，让你看到计划了什么、正在进行什么以及已完成什么。条目使用 pending（待处理）、in progress（进行中）、completed（已完成）和 cancelled（已取消，某一步被放弃时）状态。

在智能体界面上，按 `Ctrl+T` 查看待办面板。列表是会话的一部分：恢复同一会话时，待办会连同最后的状态一起恢复。

待办不同于[后台任务](/build/features/background-tasks)，后者跟踪长时间运行的命令和监视器。

## 日常管理

| 命令 | 作用 |
| ------- | ------------ |
| `/sessions` | 切换、重命名或关闭活动会话 |
| `/rename <title>` | 重命名当前会话（别名 `/title`） |
| `grok sessions list` | 列出此目录最近的会话 |
| `grok sessions search <query>` | 搜索会话标题和提示 |
| `grok sessions delete <id>` | 永久删除会话 |
| `grok export <id> [file]` | 将对话记录导出为 Markdown（`--clipboard` 复制到剪贴板） |
