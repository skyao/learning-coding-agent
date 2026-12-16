---
title: "Gemini Team 套餐"
linkTitle: "Gemini Team 套餐"
date: 2026-12-16
originalTitle: "Gemini Team plans"
sourceUrl: "https://antigravity.google/docs/teams/"
altUrls: ["https://antigravity.google/docs/teams.md"]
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

**内容摘要**：介绍 Gemini Team 套餐：为组织提供最多 200 个席位、可预测的每用户 Antigravity 用量以及 Gemini Admin Console 中的集中管理员控制，无需 Google Cloud 项目或现有 Google Workspace 订阅。套餐分为 Team Standard（入门团队，每席位订阅、每用户配额与 Gemini agent 共享）和 Team Premium（每用户用量为 5x），搭配 Google Workspace 的团队和没有的团队均可使用，超出包含配额可选用 Gemini Admin Console 中的预付费额度或 Workspace 按量付费，免费试用期间不可用按量付费和第三方模型。设置步骤包括订阅套餐、在 Google Admin console 确认 AI developer tools 访问已开启、在 Gemini Admin Console 分配席位并管理安全与功能及模型策略，以及用 @yourcompany.com 账号通过 Continue with Google 登录。基础配额覆盖 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen 及 Orchestrator（同时允许 Carbon 和 Hydrogen 时），第三方模型 Claude Sonnet 5.5 (thinking) 与 Claude Opus 5.5 (thinking) 通过按量付费预付费额度提供，Gemini 4 Argon 和 Gemini 3.8 Flash 仅限 Gemini Enterprise。默认不使用公司数据训练 AI 模型，但 Gemini Team 套餐不支持区域数据驻留 (DRZ)、Workforce Identity Federation (BYOID)、VPC Service Controls、自助 Cloud Audit Logs 及 HIPAA 等 Google Cloud 合规；需要超过 200 席位、池化配额、发票计费或 Google Cloud 合规控制时应选 Gemini Enterprise。

**保留理由**：列出 Gemini Team 套餐的席位上限、配额共享与超额规则、模型可用范围、完整设置步骤及不支持的合规特性，其他资料没有这些套餐细节。

---

Gemini Team 套餐

**Gemini Team** 套餐为组织提供最多 **200 个席位**、可预测的每用户 Antigravity 用量，以及 **[Gemini Admin Console](https://gemini.admin.google.com)** 中的集中式管理员控制——无需 Google Cloud 项目或现有 Google Workspace 订阅。

## 套餐与包含用量

面向[支持区域](https://antigravity.google/docs/faq#business-and-workspace-regional-availability)内的任何团队或企业（无论是否使用 Google Workspace），Standard 和 Premium 合计最多 **200 个席位**（参见 [Plans and pricing](https://antigravity.google/pricing?tab=business)）：

Team Standard

每席位订阅，包含每用户配额（与 Gemini 智能体共享），适合刚开始使用的团队。

[开始 Team Standard 试用 →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)

Team Premium

每席位订阅，每用户用量为 **5 倍**，适合高用量工程团队。

[购买 Team Premium →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)

*   **共享每用户配额**：每个已授权席位包含 Antigravity 与 Gemini 智能体共享的每用户配额。进一步了解 Gemini Team 套餐中的[模型可用范围](https://antigravity.google/docs/faq#how-do-i-access-third-party-models-with-a-work-account)。
*   **可选的按量付费超额使用**：在 Gemini Admin Console 中添加共享预付费额度，以使用超出包含的每用户上限的用量——或将 Gemini Team 套餐与 [Workspace 按量付费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)叠加使用。按量付费和第三方合作伙伴模型（例如 Claude）在免费试用期间不可用。

## 设置 Gemini Team 套餐

1.  **订阅 Team Standard 或 Team Premium**
    
    选择 **[开始 Team Standard 试用](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)** 或 **[购买 Team Premium](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)**，并使用你的 `@yourcompany.com` 工作邮箱登录。无需现有 Google Workspace 订阅或 Google Cloud 项目。
    
2.  **确认已开启 Antigravity 访问权限**
    
    Antigravity 的开启或关闭在 [Google Admin console](https://admin.google.com) 的 **Apps > Additional Google services > Google Cloud Platform > AI developer tools settings** 下管理。确认已允许访问 **AI developer tools**（除非管理员已将其关闭，否则默认启用）。
    
3.  **分配席位并配置策略**
    
    打开 **[Gemini Admin Console](https://gemini.admin.google.com)** 分配席位（合计最多 200 个），并管理 [Antigravity 安全、功能和模型策略](https://antigravity.google/docs/business/gemini-admin-console)——包括允许的模型、权限预设（**Request Review**、**Auto** 或 **Turbo**）、远程控制（Remote Control）、托管远程智能体（Hosted remote agents）、浏览器访问和 MCP 服务器。
    
4.  **登录 Antigravity**
    
    团队成员安装受支持的客户端，并使用 `@yourcompany.com` 账号通过 **Continue with Google** 登录（参见[登录步骤](https://antigravity.google/docs/workspace#sign-in-with-a-workspace-account)）。
    

## 模型与支持的界面

*   **包含的 Gemini 模型**：基础套餐配额涵盖 **Gemini 4 Neon**、**Gemini 4 Carbon**、**Gemini 4 Hydrogen** 和 **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** _（当同时允许 Carbon 和 Hydrogen 时）_。
*   **第三方模型**：**Claude Sonnet 5.5 (thinking)** 和 **Claude Opus 5.5 (thinking)** 可经由**按量付费**使用预付费额度，需在 Gemini Admin Console 中启用（参见[第三方模型 FAQ](https://antigravity.google/docs/faq#how-can-i-access-third-party-models-with-a-work-account)）。
*   **仅限企业版（Enterprise）的模型**：**Gemini 4 Argon** 和 **Gemini 3.8 Flash** 仅在 [Gemini Enterprise](https://antigravity.google/docs/business/models) 上可用。
*   **支持的客户端**：**Antigravity App**、**Antigravity CLI（`agy`）**、**[IDE 扩展](https://antigravity.google/docs/ide/extensions)**（VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 和 Xcode），以及由管理员启用的**[远程控制](https://antigravity.google/docs/remote-control)**和**[远程智能体](https://antigravity.google/docs/remote-agents)**（`antigravity.google.com/remote`）。独立的 Antigravity IDE 仅供个人 Google 账号使用。

## 条款与合规范围

Team Standard 和 Team Premium 的使用受 [Antigravity 服务条款](https://antigravity.google/terms)和 [Google 隐私声明](https://antigravity.google/privacy)约束。默认情况下，你的公司数据不会被用于训练 AI 模型。**区域数据驻留（DRZ）**、**Workforce Identity Federation（BYOID）**、**VPC Service Controls**、自助式 **Cloud Audit Logs**（以及 Cloud Logging 存储桶上的 CMEK），以及 **HIPAA** 等 [Google Cloud 合规产品](https://cloud.google.com/security/compliance)在 Gemini Team 套餐中不受支持。

需要 Google Cloud 治理或超过 200 个席位？

需要超过 200 个席位、池化配额、发票计费或 Google Cloud 合规控制的组织，应在 Google Cloud 上部署 **[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)**。

## 相关指南

[Google Workspace 账号](https://antigravity.google/docs/workspace)设置 Workspace 按量付费预付费额度、检查版本资格并管理 Gemini Admin Console 设置。

[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)部署具有无限席位、池化配额和 Google Cloud 合规控制的 Gemini Enterprise。
