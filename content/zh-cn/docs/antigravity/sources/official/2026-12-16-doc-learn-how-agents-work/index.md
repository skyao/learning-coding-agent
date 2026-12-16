---
title: "AI agent 如何工作"
linkTitle: "AI agent 如何工作"
date: 2026-12-16
originalTitle: "How AI agents work"
sourceUrl: "https://antigravity.google/docs/learn/how-agents-work/"
altUrls: ["https://antigravity.google/docs/learn/how-agents-work.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：AI agent 把推理模型与工具结合，能读文件、改代码、运行终端命令和检查实时浏览器，从而观察真实反馈并反复迭代直到任务通过。文档给出五步 agent 循环：检查上下文、规划下一步、调用工具、读取结果、迭代或结束，并用一个跨夏令时与闰年边界的计费日期 bug 示例说明。除了内建工具，agent 通过 MCP 连接外部工具（全局配置 `~/.gemini/config/mcp_config.json`、项目配置 `.agents/mcp_config.json`），可从 Marketplace 安装插件包，还可在 `.agents/hooks.json` 或 `~/.gemini/config/hooks.json` 配置 PreToolUse 与 PostToolUse 钩子。文档用表格比较 Single agent、Orchestrator、Subagents、Swarm（`/swarm`）、Dynamic workflows（`/run-workflow`）、Boost（`/boost`）和 Teamwork（`/teamwork`）七种模式的工作原理、适用场景、可用界面与所需套餐，并说明并行 worker 各自使用全新上下文窗口、空闲 swarm worker 不消耗 token。

**保留理由**：用一张表把七种 agent 模式（从单 agent 到 Orchestrator、Subagents、Swarm、Dynamic workflows、Boost、Teamwork）的机制、适用场景、支持界面和套餐并列对比，是其他单篇机制文档没有的总览。
