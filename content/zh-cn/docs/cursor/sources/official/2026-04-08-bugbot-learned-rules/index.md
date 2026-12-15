---
title: "Bugbot 通过 learned rules 自我改进"
linkTitle: "Bugbot 学习规则"
date: 2026-04-08
originalTitle: "Bugbot now self-improves with learned rules"
sourceUrl: "https://cursor.com/blog/bugbot-learning"
author: "Michael Zhao"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 的 resolution rate 从 2025 年 7 月出 beta 时的 52% 提升到接近 80%；文中对比表显示 Bugbot 为 78.13%（分析 50,310 个 PR），Greptile 63.49%、CodeRabbit 48.96%、GitHub Copilot 46.69%、Codex 45.07%、Gemini Code Assist 30.93%。learned rules 从已合并 PR 中提取三类信号——对 Bugbot 评论的 reaction、开发者回复、人类评审者指出的漏报问题——生成候选规则并在新 PR 上持续评估，信号足够后转为 active，若持续收到负面信号则自动停用，也可在 UI 中编辑或删除。beta 上线以来已有超过 110,000 个仓库启用学习，生成超过 44,000 条 learned rules，可在 Cursor Dashboard 中启用并对近期 PR 运行 backfill。

**保留理由**：给出 learned rules 的信号来源与候选—启用—停用生命周期，以及各 AI 代码评审产品的 resolution rate 对比数据。

---
