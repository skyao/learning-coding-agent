---
title: "文档：设置文件与优先级（Settings files and precedence）"
linkTitle: "设置文件与优先级"
date: 2026-12-15
originalTitle: "Settings files and precedence"
sourceUrl: "https://code.claude.com/docs/en/settings"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档说明 Claude Code 从 JSON 设置文件读取配置，并定义四类作用域：用户 ~/.claude/settings.json、共享项目 .claude/settings.json、项目本地 .claude/settings.local.json，以及组织下发的 managed-settings.json 等托管设置；另有一个 Claude Code 自用的第五个文件 ~/.claude.json。文档说明如何通过 /config 菜单、直接编辑设置文件，或用 --settings、专属命令行标志与环境变量为单个会话修改设置，以及文件监视重载、/status 与 claude doctor 检查、损坏设置文件时的 Settings Error、Settings Warning 和 Configuration error 行为。设置优先级从高到低为托管设置、命令行、项目本地、共享项目、用户；列表键通常合并而非覆盖，fallbackModel、modelPicker、availableModels、modelSettings 有各自的处理规则。文档还列出安全敏感键从更低层级取更严格值的托管设置优先级例外，并提供设置不生效时的排查步骤，以及云会话中共享项目设置、用户与本地设置和托管设置的不同读取方式。

**保留理由**：提供设置文件的作用域划分、修改与确认方法、热重载时机、错误处理、优先级与列表合并规则、例外项及云会话差异等操作细节。

---

设置文件与优先级

> 更改 Claude Code 设置，为某个键选择所属的作用域，确认更改，并了解当同一个键在多个位置设置时 Claude Code 使用哪个值。

设置是改变 Claude Code 行为方式的 JSON 键：它以哪个模型启动、无需询问即可运行什么、不能读取哪些文件、在终端中的外观，以及你的组织强制执行什么。

> [!TIP]
>
> 要查询某个具体的键，请前往 [All settings](https://code.claude.com/docs/en/settings-reference.md)，其中列出了每个键、设置它的文件、默认值和示例。

Claude Code 从 JSON 设置文件（例如 `~/.claude/settings.json`）读取设置。它会在几个位置查找这些文件，而[它从哪个文件读取某项设置决定了该设置适用于谁](#settings-files-and-who-they-affect)。本页介绍这些文件：应把某项设置放进哪个文件、如何更改设置并确认其生效，以及当同一个键在多个文件中设置时 Claude Code 使用哪个值。[配置权限](https://code.claude.com/docs/en/permissions.md)介绍 Claude Code 无需询问即可运行什么，以及如何编写 `allow`、`ask` 和 `deny` 规则。

> [!NOTE]
>
> 本页涵盖在你的机器上运行的 Claude Code：终端、[VS Code](https://code.claude.com/docs/en/vs-code.md) 和 [JetBrains](https://code.claude.com/docs/en/jetbrains.md) 扩展，以及[桌面应用](https://code.claude.com/docs/en/desktop.md)，它们都读取相同的设置文件。[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)在另一台机器上运行，只读取其中一部分；请参阅[云会话中的设置](#settings-in-cloud-sessions)。

## 设置文件及其影响对象

Claude Code 从四个文件读取设置，组织还可以从 claude.ai 控制台下发托管设置（managed settings）。每个来源都有一个作用域（scope）：保存在其中的设置所适用的人员和项目集合，无论对象只有你、项目中的所有人，还是你组织中的所有人。

| 作用域 | 文件 | 影响对象 | 用途 |
| :- | :- | :- | :- |
| 用户 | `~/.claude/settings.json` | 本机上每个项目中的你 | 个人偏好：主题、编辑器模式、默认模型、你自己的权限规则 |
| 共享项目 | `.claude/settings.json` | 在包含该文件的文件夹中工作的所有人。在 git 仓库中，将其提交以便队友获得 | 团队权限、hook、插件，以及项目所需的环境变量 |
| 项目本地 | `.claude/settings.local.json` | 仅此项目中的你。Claude Code 创建该文件时会将其排除在 git 之外；如果你手动创建，请自行将其加入 `.gitignore` | 针对单个项目的个人覆盖，以及共享前的测试 |
| 托管 | `managed-settings.json` 和其他[托管来源](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms) | 你的组织将其部署到的所有人；[设置优先级](#settings-precedence)说明什么可以覆盖它 | 安全策略与合规要求 |

在文件列中，`~/.claude` 是主目录中的 `.claude` 文件夹，而不带路径的 `.claude` 是项目内的 `.claude` 文件夹。

### 比较各设置文件的作用域

假设你的机器上有三个项目：`website/`、`api/` 和 `acme-app/`，一位队友有自己克隆的 `acme-app/`，而你在 `acme-app/` 上启动了一个[云会话](#settings-in-cloud-sessions)。

下图展示当你从这些文件夹启动 Claude Code 时，某项设置会应用在哪些文件夹中。点击某个设置文件可查看它覆盖的文件夹。

设置文件

你的机器

队友的机器

云会话

* **`~/.claude/settings.json`**：你机器上的每个项目，在队友的机器或云会话中均不生效
* **`acme-app/.claude/settings.json`**：你的 `acme-app/`。只有当你把该文件提交到版本控制后，它才会覆盖队友的克隆和云会话；在此之前，它只是你磁盘上的一个普通文件，其他人没有它
* **`acme-app/.claude/settings.local.json`**：仅你的 `acme-app/`。Claude Code 首次写入该文件时会将其加入全局 git 排除列表，因此它不会进入你的提交；如果你手动创建该文件，[请自行将其加入 `.gitignore`](#keep-personal-settings-out-of-a-repository)
* **托管设置**，无论是 `managed-settings.json` 文件、MDM 策略，还是来自 claude.ai 控制台的[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)：你组织将其部署到的每台机器上的每个项目，或者你用组织账号登录的每个项目。只有服务器托管设置会到达云会话

### 查找或创建设置文件

安装 Claude Code 不会创建任何设置文件。如果你的机器或项目中已经有一个，它来自以下来源之一：

* **托管**：由你的组织部署。你不创建也不编辑它。
* **共享项目**：已经在使用 Claude Code 的项目可能提交了一个。如果没有，请在项目文件夹中的 `.claude/settings.json` 处创建。
* **用户**和**项目本地**：由你自行创建，或让 Claude Code 创建。当你保存用户设置（例如主题）时，它会写入 `~/.claude/settings.json`。当你在权限提示中给出长期批准（例如对某条 Bash 命令选择「是，且不再询问」）时，它会写入 `.claude/settings.local.json`。

> [!NOTE]
>
> 在 Windows 上，`~/.claude` 指的是 `%USERPROFILE%\.claude`。若要将主目录中的文件放在其他位置，请设置 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars)；之后 Claude Code 会在那里存储你的设置、会话历史和插件。

Claude Code 还自行维护第五个文件 [`~/.claude.json`](https://code.claude.com/docs/en/claude-directory#ce-claude-json)，你不需要编辑它。它保存你的账号详情、[MCP 服务器](https://code.claude.com/docs/en/mcp.md)配置、各项目状态（例如信任决定），以及 `/config` 为你写入的[全局配置键](https://code.claude.com/docs/en/settings-reference.md#global-config-settings)。

### 与团队共享设置

提交 `.claude/settings.json`，这样每个克隆仓库的人都会获得相同的权限、hook 和插件设置。每位队友仍然可以在自己的 `.claude/settings.local.json` 中为自己覆盖这些设置，因此个人例外不需要提交。完整的团队文件示例见[团队的共享设置](https://code.claude.com/docs/en/settings-example.md#a-teams-shared-settings)。

你提交的部分内容要等每位队友[信任该文件夹](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)后才会生效，而有几个键从仓库文件读取永远不会生效；[排查不生效的设置](#common-cases)同时涵盖这两种情况。

### 让个人设置不进入仓库

要在某个项目中为自己更改设置，请将其保存在项目内的 `.claude/settings.local.json` 中。Claude Code 会在已提交的 `.claude/settings.json` 之上应用该文件，因此如果已提交的文件设置了 `"model": "claude-sonnet-5"` 而你想要 Opus，请在本地文件中放入 `"model": "claude-opus-5-5"`，这样只有你的会话会改变。

Claude Code 也会写入该文件、使其不进入你的提交，并在无需信任步骤的情况下应用其中的 allow 规则：

* **Claude Code 也会写入它。** 当 Claude 请求运行 Bash 命令的权限而你选择「是，且不再询问」时，Claude Code 会将那项[权限批准](https://code.claude.com/docs/en/permissions.md#permission-system)作为 `allow` 规则保存在这里。
* **除非你手动创建了它，否则不需要自己将其加入 gitignore。** Claude Code 首次在不忽略该文件的 git 仓库中写入该文件时，会将 `**/.claude/settings.local.json` 加入你的全局 git 排除文件，因此该文件在所有仓库中都不会进入你的提交。当你的全局 git 配置将其设为绝对路径或以 `~` 开头的路径时，该文件是 `core.excludesFile`；否则它是 `$XDG_CONFIG_HOME/git/ignore`，或在未设置 `XDG_CONFIG_HOME` 时为 `~/.config/git/ignore`。如果你手动创建了该文件且 Claude Code 尚未写入它，请自行将其加入 `.gitignore`。
* **文件保持未跟踪状态时，其 allow 规则不需要等待信任。** 因为该文件属于你而非仓库，Claude Code 应用其 `allow` 规则时无需对已提交文件所要求的[工作区信任](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)步骤。如果该文件被 git 跟踪，信任步骤同样适用；请参阅[何时本地设置文件需要信任](https://code.claude.com/docs/en/permissions.md#when-your-local-settings-file-needs-trust)。

#### Claude Code 在 git 仓库中把本地文件放在哪里

当 Claude 请求运行 Bash 命令的权限而你选择「是，且不再询问」时，Claude Code 会将那项批准作为 `allow` 规则保存在 `.claude/settings.local.json` 中。如果你在 git 仓库的子目录中启动 Claude Code，它会在仓库根目录读写该文件，并将批准应用于整个仓库。在[工作树（worktree）](https://code.claude.com/docs/en/worktrees.md)中，它使用主检出根目录下的文件。

有两条规则限定根目录位置：

* **何时文件保留在 `.claude/settings.json` 旁边**：在 git 仓库之外、仓库根目录是你的主目录时、在 Windows 上，或者仓库根目录或其 `.git`、`.claude` 条目不属于你的用户时。
* **文件中的路径不以仓库根目录为锚点**：以 `/` 开头的权限规则或相对沙箱路径反而[以会话的主要工作目录为锚点](https://code.claude.com/docs/en/permissions.md#read-and-edit)。

在 v2.1.211 之前，Claude Code 将该文件保存在启动目录中。它仍会读取早期版本留在那里的文件以及根目录文件；当两者设置同一个键时，采用根目录的值，两个文件中的权限规则都会生效。Agent SDK 的 [`resolveSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#resolvesettings) 辅助函数始终从启动目录读取文件。

Claude Code 从会话的[主要工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)读取共享的 `.claude/settings.json`，因此要使用提交在仓库根目录的文件，请在仓库根目录启动 Claude Code。在你[用 `/cd` 移动会话](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)后，Claude Code 改为从新目录读取两个项目文件，并按相同规则放置本地文件。从移动后的目录读取它们需要 Claude Code v2.1.246 或更高版本。对于从桌面应用启动的工作树会话，请参阅[工作树与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

### 查看你的组织强制执行了哪些设置

如果你的组织管理 Claude Code，有些设置已为你确定，你在自己的文件中设置任何内容都不会改变它们。要查看具体是哪些，请运行 `/status`：`Setting sources` 行会列出适用于你的托管来源。[开发者可以更改什么](https://code.claude.com/docs/en/managed-settings.md#what-a-developer-can-change)涵盖本地管理员权限以及 Claude Code 以外的工具。

托管设置通过托管设置页面上的[投递机制](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)到达你这里，最常见的有：

* [服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)：Claude Code 从 claude.ai 管理控制台或自托管的 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)获取
* MDM 或操作系统级策略，以及系统目录中的 `managed-settings.json` 文件
* 嵌入宿主（例如 Claude Desktop），通过 SDK 的 `managedSettings` 选项；请参阅[从嵌入宿主控制策略](https://code.claude.com/docs/en/managed-settings.md#parent-settings-from-embedding-hosts)

在 Claude Desktop 应用中于你的机器上运行的 [Cowork](https://claude.com/docs/cowork/overview) 会话中，Claude Code 不会从 claude.ai 管理控制台获取服务器托管设置，并且会读取部署到你设备的策略，除非你组织的 Claude Desktop 配置设置了 `requireCoworkFullVmSandbox`。[策略在何处何时适用](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)涵盖 Cowork 和云会话。

如果你是管理员，[为你的组织设置 Claude Code](https://code.claude.com/docs/en/admin-setup.md)会引导你选择要强制执行的内容，[部署托管设置](https://code.claude.com/docs/en/managed-settings.md)涵盖投递方式以及如何确认策略已生效。关于 claude.ai 管理控制台中的托管设置编辑器可能显示的警告，请参阅[配置服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md#configure-server-managed-settings)。

## 更改设置

你可以从 `/config` 菜单更改设置、通过编辑设置文件更改，或通过命令行仅为一个会话更改。

Claude Code 的系统提示词不公开。要向 Claude 提供长期指令，请使用 [`CLAUDE.md` 文件](https://code.claude.com/docs/en/memory)或 `--append-system-prompt` 标志。

### 使用 /config 菜单

在 Claude Code 中运行 `/config` 并打开 **Config** 标签页。它列出一小组个人选项，例如主题、编辑器模式和详细输出，而非所有设置键。选择一个选项进行更改；Claude Code 会为你保存：

* **大多数选项**：`~/.claude/settings.json`
* **输出样式（Output style）**：`.claude/settings.local.json`
* **[全局配置选项](https://code.claude.com/docs/en/settings-reference.md#global-config-settings)**：`~/.claude.json`

要不用菜单设置某个选项，请传入 `key=value`，例如 `/config verbose=true`。

> [!NOTE]
>
> `/config` 属于终端界面。[VS Code](https://code.claude.com/docs/en/vs-code.md) 聊天面板和[桌面应用](https://code.claude.com/docs/en/desktop.md)不会打开它；请在其中通过编辑设置文件或使用这些应用自己的设置来更改设置。

### 编辑设置文件

在编辑器中打开所需作用域的设置文件，并添加或修改键。设置文件是严格的 JSON：`//` 注释或尾随逗号都是语法错误，Claude Code 会在下次启动时将该文件报告为[设置错误（Settings Error）](#fix-a-broken-settings-file)。例如，要让 Claude Code 无需询问即可运行你的 lint 和测试命令，并阻止它读取 `.env` 文件，请在 `~/.claude/settings.json` 中添加：

```json ~/.claude/settings.json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

`permissions` 下的每个条目都是一条规则，指定一个工具以及它被允许做什么；[配置权限](https://code.claude.com/docs/en/permissions.md)解释其语法。`$schema` 行指向 Claude Code 设置的[已发布 JSON 模式](https://json.schemastore.org/claude-code-settings.json)，它能在 VS Code、Cursor 以及任何支持 JSON 模式（JSON schema）的编辑器中提供自动补全和行内校验。模式可能落后于最新的 CLI 发布版本，因此对最近文档中记录的键出现校验警告并不意味着你的配置无效。

保存后，在 Claude Code 中运行 `/status` 确认文件已加载；[确认已加载的内容](#check-what-loaded)说明 `Setting sources` 行显示什么，以及损坏文件如何报告。

关于完整的个人文件、团队文件和组织文件示例（每个键都附有注释），请参阅[示例设置文件](https://code.claude.com/docs/en/settings-example.md)。

### 为单个会话更改设置

要在不保存的情况下试用某个值，请在启动 Claude Code 时设置它。有三种方式：

* **`--settings`**：以 JSON 形式内联传入键，或传入文件路径。Claude Code 会在用户、项目、本地文件之上以及托管设置之下应用它。使用 `--settings` 时，不能设置 [`Managed` 或 `Global config`](https://code.claude.com/docs/en/settings-reference#scopes) 键或某些用户设置键，例如 [`prependPlugins`](https://code.claude.com/docs/en/settings-reference#prependplugins)。
* **该键专属的标志**：有些键有自己的标志，例如 `model` 对应的 `--model`，以及 `effortLevel` 和 `modelSettings` 对应的 `--effort`。
* **环境变量**：在运行 `claude` 之前导出该键配对的变量，例如 `model` 对应的 `ANTHROPIC_MODEL`。

[设置参考](https://code.claude.com/docs/en/settings-reference.md)中每个键的条目列出了其单会话覆盖方式以及哪一个优先，因此请查看你要更改的键对应的条目。

在会话内运行的命令大多会保存你的选择：当你在 `/config` 中更改设置时，Claude Code 会将其写入设置文件；`/model` 会将值保存为新会话的默认值。

如果你在 `/model` 选择器中按 `s`，Claude Code 会切换模型但不会将其保存为用户默认值。[调整 effort 级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)说明 `/effort` 的哪些选择会被 Claude Code 保存为你当前所用模型的默认值，哪些仅对当前会话生效。

例如，要在不更改默认值的情况下以 Opus 启动一个会话：

```bash
claude --settings '{"model": "claude-opus-5-5"}'
```

### 编辑何时生效

Claude Code 监视你的设置文件并在其变化时重新加载，因此大多数编辑无需重启即可应用到正在运行的会话，包括对 `permissions`、`hooks` 以及 `apiKeyHelper` 等凭证辅助程序的编辑。如果你在会话中途创建了一个设置文件，且其文件夹在会话启动时已存在，Claude Code 也会加载它。对于项目的 `.claude/` 文件夹，即使你在同一会话中创建该文件夹，它也会加载其中的文件。

重新加载涵盖用户、项目、本地和托管设置。对于直接编辑设置文件，Claude Code 会运行 [`ConfigChange` hook](https://code.claude.com/docs/en/hooks#configchange)，但不会对来自 MDM 或 claude.ai 控制台的托管设置运行该 hook。通过 MDM 或 claude.ai 控制台到达的托管设置按计划到达正在运行的会话，而不是在保存时到达；[投递表](https://code.claude.com/docs/en/managed-settings.md#choose-a-delivery-mechanism)给出了各来源的投递方式。

Claude Code 对某些键只在会话启动时读取一次，因此编辑它们不会到达正在运行的会话。管理端同样需要等待重启的键（例如 `requiredMinimumVersion`）列在[策略在何处何时适用](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)下。你最可能在中途编辑的有：

* [`model`](https://code.claude.com/docs/en/settings-reference#model)：使用 [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model)在会话中途切换。每个模型都有自己的提示缓存，因此切换后的第一个请求会以未缓存方式重新读取整个对话；请参阅[切换模型](https://code.claude.com/docs/en/prompt-caching.md#switching-models)
* [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) 和 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings)：使用 [`/effort`](https://code.claude.com/docs/en/model-config#adjust-effort-level)在会话中途更改 effort

如果你在会话中途移除 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)，文件工具在正在运行的会话中仍会保留该阻止。要解除它，请从每个设置该键的设置文件中移除它，然后重启每个正在运行的会话。

### 确认已加载的内容

在 Claude Code 中运行 `/status` 查看哪些设置来源处于活动状态。**Status** 标签页包含一行 `Setting sources`，列出正在使用的来源（例如 `User settings` 或 `Project local settings`），并跳过空文件。通过 `--settings` 标志传入的设置显示为 `Command line arguments`。

当[托管设置](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)生效时，托管设置条目会在括号中显示它们如何到达你的机器。

要列出 Claude Code 拒绝的设置条目，请运行 [`claude doctor`](https://code.claude.com/docs/en/debug-your-config)。

### 修复损坏的设置文件

Claude Code 在交互式会话启动时报告损坏的 JSON 和某些无效值：

* **设置错误（Settings Error）**：用户、项目或本地文件包含无效 JSON 或模式拒绝的值。交互式会话启动时，Claude Code 显示一个对话框，让你在 Claude 的帮助下修复文件、退出，或忽略损坏的设置继续。
* **设置警告（Settings Warning）**：只有个别条目失败，例如格式错误的权限规则或未知的 hook 事件名。Claude Code 跳过这些值并保留文件其余部分生效。
* **托管设置**：Claude Code 继续强制执行文件的其余部分。[托管设置中的无效条目](https://code.claude.com/docs/en/managed-settings.md#invalid-entries-in-managed-settings)说明它会丢弃什么，以及在你修复之前哪些键会回退到更严格的值。对于不是有效 JSON 的托管设置文档，请参阅[无法解析托管设置文档](https://code.claude.com/docs/en/errors.md#managed-settings-document-could-not-be-parsed)。
* **配置错误（Configuration error）**：[`~/.claude.json`](https://code.claude.com/docs/en/claude-directory#ce-claude-json)无法解析。`claude -p` 运行会退出。请参阅[~/.claude.json 中的配置错误](https://code.claude.com/docs/en/errors.md#configuration-error-in-claude-json)恢复较早的副本。Claude Code 会将损坏文件复制到 `~/.claude/backups/.claude.json.corrupted.<timestamp>`，并在交互式会话中询问是退出并修复它，还是重置为默认配置。当文件为空且没有可恢复的备份时，Claude Code 使用默认设置启动。

继续后，运行 `/status` 查看受影响的文件，并运行 `claude doctor` 查看每个错误的详情。

#### `-p` 运行中的损坏设置

`-p` 运行不显示对话框。除非[托管设置文档无法解析](https://code.claude.com/docs/en/errors.md#managed-settings-document-could-not-be-parsed)，Claude Code 会跳过损坏的用户、项目或本地文件或其损坏的值，并继续处理其余部分。

使用默认的 `text` [输出格式](https://code.claude.com/docs/en/headless.md#get-structured-output)时，stderr 会列出未加载或被跳过的内容：

```text
These settings did not load, so nothing in them is in effect, including hooks, permission rules and sandbox settings, though environment variables they already set can stay:
  /home/you/.claude/settings.json (cleanupPeriodDays): Expected number, but received string
These settings entries were skipped; the rest of each source is in effect:
  /home/you/app/.claude/settings.json (permissions.allow): Invalid permission rule "Bash(ls) x" was skipped: Malformed Tool(content) rule. Rules take the form Tool or Tool(content) and must end at the closing ")"; parentheses inside the content are literal
Fix each problem listed, then start Claude Code again. For settings sent with applyFlagSettings, shown as SDK inline settings, send them again instead.
```

在一次忽略某项设置的 `-p` 运行后，从终端运行 `claude doctor` 查看它丢弃了什么。

## 设置优先级

当同一个键出现在多个位置时，Claude Code 使用设置它的最高层级的值。下面的层级栈展示了各层级（最高在顶部）；较高层级的键会覆盖其下方任何位置的同一个键。

设置优先级从高到低：托管设置、命令行、项目本地、共享项目、用户。在较高层级设置的键会覆盖在较低层级设置的同一个键。

按优先级从高到低排列：

1. **托管设置**：你的组织通过 `managed-settings.json` 文件、MDM 策略或[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)部署的内容。你自己的设置文件或 `--settings` 中的任何内容都无法覆盖托管键。对于 `--model` 等标志可为一个会话更改的托管键，请参阅[开发者可以更改什么](https://code.claude.com/docs/en/managed-settings.md#what-a-developer-can-change)。
2. **命令行**：通过 `--settings <file-or-json>` 传入的 JSON，仅对一个会话生效。请参阅[为单个会话更改设置](#change-a-setting-for-one-session)。
3. **项目本地设置**（`.claude/settings.local.json`）：你在此项目的个人设置。
4. **共享项目设置**（`.claude/settings.json`）：检入源代码管理的设置。
5. **用户设置**（`~/.claude/settings.json`）：你在所有项目中的个人设置。

环境变量不是这个层级栈中的一层。当某种行为同时有 shell 变量和设置键时，哪一个生效按每一对分别决定，而不是按层级：在你的 shell 中导出的 `ANTHROPIC_MODEL` 优先于任何文件中的 `model` 键，而 `ANTHROPIC_DEFAULT_MODEL` 只在没有文件设置 `model` 时生效。[环境变量参考](https://code.claude.com/docs/en/env-vars.md#precedence)说明哪些键有配对变量以及 Claude Code 先读取哪一个。设置文件中的 `env` 块是普通键，遵循上述层级。

对于少数安全敏感的键，Claude Code 会采用较低层级更严格的值覆盖托管值；[托管设置优先级的例外](#exceptions-to-managed-settings-precedence)列出了这些键。

### 列表合并而非覆盖

当你在多个文件中设置同一个列表键（例如 `permissions.allow`）时，Claude Code 会合并列表而不是选择其中一个，这样每个文件都能添加条目而不移除另一个文件的条目。有四个保存模型列表或按模型条目的键遵循各自的规则：

* [`fallbackModel`](https://code.claude.com/docs/en/settings-reference#fallbackmodel) 是有序链，其中位置有意义，因此 Claude Code 从定义它的最高优先级文件取整个值。
* [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) 保存一个有序行列表加一个替换标志，因此 Claude Code 从不合并两个来源的行。它从定义它的托管设置、`--settings` 和用户设置中的最高者取整个值，并忽略项目和本地设置中的该键。需要 Claude Code v2.1.242 或更高版本。
* [`availableModels`](https://code.claude.com/docs/en/settings-reference#availablemodels)：当 Claude Code 应用的托管设置定义了它时，Claude Code 按原样应用该列表，并忽略你在用户、项目或本地设置中添加的条目，除非嵌入 Claude Code 的应用提供自己的模型列表；请参阅[托管设置优先级的例外](#exceptions-to-managed-settings-precedence)。托管来源之间该列表也从不合并；[Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)说明采用哪个来源的列表。在非托管作用域之间，Claude Code 照常合并数组。
* [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings)：Claude Code 逐个模型解析它，同时结合 [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel)。`modelSettings` 条目说明哪个文件的值适用于某个模型。

### 优先级示例

Claude 工作时，Claude Code 会在加载指示器下方显示一行提示，例如「使用 /config 更改你的默认权限模式（包括 Plan Mode）」。假设你想关闭这些提示，于是在 `~/.claude/settings.json` 中将 [`spinnerTipsEnabled`](https://code.claude.com/docs/en/settings-reference#spinnertipsenabled) 设为 `false`。下面的每个场景都是可能让提示重新开启的因素，以及你可以采取的应对措施。

#### 团队设置覆盖个人设置

你团队的 `.claude/settings.json` 将其设为 `true`。Claude Code 使用项目值，因为共享项目位于用户之上，因此你在该项目中看到提示，而在其他项目中都看不到。

你可以恢复自己的值：在该项目的 `.claude/settings.local.json` 中添加 `"spinnerTipsEnabled": false`。项目本地位于共享项目之上，因此你在那里的会话不再显示提示，而队友的会话不变。

#### 组织设置覆盖一切

如果你组织的托管设置将 `spinnerTipsEnabled` 键设为 `true`，该值会覆盖用户、项目、本地设置以及 `--settings` 标志。

要关闭提示，请让你的管理员更改托管值。运行 `/status` 查看适用的是哪个托管来源。

#### 命令行仅为一个会话覆盖你的文件

你以 `claude --settings '{"spinnerTipsEnabled": true}'` 启动了会话。命令行位于除托管之外的每个文件之上，因此即使你的文件写着 `false`，该会话也会显示提示。

你在下一个会话中会恢复自己的值；`--settings` 只持续一个会话，且不会写入任何文件。

#### 标志或环境变量设置同样的内容

有些键有命令行标志或环境变量，无论哪个文件设置了该值，它们都会覆盖设置值：`ANTHROPIC_MODEL` 覆盖 [`model`](https://code.claude.com/docs/en/settings-reference#model) 设置，`--model` 为会话同时覆盖两者。

能否恢复你的值取决于该键：取消设置变量或去掉标志，并查看[设置参考](https://code.claude.com/docs/en/settings-reference.md)中该键的条目以及[环境变量参考](https://code.claude.com/docs/en/env-vars.md)中该变量的行，了解 Claude Code 使用哪一个。

### 排查不生效的设置

当你设置了某个键而 Claude Code 的行为却不像你设置的那样时，先从 `/status` 查看它加载了哪些文件，然后在下面查找你的症状。[调试配置](https://code.claude.com/docs/en/debug-your-config.md)涵盖更广泛的检查，包括干净配置测试。

#### 你设置的值被忽略

其他东西设置了同一个键、该文件无法设置该值，或者文件未加载：

* **更高层级设置了它。** 另一个设置文件、`--settings` 标志或托管来源在你之上设置了该键；[层级栈](#settings-precedence)说明是哪一个。标志或环境变量也可以单独覆盖该键，按每个键分别决定；[设置参考](https://code.claude.com/docs/en/settings-reference.md)中该键的条目说明 Claude Code 使用哪一个，[`env` 条目](https://code.claude.com/docs/en/settings-reference#env)涵盖托管 `env` 值与 shell 导出的对比。
* **安全键保持其严格值。** 对少数键，Claude Code 会采用任何文件中的限制性值，因此项目中对 [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/settings-reference#disableclaudeaiconnectors) 的 `true` 会保持生效；请参阅[托管设置优先级的例外](#exceptions-to-managed-settings-precedence)。
* **该文件无法设置该值。** [`permissions.defaultMode`](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode) 的值 `auto` 和 `bypassPermissions` 从项目或本地设置中不生效；请在用户或托管设置中设置它们，或为单个会话传入 `--permission-mode`。在 v2.1.257 之前，`bypassPermissions` 从任何文件都生效。

  [`env`](https://code.claude.com/docs/en/settings-reference#env) 块中的遥测导出变量同样从项目或本地设置中不生效，少数关闭值除外。[Claude Code 在 `env` 中忽略的变量](https://code.claude.com/docs/en/settings-reference#variables-claude-code-ignores-in-env)列出了这些变量和那些值。
* **文件损坏。** 无效 JSON 或被拒绝的值会使 Claude Code 跳过该文件或该条目；请参阅[修复损坏的设置文件](#fix-a-broken-settings-file)。

#### 在 Claude Code 中所做的更改在新会话中丢失

当你在 Claude Code 内部为新的会话保存选择时（例如用 `/model` 保存默认模型），Claude Code 会将其写入你的用户设置文件 `~/.claude/settings.json`。如果你无法写入该文件（例如因为另一个工具生成它或将其链接到只读副本），更改只对当前会话生效，下一次会话就会丢失。请在生成该文件的工具中设置该键，或将文件替换为你可写入的文件。

如果你能写入该文件但更改仍不持久，请检查该更改是否[仅对一个会话生效](#change-a-setting-for-one-session)或[更高层级设置了同一个键](#a-value-you-set-is-ignored)。对于 `model` 键，[新会话以与你选择的不同模型启动](https://code.claude.com/docs/en/model-config.md#a-new-session-starts-on-a-different-model-than-you-picked)列出了更多原因。

#### 托管更改尚未到达你这里

托管来源按[投递表](https://code.claude.com/docs/en/managed-settings.md#choose-a-delivery-mechanism)中的计划到达正在运行的会话，因此请先重启会话。如果之后 `/status` 列出的来源与管理员更改的来源不同，说明另一个更高优先级的来源在生效；[Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)给出了顺序。

#### 提交的键没有到达队友

有两件事会阻止 `.claude/settings.json` 中的键对每个克隆它的人生效：

* **Claude Code 在仓库文件中忽略该键。** 在[设置索引](https://code.claude.com/docs/en/settings-reference.md#settings-index)的 Scope 列中查找 `User, local, or managed`、`User or managed`、`User`、`Managed` 或 `Global config`。这些键从共享文件中永远不会生效，少数可以被仓库文件关闭的键除外。这些条目各自在 Scope 行中说明了这一点。`Global config` 键只从 `~/.claude.json` 生效。

  在 `env` 键内部，遥测导出变量同样从共享文件中不生效，少数关闭值除外；请参阅[Claude Code 在 `env` 中忽略的变量](https://code.claude.com/docs/en/settings-reference#variables-claude-code-ignores-in-env)。
* **该键等待信任。** `permissions.allow` 规则、`permissions.additionalDirectories`、`extraKnownMarketplaces` 以及大多数 [`env`](https://code.claude.com/docs/en/settings-reference#env) 值只有在每位队友[信任该文件夹](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)后才生效。在此之前，他们仍会看到提示，也不会获得该文件声明的市场中的插件。`deny` 和 `ask` 规则立即生效。

#### 权限规则的组合方式与预期不同

* **你在权限提示中选择了「是，且不再询问」，但仍被提示同一工具。** 该选择将一条 `allow` 规则保存到你的本地文件，而那里的 `allow` 规则不会优先于来自项目或托管文件的 `ask` 规则；[权限规则如何组合](https://code.claude.com/docs/en/permissions.md#settings-precedence)解释了顺序。在 VS Code 扩展中，批准卡片允许你选择目标文件，包括项目的共享文件，这会改变所有人的规则；在 CLI 中，Claude Code 只写入你的本地文件。
* **你组织的 allow 规则仍与你的规则一起生效。** 这是预期行为：Claude Code 跨作用域合并 [`permissions.allow`](https://code.claude.com/docs/en/settings-reference#permissions-allow)，除非你的组织设置了 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)。

### 托管设置优先级的例外

对于少数其值用于限制会话的键，Claude Code 会采用来自原本无法覆盖托管设置的作用域中的限制性值。

下表列出这些键、Claude Code 采用的值以及来自哪里：

| 键 | Claude Code 采用的值 | 说明 |
| :- | :- | :- |
| [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/settings-reference#disableclaudeaiconnectors) | 任何作用域中的 `true` | 即使托管来源设为 `false` 也会采用 |
| [`disableRemoteControl`](https://code.claude.com/docs/en/settings-reference#disableremotecontrol) | 任何作用域中的 `true` | 即使托管来源设为 `false` 也会采用。需要 Claude Code v2.1.339 或更高版本 |
| [`enableArtifact`](https://code.claude.com/docs/en/settings-reference#enableartifact) | 任何作用域中的 `false`，以及任何作用域中的 `disableArtifact: true` | 即使托管来源设为 `true` 也会采用；没有任何东西能重新开启 [Artifact 工具](https://code.claude.com/docs/en/artifacts.md#disable-artifacts)。需要 Claude Code v2.1.242 或更高版本 |
| [`isolatePeerMachines`](https://code.claude.com/docs/en/settings-reference#isolatepeermachines) | 任何作用域中的 `true` | 即使托管来源设为 `false` 也会采用 |
| [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) | 任何作用域中的 `true` | 即使托管来源设为 `false` 也会采用。需要 Claude Code v2.1.257 或更高版本 |
| [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) | 任何作用域中的 `true` | 即使托管来源设为 `false` 也会采用。需要 Claude Code v2.1.314 或更高版本 |
| [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) | `~/.claude/settings.json` 或 `--settings` 中的 `true` | 即使托管来源设为 `false` 也会采用。需要 Claude Code v2.1.319 或更高版本 |
| [`autoMode.classifyAllShell`](https://code.claude.com/docs/en/settings-reference#automode-classifyallshell) | `~/.claude/settings.json` 或 `--settings` 中的 `true` | 即使托管来源设为 `false` 也会采用 |
| [`remoteControlAtStartup`](https://code.claude.com/docs/en/settings-reference#remotecontrolatstartup) | `.claude/settings.json` 或 `.claude/settings.local.json` 中的 `false` | 即使托管来源设为 `true` 也会采用；项目或本地中的 `true` 会被忽略。对于服务器托管的 `true`，请参阅[为所有会话启用远程控制](https://code.claude.com/docs/en/remote-control.md#enable-remote-control-for-all-sessions) |
| [`crossSessionInbound`](https://code.claude.com/docs/en/settings-reference#crosssessioninbound) | `.claude/settings.json` 或 `.claude/settings.local.json` 中更严格的值，按 `accept` \< `hold` \< `refuse` 阶梯 | 优先于托管、`--settings` 和用户值；不是更严格的项目或本地值会被忽略 |
| [`useAutoModeDuringPlan`](https://code.claude.com/docs/en/settings-reference#useautomodeduringplan) | 任何托管来源、`--settings`、`~/.claude/settings.json` 或 `.claude/settings.local.json` 中的 `false` | 即使获胜的托管来源设为 `true` 也会采用；`.claude/settings.json` 中的 `false` 会被忽略。关于启动时省略的文件，请参阅[该键的条目](https://code.claude.com/docs/en/settings-reference.md#useautomodeduringplan) |
| [`syncClaudeAiSkills`](https://code.claude.com/docs/en/settings-reference#syncclaudeaiskills) | 任何托管来源、`--settings`、`~/.claude/settings.json` 或 `.claude/settings.local.json` 中的 `false` | 即使获胜的托管来源设为 `true` 也会采用；`.claude/settings.json` 中的 `false` 会被忽略 |
| [`syncClaudeAiPlugins`](https://code.claude.com/docs/en/settings-reference#syncclaudeaiplugins) | 任何托管来源、`--settings`、`~/.claude/settings.json` 或 `.claude/settings.local.json` 中的 `false` | 即使获胜的托管来源设为 `true` 也会采用；`.claude/settings.json` 中的 `false` 会被忽略 |
| [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) | 任何作用域中的较低上限，包括 `--settings` | 即使 Claude Code 应用的托管设置设定了更高上限也会采用；应用最低的上限。需要 Claude Code v2.1.267 或更高版本 |

在自身内部运行 Claude Code 并设置了 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars) 的应用也是一个例外。Claude Code 会采用该应用的模型配置，优先于每个托管来源中的 `model`、`fallbackModel`、`modelPicker` 和 `modelOverrides` 键，以及托管 `env` 块中的模型选择变量（例如 `ANTHROPIC_MODEL` 和 `ANTHROPIC_DEFAULT_*_MODEL` 系列）。除非该应用提供自己的列表，否则 Claude Code 会继续强制执行托管的 [`availableModels`](https://code.claude.com/docs/en/settings-reference#availablemodels) 允许列表。

## 云会话中的设置

[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)在你仓库的全新克隆上的[云环境](https://code.claude.com/docs/en/cloud-environments.md)中运行。这改变了哪些设置能到达它：

* **项目中的云线程**：在[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)的云线程中，无论项目有多少个仓库，仓库的 `.claude/settings.json` 权限规则、hook 或 `env` 都不生效。[线程从你的仓库获取什么](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)列出了可改用的方式。
* **共享项目设置**（`.claude/settings.json`）：在项目线程之外的单个仓库会话中会读取，因为该文件是克隆的一部分，且会话在其中启动。将设置提交到那里即可在这些会话中生效。
* **包含多个仓库的共享项目设置**：在 Anthropic 托管的环境中，包含多个仓库的会话在克隆之上启动，只读取每个仓库 `.claude/settings.json` 中的 `enabledPlugins` 和 `extraKnownMarketplaces` 键，不读取权限规则、hook、`env` 或其他键。仓库声明的市场在云会话中仍然[不会被添加](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)。对于自托管环境，请参阅[哪个仓库的设置生效](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories)。
* **用户和项目本地设置**（`~/.claude/settings.json` 和 `.claude/settings.local.json`）：云环境中不读取你的副本。两者都留在你的机器上，且本地文件不在克隆中。
* **托管设置**：你设备上的 `managed-settings.json` 文件或 MDM 配置文件不会到达云会话。你组织的[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)会；[覆盖范围](https://code.claude.com/docs/en/model-config.md#surface-coverage)列出了哪些云会话接收它们。[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)还会读取其运行器镜像中的托管设置文件。[Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)说明该文件何时适用。
* **`/config`**：在浏览器中的 claude.ai/code 上，它会打开 **Settings > Code** 而不是更改某个值。要为云会话更改设置，请在环境上设置[环境变量](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)。在项目线程之外的单个仓库会话中，你也可以将键提交到该仓库的 `.claude/settings.json`。

[从你的设置中保留下来什么](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)列出了其余内容：`CLAUDE.md`、技能、MCP 服务器、插件和凭证。

## 接下来

* [All settings](https://code.claude.com/docs/en/settings-reference.md)：每个键，以及设置它的位置和示例
* [示例设置文件](https://code.claude.com/docs/en/settings-example.md)：个人文件、团队文件和一个组织的托管文件
* [配置权限](https://code.claude.com/docs/en/permissions.md)：allow、ask 和 deny 规则，以及 Claude Code 无需询问即可运行什么
* [环境变量](https://code.claude.com/docs/en/env-vars.md)：Claude Code 读取的变量和 `env` 块
* [调试配置](https://code.claude.com/docs/en/debug-your-config.md)：设置不生效时
* [Claude 目录参考](https://code.claude.com/docs/en/claude-directory.md)：Claude Code 读取的每个文件，包括子 agent、MCP 服务器、插件和 `CLAUDE.md`
