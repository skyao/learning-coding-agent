---
title: "为更长任务训练 Composer"
linkTitle: "Composer 长任务训练"
date: 2026-03-17
originalTitle: "Training Composer for longer horizons"
sourceUrl: "https://cursor.com/blog/self-summarization"
author: "Federico Cassano"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [上下文工程, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：文章介绍用名为 self-summarization 的强化学习过程训练 Composer 处理长程任务：把压缩放进训练循环，就能从远长于模型最大上下文窗口的轨迹中获得训练信号。推理时 Composer 生成到固定 token 触发点就插入合成查询，先留出思考空间再产出压缩后的上下文，随后带着总结和对话状态（计划、剩余任务、已摘要次数等）继续。与高度调优的提示式压缩基线相比，自我摘要把压缩造成的误差降低 50%，只用约五分之一的 token，并复用 KV cache；基线摘要输出平均超过 5,000 token，Composer 约 1,000 token。文章用 Terminal-Bench 2.0 的 make-doom-for-mips 作案例：Composer 工作 170 轮，把超过 100,000 token 压缩到它认为最有用的 1,000 token 并解出题目。

**保留理由**：把压缩纳入 RL 训练的具体机制与训练细节（合成查询、奖励覆盖摘要 token、两个 80k/40k 触发环境），以及可对照的 token 效率数字，属于模型训练侧的一手材料。
