---
title: "文档：Claude Approvals"
linkTitle: "Claude Approvals"
date: 2026-12-15
originalTitle: "Claude Approvals"
sourceUrl: "https://code.claude.com/docs/en/approvals"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Approvals 是 GitHub pull request 上的检查，报告仍需谁批准，依据仓库中 .claude/approvals.yml 策略文件设定路径变更需几人批准以及 Claude 可在何处批准。检查名为 Claude Approvals，标题会说明缺少什么如 Waiting on human review from any person (1/2)，以 (observe mode) 开头表示策略未强制执行；Claude 还会发带原因的评论，并在策略允许时由 claude[bot] 或 claude-approvals[bot] 提交批准评审。规则可依据路径、PR 事实（变更行数、作者、目标分支等）或 classifier 的答案写条件，条件无法读取 CI 结果；示例策略要求所有变更需 2 人、Claude 仅评论（claude: comments），并用 advisory 保留自动 Code Review。Approvals 是 Claude Ship 的一部分，在 Team 和 Enterprise 计划上以 public beta 提供，可用于 github.com 含 GitHub Enterprise Cloud；启用 Zero Data Retention、HIPAA 配置或 CMEK 时不可用，使用 FERPA 或 Access Transparency 设置时无法启动。要让检查阻止合并需在 GitHub 将其设为必需检查并强制执行策略；seats 为 1 时作者可独自满足，seats 为 0 时无需人工评审即可合并；默认策略文件在目录中会使自动 Code Review 停止，除非规则中列出 claude/code_review classifier。

**保留理由**：解释 Approvals 的策略文件、检查标题与评论、兼容性限制、免人工评审条件及与 Code Review 的配合方式。
