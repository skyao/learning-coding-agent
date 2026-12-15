---
title: "Automation 命令（/automation）"
linkTitle: "Automation 命令"
date: 2026-12-15
originalTitle: "Automation command (/automation)"
sourceUrl: "https://antigravity.google/docs/commands/automation/"
altUrls: ["https://antigravity.google/docs/commands/automation.md"]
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

**内容摘要**：`/automation` 可在 Antigravity App 和 Web 上通过对话创建定时后台自动化，替代手写 `sidecar.json`。agent 会确认运行频率（每小时、每天、每周或自定义 cron）、日期时间和 IANA 时区（`CRON_TZ`），转换为五字段 cron 表达式，把任务改写为自包含提示词，并保存到 `~/.gemini/config/sidecars/<automation-id>/sidecar.json` 或云端 Remote Agents 环境；新自动化默认处于暂停状态。自动化默认使用 Flash 模型，可选 Flash Lite、Flash 或 Pro；可选立即试运行以记录精确的 `agent_permissions`，无人值守运行会自动拒绝原本需审批的操作。文中还对照了 `/automation` 与 `/schedule`：前者持久跨会话、面向无人值守任务，后者限于当前会话并唤醒带完整历史的 agent。

**保留理由**：这是 `/automation` 命令的完整说明，给出与 `/schedule` 在适用范围、生命周期、上下文、权限上的逐项对照，以及 `agent_permissions` 的权限模型和配置文件位置。
