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
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：在 Pay As You Go 计费模式下，Antigravity 把请求发送到自有 Google Cloud 项目中的 Gemini Enterprise Agent Platform，按所使用 token 计费，费用计入项目 Cloud Billing 账户并适用 Agent Platform 生成式 AI 定价，不需要 Gemini Enterprise 许可证。该模式与 Gemini Enterprise Pay-as-you-go 版不同，后者是登录时在 Subscription 下选择的 Gemini Enterprise 许可证。管理员需一次性配置项目：启用 Cloud Billing、启用 Gemini Enterprise API（aiplatform.googleapis.com）、为每位开发者授予 Agent Platform User（roles/aiplatform.user）角色，可选在 Model Garden 启用 Anthropic Claude 模型。使用前需 Antigravity App v2.31.0 或更高版本，或 Antigravity CLI v1.4.11 或更高版本，登录时选择 Pay As You Go、输入项目 ID 并选择 Global、United States 或 Europe 区域。该模式没有包含的配额，适用 Google Cloud 服务条款，Antigravity 不收集遥测数据。

**保留理由**：说明不购买 Gemini Enterprise 许可证、使用自有 Cloud 项目按 token 计费的独立计费模式，以及 API 启用、IAM 角色、最低版本和区域选择等配置步骤。

---

使用 Google Cloud 项目按量付费（Pay as you go）

使用**按量付费（Pay As You Go）**计费模式时，Antigravity 会把请求发送到你自己 Google Cloud 项目中的 Gemini Enterprise Agent Platform。你只需为使用的 token 付费，费用按 [Agent Platform 生成式 AI 定价](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing)计入该项目的 Cloud Billing 账户。你不需要 Gemini Enterprise 许可证。

你使用有权访问该项目的 Google 账号登录，例如你的 [Google Workspace 账户](https://antigravity.google/docs/workspace)。

与 Gemini Enterprise Pay-as-you-go 版不同

Gemini Enterprise Pay-as-you-go 版是一种 Gemini Enterprise 许可证，你在登录时在**订阅（Subscription）**下选择它。如果你的组织使用 Gemini Enterprise，请改为参阅 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。

## 预期情况

*   **定价**：你为每个请求支付 API 定价，而不是固定订阅费，且不包含配额。
*   **条款**：用量受 Google Cloud 服务条款约束，Antigravity 不收集遥测数据。
*   **模型**：Anthropic Claude 模型仅在你的项目启用了它们时才可用。Antigravity 会隐藏你的项目无法访问的合作伙伴模型。

## 设置你的 Google Cloud 项目

项目所有者或管理员完成一次以下步骤。你可以使用与 Antigravity 相同的账号登录 [Google Cloud 控制台](https://console.cloud.google.com)。

1.  **选择或创建项目**：选择一个现有的 Google Cloud 项目或[创建一个新项目](https://console.cloud.google.com/projectselector2)。
2.  **开启计费**：确保该项目已关联到有效的 [Cloud Billing 账户](https://console.cloud.google.com/billing)。
3.  **启用 API**：在项目中启用 [Gemini Enterprise API](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com)（`aiplatform.googleapis.com`）。
4.  **授予访问权限**：为每位开发者授予该项目的 **Agent Platform User**（`roles/aiplatform.user`）IAM 角色，或其他包含 `aiplatform.endpoints.predict` 权限的角色。
5.  **启用合作伙伴模型（可选）**：要使用 Anthropic Claude 模型，请在 [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models) 中为你的项目启用它们。

## 使用你的项目登录

使用 Antigravity App `v2.31.0` 或更高版本，或 Antigravity CLI `v1.4.11` 或更高版本。

### Antigravity App

1.  启动 Antigravity App 并选择**使用企业账户（Use Business Account）**。如果你之前登录过，请先选择**其他登录选项（Other sign-in options）**。
2.  选择**使用 Google Cloud 继续（Continue with Google Cloud）**，并在浏览器中用你的账号登录。
3.  在**选择计费模型（Select Billing Model）**中，选择**按量付费（Pay As You Go）**。
4.  在**提供 Google Cloud 项目（Provide Google Cloud Project）**中，输入你的项目 ID。
5.  在**选择区域（Choose Region）**中，选择 **Global**、**United States** 或 **Europe**。

### Antigravity CLI

1.  运行 `agy`。如果你已经登录，请先运行 `/logout`。
2.  在**选择登录方式（Select login method）**中，选择**使用 Google Cloud 项目（Use a Google Cloud project）**。
3.  选择**使用 Google Cloud 继续（Continue with Google Cloud）**，并在浏览器中用你的账号登录。
4.  在**选择计费模型（Select billing model）**中，选择**按量付费（Pay As You Go）**。
5.  输入你的项目 ID，然后选择区域：`global`、`us` 或 `eu`。

之后要切换到其他项目或区域，请退出登录并重新登录。对于无头环境，你可以改用[应用默认凭据](https://antigravity.google/docs/enterprise#application-default-credentials-adc)进行身份验证。

使用个人 Google 账号？

个人 Google 账号也可以使用来自 Google AI Studio 的个人 Gemini API key 运行 Gemini 模型，按 Gemini API 定价计费——无论是在桌面端 [Antigravity App](https://antigravity.google/docs/models#bring-your-own-gemini-api-key)（`v2.38.0+`，用于本地对话）还是在 [Antigravity CLI](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key) 中。

## 故障排查

*   **权限 `aiplatform.endpoints.predict` 被拒绝**：你的账号没有访问该项目中 Agent Platform 的权限。请让项目管理员授予你 **Agent Platform User**（`roles/aiplatform.user`）角色，并检查计费和 Gemini Enterprise API 是否已开启。请参阅[设置你的 Google Cloud 项目](#set-up-your-google-cloud-project)。
*   **所选模型在所选位置不受支持**：某些模型并非在每个区域都可用。请退出登录并以其他区域重新登录，或选择其他模型。请参阅[区域端点](https://antigravity.google/docs/enterprise#regional-endpoints)。
*   **缺少 Claude 模型**：Antigravity 只显示你的项目可以访问的合作伙伴模型。请在 [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models) 中为你的项目启用该模型。

## 相关页面

[Google Workspace 账户](https://antigravity.google/docs/workspace) 比较个人 Google 账户、Pay As You Go 和 Gemini Enterprise 在 Workspace 账户下的区别。

[Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise) Gemini Enterprise 许可证、管理员设置、BYOID 和网络要求。
