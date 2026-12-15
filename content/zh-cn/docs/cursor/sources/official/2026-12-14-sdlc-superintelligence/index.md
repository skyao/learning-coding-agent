---
title: "围绕超级智能重新设计 SDLC"
linkTitle: "重塑 SDLC"
date: 2026-12-14
originalTitle: "Reinventing the SDLC around superintelligence"
sourceUrl: "https://grok.com/news/reinvent-the-sdlc-around-superintelligence"
reprintUrl: "https://web.archive.org/web/20261215010736/https://grok.com/news/reinvent-the-sdlc-around-superintelligence"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 上下文工程, Agent 循环]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-15 01:07:36 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-15 01:07:36 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。

**内容摘要**：文章主张团队需要围绕智能体的能力重新设计 SDLC，而不是把人类流程套用到智能体上。它把代码库视为智能体的记忆，建议通过修复被复制的反面示例、编写 lint 规则并在 CI 中强制执行来塑造智能体继承的代码。智能体还需要自行验证工作，例如运行应用、抓取性能 trace、形成工程师可判定的证据，并在复杂流程和算法上使用 TLA+、Alloy、P、Lean、Rocq、Isabelle、Dafny、Verus、Kani 和 CBMC 等形式化验证工具。文章提出约束的倒金字塔：代码库、静态分析、验证、文字说明（rules、skills、AGENTS.md）、人工审查，并建议用消融实验判断规则是否有效。团队可以从 Slack 反馈经 Grok Bot 交给 Cursor cloud agent 复现和修复的小闭环开始，逐步信任数百个智能体。

**保留理由**：提供重新设计 SDLC 的完整框架、约束优先级和落地建议，包含具体可执行的做法与工具清单。

---
