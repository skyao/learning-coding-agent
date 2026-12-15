---
title: "打造更好的 Bugbot"
linkTitle: "打造更好的 Bugbot"
date: 2026-01-15
originalTitle: "Building a better Bugbot"
sourceUrl: "https://cursor.com/blog/building-bugbot"
author: "Jon Kaplan"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, Agent 循环, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 是分析 PR 逻辑 bug、性能与安全问题的代码评审 agent；上线以来 40 次主要实验把 resolution rate 从 52% 提升到 70% 以上，每次运行平均标记 bug 数从 0.4 升到 0.7，每个 PR 解决的 bug 数从约 0.2 增至约 0.5。早期流程是 8 路并行、随机化 diff 顺序、合并相似 bug、多数投票、过滤类别、用校验模型去误报并对历史结果去重。文中定义以 PR 合并时由 AI 判断 bug 是否被修复的 resolution rate 指标，用线上 resolution rate 与离线 BugBench 基准做 hill-climbing。2025 年秋季转向全 agentic 架构，可调用工具、自主决定深挖位置，并把静态上下文改为按需动态获取；目前每月评审超过 200 万个 PR，Bugbot Autofix 已进入 Beta。

**保留理由**：给出 Bugbot 质量提升的量化曲线、8 路并行投票流程到 agentic 架构的演进，以及 resolution rate 指标与实验方法。

---
