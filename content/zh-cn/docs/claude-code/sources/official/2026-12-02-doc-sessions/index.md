---
title: "管理会话"
linkTitle: "会话管理"
date: 2026-12-02
originalTitle: "Manage sessions"
sourceUrl: "https://code.claude.com/docs/en/sessions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [上下文工程, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：会话是与项目目录绑定的已保存对话，Claude Code 在工作时持续以 JSONL 形式保存到 `~/.claude/projects/<project>/<session-id>.jsonl`。恢复入口包括 `claude --continue`、`claude --resume`（可带名称、会话 ID 或转录文件路径）、`claude --from-pr <number>` 和会话内的 `/resume`；恢复时还原对话历史、模型、权限模式和进行中的目标，后台 Bash 和 monitor 任务不会恢复。`/branch` 或 `--fork-session` 复制对话得到分支，原会话保持不变；两个终端同时恢复同一会话会写入同一份转录，可能丢失消息。上下文管理命令为 `/clear`、`/compact` 和 `/context`，`/export` 导出对话文本，转录默认保留 30 天，可通过 `cleanupPeriodDays` 修改。

**保留理由**：说明会话持久化格式、恢复时还原的状态范围、分支机制和转录保留策略，用于研究会话状态与上下文管理的产品实现。
