---
title: "文档：并行运行 agents"
linkTitle: "并行运行 agents"
date: 2026-12-15
originalTitle: "Run agents in parallel"
sourceUrl: "https://code.claude.com/docs/en/agents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 产品形态]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 提供五种同时处理多个任务的方式：subagents、agent view、agent teams、dynamic workflows 和 projects，它们在用户参与程度以及工作在本地还是云端运行上不同。Subagents 在单个会话内委派侧任务并在自己的上下文完成后返回摘要；agent view 用 claude agents 打开一个屏幕分派和监控后台会话，属于研究预览；agent teams 由 lead 管理共享任务列表和会话间消息，处于实验阶段且默认禁用。Projects 是 claude.ai/code 或桌面 app 中的持续对话，Claude 在其中启动称为 threads 的并行会话，在 Pro、Max、Ultra、Team 和 Enterprise 计划上处于公开测试；dynamic workflows 用脚本运行许多 subagents 并交叉核对结果。Worktrees、cross-session messaging 和 /batch 是支持这些方式的辅助工具，其中 /batch 会把一个大改动拆给 5 到 30 个 worktree 隔离的 subagents。

**保留理由**：对比 Claude Code 五种并行工作方式的能力与适用场景、协调者和文件隔离方式，并说明如何查看运行中的工作及相关辅助工具。
