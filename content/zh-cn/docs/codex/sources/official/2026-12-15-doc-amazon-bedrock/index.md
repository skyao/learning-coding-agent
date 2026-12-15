---
title: "Codex 文档：通过 Amazon Bedrock 使用 Codex"
linkTitle: "Amazon Bedrock"
date: 2026-12-15
originalTitle: "Use ChatGPT and Codex with Amazon Bedrock"
sourceUrl: "https://learn.chatgpt.com/docs/amazon-bedrock"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。文中的 3 张示意图下载到 images/。已翻译。

**内容摘要**：该页说明如何把本地 ChatGPT 和 Codex 配置为使用 Amazon Bedrock 提供的 OpenAI 模型，此时请求不经过 OpenAI 托管的 Responses API，认证使用 Bedrock API key 或 AWS IAM 凭证。可在 CLI 或桌面端登录页选择 Use Amazon Bedrock，或手动编辑 `~/.codex/config.toml` 选择 `amazon-bedrock-runtime`（Bedrock Runtime，Global/Geo 跨区域推理）或 `amazon-bedrock`（Bedrock Mantle，区域内推理）。支持的模型包括 GPT-6 Astra、GPT-6 Sol、GPT-6 Luna，以及仅通过 Mantle 在 `us-east-2` 供获批客户使用的 Daybreak Blue 与 Daybreak Red。该配置仅支持本地 ChatGPT/Codex 工作流，不支持托管版 ChatGPT 网页、Codex cloud 及依赖 OpenAI 托管云服务的功能；Runtime 不提供托管 web search（可用 Mantle 并设置 `web_search = "cached"`），Fast mode 不可用。OpenAI 负责客户端配置与本地体验，AWS 凭证、权限、限额和 Bedrock 服务问题由 AWS 管理员或 AWS Support 处理。

**保留理由**：官方对 Codex/ChatGPT 接入 Amazon Bedrock 的认证方式、两种 provider、模型 ID、功能可用性差异和支持边界的完整说明。

---

通过 Amazon Bedrock 使用 ChatGPT 和 Codex

把 ChatGPT 和 Codex 中的本地任务配置为使用可通过
Amazon Bedrock 获取的 OpenAI 模型。在此设置中，本地客户端使用 AWS 管理的认证和访问控制
向 Bedrock 发送模型请求。

本页介绍直接访问 Bedrock。如果你的组织已经
  提供了模型网关，请按照[在没有 ChatGPT 登录的情况下连接到网关](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway)操作。该路径支持使用
  你的组织身份提供方的原生网关 OAuth；网关负责管理
  Bedrock 凭证。部署指南请参阅[部署
  网关](https://learn.chatgpt.com/docs/enterprise/roll-out-a-gateway)。

通过 AWS Marketplace 购买的 ChatGPT Enterprise 是与这里描述的
  Bedrock 客户端设置不同的独立产品。该产品的驻留要求请参阅
  [帮助中心中的数据驻留和推理驻留指南](https://help.openai.com/en/articles/9903489-data-residency-and-inference-residency-for-chatgpt)
  。

## 工作原理

当你把本地 ChatGPT 或 Codex 客户端配置为以 Amazon Bedrock 作为
模型提供方时，OpenAI 托管的 Responses API 不在请求路径中。
本地客户端向 Amazon Bedrock 发送模型请求，Bedrock 为受支持的 OpenAI 模型提供
与 OpenAI 兼容的 Responses API 实现。

认证是 AWS 原生的。用户使用 Bedrock API key 或 AWS
  IAM 凭证进行认证。此提供方不使用 ChatGPT 登录或 `OPENAI_API_KEY`。

## 准备工作

确保你具备：

- 你要使用的 AWS 账户的凭证。
- 在 Amazon Bedrock 中访问受支持 OpenAI 模型的权限。
- 访问所选模型可用 AWS Region 的权限。
- 调用所选模型或推理配置文件的 AWS 权限。

检查特定模型对应的 IAM 要求。例如，通过 Runtime 使用的 GPT-6 Sol
还要求对账户的默认项目具有 `bedrock:InvokeModel` 权限。请参阅 AWS 的 [GPT-6 Sol 设置说明](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-sol.html)。

## 使用 Amazon Bedrock 设置 Codex

<a id="configure-the-provider"></a>

### 选择 Amazon Bedrock 作为提供方

<Tabs
  id="bedrock-client-setup"
  ariaLabel="按客户端划分的 Bedrock 设置"
  param="setup"
  defaultTab="cli"
  tabs={[
    { id: "cli", label: "CLI" },
    { id: "desktop", label: "桌面端" },
  ]}
>
  

如果 Codex 已经在为 Bedrock 使用你的 AWS 凭证，请[验证你的连接](#verify-your-connection)。如果是首次设置或处于已登出的 CLI 会话中：

1. 启动 `codex`。在登录界面选择 **Use Amazon Bedrock**。
2. 选择一个检测到的 AWS profile 或凭证，或选择一种凭证方式。如果 Codex 没有找到凭证，请选择 **AWS profile**、**AWS access keys**、**Environment variables** 或 **Bedrock API key**。
3. 按照所选凭证方式的提示操作。在提示时输入 AWS Region。如果你选择环境变量，请在 shell 中设置它们并重启 Codex。

![Codex CLI 在未找到 AWS 凭证时显示四种 Amazon Bedrock 凭证选项。](images/img-01-b7f650.webp)

  

  

1. 在 **Sign in another way** 上，选择 **Use Amazon Bedrock**。

![桌面端登录界面显示 Use Amazon Bedrock 选项。](images/img-02-fac978.webp)

2. 在 **Set up Amazon Bedrock** 上，打开 **Choose sign-in method**。选择 **AWS profile**、**AWS access keys** 或 **Bedrock API key**。对于 AWS profile，输入 profile 名称和 AWS Region，然后选择 **Continue**。

![已选择 AWS profile 的 Amazon Bedrock 设置，显示 profile 名称和 AWS Region 字段。](images/img-03-59caa9.webp)

3. 打开一个新任务并[验证设置](#verify-setup)。如果你的组织提供配置文件，请按照[手动配置步骤](#configure-bedrock-manually)操作。

  

</Tabs>

### 手动配置 Bedrock

ChatGPT 桌面应用、Codex CLI、IDE 扩展和 SDK 读取相同的本地配置层。要手动配置提供方或更改端点，请编辑 `~/.codex/config.toml`。

根据你要使用的 Amazon Bedrock 端点选择提供方：用于跨区域推理（CRIS）的 Bedrock
Runtime，或用于区域内推理的 Bedrock Mantle。

新配置请使用 Bedrock Runtime。对于 Daybreak Blue 和 Daybreak Red，
请按照 [Daybreak 模型设置](#daybreak-blue-and-daybreak-red)使用 Mantle。

对于 Runtime：

```toml
model_provider = "amazon-bedrock-runtime"
web_search = "disabled"
```

Bedrock Runtime 上不提供托管 web 搜索。如果你需要它，请使用
  [Bedrock Mantle](#use-mantle-for-hosted-web-search)。`amazon-bedrock`
  提供方选择 Mantle；`amazon-bedrock-runtime` 选择 Runtime。

<a id="authentication-options"></a>

<a id="authenticate-to-amazon-bedrock"></a>

#### 配置 AWS 凭证

ChatGPT 和 Codex 中的本地任务支持两种 Bedrock 认证路径。
它们按以下顺序检查：

1. Bedrock API key。
2. AWS SDK 凭证链。

<a id="option-1-bedrock-api-key"></a>

##### Bedrock API key

在本地客户端读取的环境中设置 Bedrock API key。使用 API key 认证时，
你必须指定 Region。

```shell
export AWS_BEARER_TOKEN_BEDROCK="<your-bedrock-api-key>"
export AWS_REGION=us-east-2
```

在 Windows PowerShell 中：

```powershell
$env:AWS_BEARER_TOKEN_BEDROCK = "<your-bedrock-api-key>"
$env:AWS_REGION = "us-east-2"
```

<a id="option-2-aws-sdk-credentials"></a>

##### 共享 AWS 配置文件

配置共享的 AWS `config` 和 `credentials` 文件：

```shell
aws configure
```

<a id="environment-variables"></a>

##### AWS access key

把 AWS access key 设置为环境变量：

```shell
export AWS_ACCESS_KEY_ID="<your-access-key-id>"
export AWS_SECRET_ACCESS_KEY="<your-secret-access-key>"
```

对于临时凭证，还要设置 session token：

```shell
export AWS_SESSION_TOKEN="<your-session-token>"
```

##### AWS Management Console 凭证

使用 AWS Management Console 凭证登录：

```shell
aws login
```

##### AWS SSO 或命名 profile

使用 AWS SSO 登录并选择命名 profile：

```shell
aws sso login --profile codex-bedrock
export AWS_PROFILE=codex-bedrock
```

##### 联合身份

对于企业 SSO 或 OIDC 联合，请在本地客户端之外使用
`credential_process` 配置联合身份，并让 AWS SDK 解析
凭证。把浏览器登录、token 交换、缓存和刷新放在你的
AWS profile 的 `credential_process` 辅助程序中。

#### 桌面应用和 IDE 扩展

桌面应用和 IDE 扩展可能不会继承来自
shell 的环境变量。把所需的值放在 `~/.codex/.env` 中，然后重启应用或
扩展。在 Windows 上，默认路径是 `%USERPROFILE%\.codex\.env`。

```shell
export AWS_BEARER_TOKEN_BEDROCK="<your-bedrock-api-key>"
export AWS_REGION=us-east-2
```

### 选择模型

Codex 使用已配置的 `model_provider` 来选择哪些模型出现在
模型选择器中：对于 `amazon-bedrock-runtime`，是通过 Bedrock Runtime 端点支持的模型；
对于 `amazon-bedrock`，是通过 Bedrock Mantle 端点支持的模型。

你可以选择性地在配置文件中指定一个[受支持的模型](#supported-models)。
内置提供方自带模型目录。
切换端点时，要同时更改提供方和任何显式指定的模型 ID。

模型可用性因 AWS Region 而异。请参阅 AWS 的[按模型划分的区域可用性](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html#model-regions-openai)。

<a id="verify-setup"></a>

### 验证你的连接

- 在 Codex CLI 中，打开 `/status` 并确认模型提供方与你的
  端点匹配：`amazon-bedrock` 用于 Mantle 区域内推理，或
  `amazon-bedrock-runtime` 用于 Runtime Global 或 Geo 跨区域推理。
- 重启 ChatGPT 桌面应用，并在 ChatGPT 或 Codex 中开始一个新的本地任务。
- 在 IDE 扩展中，重启扩展后开始一个新会话。
- 确认所选模型在配置的 AWS Region 中可用，并且
  AWS 身份有权限访问它。

然后在新任务中发送一条简短的提示：

```text
Reply with exactly: bedrock-ok
```

预期回复为 `bedrock-ok`。在客户端中确认提供方和模型；仅凭回复
无法判断走了哪条路径。对于发布资格验证，请使用一个具有只读权限的一次性文件夹，
并验证一个无害的本地工具任务和一个后续
轮次。

## 支持的模型

Bedrock Runtime 提供方使用推理配置文件 ID，Bedrock Mantle 提供方使用模型 ID。
所选模型或配置文件必须在你的 AWS Region 中可用，并且可被你的
AWS 身份访问。

### 使用 Bedrock Runtime 端点的 Global 与 Geo 跨区域推理

Global CRIS 可以把请求路由到全球受支持的
商业 AWS Region，而 Geo CRIS 在配置文件所在的地理区域内路由请求。
选择符合你的 AWS 权限和数据驻留要求的路由范围。

使用 `model_provider = "amazon-bedrock-runtime"`，并可选择把 `model` 配置设置为以下列表中的推理配置文件 ID。该提供方使用
`https://bedrock-runtime.{region}.amazonaws.com/openai/v1`，其中 `{region}` 是你发送请求的支持的源 AWS Region。Global 和 Geo CRIS 都使用此端点地址。

#### Global CRIS

受支持的模型和推理配置文件 ID：

- GPT-6 Astra：`global.openai.gpt-6-astra`
- GPT-6 Sol：`global.openai.gpt-6-sol`
- GPT-6 Luna：`global.openai.gpt-6-luna`

例如，在 `~/.codex/config.toml` 中用 Global CRIS 配置 Astra：

```toml
model_provider = "amazon-bedrock-runtime"
model = "global.openai.gpt-6-astra"
```

#### 美国 Geo CRIS

受支持的模型和推理配置文件 ID：

- GPT-6 Astra：`us.openai.gpt-6-astra`
- GPT-6 Sol：`us.openai.gpt-6-sol`
- GPT-6 Luna：`us.openai.gpt-6-luna`

Codex 内置的 Runtime 模型选择器列出了美国 Geo 和 Global
变体。

模型和 CRIS 的可用性因源 AWS Region 而异。在选择提供方和模型之前，请参阅 AWS 的[推理配置文件支持的区域和模型](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)（其中链接到每个模型确切的推理配置文件 ID 和区域
可用性）以及 AWS 的[按模型划分的区域可用性](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html#model-regions-openai)。

### 使用 Bedrock Mantle 端点的区域内推理

使用 `model_provider = "amazon-bedrock"`，并可选地指定模型 ID。该提供方使用
`https://bedrock-mantle.{region}.api.aws/openai/v1`。

受支持的模型和模型 ID：

- GPT-6 Astra：`openai.gpt-6-astra`
- GPT-6 Sol：`openai.gpt-6-sol`
- GPT-6 Luna：`openai.gpt-6-luna`

GPT-6 Sol 和 Luna 可通过 Mantle 在 `us-east-1`（弗吉尼亚北部）使用。
模型可用性因 AWS Region 而异。在选择提供方和模型之前，请参阅 AWS 的[按模型划分的区域可用性](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html#model-regions-openai)。对于 GPT-6 Astra，请参阅 [GPT-6 Astra 的 Bedrock 模型页面](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-astra.html)。

#### Daybreak Blue 与 Daybreak Red

获批的客户可以在 `us-east-2`（俄亥俄）通过 Mantle 使用以下
Daybreak 模型：

- Daybreak Blue：`openai.gpt-daybreak-blue-5.6-sol`
- Daybreak Red：`openai.gpt-5.6-cyber`

**注意：** 在 [OpenAI 托管服务](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview)上，你可以将 Daybreak 与模型分开选择。
在 Bedrock 上，上述模型 ID 默认启用 Daybreak 行为，不需要额外的
Daybreak 设置。

这些模型支持通过 `amazon-bedrock` 进行区域内推理。它们不支持
Runtime、Geo 或 Global 跨区域推理。请使用上面列出的确切模型
ID，不要加 `us.` 或 `global.` 前缀。请参阅 AWS 模型卡：[Daybreak Blue](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-daybreak-blue-56-sol.html) 和 [Daybreak Red](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-56-cyber.html)。

通过[企业 Daybreak 申请表](https://openai.com/form/enterprise-trusted-access-for-cyber/)或你的 OpenAI 客户团队申请访问权限。获批后，
与你的 AWS 客户团队合作在 Amazon Bedrock 上开通该模型。

开通后，在 `~/.codex/config.toml` 中显式选择 Daybreak Blue：

```toml
model_provider = "amazon-bedrock"
model = "openai.gpt-daybreak-blue-5.6-sol"

[model_providers.amazon-bedrock.aws]
region = "us-east-2"
```

对于获批的 Daybreak Red 访问 GPT-5.6 Cyber，把模型 ID 替换为
`openai.gpt-5.6-cyber`，并保持相同的提供方和 Region。保持你的
[AWS 认证](#authentication-options)已配置，然后
[验证所选的提供方和模型](#verify-setup)。

## 功能可用性

此配置支持本地 ChatGPT 和 Codex 工作流。托管的
网页版 ChatGPT、Codex cloud，以及依赖 OpenAI 托管的
云服务或云管理发现的功能目前
不可用。Runtime 上不提供托管 web 搜索；如果你需要，请使用
[Mantle](#use-mantle-for-hosted-web-search)。

Codex Security CLI 使用它自己的提供方配置。请按照其
[Amazon Bedrock 设置](https://learn.chatgpt.com/docs/security/cli/reference)操作，而不是使用上面的原生
客户端设置。

Fast Mode 在 Amazon Bedrock 上不可用。Fast Mode 使用优先级
  处理，而 Amazon Bedrock 的初始产品仅支持按需
  推理。

<ToggleSection title="详细功能可用性">
  <CodexPlanFeatureMatrix
    client:load
    data={{
      plans: [
        {
          id: "bedrock",
          shortLabel: "Amazon Bedrock",
          label: "Amazon Bedrock",
        },
      ],
      sections: [
        {
          title: "访问与界面",
          features: [
            {
              name: "网页版 ChatGPT",
              href: "/codex/use-chatgpt-for-work",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "Codex cloud",
              href: "/codex/cloud",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "ChatGPT 桌面应用中的 ChatGPT 或 Codex",
              shortName: "ChatGPT 桌面应用",
              href: "/codex/app",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Codex CLI",
              href: "/codex/cli",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Codex Security CLI",
              href: "/codex/security/cli",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "IDE 扩展",
              href: "/codex/ide",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Codex SDK、`codex exec` 和可脚本化工作流",
              shortName: "Codex SDK 与脚本化",
              href: "/codex/codex-sdk",
              availability: {
                bedrock: "available",
              },
            },
          ],
        },
        {
          title: "模型与多模态",
          features: [
            {
              name: "使用受支持 OpenAI 模型的 Bedrock 后端推理",
              shortName: "Bedrock 后端推理",
              href: "/codex/amazon-bedrock",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Fast 模式",
              href: "/codex/agent-configuration/speed",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "图像生成与编辑",
              href: "/codex/image-generation?surface=app",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "语音听写",
              href: "/codex/prompting#use-voice-dictation",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "Runtime 上的托管 web 搜索",
              href: "/codex/web-search?surface=app",
              availability: {
                bedrock: "unavailable",
              },
            },
          ],
        },
        {
          title: "本地功能",
          features: [
            {
              name: "Codex Security 插件和本地扫描",
              shortName: "Codex Security 插件",
              href: "/codex/security/plugin",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "使用 `/review` 的本地代码审阅",
              shortName: "本地代码审阅",
              href: "/codex/prompting#do-a-local-code-review",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "审批请求的自动审阅",
              href: "/codex/sandboxing/auto-review",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "沙箱与权限控制",
              href: "/codex/permissions",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "项目和独立的计划任务",
              shortName: "计划任务",
              href: "/codex/automations",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Worktrees 与内置 Git 工具",
              shortName: "内置 Git 工具",
              href: "/codex/environments/git-worktrees",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "本地环境与可重复操作",
              shortName: "可重复操作",
              href: "/codex/environments/local-environment",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Appshots",
              href: "/codex/appshots",
              availability: {
                bedrock: "available",
              },
            },
          ],
        },
        {
          title: "浏览器与远程控制",
          features: [
            {
              name: "内置浏览器预览与评论",
              shortName: "内置浏览器",
              href: "/codex/browser?surface=app",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "浏览器中的 Computer Use",
              href: "/codex/browser?surface=app#app-computer-use-in-the-browser",
              availability: {
                bedrock: "limited",
              },
            },
            {
              name: "在 Chrome 中使用 ChatGPT",
              shortName: "Chrome 浏览器控制",
              href: "/codex/chrome-extension",
              availability: {
                bedrock: "limited",
              },
            },
            {
              name: "Computer Use",
              href: "/codex/computer-use",
              availability: {
                bedrock: "limited",
              },
            },
            {
              name: "SSH 远程连接",
              shortName: "SSH 远程",
              href: "/codex/remote-connections#connect-to-an-ssh-host",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "移动端远程控制",
              href: "/codex/remote-connections",
              availability: {
                bedrock: "unavailable",
              },
            },
          ],
        },
        {
          title: "自定义与扩展",
          features: [
            {
              name: "使用 `AGENTS.md` 的自定义指令",
              shortName: "自定义指令",
              href: "/codex/agent-configuration/agents-md",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Skills",
              href: "/codex/build-skills",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "插件",
              href: "/codex/plugins",
              availability: {
                bedrock: "limited",
              },
              limitedFootnote: "plugins",
            },
            {
              name: "插件共享",
              href: "https://developers.openai.com/plugins/build/plugins#share-a-local-plugin-with-your-workspace",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "连接器",
              href: "/codex/plugins",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "MCP",
              href: "/codex/extend/mcp",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "子 agent 与自定义 agent",
              shortName: "子 agent",
              href: "/codex/agent-configuration/subagents",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "Memories",
              href: "/codex/customization/memories",
              availability: {
                bedrock: "limited",
              },
            },
            {
              name: "Computer History",
              href: "/codex/customization/computer-history",
              availability: {
                bedrock: "unavailable",
              },
            },
          ],
        },
        {
          title: "云与集成",
          features: [
            {
              name: "Codex cloud 对话",
              shortName: "Cloud 对话",
              href: "/codex/cloud",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "Sites",
              href: "/codex/sites",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "GitHub 代码审阅与自动 PR 审阅",
              shortName: "GitHub PR 审阅",
              href: "/codex/third-party/github",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "Slack 云集成",
              shortName: "Slack 集成",
              href: "/codex/third-party/slack",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "Linear 云集成",
              shortName: "Linear 集成",
              href: "/codex/third-party/linear",
              availability: {
                bedrock: "unavailable",
              },
            },
          ],
        },
        {
          title: "管理、安全与分析",
          features: [
            {
              name: "SAML SSO、MFA 和工作区用户管理",
              shortName: "工作区管理",
              href: "/codex/enterprise/admin-setup",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "`requirements.toml` 托管配置",
              shortName: "`requirements.toml` 配置",
              href: "/codex/enterprise/managed-configuration",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "云托管配置策略",
              shortName: "云托管策略",
              href: "/codex/enterprise/managed-configuration#cloud-managed-requirements",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "ChatGPT 工作区 RBAC 与自定义角色",
              shortName: "RBAC 与角色",
              href: "/codex/enterprise/roles-and-workspace-permissions",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "SCIM、EKM 和域验证",
              shortName: "SCIM、EKM 和域",
              href: "/codex/enterprise/admin-setup#enterprise-grade-security-and-privacy",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "企业保留与驻留控制",
              shortName: "保留与驻留",
              href: "/codex/enterprise/admin-setup#enterprise-grade-security-and-privacy",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "默认不对 API 或业务数据进行训练",
              shortName: "默认不训练",
              href: "https://openai.com/business-data/",
              availability: {
                bedrock: "available",
              },
            },
            {
              name: "分析仪表盘",
              href: "/codex/enterprise/workspace-analytics",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "分析 API",
              href: "/codex/enterprise/analytics-api",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "合规 API 与审计日志",
              shortName: "合规与审计日志",
              href: "/codex/enterprise/compliance-api",
              availability: {
                bedrock: "unavailable",
              },
            },
            {
              name: "用于已连接 GitHub 仓库的 Daybreak Defense Factory",
              shortName: "Daybreak Defense Factory",
              href: "/codex/security/setup",
              availability: {
                bedrock: "unavailable",
              },
            },
          ],
        },
      ],
    }}
  />

  <div
    id="codex-plan-region-limits"
    className="not-prose mt-3 text-sm text-secondary"
  >
    <sup>*</sup> 该功能目前仅限特定区域使用。请查看
    各个功能的文档以了解更多关于区域限制的信息。
  

  <div
    id="codex-plan-plugin-limits"
    className="not-prose mt-1 text-sm text-secondary"
  >
    <sup>†</sup> 本地插件包以及不需要 ChatGPT 认证的 OpenAI 精选插件（包括 Codex Security）可用。
    需要 ChatGPT 认证的插件、连接器或云托管的
    共享不可用。
  

</ToggleSection>

### 使用 Mantle 进行托管 web 搜索

对于 Bedrock Mantle 端点：

```toml
model_provider = "amazon-bedrock"
web_search = "cached"
```

## 排查问题

如果设置失败，请检查以下内容：

- 模型 ID 与受支持的模型完全匹配。
- 你为端点使用了正确的模型提供方：Runtime 端点使用 `amazon-bedrock-runtime`，Mantle 端点使用 `amazon-bedrock`。
- 你指定了模型可用的 AWS Region。
- Bedrock API key 或 AWS 凭证有效且未过期。
- AWS 身份有权限访问所选的 Bedrock 模型。
- `AWS_BEARER_TOKEN_BEDROCK` 没有设置为已过期或非预期的 key。
- 对于桌面应用或 IDE 扩展用法，所需的环境变量
  存在于 `~/.codex/.env` 中。

对于 AWS SDK profile 认证，运行 `aws sts get-caller-identity --profile codex-bedrock`
以确认所选 profile 的身份。把 `codex-bedrock` 替换为
你的 profile 名称，或在使用默认凭证链时省略 `--profile`。
这检查的是 AWS 身份，而不是调用 Bedrock 模型的权限。请
单独检查 `AWS_BEARER_TOKEN_BEDROCK`，以免非预期的 API key 选择
不同的认证路径。

## 支持边界

OpenAI Support 可以帮助处理 ChatGPT 和 Codex 客户端设置、
配置、本地 CLI 行为、桌面应用行为、IDE 扩展行为
以及本地产品体验。

对于 AWS 凭证、IAM 权限、Bedrock 模型访问、配额、计费、
区域可用性、Bedrock 请求失败、AWS 服务日志或 Bedrock
服务行为，请联系客户的 AWS 管理员或 AWS Support。
