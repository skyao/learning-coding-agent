---
title: "Gemini API 接入与计费"
linkTitle: "Gemini API 接入"
date: 2026-12-16
originalTitle: "Gemini API"
sourceUrl: "https://antigravity.google/docs/gemini-api/"
altUrls: ["https://antigravity.google/docs/gemini-api.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 可通过 Gemini API 按 token 付费使用，无席位费（$0 seat fees），也不需要 Gemini Enterprise 许可。文档给出两条路径：Google Cloud 的 Gemini Platform API 面向 Antigravity App、CLI、IDE 扩展和 Python SDK，账单记到 Cloud Billing 账户；Google AI Studio 的 Gemini API key 面向 Antigravity App 本地对话、CLI 和 Python SDK，无需 Google Cloud 项目。路径一需要项目所有者启用 `aiplatform.googleapis.com` 并授予 Agent Platform User（`roles/aiplatform.user`）角色，然后通过 App、CLI 或 ADC 登录并选择 `global`、`us` 或 `eu` 区域。路径二在 CLI 中需把 `~/.gemini/antigravity-cli/settings.json` 的 `modelProvider` 设为 `gemini` 并导出 `GEMINI_API_KEY`，也可用 `GOOGLE_GEMINI_BASE_URL` 指向自定义端点。文档列出权限被拒、区域不支持模型和 Claude 模型不显示等排查项。

**保留理由**：对比 Google Cloud 项目（Gemini Platform API）与 Google AI Studio API key 两种按量付费接入方式，并给出各自的权限、区域、环境变量与 SDK 配置细节和故障排查表。

---

Gemini API

只为你消耗的 token 付费——**$0 席位费（seat fees）**，且无需 Gemini Enterprise 许可证——与 **[Plans and pricing 页面中的 API key 标签页](https://antigravity.google/pricing?tab=api)** 一致。选择适合你计费设置的路径：

Gemini Platform API（Google Cloud）

在 [Google Cloud 服务条款](https://cloud.google.com/terms)下连接 Google Cloud 项目或 Cloud API key。

*   **适用界面**：Antigravity App、CLI、[IDE 扩展](https://antigravity.google/docs/ide/extensions)和 [Python SDK](https://antigravity.google/docs/sdk/overview)（ADC 或 Cloud API key）。
*   **计费**：通过 `aiplatform.googleapis.com` 计入你的 Cloud Billing 账户。
*   **最适合**：需要区域端点（`global`、`us`、`eu`）、关闭遥测以及 Model Garden 合作伙伴模型（Claude）的团队。

[连接 Google Cloud 项目 →](#option-1-connect-a-google-cloud-project)

Gemini API（Google AI Studio）

使用个人 Gemini API key，通过 Google AI Studio 按 Gemini API 费率按 token 计费。

*   **适用界面**：Antigravity App（本地对话）、CLI 和 [Python SDK](https://antigravity.google/docs/sdk/overview)。
*   **计费**：Google AI Studio 中的按量付费 token 费率——无需 Google Cloud 项目。
*   **最适合**：个人开发者、快速原型开发、CI/CD 流水线，以及无头 CLI 或 SDK 脚本。

[创建并使用 API key →](#option-2-create-and-use-an-api-key)

正在使用 Google Workspace、Gemini Team 套餐或 Gemini Enterprise？

*   **零 GCP 的团队或 Workspace 计费**：选择 **[Gemini Team 套餐](https://antigravity.google/docs/teams)**（Standard 或 Premium，最多 200 个席位），或在 [支持区域](https://antigravity.google/docs/faq#business-and-workspace-regional-availability)的 Gemini Admin Console 中开启带共享预付费额度的 **[Google Workspace 按量付费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)**——无需 Google Cloud 项目。
*   **集中式企业控制或池化配额**：部署 **[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)**（Standard、Plus 或 Pay-as-you-go）。

* * *

## 选项 1：连接 Google Cloud 项目

使用 Google Cloud 项目时，Antigravity 会将请求直接路由到你项目中的 **Gemini Platform API**（`aiplatform.googleapis.com`）。遥测处于关闭状态，你的提示和代码不会被用于训练模型，合作伙伴模型（Anthropic Claude）在 Model Garden 中启用后会自动显示。

### 设置你的 Google Cloud 项目

项目所有者或管理员在 [Google Cloud 控制台](https://console.cloud.google.com)中完成一次以下步骤：

1.  **选择或创建项目**：选择现有项目或[创建新项目](https://console.cloud.google.com/projectselector2)。
2.  **验证 Cloud Billing**：将项目关联到活跃的 [Cloud Billing 账户](https://console.cloud.google.com/billing)，并可选地配置[预算支出提醒](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps)。
3.  **启用 API**：在项目上启用 [Gemini Platform API（`aiplatform.googleapis.com`）](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com)。
4.  **授予 IAM 访问权限**：为每位开发者授予项目上的 **Agent Platform User**（`roles/aiplatform.user`）角色（或任何包含 `aiplatform.endpoints.predict` 的自定义角色）。
5.  **启用合作伙伴模型（可选）**：要使用 Anthropic Claude 模型，请为你的项目[在 Model Garden 中启用它们](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models)。

### 使用你的项目登录

需要 Antigravity App `v2.31.0+`、Antigravity CLI `v1.4.11+` 或当前的 [IDE 扩展](https://antigravity.google/docs/ide/extensions)。

### Antigravity App

1.  **登录 Antigravity App**
    
    点击 **Continue with Google** 并在浏览器中完成身份验证。
    
    *   已经登录？打开 **Settings > Account**，点击 **Your plan** 旁边的 **Manage**。
2.  **打开 Google Cloud 项目计费**
    
    在 **Select plan** 上点击 **Use a Google Cloud project ID**，然后选择 **Gemini platform API**。
    
3.  **选择项目和区域（多区域）**
    
    *   **Provide Google Cloud Project**：选择或输入你的 **Project ID**（不是项目显示名称）。
    *   **Choose Region**：选择 **Global**、**United States** 或 **Europe**（此处不使用 `us-central1` 这样的单区域 GCP 区域）。
    *   点击 **Next**。
    
    ![Antigravity App 中选择 Gemini platform API 时的 Use a Google Cloud project ID 界面，显示 Provide Google Cloud Project 设为 acme-cloud-prod，Choose Region 选项为 Global、United States 和 Europe](images/img-01-154af2.png)

### Antigravity CLI

1.  **开始全新登录**
    
    运行 `agy`（如果你已经登录，请先运行 `/logout`）。
    
2.  **选择 Pay As You Go**
    
    *   选择 **Continue with Google** 并在浏览器中完成登录。
    *   选择 **Other billing options** → **Pay As You Go**。_（在较早的 CLI 版本中，选择 **Use a Google Cloud project** → **Continue with Google Cloud** → **Pay As You Go**。）_
3.  **输入项目和区域**
    
    输入你的 **Google Cloud Project ID**，并选择 `global`、`us` 或 `eu`。

### 无头（ADC）与 SDK

对于自动化服务器、容器或 Python SDK，请使用 [Application Default Credentials](https://antigravity.google/docs/business/authentication#application-default-credentials-adc) 进行身份验证：

```bash
gcloud auth application-default login --project YOUR_PROJECT_ID
export AGY_ADC_AUTH=true
agy
```

在 **[Antigravity Python SDK](https://antigravity.google/docs/sdk/overview)** 中，传入 `vertex=True` 以及你的项目和位置：

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    project="your-google-cloud-project",
    location="global",  # or "us" / "eu" (or a regional endpoint)
)
```

之后要切换到其他项目或区域，请在 Antigravity App 中打开 **Settings > Account > Manage**（或在 Antigravity CLI 中运行 `/logout` 并重新登录）。

* * *

## 选项 2：创建并使用 API key

当你希望使用基于 key 的身份验证，而不使用浏览器 OAuth 或本地 `gcloud` 凭据时，为你的目标界面创建 API key：

### Agent Platform API key（Python SDK）

直接从 **[Antigravity Python SDK](https://antigravity.google/docs/sdk/overview)** 使用 Google Cloud API key 访问 Gemini Platform API：

1.  **创建 Agent Platform API key**：按照 Google Cloud 文档中的 [获取 Google Cloud API key](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode) 操作：
    *   **个人 `@gmail.com` 账号**：你可以创建 **Express Mode** API key，无需设置项目即可快速接入。
    *   **Google Workspace 或现有 Google Cloud 账号**：在该页面上选择 **I’m an existing Google Cloud user with a billing account**，以创建绑定到你项目的标准 Google Cloud API key。
2.  **将 key 传给 `LocalAgentConfig`，并设置 `vertex=True`**：
    
    ```python
    from google.antigravity import Agent, LocalAgentConfig
    
    config = LocalAgentConfig(
        vertex=True,
        api_key="YOUR_AGENT_PLATFORM_API_KEY",
    )
    
    async with Agent(config) as agent:
        response = await agent.chat("Summarize the architecture of this repo.")
        print(await response.text())
    ```
    

提示

在 Agent Platform Express Mode 中发送的请求指向无项目端点，不会在 Cloud Logging 中生成客户可访问的 Data Access（`DATA_READ`）审计日志。如需区域数据驻留、VPC Service Controls 或 Cloud Audit Logs，请改用[标准模式（`project` + `location` 配合 ADC）](#option-1-connect-a-google-cloud-project)。

正在使用个人 Google 账号？

个人 Google 账号也可以使用来自 Google AI Studio 的个人 Gemini API key 运行 Gemini 模型，按 Gemini API 定价计费——可以在桌面 [Antigravity App](https://antigravity.google/docs/models#bring-your-own-gemini-api-key)（`v2.38.0+`，用于本地对话）中，也可以在 [Antigravity CLI](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key) 中。

### Gemini API key（CLI 与 Python SDK）

**Antigravity CLI（`agy`）** 和 **Python SDK** 也可以直接针对 **Gemini API key**（或自定义的 Gemini 兼容网关）运行：

1.  **创建 Gemini API key**：在 [Google AI Studio](https://aistudio.google.com/app/api-keys) 中生成 key。
2.  **配置 Antigravity CLI（`agy`）**：
    *   在 `~/.gemini/antigravity-cli/settings.json` 中选择启用直接的 Gemini API 后端 _（仅导出 `GEMINI_API_KEY` 而不设置 `modelProvider` 会保留默认的账号登录）_：
        
        ```json
        {
          "modelProvider": "gemini"
        }
        ```
        
    *   导出 `GEMINI_API_KEY`（CLI 读取 `GEMINI_API_KEY`，而不是 `GOOGLE_API_KEY`）并启动 `agy`：
        
        ```bash
        export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
        agy
        ```
        
    *   _（可选）_ 要通过自定义 Gemini 兼容端点或企业 LLM 代理转发请求，还需导出 `GOOGLE_GEMINI_BASE_URL="https://your-endpoint.example.com"`。
3.  **或在 Python SDK 中使用**：导出 `GEMINI_API_KEY` 并以默认设置初始化 `LocalAgentConfig()`。

完整的 CLI 问题排查（例如恢复到账号登录），请参阅 [身份验证 — 使用 Gemini API key](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key)。

* * *

## 问题排查

*   **权限 `aiplatform.endpoints.predict` 被拒绝**：请项目管理员在项目上为你的账号授予 **Agent Platform User**（`roles/aiplatform.user`）IAM 角色，并确认已启用 Cloud Billing 和 `aiplatform.googleapis.com`。
*   **所选模型在所选位置不受支持**：某些预览模型和图像生成仅在 `global` 中可用。请注销并重新登录时选择 `global`，或选择其他模型。请参考[区域端点](https://antigravity.google/docs/business/networking#regional-endpoints)。
*   **Anthropic Claude 模型未出现**：Antigravity 只显示已为你的项目启用的合作伙伴模型。请在 [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models) 中启用它们。

## 相关页面

[Google Workspace 账号](https://antigravity.google/docs/workspace)在 Gemini Admin Console 中启用带共享预付费额度的 Workspace 按量付费——无需 Google Cloud 项目。

[Gemini Team 套餐](https://antigravity.google/docs/teams)订阅 Gemini Team Standard 或 Team Premium（最多 200 个席位），每用户用量与 Gemini 智能体共享。

[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)添加池化团队配额、集中式管理员控制和 Google Cloud 合规治理。
