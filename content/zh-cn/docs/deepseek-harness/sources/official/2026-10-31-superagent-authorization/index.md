---
title: "dsh-superagent 设计文档 002：授权"
linkTitle: "superagent 授权"
date: 2026-10-31
originalTitle: "002 Authorization"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [安全, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 002 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：002 Authorization 说明谁能启动工作、工作范围多大：Trigger 走两条路径，Eval（经 gate 判定）或 Subscription 扇出（只作上下文，不授予新权限）。Strength 分 explicit、inferred、not admitted；每个 Source 的 Policy 带一张 admission table，按接收范围和三种单元格（名单内未 @、名单外 @、名单外未 @）决定为 explicit、inferred 或 ignore。accept mode 有 `off`、`observe`（默认）、`auto` 三档，Policy version 变化会丢弃运行中的 Eval 并向受影响的 Ticket 发 policy-changed Input。Mandate 只有 accept、人的 stop、再验证失败三种变更方式；Eval 超时重试两次，第三次超时记为 `unavailable`。

**保留理由**：提供 007 中未展开的授权与准入规则（admission table、accept mode、Mandate 再验证、跟进消息归属与交还）。这是 000 理念里"何时行动"的具体机制。
