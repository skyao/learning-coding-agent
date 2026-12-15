---
title: "用 Antigravity 和 Gemini 进行自主代码库优化"
linkTitle: "自主代码库优化"
date: 2026-12-03
originalTitle: "Autonomous codebase optimization with Antigravity and Gemini"
sourceUrl: "https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/"
altUrls: []
author: "The Antigravity & Google Research Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, 实测评测, Agent 循环]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：在 Antigravity 中通过 /teamwork 运行自主代码库优化，原文摘要给出在 DeepSeek-V4 TPU kernels 上最高 2.69× 加速、在 Borg 调度器的生产轨迹离线重放中发现可将 TPU 工作负载中断降低 55.1% 的候选调度改动，以及在 DPC4 CPU 数据预取器基准上取得 +5.0% 加速。方法基于 DuoDiscover 论文，包含目标与 yardstick 协同发现、带持续统计保真度检验的双循环搜索、自下而上的舰队式编排与 clean-room 信任边界。Worker 构建比真实评测快 20×–50× 的代理评测器，筛选掉超过 80% 的编辑；Evaluator 在 pristine baseline 上运行完整测试和基准并检验 Kendall's τ 相关性，超过 40% 的初始有效 yardstick 最终发生漂移。五个 DeepSeek-V4 kernel 上 Carbon 几何平均 1.97×、Hydrogen 2.10×；该活动中 Hydrogen 用了 163,797 次 LLM 调用、估算 API 成本 $8,826，Carbon 为 33,195 次、$12,305。该能力将在下一次更新的 /teamwork 中推出。

**保留理由**：提供大量可核对的实测数据（kernel 加速比、Borg 中断与 CPU 降幅、DPC4 成绩与耗时、token/成本对比）及完整的评测与反作弊编排机制。

---
