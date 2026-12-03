---
title: "如何以及何时在 Claude Code 中使用 subagent"
linkTitle: "何时使用 subagent"
date: 2026-04-07
originalTitle: "How and when to use subagents in Claude Code"
sourceUrl: "https://claude.com/resources/articles/subagents-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, 上下文工程, 扩展机制]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：subagent 是拥有独立上下文窗口的 Claude 实例，接收任务、完成后只向主对话返回结果，每个 subagent 从干净的上下文启动，可并行运行并可有不同权限（如研究用只读、实现用完整编辑）。内置类型有 general-purpose、Plan 和 Explore。适用场景为调研密集型任务、互相独立的并行任务、需要全新视角的评审、提交前验证、分阶段流水线；探索十个以上文件或三项以上独立工作时建议用。调用方式依次为对话中直接要求、放在 .claude/agents/ 或 ~/.claude/agents/ 的 markdown 自定义 subagent、CLAUDE.md 指令、skills 和 hooks（例如 Stop hook 返回 decision: block 阻止 Claude 结束回合）。不适合的情形包括顺序依赖任务、编辑同一文件、小任务、专门 agent 过多，以及需要相互通信时（应改用 agent teams）。

**保留理由**：给出 subagent 的隔离上下文机制、内置类型、自定义文件位置和与 CLAUDE.md、skills、hooks 的分工，以及适用与不适用的判据，是研究多智能体与扩展机制的具体资料。
