---
title: "自动化（Automations）"
linkTitle: "自动化 Automations"
date: 2026-12-15
originalTitle: "Automations"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/automations"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Automations 在后台运行 cloud agents，可按定时或 GitHub、GitLab、Slack、webhooks、Linear、Sentry、PagerDuty 等事件触发；可从 Agents Window、web app、`/automate` skill 或市场模板创建，并配置触发条件、prompt、可选工具（Send to Slack、Comment on Pull Request、MCP 等）和仓库（无仓库、单仓库或多仓库环境）。触发器包含 cron/预设定时、GitHub/GitLab/Bitbucket Cloud 的 PR 与 push 事件（fork 打开的 PR 会报错不支持，PR merged 例外）、Slack 公共频道消息/表情反应/频道创建、返回私有 HTTP 端点的 webhook，以及 Linear、Sentry、PagerDuty 事件。Webhook 用 `Authorization: Bearer` API key 鉴权，成功返回 200 和 `backgroundComposerId`，另有 400/401/403/422/503 等状态码；Memories 默认开启、跨运行读写命名条目，computer use 默认包含。团队可设 Run as（Me 或 Service account）和 Access（Private、Members can view、Members can edit），设为 Service account 的 automation 有独立 service account（如 `automation-<id>`）；删除 automation 不可恢复并吊销其 API key。

**保留理由**：系统记录各类触发器、webhook 请求格式与响应码和轮询方式、工具能力（PR、Slack、MCP、Memories、computer use）及 Run as 计费与权限模型。

---
