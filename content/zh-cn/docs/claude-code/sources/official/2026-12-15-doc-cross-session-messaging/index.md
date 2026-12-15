---
title: "文档：向其他 Claude Code 会话发送消息"
linkTitle: "跨会话消息"
date: 2026-12-15
originalTitle: "Message your other Claude Code sessions"
sourceUrl: "https://code.claude.com/docs/en/cross-session-messaging"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：跨会话消息功能让 Claude 在一个 Claude Code 会话中向另一个会话发送消息，消息仅是 Claude 写的文本，不包含发送方的对话历史或文件。该功能要求 macOS 和 Linux（含 WSL 2）上 Claude Code v2.1.224 或更高版本，原生 Windows 上要求 v2.1.234 或更高版本，满足要求后默认开启。Claude 通过 ListAgents 发现目标、用 SendMessage 发送，可在会话间传递发现、状态或决定；从 v2.1.232 起可用 @ 提及指定会话，v2.1.236 起可请求在被监视会话下次空闲或退出时收到一次通知，12 小时内无通知则丢弃订阅。接收方可设置 crossSessionInbound 为 accept、hold 或 refuse 控制入站消息；本机消息经每会话套接字或命名管道传输，不经过 Anthropic 服务器；跨机器会话消息经 Anthropic 服务器和 Remote Control 传输，云会话消息则经 Anthropic 服务器直接到达。

**保留理由**：说明了跨会话消息的发送与接收机制、通知订阅、入站控制、跨机器传输路径以及版本与安全限制等操作细节。
