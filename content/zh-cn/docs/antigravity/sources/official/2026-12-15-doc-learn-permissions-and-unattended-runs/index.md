---
title: "权限与无人值守运行"
linkTitle: "权限与无人值守"
date: 2026-12-15
originalTitle: "Permissions and unattended runs"
sourceUrl: "https://antigravity.google/docs/learn/permissions-and-unattended-runs/"
altUrls: ["https://antigravity.google/docs/learn/permissions-and-unattended-runs.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档说明权限控制与运行模式。权限控制由起始预设或模式、终端沙箱、rules 和 hooks 叠成，规则优先级为 Deny > Ask > Allow；App 预设包括 Request Review、Auto 和 Turbo（v2.39.0 起合并了旧的 Default），CLI 用 `default`、`accept-edits`、`auto`、`plan` 及 `--dangerously-skip-permissions` 等模式。运行模式对照表区分常规对话、`/goal`、`/schedule`、`/automation` 和 `agy -p` 的持续时间、可用界面与未批准动作处理方式；`/automation` 和 `agy -p` 不会等待确认，未批准动作会被自动阻止。另给出无人值守运行的安全建议，包括保持沙箱、检查暂停的 automation 权限、给 `agy -p` 传 `--print-timeout`（无默认超时），以及注意被阻止动作时 `agy -p` 仍以退出码 0 结束。

**保留理由**：汇总 App 与 CLI 的权限层级、运行模式对照、无人值守安全注意事项和 `agy -p` 退出码等脚本化行为细节。
