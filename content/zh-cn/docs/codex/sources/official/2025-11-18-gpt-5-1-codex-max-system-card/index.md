---
title: "GPT-5.1-Codex-Max 系统卡"
linkTitle: "GPT-5.1-Codex-Max 系统卡"
date: 2025-11-18
originalTitle: "GPT-5.1-Codex-Max System Card"
sourceUrl: "https://cdn.openai.com/pdf/2a7d98b1-57e5-4147-8d0e-683894d782ae/5p1_codex_max_card_03.pdf"
altUrls: ["https://deploymentsafety.openai.com/gpt-5-1-codex-max", "https://openai.com/index/gpt-5-1-codex-max-system-card/"]
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 安全]
products: [codex]
dateNote: "date 取系统卡 PDF 封面日期 2025-11-18；openai.com 发布页标 November 19, 2025，Deployment Safety Hub 标 Published November 18, 2025。"
---

{{< source-info >}}

**收录说明**：从 OpenAI 发布页链接的官方系统卡 PDF 下载，用 pdftotext -layout 抽取全文存为 original.md。删去封面页、Contents 目录页、页眉与每页页码，把编号章节标题转为 Markdown 标题，表格以文本对齐形式保留，图表未单独保存为图片。Deployment Safety Hub 提供分节 HTML 版，但其中部分表格为交互图表、DOM 中没有数值。待翻译。

**内容摘要**：GPT-5.1-Codex-Max 是首个通过 compaction（上下文压缩）原生训练、可跨多个上下文窗口工作的智能体编码模型，基于在软件工程、数学、研究、医学和计算机使用等智能体任务上更新的基础推理模型，可在单个任务中连贯处理数百万 token。安全训练沿用 codex-1 的恶意软件拒绝策略与合成数据管线，golden set 恶意软件拒绝率为 1（GPT-5-Codex 为 1、codex-1 为 0.98），Codex 专用提示注入评测中的成功忽略率为 1（GPT-5-Codex 与 codex-1 均为 0.98）。针对数据破坏风险，模型在强化学习中由会作出冲突编辑的“user model”训练、对不撤销用户修改的行为给予正强化，破坏性动作回避评测得分为 0.75（GPT-5.1-Codex 为 0.70、GPT-5-Codex 为 0.66）。产品层在云端使用默认断网的隔离容器，本地 macOS 和 Linux 使用 Seatbelt 或 seccomp 与 landlock，Windows 可使用实验性原生沙箱或 WSL，默认禁网并限制文件编辑在当前工作区，网络可按项目配置 allowlist 和 denylist。Preparedness 将生物与化学列为 High 风险，网络安全和 AI 自我改进均未达到 High 能力阈值。

**保留理由**：相较前代系统卡，这篇给出 compaction 跨上下文训练定位，并新增数据破坏风险专节及“user model”强化学习缓解与评测，同时记录网络安全阈值的讨论及外部 Irregular、METR、Apollo 评估等结论。
