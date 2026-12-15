---
title: "文档：定时运行提示词"
linkTitle: "定时任务"
date: 2026-12-15
originalTitle: "Run prompts on a schedule"
sourceUrl: "https://code.claude.com/docs/en/scheduled-tasks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：会话级定时任务让 Claude 在 Claude Code 会话内按间隔自动重跑提示词，可用 /loop 和 cron 调度工具反复执行、轮询状态或设置一次性提醒。提供间隔和提示词时如 /loop 5m check the deploy 按固定 cron 运行，只提供提示词时 Claude 在 1 分钟到 1 小时之间动态选择延迟，不带参数则运行内置维护提示词或项目/用户目录下的 loop.md。固定间隔转换为 cron 表达式，支持 s、m、h、d 单位，秒向上取整到分钟；每个任务有 8 字符 ID，一个会话最多 50 个任务，定期任务创建 30 天后过期，v2.1.330 之前为 7 天。调度器每秒检查到期任务，定期任务最多延后 30 分钟，整点或半点的一次性任务最多提前 90 秒运行，设置 CLAUDE_CODE_DISABLE_CRON=1 可禁用调度器。与 Cloud 和 Desktop 定时任务相比，/loop 需要会话打开且最小间隔 1 分钟，而 Cloud 任务最小间隔 1 小时且不要求本机开启。

**保留理由**：说明会话级定时任务的 /loop 用法、loop.md 自定义、jitter 与过期规则、cron 表达式、禁用方式，以及与 Cloud/Desktop 调度选项的对比。
