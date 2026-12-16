---
title: "企业部署问题排查"
linkTitle: "企业部署问题排查"
date: 2026-12-16
originalTitle: "Business troubleshooting"
sourceUrl: "https://antigravity.google/docs/business/troubleshooting/"
altUrls: ["https://antigravity.google/docs/business/troubleshooting.md"]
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

**内容摘要**：汇总 Gemini Team 套餐、Google Workspace、Gemini Enterprise 和 Google Cloud 部署中常见的登录、套餐选择、计费、IAM、策略与区域网络问题。列出 No plan found、登录时出现多个套餐或许可证、误登个人账号、Android Studio 不支持 BYOID、预付费余额不足、每周共享配额耗尽、支付信息待更新等报错的原因和解决方式。IAM 部分要求项目关联相应结算账号、开启 AI developer tools 并为用户分配席位与 roles/discoveryengine.agentspaceUser，管理员还需该角色才能登录；缺少服务代理时可开关 AI developer tools 或用 gcloud beta services identity create 重建并绑定 roles/businessaicode.serviceAgent。策略部分指出 Google Cloud 控制台首次设置时外部文件访问策略默认为 Deny，需改为 Always ask，MCP servers 和 Browser access 默认禁用；还给出 us 或 eu 区域 x509 证书不匹配时的区域 Private Service Connect 路由方案。文档提醒购买 Gemini Enterprise 订阅前先启用 discoveryengine.googleapis.com 和 businessaicode.googleapis.com 并等待约 5 分钟，并列出 CLI 与 Antigravity App 在 Linux、macOS、Windows 上供支持排查的日志路径。

**保留理由**：集中列出企业部署下具体报错文本、对应原因与解决步骤，以及购买许可证前的 API 启用顺序、服务代理命令和各平台诊断日志路径。

---

企业部署问题排查

使用本指南解决 **Gemini Team 套餐**、**Google Workspace**、**Gemini Enterprise** 和 **Google Cloud** 部署中常见的登录、套餐选择、计费、IAM、策略和区域网络问题。

## 常见登录与许可证问题

### 登录与套餐选择

****未找到套餐（No plan found）**（或 _No plan found for this account_）：**

*   **原因**：尚未设置 Workspace 按量付费、预付费额度为 `$0`、Google Admin console 中关闭了 **Google Cloud Platform**，或者你的 Workspace 订阅不符合条件。
*   **解决方法**：点击 **Get access through my organization**（或 **Request access**），或请 Workspace 超级管理员在 [Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console) 中开启 **Pay-as-you-go usage** 并添加预付费额度（参见[设置按量付费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)）。如需改为连接 Google Cloud 项目，点击 **Use a Google Cloud project ID**（参见 [Gemini API](https://antigravity.google/docs/gemini-api)）。

****登录时出现多个套餐或许可证**：**

*   **原因**：你的账号通过多条路径获得访问权限（例如同时有 Workspace 按量付费和 Google Cloud 项目许可证）。
*   **解决方法**：在 **Select plan** 的 **Your plans** 下，选择你团队使用的套餐。Google Workspace 和 Gemini Admin Console 的套餐显示为 **`<Tier name> for <Organization>`**（例如 **Google Workspace Business Standard for acme.com** 或 **Google AI Expanded Access for acme.com**），而 Google Cloud 控制台许可证显示为 **Gemini Enterprise <Edition> - <project-id>**。

****使用个人账号或个人套餐登录，而不是企业套餐**：**

*   **原因**：使用 `@gmail.com` 账号登录，或在 **Select plan** 上选择了个人套餐。
*   **解决方法**：如果你登录的是工作账号，打开 **Settings > Account**，点击 **Your plan** 旁边的 **Manage**。如果你登录的是 `@gmail.com`，请注销（在 CLI 中运行 `/logout`），然后用工作账号点击 **Continue with Google**。

****Android Studio 中 BYOID 登录失败**：**

*   **原因**：Android Studio 不支持第三方 Workforce Identity Federation 提供商。
*   **解决方法**：使用 VS Code、JetBrains IDE、Antigravity App 或 Antigravity CLI（`agy`）。

### 计费、配额与预付费额度

****按量付费不可用**（订阅、免费试用或区域错误）：**

*   **错误消息**：`"Antigravity is not currently available in your subscription."`、`"Pay-as-you-go isn't available for this account yet"`、`"Pay-as-you-go usage isn't available during your free trial."` 或 `"Pay-as-you-go isn't available in your region"`。
*   **原因**：你的 Google Workspace 订阅按**发票（线下条款）**计费、通过**经销商（转售）**管理、使用**非银行卡支付方式**（如 PayPal 或 SEPA）、处于**免费试用**期、位于**不支持的国家/地区**，或属于不符合条件的版本（[Education](https://antigravity.google/docs/workspace#google-workspace-for-education)、Nonprofit、Frontline 或 Essentials）。
*   **解决方法**：Gemini Admin Console 按量付费需要已付费、直接在线购买、以银行卡支付的 Business 或 Enterprise 订阅（或 **Google AI Expanded Access** 附加项），且位于[支持区域](https://antigravity.google/docs/faq#business-and-workspace-regional-availability)。请在 [admin.google.com](https://admin.google.com) 结束免费试用以切换到付费订阅，或部署 [Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)（通过 Google Cloud 控制台、Google Cloud Sales 或授权经销商），或连接 [Google Cloud 项目或 API key](https://antigravity.google/docs/gemini-api)。

****支付信息或支付方式需要更新**：**

*   **错误消息**：`Your payment information needs to be updated.`（**Fix now**）或 `Your payment method needs updating`（**Update payment method**）。
*   **原因**：你的 Workspace 支付方式需要验证或授权批准，才能激活按量付费计费。
*   **解决方法**：在 [Gemini Admin Console](https://gemini.admin.google.com) 中点击 **Fix now**（或 **Update payment method**）更新银行卡或批准支付授权。在支付提醒解决之前，按量付费会一直保持关闭。

****组织的预付费余额已耗尽**：**

*   **错误消息**：`"Your organization's prepaid balance is insufficient. Contact your administrator to add prepaid credits."`
*   **原因**：共享预付费额度为 `$0` 或略微为负（由于异步用量扣减）、自动充值已关闭或达到月度上限，或者结算账号处于暂停/关闭状态。
*   **解决方法**：请 Workspace 超级管理员在 [Gemini Admin Console](https://gemini.admin.google.com) 中点击 **Buy credits**（清除任何负余额），或在 **Usage & spend** 下提高自动充值上限，并等待最多 **5 分钟**以恢复访问（或请 Cloud Billing 管理员提供自助式 Gemini Enterprise 额度）。如果开关被禁用并显示 `...Please make sure your payments info is updated in admin console.` 或 `...Please contact support.`，请在 [admin.google.com](https://admin.google.com) 更新支付详情或联系 **Google Workspace Support**。

****每周共享配额已耗尽**（显示重置时间）：**

*   **原因**：你的 Gemini Enterprise 版本的 7 天共享配额池（或单用户每周上限）已用完，且按量付费超额使用已关闭。
*   **解决方法**：等待显示出的配额重置时间，或请管理员启用超过配额后的按量付费使用。

### Gemini Enterprise 与 Google Cloud IAM

****此项目和位置未找到 Gemini Enterprise 许可证**：**

*   **错误消息**：`No Gemini Enterprise license was found for this project and location` 或 `No license available for this project and location`。
*   **原因**：缺少席位、区域开关被禁用，或结算账号不符合条件。
*   **解决方法**：在 Google Cloud 控制台中确认：(1) 你的项目关联到按发票计费或已升级的自助式 Cloud Billing 账户 _（从 Google Cloud Free Trial 升级）_，(2) 你的位置（`global`、`us` 或 `eu`）的 **AI developer tools** 开关为 **On**，以及 (3) 你的用户同时拥有已分配的席位（Standard/Plus）和 `roles/discoveryengine.agentspaceUser`。

****管理员可以在 Google Cloud 控制台中配置设置，但无法登录**：**

*   **原因**：缺少终端用户 IAM 角色。
*   **解决方法**：`roles/discoveryengine.agentspaceAdmin` 不授予终端用户访问权限。请同时为管理员授予 `roles/discoveryengine.agentspaceUser`。

****未找到服务代理 `SERVICE_AGENT_EMAIL`**：**

*   **原因**：项目上缺少 Business AI Code 服务身份。
*   **解决方法**：在 **Gemini Enterprise > Settings > AI developer tools** 中，将 **AI developer tools** 开关先切为 **Off** 再切回 **On** _（你的设置会被保留）_，或通过 `gcloud beta services identity create --service=businessaicode.googleapis.com --project=PROJECT_ID` 创建身份并绑定 `roles/businessaicode.serviceAgent`（[服务代理问题排查](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#service-agent-not-found)）。

### 策略、工具与网络

****智能体无法读取工作区文件夹之外的文件**：**

*   **原因**：初始安全策略默认值。
*   **解决方法**：
    *   **Google Cloud 控制台（Gemini Enterprise）**：在 **Gemini Enterprise > Settings > AI developer tools** 下，首次设置时 **Outside of file access policy** 默认为 `Deny`——将其切换为 `Always ask`，让开发者可以批准外部文件访问。
    *   **Gemini Admin Console（Gemini Team 套餐和 Workspace）**：在 **Developer tools > Antigravity > Security** 下，**Permission preset** 默认为 **Auto**（访问工作区外文件需要批准）；开发者可以批准提示，或管理员可以调整预设（参见 [Gemini admin console](https://antigravity.google/docs/business/gemini-admin-console)）。

****MCP 工具或 `/browser` 不可用**：**

*   **原因**：在 Google Cloud 控制台中默认禁用，或已被管理员关闭。
*   **解决方法**：
    *   **Google Cloud 控制台（Gemini Enterprise）**：在 **Gemini Enterprise > Settings > AI developer tools** 下启用 **MCP servers** 或 **Browser access**（默认禁用；参见[管理员控制与安全](https://antigravity.google/docs/business/security)）。
    *   **Gemini Admin Console（Gemini Team 套餐和 Workspace）**：检查 **Developer tools > Antigravity > Security**，确认 **MCP servers** 和 **Browser** 已打开（默认启用）。

****`us` 或 `eu` 区域中的 `x509` TLS 证书不匹配**：**

*   **原因**：全局 Private Google Access / PSC 通配符证书（`*.googleapis.com`）与多级 `*.<location>.rep.googleapis.com` 主机名不匹配。
*   **解决方法**：将 `businessaicode.<location>.rep.googleapis.com` 和 `aiplatform.<location>.rep.googleapis.com` 通过**区域** Private Service Connect 端点路由，同时让 `businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com` 继续使用全局端点。参见[网络与端点](https://antigravity.google/docs/business/networking#private-service-connect-psc-for-regional-endpoints)。

## 购买许可证前的 API 开通顺序

警告

**在购买新订阅前启用 `discoveryengine.googleapis.com` 和 `businessaicode.googleapis.com`**：如果未先启用 **Discovery Engine API**（`discoveryengine.googleapis.com`）和 **Business AI Code API**（`businessaicode.googleapis.com`），Google Cloud 控制台中的新 Gemini Enterprise 订阅购买可能无法开通 _（如果使用按量付费超额或第三方模型，还需启用 **Gemini Platform API**，`aiplatform.googleapis.com`）_。请在 Google Cloud 控制台中启用这些 API，并等待约 5 分钟传播后再完成购买。

## 供支持排查收集诊断日志

*   **Google Workspace 管理员**：从 [Gemini Admin Console](https://gemini.admin.google.com) 或 [Google Admin console](https://admin.google.com) 向 Google Workspace Support 创建 Tech 或 Billing 工单 _（不需要 Google Cloud Support 账号）_。
*   **Gemini Enterprise 和 Google Cloud 管理员**：向 Google Cloud Support 创建工单。
*   **开发者和终端用户**：将以下诊断信息交给组织的 IT 管理员（或通过 **Settings > Give Feedback** 并选中 **Attach Antigravity server logs** 提交应用内反馈）。

请附上任何错误消息（以及显示的 trace ID，如有）和最近一次会话的日志文件：

*   **Antigravity CLI**：
    *   **Linux 和 macOS**：`~/.gemini/antigravity-cli/cli.log` _（更早的会话日志位于 `~/.gemini/antigravity-cli/log/`）_
    *   **Windows**：`%USERPROFILE%\.gemini\antigravity-cli\cli.log` _（更早的会话日志位于 `%USERPROFILE%\.gemini\antigravity-cli\log\`）_
*   **Antigravity App**：
    *   **macOS**：`~/Library/Logs/Antigravity/language_server.log` _（以及 `main.log`）_
    *   **Linux**：`~/.config/Antigravity/logs/language_server.log` _（以及 `main.log`）_
    *   **Windows**：`%APPDATA%\Antigravity\logs\language_server.log` _（以及 `main.log`）_

## 相关页面

[Gemini admin console](https://antigravity.google/docs/business/gemini-admin-console)配置权限预设、浏览器和 MCP 控制以及预付费额度。

[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)查看计费前提条件、IAM 角色和 AI developer tools 设置。

[Gemini API 问题排查](https://antigravity.google/docs/gemini-api#troubleshooting)解决 aiplatform.endpoints.predict IAM 错误和 Model Garden 可用性问题。
