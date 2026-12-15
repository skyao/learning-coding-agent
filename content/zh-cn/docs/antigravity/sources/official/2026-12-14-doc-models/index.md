---
title: "选择模型"
linkTitle: "模型选择"
date: 2026-12-14
originalTitle: "Choose a model"
sourceUrl: "https://antigravity.google/docs/models/"
altUrls: ["https://antigravity.google/docs/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：用户可在对话输入框下方的模型选择器中切换 Google DeepMind 及合作方的前沿推理模型，并选择 Low、Medium、High 或（部分模型支持的）Extra 思考级别。Gemini 4 Neon 与 Gemini 4 Hydrogen 提供第四档 Extra，对应 Extra High 推理预算（CLI 中为 xhigh）；Gemini 4 Neon 上下文窗口最高 512K tokens，在 Google AI Ultra、Google AI Pro 付费计划或符合条件的试用设备及 Gemini Enterprise 提供。Orchestrator 在同一对话中配对规划模型与执行模型，默认规划模型为 Gemini 4 Neon（可选 Gemini 4 Carbon、Claude Opus 5.5），默认执行模型为 Gemini 4 Hydrogen（可选 Gemini 4 Neon、Claude Sonnet 5.5），两者会在规划、执行和异常回退间自动交接；在 Gemini Enterprise 中固定为 Gemini 4 Carbon（High）搭配 Gemini 4 Hydrogen（High）。桌面 App（v2.38.0+）的个人 Google 账号可配置自带的 Gemini API key，仅本地对话推理和提交信息生成走该密钥，且密钥始终优先于 Antigravity 套餐配额，无自动回退或开关，保存、替换或删除后需重启 App 生效。

**保留理由**：列出各 Gemini 模型与 Claude 模型按套餐的可用性表、思考级别与 Context window 数值、Orchestrator 的规划/执行交接规则，以及自带 Gemini API key 的配置步骤、存储位置和明确限制。

---
