---
title: "Projects：协调 agent 处理大任务"
linkTitle: "Projects"
date: 2026-09-10
originalTitle: "Introducing Projects"
sourceUrl: "https://cursor.com/blog/projects"
author: "Alexi Robbins"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [多智能体, 上下文工程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该篇的产品演示为 Mux 视频播放器，抽取后写成一行视频占位并保留播放地址。

**内容摘要**：Cursor 发布 Projects，用来承接功能开发、迁移或整个应用这类更大体量的工作，可跨数月维持上下文、把任务分派给数千个子 agent，并在无人提示时执行周期性工作。用户通过与 coordinator agent 对话来管理 Project，coordinator 自己不写代码，只指挥其他 agent，因此不会被阻塞。三项核心能力是：默认跑在云端的独立计算机上、需要时再起本地 agent；跨云端与本地机器同步的共享上下文文件；以及可监听 Slack 频道、按计划运行或跟踪 PR 的订阅。Cursor 内部已使用数月，做过数百个 PR 的迁移、维护设计系统一致性，并用 Projects 开发 Projects 本身；新用户合并 PR 数多 30%，以 Projects 为主的用户合并量是其六倍。三个典型用法是功能开发、迁移和「gardening」，其中一个设计系统 Project 预计每天触碰 20 到 100 个 PR。Projects 以 beta 形式即日起向所有用户推出。

**保留理由**：Projects 的首发说明，交代了 coordinator 与子 agent 的分工、共享上下文与订阅三种机制，并给出内部使用场景与合并量数据，是后续多人版与产品形态分析的基线。

---

推出 Projects

Alexi Robbins & Fredrika Lindh

今天我们推出 Cursor 中的 Projects。Projects 让你承接更大体量的工作，例如一个功能、一次迁移或一个完整的应用。它能在数月的工作中保持上下文，把任务委派给数千个子 agent，并在无人提示时执行周期性工作。

今年 2 月，我们描绘了对[软件开发的第三个时代](https://cursor.com/blog/third-era)的愿景：成队的 agent 承接整个工作体量。Projects 是这一愿景的具体实现。通过提升一个抽象层级，它把开发者从管理 agent 中解放出来，让他们直接指挥工作本身。

在 Cursor 内部，我们已经用了几个月 Projects，做过数百个 PR 的迁移、保持设计系统一致性，以及开发 Projects 本身这类工作。我们发现它是显著的生产力倍增器：新用户合并的 PR 多 30%，而以 Projects 为主的用户合并量达到六倍。

## 通过一个 coordinator 指挥数千个 agent

你通过与 Project 的 coordinator agent 对话来管理它。coordinator 自己并不写代码，而是指挥其他写代码的 agent。因为它只委派而不执行，所以从不会被阻塞，也始终能响应你的指示。

让 Projects 成为可能的核心能力有三项：

**默认在云上，需要时在本地。** Project 运行在自己的计算机上，所以合上笔记本并不会让它停下。这让一个 Project 能并行运行比你的笔记本所能支撑的更多子 agent。当某件事需要在你的机器上测试时，coordinator 会起一个本地 agent 在那边运行它。

**共享上下文。** 你不应该每次开始一个任务都要重新给 agent 做上岗介绍。每个 Project 维护一组文件，在其 agent 用到的每台云端和本地机器之间同步。agent 会把调研和产出加进去，也会写下它们对代码库的了解以及你希望工作怎么完成。例如，如果某个 agent 弄清了如何测试一个服务，之后每个 agent 都能使用那些说明。这些上下文随 Project 一起增长，让 coordinator 随着时间推移越来越有效。

**订阅（Subscriptions）。** coordinator 可以监视一个 Slack 频道、按计划运行，或跟踪你的所有 PR，在它们打开或合并时修复 CI 并采取行动。这样它就能依据自己检测到的信号行动，而不必等你提示。

## 我们在 Cursor 怎样使用 Projects

三种模式涵盖了我们工程师使用 Projects 的大部分做法。

### 功能开发

大多数工程师会为一个体量可观的工作创建 Project。一个功能通常从 agent 调研系统、把学到的东西记录为共享上下文开始。然后 coordinator 制定计划，派 agent 并行实现并测试计划的不同部分。

每经过一轮反馈，Project 就更了解你的架构和偏好。当功能可以试用时，coordinator 可以在你的计算机上启动一个 agent 在本地运行。发布之后，同一个 Project 可以监控日志、处理 bug 报告，并带着原始决策背后的完整上下文。

### 迁移

Projects 对那种「容易开始、难以完成」的迁移尤其有用。在 Cursor，我们用它们来采用新框架、在数百个 PR 上替换样式系统。

你与 coordinator 一起建立一套安全的做法，然后它把该做法逐步应用到整个代码库。早期你会仔细审阅每个 PR。随着修复站得住脚，你的审阅减少，而 coordinator 继续自行推进迁移。

### 园丁式维护（gardening）

Projects 很适合处理那些永远不会真正结束的工作，例如维护代码质量或监视回归。你可以让 coordinator 跟踪新的 PR、监听 Slack 里的 bug 报告，或按计划运行，它会在有新工作时采取行动。

我们团队的一位工程师就这样运行一个设计系统 Project。起初，这位工程师审阅每个修复并纠正做错的那些。现在 coordinator 扫描每个新 PR，把属于设计系统的组件提取出来，并在同一种错误出现两次时添加一条 lint 规则。这个 Project 有望每天触达 20 到 100 个 PR，因此由 coordinator 组织工作，工程师只在需要关注的地方介入。

## 开始使用 Projects

[视频：产品演示 1（Mux 播放 ID 7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY）](https://stream.mux.com/7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY.m3u8)

Projects 以 beta 形式提供，从今天起向所有用户推出。从左侧导航启动一个 Project，描述你想构建什么，coordinator 就从那里接手。它最适合那些会超出一个对话的工作——无论是需要好几个 PR 的功能、一次迁移，还是你希望在自己不在时被处理的任务。
