---
title: "SDK Workflows：用 Python 编排多 agent 流程"
linkTitle: "SDK Workflows"
date: 2026-12-15
originalTitle: "Workflows"
sourceUrl: "https://antigravity.google/docs/sdk/workflows/"
altUrls: ["https://antigravity.google/docs/sdk/workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`google.antigravity.beta.workflows` 允许在 Python 中直接表达多 agent 扇出、分阶段管道、程序化工具调用和多轮专家对话，通过 `await agent.beta.run_workflow(...)` 执行，与开放式子 agent 委派不同。该 API 位于 preview 的 `google.antigravity.beta` 命名空间，可能在稳定前随小版本变化；工作流可写成 `@workflows.define` 装饰的零参数函数或独立 `.py` 脚本，支持 `phase`、`log`、`agent`、`call_tool`、`parallel`、`pipeline`、`args` 和 `ToolError` 等原语。`agent` 支持单轮调用和可多次调用的多轮 `WorkflowAgent`，每轮都要求提供 schema，并可用 `type_name` 指向预定义 `SubagentConfig`；工作区模式有 `inherit`、`branch`、`share` 三种。编译后的工作流在隔离子进程中运行，宿主全局变量与闭包不可用，输入须经 `args` 传入；AST 校验禁止函数参数、空函数体、顶层 `return`、`yield` 和 `print()`；`call_tool` 仅支持一组固定内置工具（文件工具需绝对路径），自定义 Python 工具、MCP 工具和 `run_command` 不能通过它调用。

**保留理由**：给出 SDK 中确定性多 agent 编排的 Python 原语、AST 约束、工作区隔离模型和 `call_tool` 边界，是分析 SDK 侧多智能体流程设计的一手细节。
