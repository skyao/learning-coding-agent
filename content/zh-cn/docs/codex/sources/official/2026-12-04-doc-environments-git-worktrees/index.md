---
title: "Codex 文档：Worktrees（工作树）"
linkTitle: "Worktrees"
date: 2026-12-04
originalTitle: "Worktrees"
sourceUrl: "https://learn.chatgpt.com/docs/environments/git-worktrees"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [运行环境, 多智能体, 协作流程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Worktrees 让 Codex 在同一项目里并行运行多个互不干扰的对话，底层使用 Git worktree，因此只适用于 Git 仓库；定时任务也可在后台专用 worktree 中运行。页面说明 Local checkout、Worktree、Handoff 的术语，以及从 worktree 创建分支、或用 Handoff 在 Local 与 Worktree 之间移动对话和代码的两条路径；Git 一个分支同一时间只能在一处检出。Codex 托管的 worktree 默认建在 `$CODEX_HOME/worktrees`，以所选分支的 `HEAD` 为起点，默认 detached HEAD；被 `.gitignore` 忽略的文件可通过仓库根目录的 `.worktreeinclude` 复制进本地托管 worktree。默认保留最近 15 个托管 worktree，删除前会保存快照，可在重新打开对话时恢复。

**保留理由**：官方对 worktree 并行工作方式、Handoff 机制和清理策略的完整说明，是其他篇中没有的并行编码隔离细节。
