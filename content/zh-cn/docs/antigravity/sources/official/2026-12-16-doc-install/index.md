---
title: "认证与登录"
linkTitle: "认证与登录"
date: 2026-12-16
originalTitle: "Authenticate"
sourceUrl: "https://antigravity.google/docs/install/"
altUrls: ["https://antigravity.google/docs/install.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 开放与价格, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 在 Antigravity App、Antigravity CLI 和各 IDE 扩展之间使用统一认证层，在一个本地界面登录会共享凭据；Antigravity SDK 则按应用使用 API key、Google Cloud Application Default Credentials（ADC）或本地模型认证。个人账号可通过浏览器 OAuth 登录 App，企业账号支持 Continue with Google 或 BYOID / Workforce Identity Federation（WIF）单点登录，并可选择 Google Cloud 项目与 Global、United States 或 Europe 区域。CLI（`agy`）尝试从系统 keyring 静默登录，支持 `agy login`、`--no-browser`、`--status` 以及 SSH 环境下的手动 URL 授权码流程，且 `--no-browser` 与 `--status` 不能同时使用。使用 Gemini API key 时需在 `~/.gemini/antigravity-cli/settings.json` 设置 `modelProvider` 为 `gemini` 并导出 `GEMINI_API_KEY`，也可用 `GOOGLE_GEMINI_BASE_URL` 指向自定义端点。此外还涵盖 ADC（通过 `AGY_ADC_AUTH=true` 或 `enableAdc` 启用）、安装脚本的 `--skip-aliases` 与 `--skip-path` 标志，以及 SDK 的程序化认证方式（含 LiteRTAgentConfig 本地模型和 Ollama、LM Studio、vLLM 等 OpenAI 兼容服务器）。

**保留理由**：集中说明各产品形态的登录与凭据切换流程，特别是 CLI 的 Gemini API key 环境变量规则、SSH 授权码流程、安装脚本标志和 API key 认证故障排查表。

---

认证

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）

Antigravity 在 **Antigravity App**、**Antigravity CLI** 和 **Antigravity for IDEs** 之间使用统一的认证层（unified authentication layer），因此在一个本地界面登录后，你的凭据会在本地环境中共享。**Antigravity SDK** 则按应用分别认证，使用 API key、Google Cloud 应用程序默认凭据（Application Default Credentials，ADC）或本地模型。

需要先安装 Antigravity？

按照[快速入门（Quickstart）](https://antigravity.google/docs/getting-started)下载并安装 **Antigravity App**、**Antigravity CLI**、**IDE 扩展（IDE Extension）**或 **Antigravity SDK**。

* * *

## 按界面登录

在下方选择你的界面，以认证账号、切换凭据，或配置无头（headless）和企业环境。

### Antigravity App

#### 个人 Google 账号

1.  启动 **Antigravity App**。
2.  点击 **Sign in** 打开浏览器认证流程。
3.  使用个人 Google 账号（Free、Pro 或 Ultra 套餐）完成基于浏览器的 OAuth 流程。
4.  认证完成后，浏览器会重定向回 Antigravity App。首次启动（`v2.30.0+`）时，选择最符合你工作的描述（或点击 **Skip** 使用默认的 **Software Engineering** 设置），并确认 **Terms & Data Use**，以配置初始[界面布局](https://antigravity.google/docs/settings#interface-layout)和 **Home** 上的入门提示（参见[快速入门](https://antigravity.google/docs/getting-started)）。

使用 Google Workspace 账号登录？

按照 [Google Workspace 用户入门](https://antigravity.google/docs/workspace#sign-in-with-a-workspace-account)登录或申请访问权限，或按照[管理员设置](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)在 Gemini Admin Console 中启用带预付费额度的按量付费（pay-as-you-go）。

自带 Gemini API key

在桌面 **Antigravity App**（`v2.38.0+`）中使用个人 Google 账号登录后，你可以选择在 **Settings** > **Models** > **API Keys** 下添加个人 Gemini API key，将本地对话计费到你的 Gemini Developer API 账号，而不是你的 Antigravity 套餐配额。此选项仅适用于个人 Google 账号，不适用于 Google Workspace 或 Gemini Enterprise 账号。设置步骤和限制请参阅[自带 Gemini API key](https://antigravity.google/docs/models#bring-your-own-gemini-api-key)。

#### 企业、Google Workspace 和 Gemini Enterprise 账号

Google Antigravity 对 Google Workspace 按量付费、Gemini Enterprise 和 Google Cloud 项目中的企业账号使用单点登录（SSO）流程：

1.  启动 **Antigravity App** 并选择你组织的登录方式：
    *   **Google Workspace、Google Cloud 或 Cloud Identity 账号**：点击 **Continue with Google**。
    *   **BYOID / Workforce Identity Federation（WIF）**：跳过 **Continue with Google**（选择它可能将你路由到错误的租户）。点击 **Use enterprise SSO (Workforce Identity Federation)**，粘贴你组织的 **Workforce Identity Federation URL**，然后点击 **Sign in with SSO**。
2.  在浏览器中完成认证。
3.  如果你的账号只有一个企业套餐（例如 Workspace pay-as-you-go），Antigravity 会自动选择它。否则，在 **Select plan** 中选择你的会话如何计费，然后点击 **Next**：
    *   **Your plans**：选择你的 Google Workspace 按量付费套餐、Gemini Admin Console 套餐或 Google Cloud 控制台中的 Gemini Enterprise 许可证。
    *   **Use a Google Cloud project ID**：选择 **Gemini Enterprise** 以输入 Google Cloud 项目 ID 和位置（`Global`、`United States` 或 `Europe`），用于自分配许可证或项目范围许可证；或选择 **Gemini platform API** 在你自己的 Google Cloud 项目上按 token 付费（参见[按量付费](https://antigravity.google/docs/gemini-api)）。

注意

**套餐与项目切换（Plan and Project Switching）**：之后如果要切换到其他套餐、Google Cloud 项目或位置，请打开 **Settings > Account**，点击 **Your plan** 旁边的 **Manage**（或在使用 CLI 时运行 `/logout` 后重新登录）。直接连接 Google Cloud 项目时，请确保你的项目中已启用 **Gemini Platform API**（`aiplatform.googleapis.com`）。完整的管理员设置、BYOID/WIF 和 VPC Service Controls 详情请参阅[企业指南](https://antigravity.google/docs/business)。

#### 应用程序默认凭据（ADC）

对于自动化或无头工作流，你可以使用 Google Cloud [应用程序默认凭据](https://antigravity.google/docs/business/authentication#application-default-credentials-adc)认证 Antigravity App：

1.  为你的项目生成本地应用程序默认凭据：
    
    ```bash
    gcloud auth application-default login --project {GCP_PROJECT}
    ```
    
2.  使用以下任一方式在 Antigravity App 中启用 ADC：
    *   在终端中使用 `export AGY_ADC_AUTH=true`（Windows PowerShell 中为 `$env:AGY_ADC_AUTH = "true"`）启动。
    *   或在 `~/.gemini/config/config.json` 中启用 `enableAdc` 用户设置：
        
        ```json
        {
          "userSettings": {
            "enableAdc": true
          }
        }
        ```

### Antigravity CLI

Antigravity CLI（`agy`）使用安全凭据和 token 配置档案（token profiles）与共享的 agent harness 通信。

#### 本地静默 keyring 登录

在本地机器上启动 `agy` 时，CLI 会尝试访问操作系统原生的安全钥匙串（keyring，例如 Apple Keychain、Linux Secret Service/dbus 或 Windows Credential Manager）。如果找到有效的 token 配置档案，CLI 会静默认证你的会话，而无需打开浏览器。

如果未找到已保存的会话：

1.  运行 `agy`（如果需要切换账号，先运行 `/logout`）。
2.  选择你的登录方式：
    *   **个人、Google Workspace、Google Cloud 或 Cloud Identity 账号**：选择 **Continue with Google**，然后选择你的个人套餐、[Google Workspace 按量付费套餐](https://antigravity.google/docs/workspace)、[Gemini Enterprise 许可证](https://antigravity.google/docs/business)，或 **Other billing options** 以连接 Google Cloud 项目（在较早的 CLI 版本中，个人账号选择 **Google OAuth**，企业账号选择 **Use a Google Cloud project** → **Continue with Google Cloud**）。
    *   **BYOID / Workforce Identity Federation（WIF）**：跳过 **Continue with Google**（选择它可能将你路由到错误的租户）。选择 **Use Advanced SSO**（较早的 CLI 版本中为 **Use advanced SSO config**），在 **SSO Endpoint:** 提示符处输入管理员提供的提供商路径或 URL，然后按 Enter。
3.  在自动打开的网页浏览器窗口中完成认证。

#### 从 shell 登录并检查状态

你可以直接在 shell 中登录或验证认证状态，而无需启动交互式 TUI：

```bash
# Open a browser to sign in
agy login

# Print the sign-in URL and paste the authorization code (for headless or SSH environments)
agy login --no-browser

# Check whether you are signed in (exits 0 if signed in, 1 otherwise)
agy login --status
```

`--no-browser` 和 `--status` 不能同时使用。

#### 远程 SSH OAuth 流程

通过 SSH 运行时，CLI 会检测远程连接环境。由于无法启动本地网页浏览器，CLI 会启动手动 URL 循环流程：

1.  在远程终端会话中启动 `agy`。
2.  CLI 检测到 SSH 环境，并打印一个唯一的、安全的授权 URL。
3.  复制此 URL 并粘贴到你本地机器上的网页浏览器中。
4.  使用你有权限的凭据登录并完成认证。
5.  浏览器显示一个唯一的字母数字授权码。
6.  复制此授权码，回到远程 SSH 终端，并将其粘贴到提示符中。

#### 使用 Gemini API key

使用你自己的 Gemini API key 而不是已登录的 Google 账号来运行 Antigravity CLI。模型请求会直接发送到 Gemini API，CLI 永远不会建立账号会话。这适用于无头运行和 CI 运行，这些环境没有可完成登录的浏览器。在 [Google AI Studio](https://aistudio.google.com/app/api-keys) 中创建 key。

要使用 Gemini API key，你必须设置一个 provider 和一个包含 API key 的环境变量。仅设置 `GEMINI_API_KEY` 环境变量本身没有效果。

##### 启用 Gemini API key

1.  在 `~/.gemini/antigravity-cli/settings.json` 中将 `modelProvider` 设置为 `gemini`：
    
    ```json
    {
      "modelProvider": "gemini"
    }
    ```
    
2.  将你的 key 导出为 `GEMINI_API_KEY`：
    
    ```bash
    export GEMINI_API_KEY="your-api-key"
    ```
    
    这只对当前 shell 生效。将同一行添加到你的 shell 配置文件（例如 `~/.zshrc` 或 `~/.bashrc`）中，以跨会话保留。
    
    在 Windows PowerShell 中，改为运行 `$env:GEMINI_API_KEY = "your-api-key"`。要为新的终端持久保存 key，请运行 `setx GEMINI_API_KEY "your-api-key"`。
    
3.  启动 CLI：
    
    ```bash
    agy
    ```
    

CLI 会跳过登录界面并直接打开主界面。页眉会显示 **Gemini API key** 而不是你的账号邮箱：

![使用 Gemini API key 认证的 Antigravity CLI，页眉中显示「Gemini API key」以代替账号邮箱](images/img-01-490a7b.png)

> **注意：** 使用 `GEMINI_API_KEY` 认证时，`/logout` 没有效果，因为没有已存储的会话可清除。

##### 将 CLI 指向自定义端点

要将模型请求发送到不同的 Gemini 兼容端点，请设置 `GOOGLE_GEMINI_BASE_URL` 环境变量：

```bash
export GOOGLE_GEMINI_BASE_URL="https://your-endpoint.example.com"
```

在 Windows PowerShell 中，运行 `$env:GOOGLE_GEMINI_BASE_URL = "https://your-endpoint.example.com"`。

##### 恢复默认认证

如果你想恢复使用默认的基于账号的认证：

1.  从 `~/.gemini/antigravity-cli/settings.json` 中移除 `modelProvider`。
2.  重启 CLI 以登录你的账号。

> **注意：** 如果你取消设置了 `GEMINI_API_KEY` 环境变量，但 `modelProvider` 仍设置为 `gemini`，CLI 将无法启动。

##### API key 认证故障排查

| 症状 | 原因 | 解决方法 |
| --- | --- | --- |
| CLI 启动时退出，并报告未设置 `GEMINI_API_KEY` | `modelProvider` 为 `gemini`，但环境中缺少 key | 导出 `GEMINI_API_KEY`，或移除 `modelProvider` 以使用默认认证 |
| CLI 正常登录并忽略该设置 | `modelProvider` 保存了无法识别的值 | `gemini` 是唯一可接受的值。检查拼写并重启 CLI |
| 通过 `GOOGLE_API_KEY` 或 `.env` 文件设置的 key 没有效果 | CLI 只从环境变量 `GEMINI_API_KEY` 读取凭据，并且不加载 `.env` 文件 | 在你的 shell 或 shell 配置文件中导出 `GEMINI_API_KEY` |
| 请求在会话中途因一般性的模型错误而失败 | key 无效、已撤销，或没有访问所请求模型的权限 | 在 Google AI Studio 中验证 key。CLI 在启动时只检查 key 是否非空，因此不可用的 key 只会在第一次对话时暴露 |

#### 应用程序默认凭据（ADC）

对于无头企业环境和自动化终端工作流，Antigravity CLI 支持 Google Cloud [应用程序默认凭据](https://antigravity.google/docs/business/authentication#application-default-credentials-adc)（ADC）：

1.  为你的项目生成本地 ADC 凭据：
    
    ```bash
    gcloud auth application-default login --project {GCP_PROJECT}
    ```
    
2.  在 CLI 中通过设置 `AGY_ADC_AUTH=true`（可选地再设置 `GOOGLE_CLOUD_QUOTA_PROJECT` 和 `GOOGLE_CLOUD_LOCATION`）来启用 ADC：
    
    ```bash
    export AGY_ADC_AUTH=true
    ```
    
    在 Windows PowerShell 中，运行 `$env:AGY_ADC_AUTH = "true"`。
3.  要在 CLI 中退出 ADC，请取消设置该环境变量（`unset AGY_ADC_AUTH`，或在 PowerShell 中运行 `Remove-Item Env:AGY_ADC_AUTH`），然后重启终端会话。

#### 管理会话（登出）

终止会话会清除活动凭据和本地缓存目录。要断开账号连接并从操作系统的钥匙串中清除已保存的认证配置档案，请在 CLI 提示词框中运行 `/logout`，或在 shell 中运行 `agy logout`：

```bash
agy logout
```

#### 安装标志（Installation flags）

执行 CLI 安装脚本时（参见[快速入门](https://antigravity.google/docs/getting-started?tab=cli#setup)），你可以附加以下自定义标志：

*   `--skip-aliases`：跳过 shell 配置文件的别名清除（防止脚本清除或更新旧版 `agy` 或 `antigravity` shell 别名）。
*   `--skip-path`：跳过向 shell 配置文件追加 `PATH`（防止脚本修改 shell 配置文件的动态环境变量）。

在 Windows 上，请先下载脚本，以便向其传递标志。在 PowerShell 中：

```powershell
irm https://antigravity.google/cli/install.ps1 -OutFile install.ps1; powershell -ExecutionPolicy Bypass -File .\install.ps1 --skip-path; del install.ps1
```

在命令提示符中：

```cmd
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd --skip-path && del install.cmd
```

### 用于 IDE

#### IDE 扩展之间的统一登录

Antigravity 在所有 [IDE 扩展](https://antigravity.google/docs/ide/extensions)（[Visual Studio Code](https://antigravity.google/docs/ide/extensions/vscode)、[基于 IntelliJ 的 IDE](https://antigravity.google/docs/ide/extensions/jetbrains)、[Android Studio](https://antigravity.google/docs/ide/extensions/android-studio)、[Visual Studio](https://antigravity.google/docs/ide/extensions/visual-studio)、[Zed](https://antigravity.google/docs/ide/extensions/zed)、[Xcode](https://antigravity.google/docs/ide/extensions/xcode) 和 [Eclipse](https://antigravity.google/docs/ide/extensions/eclipse)）、Antigravity CLI 和 Antigravity App 之间使用统一的认证系统。

*   **个人开发者**：在编辑器的 Antigravity 面板或 AI agent 设置中使用个人 Google 账号登录，然后在默认网页浏览器中完成认证。
*   **企业和企业团队**：使用你的 [Google Workspace 或 Gemini Team 套餐](https://antigravity.google/docs/workspace#sign-in-with-a-workspace-account)或 **Gemini Enterprise** 账号（包括 BYOID / Workforce Identity Federation）点击 **Continue with Google** 登录。

各编辑器的逐步登录说明，请参阅 [IDE 扩展的认证与许可](https://antigravity.google/docs/ide/extensions#authentication-and-licensing)和[企业认证](https://antigravity.google/docs/business/authentication)。

### Antigravity SDK

#### 程序化认证

**Google Antigravity SDK**（`google-antigravity`）支持以下适用于 Python 3.10+ 应用的认证方式。有关端点优先级、`GeminiAPIEndpoint` 和 `VertexEndpoint` 选项，请参阅 [SDK 认证](https://antigravity.google/docs/sdk/authentication)和 [SDK 概览](https://antigravity.google/docs/sdk/overview)：

1.  **Gemini Developer API key**：在初始化 `Agent` 之前，在环境中导出 `GEMINI_API_KEY`（或传入 `LocalAgentConfig(api_key="...")`）：
    
    ```bash
    export GEMINI_API_KEY="your_api_key_here"
    ```
    
    在 Windows PowerShell 中，运行 `$env:GEMINI_API_KEY = "your_api_key_here"`。
2.  **Gemini Platform API（Express 模式）**：在 `LocalAgentConfig` 上传入 `vertex=True` 和 `api_key`（或在 `ModelTarget` 内配置 `VertexEndpoint(api_key="...")`），即可在无需设置 Google Cloud 项目、位置或应用程序默认凭据的情况下完成认证：
    
    ```python
    from google.antigravity import Agent, LocalAgentConfig
    
    config = LocalAgentConfig(
        vertex=True,
        api_key="your_api_key_here",
    )
    ```
    
3.  **Gemini Platform API（使用 ADC 的标准模式）**：在 `LocalAgentConfig` 上传入 `vertex=True` 以及你的 Google Cloud `project` 和 `location`（或配置 `VertexEndpoint(project="...", location="...")`），以使用应用程序默认凭据将请求路由到区域端点：
    
    ```python
    from google.antigravity import Agent, LocalAgentConfig
    
    config = LocalAgentConfig(
        vertex=True,
        project="your-gcp-project",
        location="us-central1",
    )
    ```
    
    你也可以通过环境变量配置标准模式（显式的 `LocalAgentConfig` 参数优先）：
    
    ```bash
    # Either GOOGLE_GENAI_USE_VERTEXAI or GOOGLE_GENAI_USE_ENTERPRISE enables Gemini Enterprise.
    export GOOGLE_GENAI_USE_VERTEXAI=True
    export GOOGLE_CLOUD_PROJECT="your-gcp-project"
    export GOOGLE_CLOUD_LOCATION="us-central1"
    gcloud auth application-default login
    ```
    
    在 Windows PowerShell 中，用 `$env:NAME = "value"` 设置每个变量，而不是 `export NAME="value"`。
4.  **本地模型（离线，无需 API key）**：使用 `LiteRTAgentConfig` 直接在设备上运行 agent，或使用 `LocalOpenAIAgentConfig` 连接本地 OpenAI 兼容服务器（`Ollama`、`LM Studio`、`vLLM`）。参见[本地模型](https://antigravity.google/docs/sdk/local-models)。

* * *

## 后续步骤

*   **开始使用（Get started）** · [快速入门（Quickstart）](https://antigravity.google/docs/getting-started)：安装 Antigravity 并完成你的第一个端到端 agent 工作流。
*   **模型（Models）** · [选择模型（Choose a model）](https://antigravity.google/docs/models)：配置 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen、Claude 和推理强度（reasoning effort）。
*   **云与 API（Cloud & APIs）** · [用 Google 构建（Build with Google）](https://antigravity.google/docs/build-with-google)：连接 Vertex AI、Cloud Run、Firebase 和 Google Cloud MCP 工具。
