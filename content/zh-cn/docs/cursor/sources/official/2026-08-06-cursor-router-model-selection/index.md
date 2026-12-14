---
title: "Cursor Router 如何选择模型"
linkTitle: "Router 选模型"
date: 2026-08-06
originalTitle: "How Cursor Router chooses the right model for the task"
sourceUrl: "https://cursor.com/blog/how-cursor-router-works"
author: "Connor O’Keefe"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。该篇图表为脚本渲染，抽取后只剩重复的小标题与标签文字，无图片可下载；开头演示 GIF 写成一行视频占位并保留 MP4 原地址。

**内容摘要**：Cursor 于 7 月 22 日发布 Cursor Router，含 Auto Intelligence 与 Auto Balance 两种配置；文章称 Auto Intelligence 以低 68% 的成本达到超过 Fable 的用户满意度，比发布时再降 18%，Auto Balance 以低 41% 的成本超过 Opus 4.8，同期再降 8%，满意度再升 3%。路由分两步：复杂度预测器 Compass 给出 0 到 1 的连续分数，按阈值决定是否留在低价模型；需要前沿模型时，用从真实流量学到的 domains、tasks、modifiers 分类法挑选模型。数据集取自线上流量、覆盖数十万轮对话，性能信号来自用户下一步行为，成本按 API 价格与 token 用量计算，并计入切换模型造成的缓存失效。Compass 评分最高的一档有 96% 获得正向信号，最低一档为 71%；候选模型需在单侧 75% 置信度上超过低价模型才可入选，再由优化器在预算内选择流量加权的最优组合。上线后路由池已加入 Opus 5。

**保留理由**：说明了路由器从数据构造、复杂度打分、任务分类到预算优化的完整算法，并给出线上满意度与成本的相对数字，是少见的把「按任务选模型」写成可核查机制的资料。
