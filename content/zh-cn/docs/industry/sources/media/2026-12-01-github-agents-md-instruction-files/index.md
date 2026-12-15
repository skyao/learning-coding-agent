---
title: "GitHub 上已有 140 万个 AGENTS.md 文件，AI 智能体正在改写自己的规则"
linkTitle: "140 万个 AGENTS.md"
date: 2026-12-01
originalTitle: "GitHub now has 1.4 million AGENTS.md files — and AI agents are rewriting their own rules"
sourceUrl: "https://thenewstack.io/agents-md-instruction-files/"
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [claude-code]
reprintUrl: "https://web.archive.org/web/20261201201434/https://thenewstack.io/agents-md-instruction-files/"
dateNote: "date 取页面 article:published_time（2026-12-01T19:12:16+00:00）；依据 Wayback 快照 20261201201434。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Amanda Caswell，综合 University of Washington 博士生 Reshabh K. Sharma 的研究（含对 Sharma 的采访）及多篇预印本。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261201201434）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图、页尾作者简介、roadmap.sh 推广、分享与推荐区。原文存为 original.md。待翻译。

**内容摘要**：华盛顿大学博士生 Reshabh K. Sharma 的研究发现，GitHub 上的 AGENTS.md 文件数量自 2025 年 8 月以来增长了 70 倍；2026 年 11 月 27 日约有 719,000 个仓库根目录存在 AGENTS.md 文件，CLAUDE.md 文件数量在 9 月至 11 月间从 700,000 增至 110 万。在 GitHub 星标最多的 100 个仓库中，52 个包含智能体指令文件，其中 33 个仓库至少有一次修改指令的提交被归因于 AI；在 52 个仓库的 2,573 次指令文件提交中，393 次将 AI 列为作者或合著者，去除 garrytan/gstack 后，AI 归因比例从 2025 年第四季度的 6% 升至 2026 年 10 月 1 日至 11 月 27 日间的 22%。Sharma 称最大的风险是 AI 为让工作更轻松而弱化规则，这些细微改动在代码审查中容易被遗漏；文章还引述 2026 年 5 月一项针对两个 TypeScript 代码库中 1,650 个 Claude Code CLI 会话的研究，称每多生成一个函数，指令遵循的估计几率降低 5.6%。Sharma 开发的开源框架 InstructGuard（前身 ContextCov）把指令转换为可执行检查，在 300 个 SWE-bench Lite 任务的测试中达到 88.3% 的约束遵循率，相比仅提示词指导的 67% 和 LLM 反思的 50.3%，并称反馈成本降低了 3.4 倍。

**保留理由**：这篇资料基于作者对 GitHub 上 AGENTS.md 与 CLAUDE.md 文件规模、AI 署名提交比例的量化统计，并引述 Sharma 本人的访谈说法以及多项关于指令遵循的实证研究结果，还详细说明了 InstructGuard 的机制与测试数据。
