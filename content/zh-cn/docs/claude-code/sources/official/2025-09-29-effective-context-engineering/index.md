---
title: "为 AI agent 做有效的上下文工程"
linkTitle: "有效的上下文工程"
date: 2025-09-29
originalTitle: "Effective context engineering for AI agents"
sourceUrl: "https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents"
author: "Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy Hadfield"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [上下文工程, Agent 循环, 多智能体]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：文章把上下文工程定义为在有限的上下文窗口中筛选放入哪些 token，是提示工程的延伸；context rot 说明上下文越长模型的注意力越被稀释，因此应找出最小的高信号 token 集合。系统提示应处在合适的抽象高度，工具集应避免臃肿和功能重叠，示例应精选而不是堆砌边缘情况。检索方面，趋势是从预先的嵌入检索转向「即时」加载：agent 保存文件路径等轻量标识，运行时用工具读取；Claude Code 采用混合方式，CLAUDE.md 预先载入，glob 和 grep 按需探索。长时程任务有三种手段：compaction（让模型总结并保留架构决策与未解 bug）、结构化笔记（如 NOTES.md、to-do 列表，Claude 玩 Pokémon 的计数）、子 agent 架构（子 agent 用干净上下文做深入工作，只返回摘要）。

**保留理由**：系统阐述 Claude Code 上下文管理的原理：compaction、tool result clearing、CLAUDE.md 预载加 glob/grep 即时检索、子 agent 隔离上下文，以及三种手段各自适用的场景。
