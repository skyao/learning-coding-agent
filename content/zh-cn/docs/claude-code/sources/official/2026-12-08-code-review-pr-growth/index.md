---
title: "PR 每 45 天翻倍，代码评审如何跟上"
linkTitle: "代码评审如何跟上"
date: 2026-12-08
originalTitle: "Our PRs doubled every 45 days. Here's how code review kept up."
sourceUrl: "https://claude.dev/blog/our-prs-doubled-every-45-days/"
author: "Mohamed Hegazy"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本。原文的图表在 `.md` 版里以斜体「*Figure: …*」文字说明代替图片，照录，未另存图。原文存为 original.md。

**内容摘要**：文章讲 Anthropic 如何让 PR 审批跟上增速：Claude Code 与 Claude 应用的 PR 大约每 45 天翻一倍，每周合并量从 2026 年 6 月 1 日当周的 3,099 涨到 11 月 9 日当周的 38,876。团队用过去 12 个月的线上事故、公开 issue、全部回滚与补丁修复等结果数据建 eval，Code Review 到 9 月底能抓住其中近 80% 的真实事故。Beta 中的 Claude Approvals 按细粒度分类器决定需要几人批准，只在 PR 的意图或形态变化足够大时要求重新批准；PR Steward（beta）负责把已批准的 PR 处理到可合并状态。到 11 月初，96% 的改动以一人或更少的人类批准落地，约三分之一在策略允许时零人工评审；6 月至 10 月，每千次合并的回滚从 4.9 降到 1.6，同期落地改动量增至七倍以上。

**保留理由**：给出一手运营数据——按结果而非评审意见建 eval、分类器上线前后的回滚率与人工介入比例、API 可用性与端到端时延，这些在产品文档和更新日志里没有，可与已收的 `/eval-builder` 文档对照。
