---
title: "Schedule 命令（/schedule）"
linkTitle: "Schedule 命令"
date: 2026-12-15
originalTitle: "Schedule command (/schedule)"
sourceUrl: "https://antigravity.google/docs/commands/schedule/"
altUrls: ["https://antigravity.google/docs/commands/schedule.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/schedule` 让 agent 用内置 `schedule` 工具在当前对话中设置一次性计时器或循环 cron 任务，等待期间不阻塞对话。它支持两种互斥模式：一次性计时器的参数包括 `DurationSeconds`、`Prompt` 和可提前取消的 `TimerCondition`（`never`、`any` 或指定子 agent/后台任务 ID）；循环 cron 模式支持五字段表达式、`MaxIterations`（默认无限）和可选 `IsDaemon`。触发时以高优先级通知唤醒 agent，任务只属于创建它的当前会话，长期任务应改用自动化或 sidecar。该命令覆盖 Antigravity App、CLI、VS Code/Visual Studio/Eclipse IDE 扩展和 Antigravity IDE，并可在 `/tasks` 面板中管理或终止。

**保留理由**：给出 `/schedule` 与 `/automation` 的分工以及 `schedule` 工具的参数细节（`TimerCondition`、`MaxIterations`、`IsDaemon`），补足会话内计时器和 cron 循环的机制说明。
