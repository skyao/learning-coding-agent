---
title: "会话管理"
linkTitle: "会话管理"
date: 2026-12-16
originalTitle: "Session management"
sourceUrl: "https://docs.grok.com/build/agents-window/security/sessions"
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

**内容摘要**：会话是用户在一个客户端（浏览器、桌面 app、TUI 或移动 app）上的一次登录，用户可在 dashboard 的 Active Sessions 或 Sessions 查看并撤销自己的会话，撤销只让该客户端退出而不影响其他会话。Sign out everywhere 可一次结束账户上的所有会话，并提供 Keep this browser signed in 和 Also revoke my personal API keys 两个选项，但不影响授权应用、服务账号持有的密钥和可信身份。团队和组织管理员可在 Security 页面的 Member sessions 查看和撤销成员会话；撤销某个会话不会移除成员或改变角色，也不会阻止再次登录，移除团队成员才会结束其账户上的所有会话（除非仍属于同一组织下的其他团队），并记入 `credentials_revoked` 审计事件。自动化可使用团队或组织 API key 的 View member sign-ins 和 Sign members out 权限。

**保留理由**：记录了会话查看与撤销的作用范围，以及成员会话管理、批量登出和撤销操作不覆盖的内容。

---

会话管理

会话（session）是在一个客户端（浏览器、桌面应用、TUI 或移动应用）上对 Grok Build 的一次登录。你可以查看账户上的每个会话并结束其中任意一个。团队和组织管理员可以对其成员执行相同操作。

撤销会话会让该客户端退出登录。该客户端必须重新登录才能开始新会话。

## 查看你的会话

在[仪表盘](https://grok.com/dashboard/my-settings?section=sessions)中打开你的设置，找到 **Active Sessions**（活跃会话）或 **Sessions**（会话）。列表会显示你账户上的每个活跃会话。

## 撤销会话

当你不再使用某台设备，或发现不认识的登录时，撤销该会话。

1. **找到会话**

   在会话列表中，找到你想要退出登录的客户端所在行。

2. **撤销它**

   在该行选择 **Revoke**（撤销）。如果弹出对话框要求确认，选择 **Revoke session**（撤销会话）。

撤销会话会让该客户端退出登录。你的其他会话保持登录状态。

## 在所有位置退出登录

**Sign out everywhere**（在所有位置退出登录）可一步结束你账户上的所有会话。它会让你从桌面应用、TUI、移动应用和其他浏览器中退出登录。

有两个选项会改变其覆盖范围：

* **Keep this browser signed in**（保持此浏览器登录）。保留当前浏览器会话，使你能够继续在仪表盘中工作。
* **Also revoke my personal API keys**（同时撤销我的个人 API 密钥）。撤销你创建的 API 密钥。使用被撤销密钥的脚本会停止工作。

授权应用和服务账号持有的密钥保持有效，可信身份也是如此。请在各自页面中撤销它们。参见[撤销应用的访问权限](https://docs.grok.com/build/agents-window/security/oauth-applications#revoke-access)、[撤销身份](https://docs.grok.com/build/agents-window/security/workload-identity#revoke-an-identity) 和[撤销密钥](https://docs.grok.com/build/agents-window/security/api-keys#revoke-a-key)。

> [!TIP]
>
> 如果你认为账户已遭到入侵，请在同一步中退出所有位置并撤销你的个人 API 密钥。然后保护好你用来登录的账户。参见[账户遭入侵](https://docs.grok.com/build/agents-window/help/security-and-privacy/account-compromised)。

## 管理成员会话

团队管理员可以查看并撤销团队成员的会话，组织管理员可以对组织中每个团队的成员执行相同操作。

成员会话显示在 **Security**（安全）页面上。

### 查看成员的会话

1. **打开成员会话**

   在团队的 **Security** 页面上找到 **Member sessions**（成员会话）。组织管理员在组织的 **Security** 页面上找到同一部分，在那里还可以按团队筛选。

2. **找到成员**

   按姓名或邮箱搜索，然后打开该成员的会话。

每个会话显示以下字段：

| 字段 | 含义 |
| :--- | :--- |
| **Client**（客户端） | 最近使用该会话的客户端，例如 Web、Desktop IDE、Desktop app、TUI、Mobile app 或 Grok Bot。 |
| **Created**（创建时间） | 成员登录的时间。 |
| **Last active**（最近活跃） | 会话上次使用的时间。在 Grok Build 开始记录活动之前启动的会话会显示 **Not tracked**（未追踪）或破折号。 |
| **IP / location**（IP / 位置） | 会话上次使用的地址和国家。 |
| **Expires**（过期时间） | 如果没有任何操作提前撤销它，会话结束的时间。显示在独立列中，或在悬停于 **Created** 上时显示。 |

### 撤销成员的会话

要结束某个会话，在其所在行选择 **Revoke**（撤销）。这会让该成员从该会话退出登录，同时保留其其他会话。

要结束某个成员的所有会话，选择 **Sign out everywhere**（在所有位置退出登录）。

成员的会话属于其账户，而不属于你的团队，因此该列表和 **Sign out everywhere** 会覆盖所有团队、所有组织和个人的使用。

撤销会话不会移除成员或更改其角色。除非你也阻止登录，否则他们可以再次登录。要永久结束访问，请在身份提供方中停用该用户，以便 [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim) 将其移除，或[将其从团队中移除](https://docs.grok.com/build/agents-window/account/teams/members)。

从团队中移除成员还会结束其账户上的所有会话，除非他们仍属于你组织中的另一个团队。审计日志会在 `credentials_revoked` 事件中记录结果。参见[身份验证与成员关系](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#authentication-and-membership)。

### 自动完成成员登出

团队和组织 API 密钥可以携带两项用于成员会话的权限：

* **View member sign-ins**（查看成员登录）。列出成员的会话。参见 [Admin API](https://docs.grok.com/build/agents-window/account/teams/admin-api#list-member-sessions) 中的 List Member Sessions 和 [Organization API](https://docs.grok.com/build/agents-window/account/organizations/organization-admin-api#list-member-sessions) 中的同名接口。
* **Sign members out**（让成员退出登录）。在一个客户端或所有位置结束成员的会话。参见 [Admin API](https://docs.grok.com/build/agents-window/account/teams/admin-api#revoke-member-sessions) 中的 Revoke Member Sessions 和 [Organization API](https://docs.grok.com/build/agents-window/account/organizations/organization-admin-api#revoke-member-sessions) 中的同名接口。

仅将这些权限授予执行离职处理或事件响应的密钥。参见 [API 密钥与服务 token](https://docs.grok.com/build/agents-window/security/api-keys#permissions)。

## 撤销会话不会做的事

* **不会撤销 API 密钥。** 密钥会继续工作，直到过期或有人撤销它们。成员在退出所有位置时可以撤销自己的密钥。管理员可以单独[撤销成员的密钥](https://docs.grok.com/build/agents-window/security/api-keys#revoke-a-key)。
* **不会结束应用的访问权限。** 成员批准的 OAuth 应用会保留其访问权限，可信签发方仍可为该成员获取 token。参见[撤销应用的访问权限](https://docs.grok.com/build/agents-window/security/oauth-applications#revoke-access)和[停用或删除签发方](https://docs.grok.com/build/agents-window/security/trusted-issuers#disable-or-delete-an-issuer)。
* **不会阻止下一次登录。** 请使用你的身份提供方或团队成员关系来实现这一点。

## 审计

退出登录和凭据撤销会出现在审计日志中。参见[审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs)。

## 相关

* [API 密钥与服务 token](https://docs.grok.com/build/agents-window/security/api-keys)
* [SSO](https://docs.grok.com/build/agents-window/account/teams/sso) 和 [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim)
* [网络控制](https://docs.grok.com/build/agents-window/security/network-controls)
* [安全概览](https://docs.grok.com/build/agents-window/security)
