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
translation: 已翻译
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

智能体间消息

在 [Grok Build 2.0](/build/whats-new) 及更高版本中，同一会话内的智能体可以在工作时互相发送消息。主智能体可以在任务中途纠正[子智能体（subagent）](/build/features/subagents)而不必停止它，子智能体可以提前汇报某些事情并继续工作，而在相关代码上工作的两个子智能体可以告诉对方自己改了什么。你也可以亲自给子智能体发消息。

## 智能体如何互发消息

智能体自行决定何时互相发消息。你也可以在提示词中提出要求：

```text
Start one subagent to update the parser and one to update its tests.
Have each tell the other when it renames a function.
```

智能体可以给同一会话中的任何其他智能体发消息，一次一个接收者。消息要么加入接收者当前轮次（`steer`），要么等待后续轮次（`queue`）。Grok 会告知每个智能体：来自另一个智能体的消息绝不是你的请求或批准。

## 你看到的内容

每条消息是对话记录（transcript）中的一行。智能体的名称是启动它时使用的简短描述，例如 `Audit tax rounding`。

| 对话记录 | 行 |
| --- | --- |
| 发送方的 | `Sent message to Audit tax rounding · steer: “Discount codes now apply before tax.”` |
| 接收方的 | `Audit tax rounding sent a message: “Tax is rounded per line. Totals can be a cent off.”` |
| 主智能体的，用于两个子智能体之间的消息 | `Audit tax rounding sent a message to Update tax tests · steer: “Rounding moved to the order total.”` |

\[图：一段 Grok Build 对话记录，包含一条 Sent message to 行、一条来自子智能体的 sent a message 行，以及一条折叠的 3 messages with 行，位于 Subagent 行和 Read 行下方\]

在子智能体的视图中，启动它的智能体名为 `parent`。连续两条或更多消息会折叠为一行，例如 `3 messages with Audit tax rounding`；开启该智能体轮次的已接收消息则单独占一行。

按 `Right` 展开一行，按 `Left` 折叠一行。`Enter` 会打开另一端的子智能体，或展开已折叠的行。主智能体的对话记录显示它启动的子智能体之间的消息，但不显示更下一层子智能体之间的消息。

## 亲自给子智能体写消息

在某子智能体的行上按 `Enter` 打开它的视图。按 `Space` 聚焦消息框并输入。默认情况下，`Enter` 会把你的消息排队留到后续轮次，而 `Ctrl+Enter`（或[你的终端立即发送键](/build/keyboard-shortcuts#terminal-differences)）会引导（steer）子智能体正在运行的轮次而不停止它。如果你的终端不会发送该按键，可在 `config.toml` 的 `[ui]` 下设置 `follow_up_behavior = "steer"`，让 `Enter` 执行引导。

一条轻提示（toast）会说明你的消息是加入了子智能体正在运行的轮次（`Steering …`）、在等待（`Queued for …` 或 `Queued after its current task …`），还是唤醒了空闲的子智能体（`Waking …`）。消息框只接受纯文本：没有斜杠命令，也没有图片。

你可以给主智能体启动的任何子智能体写消息。对于由另一个子智能体启动的子智能体、[工作流（workflow）](/build/features/workflows)运行的智能体，或在你恢复会话之前就存在的子智能体（直到主智能体再次运行它），没有消息框。要联系其中之一，请让主智能体转达你的消息。

## 限制

为防止智能体之间无休止地互相交流，Grok 会统计自你上次给主智能体发消息以来它们发送的消息。你自己的消息不计入。会自行解除的限制不在此列出。

| 限制 | 值 | 超过后 |
| ----- | ----- | ------- |
| 单条消息的长度 | 32,000 字符 | 智能体的消息会被截断，并以 `…[clamped]` 结尾。你的消息会被拒绝 |
| 智能体发给主智能体的消息 | 16 | 在你给主智能体发消息之前被拒绝 |
| 会话内所有智能体之间的消息 | 64 | 在你给主智能体发消息之前被拒绝 |

## 消息未送达时

在 `not delivered` 行上按 `Right` 查看原因。

| 原因 | 含义 | 该怎么做 |
| ------ | ------------- | ---------- |
| `target stopped by user` | 你停止了这个子智能体 | 给它或主智能体写消息；之后智能体可以再次给它发消息 |
| `budget root inbound`, `budget tree epoch` | 达到了某个[限制](#limits) | 给主智能体写消息 |
| `budget sender per turn`, `budget pair in flight` | 一个智能体在一个回合中发送了太多消息，或有太多消息在等待同一个接收者 | 无需操作；它会自行解除 |
| `target needs resume` | 接收者被关闭或重新打开，例如重启之后 | 让启动它的智能体带着这条消息恢复它。如果它是主智能体，给它写消息 |

`unconfirmed` 消息可能已送达，也可能尚未送达。在你要求智能体重新发送之前，先打开接收者的视图查看。

## 关闭智能体间消息

在 Grok Build 2.0 及更高版本中，智能体间消息默认开启。

| 关闭范围 | 操作方法 |
| --- | --- |
| 所有会话 | 在 `~/.grok/config.toml` 的 `[features]` 下设置 `active_agent_messages = false` |
| 单个会话 | 用 `grok --disallowed-tools send_subagent_message` 启动它 |

关闭智能体间消息后，智能体无法互相发消息，你也无法给子智能体写消息。对 `config.toml` 的更改从你的下一条提示词起生效。重新开启它需要重启 Grok。
