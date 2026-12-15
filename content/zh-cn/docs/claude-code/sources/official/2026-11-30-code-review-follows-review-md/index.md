---
title: "代码评审遵循 REVIEW.md"
linkTitle: "评审遵循 REVIEW.md"
date: 2026-11-30
originalTitle: "Local code reviews in Claude Code now follow REVIEW.md"
sourceUrl: "https://claude.com/changelog/code-review-follows-review-md"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 上下文工程, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾“Earlier updates”列表，头图已下载到 images/。原文存为 original.md。

**内容摘要**：Claude Code 的本地代码评审现在会遵循团队写在仓库默认分支根目录 REVIEW.md 中的严重度指引、跳过路径和额外检查项，运行 `/code-review` 即可开始。该命令适用于所有包含 Claude Code 的套餐，需要 Claude Code 2.1.333 或更高版本。

**保留理由**：说明团队评审规则文件 REVIEW.md 接入本地代码评审的官方更新，补充了已有资料中没有的评审定制机制。

---

![Claude Code 的 /code-review 命令，旁边是一个限制每次评审中 Nits 数量的 REVIEW.md 文件](images/img-01-f48b95.png)

Claude Code 中的本地代码评审现在会遵循团队写在仓库默认分支根目录 `REVIEW.md` 中的严重度指引、跳过的路径和额外检查项，因此它们会检查团队关心的内容。要开始，在 Claude Code 中运行 [`/code-review`](https://code.claude.com/docs/en/code-review-local)。

该命令适用于任何包含 Claude Code 的套餐。你需要 [Claude Code 2.1.333](https://code.claude.com/docs/en/changelog#2-1-333) 或更高版本。
