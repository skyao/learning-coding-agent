---
title: "文档：有效管理费用"
linkTitle: "管理成本"
date: 2026-12-15
originalTitle: "Manage costs effectively"
sourceUrl: "https://code.claude.com/docs/en/costs"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [开放与价格, 商业与规模, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 按 API token 消耗计费。原文给出企业部署的平均成本：每位开发者每个活跃日约 13 美元、每月 150–250 美元，90% 用户每个活跃日低于 30 美元。`/usage` 可在本地按列表价估算花费（设置 `modelPricing` 后改用组织合同费率），并展示会话 token 用量、缓存统计、计划用量归因和建议；`/clear` 会重置会话统计（v2.1.211 之前会持续累计）。组织侧可按 Teams/Enterprise 席位额度、Console workspace 消费限额或云厂商账单控制花费，并按团队规模设置 TPM/RPM；agent team 在计划模式下约消耗标准会话 7 倍的 token。降低用量的做法包括主动清理与压缩上下文、按任务选模型、减少 MCP 开销、用 hooks/skills 预处理、调整扩展思考、委派子代理等。

**保留理由**：提供成本追踪与组织花费管理方式，以及减少 token 用量的具体策略和参数。
