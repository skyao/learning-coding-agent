---
title: "Mixture-of-Kittens：Cursor 开源的 NVL72 MoE megakernel"
linkTitle: "MoK 开源 MoE 内核"
date: 2026-08-04
originalTitle: "Mixture-of-Kittens: our open-source MoE megakernel for NVL72s"
sourceUrl: "https://cursor.com/blog/mixture-of-kittens"
author: "Stuart Sul, Nash Brown, Henry Wildermuth, William Lin, Federico Cassano"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [发布, 模型, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头的 `<video>` 演示视频改写为视频占位行，不下载海报。

**内容摘要**：Cursor 开源了面向 NVL72 的生产级 MoE 训练 megakernel Mixture-of-Kittens（MoK）及配套论文。MoE 层在训练中可能占用超过一半的端到端时间，MoK 将全部 MoE 通信与计算融合进单个完全确定性的 kernel，并采用拉取式前向 dispatch、推送式前向 combine，通过 ring token buffer（macrobatch）消除 CPU-GPU 同步。基准测试在 GB300 NVL72 上相比最快公开基线，MXFP8 前向最高 2.37x、MXFP8 反向最高 1.78x、BF16 前向最高 1.92x、BF16 反向最高 1.58x。生产端在 512 张 GPU 上把吞吐从 DeepEP 方案的 760.9 提升到 1,070.2 tokens/second/GPU（1.41x）。

**保留理由**：提供 Cursor 自研 MoE 训练内核的一手设计与基准数据，包括通信方向选择、macro/microbatching、确定性和吞吐提升，是现有资料里没有的底层模型训练细节。
