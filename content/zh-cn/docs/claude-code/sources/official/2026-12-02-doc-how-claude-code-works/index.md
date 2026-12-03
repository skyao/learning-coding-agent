---
title: "Claude Code 如何工作"
linkTitle: "工作原理"
date: 2026-12-02
originalTitle: "How Claude Code works"
sourceUrl: "https://code.claude.com/docs/en/how-claude-code-works"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 运行环境, 上下文工程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 的 agentic loop 分三个阶段：收集上下文、采取行动、验证结果，由推理的模型和执行的工具驱动，Claude Code 是提供工具并管理上下文的外层 harness。内置工具分文件操作、搜索、执行、Web 和代码智能五类。执行环境有本地、云端（Anthropic 托管 VM 或自托管）和 Remote Control 三种；接口包括终端、桌面应用、IDE 扩展、claude.ai/code 和 CI/CD。会话以 JSONL 存在 ~/.claude/projects/，支持 resume 和 fork；MEMORY.md 前 200 行或 25KB 在会话启动时加载。上下文接近自动压缩窗口时压缩，可用 CLAUDE.md 或 /compact 指定保留内容，反复撑满时停止自动压缩；skills 按需加载，subagent 用独立窗口只回传摘要。安全机制是检查点和四种权限模式（Auto、Manual、Accept edits、Plan）。

**保留理由**：概述 Claude Code 的 agent 循环、工具分类、执行环境、会话与上下文管理和权限模式，是理解整体架构的入口资料。
