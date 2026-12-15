---
title: "套餐（Plans）"
linkTitle: "个人套餐与配额"
date: 2026-12-14
originalTitle: "Plans"
sourceUrl: "https://antigravity.google/docs/plans/"
altUrls: ["https://antigravity.google/docs/plans.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：此页套餐适用于个人 Google 账户，不适用于 Google Workspace 账户；Antigravity 对个人账户按源自 Google 服务条款的条款提供，对团队按 Gemini Enterprise 中的 Google Cloud 条款提供。所有套餐的基线配额都包括将 Gemini 模型（含 Gemini 4 Hydrogen）用作核心智能体模型、不限次数的 Tab 补全，以及定时任务和 CLI 等全部产品功能。Google AI Ultra 提供每五小时刷新的最高配额和最高周限额；付费 Google AI Pro 提供高配额并可使用前沿 Gemini 模型及付费档第三方模型；Pro 试用配额更低、模型更有限；免费和 Google AI Plus 用户按周刷新配额并可访问 Gemini 4 Hydrogen。Pro 和 Ultra 可用购买的 AI credits 支付超出基线配额的用量，消耗按标准 Gemini Enterprise 价格计费，并在 App 的 Settings > Models 或 CLI 的 /config 中开关“Enable AI credit overages”。个人账户还可在 App（v2.38.0+）或 CLI 中使用自己的 Google AI Studio Gemini API key；企业或 Workspace 的 BYOK、App 自带端点以及自定义合同组织层级目前不支持。

**保留理由**：列出个人 Google 账户各 AI 套餐的配额刷新周期、模型权益、AI credits 超额计费开关及 BYO Gemini API key 的支持范围与限制。

---

套餐

Google Antigravity 面向个人账户按[条款](https://antigravity.google/terms)提供，这些条款源自 Google 的服务条款；面向团队则按 Gemini Enterprise 中的 Google Cloud 条款提供。要了解更多信息，请参阅 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。

本页的套餐适用于个人 Google 账户。Google Workspace 套餐不包含 Antigravity 套餐或更高的速率限制。如果你使用 Google Workspace 账户，请参阅 [Google Workspace 账户](https://antigravity.google/docs/workspace)了解你的选项。

速率限制和模型可用性因你的 [Google AI](https://one.google.com/about/google-ai-plans/) 套餐而异。有关模型可用性的细分说明，请参阅[模型](https://antigravity.google/docs/models)。

## 基线配额

所有套餐都获得以下基线功能：

*   使用 Gemini 模型（包括 Gemini 4 Hydrogen）作为核心智能体模型
*   不限次数的 Tab 补全
*   访问所有产品功能，例如定时任务和 CLI

**Google AI Ultra** 订阅者获得以下权益：

*   最高、最慷慨的配额，每五小时刷新一次
*   最高的每周速率限制
*   完整访问前沿 Gemini 模型和第三方合作伙伴模型

**付费 Google AI Pro** 订阅者（以及符合条件的优质设备捆绑的试用）获得以下权益：

*   高而慷慨的配额，每五小时刷新一次，直到达到每周限额
*   更高的每周速率限制
*   在你共享的 Gemini 配额内访问前沿 Gemini 模型——包括 Gemini 4 Neon、Gemini 4 Carbon 和 Gemini 4 Hydrogen——外加付费档的第三方模型（可用性请参阅[模型](https://antigravity.google/docs/models)）

**Google AI Pro 试用**订阅者（标准免费试用和促销试用）获得的权益与付费 Google AI Pro 套餐不同：

*   与付费 Google AI Pro 订阅相比，配额权益更低、模型集合更有限（包括 Gemini 4 Hydrogen），并受可用容量限制
*   根据 [Google One 服务条款](https://one.google.com/terms-of-service)，试用和促销权益及使用限制可能与付费订阅不同
*   要立即获得付费 Google AI Pro 配额和完整的模型可用性，请[提交请求](https://one.google.com/support)取消试用并切换到付费套餐（参见[如何升级到付费 Google AI 套餐？](https://antigravity.google/docs/faq#how-do-i-upgrade-to-a-paid-google-ai-plan)）

**免费和 Google AI Plus** 用户（未使用 Google AI Pro 或 Ultra 套餐）获得以下权益：

*   可观的配额，按周刷新
*   每周速率限制
*   访问 Gemini 4 Hydrogen

基线速率限制主要由可用容量决定，其存在是为了防止滥用。在底层，速率限制与智能体完成的工作量相关，而不同提示词的工作量可能不同。因此，当你的任务简单、智能体可以快速完成工作时，你会获得更多提示词次数；而更复杂的任务会消耗更多配额。

本服务的使用限制可能会被修改。这些调整可能是管理系统容量和维持服务稳定性所必需的。

## 超额用量

使用 Google AI Pro 或 Ultra 套餐的用户可以使用[购买的 AI credits](https://one.google.com/ai/credits)（或任何一次性促销额度）来支付超出基线配额的额外超额用量。AI credits 按标准 Gemini Enterprise 消耗定价计费。

一旦你用尽某个模型的基线配额，额度使用由 Antigravity App 中**设置（Settings）** > **模型（Models）**下的**启用 AI credit 超额（Enable AI credit overages）**开关（或者 Antigravity CLI 中 `/config` 里的 **Use AI Credits** 设置）控制：

*   **开启**：当你的模型配额用尽后，Antigravity 会使用你的 AI credits。它总是优先使用你的模型配额，并在配额刷新后切回。
*   **关闭**：Antigravity 不使用 AI credits。请等待基线配额刷新后再继续使用该模型。

你可以在**设置**页面查看各模型的基线配额使用情况。

## 自带 Gemini API key

如果你有个人 Google 账户，你可以使用来自 [Google AI Studio](https://aistudio.google.com/apikey) 的自己的 Gemini API key，按 Gemini Developer API 定价直接为本地对话模型用量计费，而不使用你的 Antigravity 套餐配额：

*   **Antigravity App（桌面端，`v2.38.0+`）**：在**设置** > **模型** > **API Keys** 中添加你的密钥并重新启动应用。仅适用于本地对话和提交信息生成（Gemini 模型）；云端对话和其他功能继续使用你的 Antigravity 套餐。设置步骤和限制请参阅[自带 Gemini API key](https://antigravity.google/docs/models#bring-your-own-gemini-api-key)。
*   **Antigravity CLI**：配置 `modelProvider: "gemini"` 和 `GEMINI_API_KEY`。请参阅[使用 Gemini API key](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key)。

个人 Gemini API key 不支持用于 Google Workspace、[Gemini Enterprise](https://antigravity.google/docs/enterprise) 或托管企业账户。

## 其他

目前不支持以下选项：

*   面向企业或 Google Workspace 账户、第三方模型提供商或云端对话的自带密钥（BYOK）
*   Antigravity App 中的自带端点（自定义 Gemini 兼容端点仅在 [Antigravity CLI](https://antigravity.google/docs/install?tab=cli#point-the-cli-to-a-custom-endpoint) 中受支持）
*   通过自定义合同提供的组织层级
