---
title: "Bugbot Autofix 闭环代码审查"
linkTitle: "Bugbot Autofix"
date: 2026-02-26
originalTitle: "Closing the code review loop with Bugbot Autofix"
sourceUrl: "https://cursor.com/blog/bugbot-autofix"
author: "Jon Kaplan"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [功能更新, 多智能体, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 为其代码审查智能体 Bugbot 增加 Autofix 功能，可发现并自动修复 PR 中的问题。Bugbot Autofix 会启动云智能体，在各自虚拟机中独立测试软件，超过 35% 的 Autofix 改动被合并进原始 PR。Autofix 已脱离测试阶段，向所有 Bugbot 用户开放。过去六个月中，每次运行平均识别的问题数量几乎翻倍，解决率从 52% 提升至 76%；未来计划让团队配置自定义自动化，并让 Bugbot 验证自身发现、做深度研究和持续扫描代码库。

**保留理由**：提供 Bugbot Autofix 的云智能体自动修复机制、35% 合并率与问题解决率变化等一手数据。

---

用 Bugbot Autofix 闭环代码审查（Closing the code review loop with Bugbot Autofix）

Jon Kaplan

智能体（Agents）现在正在承担更有雄心的任务，生成数千行代码，并[控制自己的计算机](https://cursor.com/blog/agent-computer-use)来演示工作成果。今天，我们把这些能力扩展到 Bugbot——我们的代码审查智能体（code review agent）。

Bugbot 现在可以发现并自动修复 PR 中的问题。Bugbot Autofix 会启动云智能体（cloud agents），它们在自己的虚拟机中独立工作以测试你的软件。超过 35% 的 Bugbot Autofix 改动会合并进基础 PR。

Autofix 现已脱离测试阶段（beta），向所有 Bugbot 用户开放。启用后，Bugbot 审查的 PR 将包含建议的修复，帮助你快速开始代码审查。

[视频：演示视频](https://stream.mux.com/QphCOFfSUb7sOySZbYzCbinykHIXpQUD1hbGCYntx38.m3u8)

## 每个 PR 解决更多 bug

我们[继续](https://cursor.com/blog/building-bugbot)[投入](https://cursor.com/blog/building-bugbot)于提升 Bugbot 识别问题的有效性，同时针对能被修复的 bug 进行优化。

过去六个月中，每次运行平均识别的问题数量几乎翻倍，而解决率（即用户在 PR 合并前解决的 bug 百分比）从 52% 提升至 76%。这意味着 Bugbot 捕捉到更多 bug，同时标记的误报（false positives）更少。

![Bugbot 的解决率从 52% 提升至 76%，同时每次运行平均识别的问题数量几乎翻倍。](images/img-01-f3911c.png)![Bugbot 的解决率从 52% 提升至 76%，同时每次运行平均识别的问题数量几乎翻倍。](images/img-02-1e874d.png)

## 下一步

Bugbot Autofix 是基于 PR 创建这类事件自动运行智能体的早期示例。接下来，我们正在让团队能够为代码审查之外的工作流配置自定义自动化（custom automations）。

我们也在专注于让 Bugbot 能够验证自己的发现、对复杂问题进行深度研究，并持续扫描你的代码库以捕捉和解决 bug。

在 [Bugbot dashboard](https://cursor.com/dashboard/bugbot) 中启用 Bugbot Autofix 即可开始使用。或者在我们的[文档](https://cursor.com/docs/bugbot#autofix)中了解更多。
