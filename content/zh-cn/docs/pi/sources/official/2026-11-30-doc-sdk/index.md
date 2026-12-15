---
title: "Pi 文档：SDK"
linkTitle: "SDK"
date: 2026-11-30
originalTitle: "SDK"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md"
altUrls: ["https://docs.pi.dev/latest/sdk"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [pi]
updatedAt: "提交 7df308e0b2（2026-12-13）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 7df308e0b2）：`AgentSessionRuntime` 说明补充被替换的模型运行时会被释放，工厂必须每次返回新的或同一个运行时、不能返回之前的实例；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/sdk.md；文档站 docs.pi.dev/latest/sdk 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：`@earendil-works/pi-coding-agent` 可把 Pi 嵌入 Node.js 或 Bun 进程，用 `createAgentSession()` 创建 `AgentSession`，`session.prompt()` 在运行结束（含自动重试）后返回。会话默认持久化，`SessionManager` 持有条目树并追踪活动叶子，可用 `SessionManager.inMemory()` 避免写文件；`AgentSessionRuntime` 提供 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。会话流式时发送提示必须指明是 steer 还是 follow-up，否则 `prompt()` 会被拒绝；事件可通过 `session.subscribe()` 订阅，`agent_end` 之后仍可能有后续工作，需要用 `agent_settled` 判断 Pi 不再自动继续。可通过 `modelRuntime`、`settingsManager`、`sessionManager`、`resourceLoader`、`tools` 等配置会话；CLI 内置的 `codemode`、`tool_search` 和 MCP 扩展在 SDK 会话中需手动加入，文档并列出 14 个示例。新版补充 `AgentSessionRuntime` 替换会话时会释放被替换的模型运行时，因此模型运行时工厂必须每次返回新的或同一个实例。

**保留理由**：与 RPC 文档对照，给出 Pi 进程内嵌入的 API 形态和会话/事件语义，说明 SDK 与 CLI 默认行为的差别。
