---
title: "dsh-superagent 设计文档 000：理念"
linkTitle: "superagent 理念"
date: 2026-10-31
originalTitle: "000 Philosophy"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [多智能体, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第一篇。经 GitHub API 下载，原文存为 original.md；唯一的一级标题降为普通文本。待翻译。

**内容摘要**：文档 000 提出核心原则：占用尽可能少的人的注意力，提供尽可能多的价值，项目每个部分都按其消耗的注意力来评判。对 agent 的要求：只在被请求或有成文规则允许时行动，主动工作的规则先从只记录「本会通过什么」的模式开始；只在人必须行动或可用到结果时发言；一次只问一个具体问题；按影响而非工作量决定停止点；如实汇报，草稿标明未完成。对设计的要求：概念少（如 Source 及 GitHub、飞书实现）、设置少、面板只显示需要人处理的内容、文档按编号顺序阅读。责任部分要求运营者从短的允许名单起步、为减少噪音收紧提示词、不用它制造 PR 或消息的数量，并对 agent 以团队账号发出的内容负责。

**保留理由**：这是 dsh-superagent 设计取舍的官方一手原则说明，给出「何时行动、何时说话、何时停下」的规则及运营者责任，架构文档只写实现，不含这些原则。
