---
title: "检查点（Checkpointing）"
linkTitle: "检查点"
date: 2026-12-02
originalTitle: "Checkpointing"
sourceUrl: "https://code.claude.com/docs/en/checkpointing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新, 上下文工程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 自动跟踪文件编辑工具所做的修改：每个开启一个 turn 的提示创建一个检查点，会话内保留最近 100 个检查点的文件快照，检查点随对话保存，恢复会话后仍可 /rewind。快照默认在会话最后一次保存约 30 天后由清理机制删除，可通过 cleanupPeriodDays 调整。/rewind（或连按两次 Esc）提供恢复代码和对话、仅恢复对话、仅恢复代码、从此处总结、总结到此处等选项，总结类似定向的 /compact。局限：只由 Bash 命令改动的文件不被跟踪，subagent 的编辑通常不被恢复，符号链接和硬链接不恢复，外部改动可能被覆盖；检查点不能替代 Git 等版本控制。

**保留理由**：说明 Claude Code 如何以文件快照实现会话级撤销，及其与上下文压缩、subagent、Bash 的边界。
