---
title: "企业认证"
linkTitle: "企业认证"
date: 2026-12-16
originalTitle: "Enterprise authentication"
sourceUrl: "https://antigravity.google/docs/business/authentication/"
altUrls: ["https://antigravity.google/docs/business/authentication.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 在其支持商业客户的客户端上使用统一认证层：Antigravity App、Antigravity CLI（agy）和 IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains IDEs、Android Studio、Zed、Xcode）受支持，Antigravity Web（Gemini Enterprise 账户不支持）和独立 Antigravity IDE（仅个人 Google 账户）不受支持。Workforce Identity Federation（BYOID）和 Application Default Credentials（ADC）适用于 Google Cloud 托管的 Gemini Enterprise 与 Google Cloud project 部署，Gemini Team plans、Google Workspace pay-as-you-go 和 Gemini Admin Console 部署使用 Continue with Google。文档列出 Google Cloud SSO、BYOID/WIF、ADC（无头）和 API key 四种认证方式及各自步骤：ADC 可用 gcloud auth application-default login --project YOUR_PROJECT_ID 生成凭据，CLI 需设置 AGY_ADC_AUTH=true，App 需设置 enableAdc 为 true；API key 支持 Python SDK 的 vertex=True 与 api_key 及 CLI 的 GEMINI_API_KEY。还说明 ADC 解析项目 ID 与位置（global、us、eu）的顺序，以及切换套餐和 CLI 项目默认值的保存位置 ~/.gemini/antigravity-cli/settings.json。

**保留理由**：给出各客户端对商业账户的支持范围和四种企业认证方式的具体命令与配置项（如 AGY_ADC_AUTH、enableAdc、ADC 项目与位置解析顺序），其他资料少有集中说明。

---

企业认证

Antigravity 在其支持商业客户的客户端上使用统一的认证层：

*   **支持**：**[Antigravity App](https://antigravity.google/docs/getting-started)**、**[Antigravity CLI（`agy`）](https://antigravity.google/docs/install?tab=cli)** 和 **[Antigravity IDE 扩展](https://antigravity.google/docs/ide/extensions)**（VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 和 Xcode）。
*   **不支持**：Antigravity Web（**Gemini Enterprise** 账户不支持）和独立的 Antigravity IDE（仅限个人 Google 账户）。

部署范围

**员工身份联合（Workforce Identity Federation，BYOID）**和**应用默认凭据（Application Default Credentials，ADC）**适用于 **Google Cloud 托管的** [Gemini Enterprise](https://antigravity.google/docs/enterprise) 和 [Google Cloud 项目](https://antigravity.google/docs/gemini-api)部署。**[Gemini Team 计划](https://antigravity.google/docs/teams)**、**[Google Workspace 按量付费](https://antigravity.google/docs/workspace)**和 **Gemini Admin Console** 部署使用 **Continue with Google**（Google Workspace / Cloud Identity SSO）。

## 选择认证方式

选择下方与你所在组织的身份设置相匹配的标签页：

### Google Cloud 单点登录（SSO）

#### 使用 Google Cloud SSO 登录

为 [Google Workspace 按量付费](https://antigravity.google/docs/workspace)、[Gemini Enterprise 许可证](https://antigravity.google/docs/enterprise)和 [Google Cloud 项目按量付费（Pay As You Go）](https://antigravity.google/docs/gemini-api)使用统一的 Google 登录：

1.  **在你的客户端中开始登录**
    
    *   **Antigravity App**：点击 **Continue with Google**。
    *   **Antigravity CLI（`agy`）**：运行 `agy` 并选择 **Continue with Google**（如果要切换账户，请先运行 `/logout`）。在较早的 CLI 版本中，选择 **Use a Google Cloud project** → **Continue with Google Cloud**。
    *   **IDE 扩展**：点击 **Sign In**（如果出现提示，选择 **Sign in with Gemini Enterprise**）。
    
    ![Antigravity App 中的 Welcome to Antigravity 屏幕，显示 Continue with Google 按钮和 Use enterprise SSO (Workforce Identity Federation) 选项](images/img-01-804b29.png)
    
2.  **在浏览器中完成认证**
    
    使用你的工作账户或 Google Workspace 账户完成登录。
    
3.  **选择你的计划或 Google Cloud 项目**
    
    如果你的账户只有一个商业计划（例如 [Workspace 按量付费](https://antigravity.google/docs/workspace)），Antigravity 会自动选择它。
    
    当有多个选项可用时，会打开 **Select plan**，让你选择本次会话的计费方式，然后点击 **Next**：
    
    *   **Your plans**：从你的组织选择一个已分配的计划：
        *   **Google Workspace 或 Gemini Admin Console**：列为 **`<Tier name> for <Organization>`**（例如 **Google Workspace Business Standard for acme.com**、**Gemini Enterprise Standard for acme.com** 或 **Google AI Expanded Access for acme.com**）。
        *   **Google Cloud 控制台**：列为 **Gemini Enterprise <Edition> - <project-id>**，并带有 **Location: Global**、**United States** 或 **Europe**。
    *   **Use a Google Cloud project ID**（CLI 中为 **Other billing options**）：直接连接 Google Cloud 项目：
        *   **Gemini Enterprise**：输入你的 **Google Cloud Project ID** 和位置（**Global**、**United States** 或 **Europe**——CLI 中为 `global`、`us` 或 `eu`），以在该项目上发现或自行分配许可证。
        *   **Gemini 平台 API**（CLI 中为 **Pay As You Go**）：输入你的 **Google Cloud Project ID** 并选择多区域（**Global**、**United States** 或 **Europe**），无需 Gemini Enterprise 许可证即可按 token 付费。
    
    ![Antigravity App 中的 Select plan 屏幕，显示 Your plans 下已选中 Google Workspace Business Standard for acme.com (Managed by acme.com)，旁边有 Gemini Enterprise Plus - acme-cloud-prod (Location: Global) 和 Other plan options](images/img-02-2fe763.png)
    

注意

*   **稍后切换计划**：在 Antigravity App 中打开 **Settings > Account**，点击 **Your plan** 旁边的 **Manage**。
*   **CLI 项目默认值**：CLI 会在 `~/.gemini/antigravity-cli/settings.json` 中的 [`gcp`](https://antigravity.google/docs/settings?tab=cli#custommodelsconfig-and-gcp) 下保存你选择的项目和位置。在 CLI 中运行 `/logout` 并重新登录，以更改项目或区域。

### BYOID 与 WIF

#### 使用自带身份（Workforce Identity Federation）登录

当你的组织通过 Okta、Microsoft Entra ID 或 Ping Identity 等外部身份提供商进行认证时，请使用 Workforce Identity Federation（WIF）：

BYOID / WIF 跳过「Continue with Google」

如果你的组织通过外部身份提供商进行认证，**不要**选择 **Continue with Google**——该按钮仅适用于标准 Google Workspace、Google Cloud 或 Cloud Identity 账户，可能会将你导向错误的租户或触发 `PERMISSION_DENIED` 错误。请改为在 App 中展开 **Use enterprise SSO (Workforce Identity Federation)**（或在 CLI 中选择 **Use Advanced SSO**）。

1.  **打开企业 SSO 选项**
    
    *   **Antigravity App**：在欢迎屏幕上点击 **Use enterprise SSO (Workforce Identity Federation)**。
    *   **Antigravity CLI（`agy`）**：选择 **Use Advanced SSO**。
2.  **输入你的 Workforce Identity Federation URL**
    
    将管理员提供的登录 URL 或提供商路径粘贴到 **Workforce Identity Federation URL**（CLI 中为 **SSO Endpoint**）：
    
    *   完整 URL：`https://auth.cloud.google/signin/locations/global/workforcePools/POOL_ID/providers/PROVIDER_ID`
    *   提供商路径：`locations/global/workforcePools/POOL_ID/providers/PROVIDER_ID`
    
    点击 **Sign in with SSO**（或在 CLI 中按 Enter）。
    
    ![Antigravity App 中的 Welcome to Antigravity 屏幕，Use enterprise SSO (Workforce Identity Federation) 已展开，显示在 Sign in with SSO 按钮上方输入的 Workforce Identity Federation URL](images/img-03-8ac2eb.png)
    
3.  **通过你的身份提供商完成认证**
    
    在浏览器中完成联合登录。
    
4.  **确认你的计划**
    
    在 **Select plan** 上，从 **Your plans** 下选择已分配的许可证——或选择 **Use a Google Cloud project ID** 连接 **Gemini Enterprise** 或 **Gemini 平台 API** 项目（**Global**、**United States** 或 **Europe**）——然后点击 **Next**。
    

注意

*   如果你的电子邮件地址存在于多个身份提供商中，请使用与你的 Gemini Enterprise 许可证绑定的身份登录。
*   Android Studio 不支持第三方 Workforce Identity Federation 提供商。请改用 VS Code、JetBrains IDE、Antigravity App 或 Antigravity CLI。

### ADC（无头模式）

#### 使用应用默认凭据（ADC）进行认证

对于远程服务器、容器和无头工作流，使用 Google Cloud [应用默认凭据](https://docs.cloud.google.com/docs/authentication/application-default-credentials)进行认证：

1.  **为你的项目生成本地凭据**
    
    ```bash
    gcloud auth application-default login --project YOUR_PROJECT_ID
    ```
    
2.  **验证你的凭据文件**
    
    在 Linux 和 macOS 上，确认 `~/.config/gcloud/application_default_credentials.json` 存在。
    
3.  **在你的客户端上启用 ADC**
    
    *   **Antigravity CLI（`agy`）**：在运行 `agy` 之前导出 `AGY_ADC_AUTH=true`（运行 `unset AGY_ADC_AUTH` 退出 ADC 模式）：
        
        ```bash
        export AGY_ADC_AUTH=true
        export GOOGLE_CLOUD_LOCATION="global" # or "us" / "eu"
        agy
        ```
        
    *   **Antigravity App**：使用 `AGY_ADC_AUTH=true` 启动，或在 `~/.gemini/config/config.json` 中设置 `"enableAdc": true`：
        
        ```json
        {
          "userSettings": {
            "enableAdc": true
          }
        }
        ```
        

**ADC 如何解析项目和位置：**

*   **项目 ID**：按以下顺序读取：(1) ADC JSON 文件中的 `quota_project_id`，(2) `GOOGLE_CLOUD_QUOTA_PROJECT`（CLI），或 (3) GCE/Cloud Run 元数据服务器（用于服务账户）。
*   **位置**：从 `GOOGLE_CLOUD_LOCATION`（CLI）或 `application_default_credentials.json` 中的 `"location"`（Antigravity App，例如 `"location": "us"`）读取，默认为 `global`。

### API 密钥

#### 使用 API 密钥进行认证（Python SDK 和 CLI）

适用于没有浏览器登录的 CI/CD 流水线、脚本和 SDK 应用：

*   **Agent Platform API 密钥（[Python SDK](https://antigravity.google/docs/sdk/overview)）**：使用[获取 Google Cloud API 密钥](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode)创建密钥（Workspace 账户：选择 **I’m an existing Google Cloud user with a billing account**），并将 `vertex=True` 与 `api_key` 一起传入：
    
    ```python
    from google.antigravity import Agent, LocalAgentConfig
    
    config = LocalAgentConfig(
        vertex=True,
        api_key="YOUR_AGENT_PLATFORM_API_KEY",
    )
    ```
    
*   **Gemini API 密钥（Antigravity CLI 和 Python SDK）**：在 `~/.gemini/antigravity-cli/settings.json` 中设置 `"modelProvider": "gemini"` 并导出 `GEMINI_API_KEY`（可选地再设置 `GOOGLE_GEMINI_BASE_URL` 以使用自定义端点）：
    
    ```bash
    export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
    agy
    ```
    

完整详情请参见[按量付费与 API 密钥](https://antigravity.google/docs/gemini-api#option-2-create-and-use-an-api-key)和[认证](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key)。

## 后续步骤

[管理员管控与安全](https://antigravity.google/docs/business/security)为文件访问、沙箱、MCP、浏览器使用和多智能体命令配置集中式 Gemini Enterprise 策略。

[故障排查](https://antigravity.google/docs/business/troubleshooting)解决许可证缺失、服务代理错误和区域 PSC TLS 问题。
