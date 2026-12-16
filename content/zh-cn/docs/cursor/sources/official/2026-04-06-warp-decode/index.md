---
title: "Warp decode：围绕输出组织 MoE 推理"
linkTitle: "warp decode"
date: 2026-04-06
originalTitle: "Better MoE model inference with warp decode"
sourceUrl: "https://cursor.com/blog/warp-decode"
author: "Less Wright, Federico Cassano, Zhiyuan Zhang"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [模型, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 提出 warp decode 方法，针对 Blackwell GPU 上小批次 MoE decode，把核函数的并行维度从专家改为输出神经元，每个 warp 负责一个输出标量的计算。该方法消除了传统专家中心路径中 8 个阶段里的 5 个数据整理阶段，以及激活 gather 缓冲区和 per-expert 输出缓冲区，每个 token 减少 32+ KB 中间缓冲区读写，整个 MoE 计算层被压缩为 moe_gate_up_3d_batched 和 moe_down_3d_batched 两个核函数。在 Blackwell 上，吞吐提升 1.84 倍，输出与完整 FP32 参考结果的误差缩小到原来的 1/1.4。测试中 Qwen-3 风格模型在 NVIDIA B200 上跨各上下文长度桶均有吞吐增益；B200 连续内存读取实测峰值为 6.8 TB/s，warp decode 在 B=32 时达到 3.95 TB/s（峰值的 58%），与参考实现的最小余弦相似度大于 0.999996，最大绝对差为 0.001953。作者指出 warp decode 并非通用替代，prefill 和大批量推理仍适合专家中心打包，但它是持续改进 Composer 推理的重要部分。

**保留理由**：详细给出 warp decode 的核函数实现、缓冲区消除机制与 B200 上的吞吐和精度数据，为一手推理优化资料。
