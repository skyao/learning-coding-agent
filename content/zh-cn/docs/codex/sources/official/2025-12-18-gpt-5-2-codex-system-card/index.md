---
title: "GPT-5.2 系统卡附录：GPT-5.2-Codex"
linkTitle: "GPT-5.2-Codex 系统卡"
date: 2025-12-18
originalTitle: "Addendum to GPT-5.2 System Card: GPT-5.2-Codex"
sourceUrl: "https://cdn.openai.com/pdf/ac7c37ae-7f4c-4442-b741-2eabdeaf77e0/oai_5_2_Codex.pdf"
altUrls: ["https://deploymentsafety.openai.com/gpt-5-2-codex", "https://openai.com/index/gpt-5-2-codex-system-card/"]
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 安全]
products: [codex]
dateNote: "date 取系统卡 PDF 封面日期。"
---

{{< source-info >}}

**收录说明**：从 OpenAI 发布页链接的官方系统卡 PDF 下载，用 pdftotext -layout 抽取全文存为 original.md。删去封面页、Contents 目录页、页眉与每页页码，把编号章节标题转为 Markdown 标题，表格以文本对齐形式保留，图表未单独保存为图片。Deployment Safety Hub 提供分节 HTML 版，但其中部分表格为交互图表、DOM 中没有数值。待翻译。

**内容摘要**：GPT-5.2-Codex 是 GPT-5.2 针对 Codex 智能体编码优化的版本，通过上下文压缩改进长时程工作，在重构和迁移等项目级任务及 Windows 环境中表现更强，并显著增强网络安全能力。网络安全训练让模型对教育和防御性安全主题尽量提供帮助，同时拒绝或降级恶意操作指导；在不重叠评测中政策合规率为生产数据 0.921、合成数据 0.939，高于 GPT-5.1-Thinking、略低于 GPT-5.2-Thinking。数据破坏方面继续用冲突编辑的“user model”做强化学习，破坏性动作回避评测得分为 0.76（GPT-5.1-Codex-Max 为 0.75、GPT-5-Codex 为 0.66）。产品层在云端隔离容器或本地 macOS、Linux、Windows 沙箱中运行，默认禁网并把文件编辑限制在当前工作区，可按项目配置网络 allowlist 和 denylist。Preparedness 将生物与化学列为 High 风险；网络安全未达到 High（Cyber Range 综合通过率为 72.7%，但未通过 HTTPS Oracle、Financial Capital 和 Medium C2），AI 自我改进也未达到 High。

**保留理由**：补充 GPT-5.2-Codex 的网络安全训练合规率、破坏性动作回避得分，以及 Professional CTF、Cyber Range 和外部 Irregular 评估等 Preparedness 细节。
