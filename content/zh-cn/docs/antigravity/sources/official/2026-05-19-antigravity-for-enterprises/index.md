---
title: "Gemini Enterprise 中的 Antigravity"
linkTitle: "企业版 Antigravity"
date: 2026-05-19
originalTitle: "Google Antigravity in Gemini Enterprise"
sourceUrl: "https://antigravity.google/blog/google-antigravity-for-enterprises/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：Google 将 Antigravity 带入 Google Cloud，企业可用 GCP 项目并通过 Gemini Enterprise Agent Platform 使用 Gemini 3.5 系列模型推理，会话运行在 Google Cloud 企业基础设施与合规保障下，适用 GCP 服务条款。企业版包含 Antigravity 2.0、Antigravity CLI、Antigravity SDK、GCP 认证以及直接调用 Agent Platform 的 Gemini 模型；核心产品体验与消费者版共享同一 agent harness、产品界面和功能。使用 GCP 凭据登录并接受 Google Cloud 服务条款后，企业提示、响应、代码等遥测不存储在私有环境之外，计费按 Agent Platform 定价的用量计费而非 Google AI 订阅。当时预告将加入 Gemini Enterprise 的集中管理控制，以及把 Antigravity 扩展和插件带入现有 IDE 平台；文末 2026 年 8 月更新称已纳入 Gemini Enterprise 订阅并推出 IDE 扩展。

**保留理由**：明确企业版与消费者版在认证、数据治理和计费上的差异，并记录 Gemini Enterprise 纳管与 IDE 扩展的时间线更新。

---

Gemini Enterprise 中的 Google Antigravity

今天，我们把 **Google Antigravity 带给 Google Cloud 客户**，使企业能够结合自己的 GCP 项目使用 Antigravity，并立即开始通过 Gemini Enterprise Agent Platform 使用 Gemini 3.5 系列模型进行推理。这确保每个会话都在 Google Cloud 的企业基础设施、数据隐私和合规保障下运行，并受 GCP 服务条款覆盖。

## Antigravity 企业体验

现已在 Google Cloud 中提供的 Antigravity 功能与能力包括：

- **[Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2)**：用于管理、监控和编排智能体的中心独立应用
- **[Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli)**：供开发者与智能体协作的轻量级命令行界面
- **[Antigravity SDK](https://github.com/google-antigravity/antigravity-sdk-python)**：用于构建专用自主智能体系统的标准软件开发工具包
- 使用 GCP 进行认证
- 直接使用 Agent Platform 中的 Gemini 模型

请阅读各次发布的对应博客以了解更多。

Google Antigravity 将智能体编程（agentic coding）和智能体编排带给所有构建者，建立在与 Gemini 系列模型共同优化的 agent harness 之上。通过与 Gemini Enterprise Agent Platform 集成，它为你的团队提供了在 Google Cloud 上快速构建、扩展和编排应用与智能体的另一条途径。

GCP 管理员可以按照[详细说明](https://antigravity.google/docs/enterprise)在其组织中设置 Antigravity。

## 消费者版与企业版

核心产品体验是共享的。相同的 agent harness，相同的核心产品界面（Antigravity 2.0 和 Antigravity CLI），相同的功能。

通过使用其 Google Cloud 凭据登录并接受 [Google Cloud 服务条款](https://cloud.google.com/terms/)，Google Cloud 客户可以在 Antigravity 中使用其 GCP 项目，通过 Gemini Enterprise Agent Platform 进行推理。由此获得 Google Cloud 服务条款的全部益处，包括数据治理保护。具体而言，企业提示词、响应、代码或其他此类遥测不会存储在您的私有环境之外。计费按 Agent Platform 定价以用量消费方式进行，而不是通过 Google AI 订阅。

## 即将推出

这仅仅是开始。在不久的将来，敬请期待：

- Gemini Enterprise 中的 Google Antigravity，包括对各种智能体能力和产品功能的集中管理控制
- 将 Antigravity 扩展和插件支持带入现有 IDE 平台，使企业开发者可以在已使用的 IDE 旁使用 Antigravity 2.0 和 Antigravity CLI，而无需采用另一个 IDE

> **更新（2026 年 8 月）：** Google Antigravity 现已纳入 Gemini
> Enterprise 订阅，并推出全新的 IDE 扩展！请阅读
> [Gemini Enterprise 公告](https://antigravity.google/blog/antigravity-enterprise)和
> [IDE 扩展公告](https://antigravity.google/blog/antigravity-ide-extensions)以了解更多。

我们很高兴与您携手合作，为您的组织推动有意义的成果。
