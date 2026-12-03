---
title: "用 Claude Agent SDK 构建智能体"
linkTitle: "用 Agent SDK 构建智能体"
date: 2025-09-29
originalTitle: "Building agents with the Claude Agent SDK"
sourceUrl: "https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk"
altUrls: ["https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk"]
author: "Thariq Shihipar"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 扩展机制, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。工程博客原地址现重定向到 claude.com 文章页，按同一篇处理。原文存为 original.md。待翻译。

**内容摘要**：文章宣布将 Claude Code SDK 更名为 Claude Agent SDK，称 Claude Code 已驱动 Anthropic 几乎所有主要的 agent 循环。核心设计原则是给智能体一台计算机，让它像程序员一样使用终端、文件和 bash。文章按 gather context、take action、verify work 的反馈循环组织：上下文方面讲 agentic search 与文件系统、语义搜索（建议先用前者）、默认支持的 subagent（用于并行与隔离上下文）、接近上下文上限时自动压缩；行动方面讲工具、bash、代码生成、MCP；验证方面讲规则（如 lint）、截图视觉反馈和 LLM 作为评判者（不够稳健且延迟高）。最后给出测试与改进智能体的检查问题。

**保留理由**：系统阐述 Claude Code 的 agent harness 抽象出的各个组件（上下文获取、subagent、压缩、工具、验证循环）及其取舍，是研究 agent 循环与上下文管理的一手官方材料。
