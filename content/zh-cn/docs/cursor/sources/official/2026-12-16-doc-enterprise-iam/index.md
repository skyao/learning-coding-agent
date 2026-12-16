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
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档列出组织身份设置的推荐顺序：先配置 SSO，再启用 SCIM，然后部署 MDM 策略，最后分配角色。SSO 支持 SAML 2.0 及 Okta、Azure AD、Google Workspace、OneLogin 等提供商，启用后可要求所有团队成员使用 SSO 并禁用密码登录；SCIM 2.0 自动开通与停用用户，需 Enterprise 计划并启用 SSO。团队 RBAC 有 Members、Admins、Unpaid Admins 三种角色，也可用自定义角色；MDM 可在 macOS 及 Windows（Intune / Group Policy）上强制策略，其中 `AllowedTeamId` 策略覆盖设备上的 `cursorAuth.allowedTeamId` 设置，会强制登出不在允许列表的团队 ID。`extensions.allowed` 采用允许列表模型，设置后仅明确允许的项可用，要用 `"*": true` 通配符才能只禁部分扩展；通过管理后台推送扩展限制需要 Agents Window 版本 2.1 或更高。工作区信任由 `security.workspace.trust.enabled` 控制，MDM `WorkspaceTrustEnabled` 策略覆盖该设置。

**保留理由**：记录了 SSO/SCIM、角色、MDM 策略与工作区信任的配置项、覆盖关系和版本门槛。

---

身份与访问管理（Identity and access management）

在另一个界面（TUI）上，Grok Build TUI 使用 `grok login`、企业 OIDC 或 API 密钥登录，并通过 `force_login_team_uuid` 将登录固定到你的团队。见[企业部署（Enterprise Deployments）](https://docs.grok.com/build/enterprise#authentication)。

身份与访问管理控制谁可以在你的组织中使用 Grok Build 以及他们能做什么。你将设置身份验证、自动化用户开通，并通过设备管理强制执行策略。

按此顺序设置身份控制：

1. **设置 SSO**：先让集中式身份验证正常工作
2. **启用 SCIM**：自动化用户生命周期管理
3. **部署 MDM 策略**：强制执行允许的团队 ID 和扩展
4. **分配角色**：向合适的人授予管理员访问权限

## 单点登录（SSO）与 SAML

单点登录（Single sign-on，SSO）让用户使用现有身份提供商向 Grok Build 进行身份验证。用户无需创建单独的 Grok Build 密码，而是使用企业凭据登录。

Grok Build 支持 SAML 2.0，提供商包括 Okta、Azure AD、Google Workspace 和 OneLogin。启用 SSO 后，你可以要求所有团队成员使用它，并完全禁止基于密码的身份验证。

如果你的公司运行多个关联团队，请通过[组织（Organizations）](https://docs.grok.com/build/agents-window/enterprise/organizations)使用共享的组织级 SSO。团队级 SSO 仍受支持，用于团队特定的身份要求。

有关详细配置说明，见 [SSO 与 SAML 设置](https://docs.grok.com/build/agents-window/account/teams/sso)。

## SCIM 开通

SCIM 2.0 开通通过你的身份提供商自动管理团队成员和目录组。在启用 SSO 的 Enterprise 计划上可用。

没有 SCIM 时，你需要手动将用户添加到 Grok Build 团队，并在他们离开时移除。使用 SCIM 时：

* 新员工被添加到正确的组时会自动获得 Grok Build 访问权限
* 离职员工从你的身份提供商中移除后会失去访问权限
* 组成员身份变更会自动传播

有关设置说明，见 [SCIM 开通](https://docs.grok.com/build/agents-window/account/teams/scim)。如果你运行多个关联团队，还可以在组织级别同步目录组并在团队之间复用。见[组织级身份](#organization-level-identity)。

## 组织级身份

如果你运行多个关联团队，请通过[组织（Organizations）](https://docs.grok.com/build/agents-window/enterprise/organizations)在组织级别统一管理一次身份。这样你只需一套共享设置，而不是每个团队单独的身份配置。

* **组织 SSO**：每个团队一套登录设置。见[组织](https://docs.grok.com/build/agents-window/enterprise/organizations#identity-model)。
* **组织 SCIM**：将身份提供商的目录组同步到 Grok Build，然后通过[组织组（Organization Groups）](https://docs.grok.com/build/agents-window/enterprise/organization-groups)在团队间使用它们。
* **从组获取团队成员**：将目录组同步到组织组，然后将该组映射到团队，使成员身份和团队角色与该群体保持一致。见[使用组驱动团队](https://docs.grok.com/build/agents-window/enterprise/organization-groups#use-groups-to-power-teams)。
* **合并团队身份提供商**：组织管理员可以从仪表板将单独的团队级身份提供商合并为一个共享的组织身份提供商。见[合并团队身份提供商](https://docs.grok.com/build/agents-window/enterprise/organizations#consolidate-team-identity-providers)。

## 基于角色的访问控制（RBAC）

Grok Build 团队有三种角色：Members、Admins 和 Unpaid Admins。

要了解更多信息，见[成员、角色与席位类型（Members, Roles, and Seat Types）](https://docs.grok.com/build/agents-window/account/teams/members)。

当内置团队角色不适合时，创建允许选定范围集合的[自定义角色](https://docs.grok.com/build/agents-window/enterprise/custom-roles)。

## MDM 策略

移动设备管理（Mobile Device Management，MDM）系统让你在用户设备上强制执行策略。Grok Build 在 macOS 上支持基于 MDM 的策略，在 Windows 上支持 Intune / Group Policy，以确保用户遵守组织要求。

有关各平台特定的 MDM 配置说明，见[部署模式（Deployment Patterns）](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns#mdm-configuration)。

### 允许的团队 ID

最重要的 MDM 策略防止用户在公司设备上登录个人 Grok Build 账户。设备管理会在计算机上强制执行此策略。[租户限制标头（tenancy restriction header）](https://docs.grok.com/build/agents-window/enterprise/tenancy-restriction)限制来自你网络的流量所属的组织和团队。

当你设置允许的团队 ID 策略时，Grok Build 只允许向这些特定团队 ID 进行身份验证。如果用户尝试用不同的团队 ID（例如个人账户）登录，Grok Build 会将其登出。

例如，如果员工有公司笔记本电脑，你可以将允许的团队 ID 设置为你的企业团队 ID。这可防止他们意外使用可能未启用隐私模式（Privacy Mode）的个人账户。

`cursorAuth.allowedTeamId` Grok Build 设置控制允许哪些团队 ID 登录 Grok Build。此设置接受以逗号分隔的团队 ID 列表作为授权访问的 ID。

例如，将 `cursorAuth.allowedTeamId` 设置为 `"1,3,7"` 允许这些特定团队 ID 的用户登录。

当用户尝试使用不在允许列表中的团队 ID 登录时：

* 他们会被强制登出
* 显示一条错误消息
* 应用程序阻止进一步的身份验证尝试，直到使用有效的团队 ID

要为组织集中管理允许的团队 ID，请使用设备管理解决方案配置 `AllowedTeamId` 策略。此策略覆盖用户设备上的 `cursorAuth.allowedTeamId` 设置。该策略的值是一个字符串，包含以逗号分隔的授权团队 ID 列表。

有关各平台特定的 MDM 配置说明，见[部署模式](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns#mdm-configuration)。

### 允许的扩展

控制用户可以在 Grok Build 中安装哪些扩展。扩展可以访问你的工作区，因此你要确保只运行受信任的扩展。

**工作方式：**

`extensions.allowed` Grok Build 设置控制哪些扩展可以安装。此设置接受一个 JSON 对象，键为发布者名称或完整扩展 ID，值为布尔值，表示是否允许。

> **重要：** `extensions.allowed` 使用允许列表模型。一旦你添加任何条目，只有显式允许的条目被允许，其他一切都被阻止。不存在隐式的「全部允许」回退。例如，将 `extensions.allowed` 设置为 `{"anysphere": false}` 不仅阻止 Anysphere 扩展；它还会阻止所有其他发布者，因为其他内容都不在允许列表中。

要阻止特定扩展而保持其他一切允许，请使用 `"*": true` 通配符并搭配你想拒绝的条目。通配符是最不具体的匹配，因此发布者和扩展 ID 条目会覆盖它：

```json
{
  "*": true,
  "untrusted-publisher": false
}
```

要将安装限制在经批准的发布者和扩展集合，请省略通配符并只列出你信任的内容。你可以包括完整扩展 ID、固定到特定版本，或固定到发布渠道：

```json
{
  "anysphere": true,
  "github": true,
  "esbenp.prettier-vscode": true,
  "ms-azuretools.vscode-containers": false,
  "dbaeumer.vscode-eslint": ["3.0.0"],
  "github.vscode-pull-request-github": "stable"
}
```

**管理后台配置：**

团队管理员可以通过[团队仪表板](https://docs.grok.com/build/agents-window/account/teams/dashboard)的 Security & Identity 部分配置允许的扩展。该配置会自动应用到所有团队成员的 Grok Build 客户端。留空该字段以停止向客户端推送值。

> **将客户端重置为「全部允许」：** 清空管理后台字段会停止推送新值，但不会移除客户端已在本地应用的策略。用户会继续执行他们最后收到的值。要将所有人重置为允许所有扩展，请先部署 `{"*": true}`，等待客户端获取它，然后如果你不再希望集中管理该设置，再清空字段。

> **注意：** 此功能的管理后台配置需要 Agents Window 版本 2.1 或更高。旧版本用户不会应用扩展限制。

**MDM 配置：**

要集中管理允许的扩展，请通过设备管理解决方案配置 `AllowedExtensions` 策略。此策略覆盖管理后台设置和用户设备上用户配置的 `extensions.allowed` 设置。值为一个 JSON 字符串，定义允许的发布者和扩展。

有关各平台特定的 MDM 配置说明，见[部署模式](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns#mdm-configuration)。

### .cursor 文件夹

当你在 Grok Build 中打开项目时，编辑器会在仓库根目录创建一个 `.cursor` 文件夹。此文件夹包含：

* 项目特定设置
* 项目规则和上下文

此文件夹可签入源代码管理。你的团队成员会受益于共享的规则和设置，但请注意，任何有仓库访问权限的人都可以看到这些配置。

对于你无法控制访问权限的仓库，请在提交前审查 `.cursor` 文件夹内容。不要将敏感信息放入规则文件。

你还可以通过[团队仪表板](https://docs.grok.com/build/agents-window/account/teams/dashboard)上的服务器管理规则和命令。

### 工作区信任

`security.workspace.trust.enabled` Grok Build 设置控制是否启用工作区信任（Workspace Trust）功能。此设置接受布尔值，决定在启用完整功能之前是否提示用户信任工作区。

例如，将 `security.workspace.trust.enabled` 设置为 `true` 会启用工作区信任提示，设置为 `false` 则完全禁用该功能（所有工作区自动受信任）。

启用工作区信任时：

* 用户首次打开每个新工作区时会被提示信任它
* 未受信任的工作区以受限模式运行，功能有限
* 信任决定会被保存并为每个工作区记住

要集中管理组织的工作区信任，请使用设备管理解决方案配置 `WorkspaceTrustEnabled` 策略。此策略覆盖用户设备上的 `security.workspace.trust.enabled` 设置。该策略的值是布尔值（`true` 或 `false`）。

有关各平台特定的 MDM 配置说明，见[部署模式](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns#mdm-configuration)。
