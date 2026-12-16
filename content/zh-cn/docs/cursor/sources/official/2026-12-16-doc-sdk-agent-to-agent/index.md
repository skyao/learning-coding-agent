---
title: "Peer agents：智能体间委派"
linkTitle: "Peer agents"
date: 2026-12-16
originalTitle: "Peer agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/agent-to-agent"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：对等连接（peer connection）让一个智能体向独立的专家智能体求助，专家保留自己的指令、工具和会话；在 Grok Build 托管主机上，团队拥有的智能体按部署 slug 互相访问，Agent SDK 负责任务路由与认证。用 `defineConnection({ agent: "weather-agent", ... })` 定义连接，文件名会成为 MCP 服务器名，并给调用方一条单向路由规则，然后从已推送的 Git ref 分别部署两个智能体。`ask` 首次返回 `{ status, sessionId, reply }` 并可带 `sessionId` 继续专家之前的会话；若专家仍在运行则返回 `status: "running"`，应调用 `check` 直到 `completed`，否则结束回合会丢失回复。也可用 `call_tool` 直接调用对等方工具而不启动模型回合；文档还比较了 subagent 与 peer 的区别，并说明本地可用 `agent-sdk dev ./agents` 在同一进程中运行多个项目。

**保留理由**：记录了智能体间对等连接的配置、路由与认证假设、异步 ask/check 会话机制，以及子智能体与对等智能体的边界差异。
