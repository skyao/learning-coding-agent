---
title: "Gemini Enterprise 中的 Antigravity"
linkTitle: "Gemini 企业版"
date: 2026-12-14
originalTitle: "Antigravity in Gemini Enterprise"
sourceUrl: "https://antigravity.google/docs/enterprise/"
altUrls: ["https://antigravity.google/docs/enterprise.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格, 商业与规模]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：在组织内的 Google Cloud 基础设施中托管模型部署 Antigravity 时，可集成 Gemini Enterprise，每个会话都在 Google Cloud 企业安全控制、数据驻留保证和 Google Cloud 服务条款下运行。支持 Antigravity App、Antigravity CLI 以及 Visual Studio Code、Visual Studio、JetBrains、Android Studio、Zed、Xcode、Eclipse 等 IDE 扩展，独立 Antigravity IDE 不支持企业部署。连接方式有 Gemini Enterprise Pay-as-you-go（无席位许可，按 Cloud Billing 计费，需 roles/discoveryengine.agentspaceUser IAM 角色）和 Gemini Enterprise Standard 或 Plus 席位许可；登录支持 Google Cloud SSO、BYOID/WIF 和面向无头环境的 ADC。企业模型包括 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen、Orchestrator、Gemini 4 Argon、Gemini 3.8 Flash、Gemini 3.7 Flash、Gemini 3.6 Flash、Gemini 3.1 Pro 及需管理员启用的 Claude Sonnet 5.5、Claude Opus 5.5（四档 thinking level），ADC 下不支持早于 Gemini 3 Flash 的模型。文档还给出 global、us、eu 区域端点、网络白名单与 mTLS 主机、Private Service Connect 配置及常见故障排查。

**保留理由**：提供企业部署所需的许可证类型、SSO/BYOID/ADC 登录流程、企业可用模型清单、区域端点、防火墙白名单与 PSC 要求，是其他资料页没有的企业 IT 配置细节。

---

Gemini Enterprise 中的 Antigravity

要使用直接托管在组织 Google Cloud 基础设施内的模型部署 Google Antigravity，可以与 Gemini Enterprise 集成。每个会话都在 Google Cloud 的企业安全控制、数据驻留保证和 Google Cloud 服务条款下运行。

使用 Google Workspace 账户但没有 Gemini Enterprise？

使用 Workspace 账户时，不需要 Gemini Enterprise 即可使用 Antigravity。要比较其他选项，例如个人 Google 账户或用你自己的 Google Cloud 项目按量付费，请参阅 [Google Workspace 账户](https://antigravity.google/docs/workspace)。

支持的产品：[Antigravity App](https://antigravity.google/product/antigravity-2) [Antigravity CLI](https://antigravity.google/product/antigravity-cli) [Visual Studio Code](https://antigravity.google/docs/ide/extensions/vscode) [Visual Studio](https://antigravity.google/docs/ide/extensions/visual-studio) [JetBrains](https://antigravity.google/docs/ide/extensions/jetbrains) [Android Studio](https://antigravity.google/docs/ide/extensions/android-studio) [Zed](https://antigravity.google/docs/ide/extensions/zed) [Xcode](https://antigravity.google/docs/ide/extensions/xcode) [Eclipse](https://antigravity.google/docs/ide/extensions/eclipse)

说明

Antigravity App、Antigravity CLI 和 Antigravity IDE 扩展支持企业集成。**Antigravity IDE**（独立版）不支持企业部署，旧版 **Gemini Code Assist** IDE 扩展仅支持第一方 Gemini 模型。

[开发者登录与模型](#sign-in-and-license-selection)使用 Google Cloud SSO、Workforce Identity Federation（WIF）或 ADC 登录，并选择企业模型。

[管理员与网络设置](#administrator-setup-guide)预配 Google Cloud 项目、启用第三方模型，并配置防火墙和 mTLS 允许列表。

## 概览与主要优势

你可以通过两种方式将 Antigravity 连接到 Gemini Enterprise：

*   **Gemini Enterprise Pay-as-you-go**：无席位许可。用量计费到与你的 Google Cloud 项目关联的符合条件的 Cloud Billing 账户（账单账户，或带有预付费额度的自助账户），并且每个用户都需要 `roles/discoveryengine.agentspaceUser` Identity and Access Management（IAM）角色。登录时，在 **Subscription** 下将其选为你的许可证。它不同于 **Pay As You Go** 计费模式，后者不需要 Gemini Enterprise 许可证。
*   **Gemini Enterprise Standard 或 Plus 许可证**：使用你的 **Gemini Enterprise Standard** 或 **Gemini Enterprise Plus** 席位许可证连接，即可在 Antigravity App、Antigravity CLI（`agy`）和 Antigravity IDE 扩展中使用包含的第一方配额、受管超额用量和集中式管理控制。无需单独的每用户 Antigravity 许可证。

通过将 Google Antigravity 连接到你的 Google Cloud 项目，你的组织可获得：

企业治理

在现有 Google Cloud 服务条款下运行，并提供集中式管理控制。

数据驻留与安全

满足私有网络（VPC Service Controls）要求。区域数据驻留限制适用于第一方 Gemini 模型；第三方模型推理在 `global`、`us` 和 `eu` 位置运行（不支持国家内区域；请参阅 Anthropic 的[支持的国家和地区](https://www.anthropic.com/supported-countries)）。

## 登录与许可证选择

安装 [Antigravity App](https://antigravity.google/docs/getting-started)、[Antigravity CLI（`agy`）](https://antigravity.google/docs/install?tab=cli) 或受支持的 [IDE 扩展](https://antigravity.google/docs/ide/extensions) 后，选择你组织的身份验证方法以连接到 Gemini Enterprise：

### Google Cloud SSO

#### 登录流程

Google Antigravity 使用单点登录（SSO）流程，会自动检测分配给你的许可证层级：

1.  启动 **Antigravity App**，在 **Antigravity CLI** 中运行 `agy`（或在 `agy` 内运行 `/logout` 切换账户），或打开你的 **[IDE 扩展](https://antigravity.google/docs/ide/extensions)**。
2.  开始企业登录*（受 Google Cloud 服务条款约束）*：在 Antigravity App（或 VS Code、Visual Studio、Eclipse）中选择 **Use Business Account**，或在 CLI 中选择 **Use a Google Cloud project**。*（如果你以前登录过，请先选择 **Other sign-in options**。）* 对于基于 IntelliJ 的 IDE、Android Studio、Zed 或 Xcode，请参阅 [IDE 扩展](https://antigravity.google/docs/ide/extensions#enterprise-teams-and-organizations)。
3.  选择 **Continue with Google Cloud** 并在浏览器中完成身份验证。
4.  在 **Select Billing Model** 中选择 **Subscription**（CLI 中为 **Subscriptions**）。
5.  选择与你的 Google Cloud 项目关联的许可证。如果未列出你的许可证，在 App 中选择 **Other License**，或在 CLI 中选择 **Can’t find your subscription? Enter a Google Cloud project**，通过输入项目 ID 并选择位置（`global`、`us` 或 `eu`）来自行分配许可证。在 CLI 中，你的项目和位置会保存在 `~/.gemini/antigravity-cli/settings.json` 中的 [`gcp`](https://antigravity.google/docs/settings?tab=cli#custommodelsconfig-and-gcp) 下，用于预填以后的登录。

没有 Gemini Enterprise 许可证？

如果要改为用你自己的 Google Cloud 项目按 token 付费，请在步骤 4 中选择 **Pay As You Go**。请参阅[按量付费（Pay As You Go）](https://antigravity.google/docs/pay-as-you-go)。

说明

**数据共享与项目日志记录通知**：你的客户遥测数据和模型交互会直接记录到与所选许可证对应的 Google Cloud 项目。你可以按**每个项目和位置一个许可证**来维护。

### BYOID 与 WIF

#### 配置自带身份（BYOID）

自带身份（Bring Your Own Identity，BYOID）使用 Workforce Identity Federation（WIF）让组织通过外部身份提供商（例如 Okta）进行身份验证，而不是标准 Google 账户：

BYOID / WIF 请跳过「Continue with Google Cloud」

如果你的组织通过外部身份提供商（例如 Okta 或 Microsoft Entra ID）进行身份验证，**不要**选择 **Continue with Google Cloud**。该按钮仅适用于标准 Google Cloud、Google Workspace 或 Cloud Identity 账户，可能会把你路由到错误的租户，或触发 `PERMISSION_DENIED` 错误。请改用 **Use Advanced SSO Config**（App 和 IDE 扩展）或 **Use advanced SSO config**（CLI）。

1.  开始企业登录：在 Antigravity App（或 VS Code、Visual Studio、Eclipse）中选择 **Use Business Account**，或在 CLI 中选择 **Use a Google Cloud project**。*（如果你以前登录过，请先选择 **Other sign-in options**。）* 对于基于 IntelliJ 的 IDE、Android Studio、Zed 或 Xcode，请参阅 [IDE 扩展](https://antigravity.google/docs/ide/extensions#enterprise-teams-and-organizations)。
2.  跳过 **Continue with Google Cloud**。在 **Business Account Sign In** 下，在 App 中展开 **Use Advanced SSO Config**，或在 CLI 中选择 **Use advanced SSO config**。
3.  将管理员提供的 Workforce Identity Provider 资源名称（例如 `locations/global/workforcePools/POOL_ID/providers/PROVIDER_ID`）粘贴到 App 的 **WIF Config** 字段，或 CLI 的 **SSO Endpoint:** 提示符中。
4.  在 App 中点击 **Sign In with SSO**（或在 CLI 中按 Enter），然后在浏览器中通过联合身份提供商完成登录。
5.  如 Google Cloud SSO 步骤所述，选择计费模式和许可证。

说明

如果同一电子邮件地址存在于多个身份提供商中，请使用与你的 Gemini Enterprise 许可证匹配的身份登录。

### ADC（无头）

#### 设置应用默认凭据（ADC）

对于无头环境和自动化终端工作流，Antigravity 在 **Antigravity CLI**、**Antigravity App** 和 **Antigravity IDE** 中支持使用 Google Cloud [应用默认凭据（Application Default Credentials）](https://docs.cloud.google.com/docs/authentication/application-default-credentials)（ADC）进行身份验证。

1.  使用 Google Cloud SDK 为你的项目生成本地应用默认凭据：
    
    ```bash
    gcloud auth application-default login --project {GCP_PROJECT}
    ```
    
2.  确认凭据文件存在（在 Linux 和 macOS 上为 `~/.config/gcloud/application_default_credentials.json`）。
    
3.  为你的客户端启用 ADC：
    
    *   **Antigravity CLI**：在运行 `agy` 之前导出 `AGY_ADC_AUTH=true`（运行 `unset AGY_ADC_AUTH` 注销）：
        
        ```bash
        export AGY_ADC_AUTH=true
        ```
        
    *   **Antigravity App 和 IDE**：从终端以 `AGY_ADC_AUTH=true` 启动，或在 `~/.gemini/config/config.json` 中设置 `"enableAdc": true`：
        
        ```json
        {
          "userSettings": {
            "enableAdc": true
          }
        }
        ```
        

#### ADC 如何解析凭据、项目和位置

*   **凭据**：按[标准 ADC 搜索顺序](https://docs.cloud.google.com/docs/authentication/application-default-credentials#order)解析。
*   **项目 ID**：按以下顺序解析：(1) ADC 文件中的 `quota_project_id`，(2) `GOOGLE_CLOUD_QUOTA_PROJECT` 环境变量*（仅 CLI）*，或 (3) 元数据服务器的项目 ID（用于服务账户）。
*   **位置**：从 `GOOGLE_CLOUD_LOCATION`*（CLI）*或 ADC 文件中的 `location` 字段*（Antigravity App / IDE）*解析，默认值为 `global`。

说明

使用 ADC 进行身份验证时，不支持早于 Gemini 3 Flash 的模型，并且在 `eu` 和 `us` 位置不提供图像生成。

## Gemini Enterprise 中支持的模型

Gemini Enterprise 中的 Antigravity 支持包含的第一方 Gemini 模型和由管理员启用的第三方合作伙伴模型：

| 模型 | CLI / API 标识符 | Enterprise |
| --- | --- | --- |
| ![](images/img-01-75f49e.png)[Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) | `gemini-4-neon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Carbon](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity) | `gemini-4-carbon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Hydrogen](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity) | `gemini-4-hydrogen` | ✅ |
| [Orchestrator](https://antigravity.google/docs/models#orchestrator) | `gemini-pro-orchestrator` | ✅† |
| ![](images/img-01-75f49e.png)[Gemini 4 Argon](https://antigravity.google/blog/gemini-4-argon-in-google-antigravity) | `gemini-4-argon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.8 Flash](https://antigravity.google/blog/gemini-3-8-flash-in-google-antigravity) | `gemini-3.8-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.7 Flash](https://antigravity.google/blog/gemini-3-7-flash-in-google-antigravity) | `gemini-3.7-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.6 Flash](https://antigravity.google/blog/gemini-3-6-flash-in-google-antigravity) | `gemini-3.6-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.1 Pro](https://antigravity.google/blog/gemini-3-1-pro-in-google-antigravity) | `gemini-3.1-pro-preview` | ✅ |
| ![](images/img-02-3765c5.svg)[Claude Sonnet 5.5 (thinking)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-5-5) | `claude-sonnet-5-5-<level>`\* | ✅\*\* |
| ![](images/img-02-3765c5.svg)[Claude Opus 5.5 (thinking)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/opus-5-5) | `claude-opus-5-5-<level>`\* | ✅\*\* |

\* 提供四个思考级别（<level>）：low、medium（默认）、high 和 max（例如 claude-opus-5-5-high 或 claude-sonnet-5-5-max）。

\*\* 第三方合作伙伴模型需要在 Google Cloud Console 中进行[管理员启用](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-third-party-models)，并按 token 消耗计费。第一方 Gemini 模型默认启用，从共享的版本席位额度中扣除（Standard 每月 $10，Plus 每月 $15）。

† 在 Gemini Enterprise 中，Orchestrator 仅运行 Gemini 4 Carbon（High）作为规划模型，搭配 Gemini 4 Hydrogen（High）作为执行模型（要求两个模型都可用）；自定义规划模型和执行模型选择（例如 Gemini 4 Neon 或 Claude 模型）仅在 Google AI Pro 和 Google AI Ultra 上提供。

### 选择模型与思考级别

为你的项目启用后，模型会在管理员启用后不久出现在你的客户端中：

*   **Antigravity App 和 IDE 扩展**：在聊天输入框中打开 **Model picker**，选择你偏好的模型（第三方模型显示在 **Other Models** 下）。**Anthropic Claude Opus 5.5** 和 **Anthropic Claude Sonnet 5.5** 提供四个思考级别——`Low`、`Medium`（默认）、`High` 和 `Max`——每个级别在模型选择器中作为单独条目出现（例如 **Claude Opus 5.5 (High)**）。更高级别让模型在复杂任务上有更多推理空间，但会使用更多 token。
*   **Antigravity CLI（`agy`）**：使用 `--model` 启动会话，或在会话中用 `/model` 斜杠命令切换：
    
    ```bash
    agy --model claude-opus-5-5-medium
    agy --model claude-sonnet-5-5-medium
    ```
    
    你也可以指定基础模型 ID，并使用 `--effort` 标志（或在会话中使用 `/effort`，需要 `agy` `v1.2.11` 或更高版本）设置推理级别（`low`、`medium`、`high`、`xhigh` 或 `max`，取决于模型）：
    
    ```bash
    agy --model claude-opus-5-5 --effort high
    agy --model claude-sonnet-5-5 --effort high
    ```
    
*   **[Orchestrator](https://antigravity.google/docs/models#orchestrator)（`gemini-pro-orchestrator`，仅限 Carbon + Hydrogen）**：当你的账户同时可用 **Gemini 4 Carbon** 和 **Gemini 4 Hydrogen** 时（包括使用[应用默认凭据](#application-default-credentials-adc)时），**Orchestrator** 会在模型选择器中作为单个选项出现（或在 CLI 中运行 `agy --model gemini-pro-orchestrator`）。在 Gemini Enterprise 中，Orchestrator 仅运行 **Gemini 4 Carbon**（`High`）进行规划与审查，搭配 **Gemini 4 Hydrogen**（`High`）进行实现——自定义规划模型和执行模型选择（例如 Gemini 4 Neon 或 Claude 模型）、**Orchestrator Settings** 和 `--effort` 在 Gemini Enterprise 中不可用。

### 架构透明度：混合执行

当你在 Antigravity 中选择 **Anthropic Claude Opus 5.5** 或 **Anthropic Claude Sonnet 5.5** 时，你选择的第三方模型会执行所有主要推理、规划、工具编排和代码生成轮次。

Antigravity 采用混合执行架构：轻量级第一方 Gemini 模型继续在后台运行，以处理高频的客户端协调工作——例如上下文管理和摘要。这些后台模型会消耗第一方 token，可能产生费用。

## 自主工具权限与人在回路控制

在 Antigravity 中，无论使用第一方 Gemini 模型还是管理员启用的第三方 Anthropic 模型（`claude-opus-5-5` 和 `claude-sonnet-5-5`），自主工具执行都支持**人在回路（human-in-the-loop）**确认：

*   **Antigravity App**：保持 **Settings > General > Permission Settings** 中的 **Request Review** 启用（在可用时使用隔离的终端沙箱；在 `v2.38.0` 及更早版本中标记为 **Default**），使非沙箱 shell 命令、外部文件修改和 MCP 工具调用需要开发者明确批准。仅在隔离的开发容器或一次性分支中使用不受限制的自动批准（**Turbo** / **Always proceed**）。
*   **Antigravity CLI（`agy`）**：保持交互式工具权限和 `--sandbox=true` 启用（macOS 上为 `seatbelt`，Linux 上为 `bubblewrap`），或在批准编辑前使用只读计划模式（`--mode plan`）。使用 `/permissions` 或 `/config` 配置策略。

[代理权限](https://antigravity.google/docs/permissions)在 Antigravity App 和 CLI 中配置允许、询问和拒绝规则以及权限预设。

[终端沙箱](https://antigravity.google/docs/sandbox)了解操作系统级沙箱如何隔离 shell 命令和网络访问。

## 管理员设置指南

### Gemini Enterprise 订阅设置

要设置 Gemini Enterprise 订阅、分配用户许可证并配置 IAM 权限（管理员使用 `roles/discoveryengine.agentspaceAdmin`，任何使用 Antigravity 的人（包括管理员）使用 `roles/discoveryengine.agentspaceUser`），请遵循官方的 [Google Cloud 管理员设置指南](https://docs.cloud.google.com/gemini/enterprise/docs/before-you-begin)。有关支持的开发者能力的概览，请参阅 [AI 开发者工具概览](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview)。

为你的区域启用 AI 开发者工具

在 Gemini Enterprise 中，**AI 开发者工具可能默认处于禁用状态**（例如在现有订阅或额外区域中），并且必须为预配你订阅的特定区域（`global`、`us` 或 `eu`）启用。管理员必须进入 Google Cloud Console 中的 **Gemini Enterprise > Settings > AI developer tools**，选择目标区域，并打开 **AI developer tools** 开关（这也会启用所需的 `discoveryengine.googleapis.com` 和 `businessaicode.googleapis.com` API）。分步说明请参阅[打开 AI 开发者工具](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-ai-developer-tools)。

[Gemini Enterprise 设置指南](https://docs.cloud.google.com/gemini/enterprise/docs/before-you-begin)

### Google Cloud 项目与 API 设置

初次使用 Gemini Enterprise Agent Platform？

如果你是首次通过 API 连接的新客户，需要 API 密钥进行身份验证。请先访问 [API 密钥快速入门指南](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode)创建密钥。

完成以下步骤以预配 Google Cloud 项目并启用 API 访问：

1.  **选择或创建 Google Cloud 项目**：选择现有项目，或为你团队的 Antigravity 工作负载创建专用项目。
    
    说明
    
    **切换项目说明**：要切换到不同的 Google Cloud 项目或位置，请从 Antigravity CLI 或 Antigravity App 注销，然后重新登录以选择新的项目或区域。
    
    [前往 GCP 项目选择器](https://console.cloud.google.com/projectselector2)
2.  **验证 Cloud Billing**：确保所选 Google Cloud 项目已启用 Cloud Billing。你可以在 Google Cloud Console 中检查项目的计费状态。
    
    [打开 Google Cloud Billing 控制台](https://console.cloud.google.com/billing)
3.  **启用 API**：启用 Gemini Enterprise API（`aiplatform.googleapis.com`），以允许 Antigravity 客户端连接到你的项目的模型端点。
    
    [在 Cloud Console 中启用 API](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com)
4.  **启用第三方合作伙伴模型（可选）**：要允许开发者使用 **Anthropic Claude Opus 5.5** 或 **Anthropic Claude Sonnet 5.5**，请在 Google Cloud Console 的 **Gemini Enterprise > Settings > AI developer tools** 中[启用第三方模型](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-third-party-models)。
    

## 区域端点与网络允许列表

### 区域端点

Antigravity CLI、Antigravity App 和 IDE 扩展支持多区域部署端点，以满足区域数据驻留要求：

| 区域 | 位置 ID | 支持的能力 |
| --- | --- | --- |
| **Global** | `global` | 文本生成、代码推断、多模态、图像生成 |
| **US**（多区域） | `us` | 文本生成、代码推断、多模态 |
| **EU**（多区域） | `eu` | 文本生成、代码推断、多模态 |

说明

图像生成能力目前仅在 **`global`** 部署端点上提供。

完整端点规范请参阅[部署端点文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations#global)。

### 网络允许列表与 mTLS 端点

如果你的组织使用企业防火墙、代理或上下文感知访问规则限制开发者的出站流量，请为 Antigravity App、Antigravity CLI（`agy`）和 Antigravity for IDEs 在 TCP 端口 `443` 上允许以下端点：

| 服务与协议 | 允许的主机名（TCP 端口 443） |
| --- | --- |
| **AI Developer Tools Orchestration — Global, US, EU**（标准 HTTPS） | `businessaicode.googleapis.com`  
`businessaicode.us.rep.googleapis.com`  
`businessaicode.eu.rep.googleapis.com` |
| **AI Developer Tools Orchestration**（双向 TLS） | `businessaicode.mtls.googleapis.com` |
| **Vertex AI / Gemini Enterprise API — Global, US, EU**（标准 HTTPS） | `aiplatform.googleapis.com`  
`aiplatform.us.rep.googleapis.com`  
`aiplatform.eu.rep.googleapis.com` |
| **Vertex AI / Gemini Enterprise API**（双向 TLS） | `aiplatform.mtls.googleapis.com` |
| **Discovery Engine — Global, US, EU**（标准 HTTPS） | `discoveryengine.googleapis.com`  
`us-discoveryengine.googleapis.com`  
`eu-discoveryengine.googleapis.com` |
| **Discovery Engine — Global, US, EU**（双向 TLS） | `discoveryengine.mtls.googleapis.com`  
`us-discoveryengine.mtls.googleapis.com`  
`eu-discoveryengine.mtls.googleapis.com` |
| **Cloud Code Telemetry & Client Services**（标准 HTTPS） | `cloudcode-pa.googleapis.com` |
| **App and CLI updates and installers**（标准 HTTPS） | `antigravity-hub-auto-updater-974169037036.us-central1.run.app`  
`antigravity-cli-auto-updater-974169037036.us-central1.run.app`  
`storage.googleapis.com`（路径 `/antigravity-public/`） |

说明

**所有区域都需要全局端点**：即使使用 `us` 或 `eu` 多区域位置，客户端在登录时仍会连接全局端点（`businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com`），以发现分配的许可证并加载模型目录，之后才把推理流量路由到 `*.<location>.rep.googleapis.com`。请确保所有区域都能访问这两个全局端点。

说明

**更新端点**：Antigravity App 在 `antigravity-hub-auto-updater-974169037036.us-central1.run.app` 检查更新，CLI 从 `antigravity-cli-auto-updater-974169037036.us-central1.run.app` 更新和安装。两者都从 `storage.googleapis.com/antigravity-public/` 下载发布文件。如果这些端点被阻止，`agy update` 会因连接错误而失败，App 会停止更新且不显示错误。

### 区域端点的 Private Service Connect（PSC）

当你选择 `us` 或 `eu` 位置时，Antigravity 会连接到多区域端点（`*.<location>.rep.googleapis.com`），例如 `businessaicode.us.rep.googleapis.com` 和 `aiplatform.us.rep.googleapis.com`。

全局 Private Google Access VIP（`private.googleapis.com` 和 `restricted.googleapis.com`）以及全局 Private Service Connect（PSC）端点提供的是用于 `*.googleapis.com` 的单级通配符 TLS 证书，无法匹配多级的 `*.<location>.rep.googleapis.com` 子域。如果你的网络通过 PSC、Private Google Access 或 VPC Service Controls 在 `us` 或 `eu` 位置私有地路由 Google API，请完成以下步骤：

1.  **创建 PSC 区域端点**：在你的 VPC 中，为你所选区域使用的每个多区域 API 配置一个 [Private Service Connect 区域端点](https://docs.cloud.google.com/vpc/docs/access-regional-google-apis-endpoints)（`businessaicode.<location>.rep.googleapis.com`，以及在使用按量付费计费或应用默认凭据时的 `aiplatform.<location>.rep.googleapis.com`）。
2.  **配置私有 Cloud DNS 区域**：为每个区域主机名创建私有 Cloud DNS 区域（例如 `businessaicode.us.rep.googleapis.com.`），添加指向保留的内部区域 PSC IP 地址的 `A` 记录。
3.  **让全局端点继续通过你的全局端点路由**：通过你的[全局 PSC 端点](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis)或 Private Google Access 配置路由 `businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com`，以确保初始许可证发现和模型目录请求成功。

## 安全与治理

请求与响应日志记录

审计模型交互，并为你的 Gemini Enterprise 实例维护企业合规记录。[了解更多](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/request-response-logging)

VPC Service Controls（VPC-SC）

通过将 Business AI Code API（`businessaicode.googleapis.com`）和 Gemini Enterprise API（`aiplatform.googleapis.com`）添加到你的 VPC-SC 边界，实施私有网络安全周界。[了解更多](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/vpc-service-controls)

## 故障排查与诊断

### 常见登录与许可证问题

查看以下针对常见登录与许可证问题的解决方案：

*   **设置期间未出现许可证**：许可证由你组织的 Google Cloud 管理员分配。如果登录时未出现许可证，请联系管理员，确保你的账户已被授予 Gemini Enterprise Standard 或 Plus 许可证的访问权限，并且你的区域（`global`、`us` 或 `eu`）已[启用 AI 开发者工具](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-ai-developer-tools)。
*   **缺少 BYOID 登录选项**：确保你运行的是 **[Antigravity App](https://antigravity.google/download)**、**[Antigravity CLI](https://antigravity.google/docs/install?tab=cli)** 或你的 **[IDE 扩展](https://antigravity.google/docs/ide/extensions)** 的最新版本，因为所有近期版本都原生包含企业身份验证和 BYOID 支持。
*   **在 `us` 或 `eu` 区域出现 TLS 证书或连接错误**：全局 Private Google Access VIP（`private.googleapis.com` 和 `restricted.googleapis.com`）提供的是用于 `*.googleapis.com` 的单级通配符证书，无法匹配 `*.<location>.rep.googleapis.com` 子域。如果连接到 `us` 或 `eu` 失败并出现 `x509` 证书不匹配或连接错误，请确保已将 `businessaicode.googleapis.com` 和区域域名 `*.rep.googleapis.com` 加入允许列表，并且区域域名通过 Private Service Connect 区域端点路由（其中 `businessaicode.googleapis.com` 通过你的全局端点路由）。请参阅[区域端点的 Private Service Connect（PSC）](#private-service-connect-psc-for-regional-endpoints)。

### API 预配重要提示

注意

**购买许可证前先启用所需 API**：如果没有先启用 **Gemini Enterprise API**（`aiplatform.googleapis.com`），新的 Gemini Enterprise 许可证购买可能会失败或无法完成预配。请在 Google Cloud Console 中启用该 API，并等待大约五分钟使其传播，然后再完成许可证购买。

### 向支持团队共享诊断信息

联系 Google Cloud Support 时，请附上你最近一次会话的诊断日志文件：

*   **Antigravity CLI（Linux 和 macOS）**：
    
    ```bash
    ~/.gemini/antigravity-cli/cli.log
    ```
    
*   **Antigravity App（macOS）**：
    
    ```bash
    ~/Library/Logs/Antigravity/language_server.log
    ```
    

## 后续步骤

浏览以下资源以了解更多：

*   在[模型指南](https://antigravity.google/docs/models)中查看支持的模型架构。
*   在[安全与治理](#security-and-governance)中进一步了解企业隐私与合规。
*   查看 [Antigravity CLI 参考](https://antigravity.google/docs/cli/reference)了解无头自动化命令。
