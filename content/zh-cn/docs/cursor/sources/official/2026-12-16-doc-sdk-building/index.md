---
title: "用编程智能体构建 Agent SDK 项目"
linkTitle: "用编码智能体构建"
date: 2026-12-16
originalTitle: "Build with a coding agent"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/building-with-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：检出目录中的编程智能体可按 `agent-sdk-create-agent` skill 从目标创建 Agent SDK 项目，它会询问未定的决策、展示文件计划并搭建带 smoke eval 的首个版本。为现有项目添加能力时，可指向对应 skill，如 `agent-sdk-setup-slack`、`agent-sdk-mcp-auth` 或 `agent-sdk-github`。文档建议先让智能体直接调用工具并修复返回错误证据的工具，再调整提示，并用 `agent-sdk validate`、`agent-sdk tool call`、`agent-sdk run`、`agent-sdk session get` 和 `agent-sdk eval --tag smoke` 验证。结束前还需运行项目的 TypeScript 检查，只有 `run` 和 `eval` 需要 Grok Build 凭据；smoke turn 通过后可查阅 Hillclimbing 继续改进。

**保留理由**：记录了用编程智能体脚手架、扩展和验证 Agent SDK 项目的流程、对应 skill 名称及 CLI 验证命令。

---

用编程智能体构建

检出目录中的编程智能体可以创建 Agent SDK 项目、调用其工具、运行一次真实回合（turn），并从 CLI 检查结果。你批准计划和任何副作用。

要让运行中的智能体修改自己的源代码，见[自我改进扩展（self-improvement extension）](https://docs.grok.com/build/agents-window/agent-sdk/guides/improve)。

## 从目标创建智能体

告诉编程智能体这个智能体的用途以及用户在哪里接触它，并让它遵循 `agent-sdk-create-agent` skill。它会询问你尚未做出的决定，展示文件计划，并搭建一个带 smoke eval 的小型首个版本。

## 添加一项能力

对于现有项目，说明要实现的结果，并让编程智能体使用匹配的 skill，例如 `agent-sdk-setup-slack`、`agent-sdk-mcp-auth` 或 `agent-sdk-github`。例如：

> 给这个智能体添加 Slack 提及（mention）和私信（DM）。遵循 agent-sdk-setup-slack skill，把回复保留在来源线程中，并验证一次本地提及。

> 用主机 OAuth 连接私有的 inventory MCP 服务器。把它的写入工具放在一个范围很窄的 server-tool 包装器后面。

> 添加一个 GitHub ready-for-review 触发器，并在发布任何线上内容前重放 PR 42。

## 在调整提示之前验证工具

让编程智能体直接调用工具，在它改动指令之前修复任何返回错误证据的工具。然后它运行一次真实回合，读取 `run` 打印的 trace，并运行 smoke eval：

```bash
agent-sdk validate --dir .
agent-sdk info --dir . --json
agent-sdk tool call inspect_pr --dir . --input '{"prUrl":"https://github.com/acme/checkout/pull/42"}'
agent-sdk run --dir . --message "Is https://github.com/acme/checkout/pull/42 ready to approve?"
agent-sdk session get --file <trace-path-printed-by-run>
agent-sdk eval --dir . --tag smoke
```

最后运行项目的 TypeScript 检查，因为回合通过并不能证明项目类型检查通过。只有 `run` 和 `eval` 需要 Grok Build 凭据，[环境变量](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli#environment-variables)列出了提供凭据的方式。

## 改进工作中的智能体

一旦 smoke 回合通过，按照 [Hillclimbing](https://docs.grok.com/build/agents-window/agent-sdk/hillclimbing) 针对固定输入改进智能体。
