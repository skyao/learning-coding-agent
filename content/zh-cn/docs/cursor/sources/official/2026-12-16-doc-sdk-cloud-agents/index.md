---
title: "Cloud Agents 扩展"
linkTitle: "Cloud Agents"
date: 2026-12-16
originalTitle: "Cloud Agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/cloud-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 多智能体, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`cursor-cloud-agents` 扩展让 Agent SDK 智能体把编程工作交给 Grok Build 云智能体，后者在仓库检出中工作并推送分支和 PR，同时你的智能体继续与用户对话。挂载时配置 `cloud.repos` 和 `autoCreatePR` 等默认项；启动使用挂载的 `apiKey` 或宿主的 Grok Build 客户端，并消耗该账户的云智能体额度。当会话启动的云智能体停止时扩展会唤醒该对话一次，唤醒消息给出 agent id 和状态并提示调用 `cloud__get`；在 Grok Build 托管主机上唤醒重试每分钟一次、最多 10 次，扩展在 24 小时后停止等待唤醒。文档说明不会轮询，非托管环境启动、设置了自有 `apiKey` 或使用 `envVars` 的启动可能没有唤醒（`watching: false`），并列出 `cloud.teamMcpServers`（最多 50 个）等配置项以及 `launchCloudAgent`、`getCloudAgent` 和 `agentId`（`bc-<uuid>`）的代码用法。

**保留理由**：记录了云智能体扩展的挂载与配置项、唤醒/重试/超时边界、无唤醒情形及程序化结果读取接口。
