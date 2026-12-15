---
title: "Claude Code /code-review 跟随哪份 REVIEW.md"
linkTitle: "本地评审读哪份 REVIEW.md"
date: 2026-12-01
originalTitle: "Claude Code /code-review now follows REVIEW.md: which copy it reads, and what a branch can still change"
sourceUrl: "https://max.nardit.com/articles/claude-code-review-md-local-code-review"
author: "Max Nardit"
publisher: "Max Nardit"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去面包屑、日期、目录占位、作者讨论区和「More articles」推荐，一级标题降为普通文本，站内相对链接补全为绝对地址。原文存为 original.md。

**内容摘要**：Claude Code 2.1.333（2026 年 11 月 30 日发布）让本地 /code-review 改为跟随仓库默认分支上的根目录 REVIEW.md，而 12 月 1 日的本地页面文档仍写着该命令不读取 REVIEW.md。被评审分支仍能修改评审所加载的 CLAUDE.md，还可以用项目设置里的 Read deny 规则挡住 REVIEW.md 通过 @ 引入的文件。在 git 不知道 origin 默认分支的克隆里 REVIEW.md 不会被跟随，且默认 text 和 json 输出不会说明是否遵循了它。作者实测中还发现，未跟踪或嵌套的 REVIEW.md 仍会被模型习惯性读取，本地一个 REVIEW.md 最多 @ 引入 8 个文件、总大小不超过 150,000 字节且仅限一层目录。

**保留理由**：用 19 次可追溯到 git show 的实测给出了本地 /code-review 读取 REVIEW.md 的精确规则、分支仍能影响的范围，以及文档未跟上的输出格式差异和 @ 引入限制。

---
