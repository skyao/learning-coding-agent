---
title: "Composer：用 RL 构建快速前沿模型"
linkTitle: "Composer 模型"
date: 2025-10-29
originalTitle: "Composer: Building a fast frontier model with RL"
sourceUrl: "https://cursor.com/blog/composer"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 功能更新, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍新的软件工程 agent 模型 Composer：采用混合专家（MoE）架构，支持长上下文，通过强化学习在多种开发环境中训练，在自有基准上生成速度达到同类模型的 4 倍。训练时模型可使用生产级搜索和编辑工具，评测基准 Cursor Bench 由 Cursor 工程师与研究者的真实 agent 请求及人工整理的最优解组成。训练基础设施基于 PyTorch 和 Ray，结合 MXFP8 MoE 内核、专家并行与混合分片数据并行，可扩展到数千块 NVIDIA GPU，并在云端运行数十万个并发沙箱编码环境。脚注说明 Composer 仍被 GPT-5 和 Sonnet 4.5 超越，并列出基准中的模型分组。

**保留理由**：提供了 Composer 的模型架构、RL 训练方法、Cursor Bench 评测方式及训练基础设施的细节。

---
