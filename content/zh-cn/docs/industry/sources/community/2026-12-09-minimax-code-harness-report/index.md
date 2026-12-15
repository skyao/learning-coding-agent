---
title: "MiniMax Code：面向智能体效率的 harness 工程"
linkTitle: "MiniMax Code 技术报告"
date: 2026-12-09
originalTitle: "MiniMax Code: Harness Engineering for Agent Efficiency"
sourceUrl: "https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf"
author: "MiniMax Code"
publisher: "MiniMax"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测, 开放与价格]
products: [claude-code, codex, opencode, pi, deepseek-harness]
dateNote: "date 按 2026-12-09 随 MiniMax Code 开源的公布日期；PDF 元数据创建时间为 2026-12-08 18:50 CST。"
---

{{< source-info >}}

**收录说明**：MiniMax 随 MiniMax Code 开源（MIT）发布的技术报告（Corresponding author: MiniMax Code；PDF 创建时间 2026-12-08 18:50 CST，2026-12-09 公布）。报告提出 Token、Attention、Leverage 三层效率模型，介绍 Tool Search、PTC、前缀缓存友好设计、上下文压缩与 Bunny 协调者，并在 230 个任务上以同一 M4 checkpoint 对比 8 个 harness。从 GitHub 仓库 main 分支下载 PDF，用 pdftotext -layout 抽取全文为文本存档；删去每页重复页眉、页码和版权行；图表未单独保存为图片，表格以文本对齐形式保留。原文存为 original.md。待翻译。

**内容摘要**：这份 MiniMax Code 技术报告在同一个 M4 checkpoint 上，用 230 个任务比较了 8 个编码智能体 harness：前六名得分落在 56.87%–58.18%，相差 1.31 个百分点，而每任务候选 token 从 17.35M 到 48.23M，相差近三倍。MiniMax Code 0.8.0 得分 57.59%，相比 Claude Code 2.1.280（58.18%）少用 57.1% 原始候选 token，加权成本 τ 降低 55.1%（5.01M 对 11.16M/任务），并以 MIT 许可开源。报告把整体效率分为 Token、Attention、Leverage 三层，介绍 Tool Search、PTC、前缀缓存友好设计、压缩与记忆、Bunny 协调器以及 skills/plugins/Mini Apps 等机制；例如 162 个 MCP 工具的 schema 在开始前占 46,168 estimated tokens，Tool Search 把该场景输入 token 从 1,016k 降到 545k、估算成本相对降低 43.8%，PTC 在 M4 上把内部编码基准和 GDPval 的每轮 token 分别降低 23% 和 44%，GDPval 平均分从 81.9 变为 80.2。报告在 Limitations 中列出六项边界，包括以 verifier 接受的任务作为价值代理、注意力来自转换协议而非人类计时，以及只有 Tool Search 套件（和 79 任务发布门）在执行前固定了非劣性边界。

**保留理由**：本文提供 MiniMax Code 的一手技术细节，包括 Tool Search、PTC、前缀缓存冻结、异步压缩与记忆、Bunny 协调器等 harness 机制，同一 M4 checkpoint 下 8 个开源/主流 harness 在 230 任务上的得分与 token 成本对比（含逐任务耗时与加权成本），以及作者对测量边界和局限的说明。
