---
title: "企业安全与管理员管控"
linkTitle: "企业安全与管理员管控"
date: 2026-12-16
originalTitle: "Google Cloud console"
sourceUrl: "https://antigravity.google/docs/business/security/"
altUrls: ["https://antigravity.google/docs/business/security.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Google Cloud 管理的 Gemini Enterprise 中，管理员可在 Gemini Enterprise > Settings > AI developer tools 集中管控 agent 权限、外部网络与 MCP 访问、多智能体能力和合规日志。页面用表格列出工作区文件边界、终端与沙箱、浏览器 agent、MCP 服务器、插件、多智能体命令、审计与用量日志等策略项、对应设置和初始默认值，例如文件边界默认 Deny、MCP 默认 Disabled、插件默认 Enabled。Google Cloud 独有的治理还包括 VPC Service Controls、Cloud Audit Logs 与 HIPAA 等合规要求。开发者可在管理员上限内叠加 Deny > Ask > Allow 本地规则，App 和 CLI 分别通过全局权限设置或 /permissions、~/.gemini/antigravity-cli/settings.json 配置，CLI 可用 --sandbox（macOS 的 seatbelt、Linux 的 bubblewrap、Windows 的 AppContainer）。

**保留理由**：汇总了企业版管理员策略的默认值、版本要求和 Admin Console 与 Google Cloud console 两套管理面对客户端权限的不同约束规则。
