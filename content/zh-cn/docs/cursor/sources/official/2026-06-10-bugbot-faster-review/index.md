---
title: "Bugbot 提速超 3 倍并降价 22%"
linkTitle: "Bugbot 提速降价"
date: 2026-06-10
originalTitle: "Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs"
sourceUrl: "https://cursor.com/blog/bugbot-updates-june-2026"
author: "Jason Smale, Yuri Volkov, Michael Zhao"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [功能更新, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 运行速度提升超过 3 倍、成本降低 22%，每次审查多发现 10% 的 bug，90% 的运行在三分钟内完成。用户可在推送前用 /review 运行 Bugbot 与 Security Review，该命令与 GitHub、GitLab 上的 Bugbot 同步，相同 diff 不会重复审查，功能已在 Cursor 3.7+ 和 cursor.com/agents 提供，CLI 支持即将推出。Bugbot 还可配置为仅审查自上次审查以来的新增改动。性能提升来自 harness 改进和 Composer 2.5 训练进展，Bugbot 现由 Composer 2.5 驱动；若组织禁用该模型，会自动回退到下一个最佳可用模型。

**保留理由**：给出 Bugbot 提速降价的量化结果、/review 推送前审查工作流及 Composer 2.5 支持情况。

---

Bugbot 现在速度提升超过 3 倍、价格降低 22%，并且每轮审查多发现 10% 的 bug

Jason Smale、Yuri Volkov 与 Michael Zhao

今天我们发布了 Bugbot 迄今最大的一组改进。

Bugbot 现在运行速度提升超过 3 倍、价格降低 22%，每次审查多发现 10% 的 bug。实际上，90% 的 Bugbot 运行现在能在三分钟内完成。

![Bugbot 现在每次审查速度提升超过 3 倍、价格降低 22%，并且多发现 10% 的 bug。](images/img-01-ff1fcd.png)![Bugbot 现在每次审查速度提升超过 3 倍、价格降低 22%，并且多发现 10% 的 bug。](images/img-02-4b3a41.png)

更快、更便宜、更彻底的 Bugbot 让你能更早发现问题、更快合并代码。

![一张对比表，列出这些改进前后 Bugbot 的审查时间、成本和每次审查发现的 bug 数量。](images/img-03-d68369.png)![一张对比表，列出这些改进前后 Bugbot 的审查时间、成本和每次审查发现的 bug 数量。](images/img-04-2c39e1.png)

## 在推送前运行 Bugbot

你现在可以在推送代码之前用 `/review` 运行 [Bugbot](https://cursor.com/docs/bugbot#run-in-your-agent) 和 [安全审查（Security Review）](https://cursor.com/docs/security-review#run-in-your-agent)。`/review` 会提示你选择运行哪些 agent，也可以直接使用 `/review-bugbot` 和 `/review-security`。

这是在推送代码之前发现并修复问题的好方法。

`/review` 也会与 GitHub 和 GitLab 上的 Bugbot 同步。如果你运行 `/review`，然后用相同的 diff 打开一个 PR，Bugbot 会识别出来，跳过审查，并留下评论说明它已经审查过该 diff。

在 Cursor 3.7+ 和 [cursor.com/agents](https://cursor.com/agents) 上可用，CLI 支持即将推出。

[视频：演示视频](https://stream.mux.com/pKigsAZyN4kUTQLa9fNtjvI39wrqWh00KpayOD4jrd8o.m3u8)

## 只审查 PR 中的新增内容

默认情况下，每次推送变更时 Bugbot 都会重新审查整个 PR。这可能导致对它已经审查并批准的代码提出新的标记（flags）。你现在可以配置 Bugbot 只审查自上次审查以来的新增内容，让反馈聚焦于你最新的更新。

[视频：演示视频](https://stream.mux.com/tK5DYV3gHDepQmAZJVDPYNJSgD020002V01A6MKpzPZ6vps.m3u8)

## 我们如何做到

这些性能提升得益于 harness 改进以及我们在训练 Composer 2.5 方面取得的进展，Composer 2.5 现在为 Bugbot 提供动力。我们的模型训练工作是今后持续改进 Bugbot 的一部分。

Bugbot 会遵守模型阻止列表（model block lists）。如果你的组织已选择不使用 Composer 2.5，Bugbot 会自动回退到下一个最佳可用模型。速度和性能可能因你的配置而异。

## 了解更多

在[这里](https://cursor.com/dashboard/bugbot)试用 Bugbot，并阅读 [Bugbot 文档](https://cursor.com/docs/bugbot) 了解更多。
