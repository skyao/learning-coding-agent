---
title: "Gemini Admin Console：Antigravity 管理控制台"
linkTitle: "Gemini 管理控制台"
date: 2026-12-16
originalTitle: "Gemini admin console"
sourceUrl: "https://antigravity.google/docs/business/gemini-admin-console/"
altUrls: ["https://antigravity.google/docs/business/gemini-admin-console.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Gemini Admin Console（gemini.admin.google.com）是管理 Antigravity 的共享管理界面，覆盖 Gemini Team 套餐、Google Workspace 按量付费以及不在 Google Cloud 控制台管理的部分 Gemini Enterprise 套餐。权限预设分为 Request Review、Auto（默认）和 Turbo 三档，分别控制沙箱开关以及未沙箱命令、工作区外文件访问、MCP 和浏览器操作的审批方式；浏览器访问和 MCP 服务器也可单独开关。管理员可控制 Remote Control 与托管远程代理等远程功能，并在 Allowed models 中选择可用模型，包括 Gemini 4 Carbon、Neon、Hydrogen 以及 Claude Sonnet 5.5、Claude Opus 5.5 等第三方模型。预付费额度自购买起 1 年后过期且不可退款，可按月设置自动充值上限。

**保留理由**：以表格并列给出 Permission presets 的沙箱与审批行为、Allowed models 的模型可用性选项，以及预付费额度过期和自动充值上限等管理控制台的计费与合规规则。

---

Gemini 管理控制台

**[Gemini Admin Console（`gemini.admin.google.com`）](https://gemini.admin.google.com)** 是用于管理 Antigravity 的共享管理界面，覆盖 Gemini Team 套餐、Google Workspace 按量付费，以及不在 Google Cloud 控制台中管理的某些 Gemini Enterprise 套餐。注意，它也可用于管理 Gemini for business 的日常管理。对于 Workspace 账号级任务（添加用户、群组、Workspace 管理员角色，以及启用 Google Cloud Platform 或 Additional Google services），请继续使用 [Google Admin console（`admin.google.com`）](https://admin.google.com)（参见 [Gemini Team 管理员指南](https://docs.cloud.google.com/gemini-enterprise/client/team/admin) 和 [关于 Gemini Admin Console](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console)）。

在 [`gemini.admin.google.com/antigravity`](https://gemini.admin.google.com/antigravity) 打开 **开发者工具（Developer tools）> Antigravity**（对于仅使用 Antigravity 的组织，直接在左侧导航中选择 **Antigravity**）。

使用由 Google Cloud 管理的 Gemini Enterprise？

如果你的组织需要 Workforce Identity Federation（BYOID）、区域数据驻留（`us` 或 `eu`）、VPC Service Controls、自助式 Cloud Audit Logs（Cloud Logging 存储桶使用 CMEK），或 [Google Cloud 合规性产品](https://cloud.google.com/security/compliance)（例如 HIPAA），请改为在 Google Cloud 控制台中管理策略——参见[管理员控制与安全](https://antigravity.google/docs/business/security)和 [Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)。

## 服务访问

*   **Gemini Team 套餐和 Workspace 按量付费**：服务访问在 [Google Admin console](https://admin.google.com)（不是 Gemini Admin Console）中的 **Apps > Additional Google services > Google Cloud Platform > AI developer tools settings** 下管理。为 **AI developer tools** 允许访问，以为你的组织启用 Antigravity（默认启用，除非管理员已将其关闭）。个人用户在首次登录时于应用内接受 [Antigravity 服务条款](https://antigravity.google/terms)。
*   **Gemini Enterprise（Gemini Admin Console）**：对于在 Gemini Admin Console 中管理的 Gemini Enterprise 套餐，Antigravity 始终启用。
*   **策略**：三个套餐的安全、功能和模型策略都保留在 Gemini Admin Console 下方。
*   **Workspace 超级管理员**：不要仅仅为了关闭 Antigravity 而在 [Google Admin console](https://admin.google.com) 中禁用 **Gemini Enterprise** 服务。

## 安全与本地客户端策略

### 权限预设

设置开发人员可以选择的、最宽松的 **权限预设（Permission preset）**：

| 预设 | 沙箱 | 行为 |
| --- | --- | --- |
| **Request Review** | 开 | 未沙箱化的命令和工作区外文件访问需要批准。 |
| **Auto** _（默认）_ | 开 | 对未沙箱化命令进行后台安全检查；工作区外文件访问需要批准。 |
| **Turbo** | 关 | 终端命令、工作区外文件访问以及允许的 MCP 和浏览器操作自动运行。 |

Antigravity App（`v2.37.0+`）中的开发人员可以选择所选预设或更严格的预设（低于 **Turbo** 时通配符允许规则会被移除）。在 Antigravity CLI 中，组织管理的账号尚不支持 `auto` 模式，因此 **Request Review** 和 **Auto** 都会强制执行沙箱化执行，并在沙箱和工作区之外弹出提示。

### 浏览器和 MCP

*   **浏览器访问（Browser access）**：打开或关闭 **Browser**，设置 **Browser JavaScript**（**Disabled**、**Request review** 或 **Allow** \[默认\]），并使用 **Allowed URLs** 限制导航。
*   **MCP 服务器**：打开或关闭 **MCP servers**，并可使用可选的 **Allowed server configuration** JSON 允许列表。

## 远程功能

在管理员启用后，**Gemini Team** 套餐和 **Google Workspace 按量付费** 可用（**Gemini Enterprise** 账号不支持 Antigravity Web）：

*   **[Remote Control](https://antigravity.google/docs/remote-control)**：允许或阻止基于浏览器的本地 Antigravity 会话控制（`antigravity.google.com`）。关闭时，反向隧道和远程交接（remote handoff）选项被禁用。
*   **[托管远程智能体（Hosted remote agents）](https://antigravity.google/docs/remote-agents)**：允许或阻止云托管的远程智能体会话（`antigravity.google.com/remote`）。需要在 Google Admin console 中打开 **Google Cloud Platform** 和 **Additional Google services**（不单独控制）。
*   **远程智能体权限预设**：独立限制云托管远程智能体允许的最宽松预设（**Request Review**、**Auto** 或 **Turbo**）。

## 模型可用性

在 **Allowed models** 下，选择开发人员可以访问哪些模型：

| 设置 | 包含的模型 |
| --- | --- |
| **All Gemini models** _（默认）_ | 第一方 Gemini 模型（**Gemini 4 Carbon**、**Gemini 4 Neon** 和 **Gemini 4 Hydrogen**）。_（**Gemini 4 Argon** 仅在 Google Cloud 控制台和 Gemini Platform API 中可用。）_ |
| **All models, including third-party models** | 第一方 Gemini 4 模型，以及在 **Gemini Team 套餐** 和 **Google Workspace 按量付费** 上的 **Claude Sonnet 5.5 (thinking)** 和 **Claude Opus 5.5 (thinking)**（默认关闭；根据 [Antigravity 服务条款](https://antigravity.google/terms)使用预付费额度的按量付费，无需单独的 Anthropic 点击确认（clickthrough））。免费试用期间或在 Gemini Admin Console 中管理的 Gemini Enterprise 套餐中不可用第三方模型——企业第三方模型请使用 [Google Cloud 控制台](https://antigravity.google/docs/enterprise)路径。 |
| **Only selected models** | 允许特定模型和思考级别；不允许的模型会从模型选择器中移除。 |

**[Orchestrator](https://antigravity.google/docs/models#orchestrator)** 只要同时允许 **Gemini 4 Carbon（`High`）** 和 **Gemini 4 Hydrogen（`High`）**，就会自动出现在 App 和 CLI 中。

第三方模型计费

在 **Gemini Team** 套餐上，基础套餐配额仅覆盖 Google Gemini 模型——Claude 等第三方合作伙伴模型需要在 Gemini Admin Console 中启用带预付费额度的 **按量付费（Pay-as-you-go）**。免费试用期间不可使用按量付费和第三方模型。参见[如何使用工作账号访问第三方模型？](https://antigravity.google/docs/faq#how-can-i-access-third-party-models-with-a-work-account)。

## 用量、支出与预付费额度

在 [Gemini Admin Console](https://gemini.admin.google.com) 的 **Usage & spend** 和 **Billing** 下跟踪你组织的额度余额和支出：

![Gemini Admin Console 中 Acme Corp 的 Usage & spend 页面，显示已开启按量付费使用，预付费额度余额为 $100.00，自动充值已启用，并有 Buy credits 操作](images/img-01-14a13d.png)

*   **余额与购买**：查看剩余额度和组织级支出总额（不提供按用户和按产品的细分），并点击 **Buy credits** 充值。
*   **额度条款**：预付费额度在购买后 **1 年** 过期，不可退款（除非 [Supplemental Paid Credit Terms](https://cloud.google.com/terms/supplemental-paid-credit) 允许），并与 Google Workspace 分开计费（参见[管理预付费额度](https://docs.cloud.google.com/gemini/enterprise/docs/manage-prepaid-credits)）。由于用量扣除是异步进行的，可能出现短暂的负余额，必须结清后才能恢复使用。
*   **每月支出上限**：设置自动充值的每月上限，以限制补充额度。Workspace 预付费额度不提供按项目和按用户的支出上限。
*   **组织用量限制**：新加入组织的限制会从保守值开始，并随计费历史增长而自动提高。

## 相关指南

[Gemini Team 套餐](https://antigravity.google/docs/teams)设置 Gemini Team Standard 或 Team Premium（最多 200 个席位），按用户用量与 Gemini agent 共享。

[Google Workspace 账号](https://antigravity.google/docs/workspace)启用 Workspace 按量付费预付费额度、检查版本资格并让开发人员加入。

[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)比较 Gemini Admin Console 与 Google Cloud 控制台部署的 Gemini Enterprise。

[Google Cloud 控制台](https://antigravity.google/docs/business/security)配置 Google Cloud 控制台 AI 开发者工具策略、VPC Service Controls 和 Cloud Audit Logs。
