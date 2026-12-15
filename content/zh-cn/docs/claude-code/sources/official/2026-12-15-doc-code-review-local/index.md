---
title: "文档：用 /code-review 本地评审"
linkTitle: "本地 /code-review"
date: 2026-12-15
originalTitle: "Review locally with /code-review"
sourceUrl: "https://code.claude.com/docs/en/code-review-local"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：/code-review 是 Claude Code 会话中的命令（/review 是其别名），用于评审分支变更、查找正确性 bug 并在对话中报告；任何计划均可使用，评审运行在用户自己的会话中，按该计划用量或 API 计费。无目标时它评审当前分支相对上游的提交及未提交更改，也可接受 PR 编号、分支名、路径或提交范围；支持 --fix（经权限模式应用修复）、--comment（在 GitHub PR 发内联评论，或经 glab CLI 在 GitLab MR 发单条评论）、--post、--max-findings（通过 ReportFindings 工具最多报告 32 条）及 --include-nits/--include-pre-existing 等参数。终端会话中评审作为后台子代理运行，拥有独立上下文窗口；它遵循 CLAUDE.md、origin 默认分支的根 REVIEW.md（需 v2.1.333 或更高），在传入提交范围或省略目标时还遵循多数子目录的 REVIEW.md（需 v2.1.334 或更高）。发现分 Important、Pre-existing、Nit 三级；在 Claude Opus 5.5 和低于 max effort 的 Fable 模型上默认隐藏 pre-existing 与 nit，可用 --include-nits --include-pre-existing 显示，从 v2.1.347 起 claude -p 与 Agent SDK 也适用该默认，而安全问题和 REVIEW.md 违规即使属于 nit 或 pre-existing 仍会显示。可传 low 到 max 的 effort 级别权衡覆盖率与置信度，未指定时复用上次从 low 到 max 输入的级别（非交互 -p 中的级别不更新记忆，ultra 既不使用也不更新）；ultra 参数会升级到云端 ultrareview，而 /code-review 在 v2.1.147 之前名为 /simplify 且默认应用修复。

**保留理由**：列出 /code-review 的目标选择、参数、报告方式、effort 级别、REVIEW.md 支持版本和 ultrareview 升级等操作细节。
