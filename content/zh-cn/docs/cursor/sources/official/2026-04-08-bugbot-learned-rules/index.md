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
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 的 resolution rate 从 2025 年 7 月出 beta 时的 52% 提升到接近 80%；文中对比表显示 Bugbot 为 78.13%（分析 50,310 个 PR），Greptile 63.49%、CodeRabbit 48.96%、GitHub Copilot 46.69%、Codex 45.07%、Gemini Code Assist 30.93%。learned rules 从已合并 PR 中提取三类信号——对 Bugbot 评论的 reaction、开发者回复、人类评审者指出的漏报问题——生成候选规则并在新 PR 上持续评估，信号足够后转为 active，若持续收到负面信号则自动停用，也可在 UI 中编辑或删除。beta 上线以来已有超过 110,000 个仓库启用学习，生成超过 44,000 条 learned rules，可在 Cursor Dashboard 中启用并对近期 PR 运行 backfill。

**保留理由**：给出 learned rules 的信号来源与候选—启用—停用生命周期，以及各 AI 代码评审产品的 resolution rate 对比数据。

---

Bugbot 现在通过 learned rules 自我改进

Michael Zhao

当我们在 2025 年 7 月将 [Bugbot](https://cursor.com/blog/bugbot-out-of-beta) 推出 beta 时，它识别出的 bug 中有 52% 在相关 PR 合并时已被解决，这表明其余都是误报。

今天，解决率（resolution rate）接近 80%，比排名第二的 AI 代码审查产品高 15 个百分点。

| AI 代码审查产品 | 解决率（Resolution rate） | 分析的 PR 数 |
| --- | --- | --- |
| Cursor Bugbot | 78.13% | 50,310 |
| Greptile | 63.49% | 11,419 |
| CodeRabbit | 48.96% | 33,487 |
| GitHub Copilot | 46.69% | 24,336 |
| Codex | 45.07% | 19,384 |
| Gemini Code Assist | 30.93% | 21,031 |

我们只分析了公开仓库。对于 AI 代码审查产品产生的每条评论，我们使用 LLM 裁判（judge）检查它在 PR 合并时是否已被处理。

到目前为止，改进完全由离线实验推动：我们调整 Bugbot，测试变更是否提高解决率，如果提高就发布。

![即使 Bugbot 发现更多 bug，其解决率也在上升](images/img-01-efd48f.png)![即使 Bugbot 发现更多 bug，其解决率也在上升](images/img-02-91eaf7.png)

但严格的离线方法留下了大量未开发的训练潜力。Bugbot 每天审查数十万个 PR，每次审查都是一个自然实验，Bugbot 可以根据开发者是否对其报告采取行动来自我改进。

为了利用这些实时信号，我们现在让 Bugbot 能够从过去的运行中学习，将实时代码审查过程中的反馈转化为学习规则（learned rules）。规则作为额外指令，使 Bugbot 运行可以更大程度地自定义，帮助 Bugbot 聚焦特定问题、业务上下文等。

自 beta 推出[学习规则](https://cursor.com/docs/bugbot#learned-rules)以来，已有超过 110,000 个仓库启用学习，生成了超过 44,000 条学习规则。

## 学习规则如何工作

每个已合并的 PR 都包含一系列信号，Bugbot 可以用来自我改进并提炼为规则。三个重要信号是：

1. **对 Bugbot 评论的 reaction**：其中点踩告诉 Bugbot 该发现没有用。
2. **对 Bugbot 评论的回复**：开发者在其中解释哪里有问题，或建议原本可以怎样更好。
3. **来自人类评审者的评论**：指出 Bugbot 漏掉的问题。

![Bugbot 的学习过程](images/img-03-17520f.png)![Bugbot 的学习过程](images/img-04-1e31cc.png)

Bugbot 将这些信号处理为候选规则，并继续针对新传入的 PR 评估它们。随着信号积累，Bugbot 可以将候选规则提升为 active（启用）状态，届时它开始影响未来的审查。同样，如果某条 active 规则开始产生持续的负面信号，Bugbot 可以停用它。你也可以直接在 UI 中编辑或删除规则。

## 入门

我们希望 Bugbot 能捕获每个真实的 bug，这需要对你的代码库、模式和团队优先级有深入理解。学习规则是朝这个方向迈出的一大步，也是我们让 Bugbot 持续自我改进的整体努力的一部分。

在 [Cursor Dashboard](https://cursor.com/dashboard/bugbot/repository-rules) 中管理 Bugbot 学习，你可以在那里启用学习规则并对近期 PR 运行回填（backfill），或在[文档](https://cursor.com/docs/bugbot#learned-rules)中了解更多。
