---
title: "dsh-superagent 设计文档 004：提示词"
linkTitle: "superagent 提示词"
date: 2026-10-31
originalTitle: "004 Prompts"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/004-prompts.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 上下文工程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 004 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：004 Prompts 说明智能体读什么、团队可改什么、何时生效。团队可编辑三个 team section（Communication、Ticket scope、Delivery requirements）、team skills，并可覆盖每个内置 system-prompt 部件（如 `runtime/orchestrator`、`skill/github`）；工具描述、通知和卡片留在代码里，不可改。system prompt 按固定顺序拼装，优先级从强到弱为：工具与宿主强制的事实、内置与生成段、匹配规则的流程要求、team section 与 skill、外部文本。内置文本的原则包括主 Session 只路由不等待、仅在有人需要行动时发消息（聊天默认一句，上限 100 词）、通过 `human_action` 提问；每次保存生成不可变版本，Session 每次模型请求读取最新版本。

**保留理由**：提供 007 没有的 prompt 分层与覆盖机制、各部件 key 与优先级，以及内置 prompt 对 000 理念的具体落实。
