---
title: "文档：用检查点回退文件更改"
linkTitle: "文件检查点与回退"
date: 2026-12-15
originalTitle: "Rewind file changes with checkpointing"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/file-checkpointing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Agent SDK 的文件检查点功能：跟踪会话中通过 `Write`、`Edit` 和 `NotebookEdit` 工具所做的修改，并在修改前备份文件，使文件可回退到之前任意状态。每个启动一轮的 prompt 是一个检查点，其用户消息 UUID 作为恢复点；回退只恢复磁盘文件，不回退对话历史。回退时会删除 Claude 创建的文件并恢复被修改文件，跳过符号链接、硬链接等非普通文件等路径并计入 `skippedLinks`，该跳过行为需要 Claude Code v2.1.216 或更高版本。使用时需启用 `enable_file_checkpointing`/`enableFileCheckpointing` 并配置 `replay-user-messages` 以在流中获取 UUID，再通过 `rewindFiles()`/`rewind_files()`（可恢复会话后调用）或 CLI 的 `--rewind-files` 执行回退。限制包括 Bash 命令所做的更改、子代理编辑（前台 `context: fork` 技能除外）不会被跟踪，且检查点绑定原会话，只处理本地文件内容。

**保留理由**：提供文件检查点的启用选项、检查点 UUID 捕获与回退 API/CLI 用法，并列出不跟踪的改动类型和排错项。
