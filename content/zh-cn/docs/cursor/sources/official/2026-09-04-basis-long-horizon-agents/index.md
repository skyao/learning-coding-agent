---
title: "Basis 如何用 Cursor 构建长时程会计智能体"
linkTitle: "Basis 长时程 Agent"
date: 2026-09-04
originalTitle: "How Basis builds long-horizon accounting agents with Cursor"
sourceUrl: "https://cursor.com/blog/basis"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，抽取正文 prose 区域，删去导航、日期与阅读时长行、目录、Contact sales 按钮和侧栏客户数据卡片等网页元素；原文存为 original.md。

**内容摘要**：Basis 为会计师构建 AI 智能体，在后台自主完成月结、企业与合伙企业报税、审计计划和现场工作等长时程高风险任务。Basis 从第一天起基于 Cursor 构建，把智能体读取的上下文（prompts、skills、instructions、tool descriptions）像代码一样对待，并在 Cursor 中阅读和修改。Basis 采用 behavior spec：一种定义特定情境下期望行为的 Markdown 文件，不是 prompt 也不展示给智能体；judge 接收 spec、可观测轨迹和证据（工具调用、产物、检索来源、决策记录），返回 true、false 或 NA。团队在 Cursor 中修订 spec 与运行时上下文，该 behavior-spec 方法与 Braintrust 作为开放标准发布。生产数据方面，Basis 智能体单个交付物可工作 5 小时以上，一份 Form 1065 合伙企业申报表人工约需 30 到 40 小时，智能体约 6 到 7 小时完成；Basis 称其受到前 25 大会计事务所中 40% 的信任。

**保留理由**：提供把上下文当作生产输入、用 behavior spec 与 judge 评估长时程智能体的具体开放标准和开发闭环，以及会计场景的生产数据，是现有资料里没有的长时程 Agent 评测实践。
