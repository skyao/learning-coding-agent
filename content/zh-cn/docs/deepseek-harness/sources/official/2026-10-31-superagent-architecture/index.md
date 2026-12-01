---
title: "dsh-superagent 设计文档 007：架构"
linkTitle: "superagent 架构"
date: 2026-10-31
originalTitle: "007 Architecture"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/007-architecture.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [多智能体, Agent 循环, 协作流程, 扩展机制]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）中篇幅最长的一篇（约 7 万字符），讲 router-worker 架构。经 GitHub API 下载，原文存为 original.md；唯一的一级标题降为普通文本。待翻译。

**内容摘要**：文档 007 是实现的开发者指南，把领域模型到部署的概念映射到类、接口和文件。核心类包括 Runtime（组合根）、Engine、Policy、Store、Effects、Sources（`SourceKind` 与 `SourceRegistry`）、DshExecutor、MasterAssessor、Settings、Prompts、Sessions；状态存于单个 SQLite 文件 `orchestrator.sqlite`。DshExecutor 为每个 Ticket 提供一个 Session 和目录，`WorkerSlots` 限制并发；瞬时失败重试三次，失败轮次在 15、30、60 秒后收到继续消息。主 Session 使用 `dsh-superagent-router` 预设并有 14 个应用工具，每个 Executor 有 6 个应用工具，工作者不获得向人提问、改配置、调度其他 Session 等工具。MasterAssessor 让主 Session 评估主动候选，Policy 将评估结果转为引擎结论，非 auto 模式下只记录「会接受」。

**保留理由**：提供 router-worker 架构的实现细节，包括主 Session 与工作者的工具集、预设与等待限制、重试与并发控制、持久化表结构，同批其他资料没有这一层。
