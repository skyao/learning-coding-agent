---
title: "安全概览"
linkTitle: "安全概览"
date: 2026-12-16
originalTitle: "Security overview"
sourceUrl: "https://docs.grok.com/build/agents-window/security"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档把 Grok Build 的访问控制按身份、凭据、会话、网络、OAuth 应用与可信签发者、工作负载、审计分层，回答“谁是谁、凭据能做什么、请求来自哪里、事后发生了什么”四个问题。大多数控制位于组织和团队 dashboard 的 Security 与 API Keys 页面，修改需要对应团队或组织的管理员角色。可信签发者由自己的身份提供商或后端签发短期 JWT，Grok Build 换取最长 1 小时有效的访问令牌，且仅在所属团队或组织内可用。审计日志记录支持的登录、凭据和安全设置事件，但可信身份的变更目前不会出现在审计日志中。

**保留理由**：汇总了各安全控制层的归属页面、管理员权限和审计覆盖边界。

---

安全概览（Security overview）

Grok Build 的访问控制回答四个问题：一个人是谁、一项凭据能做什么、请求来自哪里，以及事后发生了什么。团队和组织管理员通过 dashboard 及其背后的 API 管理这些控制。

这些控制大多位于组织或团队 [dashboard](https://grok.com/dashboard) 的 **Security** 和 **API Keys** 页面。你需要在该团队或组织上拥有管理员角色才能更改它们。

## 各控制层如何协同

| 层 | 控制什么 | 延伸阅读 |
| :--- | :--- | :--- |
| **身份** | 谁可以登录，以及账户如何创建和移除。 | [SSO](https://docs.grok.com/build/agents-window/account/teams/sso)、[SCIM](https://docs.grok.com/build/agents-window/account/teams/scim)、[身份与访问管理](https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management) |
| **凭据** | 脚本、服务或集成在没有人员在场时能做什么。 | [API 密钥与服务令牌](https://docs.grok.com/build/agents-window/security/api-keys)、[服务账户](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts) |
| **会话** | 每个人在哪里登录，以及如何结束该访问。 | [会话管理](https://docs.grok.com/build/agents-window/security/sessions) |
| **网络** | 哪些地址可以访问 Grok Build，以及 agent 可以访问哪些目标。 | [网络控制](https://docs.grok.com/build/agents-window/security/network-controls) |
| **OAuth 应用与可信签发者** | 哪些第三方应用可以代表批准它们的用户行事，以及你自己的哪些后端可以为你的团队及其成员签发令牌。 | [OAuth 应用](https://docs.grok.com/build/agents-window/security/oauth-applications)、[可信签发者](https://docs.grok.com/build/agents-window/security/trusted-issuers) |
| **工作负载** | 机器如何在没有存储密钥的情况下证明自己的身份。 | [工作负载身份](https://docs.grok.com/build/agents-window/security/workload-identity) |
| **审计** | 安全事件和管理员更改的记录。 | [审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs) |

## 身份

身份是基础层。用 [SSO](https://docs.grok.com/build/agents-window/account/teams/sso) 连接你的身份提供商，让人们使用你控制的账户登录；并通过 [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim) 配置他们，以便在有人离开时终止访问。角色决定谁可以更改安全设置。见[成员与角色](https://docs.grok.com/build/agents-window/account/teams/members)。

## 凭据

凭据在无人到场时也能行动，因此每一项都应当只承担一项职责。Grok Build 的 API 密钥带有一组权限和一个你在创建时选择的到期日期。服务账户赋予自动化一个不依附于员工的独立身份。

从 [API 密钥与服务令牌](https://docs.grok.com/build/agents-window/security/api-keys)开始。

## 会话

每次登录都会在一个客户端上创建一个会话：浏览器、桌面应用、TUI 或移动应用。成员可以查看并撤销自己的会话。管理员也可以对其团队或组织的成员执行相同操作。

见[会话管理](https://docs.grok.com/build/agents-window/security/sessions)。

## 网络

有两类控制适用于网络流量，它们的方向相反：

* **入站（Inbound）**：IP 允许列表限制你的成员可以从哪些地址登录和调用 Grok Build。
* **出站（Outbound）**：网络访问设置限制 agent 可以访问的目标。

见[网络控制](https://docs.grok.com/build/agents-window/security/network-controls)。

## OAuth 应用与可信签发者

Grok Build 外部的软件可以在你允许的范围内代表用户行事。两者的区别在于由谁批准访问。

* **OAuth 应用（OAuth applications）**：合作伙伴或内部应用把用户引导到 Grok Build 的同意页面，并获得其批准访问的令牌。当应用服务于你团队或组织之外的用户，或当每个用户都必须同意时，使用这种方式。见 [OAuth 应用](https://docs.grok.com/build/agents-window/security/oauth-applications)。
* **可信签发者（Trusted issuers）**：你自己的身份提供商或后端签发一个短期 JWT，Grok Build 将其换取有效期最长为 1 小时的访问令牌。该令牌仅在拥有该签发者的团队或组织内部有效，例如用于在你运行的机器上[让成员登录 CLI](https://docs.grok.com/build/agents-window/security/trusted-issuers/cli)。管理员选择范围和令牌有效期，这种配置本身就是批准：成员不会看到同意页面。见[可信签发者](https://docs.grok.com/build/agents-window/security/trusted-issuers)。

## 工作负载

机器可以出示签名的 OIDC 令牌来代替存储的密钥。云智能体使用它来访问你的云，自托管池控制器（self-hosted pool controller）使用它登录 Grok Build。

见[工作负载身份](https://docs.grok.com/build/agents-window/security/workload-identity)。

## 审计

审计日志记录受支持的登录、凭据和安全设置事件。对可信身份的更改目前不会出现在审计日志中。在 dashboard 中查看可用事件，通过 Admin API 拉取它们，或将其流式传输到你的 SIEM。见[审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs)。

## 相关

* [安全与隐私加固](https://docs.grok.com/build/agents-window/enterprise/security-hardening)：整个产品的推荐配置。
* [隐私与数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance)：Grok Build 如何处理你的代码和数据。
* [租户限制](https://docs.grok.com/build/agents-window/enterprise/tenancy-restriction)：将你的网络限制在经批准的 Grok Build 团队中。
* [Agentic 设置](https://docs.grok.com/build/agents-window/account/teams/agentic-settings)：在聊天中查看和更新团队设置，带有网页审批和审计日志。
* [Agent 安全](https://docs.grok.com/build/agents-window/agent/security)和[云智能体安全](https://docs.grok.com/build/agents-window/cloud-agent/security)：agent 如何被沙箱化。
