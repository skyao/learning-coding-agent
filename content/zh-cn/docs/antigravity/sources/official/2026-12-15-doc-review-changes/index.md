---
title: "审查并提交更改"
linkTitle: "审查更改"
date: 2026-12-15
originalTitle: "Review changes"
sourceUrl: "https://antigravity.google/docs/review-changes/"
altUrls: ["https://antigravity.google/docs/review-changes.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：页面说明如何在 Antigravity App、Antigravity CLI 和 Web 中检查 agent 的改动并回传反馈，Remote Agents 连接 GitHub 仓库时也支持 Git 源控制。Antigravity App 的 Review 面板作为侧边标签打开，可按 Uncommitted（默认）、Branch 或 Agent Edits 比较更改，支持逐行添加 inline 评论或 Quote 行范围，评论随下一条消息发给 agent（附带文件和行号）。可在 Uncommitted 视图中暂存、取消暂存和丢弃文件，并直接在面板提交、Amend 或 Push；丢弃未暂存更改立即生效且会删除未跟踪文件。CLI 中 /diff 打开全屏 diff 查看器，可在 All Changes、Per Turn、Commit Tree 视图间切换，按 C 评论，退出时在 Unsent Comments 屏决定是否发送。

**保留理由**：给出 App 端 Review 面板的比较范围、提交与 force push 安全边界（Amend 后需自行 force push），以及 CLI /diff 的视图切换与评论流程，是唯一描述 diff 审查与 Git 提交流程的资料。
