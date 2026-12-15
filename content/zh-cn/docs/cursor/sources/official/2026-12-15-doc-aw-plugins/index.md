---
title: "插件（Plugins）"
linkTitle: "插件 Plugins"
date: 2026-12-15
originalTitle: "Plugins"
sourceUrl: "https://docs.grok.com/build/agents-window/plugins"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Plugins 把 rules、skills、agents、commands、MCP servers 和 hooks 打包为可分发的 bundle，同时支持 Agent Plugins 开放标准（根目录 `plugin.json`，仅 skills 和 MCP servers）和 Grok Build Plugins（`.cursor-plugin/plugin.json`，新增 rules、agents、commands、hooks 与 variables）。官方市场插件以 Git 仓库分发、全部开源且每个版本经人工审核；团队市场在 Teams 和 Enterprise 计划可用，Teams 最多 1 个（Default 市场不计入）、Enterprise 无限，提供 Default Off、Default On、Required 三种安装模式，可按 Organization Groups 限制访问、在 Dashboard 配置变量，并允许成员把 `~/.cursor/skills/` 的个人 skill 发布到 Default 市场（管理员可关闭 Allow Members to Publish）。GitHub 导入可开 Enable Auto Refresh，最多每 10 分钟重建一次索引，运行中的 Cloud Agent 保留启动时的插件版本；本地插件放在 `~/.cursor/plugins/local` 测试，Enterprise 默认关闭 Allow local plugin imports 且该设置同时控制 Import from Disk。

**保留理由**：涵盖两种插件格式的组件差异、团队市场套餐上限与安装模式、变量和刷新机制、skill 发布流程，以及本地插件的加载范围与符号链接限制。

---

插件

> [!NOTE]
> 在另一个界面中
>
> 本页介绍 Agents Window。关于终端界面（Terminal UI），见[终端界面中的技能、插件与市场（Skills, plugins, and marketplaces in the Terminal UI）](https://docs.grok.com/build/features/skills-plugins-marketplaces)。

插件（Plugins）把规则（rules）、技能（skills）、智能体（agents）、命令（commands）、MCP 服务器（MCP servers）和钩子（hooks）打包成可分发的包（bundle）。

Grok Build 除自有的插件格式外，还支持 [Agent Plugins](https://agent-plugins.org) 开放标准。你可以在 [Customize](https://docs.grok.com/build/agents-window/customize-cursor) 页面安装和管理它们，或在 [Grok Build Marketplace](https://cursor.com/marketplace) 浏览官方插件。社区插件和 MCP 服务器可浏览[社区运营的目录](https://cursor.directory)。你也可以[构建自己的插件](#creating-plugins)与其他开发者分享。

\[图：Customize 页面市场中的插件：Atlassian 和 Hex 带各自的画布（canvas），Linear 已安装，Figma、GitHub 和 Notion 各自显示 Install\]

## 插件包含什么

插件可以捆绑以下组件的任意组合：

| 组件 | 可用格式 | 说明 |
|:----------|:-------------|:------------|
| **规则（Rules）** | Grok Build Plugins | 持久的 AI 指导和编码标准（`.mdc` 文件） |
| **技能（Skills）** | 两种格式 | 用于复杂任务的专用智能体能力 |
| **智能体（Agents）** | Grok Build Plugins | 自定义智能体配置和提示词 |
| **命令（Commands）** | Grok Build Plugins | 智能体可执行的命令文件 |
| **MCP 服务器（MCP Servers）** | 两种格式 | 模型上下文协议（Model Context Protocol）集成 |
| **钩子（Hooks）** | Grok Build Plugins | 由事件触发的自动化脚本 |

## Agent Plugins 标准

插件把可复用的组件打包在一起供智能体使用。[Agent Plugins](https://agent-plugins.org) 是用于打包可移植技能和 MCP 服务器的开放标准，就像 [Agent Skills](https://docs.grok.com/build/agents-window/skills) 为单个技能定义标准一样。Grok Build 同时支持 Agent Plugins 和 Grok Build Plugins。

* **Agent Plugins**：符合规范的插件，在插件根目录有 `plugin.json` 清单，打包技能和 MCP 服务器
* **Grok Build Plugins**：带 `.cursor-plugin/plugin.json` 清单的插件，额外支持规则、智能体、命令、钩子以及[变量（variables）](https://docs.grok.com/build/agents-window/reference/plugins#variables)

遵循 Agent Plugins 规范的插件可以在 Grok Build 中加载。Grok Build 不会展开标准在 `mcp.json` 中的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 变量；插件根目录请使用 `${CURSOR_PLUGIN_ROOT}`。请参阅参考文档中的 [MCP 服务器](https://docs.grok.com/build/agents-window/reference/plugins#mcp-servers)。Grok Build Plugins 与标准并行发展，因此 Grok Build 专用组件和市场功能将继续按现有方式工作。

更多信息请参阅 [agent-plugins.org](https://agent-plugins.org) 或阅读 [GitHub 上的规范](https://github.com/agentplugins/agent-plugins-spec)。

## Grok Build 插件画布

插件现在自带预构建的**画布（canvases）**：你的团队可以打开和复用的共享设置模板。

* **Hex Canvas**：构建数据可视化。Grok Build 团队使用 Hex Canvas 探索和分享分析。
* **Atlassian Canvas**：实时查看来自 Jira 和 Confluence 的事项、项目和文档。

在 Customize 中从已安装的插件打开画布，可以获得引导式起点，而无需从零开始配置一切。

## 市场

[Grok Build Marketplace](https://cursor.com/marketplace) 是发现和安装官方 Grok Build Plugins 的地方。插件以 Git 仓库形式分发，并通过 Grok Build 团队提交。

每个插件在上架前都经过[人工审核](https://docs.grok.com/build/agents-window/help/security-and-privacy/marketplace-security)。逛逛 [Grok Build Marketplace](https://cursor.com/marketplace) 中的官方插件，或在 **Customize** 中按关键词搜索。社区插件和 MCP 服务器可浏览[社区运营的目录](https://cursor.directory)。

## 团队市场

\[图：在 Plugins & MCPs 中从 GitHub 导入的团队市场：其中每个插件都设为对团队 Required 或 Available，且 Marketplace 访问权限对所有成员开放\]

团队市场在 Teams 和 Enterprise 计划上可用。它们可以通过同一个市场分发 Agent Plugins 和 Grok Build Plugins。

* Teams 计划：最多 1 个团队市场
* Enterprise 计划：不限数量的团队市场

在 Teams 计划上，[Default 市场](#default-team-marketplace)不计入已导入市场的上限，因此团队还可以导入 1 个团队市场。

[联系销售](https://cursor.com/contact-sales?source=docs-plugins) 获取无限团队市场和 Enterprise 管理员控制功能。

打开 **Dashboard -> Plugins & MCPs** 管理团队市场。

> [!NOTE]
>
> 在 Enterprise 计划上，只有管理员可以从 **Dashboard -> Plugins & MCPs** 添加团队市场。

### 默认团队市场

**Default** 团队市场在 Grok Build 中连接共享插件和 MCP 服务器。管理员可以添加已可供 Cloud Agents 使用的 Team MCP 服务器，然后让同一批服务器可供队友在 Agents Window、IDE 和 Grok Build TUI 中安装和配置。

Default 市场无法重命名或删除。如果旧版 Default 市场有不同名称，它仍保留 Default 角色。

把 Team MCP 服务器添加到 Default 市场并不会为每个开发者安装或启用它。管理员仍控制市场访问权限和插件安装模式。每个开发者可能还需要向 MCP 提供商进行认证。

### 迁移现有团队 MCP

管理员可以把独立的 Team MCP 服务器关联到 Default 市场：

1. 打开 **Dashboard -> Plugins & MCPs**。
2. 在 **Team servers** 下找到该服务器。
3. 打开其 **Add to** 选择器并选择 **Team marketplace**。
4. 在同一页面审查 Default 市场、其访问权限和插件安装模式。

Grok Build 会在需要时创建 Default 市场，并把现有 MCP 服务器关联到它。这些服务器继续可供 Cloud Agents 使用，同时队友获得在本地安装和配置它们的选项。

> [!WARNING]
>
> 从市场移除已关联的 MCP 插件或删除市场，可能会删除该 Team MCP 服务器。这会使它对本地用户和 Cloud Agents 都不可用。继续前请查看确认消息。

### 市场访问权限

团队市场默认对团队内所有人可用。在 **Marketplace Settings -> Marketplace Access** 下，管理员可以把市场限制为选定的[组织组（Organization Groups）](https://docs.grok.com/build/agents-window/enterprise/organization-groups)。只有属于选定组的市场团队成员能获得访问权限。团队管理员保留访问权限。

### SCIM 如何工作？

组织组可以通过 [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim) 从你的身份提供商同步成员。在身份提供商中管理成员，Grok Build 会把这些更新同步到组织组。

使用团队级 SCIM 目录组的现有市场保留该配置。Grok Build 不会自动迁移这些分配关系。没有组织组的组织继续使用 SCIM 目录组。

### 插件安装模式

设置市场访问权限后，选择每个插件如何分发给该受众：

* **Default Off**：开发者可以找到插件并选择是否安装。
* **Default On**：默认安装插件，但开发者可以选择退出。
* **Required**：插件始终安装且无法卸载。

### 从市场页面添加插件

团队管理员可以从 [Grok Build Marketplace](https://cursor.com/marketplace) 的插件页面把插件添加到团队市场：

1. 打开插件页面并点击 **Add to Grok Build**。
2. 选择 **Add to Team**。
3. 在 **Available Marketplaces** 下选择要添加到的团队市场。
4. 在 **Access Settings** 下把 **Plugin Installation** 设为 **Default Off**、**Default On** 或 **Required**。
5. 点击 **Add Plugin**。

仅当你的团队至少有一个团队市场时才会显示 **Add to Team**。不是团队管理员的成员只能为自己添加插件。

### 配置插件变量

有些插件需要团队提供值，成员才能使用，例如 MCP 服务器 URL 或 OAuth 客户端 ID 和密钥。团队管理员一次设置即可：

1. 打开 [Dashboard -> Plugins & MCPs](https://grok.com/dashboard/plugins)，在团队市场中打开该插件。
2. 点击 **…** 并选择 **Configure variables**。
3. 输入值并点击 **Save**。

这些值会应用于从该市场安装插件的所有人。成员仍用自己的账户登录。

### 允许成员发布

在 **Default** 市场上，管理员控制成员能否发布个人技能：

1. 打开 [Dashboard -> Plugins & MCPs](https://grok.com/dashboard/plugins)。
2. 打开 **Default** 团队市场，然后进入 **Marketplace Settings**。
3. 打开或关闭 **Allow Members to Publish**。

该设置默认开启。关闭时，只有团队管理员可以发布新技能。成员已经发布的技能保持可用，这些作者仍可更新或取消发布它们。

请参阅[向团队发布技能](#publish-a-skill-to-your-team)。

### 由 Grok Build 提供市场服务

在从 GitHub 导入的团队市场上，管理员可以在 **Marketplace Settings** 下打开 **Serve from a synced copy**。Grok Build 会保留该仓库的同步副本并从它提供插件，因此团队成员无需访问源仓库的 GitHub 即可使用市场。访问权限由[市场访问权限](#marketplace-access)控制。

首次同步进行期间，该设置显示 **Syncing** 并保持锁定。如果仓库同步无法完成，访问仍继续由 GitHub 提供。

此设置适用于从 GitHub 导入的市场。从 GitLab、Bitbucket 或 Azure DevOps 导入的市场继续从源仓库提供服务。

## 添加团队市场

使用此流程把仓库导入为团队市场。**Import from a repository** 接受 GitHub、GitLab、Bitbucket 和 Azure DevOps URL。如果 Grok Build 要求，请连接该提供商。

1. 前往 **Dashboard -> Plugins & MCPs**。
2. 在 **Team marketplaces** 中点击 **New marketplace**。
3. 在 **Add marketplace** 对话框中，选择 **Create here** 从零开始，或选择 **Import from a repository** 并粘贴仓库 URL。
4. 打开 **Manage marketplace**，然后使用 **Add plugins from a repository** 添加并审查插件。
5. 在同一对话框中设置 **Marketplace access**，可选打开 **Enable auto refresh**，然后保存。

可试用的示例仓库：

* [fieldsphere/cursor-team-marketplace-template](https://github.com/fieldsphere/cursor-team-marketplace-template)

## 保持插件更新

首次导入仓库时会为插件建立索引。你可以通过两种方式刷新它们：

* **自动**：在 GitHub 导入上，打开 **Enable Auto Refresh**，在向市场跟踪的分支推送更改时更新插件。这需要在仓库上安装 [Cursor GitHub App](https://docs.grok.com/build/agents-window/integrations/github)。Grok Build 最多每 10 分钟重新索引一次市场，并把快速连续的推送合并到最新提交。
* **手动**：点击 **Refresh** 从仓库更新。

运行中的 Cloud Agent（包括 [Project](https://docs.grok.com/build/agents-window/agent/projects) 中的每个智能体）会保持其启动时的插件版本。启动新智能体以获取更新。

> [!NOTE]
>
> 对于通过 "Import from a repository" 创建的市场，自动刷新会在每次推送时重新读取完整清单，因此自动发现仓库中新增的插件。
>
> 对于插件是逐个添加的市场，Auto Refresh 只更新现有插件。请重新导入仓库 URL 以发现新添加的插件。

## 开发者在哪里找到团队市场

开发者可以在 Customize 中找到团队市场。

* 在侧边栏打开 **Customize**
* 查找来自团队市场的插件。
* 直接从此面板安装 Default Off 插件。
* Default On 插件会自动安装，但开发者可以选择退出。
* Required 插件会自动安装且无法卸载。
* 安装和配置市场中的 MCP 服务器，以便在 Agents Window、编辑器和旧版 CLI（`cursor-agent`）中使用。

## 向团队发布技能

在 Teams 和 Enterprise 计划上，成员可以把 `~/.cursor/skills/` 中的个人技能发布到团队的 **Default** 市场。

1. 打开 **Customize** 并前往 **Skills**。
2. 打开你想分享的个人技能。
3. 选择 **Publish** 并确认。

Grok Build 会把技能打包成插件，在为你团队托管的仓库中保存副本，并把它添加到 Default 市场。之后该技能从那个插件加载，而不是从你的本地文件夹加载。

发布之后：

* **安装是自愿的。** 队友在团队市场中找到该技能并自行安装。发布不会为其他人安装它。作者会自动获得它。
* **作者保持控制权。** 发布会把技能从 `~/.cursor/skills/` 移到你机器上的插件安装文件夹。要更新它，从 **Customize -> Skills** 打开该技能，在那里编辑，然后从技能菜单选择 **Sync changes**，或在打开的 `SKILL.md` 的 **Published** 菜单选择 **Sync**。**Unpublish** 会把技能返回到你的机器。
* **一个技能一个插件。** 插件以该技能命名。发布不会捆绑被发布技能所引用的其他技能。

访问权限遵循你现有的[市场访问权限](#marketplace-access)设置。管理员可以通过 [Allow Members to Publish](#allow-members-to-publish) 关闭成员发布。

如果不分享并使用自己的 Cloud Agents 运行个人技能，请改为[同步它们](https://docs.grok.com/build/agents-window/skills#use-personal-skills-with-cloud-agents)。

## 安装插件

从市场安装 Agent Plugins 和 Grok Build Plugins。Grok Build 根据插件清单检测格式，因此两种格式的安装流程相同：

1. 在侧边栏打开 **Customize**。
2. 找到你想使用的插件。
3. 选择 **Install** 并选择项目或用户作用域。

Agent Plugin 的根目录有 `plugin.json` 清单。Grok Build Plugin 有 `.cursor-plugin/plugin.json` 清单。团队市场可以使用上述相同的访问权限和安装模式分发任一格式。

你也可以在 `~/.cursor/plugins/local` 中开发任一格式。有关文件夹布局以及 Grok Build 何时加载它，请参阅[在本地测试插件](#test-plugins-locally)。

### MCP Apps 深度链接

使用安装链接分享 MCP 服务器配置：

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=$NAME&config=$BASE64_ENCODED_CONFIG
```

有关生成这些链接的细节，请参阅 [MCP 安装链接](https://docs.grok.com/build/agents-window/mcp/install-links)。

## 管理已安装的插件

在侧边栏打开 **Customize**，在同一页面管理已安装的 Agent Plugins、Grok Build Plugins、MCP 服务器、规则和技能。按用户、工作区或团队作用域筛选，查看已安装的内容。

### MCP 服务器

从 Customize 开启或关闭个人和团队分发的 MCP 服务器：

1. 在侧边栏打开 **Customize**
2. 找到你想更改的 MCP 服务器
3. 使用开关启用或禁用它

禁用的服务器不会加载，也不会出现在聊天中。

### 规则和技能

从 Customize 管理规则和技能。在 **Always**、**Agent Decides** 和 **Manual** 模式之间切换单条规则。技能显示在 **Agent Decides** 部分，可在聊天中用 `/skill-name` 手动调用。

## 使用 workspaceOpen 钩子

`workspaceOpen` 钩子可以返回在工作区打开时加载的插件路径，这适用于插件集合取决于工作区本身的情况。

[钩子参考](https://docs.grok.com/build/agents-window/hooks#workspaceopen) —— 从 workspaceOpen 钩子脚本注册插件路径

## 创建插件

插件是一个包含清单及其组件的目录。当你想要打包可移植的技能和 MCP 服务器时，选择 Agent Plugins。当你还需要 Grok Build 专用组件（如规则、智能体、命令、钩子或变量）时，选择 Grok Build Plugins。

**Agent Plugin**

```text
my-plugin/
├── plugin.json
├── skills/
│   └── code-reviewer/
│       └── SKILL.md
└── mcp.json
```

Agent Plugins 需要根目录 `plugin.json`，其中包含标准的 schema 标识符：

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "my-plugin",
  "description": "Portable code review tools",
  "version": "1.0.0",
  "author": { "name": "Your Name" }
}
```

**Grok Build Plugin**

```text
my-plugin/
├── .cursor-plugin/
│   └── plugin.json
├── rules/
│   └── coding-standards.mdc
├── skills/
│   └── code-reviewer/
│       └── SKILL.md
└── mcp.json
```

Grok Build Plugin 清单只要求一个 `name`。组件从默认目录发现，也可以在清单中指定自定义路径。

```json
{
  "name": "my-plugin",
  "description": "Custom development tools",
  "version": "1.0.0",
  "author": { "name": "Your Name" }
}
```

从 [Grok Build Plugin 模板仓库](https://github.com/cursor/plugin-template)开始，或阅读 [Agent Plugins 编写指南](https://agent-plugins.org/plugin-authors)来创建 Agent Plugin。

### 在本地测试插件

发布之前，把任一格式的插件放入 `~/.cursor/plugins/local`：

1. 为你的插件创建一个文件夹：
   `~/.cursor/plugins/local/my-plugin`
2. 把你的插件文件复制到该文件夹。为 Agent Plugin 包含根目录 `plugin.json`，或为 Grok Build Plugin 包含 `.cursor-plugin/plugin.json`。
3. 重启 Grok Build，或运行 **Developer: Reload Window**。
4. 打开 **Customize**，确认能看到预期的插件组件，例如规则、技能或 MCP 服务器。

重新加载后，如果允许本地插件导入，Grok Build 会发现此文件夹中的插件。

> [!NOTE]
>
> 在 Enterprise 上，管理员通过 **Dashboard -> Settings -> Marketplace and plugins** 下的 **Allow local plugin imports** 控制此功能。
> 此设置在 Enterprise 上默认关闭，它也控制 **Customize** 中的 **Import from Disk**。第一方插件允许列表位于同一个 Enterprise 专用区域。

在编辑器和旧版 CLI（`cursor-agent`）中，如果同时安装了同名市场插件，Grok Build 会同时加载两者。两个副本不会互相替换，因此测试时请删除或重命名其中一个。

`~/.cursor/plugins/local` 中的插件可在编辑器、旧版 CLI（`cursor-agent`）以及[自托管 worker](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#home-folder-config) 上加载（在允许本地插件导入的地方）。在 worker 上，本地插件优先于同名的已安装插件，且只运行其命令（stdio）MCP 服务器。托管的 Cloud Agents 只加载为你的账户和团队安装的插件。Grok Build 终端界面（`grok`）改为从 `.grok/plugins/` 和 `~/.grok/plugins/` 加载本地插件（见[技能、插件与市场](https://docs.grok.com/build/features/skills-plugins-marketplaces)）。

`~/.cursor/plugins/local` 中的符号链接仅当目标解析到该文件夹内的目录时才会加载。Grok Build 会跳过指向磁盘上其他位置插件仓库的符号链接。

插件准备好后，请在[市场的发布页面](https://cursor.com/marketplace/publish)提交审核。Grok Build Plugins 可以使用 `.cursor-plugin/marketplace.json` 支持多插件仓库。

完整的清单 schema、组件格式和提交检查清单，请参阅[插件参考](https://docs.grok.com/build/agents-window/reference/plugins)。

## 常见问题

**市场上的插件会进行安全审查吗？**

会。每个插件在上架前都经过人工审核。所有插件都必须开源，Grok Build 会在发布前审核每次更新。有关审查、更新审核以及如何报告问题的细节，请参阅 [Marketplace 安全](https://docs.grok.com/build/agents-window/help/security-and-privacy/marketplace-security)。

**如何创建插件？**

对于可移植的 Agent Plugin，添加根目录 `plugin.json` 清单并打包技能或 MCP 服务器。对于 Grok Build Plugin，添加 `.cursor-plugin/plugin.json` 清单以及你需要的任何 Grok Build 组件。两种格式的示例请参阅[插件参考](https://docs.grok.com/build/agents-window/reference/plugins)。

**Grok Build Plugins 与 Agent Plugins 标准是什么关系？**

[Agent Plugins](https://agent-plugins.org) 是用于把技能和 MCP 服务器打包成可移植插件的开放、供应商中立规范。Grok Build 支持该标准，因此符合规范的插件可在 Grok Build 中加载。Grok Build 不会展开标准在 `mcp.json` 中的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 变量；插件根目录请使用 `${CURSOR_PLUGIN_ROOT}`。Grok Build Plugins 并行开发，并增加规则、智能体、命令、钩子和变量等 Grok Build 专用组件。

**如何把个人技能发布到团队？**

打开 **Customize -> Skills**，打开 `~/.cursor/skills/` 中的个人技能，然后选择 **Publish**。Grok Build 会把它添加到团队的 Default 市场。请参阅[向团队发布技能](#publish-a-skill-to-your-team)。

**发布技能会为所有人安装它吗？**

不会。队友自行选择是否从市场安装。作者会自动获得它。管理员之后可以把插件改为 Default On 或 Required。

## 相关

* [插件帮助](https://docs.grok.com/build/agents-window/help/customization/plugins)
* [技能](https://docs.grok.com/build/agents-window/skills)
