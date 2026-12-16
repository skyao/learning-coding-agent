---
title: "Slack 集成"
linkTitle: "Slack 集成"
date: 2026-12-16
originalTitle: "Slack"
sourceUrl: "https://docs.grok.com/build/agents-window/integrations/slack"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 Slack 中提及 `@Build` 可启动并协作操控 Cloud Agent，应用在 Slack 中显示为 Build (fka Cursor)；支持 `@Build settings`、`@Build agent`、`@Build list my agents`、`@Build pool` 等命令，以及 repo、env、branch、model、autopr、worker、pool、self_hosted、channel 等选项，代码块内的 `key=value` 选项会被忽略。Slack 中启动的智能体默认以团队服务账号运行以便同事共同跟进，但每条消息使用发送者自己的 MCP 连接、审批、PR 与提交归属和计费，能否跟进由 Team Follow-ups 设置控制，`@Build agent` 可在已有智能体的线程中强制新建智能体。默认模型、基础分支、路由规则（关键词映射到仓库或环境）、频道设置和团队/频道默认池均可配置，频道设置仅适用于公开频道，池需要 Enterprise 计划且仅在 Cloud Agents dashboard 开启 Enable self-hosted machines 时生效。Reply mode 默认 Follow threads，团队管理员可改为 Mentions only；隐私方面支持 Privacy Mode，但不支持 Privacy Mode (Legacy)，Slack 链接预览默认开启。

**保留理由**：记录 Slack 中调用 Cloud Agent 的命令与选项优先级、线程协作与服务账号归属规则，以及频道、路由、默认池和隐私配置。
