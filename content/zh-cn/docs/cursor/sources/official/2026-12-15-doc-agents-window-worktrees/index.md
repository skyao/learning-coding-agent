---
title: "Agents Window Worktrees（Git 工作树）"
linkTitle: "Agents Window 工作树"
date: 2026-12-15
originalTitle: "Agents Window worktrees"
sourceUrl: "https://docs.grok.com/build/agents-window/configuration/worktrees"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 多智能体, 协作流程, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Worktrees 让智能体在独立的 Git 检出中工作，每个任务拥有自己的文件、依赖和改动，主检出保持不变，适合在同一仓库并行启动多个智能体。Agents Window 会在智能体启动或移入工作树时创建独立检出，完成后可在 Agents Window 查看结果、提交或发 PR，或把结果带回主工作区；IDE 中则使用 `/worktree` 与 `/best-of-n` 命令，后者比较多个模型在独立工作树的结果但不会自动合并。工作树初始化通过 `.cursor/worktrees.json` 配置，支持 `setup-worktree-unix`、`setup-worktree-windows`、`setup-worktree` 三个键，可接受顺序执行的 shell 命令数组或脚本路径。Grok Build 3.5 通过修改时间检查点发现已有工作树，并默认按 `cursor.worktreeCleanupIntervalHours` 和 `cursor.worktreeMaxCount`（默认每台机器 25 个，全设备共享上限）自动清理，仅跳过最近 10 分钟内创建、被其他窗口占用或仍有运行智能体附着的工作树。

**保留理由**：完整说明 Agents Window 工作树的创建、.cursor/worktrees.json 配置格式、Grok Build 3.5 的发现与清理机制及默认上限和保护条件，并给出 IDE 中 /worktree 与 /best-of-n 的用法。

---
