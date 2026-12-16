---
title: "Antigravity 商业与企业版"
linkTitle: "商业与企业版部署"
date: 2026-12-16
originalTitle: "Antigravity for business and enterprise"
sourceUrl: "https://antigravity.google/docs/business/"
altUrls: ["https://antigravity.google/docs/business.md"]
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

**内容摘要**：Antigravity 商业与企业部署覆盖 Antigravity App、Antigravity CLI（`agy`）、IDE 扩展和 Python SDK，并提供集中式管理员控制。原文对比四条接入路径：Gemini Team 计划最多 200 个席位，Google Workspace 按量预付额度为每席位 $0，Gemini Enterprise 提供不限席位和按 7 天池化配额，Gemini API 按 token 计费且不收席位费。管理员可在 Gemini Admin Console 或 Google Cloud 控制台控制 MCP 允许列表、`/browser` 访问、文件与终端沙箱以及模型可用性。商业版保留 Projects、Git worktrees、Skills、Rules、插件和多智能体命令等核心功能。原文说明提示词和响应不用于训练 AI 模型。

**保留理由**：汇总了四种商业接入方式的席位、计费、包含用量、适用模型与条款对比表，并列出管理员策略和数据隐私规则，是其他页面未集中给出的企业采购对照。

---

Antigravity 商业与企业版

在你的团队或组织中部署 Google Antigravity，支持 **Antigravity App**、**Antigravity CLI（`agy`）**、**[IDE 扩展](https://antigravity.google/docs/ide/extensions)** 和 **[Python SDK](https://antigravity.google/docs/sdk/overview)**，并提供集中式管理员控制。

选择与你的账号和计费设置匹配的接入路径：

[Gemini Team 计划](https://antigravity.google/docs/teams)在 Gemini Admin Console 中为任何团队部署 Gemini Team Standard 或 Team Premium（最多 200 个席位），无需任何 Google Cloud 设置。

[Google Workspace 账号](https://antigravity.google/docs/workspace)设置 Workspace 按量计费（pay-as-you-go）预付额度（prepaid credits）（每席位 $0，无需 Google Cloud 项目），或比较兼容 Workspace 的选项。

[Gemini Enterprise 计划](https://antigravity.google/docs/enterprise)在 Gemini Admin Console 或 Google Cloud 控制台中部署具有池化配额和不限席位的 Gemini Enterprise。

[Gemini API](https://antigravity.google/docs/gemini-api)通过 Gemini Platform API（Google Cloud）或 Gemini API 密钥（Google AI Studio）按 token 计费，席位费为 $0。

## 比较商业访问选项

| 详情 | [Gemini Team 计划](https://antigravity.google/docs/teams) | [Google Workspace 按量计费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go) | [Gemini Enterprise 计划](https://antigravity.google/docs/enterprise) | [Gemini API](https://antigravity.google/docs/gemini-api) |
| --- | --- | --- | --- | --- |
| **席位与适用对象** | 最多 **200 个席位**<br>_（任何团队或小型企业，无论是否使用 Workspace）_ | **无席位费、无席位上限**<br>_（现有 Google Workspace 组织）_ | **不限席位**<br>_（大型组织）_ | **无席位费**<br>_（开发者、CI/CD、CLI 和 SDK）_ |
| **管理控制台** | [Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console) | [Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console) | [Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console) _（无需 GCP 设置）_<br>或 Google Cloud 控制台 _（BYOID、DRZ、VPC-SC、Audit Logs、HIPAA）_ | Google Cloud 控制台（`Gemini Platform API`）<br>或 Google AI Studio（`Gemini API`） |
| **包含的用量** | 按用户用量与 Gemini 智能体（agent）共享（**Team Standard**，或用量为 5 倍的 **Team Premium**；参见[计划与定价](https://antigravity.google/pricing?tab=business)） | 仅按消耗计费 | 每个 Standard/Plus 席位 7 天池化配额；按量计费仅按消耗计费 | 仅按消耗计费 |
| **计费与条款** | 按席位订阅<br>[Antigravity 条款](https://antigravity.google/terms) _（公司数据默认不用于训练）_ | 共享**预付额度**（可选自动充值）<br>[Antigravity 条款](https://antigravity.google/terms) _（公司数据默认不用于训练）_ | 席位许可证 + 可选的按量计费超额费用<br>[Google Cloud 条款](https://cloud.google.com/terms) | 按 token 的 Cloud Billing（[Google Cloud 条款](https://cloud.google.com/terms)）或 Google AI Studio |
| **模型** | • **Gemini 4 Neon**<br>• **Gemini 4 Carbon**<br>• **Gemini 4 Hydrogen**<br>• **[Orchestrator](https://antigravity.google/docs/models#orchestrator)**<br>• **Claude Sonnet 5.5 (thinking)**<br>• **Claude Opus 5.5 (thinking)**<br>_（Claude 通过按量计费预付额度使用；参见 [FAQ](https://antigravity.google/docs/faq#how-can-i-access-third-party-models-with-a-work-account)）_ | • **Gemini 4 Neon**<br>• **Gemini 4 Carbon**<br>• **Gemini 4 Hydrogen**<br>• **[Orchestrator](https://antigravity.google/docs/models#orchestrator)**<br>• **Claude Sonnet 5.5 (thinking)**<br>• **Claude Opus 5.5 (thinking)**<br>_（Claude 通过 **Allowed models** 管理）_ | • **Gemini 4 Neon**<br>• **Gemini 4 Carbon**<br>• **Gemini 4 Hydrogen**<br>• **[Orchestrator](https://antigravity.google/docs/models#orchestrator)**<br>• **Claude Sonnet 5.5 (thinking)**<br>• **Claude Opus 5.5 (thinking)**<br>_（Claude 通过 Google Cloud 控制台[选择启用](https://antigravity.google/docs/business/models)）_ | • **Gemini 4** 以及你的 Google Cloud 项目或 API 密钥上启用的合作伙伴模型<br>• **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** |

大多数团队无需 Google Cloud 项目

**[Gemini Team 计划](https://antigravity.google/docs/teams)** 和 **[Google Workspace 按量计费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)** 在 Gemini Admin Console 中依据 [Antigravity 服务条款](https://antigravity.google/terms)运行，无需 Google Cloud 设置（参见[计划与定价](https://antigravity.google/pricing?tab=business)）。**Gemini Enterprise** 和 **Google Cloud 项目**会增加 Google Cloud 计费、身份、数据驻留和治理，并适用 [Google Cloud 服务条款](https://cloud.google.com/terms)。Workspace 预付额度不涵盖 Google AI Studio。

## 商业计划与 Antigravity 其他部分的关系

商业和企业账号使用主文档中记录的相同核心工作流，并在此基础上叠加组织级策略：

相同的核心智能体功能

使用 [Projects（项目）](https://antigravity.google/docs/projects)、Git 工作树（worktrees）、[提及（Mentions）](https://antigravity.google/docs/at-mentions)、[产物（Artifacts）](https://antigravity.google/docs/artifacts)、[技能（Skills）](https://antigravity.google/docs/skills)、[规则（Rules）](https://antigravity.google/docs/rules)、[自定义子代理（subagents）](https://antigravity.google/docs/subagents)、[插件（Plugins）](https://antigravity.google/docs/plugins)，以及多智能体命令（[`/plan`](https://antigravity.google/docs/plan)、[`/boost`](https://antigravity.google/docs/boost)、[`/teamwork`](https://antigravity.google/docs/teamwork)、[`/swarm`](https://antigravity.google/docs/swarm)）。

支持的形态

适用于 **[Antigravity App](https://antigravity.google/docs/overview)**、**[CLI](https://antigravity.google/docs/cli/using)**（交互式和[无头 `agy -p`](https://antigravity.google/docs/cli/headless)）、**[IDE 扩展](https://antigravity.google/docs/ide/extensions)** 和 **[Python SDK](https://antigravity.google/docs/sdk/overview)**。Gemini Team 计划与 Workspace 按量计费还支持 **[Remote Control](https://antigravity.google/docs/remote-control)** 和 **[Remote Agents](https://antigravity.google/docs/remote-agents)**。

管理员策略

通过 **[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)** 或 Google Cloud 控制台控制 [MCP 允许列表（allowlists）](https://antigravity.google/docs/mcp)、[`/browser` 访问](https://antigravity.google/docs/browser)、[文件和终端沙箱化](https://antigravity.google/docs/permissions)以及[模型可用性](https://antigravity.google/docs/business/models)。

条款与数据隐私

提示词和响应不会用于训练 AI 模型。使用受 [Antigravity 服务条款](https://antigravity.google/terms)（Gemini Team 计划与 Workspace）或 [Google Cloud 服务条款](https://cloud.google.com/terms)（Enterprise 与 Gemini Platform API）约束。

## 管理、安全与参考

在 **[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)** 中管理 **Gemini Team 计划**、**Workspace 按量计费**以及某些不在 Google Cloud 控制台中管理的 **Gemini Enterprise** 计划。对于 **Google Cloud 托管**的部署，请使用下方的参考指南：

[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)配置权限预设、浏览器和 MCP 控制、Remote Control、托管远程智能体、允许的模型以及预付额度。

[身份验证](https://antigravity.google/docs/business/authentication)使用 Google Cloud SSO、Workforce Identity Federation（BYOID）、无头 ADC 或 API 密钥登录开发者。

[Google Cloud 控制台](https://antigravity.google/docs/business/security)配置沙箱、文件、浏览器、MCP 和多智能体控制、提示词审计日志以及 VPC Service Controls。

[模型与混合执行](https://antigravity.google/docs/business/models)查看包含的 Gemini 模型、启用 Anthropic Claude 合作伙伴模型，并配置推理力度（reasoning effort）。

[网络与端点](https://antigravity.google/docs/business/networking)配置全球、`us` 和 `eu` 区域端点、防火墙/mTLS 允许列表以及 Private Service Connect。

[故障排查](https://antigravity.google/docs/business/troubleshooting)修复缺失许可证、服务代理错误、区域 PSC 证书不匹配，并收集支持日志。
