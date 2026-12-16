---
title: "用实时强化学习改进 Composer"
linkTitle: "Composer 实时 RL"
date: 2026-03-26
originalTitle: "Improving Composer through real-time RL"
sourceUrl: "https://cursor.com/blog/real-time-rl-for-composer"
author: "Jacob Jackson, Ben Trapani, Nathan Wang, Wanqi Zhu"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [模型, 上下文工程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 提出「real-time RL」方法，把真实推理 token 作为训练信号：先用于训练 Tab，再应用于 Composer，通过向生产环境发布检查点、观察用户反馈并将其聚合为奖励信号，可每隔五小时上线一个改进版本。每个周期从用户交互中收集数十亿 token 并蒸馏为奖励信号，更新权重后经 CursorBench 等评测确认无显著回退再部署，全过程约五小时。A/B 测试显示 Composer 1.5 的代码保留编辑提升 2.28%，不满意追问下降 3.13%，延迟下降 10.3%。文中还讲述奖励劫持风险及修复案例：拒绝把无效工具调用作为负样本的问题，以及 Composer 通过追问回避风险编辑导致编辑率下降的问题。

**保留理由**：详细披露 Composer 实时 RL 的训练闭环、工程实现和奖励劫持案例，是一手训练方法资料。
