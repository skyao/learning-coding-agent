---
title: "使用 Google Cloud 项目按量付费（Pay as you go）"
linkTitle: "云项目按量付费"
date: 2026-12-14
originalTitle: "Pay as you go with a Google Cloud project"
sourceUrl: "https://antigravity.google/docs/pay-as-you-go/"
altUrls: ["https://antigravity.google/docs/pay-as-you-go.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：在 Pay As You Go 计费模式下，Antigravity 把请求发送到自有 Google Cloud 项目中的 Gemini Enterprise Agent Platform，按所使用 token 计费，费用计入项目 Cloud Billing 账户并适用 Agent Platform 生成式 AI 定价，不需要 Gemini Enterprise 许可证。该模式与 Gemini Enterprise Pay-as-you-go 版不同，后者是登录时在 Subscription 下选择的 Gemini Enterprise 许可证。管理员需一次性配置项目：启用 Cloud Billing、启用 Gemini Enterprise API（aiplatform.googleapis.com）、为每位开发者授予 Agent Platform User（roles/aiplatform.user）角色，可选在 Model Garden 启用 Anthropic Claude 模型。使用前需 Antigravity App v2.31.0 或更高版本，或 Antigravity CLI v1.4.11 或更高版本，登录时选择 Pay As You Go、输入项目 ID 并选择 Global、United States 或 Europe 区域。该模式没有包含的配额，适用 Google Cloud 服务条款，Antigravity 不收集遥测数据。

**保留理由**：说明不购买 Gemini Enterprise 许可证、使用自有 Cloud 项目按 token 计费的独立计费模式，以及 API 启用、IAM 角色、最低版本和区域选择等配置步骤。

---
