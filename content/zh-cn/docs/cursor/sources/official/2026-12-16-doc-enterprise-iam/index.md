---
title: "身份与访问管理（IAM）"
linkTitle: "身份与访问管理"
date: 2026-12-16
originalTitle: "Identity and access management"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档列出组织身份设置的推荐顺序：先配置 SSO，再启用 SCIM，然后部署 MDM 策略，最后分配角色。SSO 支持 SAML 2.0 及 Okta、Azure AD、Google Workspace、OneLogin 等提供商，启用后可要求所有团队成员使用 SSO 并禁用密码登录；SCIM 2.0 自动开通与停用用户，需 Enterprise 计划并启用 SSO。团队 RBAC 有 Members、Admins、Unpaid Admins 三种角色，也可用自定义角色；MDM 可在 macOS 及 Windows（Intune / Group Policy）上强制策略，其中 `AllowedTeamId` 策略覆盖设备上的 `cursorAuth.allowedTeamId` 设置，会强制登出不在允许列表的团队 ID。`extensions.allowed` 采用允许列表模型，设置后仅明确允许的项可用，要用 `"*": true` 通配符才能只禁部分扩展；通过管理后台推送扩展限制需要 Agents Window 版本 2.1 或更高。工作区信任由 `security.workspace.trust.enabled` 控制，MDM `WorkspaceTrustEnabled` 策略覆盖该设置。

**保留理由**：记录了 SSO/SCIM、角色、MDM 策略与工作区信任的配置项、覆盖关系和版本门槛。
