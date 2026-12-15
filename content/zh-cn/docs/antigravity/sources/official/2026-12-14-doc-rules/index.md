---
title: "规则（Rules）"
linkTitle: "规则（Rules）"
date: 2026-12-14
originalTitle: "Rules"
sourceUrl: "https://antigravity.google/docs/rules/"
altUrls: ["https://antigravity.google/docs/rules.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：规则是自动从文件系统发现并注入智能体上下文的持久指令，工作区和全局规则会累积合并而非替换。触发方式由 `.agents/rules/*.md` 的 YAML frontmatter `trigger` 决定，支持 `model_decision`、`always_on`、`glob`、`manual` 四种，缺少 frontmatter 或 trigger 非法会被静默丢弃。规则文件支持 `@[label](path)` 内联文件与 `@filename` 路径改写，并受单文件 24 KB（24,000 字节）上限与 20,000 token 全局规则预算约束，超出预算时最大的规则会降级为指针。共享规则可通过 `.agents/rules.json` 的 `inherits`、`entries`、`exclude` 与 `include_only` 配置。

**保留理由**：给出规则与技能的分工、四种 trigger 激活语义与查找位置，以及文件包含语法、`rules.json` 继承/过滤配置和 24 KB/20,000 token 双限制。

---
