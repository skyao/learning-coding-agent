---
title: "隐私与数据治理"
linkTitle: "隐私与数据治理"
date: 2026-12-16
originalTitle: "Privacy and data governance"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档说明 Grok Build 的两条数据流：LLM 请求会把 prompts 和代码上下文发送给模型提供商（如 Anthropic、Google），启用 Privacy Mode 时代码不用于 Grok Build 或其他 AI 模型提供商的训练；Cloud Agents 是唯一需要 Grok Build 存储代码的功能，会把仓库加密副本存于隔离 VM，若不希望存储代码可以不启用。大多数模型在 ZDR 协议下运行，但 Claude Fable 5.2、Claude Fable 5.1 和 Claude Fable 5 会由 Anthropic 保留输入输出用于自动与人工的防伤害审查（不用于训练或产品改进），Enterprise 或启用 Privacy Mode 的客户需在 dashboard 批准该模型的数据保留政策后才能请求，请求触发安全护栏时会自动路由到 Claude Opus。隐私与合规部分列出 TLS 1.2+ 传输加密、AES-256 静态加密和 Enterprise 可选的 CMEK，以及仅限美国的 data residency：US-only 数据驻留对符合条件的模型价格上浮 10%，仅面向 Enterprise、按团队启用，开通最多需两周，且 BYOK、自定义模型、MCP/外部集成、Bugbot 等不在保证范围内。

**保留理由**：记录了代码与请求的数据流、需数据保留的例外模型、审批流程、加密与 US-only 数据驻留的价格和排除项。
