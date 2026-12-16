---
title: "多智能体系统让 GPU 内核提速 38%"
linkTitle: "多智能体优化内核"
date: 2026-04-14
originalTitle: "Speeding up GPU kernels by 38% with a multi-agent system"
sourceUrl: "https://cursor.com/blog/multi-agent-kernels"
author: "Wilson Lin, Sahil Modi, Yuan Zhang, Edward Lin"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [多智能体, 模型, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 与 NVIDIA 合作，将多智能体 harness 用于优化 CUDA 内核，系统在 235 个真实模型问题上自主运行三周，实现 38% 的几何平均提速，在 149 个问题上胜过基线，其中 45 个问题的优化幅度超过 2 倍。实验由 NVIDIA 用 SOL-ExecBench 从 124 个以上生产开源模型生成问题，并在 27 块 NVIDIA Blackwell 200 GPU 上评测；多智能体系统由负责分配和再平衡工作的 planner agent 与自主 worker 组成，协调协议写在单个 markdown 文件中，系统还自主学会调用基准测试流水线。在三个案例中，SGLang 的 BF16 GQA 问题达到 0.9722 SOL 分数、84% 几何平均提速，并使 Llama 3.1 8B 首 token 时间提速 3%；NVFP4 MoE 线性层获得 39% 提速和 0.58 SOL；BF16 矩阵乘达到 cuBLAS 人工基线的 86%，在小 M 用例上最多快 9%。系统整体 SOL 中位数仅为 0.56，受限于只有 27 块 GPU，作者认为增加计算资源可进一步改进。

**保留理由**：提供 Cursor 多智能体内核优化实验的架构、评测协议与细分案例数据，是一手研究资料。
