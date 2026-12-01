---
title: "dsh-superagent 设计文档 003：执行"
linkTitle: "superagent 执行"
date: 2026-10-31
originalTitle: "003 Execution"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [多智能体, Agent 循环, 运行环境]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 003 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：003 Execution 描述 Ticket 被接受后的执行、交付与恢复。Ticket 的 stage 由等待对象决定（person/delivery、answer、review、blocked/failed，working/queued，idle，working）；每个 Ticket 一个名为 `worker-<ticket id>` 的 Executor Session 和一个目录，worker preset 把前台 shell 命令 5 秒后转后台，后台工作每轮最多 30 分钟，prepare 命令限时十分钟。并发上限作用于 worker slot，另留一个额外 slot 给人的消息；执行变量均以 `DSH_SUPERAGENT_` 开头。合并由 Delivery requirements prompt 控制，默认仅在 additions 加 deletions 少于 200 行等条件下允许 auto-merge；失败恢复部分涵盖 HTTP 408/429/5xx 的三次退避重试、重启、stored work 与 Channel 退避（5 秒起，翻倍至 300）。

**保留理由**：提供 007 没有的 Ticket 阶段定义、worker slot 与后台任务规则、合并条件和各类失败与重启恢复的行为。
