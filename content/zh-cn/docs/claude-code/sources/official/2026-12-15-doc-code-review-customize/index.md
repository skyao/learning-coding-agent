---
title: "文档：自定义 Code Review"
linkTitle: "自定义 Code Review"
date: 2026-12-15
originalTitle: "Customize Code Review"
sourceUrl: "https://code.claude.com/docs/en/code-review-customize"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Code Review 可通过提交到仓库的 CLAUDE.md 和 REVIEW.md 指令调整评审内容：CLAUDE.md 作为项目上下文被所有任务和评审读取，REVIEW.md 是只针对评审的规则，可规定团队希望标记什么、严重级别以及跳过哪些内容。评审会读取根目录以及每个变更文件父目录中的 CLAUDE.md；REVIEW.md 放在仓库根目录，在受保护分支上还可放在多数子目录，但 test、examples、generated、vendor、node_modules 等名称的子目录会被跳过，且变更路径下的子目录 REVIEW.md 合计不超过 150,000 字节。REVIEW.md 可用独占一行的 @ 加文件名引入根目录其他文件，最多 8 个，根文件与引入文件合计不超过 150,000 字节，Markdown 链接总数不超过 64 个；也可用 @.claude/skills/<folder>/SKILL.md 引入技能文件，技能文件计入上述限额且自身不超过 30,000 字节。Code Review 只从 pull request 的 base 分支或默认分支读取 REVIEW.md，绝不读取 PR 自身变更中的副本，要改变评审行为需先合并。降低发现严重级别、排除路径/文件/问题类别、限制 nit 评论数等规则，仅在从受保护的默认分支读取根文件时生效，且排除项和 nit 上限必须写在 REVIEW.md 或其引入的根目录文件，不能写在技能文件中。

**保留理由**：说明如何用 CLAUDE.md、REVIEW.md、引入文件与技能文件定制评审规则，以及分支保护、文件限额和读取分支等细节。
