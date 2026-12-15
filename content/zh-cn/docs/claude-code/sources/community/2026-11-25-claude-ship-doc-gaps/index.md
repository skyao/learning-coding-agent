---
title: "Claude Ship：按代码托管划分的覆盖范围与免人工评审合并设置"
linkTitle: "Claude Ship 覆盖与合并设置"
date: 2026-11-25
originalTitle: "Claude Ship launches: where it works by code host, and the settings that let PRs merge without a human"
sourceUrl: "https://kortress.com/en/archive/claude-ship-code-hosts-human-review-gaps"
author: "고중범 (Ko Jung-beom)"
publisher: "Kortress"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全, 开放与价格]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去栏目日期行、目录、页尾同站推荐，一级标题降为普通文本，图表已下载到 images/。作者声明未在真实仓库启用 Claude Ship，覆盖范围与风险设置来自 2026-11-25 查阅的官方文档。原文存为 original.md。

**内容摘要**：Anthropic 于 2026 年 11 月 23 日发布 Claude Ship，包含已 GA 的 Code Review 和处于 beta 的 PR Steward、Claude Approvals，面向 Team 与 Enterprise 组织的 GitHub 仓库。文档梳理显示三个 agent 实际都只完整运行在 github.com，GitLab、Bitbucket、Azure DevOps 上的仓库只能用开发者本机的 /ship 命令。文档还列出若干可能让 PR 在无人工评审下合并的设置组合，并说明 Claude Approvals 政策与 GitHub 规则可能脱节。发布材料中 Anthropic 自报的指标是 6 月至 9 月合并 PR 数量翻倍以上、回滚 PR 比例下降超过 40%，另引用的 Qodo 2026 年 3 月评测中 Code Review 精确率 79%、召回率 52%、F1 62.7%；所有 agent 按 token 计入组织用量额度，无单次评审固定价格，Hacker News 帖在 11 月 25 日检查时有 88 分、33 条评论。

**保留理由**：把散落在四个组件官方文档中的代码托管支持条件、零人工评审合并的设置组合、计费条款与社区反应整理成对照表，这些边界和风险在发布公告里没有集中说明。

---
