---
title: "Claude Code 测试订阅 MCP 事件"
linkTitle: "MCP 事件订阅"
date: 2026-12-15
originalTitle: "MCP events are now in beta in Claude Code"
sourceUrl: "https://claude.com/changelog/mcp-event-subscriptions-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾「Earlier updates」列表。原文存为 original.md。

**内容摘要**：Claude Code 现在可以订阅提供事件的 Model Context Protocol（MCP）服务器，事件到达时（例如构建完成）Claude 可以据此行动。该功能是面向 Pro、Max、Ultra 计划的按需开启 beta，需在本地终端运行 Claude Code v2.1.345 或更高版本并设置环境变量 `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`。

**保留理由**：记录 MCP 从请求—响应之外扩展出事件订阅机制，以及试验开关、版本与计划要求。

---

Claude Code 现在可以订阅提供事件的模型上下文协议（Model Context Protocol，MCP）服务器发出的事件。当事件到达时（例如构建完成），Claude 可以据此采取行动。

这是面向 Pro、Max 和 Ultra 计划的按需开启 beta。要试用，请在本地终端中运行 Claude Code v2.1.345 或更高版本，并设置环境变量 `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`。

我们会根据你的反馈调整该 beta 功能，它可能发生变化。如果出现问题或可以用得更好，请[在 GitHub 上提交 issue](https://github.com/anthropics/claude-code/issues)。
