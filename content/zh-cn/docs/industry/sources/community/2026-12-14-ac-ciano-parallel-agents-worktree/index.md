---
title: "在同一仓库并行运行 Claude Code 与 Codex：git worktree 与「完成」判定"
linkTitle: "并行运行 Claude 与 Codex"
date: 2026-12-14
originalTitle: "Claude CodeとCodexを同じリポジトリで並列に動かす：git worktreeと「完了」の判定"
sourceUrl: "https://zenn.dev/ac_ciano/articles/parallel-coding-agents-git-worktree"
author: "ac_ciano"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体, 协作流程, 运行环境]
products: [claude-code, codex, opencode]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-14）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文）；作者是 Ordewell（Apache-2.0）的开发者，文中注明写作借助翻译与生成 AI、命令与行为基于 Ordewell 0.17.1。文章讨论在同一仓库用 git worktree 并行运行 Claude Code、Codex 等编程智能体，以及任务图、完成判定和合并流程，并给出 Ordewell 演示输出。通过 Zenn 文章 API 取正文；提示框还原为引用块，删去文末作者卡片、目录与讨论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者为说明在单一仓库并行运行多个编码 agent（如 Claude Code 与 Codex）时如何避免文件互相覆盖和 diff 混乱，以自己开发的开源项目 Ordewell（Apache-2.0，文中命令与行为基于 0.17.1）为例介绍工作方式。它为每个任务创建独立 git worktree 与分支，并把原检出中的 `node_modules`、`.env` 和 agent 配置文件链接到各 worktree，或通过 `worktreeSetupCommand` 执行准备命令；执行前先由只读规划器生成带依赖关系的任务图供人审阅修改，独立任务并行、依赖任务在前置任务合入每次 run 的集成分支后再开始，可在同一计划中为不同任务混合 Claude Code、Codex、OpenCode、GitHub Copilot CLI、Gemini CLI 等 14 种 agent。任务完成不以进程正常退出为准，而要求 agent 调用 Ordewell 通过 MCP 提供的 `task_complete` 报告 `done`（未报告只催一次，仍无报告则交给人），检查—修复循环默认 3 轮、最多 10 轮；执行结果默认不自动合入当前检出分支，需人工 review/merge/discard，冲突先让同一 agent 在保留的 worktree 中修复（默认最多 2 次），否则交给人。作者还列出 worktree 不是沙箱、不隔离数据库和端口、规划器可能写出糟糕计划、更快触及使用上限、1.0 前可能有破坏性变更等限制。

**保留理由**：提供了多 agent 并行开发从 worktree 准备、任务图规划、`task_complete` 完成判定、检查—修复循环到冲突修复与人工合并的具体机制，并附可运行的 `ordewell demo` 输出与安装方式。

---
