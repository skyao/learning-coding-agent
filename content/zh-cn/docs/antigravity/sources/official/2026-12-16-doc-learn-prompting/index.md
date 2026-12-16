---
title: "提示词与指令"
linkTitle: "提示词与指令"
date: 2026-12-16
originalTitle: "Prompting and instructions"
sourceUrl: "https://antigravity.google/docs/learn/prompting/"
altUrls: ["https://antigravity.google/docs/learn/prompting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍编写有效提示词的方法，把提示词视为清晰的技术写作，开头说明目标、约束和完成定义。提出有效提示词的四个要素：Goal（目标）、Scope and inputs（范围与输入）、Constraints（约束）和 Verification（验证），并对比模糊提示与具体规格的差异。建议分层放置指令：工作区规则（AGENTS.md、GEMINI.md 或 .agents/rules/*.md）、全局规则（~/.gemini 下对应文件与 rules）、规则激活模式（always_on、glob、model_decision、manual）、按需加载的 SKILL.md，以及用 /learn 把纠正沉淀为规则或技能。给出四项约束与反馈习惯：明确负面约束、为自定义格式给一个具体示例、以可运行检查结尾、尽早纠偏（CLI 按 Esc 并运行 /rewind，App 点击 Stop 并点击 Revert）。还用表格列出提示词失败的常见症状、可能缺失项与修复方法，并建议复杂任务先用 /grill-me 或 /plan。

**保留理由**：给出提示词四要素表格、规则分层路径与激活模式、失败模式对照表及具体纠偏操作，其他资料未集中提供这些提示词书写规则。
