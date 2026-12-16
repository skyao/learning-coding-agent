---
title: "Slack Agents"
linkTitle: "Slack Agents"
date: 2026-12-16
originalTitle: "Slack agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/slack"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Slack agent 在有人提及、发送 DM 或在监听的频道发帖时被唤醒，并可在同一线程内回复；同一线程的后续消息延续同一会话，默认所有 DM 共享一个会话，设置 `continuation: "slack.dmthread/v2"` 可让每个顶级 DM 拥有独立会话和线程。回复支持 `post`（默认，带状态芯片的一条完整回复）、`stream`（实时流式回复）和 `agentic`（由智能体决定何时发布进展）模式，卡片可用 `timeline`（默认）或 `plan` 展示。可通过 `engagement.channelPosts` 监听频道帖子，允许列表为 1 到 10 个以 `C` 或 `G` 开头的频道 ID，示例防抖为 `15_000` 毫秒，托管主机上 `debounceMs` 无效；默认不回复工作区外的人，可用 `respondTo: "author"` 将对话限制在发起者之间。文档还说明了连接 Slack 的 CLI 命令、托管应用的默认 bot scopes（可通过 `slack-manifest.json` 的 `botScopes` 覆盖并须包含必需项）以及禁止的 scope 家族。

**保留理由**：记录了 Slack 的唤醒与线程/DM 会话规则、三种回复模式、频道帖子监听与访问控制，以及应用连接和 scope 配置边界。
