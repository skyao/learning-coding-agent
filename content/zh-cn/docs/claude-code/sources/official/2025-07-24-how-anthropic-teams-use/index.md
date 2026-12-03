---
title: "Anthropic 各团队如何使用 Claude Code"
linkTitle: "Anthropic 团队的用法"
date: 2025-07-24
originalTitle: "How Anthropic teams use Claude Code"
sourceUrl: "https://claude.com/resources/articles/how-anthropic-teams-use-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [协作流程, 上下文工程, 多智能体, 产品形态]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：Anthropic 访谈内部员工，按代码库理解、测试与代码评审、调试、原型与功能开发、文档与知识管理、自动化六类场景整理 Claude Code 的用法。例如数据科学家让 Claude 读取代码库的 CLAUDE.md 文件来理解数据管道依赖；Security Engineering 团队事故中提供堆栈跟踪，原本 10-15 分钟的人工排查提速到 3 倍；Inference 团队研究时间从一小时降到 10-20 分钟，减少 80%。Product Design 团队用 Figma 设计文件配合自主循环，Growth Marketing 团队用两个专门的 sub-agent 在几分钟内生成数百条广告；Legal 团队做出了电话树原型。文章总结，最成功的团队把 Claude Code 当作思考伙伴而非代码生成器。

**保留理由**：提供官方给出的内部真实用例与量化收益（含非技术岗位的使用），涉及 CLAUDE.md、MCP、GitHub Actions、sub-agent 等机制在实际工作流中的用法。
