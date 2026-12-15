---
title: "文档：用 worktree 运行并行会话"
linkTitle: "Worktree 并行会话"
date: 2026-12-15
originalTitle: "Run parallel sessions with worktrees"
sourceUrl: "https://code.claude.com/docs/en/worktrees"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 多智能体, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：这篇文档说明如何用 git worktree 隔离并行 Claude Code 会话，使每个会话拥有独立的工作目录和分支，共享同一仓库历史与远程。通过 claude --worktree 或 -w 加名称可在 .claude/worktrees/<name>/ 下创建 worktree 并新建 worktree-<name> 分支，省略名称时自动生成名称；自定义子代理可在 frontmatter 设置 isolation: worktree 以使用独立 worktree。.worktreeinclude 使用 .gitignore 语法把被 git 忽略的文件（如 .env）复制到新 worktree，WorktreeCreate 和 WorktreeRemove 钩子可替换默认 git 逻辑以支持 SVN、Perforce、Mercurial 等非 git 版本控制。会话在 worktree 中处于隔离时，Claude Code 会阻止编辑主检出中的文件、阻止工作目录指向主检出的命令以及可识别的 git 重定向命令，并说明清理、恢复与故障排查行为。

**保留理由**：提供了 worktree 的创建、隔离执行、子代理隔离、.worktreeinclude 复制、清理、恢复和非 git 钩子配置等操作细节。
