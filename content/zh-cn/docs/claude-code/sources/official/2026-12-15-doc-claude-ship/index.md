---
title: "文档：Claude Ship"
linkTitle: "Claude Ship"
date: 2026-12-15
originalTitle: "Claude Ship"
sourceUrl: "https://code.claude.com/docs/en/claude-ship"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 协作流程, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Ship 是一组帮助团队把 GitHub pull request 准备到可合并的 agent，包含查找逻辑错误、安全漏洞等问题的 Code Review，处理评审反馈和失败检查的 PR Steward，以及按自写审批策略检查的 Claude Approvals。三者可一起带 PR 走完评审、修复和审批决策，但最终什么能合并仍由团队设置和 GitHub 分支规则决定；Claude Ship 面向 Team 和 Enterprise 计划，需 Owner 在 Organization settings > Claude Ship 中按 Code Review、PR Steward、Claude Approvals 顺序逐个 agent、逐个仓库启用（PR Steward 起始设为 Manual (@claude steward)，Approvals 从 observe 模式开始且该模式计费）。Code Review 已 generally available，PR Steward 与 Claude Approvals 为 public beta；启用 Zero Data Retention、HIPAA 配置或 CMEK 的组织不可用。每个 agent 按 token 用量通过组织 usage credits 单独计费，Approvals 为其 classifier 运行和策略要求的 Code Review 计费；符合条件的 Enterprise 组织可申领促销 Claude Ship credits，关闭 usage credits 不会停止已启用 agent 的运行和计费，需按 Approvals、PR Steward、Code Review 的顺序关闭它们（之后 /ship 和 /steward 仍在）。Code Review 的设置已移至 Organization settings > Claude Ship；默认分支上存在 .claude/approvals.yml 后，自动评审通常会在 PR 上停止，除非匹配规则列出 claude/code_review classifier（强制执行和 observe 模式均如此）。

**保留理由**：汇总 Claude Ship 三个 agent 的分工、启用与关闭顺序、计划和合规限制、计费方式及与 /ship、/steward 的关系。
