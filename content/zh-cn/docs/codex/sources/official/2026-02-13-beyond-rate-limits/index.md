---
title: "超越速率限制：扩展 Codex 与 Sora 的访问能力"
linkTitle: "超越速率限制"
date: 2026-02-13
originalTitle: "Beyond rate limits: scaling access to Codex and Sora"
sourceUrl: "https://openai.com/index/beyond-rate-limits/"
author: "Jonah Cohen"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [开放与价格, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：Codex 和 Sora 的使用量增长超出预期，用户在获得价值后常撞上速率限制。OpenAI 自建了一套实时访问引擎，把速率限制和可购买的 credits 放进同一个访问模型，在同一次请求内从限额无缝切换到 credits。系统把访问建模为决策瀑布，限额、免费层、credits、促销和企业权益都是同一决策栈中的层。文中说明了不采用第三方计费平台的原因（实时正确性、可对账与可信），以及三类相互关联的数据集（产品使用事件、计费事件、余额变更）、幂等键、单个原子数据库事务更新余额、异步余额更新与超额自动退款等设计。

**保留理由**：解释 Codex 额度与 credits 背后的访问控制与计费架构，是理解 Codex 套餐、限额与 credits 机制的官方工程背景。
