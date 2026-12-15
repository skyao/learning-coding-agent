---
title: "Google Antigravity 造了一个操作系统（以及更多）"
linkTitle: "Agent 团队造 OS"
date: 2026-05-19
originalTitle: "Google Antigravity built an OS (and more)"
sourceUrl: "https://antigravity.google/blog/google-antigravity-built-an-os/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, Agent 循环, 实测评测]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：研究人员用 Antigravity 2.0 的 agent 团队从零构建可运行 FreeDoom 的操作系统，使用 93 个 subagents、15,314 次模型调用、超 339M 输入 tokens（计入缓存读取、输出与思考后超过 2.6B tokens），仅凭单个 prompt 和 Gemini 3.5 Flash 完成，按 API 定价成本为 $916.92。团队还复现了轻量可玩的 AlphaZero，并尝试了 photo editing suite、实时消息应用和多用户协作平台。设置有 Sentinel、Orchestrator、Explorer、Worker、Reviewer、Critic、Auditor 等角色，并通过 self-succession、cron 检查和 Auditor 防作弊机制应对上下文、卡死与 LLM 偷懒问题。该能力通过 /teamwork-preview 提供，面向 $200/mo Google AI Ultra 方案用户，运行在本机且需保持机器唤醒，官方建议搭配 Gemini 3.5 Flash 并另购 AI credits。

**保留理由**：给出 agent 团队实测规模与成本（93 个子智能体、15,314 次调用、$916.92）、角色分工及防作弊与自愈机制，并说明 /teamwork-preview 的使用限制。

---
