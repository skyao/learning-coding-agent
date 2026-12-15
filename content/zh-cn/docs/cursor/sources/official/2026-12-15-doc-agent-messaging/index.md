---
title: "智能体间消息（Terminal UI）"
linkTitle: "Agent messaging"
date: 2026-12-15
originalTitle: "Agent messaging"
sourceUrl: "https://docs.grok.com/build/features/agent-messaging"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 功能更新, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：在 Grok Build 2.0 及更高版本中，同一会话内的智能体可在工作过程中互发消息：主智能体可中途纠正子智能体而不停止它，子智能体可提前汇报并继续工作，相关子智能体之间也能同步改动，用户还可直接给子智能体发消息。智能体每次向同一会话中的一个接收者发送消息，消息可选加入接收者当前轮次（steer）或等待后续轮次（queue），Grok 会告知每个智能体来自其他智能体的消息不代表用户的请求或批准。消息在对话记录中按发送方、接收方和主智能体视图显示为行，连续多条折叠；子智能体视图按 `Space` 聚焦消息框，默认 `Enter` 排队、`Ctrl+Enter` 立即发送，可在 `config.toml` 的 `[ui]` 下设置 `follow_up_behavior = "steer"`。限制包括单条消息 32,000 字符、智能体发给主智能体的消息 16 条、会话内所有智能体间消息 64 条，超限需用户向主智能体发消息才解除；该功能默认开启，可在 `~/.grok/config.toml` 的 `[features]` 设置 `active_agent_messages = false` 全局关闭，或用 `grok --disallowed-tools send_subagent_message` 对单个会话关闭。

**保留理由**：完整说明智能体间消息的机制、对话记录呈现、用户如何写入子智能体、字符与条数限制、未送达原因及关闭方式，并给出 Grok Build 2.0 的版本门槛。

---
