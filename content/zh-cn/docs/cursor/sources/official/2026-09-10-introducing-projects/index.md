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
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 上下文工程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该篇的产品演示为 Mux 视频播放器，抽取后写成一行视频占位并保留播放地址。

**内容摘要**：Cursor 发布 Projects，用来承接功能开发、迁移或整个应用这类更大体量的工作，可跨数月维持上下文、把任务分派给数千个子 agent，并在无人提示时执行周期性工作。用户通过与 coordinator agent 对话来管理 Project，coordinator 自己不写代码，只指挥其他 agent，因此不会被阻塞。三项核心能力是：默认跑在云端的独立计算机上、需要时再起本地 agent；跨云端与本地机器同步的共享上下文文件；以及可监听 Slack 频道、按计划运行或跟踪 PR 的订阅。Cursor 内部已使用数月，做过数百个 PR 的迁移、维护设计系统一致性，并用 Projects 开发 Projects 本身；新用户合并 PR 数多 30%，以 Projects 为主的用户合并量是其六倍。三个典型用法是功能开发、迁移和「gardening」，其中一个设计系统 Project 预计每天触碰 20 到 100 个 PR。Projects 以 beta 形式即日起向所有用户推出。

**保留理由**：Projects 的首发说明，交代了 coordinator 与子 agent 的分工、共享上下文与订阅三种机制，并给出内部使用场景与合并量数据，是后续多人版与产品形态分析的基线。
