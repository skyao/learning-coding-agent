---
title: "GitHub Agents"
linkTitle: "GitHub Agents"
date: 2026-12-16
originalTitle: "GitHub agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/github"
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

**内容摘要**：GitHub agent 由仓库事件唤醒，读取最新 PR 与 CI 状态后可写回评审、评论、检查或推送，同一 PR 的每次唤醒继续同一个会话。连接 GitHub 后，`cursorAccount` 复用该连接处理事件和 API 调用，无需公网 webhook URL、GitHub App 或个人访问令牌。可声明 `onPullRequest`、`onComment`、`onIssue`、`onCheckSuite`、`onCheckRun`、`onWorkflowRun`、`onStatus` 和 `onEvent` 等钩子，钩子返回 `{ auth }`、`{ task }` 或 `null`，还可在确定性代码中用 `ctx.github.getOctokit()`、`ctx.thread.post()` 等调用 GitHub。文档给出 PR 评审、回复提及、CI 失败打标签、观看仓库配置，以及按 PR 合并短时间事件的示例（示例用 3 秒防抖）；可用 `agent-sdk github replay` 回放事件，并支持 GitHub Enterprise Server 与自建 webhook，托管主机上签名错误的投递会返回 `401`。

**保留理由**：记录了 GitHub 事件唤醒与会话延续机制、各类钩子返回值、确定性代码调用方式、事件批量处理及回放和自建 webhook 配置。
