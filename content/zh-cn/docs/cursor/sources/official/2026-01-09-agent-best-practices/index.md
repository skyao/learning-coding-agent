---
title: "使用编码 Agent 的最佳实践"
linkTitle: "Agent 最佳实践"
date: 2026-01-09
originalTitle: "Best practices for coding with agents"
sourceUrl: "https://cursor.com/blog/agent-best-practices"
author: "Lee Robinson"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 上下文工程, 扩展机制, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 的 Lee Robinson 总结使用 Cursor agent 的最佳实践：agent harness 由指令、工具和模型三部分组成，并强调先规划再编码，使用 Plan Mode 研究代码库、提出澄清问题并生成可编辑的 Markdown 计划。上下文管理方面建议让 agent 自行搜索、区分何时继续或新建对话，并用 @Chats 引用过去的内容；扩展机制包括 `.cursor/rules/` 中的 Rules 和按需加载的 Skills，文中还给出用 stop hook 让 agent 持续迭代直到完成的示例。工作流部分涵盖测试驱动开发、代码库理解、Git 命令、代码审查、用 git worktrees 并行运行多 agent 与多模型对比、委派给云端 agent，以及用 Debug Mode 处理疑难 bug。文中提到 Agent Skills 目前仅在 nightly 发布通道提供。

**保留理由**：系统整理了 Cursor Agent 的规划、上下文管理、Rules 与 Skills、并行和云端工作流等实践细节与配置示例。

---
