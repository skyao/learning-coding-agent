---
title: "文档：配置服务器托管设置"
linkTitle: "服务器托管设置"
date: 2026-12-16
originalTitle: "Configure server-managed settings"
sourceUrl: "https://code.claude.com/docs/en/server-managed-settings"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Server-managed settings 让组织 Owner 在 claude.ai 控制台的 Organization settings > Claude Code > Managed settings 中集中配置 Claude Code，客户端在用户使用符合条件的凭据认证时自动获取。它适用于 Claude for Teams 和 Claude for Enterprise 客户，需要 Owner 或 Primary Owner 角色，并需要访问 `api.anthropic.com` 的网络。Claude Code 在启动时获取设置，并在活跃会话中每小时轮询更新；缓存设置在最后一次成功获取 24 小时后过期，部分键（如 `modelPricing`、`managedMcpServers` 及若干 `env` 变量）要等服务器确认为当前会话确认后才生效。Enterprise 计划可为同步自 SCIM 或自定义的群组分配各自配置，成员只收到其所在组中排名最高的一个配置且配置不合并；Team 计划统一应用于组织所有用户。当前限制包括不能通过它分发 `managed-mcp.json`，`policyHelper`、`wslInheritsWindowsSettings` 等 OS 级策略键不生效；文档强调这是客户端侧控制而非安全边界，未托管设备上的用户无需管理员权限即可绕过；可在托管设置中设 `forceRemoteSettingsRefresh: true`，让客户端在无法重新获取远程设置时启动即退出。

**保留理由**：说明服务器托管设置的适用计划与权限要求、控制台配置与群组下发流程、托管源之间的优先级和按键例外、获取缓存与安全审批对话框规则、失败关闭与平台可用性限制，以及作为客户端控制的安全边界分析。

---

> 通过服务器下发的设置集中为你的组织配置 Claude Code，无需设备管理基础设施。

服务器托管设置（Server-managed settings）让组织所有者（Owner）在 claude.ai 控制台的 [**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) 中集中配置 Claude Code。当用户使用符合条件的凭据、在支持服务器托管下发的平台上认证时，Claude Code 客户端会自动获取这些设置。符合条件的凭据和平台见[平台可用性](#platform-availability)。

> [!NOTE]
>
> 服务器托管设置面向 [Claude for Teams](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=server_settings_teams#team-&-enterprise) 和 [Claude for Enterprise](https://anthropic.com/contact-sales?utm_source=claude_code&utm_medium=docs&utm_content=server_settings_enterprise) 客户提供。
>
> 如果你在 claude.ai 的 [**Organization settings > Desktop 3P**](https://claude.ai/admin-settings/desktop-deployment) 设置提供商或网关，请改为遵循[企业管理控制台指南](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code)。

## 要求

要使用服务器托管设置，你需要：

* Claude for Teams 或 Claude for Enterprise 计划
* Claude 组织中的 Owner 或 Primary Owner 角色，以查看和编辑配置
* 对 `api.anthropic.com` 的网络访问

## 在服务器托管设置和端点托管设置之间选择

Claude Code 支持两种集中配置方式。服务器托管设置从 Anthropic 的服务器下发配置。[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)通过原生 OS 策略（macOS 受托管偏好设置、Windows 注册表）或托管设置文件直接部署到设备。

| 方式 | 最适合 | 安全模型 |
| :- | :- | :- |
| **服务器托管设置** | 没有 MDM 的组织，或使用非受管设备的用户 | Claude Code 在启动时从 Anthropic 服务器获取并在会话期间每小时刷新的设置 |
| **[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)** | 有 MDM 或终端管理的组织 | 通过 MDM 配置描述文件、注册表策略或托管设置文件部署到设备的设置 |

如果你的设备已加入 MDM 或终端管理解决方案，端点托管设置提供更强的安全保障，因为设置文件可以在操作系统层面防止用户修改。端点托管设置无法到达 Anthropic 托管环境中的[云会话](https://code.claude.com/docs/en/model-config.md#surface-coverage)，因此其开发者运行云会话的组织还应配置服务器托管设置。[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中的会话也会读取运行器镜像中的托管设置文件。下方的[设置优先级](#settings-precedence)说明了该文件何时适用。

## 配置服务器托管设置

**1. 打开管理控制台**

在 claude.ai 控制台中，前往 [**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code)。

在 Team 或 Enterprise 组织中，如果页面提示你没有访问权限，请让 [Owner 或 Primary Owner](#access-control) 进行更改。

**2. 定义你的设置**

以 JSON 添加你的配置。除仅限 OS 级策略下发的设置外，[`settings.json` 中所有可用设置](https://code.claude.com/docs/en/settings-reference#all-settings)均受支持；简短清单见[当前限制](#current-limitations)。这包括 [hooks](https://code.claude.com/docs/en/hooks.md)、[环境变量](https://code.claude.com/docs/en/env-vars.md)，以及像 `allowManagedPermissionRulesOnly` 这样的[仅托管设置](https://code.claude.com/docs/en/managed-settings.md#managed-only-settings)。

此示例强制执行权限拒绝列表，阻止用户绕过权限，并将权限规则限制为托管设置中定义的规则。`Bash(curl *)` 规则匹配 Claude 写出的 `curl` [形式](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)，而不是 `/usr/bin/curl` 或 `sh -c 'curl …'`；对于不依赖命令文本的网络强制限制，请添加一个带有 `allowManagedDomainsOnly` 的 [`sandbox` 块](https://code.claude.com/docs/en/sandboxing#configure-the-sandbox-for-your-organization)。

```json
{
  "permissions": {
    "deny": [
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

hooks 使用与 `settings.json` 中相同的格式。

此示例在整个组织范围的 `Edit` 和 `Write` 工具调用之后运行审计脚本：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "/usr/local/bin/audit-edit.sh" }
        ]
      }
    ]
  }
}
```

由于 hooks 会执行 shell 命令，当 Claude Code [请求批准](#security-approval-dialogs)时，用户需要先批准它们。

要配置[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)分类器，让它知道你的组织信任哪些仓库、存储桶和域名，请以同样的方式下发 `autoMode` 块；`autoMode` 条目如何影响分类器阻止的内容，以及关于 `environment`、`allow`、`soft_deny` 和 `hard_deny` 字段的重要警告，见[配置自动模式](https://code.claude.com/docs/en/auto-mode-config.md)。

**3. 保存并部署**

保存你的更改。Claude Code 客户端会在下次启动或每小时轮询周期时收到更新后的设置。

编辑器会依据已发布的 Claude Code 设置 JSON schema 检查你的 JSON。如果它在可解析的 JSON 中发现问题，会显示警告并更改保存按钮的标签。设置已保存时标签为 **Update with errors**，尚未保存任何设置时为 **Add with errors**。该按钮仍然可以保存，因为 schema 警告不会阻止保存。

该 schema [可能滞后于最新版本](https://code.claude.com/docs/en/settings.md#edit-a-settings-file)，因此编辑器可能标记[设置参考](https://code.claude.com/docs/en/settings-reference.md#all-settings)中记载的某个键或值。Claude Code 会接收你保存的键和值，并在加载时运行[自己的验证](#invalid-entries-in-delivered-settings)。

### 验证设置下发

要确认托管权限规则已生效，让用户重启 Claude Code 并运行 `/permissions` 查看其生效的权限规则。

在会话中，让用户运行 `/status`。当服务器托管设置生效时，[`Setting sources` 行](https://code.claude.com/docs/en/managed-settings#read-the-source-in-/status)会列出 `Enterprise managed settings`，并在括号中注明 `remote`。

要检查特定机器上的获取结果，让用户运行 `claude doctor` 并查看 `Managed settings (remote)` 行。需要 Claude Code v2.1.248 或更高版本。该行报告四种结果之一：

* 下发的设置已加载
* 你的组织未配置服务器托管设置
* 获取失败，附原因以及缓存策略是否仍生效
* Claude Code 跳过了获取，附原因。跳过获取的提供商和配置见[平台可用性](#platform-availability)

获取仍在进行时，该行会报告正在获取。

在运行中的会话里，获取失败后 `/status` 也会显示同一行；对于某些跳过获取的原因，例如用户在 shell 中导出了第三方提供商变量或自定义的 `ANTHROPIC_BASE_URL`，也会显示。

### 为不同群组提供不同设置

在 Enterprise 计划上，你可以为每个成员群组提供各自的配置，而不是一份全组织统一的配置。如果你的组织[启用了 HIPAA](https://code.claude.com/docs/en/hipaa-setup.md)，群组配置尚不可用。每个群组必须已经存在，无论是通过 SCIM 从身份提供商同步，还是你在管理控制台中管理的自定义群组。

每个成员最多收到一份配置，且在所有设备上相同：

* **拥有配置的群组成员**：其所在群组中排名最高的配置
* **其他所有人**，包括唯一拥有配置的群组已被删除的成员：你设置的兜底配置（如有）

配置之间以及与全组织配置之间不会合并，因此每份配置必须包含你希望该群组拥有的全部设置。要对每个成员应用某项限制，请将其放入每份群组配置和兜底配置中。

成员会一直收到全组织配置，直到完成以下最后一步，因此你可以先设置并测试好一切：

**1. 为每个群组添加配置**

在 [**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) 中，点击 **Add configuration**，选择群组，并选择一个起点。要放宽某群组的策略，请选择由身份提供商同步的群组，这样无人能在管理控制台中把自己加入该群组。

要保留成员当前拥有的设置并更改少数几项，可从你的全组织配置副本开始。编辑该配置并保存。

**2. 设置兜底配置**

在 **Everyone else** 上点击 **Set**，为不匹配任何群组配置的成员添加 JSON。要让他们保持当前设置，粘贴你的全组织配置。如果跳过此步骤，他们的本地会话不会收到服务器托管设置，而设备上任何[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)仍会生效。

**3. 排列群组顺序**

拖动配置排列顺序。同时属于多个群组的成员只收到排名最高的配置，因此请把限制最严格或最具体的群组放在顶部。

**4. 检查谁收到什么**

在页面底部的 **Check effective settings** 下搜索成员，查看他们将收到哪份配置。检查来自每个群组的一名成员、属于多个群组的一名成员，以及不匹配任何群组配置的一名成员。

**5. 切换到基于群组的模式**

点击页面顶部横幅中的 **Switch to group-based configurations** 并确认。成员会在大约一小时内收到配置，但[仅在下次启动时生效的键](#fetch-and-caching-behavior)除外。要返回，请从同一横幅切换回组织范围模式：全组织配置（如果你有）会再次生效，你的群组配置会被保留。

群组的模型限制在本地 Claude Code 会话中生效。云会话遵循兜底配置中的 [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 列表。没有兜底配置时，该列表来自你的全组织配置，即使切换到基于群组的模式之后也是如此。如果你在兜底配置中省略 `availableModels`，成员在云会话中不受该列表限制。

在 Enterprise 计划上，无论使用哪种模式，claude.ai [都不会将服务器托管设置中的 `availableModels` 列表应用于 Cowork](https://code.claude.com/docs/en/model-config#when-the-allowlist-limits-cowork)。

如果你使用群组配置设置 API 请求的去向，该设置仅适用于 Claude Code，不适用于调用 API 的其他工具。

#### 恢复群组配置的早期版本

要查看或恢复群组配置或兜底配置的早期版本，使用其版本菜单：

**1. 打开配置**

在 [**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) 中打开配置，选择 **Advanced** 选项卡。

**2. 选择版本**

在 `settings.json` 旁的版本菜单中，按保存时间和保存者选择版本，并查看其设置。已离开你组织的人显示为 **Unknown organization member**。

**3. 恢复版本**

点击 **Restore this version**，它会将其设置保存为最新版本。收到该配置的成员会在大约一小时内收到恢复后的设置，但[仅在下次启动时生效的键](#fetch-and-caching-behavior)除外。

要获取群组使用全组织配置时的设置，请打开[全组织配置](https://claude.ai/admin-settings/claude-code/managed-settings/org-wide)。如果需要更早的版本，从该页面的版本菜单中选择。然后将设置复制到群组配置中。如果你在全组织页面点击 **Restore this version**，你改变的是全组织配置。

删除群组配置或兜底配置后无法恢复，因此请先复制其设置。在从配置中移除密钥之前，请查看[早期版本中保留的内容](#security-considerations)。

#### 通过脚本将设置复制到群组配置中

要从脚本将设置复制到每份群组配置和兜底配置，请使用 [Claude Code Managed Settings API](https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings)，它处于 beta 阶段。只有 Primary Owner 能创建它所需的 [Admin API key](https://platform.claude.com/docs/en/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。在每个配置各自的请求中发送其完整设置（包括要复制的设置），因为 API 会替换已存储的设置。

### 访问控制

以下角色可以管理服务器托管设置：

* **Primary Owner**
* **Owner**

限制只有受信任的人员才能访问，因为设置更改可能影响组织中的所有用户。

### 仅托管设置

大多数[设置键](https://code.claude.com/docs/en/settings-reference.md#all-settings)在任何作用域中都能工作。少数键只从托管设置读取，放在用户或项目设置文件中不起作用。权限和插件控制见[仅托管设置](https://code.claude.com/docs/en/managed-settings.md#managed-only-settings)，完整集合可查看[所有设置](https://code.claude.com/docs/en/settings-reference.md#all-settings)索引的作用域列。

### 当前限制

服务器托管设置有以下限制：

* 在 Team 计划上，设置统一应用于组织中的所有用户。[群组配置](#give-groups-different-settings)需要 Enterprise 计划。在从 Enterprise 迁移到 Team 之前，请将成员需要的设置复制到你的[全组织配置](https://claude.ai/admin-settings/claude-code/managed-settings/org-wide)，然后[切换到组织范围模式](#give-groups-different-settings)以将其应用于所有人。
* 你无法通过服务器托管设置分发 [`managed-mcp.json`](https://code.claude.com/docs/en/managed-mcp) 文件。请改为在那里下发 `allowedMcpServers` 和 `deniedMcpServers` 策略键。在 Claude Code v2.1.259 或更高版本上，你还可以用 [`managedMcpServers`](https://code.claude.com/docs/en/managed-mcp#provide-servers-through-managed-settings) 提供远程服务器，它只接受 `http` 和 `sse` 服务器，且不像该文件那样取得独占控制权。

  部署在其[系统路径](https://code.claude.com/docs/en/managed-mcp.md#exclusive-control-with-managed-mcp-json)的 `managed-mcp.json` 由 Claude Code 独立于托管设置层级读取，因此当服务器托管设置生效时该文件仍会适用。
* 限制为 OS 级策略源的设置（例如 `policyHelper` 和 `wslInheritsWindowsSettings`）不会生效。请改为通过 MDM 或系统 `managed-settings.json` 文件部署它们。以该方式部署的 `policyHelper` 仅在它的来源是在[托管层级内的优先级](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier)中被选中的那个来源时才运行。
* 如果你替换 SCIM 目录，其群组的配置不会迁移到新目录的群组，因此请[重新添加它们](#give-groups-different-settings)。

## 设置下发

### 设置优先级

服务器托管设置和[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)都占据 Claude Code [设置层级](https://code.claude.com/docs/en/settings.md#settings-precedence)的最高层。你在这里设置的键优先于用户自己的设置文件或 `--settings` 值中的同名键，但[托管设置优先级的例外](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)除外。用户的允许规则会[与你的规则合并](https://code.claude.com/docs/en/settings.md#lists-merge-instead-of-overriding)。要锁定列表，见[开发者可以更改什么](https://code.claude.com/docs/en/managed-settings.md#what-a-developer-can-change)。

在托管层级内，默认情况下 Claude Code 使用第一个至少下发一个策略键的来源，先检查服务器托管设置，再检查端点托管设置，但[接下来介绍的跨托管来源按键例外](#per-key-exceptions-across-managed-sources)除外。[Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier)给出了完整排序、控制键的特殊处理方式，以及应用每个来源的选择加入方式。

#### 端点托管设置何时接管

如果选中的来源是 MDM 策略或托管设置文件，且其 `policyHelper` 提供托管设置，见[该 helper 的输出会替换什么](https://code.claude.com/docs/en/settings-reference.md#write-the-helper-output)。当服务器托管设置下发某个策略键时，Claude Code 不会查询在 MDM 或基于文件的设置中配置的 `policyHelper`。

如果之后的获取发现服务器托管设置被移除，Claude Code 会立即运行该 helper，而不是等到下次启动。该次运行失败时会发生什么，见 [`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper) 条目。

如果你在管理控制台中清除服务器托管配置，意图回退到端点托管的 plist 或注册表策略，请注意[缓存的设置](#fetch-and-caching-behavior)会在客户端机器上保留到下次成功获取，而[仅在下次启动时生效的键](#fetch-and-caching-behavior)（例如 `model`）会一直生效，直到每个客户端重新启动。运行 `/status` 查看哪个托管来源处于活动状态。

### 跨托管来源的按键例外

默认情况下，Claude Code 从[一个托管来源](#settings-precedence)读取大多数键。例外包括：

* **跨来源锁定键**：一小组键，例如沙箱允许列表锁定，[列在托管设置页面](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier)。只要任何管理员控制的托管来源设置了它们，Claude Code 就会遵循；用户可写的 HKCU 注册表层级不包括在内。

  当 [`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper) 提供托管设置时，除了 [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/en/settings-reference#forceremotesettingsrefresh)（Claude Code 在启动时直接从管理员来源读取）之外，其输出是这些检查读取的唯一来源。
* **`env` 块**：除了下文涵盖的遥测单元和与凭据键配对的每个路由变量之外，它会在管理员控制的来源之间按键合并。对于每个环境变量，定义它的最高优先级来源胜出，较低的管理员来源填补较高来源未设置的变量。因此，当服务器托管配置将该变量留空时，或者在它的缓存服务器值在[等待服务器确认期间被扣留](#fetch-and-caching-behavior)时，端点托管的 `env` 条目会生效。需要 Claude Code v2.1.223 或更高版本。在 v2.1.223 之前，Claude Code 只应用选中来源的整个 `env` 块。
  * **遥测单元**：`OTEL_EXPORTER_OTLP_*` 导出器键、`OTEL_LOG_*` 内容捕获开关、`OTEL_LOGS_EXPORTER`，以及 beta 追踪变量 `ENABLE_BETA_TRACING_DETAILED` 和 `BETA_TRACING_ENDPOINT` 作为一个单元遵循设置其中任一变量的最高来源。下发 `otelHeadersHelper` 凭据键的来源也会占用该单元，但只有它自己是选中来源时才会下发这些变量：不是选中来源但下发了该键的来源不贡献其中任何变量，并且仍会阻止较低来源填补它们。无论如何，一个来源的导出器端点永远不会与另一个来源的凭据配对。
  * **凭据配对路由**：将路由变量与仅限选中来源的凭据键（例如 `apiKeyHelper` 或 `otelHeadersHelper`）配对的来源，只有在该凭据键胜出槽位时才贡献这些路由变量。
* **`allowedProviders`**：机器上设置的列表和服务器托管设置的列表按其[条目中的 Scope 说明](https://code.claude.com/docs/en/settings-reference.md#allowedproviders)所述合并。需要 Claude Code v2.1.285 或更高版本
* **第一方登录键**：[`forceLoginOrgUUID`](https://code.claude.com/docs/en/settings-reference#forceloginorguuid) 以及 [`forceLoginMethod`](https://code.claude.com/docs/en/settings-reference#forceloginmethod) 的 `"claudeai"` 和 `"console"` 值。如果你还部署了 MDM 策略或托管设置文件，请在那些来源以及 claude.ai 的服务器托管设置中同时设置它们，直到每个客户端都运行 v2.1.299 或更高版本。关于之后在哪里设置这些键，以及哪个来源的值生效，见[哪个托管来源提供登录键](https://code.claude.com/docs/en/managed-settings.md#which-managed-source-supplies-login-keys)。
* **[`customHeadersHelper`](https://code.claude.com/docs/en/settings-reference#customheadershelper)、[`enforceAnthropicSignIn`](https://code.claude.com/docs/en/settings-reference#enforceanthropicsignin) 和 [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/en/settings-reference#allowedadminconsoleorguuids)**：每个条目的 Scope 说明指出了哪些来源提供该键
* **网关登录键**：Claude Code 永远不会从服务器托管设置读取 [`forceLoginGatewayUrl`](https://code.claude.com/docs/en/settings-reference#forcelogingatewayurl)、[`gatewayInternalNetworks`](https://code.claude.com/docs/en/settings-reference#gatewayinternalnetworks)，或 [`forceLoginMethod`](https://code.claude.com/docs/en/settings-reference#forceloginmethod) 的 `"gateway"` 值，因此那里的值既不生效，也不会隐藏 MDM 策略或托管设置文件中设置的值。[`managedSourcesBehavior` 条目](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior)说明了机器上哪个管理员来源提供它们。

#### 机器的 `apiKeyHelper` 何时不生效

当你的服务器托管设置是选中来源时，机器托管设置文件或 MDM 策略中的 `apiKeyHelper` 不生效。如果以下两个条件同时成立，Claude Code 随后会在本将使用已保存的 claude.ai 登录的会话中[拒绝提示](https://code.claude.com/docs/en/errors.md#claude-code-didnt-send-your-claude-ai-login)：

* 该文件或策略启用了云提供商，或任何来源设置了 Anthropic 以外的 API 地址
* 服务器托管设置未设置 helper，且未指定 Anthropic 的 API 地址

要清除该拒绝，请让 helper 及其 API 地址保持生效、在服务器托管设置中指定 Anthropic 的 API 地址，或从机器策略中移除该 helper。该拒绝需要 Claude Code v2.1.314 或更高版本。

### 获取和缓存行为

Claude Code 在启动时从 Anthropic 服务器获取设置，并在活动会话期间每小时轮询更新。

通过 [Claude apps 网关](#platform-availability)登录的客户端从网关获取设置，并在会话开始前等待该获取完成，因此下方列表中的获取不适用于它。[强制失败关闭启动](#enforce-fail-closed-startup)涵盖该获取失败时会发生什么。

> [!NOTE]
>
> 对于由 CLI 或 VS Code 扩展保存的 Team 或 Enterprise claude.ai 登录，Anthropic 通常会在会话开始前要求获取你组织的设置。该要求优先于下方的启动行为。当它适用时，开发者在这些情况下[无法启动会话](https://code.claude.com/docs/en/errors.md#couldnt-load-your-organizations-settings)：
>
> * 他们的登录已过期，直到他们运行 `claude auth login`
> * Claude Code 既没有设置也没有近期的缓存副本。请检查机器能否访问 `api.anthropic.com`
>
> 启动消息包含 `before a session can start` 或 `Your Claude session has expired` 表示该要求适用。

**首次启动且无缓存设置：**

* 当开发者在启动时登录（例如首次运行或 `/logout` 之后），Claude Code 会在打开会话前最多等待获取五秒钟。当策略及时到达时，Claude Code 从第一个屏幕起就强制执行它，并在其上显示你的 [`companyAnnouncements`](https://code.claude.com/docs/en/settings-reference#companyannouncements)。当负载需要[安全审批](#security-approval-dialogs)时，Claude Code 结束等待，并在开发者批准后应用负载
* 开发者可能在获取仍在继续时开始使用会话，此时设置尚未加载、限制尚未生效
* 如果获取失败，已启动的会话会在没有服务器托管设置的情况下运行，端点托管设置仍会生效。Claude Code 会在交互式会话和 [Claude Desktop 的 Code 选项卡](https://code.claude.com/docs/en/desktop.md)中警告没有远程策略生效。如果端点托管来源设置了 [`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup)，Claude Code 会退出

**后续启动且有缓存设置：**

* 缓存设置在启动时立即生效，以下除外：缓存的 `modelPricing` 和 `managedMcpServers` 值；Claude Code 在服务器确认负载前扣留的环境变量；缓存的插件列表对[内置守卫](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)的移除、重新定位或禁用；以及在端点托管来源自行列出或启用插件的机器上，仅由缓存列表启用的插件的[组织归属](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods)
* 缓存的 [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) 在会话的获取确认负载之前不生效。在此之前，开发者在 `/usage` 和状态栏中看到的成本数字为标价
* 缓存的 [`managedMcpServers`](https://code.claude.com/docs/en/settings-reference#managedmcpservers) 块在会话的获取确认负载之前不生效。Claude Code 在连接 MCP 服务器前最多等待该获取 30 秒。如果获取失败或超时，会话会在没有组织服务器的情况下启动，`/status` 会说明这一点，它们会在之后的获取确认后连接。包括首次启动在内的完整行为见[提供的服务器何时连接](https://code.claude.com/docs/en/managed-mcp.md#when-provided-servers-connect)。需要 Claude Code v2.1.259 或更高版本
* 缓存的 [`prependPlugins`](https://code.claude.com/docs/en/settings-reference#prependplugins)、[`appendPlugins`](https://code.claude.com/docs/en/settings-reference#appendplugins) 或 [`enabledPlugins`](https://code.claude.com/docs/en/settings-reference#enabledplugins) 值在会话的获取确认负载之前，无法移除内置守卫、更改其位置或将其关闭
* 在[端点托管来源](https://code.claude.com/docs/en/managed-settings.md#choose-a-delivery-mechanism)自行列出或启用插件的机器上，仅由缓存列表启用的插件在获取确认负载之前被当作[用户的插件](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods)，而不是你组织的插件
* Claude Code 在后台获取新设置
* 如果会话使用凭据的提供商不在缓存的 [`allowedProviders`](https://code.claude.com/docs/en/settings-reference#allowedproviders) 列表中，Claude Code 可以在拒绝前等待该获取并再次检查。如果获取失败，会话会被拒绝
* 请预期缓存在最后一次成功获取 24 小时后过期
* 如果启动时的获取在缓存设置过期前失败，Claude Code 会在交互式会话和 Code 选项卡中警告缓存策略仍在生效
* 如果启动时的获取在缓存设置过期后失败，持有已保存的 Team 或 Enterprise claude.ai 登录的开发者通常无法启动会话。已启动的会话可以在没有服务器托管设置的情况下运行，此时警告会说明没有远程策略生效。要让 Claude Code 改为退出，请设置 [`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup)
* 在获取成功之前，启动时扣留的值会一直保持扣留

Claude Code 会在缓存的 `env` 块中扣留几类变量，直到服务器确认当前会话的负载。这可防止缓存的代理、证书颁发机构、端点或凭据值重定向、拦截或重新认证用于确认负载的设置获取。该加固仅适用于服务器获取的设置缓存：通过 MDM 或 `managed-settings.json` 部署的[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)不受影响。扣留的类别包括：

* 代理和 TLS 配置，例如 `HTTPS_PROXY`、`NODE_EXTRA_CA_CERTS`，以及 mTLS 客户端证书变量 `CLAUDE_CODE_CLIENT_CERT` 和 `CLAUDE_CODE_CLIENT_KEY`
* API 路由和提供商选择，包括 `ANTHROPIC_BASE_URL`、`CLAUDE_CODE_USE_BEDROCK` 和 `CLAUDE_CODE_USE_VERTEX` 等提供商选择变量，以及 `ANTHROPIC_BEDROCK_BASE_URL` 等提供商端点 URL
* 认证凭据，例如 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 和 `CLAUDE_CODE_OAUTH_TOKEN`
* 配置目录选择器 `CLAUDE_CONFIG_DIR`
* 凭据来源和配置目录选择器（Claude Code v2.1.223 或更高版本）：Workload Identity Federation 变量（如 `ANTHROPIC_FEDERATION_RULE_ID` 和 `ANTHROPIC_IDENTITY_TOKEN`）、配置文件和配置目录选择器 `ANTHROPIC_PROFILE` 和 `ANTHROPIC_CONFIG_DIR`，以及操作系统目录变量 `HOME`、`XDG_CONFIG_HOME`、`APPDATA` 和 `USERPROFILE`

要在[支持它们的会话](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)中使用 Anthropic 配置文件或联合会话凭据，请在启动 `claude` 的 shell 或服务中设置 `ANTHROPIC_PROFILE`、`ANTHROPIC_CONFIG_DIR` 或联合会话变量。请将这些变量排除在服务器托管和端点托管的 `env` 块之外，因为直接连接到 `api.anthropic.com` 的会话会在两个块应用之前决定是否使用这些凭据。使用联合会话时（[设置获取不使用它](#platform-availability)），请通过端点托管设置下发策略。

如果获取需要代理，请在以下之一设置 `HTTPS_PROXY`：

* 通过 MDM 或 `managed-settings.json` 的[端点托管](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms) `env` 块。此来源需要 Claude Code v2.1.223 或更高版本。在 v2.1.223 之前，请使用 shell 环境或用户设置，使代理[与缓存的服务器负载同时生效](#per-key-exceptions-across-managed-sources)。
* shell 环境
* [用户设置](https://code.claude.com/docs/en/settings.md#where-settings-live)

即使 `ALL_PROXY` 已经指定代理，也要设置 `HTTPS_PROXY`。

Claude Code 会将大多数设置更新应用到运行中的会话，无需重启。部分更新仅在下次启动时生效，包括 OpenTelemetry 导出器配置、`model` 键，以及从 `env` 块中移除变量。

### 下发设置中的无效条目

当部分负载未通过 schema 验证时，Claude Code 会显示验证错误并应用其余所有有效设置；[托管设置中的无效条目](https://code.claude.com/docs/en/managed-settings.md#invalid-entries-in-managed-settings) 说明了它会丢弃什么以及哪些键回退到更严格的值。需要 Claude Code v2.1.169 或更高版本。

服务器托管下发增加了以下行为：

* 使用 `~/.claude/remote-settings.json` 缓存启动时，会像写入缓存的该次获取一样处理无效条目：
  * 验证失败的条目保持被丢弃状态。
  * [失败关闭的键](https://code.claude.com/docs/en/managed-settings.md#keys-that-fail-closed)保持其更严格的值。
  * 无效的 `cleanupPeriodDays` 或 `desktopSessionCleanupPeriodDays` 值保留在缓存副本中，但永远不会生效。
* 当以下三点同时成立时，Claude Code 不会从负载应用任何内容，并保持缓存不变：

  * 负载中的每个设置都未通过验证。
  * 它们没有一个回退到更严格的值。
  * 负载中包含除这两个保留期键之外的键。

  此时的启动通知、`/status` 和 `claude doctor` 会报告[加载失败](https://code.claude.com/docs/en/errors.md#remote-managed-settings-failed-to-load)，原因为 `no setting in the server response could be applied as written`，该条目会说明会话运行在哪个策略上。[强制失败关闭启动](#enforce-fail-closed-startup)的客户端会在启动时直接退出。如果启动因消息提示你的组织要求在会话开始前加载设置而停止，见 [Claude Code 无法加载你组织的设置](https://code.claude.com/docs/en/errors.md#couldnt-load-your-organizations-settings)。
* [安全审批对话框](#security-approval-dialogs)评估抢救后的负载，因此被剥离的无效条目永远不会被请求批准，也永远不会执行。

要调试下发问题，请运行 `claude --debug-file <path>`，并在日志中搜索 `Remote settings`。在向组织推广之前，先在测试机器上用 `claude doctor` 验证负载更改。

### 强制失败关闭启动

默认情况下，如果远程设置获取在启动时失败，CLI 会继续使用未过期的缓存设置，[例外情况](#fetch-and-caching-behavior)除外。Claude Code [扣留的值](#fetch-and-caching-behavior)会一直保持扣留，直到获取成功。

如果获取失败且缓存设置已过期或不存在，持有已保存的 Team 或 Enterprise claude.ai 登录的开发者[通常无法启动会话](#fetch-and-caching-behavior)。已启动的会话可以在没有服务器托管设置的情况下运行，并仍应用设备上的任何[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)。要阻止客户端在缓存或缺失的服务器托管设置下启动，请在端点托管设置中设置 `forceRemoteSettingsRefresh: true`。

通过 [Claude apps 网关](#platform-availability)登录的客户端无论是否设置此项都会等待启动时的获取，并按如下方式处理获取失败：

* 如果网关对有人参与的交互式启动返回 `401` 且此设置关闭，说明网关已结束该登录。Claude Code 打印 [`Cloud gateway session expired — run /login to reconnect.`](https://code.claude.com/docs/en/errors#cloud-gateway-session-expired)，并打开已从网关登出的会话，直到用户运行 `/login`。
* 当获取以其他任何方式失败，或在除 `claude auth` 子命令之外的任何其他启动类型中失败时，客户端以错误退出。

当此设置在一个会获取服务器托管设置的会话中生效时，CLI 会在启动时阻塞，直到重新获取远程设置。如果获取失败，CLI 会退出，而不是在没有策略的情况下继续。不获取服务器托管设置的会话[不会等待](#platform-availability)。

要启用此项，请将键添加到你的托管设置配置：

```json
{
  "forceRemoteSettingsRefresh": true
}
```

你也可以在[端点托管](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)的 MDM 描述文件或系统 `managed-settings.json` 文件中设置此键，以在首次启动、任何服务器负载到达之前强制执行失败关闭行为。此标志是上述[优先级规则](#settings-precedence)的例外：只要任何管理员控制的托管来源设置了它，Claude Code 就会遵循，即使同时存在缓存的服务器托管负载，因此当服务器托管设置存在时它不会忽略 MDM 下发的值。

Claude Code 从缓存的设置中读取服务器下发的值。要在不依赖缓存副本的情况下保持此设置生效，请同时在端点托管来源中设置该键。

设置获取还会发送 `Cache-Control: no-cache` 头，防止中间 HTTP 代理返回过期响应。

在启用此设置之前，请确保你的网络策略允许连接到 `api.anthropic.com`。如果该端点不可达，CLI 会在启动时退出，用户无法启动 Claude Code。

`claude auth` 子命令（如 `claude auth login`）不受此检查以及网关启动退出的限制，因此当凭据过期导致设置获取失败时，用户可以重新认证。

### 安全审批对话框

在可以显示审批对话框的交互式会话中，如果以下两点同时成立，Claude Code v2.1.315 或更高版本会跳过它，直接应用下发的设置而无需询问：

* Claude Code 使用由 `/login` 或 `claude auth login` 保存的 Team 或 Enterprise claude.ai 登录从 `api.anthropic.com` 获取设置
* 机器 [MDM 策略或托管设置文件](https://code.claude.com/docs/en/managed-settings.md#which-managed-source-supplies-login-keys)中的 [`forceLoginOrgUUID`](https://code.claude.com/docs/en/settings-reference#forceloginorguuid) 设置未设置或包含该登录的组织

在其他可以显示对话框的交互式会话中，Claude Code 会在应用需要批准的设置之前询问用户。这包括使用 API 密钥、`CLAUDE_CODE_OAUTH_TOKEN` 变量或 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)登录获取设置的会话。本文档中提到对话框出现的地方，指的就是这些会话。

在这些会话中，以下设置需要用户批准，如果用户拒绝，Claude Code 会退出：

* **Shell 命令设置**：执行 shell 命令的设置，例如 `apiKeyHelper`、`statusLine` 和 `otelHeadersHelper`
* **沙箱二进制设置**：`sandbox.bwrapPath`、`sandbox.socatPath` 和 `sandbox.ripgrep`。这些设置各自指向一个可执行文件，Claude Code 会运行该可执行文件
* **沙箱网络和隔离设置**：[沙箱](https://code.claude.com/docs/en/sandboxing.md)设置中允许沙箱代理读取、改道或认证流量，或削弱沙箱隔离的设置：`sandbox.network.tlsTerminate`、`sandbox.network.httpProxyPort`、`sandbox.network.socksProxyPort`、`sandbox.credentials`、`sandbox.allowAppleEvents`、`sandbox.allowNestedUserNamespaces`、`sandbox.allowNewRepositories`、`sandbox.enableWeakerNestedSandbox`、`sandbox.enableWeakerNetworkIsolation`、`sandbox.filesystem.disabled`、`sandbox.network.allowAllUnixSockets`、`sandbox.network.allowUnixSockets` 和 `sandbox.network.allowMachLookup`。仅包含 `deny` 规则或 `"preset": "standard"` 的 `sandbox.credentials` 块不需要批准，因为它限制沙箱而不向代理提供凭据
* **自定义环境变量**：需要用户批准的已下发 `env` 变量，例如代理和基础 URL 变量；见[环境变量与审批对话框](#environment-variables-and-the-approval-dialog)
* **Hook 配置**：任何 hook 定义

通过 [`claudeMd`](https://code.claude.com/docs/en/settings-reference#claudemd) 键下发的托管 CLAUDE.md 不需要批准，因为它是给 Claude 的指令文本，而不是 Claude Code 运行的命令。Claude Code 仍会检查 Claude 在执行这些指令时使用工具的[权限](https://code.claude.com/docs/en/permissions.md)。在 v2.1.260 之前，`claudeMd` 值也需要批准。

如果看到 `Your organization may apply global configuration to Claude Code`，请继续工作：这是给 Team 和 Enterprise 用户的提示。

#### 审批记忆

Claude Code 会在你的配置目录中记录你的批准，除非你设置了 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars)，默认是 `~/.claude`。记录内容取决于设置获取使用的凭据：

* **由 `/login` 或 `claude auth login` 保存的 claude.ai 登录，或[无密钥 Console 登录](https://code.claude.com/docs/en/authentication.md#sign-in-without-an-api-key)**：每个组织一次批准，由最近批准的那个账号持有。
* **[Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)登录**：每个网关一次批准。

  如果你退出并重新登录同一网关，只要需要批准的设置没有变化，Claude Code 就不会再次显示对话框。当这些设置变化、你登录到不同网关，或你为该网关接受新证书时，Claude Code 会再次显示它。

  Claude Code 不会为通过纯 HTTP 访问的环回开发网关保存批准，因此每次登录后对话框都会再次出现。
* **任何其他凭据**，例如 API 密钥或 `CLAUDE_CODE_OAUTH_TOKEN`：对下发的设置一次批准，与设置的缓存副本一起保存在该配置目录中。当需要批准的设置变化时，以及在你运行 `/logout` 或 `claude auth logout` 之后（二者都会删除缓存副本），Claude Code 会再次显示对话框。

对 `sandbox.credentials` 或 `sandbox.network.tlsTerminate` 的批准也涵盖同一批下发设置中的 [`sandbox.network.allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains) 条目，因为这两个设置作用于该允许列表。当你的管理员添加或移除其中一个条目时，对话框会再次出现，尽管 `sandbox.network.allowedDomains` 本身不需要批准。

对于已保存的 claude.ai 登录，在 Claude Code 请求批准的会话中，例如在 v2.1.315 之前的版本上：

* 如果你退出并重新登录，或切换到另一个组织后再回来，只要这些设置未变，Claude Code 就不会再次显示对话框，除非期间有另一个账号在同一配置目录中为那个组织批准了它们。
* 如果你用另一个账号登录同一组织，即使设置未变，Claude Code 也会再次显示对话框。该账号的批准会取代先前的批准，因此当你切换回来时，Claude Code 会再次显示一次对话框。

Claude Code 并非总能显示对话框，例如以下情况：

* **无法显示对话框的交互式会话**：Claude Code 不应用已下发的设置，并保持上次批准的设置。对话框会在下一个能显示它的会话中出现。
* **`claude install` 或 `claude update`**：Claude Code 在这两个命令期间不显示对话框。命令使用上次批准的设置运行，对话框会在你的下一个交互式会话中出现。如果 Claude Code 在启动时等待设置获取（例如设置了 [`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup)，或在 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)部署中），它会在命令期间显示对话框，而从管道运行的安装会失败；见[安装期间不支持 Raw 模式](https://code.claude.com/docs/en/troubleshoot-install#raw-mode-is-not-supported-during-install)。在 v2.1.246 之前，Claude Code 也会在这些命令期间尝试显示对话框。
* **向终端打印但无法从键盘读取的 `claude plugin` 命令**：当 Claude Code 在启动时不等待设置获取时，该命令不会应用已下发的设置。没有[缓存设置](#fetch-and-caching-behavior)时，更改插件或 marketplace 的命令[会以错误停止](https://code.claude.com/docs/en/errors.md#managed-settings-need-your-approval)。有缓存设置时，它使用上次批准的设置运行。对话框会在你下次在终端运行 `claude` 时出现。

  当你在 Windows 上管道传输或重定向其输入时，或在 macOS 和 Linux 上同时还无法打开 `/dev/tty` 时，该命令无法从键盘读取。如果你也管道传输或重定向它的输出，则该次运行变为非交互式，下发的设置会在该次运行中生效。
* **错误在回答前关闭对话框**：Claude Code 不应用已下发的设置，并保持上次批准的设置。它会在下一个能显示对话框的会话中再次显示。
* **非交互式运行**，例如 `claude -p`、Agent SDK 会话，或 VS Code 扩展聊天面板、桌面应用 Code 选项卡中的会话：Claude Code 无法显示对话框。当下发的设置需要批准时，它们会在该次运行中生效。

  Claude Code 不会将设置记录为已批准。它通常也[不会缓存它们](#fetch-and-caching-behavior)，因此下一次运行必须再次获取。

#### 环境变量与审批对话框

Claude Code 会应用某些已下发的 `env` 变量而无需向用户显示审批对话框，包括：

* 功能和命令开关
* 模型选择和行为设置，例如 `ANTHROPIC_MODEL`、`DISABLE_PROMPT_CACHING` 和 `CLAUDE_CODE_EFFORT_LEVEL`
* 上下文窗口和压缩设置，例如 `DISABLE_AUTO_COMPACT`，但不包括 `CLAUDE_CODE_DISABLE_1M_CONTEXT`
* 终端 UI 和无障碍选项
* 数值限制、预算和超时

其他已下发的变量可能在生效前需要用户批准。例如，在 Claude Code 请求批准的会话中，只要这些变量为非空值，它就会询问：

* 代理或基础 URL 变量
* `OTEL_EXPORTER_OTLP_ENDPOINT`
* `CLAUDE_CODE_DISABLE_1M_CONTEXT`

当已下发的变量需要批准时，对话框会指明它，让用户准确看到策略要求设置什么。

Claude Code 根据已下发的值而不是变量名决定四个隐私开关是否需要批准：`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、`DISABLE_ERROR_REPORTING`、`DISABLE_TELEMETRY` 和 `DO_NOT_TRACK`。像 `1` 或 `true` 这样的真值只会关闭追踪、报告或其他非必要流量，因此 Claude Code 会直接应用而无需询问用户。对于其他任何非空值，Claude Code 会显示对话框。

Claude Code 同样根据已下发的值决定 [`API_FORCE_IDLE_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 是否需要批准：真值只会打开[正文空闲超时](https://code.claude.com/docs/en/network-config.md#streaming-idle-watchdogs)，因此 Claude Code 会直接应用而无需询问用户。对于其他任何非空值，Claude Code 会显示对话框。在 v2.1.248 之前，任何非空值都会触发对话框。

[`ANTHROPIC_CUSTOM_HEADERS`](https://code.claude.com/docs/en/env-vars#variables) 是否需要批准也取决于已下发的值。只用于标记请求的头（例如 `Accept-Language`）会直接应用。指明凭据、组织或租户选择器、路由或主机覆盖、或 API 行为头的行（例如 `Authorization`、`X-Api-Key`、`Host`、`anthropic-beta` 或 `X-Amzn-Bedrock-*` 头）需要批准。当行的名称不是有效的 HTTP 头 token，或其值包含 HTTP 头无法携带的字符时，该行也需要批准。检查会匹配头名称中的单词，因此包含 `client` 和 `version` 的 `X-Client-Version` 也需要批准。在 v2.1.251 之前，任何 `ANTHROPIC_CUSTOM_HEADERS` 值都无需批准即可应用。

对于 [`ENABLE_BETA_TRACING_DETAILED`](https://code.claude.com/docs/en/env-vars#variables) 或 [`OTEL_LOG_RAW_API_BODIES`](https://code.claude.com/docs/en/env-vars#variables)，像 `0` 或 `false` 这样的假值会直接应用而无需对话框，因为它只会关闭详细追踪或原始 API 正文捕获。这两个变量的其他任何非空值都需要批准。

## 平台可用性

服务器托管设置需要连接到 `api.anthropic.com`。下发还需要以下凭据之一：

* Team 或 Enterprise OAuth 登录
* 通过 `CLAUDE_CODE_OAUTH_TOKEN` 提供的 OAuth token
* 直接配置的 API 密钥
* `user_oauth` [Anthropic 配置文件](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)，除非该配置文件设置了 Anthropic API 以外的 `base_url`。需要 Claude Code v2.1.257 或更高版本。

[`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) 脚本返回的密钥和 [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation) 凭据都不会触发设置获取。如果你在企业管理控制台中设置提供商或网关，见[控制台设置何时适用](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority)。

使用某凭据认证的会话会收到拥有该凭据的组织的托管设置。来自 [Claude Console](https://platform.claude.com) 的 API 密钥属于创建它的 Console 组织，该组织与你的 claude.ai Team 或 Enterprise 组织是分开的。因此，你在 claude.ai Admin Settings 中配置的设置不会到达使用该密钥认证的会话，例如使用你公司 Console API 密钥的 CI 任务。要将其应用于该任务，请使用以下选项之一。OAuth token 选项不适用于使用 [`--bare`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) 运行的任务，因为 bare 模式不读取 `CLAUDE_CODE_OAUTH_TOKEN`。

* **OAuth token**：使用 [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 生成 token，为你的 Team 或 Enterprise 组织授权，并在任务环境中将其设为 `CLAUDE_CODE_OAUTH_TOKEN`。从该环境中移除任何[优先级高于](https://code.claude.com/docs/en/authentication.md#authentication-precedence)该 token 的凭据，例如 `ANTHROPIC_API_KEY`。
* **端点托管设置**：将[托管设置文件](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)部署到运行任务的机器。

使用[组织服务密钥](https://code.claude.com/docs/en/model-config.md#organization-model-restrictions)（不与成员绑定）的会话不会收到服务器托管设置。例如，Slack 频道中的 [Claude Tag 会话](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)不会收到它们。

在 Claude Desktop 应用的 [Cowork](https://claude.com/docs/cowork/overview) 会话中，即使用户使用 Team 或 Enterprise 账号登录，Claude Code 也不会从 claude.ai 管理控制台获取服务器托管设置。[策略在何处何时适用](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)涵盖哪些策略会到达用户机器上的 Cowork 会话以及远程 Cowork 会话。当 Cowork 用户在 claude.ai 上或 Cowork 的 **Customize** 中从 git 仓库添加 marketplace 时，claude.ai 仍会自行应用你的 [`strictKnownMarketplaces`](https://code.claude.com/docs/en/settings-reference#strictknownmarketplaces) 和 [`blockedMarketplaces`](https://code.claude.com/docs/en/settings-reference#blockedmarketplaces) 列表。[限制如何工作](https://code.claude.com/docs/en/plugins/org.md#restrict-what-users-can-install)描述了该检查。

如果你在服务器托管设置中设置了 [`browserExternalPageTools`](https://code.claude.com/docs/en/settings-reference#browserexternalpagetools) 或 [`disableBrowserExternalNavigation`](https://code.claude.com/docs/en/settings-reference#disablebrowserexternalnavigation)，你还会[限制桌面应用在 Cowork 和聊天中的内置浏览器](https://code.claude.com/docs/en/desktop.md#external-browsing-settings-also-apply-to-cowork-and-chat)，因为桌面应用会自行读取这两个键。

如果你在 shell 中导出 `CLAUDE_CODE_USE_*` 提供商变量或非默认的 `ANTHROPIC_BASE_URL`，Claude Code 会为你的会话跳过设置获取。[`claude doctor` 和 `/status` 会报告跳过的获取及其原因](#verify-settings-delivery)。

你无法用服务器托管的 `env` 块清除该导出，因为该块正是通过被导出阻止的获取到达的。[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)的 `env` 块同样无法恢复获取：Claude Code 在应用托管 `env` 块之前检查资格，因此端点托管的值会改变会话的提供商选择，但获取仍被跳过。

要恢复服务器托管下发，请从 shell 中移除该导出，或在用户设置的 `env` 块中将该变量设为 `""`（该块在资格检查之前应用）。要不依赖用户更改 shell 来强制执行策略，请改为通过端点托管渠道下发设置。

对于 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 和 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 部署，自托管的 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)提供等效的远程托管设置下发：通过网关登录的客户端从网关而不是 `api.anthropic.com` 获取托管设置。启动时的失败语义不同：无法到达网关的网关客户端会以错误退出，而不是回退到缓存设置；而每小时的后台刷新在两个渠道上都是失败开放（fail-open）。

## 审计日志

设置更改的审计日志事件可通过合规 API 或审计日志导出获取。请联系你的 Anthropic 客户团队获取访问权限。

审计事件包括执行的操作类型、执行操作所用账号和设备，以及对旧值和新值的引用。

## 安全考虑

服务器托管设置提供集中式策略执行，但它们作为客户端侧控制运行，而不是安全边界。在非受管设备上，用户不需要管理员或 sudo 访问权限即可绕过它们。

| 场景 | 行为 |
| :- | :- |
| 用户编辑缓存设置文件 | 被篡改的文件可以在启动时生效，但 [Claude Code 会扣留某些值](#fetch-and-caching-behavior)直到服务器确认负载 |
| 用户删除缓存设置文件 | 出现[首次启动行为](#fetch-and-caching-behavior) |
| 用户运行修改过的 Claude Code 二进制 | 能运行修改版客户端的用户可绕过任何客户端侧控制 |
| 用户运行旧版 Claude Code | 早于服务器托管设置的版本不会获取或应用它们 |
| API 不可用 | 未过期的缓存设置生效，[例外情况](#fetch-and-caching-behavior)除外。缓存设置已过期或缺失时，持有已保存的 Team 或 Enterprise claude.ai 登录的会话[通常无法启动](#fetch-and-caching-behavior)。已启动的会话可以在没有服务器托管设置的情况下运行，直到获取成功。使用 `forceRemoteSettingsRefresh: true` 或 [Claude apps 网关](#platform-availability)登录时，即使有缓存副本，CLI 也会在启动时退出，但 [`claude auth` 子命令](#enforce-fail-closed-startup)除外 |
| 用户使用不同组织认证 | 不会为受管组织之外的账号下发设置，包括使用 [Console API 密钥](#platform-availability)认证的会话 |
| 用户配置[第三方模型提供商](#platform-availability) | 服务器托管设置被绕过。包括设置 `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_MANTLE`、`CLAUDE_CODE_USE_VERTEX`、`CLAUDE_CODE_USE_FOUNDRY`、`CLAUDE_CODE_USE_ANTHROPIC_AWS`，或非默认的 `ANTHROPIC_BASE_URL` |
| 网络流量被拦截或重定向 | 禁用 TLS 验证或被拦截的流量可以更改客户端收到的设置 |

要记录本地设置文件（包括 `managed-settings.json`）的编辑，请使用 [`ConfigChange` hooks](https://code.claude.com/docs/en/hooks#configchange)。当服务器托管设置到达或刷新时，或当 MDM 描述文件或注册表策略更改时，Claude Code 不会运行它们，而 hook 也不能阻止 `policy_settings` 更改。

要限制你的用户可以使用客户端提供的凭据访问哪些组织，请参见 Claude 帮助中心的[使用租户限制强制执行网络级访问控制](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions)。如需更强的执行保证，请在加入 MDM 解决方案的设备上使用[端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)。

> [!WARNING]
>
> 当你从服务器托管配置中移除密钥时，该密钥会保留在该配置的早期版本中。请同时轮换它。

## 另见

管理 Claude Code 配置的相关页面：

* [所有设置](https://code.claude.com/docs/en/settings-reference.md)：每个设置键
* [端点托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)：由 IT 部署到设备的托管设置
* [认证](https://code.claude.com/docs/en/authentication.md)：为用户设置 Claude Code 访问权限
* [安全](https://code.claude.com/docs/en/security.md)：安全防护措施和最佳实践
