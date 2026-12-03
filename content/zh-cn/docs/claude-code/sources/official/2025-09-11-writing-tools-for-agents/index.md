---
title: "为 agent 写有效的工具，并与 agent 一起写"
linkTitle: "为 agent 写好工具"
date: 2025-09-11
originalTitle: "Writing effective tools for agents — with agents"
sourceUrl: "https://www.anthropic.com/engineering/writing-tools-for-agents"
author: "Ken A"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 扩展机制, 上下文工程]
products: [claude-code]
updatedAt: "2026-11-29"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：工具是确定性系统与非确定性 agent 之间的契约，应按 agent 的特点而不是传统 API 的写法设计。流程是：先做原型并用本地 MCP server 或 Desktop extension 接入 Claude Code（claude mcp add），再基于真实场景生成评估任务和可验证答案，用简单的 while 循环程序化运行，收集准确率、工具调用次数、token 消耗和错误，最后把评估转录交给 Claude Code 来重构工具。原则有五条：选择少量针对高影响工作流的工具（如 search_contacts 而不是 list_contacts）、用命名空间区分工具、返回高信号的上下文、控制响应的 token 用量（Claude Code 默认把工具响应限制在 25,000 token；示例中 detailed 响应 206 token、concise 72 token）、对工具描述做提示工程。Claude Sonnet 3.5 在 SWE-bench Verified 上的成绩因工具描述的精细调整而提升。

**保留理由**：补充 Claude Code 工具集设计的原则（合并工具、命名空间、响应截断与错误信息引导、25,000 token 上限）及评估驱动的工具优化方法，涉及 MCP 工具设计。
