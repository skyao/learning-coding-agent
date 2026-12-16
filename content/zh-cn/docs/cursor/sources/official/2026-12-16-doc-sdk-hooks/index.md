---
title: "Hooks（会话事件钩子）"
linkTitle: "Hooks"
date: 2026-12-16
originalTitle: "Hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, Agent 循环]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Hook 订阅选定的会话事件并在每个匹配事件记录后运行副作用，在服务进程内对 agent 的所有会话生效，不能改变轮次、提示词或回复；抛错的处理器会被记录并跳过。在 `bot/hooks/<name>.ts` 中以 `defineHook` 默认导出，`*.test.ts` 和 `*.spec.ts` 会被跳过，名称不能包含 `__`，空的 `events` 映射会警告并跳过。事件键可取 `message.received`、`turn.completed`、`turn.failed`、`summary`、`actions.requested`、`actions.completed`、`action.result`、`action.tool_retry` 或 `"*"`，其中 `turn.completed` 的数据包含 `usage` 的 `inputTokens`、`outputTokens` 等字段以及含 `totalUsd` 的 `cost`。同一会话的事件逐个派发，慢处理器只阻塞该会话后续事件而不阻塞模型；宿主重启不会把已记录事件重放给 hook。可用 `agent-sdk validate`、`agent-sdk info --json` 和 `agent-sdk run` 检查或查看 hook 日志。

**保留理由**：记录 hook 的订阅机制、可见事件与载荷字段、派发顺序、不阻塞模型的边界，以及校验和测试方式。
