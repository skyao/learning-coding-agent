---
title: "会话、事件与流式输出"
linkTitle: "会话与事件流"
date: 2026-12-16
originalTitle: "Sessions, events, and streaming"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/sessions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：会话保存一段对话、其工作区以及每条消息和工具调用的只追加记录，会话属于创建它的主体，其他调用方访问该会话路由会得到 `403`。标识符有用于续接渠道的 `continuationToken` 和用于流事件、检查状态或会话绑定工具调用的 `sessionId`，内置 HTTP API 在每次接受的跟进后轮换 token，过期 HTTP token 返回 `409`。会话分为等待跟进的 `chat`（处于 `session.waiting`）和以 `session.completed` 或 `session.failed` 结束的 `task`（发跟进返回 `409`）。繁忙会话在 HTTP playground、`POST /v1/session/:id` 和 MCP `ask` 下默认抢占，Slack 提及、DM 和告警监听则合并，也可在 `send()` 中传 `admission: "coalesce"`；`send()` 返回 `deliveryId`，可通过 `nudge.delivered` 的 `deliveryId` 或 `message.received` 的 `deliveryIds` 追踪投递，`ctx.steer()` 可向当前运行中的轮次插入消息。事件流是 NDJSON，每行含 `{ type, index, sessionId, turnId?, at, data }`，覆盖 `session.*`、`turn.*`、`summary`、`step.*`、`reasoning.*`、`message.*`、`actions.*`、`subagent.*` 和 `artifact.tagged` 等类型。

**保留理由**：记录会话标识符、chat/task 模式、繁忙会话的抢占与合并策略、跟进投递追踪和事件流格式。
