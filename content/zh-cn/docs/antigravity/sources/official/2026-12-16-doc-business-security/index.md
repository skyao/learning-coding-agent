---
title: "企业安全与管理员管控"
linkTitle: "企业安全与管理员管控"
date: 2026-12-16
originalTitle: "Google Cloud console"
sourceUrl: "https://antigravity.google/docs/business/security/"
altUrls: ["https://antigravity.google/docs/business/security.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Google Cloud 管理的 Gemini Enterprise 中，管理员可在 Gemini Enterprise > Settings > AI developer tools 集中管控 agent 权限、外部网络与 MCP 访问、多智能体能力和合规日志。页面用表格列出工作区文件边界、终端与沙箱、浏览器 agent、MCP 服务器、插件、多智能体命令、审计与用量日志等策略项、对应设置和初始默认值，例如文件边界默认 Deny、MCP 默认 Disabled、插件默认 Enabled。Google Cloud 独有的治理还包括 VPC Service Controls、Cloud Audit Logs 与 HIPAA 等合规要求。开发者可在管理员上限内叠加 Deny > Ask > Allow 本地规则，App 和 CLI 分别通过全局权限设置或 /permissions、~/.gemini/antigravity-cli/settings.json 配置，CLI 可用 --sandbox（macOS 的 seatbelt、Linux 的 bubblewrap、Windows 的 AppContainer）。

**保留理由**：汇总了企业版管理员策略的默认值、版本要求和 Admin Console 与 Google Cloud console 两套管理面对客户端权限的不同约束规则。

---

Google Cloud 控制台

在 Google Cloud 托管的 Gemini Enterprise 中，管理员在 **Gemini Enterprise > Settings > AI developer tools** 下集中管控智能体权限、外部网络/MCP 访问、多智能体能力和合规日志记录（[Google Cloud 设置参考](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings)）。

在 Gemini Admin Console 中管理 Antigravity？

*   **Gemini Team 计划、Workspace 和 Google 托管的 Gemini Enterprise**：在 **[Gemini Admin Console 指南](https://antigravity.google/docs/business/gemini-admin-console)**中配置权限预设、浏览器/MCP 允许列表、远程功能和允许的模型。
*   **仅限 Google Cloud 的治理**：**VPC Service Controls**、自助式 **Cloud Audit Logs**（Cloud Logging 存储桶支持 CMEK）以及 [Google Cloud 合规方案](https://cloud.google.com/security/compliance)（如 **HIPAA**）需要 Google Cloud 托管的 [Gemini Enterprise](https://antigravity.google/docs/enterprise)。_（Gemini Admin Console 中 Gemini Enterprise 的合规日志记录需按需启用。）_
*   **在你的网络上阻止个人账户** _（仅限 Gemini Enterprise 和 Google Cloud 项目部署）_：请参见[阻止使用个人 Google 账户登录](https://antigravity.google/docs/business/networking#prevent-sign-in-with-personal-accounts)。

## 集中式 Gemini Enterprise 策略

**Settings > AI developer tools** 中的每项管理员控件、其初始默认值以及对应的功能指南：

| 策略领域 | Google Cloud 控制台设置 | 默认值 | 行为及关联的功能指南 |
| --- | --- | --- | --- |
| **工作区文件边界** | **Outside of file access policy** | `Deny` | 控制对活动工作区之外文件的访问（`Deny`、`Always ask` 或 `Allow`）。_切换到 `Always ask` 以便外部路径弹出审批提示。_ 参见[权限](https://antigravity.google/docs/permissions)。 |
| **终端与沙箱** | **Terminal auto-execution mode** 和 **Sandbox mode** | `Require review` / `Disabled` | 要求审批（`Require review`）、在 OS 容器中隔离命令（`Proceed in sandbox`），或强制执行 **Sandbox mode**。参见[终端沙箱](https://antigravity.google/docs/sandbox)。 |
| **浏览器智能体** | **Browser access**、**Allowed URLs** 和 **Browser JavaScript auto-execution mode** | `Disabled` | 启用 [`/browser`](https://antigravity.google/docs/browser)，将导航限制为显式 URL 允许列表，并管控 JavaScript 执行（`Disabled`、`Request review`、`Allowed`）。 |
| **MCP 服务器** | **MCP servers** 和 **Allowed server configuration** | `Disabled` | 启用[模型上下文协议（Model Context Protocol，MCP）](https://antigravity.google/docs/mcp)，并可选择强制执行 `local_servers` 和 `remote_servers` 的 JSON 允许列表。_（JetBrains IDE 和 Android Studio 等基于 ACP 的 IDE 扩展需要此项）。_ |
| **插件** | **Enable agent plugins** 和 **Enable the plugin marketplace** | `Enabled` | 管控[智能体插件](https://antigravity.google/docs/plugins)和[插件市场](https://antigravity.google/docs/marketplace)（App `v2.36.0+`、CLI `v1.5.16+`，另支持 MDM `admin_settings.json`）。参见[配置插件设置](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#configure-plugin-settings)。 |
| **多智能体命令** | **`/boost` command** 和 **`/teamwork` command** | `Enabled` | 管控 [`/boost`](https://antigravity.google/docs/boost)（App `v2.18.0+`、CLI `v1.2.10+`）和 [`/teamwork`](https://antigravity.google/docs/teamwork) + [`/swarm`](https://antigravity.google/docs/swarm)（`/swarm` 需要 App `v2.32.0+`、CLI `v1.5.7+`）以管理 token 使用量。 |
| **审计与用量日志** | **Prompts and responses logging** 和 **Metadata logging** | `Disabled` | 在你的 Google Cloud 项目中记录开发者提示词/响应和第三方模型 token 元数据。Google 从不将这些日志用于模型训练或人工审阅。 |

## Cloud Audit Logs 与 VPC Service Controls

请求与响应审计日志

将提示词、响应和 token 消耗日志直接存储在组织的 Google Cloud 项目中，以供安全和合规审阅。[配置日志记录](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/request-response-logging)

VPC Service Controls（VPC-SC）

将 Business AI Code API（`businessaicode.googleapis.com`）、Discovery Engine API（`discoveryengine.googleapis.com`）和 Gemini Platform API（`aiplatform.googleapis.com`）加入你的 VPC-SC 边界，以防止数据外泄。[配置 VPC-SC](https://docs.cloud.google.com/gemini/enterprise/docs/use-vpc-service-controls)

## 开发者侧权限与人工参与控制

在管理员设定的边界内，开发者可以针对第一方 Gemini 以及（在启用的情况下）Anthropic Claude 模型叠加本地 `Deny > Ask > Allow` 规则。

### 管理员上限如何映射到客户端设置

| 管理界面 | 开发者权限的工作方式 |
| --- | --- |
| **Google Cloud 控制台**（`Settings > AI developer tools`） | 开发者会看到单项文件访问、终端自动执行和沙箱控件，这些控件被限制在管理员设定的上限内（而不是捆绑的 **Permission preset** 或 **Auto** 模式）。 |
| **[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)** _（Gemini Team 计划、Workspace、Google 托管的 Enterprise）_ | 管理员的 **Permission preset**（**Request Review**、**Auto** \[默认\] 或 **Turbo**）在 Antigravity App（`v2.37.0+`）中作为上限；开发者可以选择该预设或更严格的预设，并且在 **Turbo** 以下会移除通配符允许规则。在 Antigravity CLI（`agy`）中，组织管理的账户尚不提供 `auto` 模式，因此 **Request Review** 和 **Auto** 会强制执行沙箱内执行，在沙箱和工作区之外则弹出提示。 |
| **非托管的 [Google Cloud 按量付费](https://antigravity.google/docs/gemini-api)** | 当[终端沙箱](https://antigravity.google/docs/sandbox)可用时，开发者可以在 App（`v2.30.0+`）和 CLI（`v1.5.6+`）中选择任意预设，包括 **Auto**。 |

### 本地客户端配置

*   **Antigravity App 和 IDE 扩展**：在 **Settings > General > Global Permissions**（或你的扩展的权限设置）下配置细粒度的 `read_file`、`write_file`、`command`、`unsandboxed`、`read_url`、`execute_url` 和 `mcp` 规则。
*   **Antigravity CLI（`agy`）**：使用 `--sandbox` 运行（macOS 上为 `seatbelt`，Linux 上为 `bubblewrap`，Windows 上为 `AppContainer`），先用 [`/plan`](https://antigravity.google/docs/plan)（`--mode plan`）检查计划，并通过 `/permissions` 或 `~/.gemini/antigravity-cli/settings.json` 管理规则。

[智能体权限](https://antigravity.google/docs/permissions)App 和 CLI 中允许、询问和拒绝访问列表的完整语法与优先级规则。

[终端沙箱](https://antigravity.google/docs/sandbox)操作系统级沙箱如何隔离 shell 命令、文件系统路径和出站网络流量。

[工作区信任](https://antigravity.google/docs/workspace-trust)受限模式（Restricted Mode）如何在 Antigravity App 中阻止不受信任的仓库自定义配置，同时保持组织管理的自定义配置仍然生效。
