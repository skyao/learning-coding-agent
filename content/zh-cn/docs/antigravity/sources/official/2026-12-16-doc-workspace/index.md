---
title: "Google Workspace 账号"
linkTitle: "Workspace 账号"
date: 2026-12-16
originalTitle: "Google Workspace accounts"
sourceUrl: "https://antigravity.google/docs/workspace/"
altUrls: ["https://antigravity.google/docs/workspace.md"]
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

**内容摘要**：说明无需 Google Cloud 项目即可用 `@yourcompany.com` 的 Google Workspace 账号使用 Antigravity，管理员可在 Gemini Admin Console 中通过 Gemini Team plans（Team Standard 或 Team Premium，最多 200 个席位，Team Premium 用量为 5 倍）或预付费的 pay-as-you-go 积分开通。文中给出 pay-as-you-go 的资格表，限定直接在线购买付费 Business 与 Enterprise 订阅，排除发票、经销商、非刷卡付款、教育版、非营利组织等，并列出不支持 BYOID、区域数据驻留、VPC Service Controls 和 HIPAA 等合规边界。开发者和管理员开通步骤、自动充值与每月上限、初始访问最长 15 分钟及充值后最长 5 分钟生效也有说明。可用模型包括 Gemini 4 Carbon、Gemini 4 Hydrogen、Gemini 4 Neon、Orchestrator，以及由预付费积分计费的 Claude Sonnet 5.5 (thinking) 和 Claude Opus 5.5 (thinking)。

**保留理由**：给出 Workspace 按量计费资格的对照表、管理员开通流程与生效等待时间，以及该路径下的模型范围和第三方模型计费规则。

---

Google Workspace 账号

使用你的 Google Workspace `@yourcompany.com` 账号配合 Google Antigravity——无需 Google Cloud 项目。Workspace 管理员可以在 **[Gemini Admin Console](https://gemini.admin.google.com)** 中使用 **Gemini Team plans**、**Pay-as-you-go** 预付费积分，或两者叠加来启用 Antigravity（_标准 Google Workspace 订阅不会自动包含 Antigravity 用量_）：

*   **[Gemini Team plans](#gemini-team-plans)**：可预测的每用户配额（**Team Standard** 或 **Team Premium**，最多 200 个席位），可带或不带 Google Workspace。
*   **[Pay-as-you-go（预付费积分）](#onboarding-workflow)**：符合条件的 Google Workspace 组织可用的共享预付费积分，无席位费或席位上限。

## Gemini Team plans

更倾向于可预测的每席位用量，而不是（或叠加于）Workspace pay-as-you-go？直接订阅并在 Gemini Admin Console 中管理席位——无需 Google Cloud 设置：

*   **[开始 Team Standard 试用](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)** 或 **[购买 Team Premium](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)**（用量多 5 倍；参见 [套餐与定价](https://antigravity.google/pricing?tab=business)）。
*   **共享每用户配额**：每个席位包含 Antigravity 与 Gemini agent 共享的每用户配额。
*   **条款与隐私**：受 [Antigravity 服务条款](https://antigravity.google/terms) 和 [Google 隐私政策](https://antigravity.google/privacy) 管辖；默认情况下，Gemini Team plans 中由 Antigravity 处理的数据不用于训练 AI 模型。

完整设置步骤、包含的模型和合规范围见 **[Gemini Team plans](https://antigravity.google/docs/teams)**。

## Pay-as-you-go 资格

虽然 **Gemini Team plans** 面向任何企业开放，但使用预付费积分的 Workspace pay-as-you-go 有特定的订阅要求：

| 状态 | Google Workspace 订阅与能力 |
| --- | --- |
| **符合条件** | 在[支持的地区](https://antigravity.google/docs/faq#business-and-workspace-regional-availability)直接在线购买的付费、刷卡支付的 Google Workspace **Business**（Starter、Standard、Plus）和 **Enterprise**（Starter、Standard、Plus）订阅，**无席位上限**。 |
| **不符合条件** | 发票（线下条款）、经销商管理、非刷卡支付方式（如 PayPal 或 SEPA）、免费试用，以及 [Education](#google-workspace-for-education)、Nonprofit、Frontline 或 Essentials 版本。 |
| **合规边界** | 不支持 BYOID / Workforce Identity Federation、区域数据驻留（DRZ）、VPC Service Controls、自助 Cloud Audit Logs（或 Cloud Logging 存储桶上的 CMEK），也不支持 [Google Cloud 合规服务](https://cloud.google.com/security/compliance)（如 HIPAA）。 |

*   **条款与隐私**：受 [Antigravity 服务条款](https://antigravity.google/terms) 和 [Google 隐私政策](https://antigravity.google/privacy) 管辖；默认情况下，使用预付费积分时由 Antigravity 处理的数据不用于训练 AI 模型。

如果你的组织不符合这些要求，请改为在 Google Cloud 上部署 [Gemini Enterprise plans](https://antigravity.google/docs/enterprise)，或通过 Gemini API 连接 [Google Cloud 项目](https://antigravity.google/docs/gemini-api)。

## 账号与支持的客户端

*   **已验证的工作账号**：使用经过域名验证或邮箱验证的 `@yourcompany.com` 账号登录。`@gmail.com` 账号（包括个人账号和 Google Workspace Individual）使用[个人套餐](https://antigravity.google/docs/plans)。
*   **支持的客户端**：**Antigravity App**、**Antigravity CLI（`agy`）** 和 **[IDE 扩展](https://antigravity.google/docs/ide/extensions)**（VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 和 Xcode）。如果管理员已启用，**[Remote Control](https://antigravity.google/docs/remote-control)** 和 **[Remote Agents](https://antigravity.google/docs/remote-agents)**（`antigravity.google.com/remote`）也可用。
*   **不支持**：独立的 Antigravity IDE 仅适用于个人 Google 账号，**Antigravity Web** 不支持 **Gemini Enterprise** 账号。

积分如何与其他套餐配合使用

Workspace 预付费积分不覆盖 **Google AI Studio**（它需要 Google Cloud Billing 账号）。现有的 [Gemini Enterprise 许可证](https://antigravity.google/docs/enterprise) 和 [Google Cloud 项目计费](https://antigravity.google/docs/gemini-api) 可继续与 Workspace 套餐并行使用。

## 开通流程

选择你的角色以登录或为你的组织设置 Antigravity：

### 面向开发者

#### 使用工作账号登录

1.  **安装受支持的客户端**
    
    [下载 Antigravity App、安装 Antigravity CLI 或添加 IDE 扩展](https://antigravity.google/download)。
    
2.  **使用你的 `@yourcompany.com` 账号登录**
    
    *   **Antigravity App**：点击 **Continue with Google**，使用你的 `@yourcompany.com` 账号登录。
    *   **Antigravity CLI（`agy`）**：运行 `agy`，选择 **Continue with Google**，并使用你的 `@yourcompany.com` 账号登录。如需切换账号，请先运行 `/logout`。
    *   **IDE 扩展**：点击 **Sign In**，并完成使用 `@yourcompany.com` 账号的浏览器登录。
    
    ![Antigravity App 中的 Welcome to Antigravity 屏幕，显示 Continue with Google 按钮和 Use enterprise SSO (Workforce Identity Federation) 选项](images/img-01-804b29.png)
    
3.  **确认或请求你的套餐**
    
    *   **只有单个套餐可用**：Antigravity 会自动选择你的 Workspace 套餐。
        
    *   **有多个套餐可用**：在 **Select plan** 界面，于 **Your plans** 下选择你组织的套餐——列为 **`<Tier name> for <Organization>`**（例如 **Google Workspace Business Standard for acme.com** 或 **Google AI Expanded Access for acme.com**）——然后点击 **Next**。
        
        ![Antigravity App 中的 Select plan 屏幕，显示在 Your plans 下选中的 Google Workspace Business Standard for acme.com (Managed by acme.com)，旁边还有 Gemini Enterprise Plus - acme-cloud-prod (Location: Global) 和 Other plan options](images/img-02-2fe763.png)
        
    *   **未找到套餐**：你的组织尚未启用 pay-as-you-go：
        
        *   点击 **Get access through my organization**（或 **Request access**）向你的 Workspace 超级管理员发送邮件。
        *   或点击 **Use a Google Cloud project ID** 连接 [Google Cloud 项目](https://antigravity.google/docs/gemini-api) 或 [Gemini Enterprise 许可证](https://antigravity.google/docs/enterprise)。
        *   管理员启用 pay-as-you-go 并添加预付费积分后，重新打开 Antigravity 或前往 **Settings > Account > Manage**。
        
        ![Antigravity App 中尚未配置套餐时的 Select plan 屏幕，显示 No plan found for this account、Get access through my organization 按钮和 Use a Google Cloud project ID](images/img-03-40e018.png)
        
4.  **接受数据使用声明**
    
    首次使用企业账号登录时，查看 **Terms of Service & Data Use** 并点击 **Continue**。提示和响应不会用于训练模型。
    

#### 稍后管理你的套餐

*   **切换套餐或项目**：在 Antigravity App 中打开 **Settings > Account**，点击 **Your plan** 旁的 **Manage**。
*   **积分用尽时**：请 Workspace 管理员添加预付费积分或开启自动充值。
*   **可用模型**：有关包含的 Gemini 4 模型和管理员管理的第三方模型，见下方[支持的模型](#supported-models)。

#### 开始构建

登录后，探索核心 Antigravity 工作流——或在 [Learn with Antigravity](https://antigravity.google/docs/learn) 中尝试引导式演练：

[开始你的第一个项目](https://antigravity.google/docs/getting-started#start-a-project)在 App 中打开文件夹或隔离的 Git worktree，在仓库中运行 CLI，或从 IDE 中聊天。

[使用 @ 提及添加上下文](https://antigravity.google/docs/at-mentions)将文件、目录、符号和已连接工具直接附加到你的提示中。

[运行斜杠命令](https://antigravity.google/docs/slash-commands)在编辑前用 /plan 起草计划，用 /browser 测试 Web 应用，或用 /swarm 协调多 agent 运行。

[探索功能、技能和 MCP](https://antigravity.google/docs/features)浏览所有 App 和 CLI 功能，连接 MCP 服务器，并用技能和规则自定义 agent 行为。

### 面向管理员

#### 设置 pay-as-you-go

pay-as-you-go 默认关闭。开始之前，在 [Google Admin console](https://admin.google.com) 中确认已为你的用户开启 **Google Cloud Platform**（以及适用情况下的 Additional Google services）。

以 Workspace 超级管理员身份完成以下步骤：

1.  **打开 Usage & spend**
    
    登录 **[Gemini Admin Console](https://gemini.admin.google.com)**，在左侧导航中选择 **Usage & spend**（或者，如果显示的话，在 **Home** 或 **Developer tools > Antigravity** 的 **Manage pay-as-you-go usage** 旁点击 **Manage**）。
    
    *   你也可以从 [套餐与定价](https://antigravity.google/pricing?tab=business) 中的 **Get started** 或用户访问请求邮件中的链接开始。
    *   看到类似 `"Antigravity is not currently available in your subscription."` 的可用性通知？替代路径见 [pay-as-you-go 不可用](https://antigravity.google/docs/business/troubleshooting#pay-as-you-go-isnt-available)。

2.  **开启 pay-as-you-go**
    
    打开 **Pay-as-you-go usage**（或开通页面上的 **Pay-as-you-go**）。计费设置最多可能需要一分钟。
    
3.  **购买预付费积分**
    
    点击 **Buy credits**，使用你的 Workspace 支付资料完成购买。
    
    ![Acme Corp 的 Gemini Admin Console 中的 Usage & spend 页面，显示已开启 Pay-as-you-go usage，预付费余额为 $100.00，已启用 auto reload，并有 Buy credits 操作](images/img-04-14a13d.png)
    
    *   **条款**：用量受 [Antigravity 服务条款](https://antigravity.google/terms) 管辖（默认情况下公司数据不用于训练 AI 模型）；预付费积分购买受 [Supplemental Paid Credit Terms](https://cloud.google.com/terms/supplemental-paid-credit) 管辖。
    *   **计费实体**：费用由你计费国家/地区的 [Google Cloud 签约实体](https://cloud.google.com/terms/google-entity) 收取，在某些国家/地区这可能与你的 Google Workspace 计费实体不同。
    *   **现有 Cloud Billing 账号**：你无法在此关联现有 Cloud Billing 账号——如需改为对 Google Cloud 项目计费，请参阅 [Gemini API](https://antigravity.google/docs/gemini-api)。
4.  **设置自动充值（可选）**
    
    打开 **auto reload** 并设置**每月上限（monthly maximum）**，让积分在预算范围内自动补充。
    
5.  **审查 Antigravity 策略（可选）**
    
    打开 **Developer tools > Antigravity**（[`gemini.admin.google.com/antigravity`](https://gemini.admin.google.com/antigravity)）以配置权限预设、浏览器访问、MCP 服务器和模型可用性。
    
6.  **通知你的用户**
    
    初始访问最多需要 **15 分钟**激活（充值积分后最多 **5 分钟**）。通知任何请求了访问的用户，让他们可以使用 **Continue with Google** 登录——访问请求会直接发邮件给超级管理员，不会创建审批队列。
    

启用或禁用 Antigravity 访问

在 [Google Admin console](https://admin.google.com) 中的 **Apps > Additional Google services > Google Cloud Platform > AI developer tools settings** 下，通过允许或阻止 **AI developer tools** 来开启或关闭 Antigravity（默认启用，除非管理员已将其关闭）。安全、功能和模型策略仍保留在 Gemini Admin Console 中。不要仅在 Google Admin console 中禁用 **Gemini Enterprise** 服务来关闭 Antigravity。

#### 配置 Antigravity 设置并监控支出

Workspace pay-as-you-go 与 **Gemini Team** 套餐以及某些不在 Google Cloud console 中管理的 **Gemini Enterprise** 套餐共用 **[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)**（`gemini.admin.google.com/antigravity`）。完整指南请参阅：

*   **服务访问**：在 [Google Admin console](https://admin.google.com) 中开启或关闭 **AI developer tools** 访问。
*   **安全与本地策略**：**Permission preset**（**Request Review**、**Auto** 或 **Turbo**）、**Browser** 和 **MCP servers** 允许列表，以及强制关闭的遥测。
*   **远程功能**：**Remote Control**、**Hosted remote agents** 和 **Remote agent permission preset**。
*   **模型可用性**：面向第一方 Gemini 和第三方合作伙伴模型的 **Allowed models** 控制。
*   **用量与支出**：预付费积分余额、**Buy credits**、自动充值每月支出上限和积分条款。

## 支持的模型

**Gemini Team plans** 和 **Google Workspace pay-as-you-go** 包含以下模型，具体受管理员在 **Developer tools > Antigravity** 中的 **Allowed models** 设置约束：

*   **[Gemini 4 Carbon](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity)**、**[Gemini 4 Hydrogen](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity)** 和 **[Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity)**
*   **[Orchestrator](https://antigravity.google/docs/models#orchestrator)**：当 **Gemini 4 Carbon (`High`)** 和 **Gemini 4 Hydrogen (`High`)** 均被允许时，在 App 和 CLI 中自动可用。
*   **Claude Sonnet 5.5 (thinking)** 和 **Claude Opus 5.5 (thinking)**：从你组织的预付费积分余额中计费。

**Gemini 4 Argon** 和 **Gemini 3.8 Flash** 仅在 [Gemini Enterprise](https://antigravity.google/docs/business/models) 上可用。

工作与商业账号上的第三方模型

在 **Gemini Team plans** 中，基础套餐配额涵盖 Google Gemini 模型——第三方模型需要带预付费积分的 **pay-as-you-go**（免费试用期内不提供 pay-as-you-go 和第三方模型）。有关工作账号和商业账号（区别于个人 Google One 套餐）的完整要求，见 [如何在有工作账号的情况下访问第三方模型？](https://antigravity.google/docs/faq#how-can-i-access-third-party-models-with-a-work-account)。

## Google Workspace for Education

符合条件的 **18+** Google Workspace for Education 用户可以通过三种方式访问 Antigravity：

*   **免费层**：在你的机构允许的情况下，使用 Education 账号登录。
*   **付费个人套餐**：使用个人 `@gmail.com` 账号登录以订阅 **Google AI Pro** 或 **Google AI Ultra**（参见[套餐](https://antigravity.google/docs/plans)）。
*   **大学实验室和院系**：连接 [Google Cloud 项目或 API 密钥](https://antigravity.google/docs/gemini-api)，或在 Google Cloud console 中部署 [Gemini Enterprise](https://antigravity.google/docs/enterprise)。

**Google Workspace for Education** 不支持 Gemini Admin Console pay-as-you-go，K–12 或 18 岁以下账号不符合使用 Antigravity 的条件。

## 后续步骤

[网络与端点](https://antigravity.google/docs/business/networking)了解 Antigravity 所需的域名和端点指南。

[排查登录和访问问题](https://antigravity.google/docs/business/troubleshooting)解决缺少套餐、不支持的订阅通知、预付费余额耗尽和登录消息等问题。

[比较商业与企业路径](https://antigravity.google/docs/business)比较 Workspace pay-as-you-go 与 Google Cloud 项目（ADC、API 密钥、Python SDK、合作伙伴模型）以及 Gemini Enterprise。

[套餐与定价](https://antigravity.google/pricing?tab=business)查看 Google Workspace pay-as-you-go、Gemini Enterprise 和 Google Cloud 的商业定价。
