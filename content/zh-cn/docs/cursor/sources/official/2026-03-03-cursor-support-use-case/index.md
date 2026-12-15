---
title: "Cursor 技术支持团队如何使用 Cursor"
linkTitle: "技术支持团队的 Cursor 用法"
date: 2026-03-03
originalTitle: "How technical support at Cursor uses Cursor"
sourceUrl: "https://cursor.com/blog/cursor-support"
author: "Kody Fisher & Zach Hudson"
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

**内容摘要**：文中介绍 Cursor 技术支持团队的调查流程：在 Ask Mode 中从症状回溯产品行为，借助本地全代码库索引与 multi-root workspace 在同一会话中检索产品代码、文档和内部工具。通过 MCP 接入客户数据库、事件日志、Slack、工单平台、内部文档和账户管理服务，并用 Datadog MCP 拉取日志追踪、Notion MCP 对照 runbook、Linear MCP 生成升级工单。团队把常用步骤写成 slash commands（如 Create Support Ticket、Draft Customer Reply、Search for Known Issues、Search Logs）和带输入、输出格式与 guardrails 的 Skills/Rules，并用 LogInvestigator、KnownIssueMiner、TicketWriter、CustomerReplyDrafter 四个窄范围子 agent 并行调查后合并结果。文中称超过 75% 的 Cursor 支持交互通过 Cursor 完成，支持工程师吞吐提升 5–10x。

**保留理由**：提供内部支持工作流的一手细节：多仓库检索、多种 MCP 集成、命令/规则/skill 模板和子 agent 编排配置。

---
