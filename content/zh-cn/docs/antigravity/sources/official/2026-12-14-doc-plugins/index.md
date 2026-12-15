---
title: "插件（Plugins）"
linkTitle: "插件（Plugins）"
date: 2026-12-14
originalTitle: "Plugins"
sourceUrl: "https://antigravity.google/docs/plugins/"
altUrls: ["https://antigravity.google/docs/plugins.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：插件把技能、MCP 服务器、自定义智能体与子智能体、规则和生命周期钩子打包成带版本的单一条目，可从 Marketplace、GitHub 仓库或本地目录安装。插件可在 Antigravity App、CLI 与 IDE 中管理，清单为 `plugin.json` 或 `.antigravity-plugin/plugin.json`，本地目录放在 `.agents/plugins/` 或 `~/.gemini/config/plugins/`。CLI 提供 `agy plugin install`、`import`、`list`、`enable`、`disable`、`uninstall` 与 `validate` 子命令，并可从 `~/.gemini/extensions/` 或 `~/.claude/plugins/` 导入扩展。App 与 CLI 的已安装插件会自动同步，远程会话只支持支持的 Marketplace 插件，本地 stdio 或需浏览器登录的插件不会迁移过去。

**保留理由**：列出插件打包的五类组件及其启用后的行为、CLI 完整子命令（含导入 Gemini CLI/Claude Code 与校验选项）以及跨表面同步和远程会话限制。

---

插件（Plugins）

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

插件将可复用的[技能（skills）](https://antigravity.google/docs/skills)、[Model Context Protocol (MCP) 服务器](https://antigravity.google/docs/mcp)、[自定义智能体与子智能体](https://antigravity.google/docs/subagents)、[规则](https://antigravity.google/docs/rules)和[生命周期钩子](https://antigravity.google/docs/hooks)打包为一个带版本的单元。你可以从 [Antigravity Marketplace](https://antigravity.google/docs/marketplace) 安装精选插件，从 GitHub 仓库或本地目录安装插件，或[构建并发布你自己的插件](https://antigravity.google/docs/build-plugins)。

远程智能体

远程智能体提供受支持的 Marketplace 插件——包括 **GitHub**、**Google Workspace** 应用和合作伙伴集成（见 [Marketplace](https://antigravity.google/docs/marketplace)）。新添加的插件在新对话中生效。仅本地插件（例如本地 stdio 服务器或需要浏览器交互登录的插件）不会迁移到远程会话。[了解更多](https://antigravity.google/docs/remote-agents#plugins)。

| 目标 | 指南 |
| --- | --- |
| **浏览 Marketplace 目录** | **[Marketplace](https://antigravity.google/docs/marketplace)** — 在 App 和 CLI 中发现、安装和配置 Google 及合作伙伴插件。 |
| **使用并管理已安装的插件** | **本页** — 了解[插件打包什么](#what-a-plugin-bundles)、[如何使用已安装的插件](#using-installed-plugins)，以及[如何按平台管理插件](#managing-plugins-by-surface)。 |
| **构建、校验并发布插件** | **[构建插件（Build plugins）](https://antigravity.google/docs/build-plugins)** — 跟随三步快速入门、`plugin.json` 清单 schema、组件编写指南、`agy plugin validate` 以及 Marketplace 提交。 |

## 插件打包什么

单个插件可以打包五种自定义组件的任意组合：

| 组件 | 如何扩展 Antigravity |
| --- | --- |
| **[技能（Skills）](https://antigravity.google/docs/skills)** | 特定于任务的工作流、辅助脚本和参考文档，按需加载或通过 `/<skill-name>` 显式调用。 |
| **[MCP 服务器](https://antigravity.google/docs/mcp)** | 远程 HTTPS 或本地 `stdio` Model Context Protocol 工具服务器（`<plugin-name>_<server-name>`），包括 OAuth 登录和由用户提示的 API 密钥变量。 |
| **[自定义智能体与子智能体](https://antigravity.google/docs/subagents)** | 具有专用系统提示词、模型层级和工具允许列表的专业化智能体，可作为后台子智能体或你的主会话智能体运行。 |
| **[规则](https://antigravity.google/docs/rules)** | 持久的编码约定、架构约束或按文件通配范围生效的指令。 |
| **[生命周期钩子](https://antigravity.google/docs/hooks)** | 同步 shell 命令或提示词评估，用于检查、阻止或增强智能体生命周期事件和工具调用。 |

## 使用已安装的插件

插件安装并启用后，其打包的组件会自动在你的工作区会话中可用：

### 起始提示词和技能

*   **起始提示词芯片（Starter prompt chips）**：在 Antigravity App（**Customizations > Marketplace** 或 **Customizations > Installed**）中，打开某个插件的详情页，点击页面顶部的任意**建议提示词芯片（suggested prompt chip）**即可立即开始一个引导任务：
    
    ![Antigravity App 中 Dart and Flutter 插件的详情视图，带有 Add 按钮、起始提示词、Overview、Skills、MCP、Agents 和 Rules 选项卡，以及插件的 README](images/img-01-79e982.png)
    
*   **自动加载技能**：用自然语言描述你的任务。在会话启动时，Antigravity 只加载每个已启用插件技能的 `name` 和 `description`，并在你的提示词匹配时按需读取完整的 `SKILL.md` 指令。
    
*   **斜杠命令调用**：在聊天中输入 `/<skill-name>`（例如 `/dart-add-unit-test` 或 `/hello`）以显式触发插件技能。
    

### MCP 工具和凭据设置

*   **调用 MCP 工具**：让智能体查询或操作所连接的服务（例如 Firebase、Dart and Flutter、Stripe、Datadog、Figma 或 Jira）。打包的 MCP 工具命名空间为 `<plugin-name>_<server-name>`。
*   **API 密钥和配置变量**：如果插件声明了必需的配置变量（例如 API 令牌或项目 URL），通过 CLI 安装插件后它会保持禁用，直到完成配置。在 **Customizations > Installed** 中打开插件开关（或在 CLI 的 `/plugin` **Installed** 选项卡中按空格键）会打开设置对话框，提示输入每个变量。
*   **OAuth 登录**：如果插件使用 OAuth 2.0 且没有必需的配置变量，它会以启用状态安装，并在其 MCP 服务器连接时在浏览器中提示你完成登录。

### 自定义智能体和子智能体

*   **自动后台委托**：当 `subagent: true`（默认值）时，主智能体会自动将专业化任务——例如安全审查、无障碍审计或框架迁移——在后台委托给插件打包的子智能体。
*   **直接运行插件智能体**：当 `mainAgent: true`（默认值）时，你可以选择插件的自定义智能体作为你的主会话智能体：
    *   **Antigravity App**：在对话视图的智能体选择器中，或在 **Customizations > Installed > Custom Agents** 下选择该智能体。
    *   **Antigravity CLI（交互式）**：运行 `/agents` 查看和切换智能体。
    *   **Antigravity CLI（shell）**：列出所有可用智能体（包括插件智能体），并用特定智能体启动会话：
        
        ```bash
        # List built-in, workspace, and plugin agents
        agy agents
        
        # Start an interactive or headless session with a plugin agent
        agy --agent <agent-name>
        ```
        

### 规则和生命周期钩子

*   **规则**：只要插件启用，始终生效的插件规则以及由通配或模型触发的规则会自动应用。
*   **生命周期钩子**：插件启用期间，打包的 `PreToolUse`、`PostToolUse`、`SessionStart` 和 `Stop` 钩子会在后台自动运行。

* * *

## 按平台管理插件

按照以下说明在你偏好的平台上安装、配置、启用、禁用或卸载插件：

### Antigravity App

#### 在应用中浏览和管理插件

[在 Antigravity 中打开 Marketplace](antigravity://customizations/marketplaces "在 Antigravity App 中打开 Customizations > Marketplace")[浏览所有插件](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)

1.  打开 **Customizations** 选项卡，它位于左侧边栏的 **Automations** 下方。
    
2.  使用顶部的分段切换按钮在 **Marketplace**（所有可用插件）和 **Installed**（你已安装的插件、技能、规则和自定义智能体）之间切换：
    
    ![Antigravity App 中 Customizations 页面的 Installed 选项卡，显示五个已安装插件，其中两个标记为 Sign in required，位于 Skills & Rules 列表上方](images/img-02-1629b9.png)
    
3.  在 **Marketplace** 选项卡中，点击插件卡片上的 **+** 进行安装，或点击卡片查看其起始提示词、**Overview**、**Skills**、**MCP**、**Agents** 和 **Rules** 选项卡，然后再点击 **Add**。
    
4.  在 **Installed** 选项卡中，点击任意插件旁的 **⋮** 菜单（或打开插件卡片）即可启用、禁用或卸载它。
    

有关带截图的完整分步演练，请参阅 [Marketplace 指南](https://antigravity.google/docs/marketplace)。

注意

**跨平台同步**：在 Antigravity App 中安装的插件会自动更新，并显示在 Antigravity CLI 的 **Installed** 选项卡中。

#### 手动安装插件

你也可以将自定义或本地插件的目录放在以下任一位置来安装它们：

*   **工作区级别**：将插件文件夹放在工作区根目录的 `.agents/plugins/` 中。该插件仅在该项目中工作时激活。
*   **全局级别**：将插件文件夹放在 `~/.gemini/config/plugins/` 中。该插件在你的工作站上的所有工作区中激活。

### Antigravity CLI

#### 交互式插件管理器（`/plugin`）

在交互式 TUI 会话中，运行 `/plugin`（或其别名 `/plugins`）打开**插件管理器（Plugins Manager）**，你可以在 **Discover** 选项卡中浏览 Marketplace、从本地目录安装插件，或在 **Installed** 选项卡中启用、禁用和卸载插件。

你也可以直接在提示符中使用内联子命令（`install`、`uninstall`、`enable`、`disable` 和 `list`）管理和安装插件。对于 Marketplace 安装，Google 插件指定 `antigravity-plugins-official`，合作伙伴插件指定 `antigravity-plugins-partners`：

```text
/plugin install <plugin-name>@antigravity-plugins-official
/plugin install <plugin-name>@antigravity-plugins-partners
/plugin install <local-path>
/plugin enable <plugin-name>
/plugin disable <plugin-name>
/plugin uninstall <plugin-name>
/plugin list
```

关于 **Discover** 和 **Installed** 选项卡的完整交互式演练、键盘快捷键以及内联 Marketplace 命令，请参阅 [Marketplace 指南](https://antigravity.google/docs/marketplace?tab=cli)。

注意

**跨平台同步**：在 Antigravity App 中安装的插件会自动更新，并显示在 CLI 的 **Installed** 选项卡中。

#### CLI shell 子命令（`agy plugin`）

在交互式 TUI 会话之外，Antigravity CLI 提供 `agy plugin` 子命令管线，让你从 shell 安装、检查、校验和管理插件：

*   **安装插件**：从官方 Google Marketplace（`antigravity-plugins-official`）、合作伙伴 Marketplace（`antigravity-plugins-partners`）、GitHub 仓库 URL 或本地目录安装（Marketplace 安装需要活跃的 `agy` 登录会话）：
    
    ```bash
    # Install a Google plugin (bare name defaults to antigravity-plugins-official)
    agy plugin install <plugin-name>
    agy plugin install <plugin-name>@antigravity-plugins-official
    
    # Install a partner plugin
    agy plugin install <plugin-name>@antigravity-plugins-partners
    
    # Install from a GitHub repository link
    agy plugin install https://github.com/<owner>/<repo>
    
    # Install from a local plugin directory
    agy plugin install </path/to/local/plugin>
    ```
    
*   **从 Gemini CLI 或 Claude Code 导入扩展**：从 `~/.gemini/extensions/` 或 `~/.claude/plugins/` 迁移现有扩展（或传入特定目录路径）。有关包括 MCP 服务器、技能、子智能体和指令文件的完整演练，请参阅[从 Claude Code 迁移](https://antigravity.google/docs/migration/claude-code)和[从 Gemini CLI 迁移](https://antigravity.google/docs/cli/gcli-migration)：
    
    ```bash
    agy plugin import
    agy plugin import gemini
    agy plugin import claude
    ```
    
*   **列出已安装的插件**：查看所有已安装插件、其启用或禁用状态、版本、来源和组件数量。传入 `--json` 可将列表输出为 JSON 数组，其中包含完整的组件名称（`skills`、`agents`、`rules`、`mcpServers` 和 `hooks`）及安装路径：
    
    ```bash
    # Human-readable summary of installed plugins
    agy plugin list
    
    # Machine-readable JSON output with component names and paths
    agy plugin list --json
    ```
    
    运行 `agy plugin list` 会输出已安装插件和组件数量的摘要：
    
    ```text
    Installed plugins:
    - firebase (enabled, 1.0.3)
        Source:     antigravity-plugins-official
        Components: 13 skills, 1 agent
    - flutter (enabled, 1.0.6)
        Source:     antigravity-plugins-official
        Components: 25 skills, 1 agent, 2 rules, 1 MCP server
    - gcalendar (enabled, 0.0.7)
        Source:     antigravity-plugins-official
        Components: 1 skill
    ```
    
    运行 `agy plugin list --json` 会以 JSON 格式输出完整详情：
    
    ```json
    [
      {
        "name": "firebase",
        "enabled": true,
        "version": "1.0.3",
        "source": "antigravity-plugins-official",
        "path": "/home/user/.gemini/config/plugins/firebase",
        "skills": [
          "firebase-ai-logic",
          "firebase-app-hosting",
          "firebase-auth-basics",
          "firebase-basics"
        ],
        "agents": [
          "firebase"
        ]
      },
      {
        "name": "gcalendar",
        "enabled": true,
        "version": "0.0.7",
        "source": "antigravity-plugins-official",
        "path": "/home/user/.gemini/config/plugins/gcalendar",
        "skills": [
          "gcalendar"
        ]
      }
    ]
    ```
    
*   **启用或禁用插件**：切换插件的开关而不删除其文件：
    
    ```bash
    agy plugin disable <plugin_name>
    agy plugin enable <plugin_name>
    ```
    
*   **卸载插件**：删除插件文件并清理配置注册表：
    
    ```bash
    agy plugin uninstall <plugin_name>
    ```
    
*   **校验插件目录**：校验 `plugin.json`、组件 frontmatter、MCP 服务器和钩子配置以及 logo 路径（`--strict` 将警告视为错误；`--json` 输出供 CI 使用的机器可读发现结果）：
    
    ```bash
    agy plugin validate ./my-plugin
    agy plugin validate --strict ./my-plugin
    agy plugin validate --json ./my-plugin
    ```
    
    如果你的仓库包含供其他工具使用、会被 Antigravity 忽略或遮蔽的文件（例如 `.mcp.json`、`mcp.json`、根目录的 `plugin.json` 或根目录的 `AGENTS.md`），请参阅[多工具仓库中的警告](https://antigravity.google/docs/build-plugins#warnings-in-multi-tool-repositories)。

#### CLI 文件系统位置

安装后，CLI 将插件资源暂存在你的全局配置目录中：

```text
~/.gemini/config/plugins/<plugin_name>/
```

### Antigravity IDE

#### 独立 IDE 插件安装

在独立的 Antigravity IDE 中，插件可以从本地或全局加载：

*   **工作区级别**：将插件文件夹保存到项目根目录的 `.agents/plugins/` 中。
*   **全局级别**：将插件文件夹保存到 `~/.gemini/config/plugins/` 中，使其在所有 IDE 窗口中激活。
*   **编辑器设置**：从智能体侧边面板访问 **Customizations** 下拉菜单，以查看活跃的插件组件并检查已加载的技能。

* * *

## 构建并发布你自己的插件

插件是一个自包含的目录，由 `plugin.json` 清单（或 `.antigravity-plugin/plugin.json`）以及可选的技能、MCP 服务器配置、自定义智能体、规则和生命周期钩子定义：

```json
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "my-first-plugin",
  "displayName": "My First Plugin",
  "version": "1.0.0",
  "description": "Starter plugin that bundles custom skills and MCP tools.",
  "logo": "assets/logo.svg",
  "suggestedPrompts": [
    "Run a readiness check on the current project"
  ]
}
```

准备好为你的团队创建自定义插件，或向 Antigravity Marketplace 发布合作伙伴集成了吗？继续参阅 **[构建插件（Build plugins）](https://antigravity.google/docs/build-plugins)** 获取：

*   **[快速入门：创建你的第一个插件](https://antigravity.google/docs/build-plugins#quickstart-create-your-first-plugin)**
*   **[`plugin.json` 清单参考和完整 JSON schema](https://antigravity.google/docs/build-plugins#manifest-file-pluginjson)**
*   **[Agent Plugins 1.0.0 和 1.1.0 规范（`agent-plugins.org`）](https://antigravity.google/docs/build-plugins#agent-plugins-specification-100-and-110)** — 可移植清单、`mcp.json`、`com.google.antigravity` 覆盖层，以及 1.1.0 可移植 `hooks.json`（包括 `UserPromptSubmit`）
*   **[编写技能、MCP 服务器、自定义智能体、规则和钩子](https://antigravity.google/docs/build-plugins#authoring-plugin-components)**
*   **[插件 `auth.json` 重定向允许列表（`additionalAllowedUnauthenticatedHTTPHosts`）](https://antigravity.google/docs/build-plugins#plugin-authjson-redirect-allowlist)**
*   **[使用 MCP Apps 为 MCP 工具添加交互式 HTML 视图](https://antigravity.google/docs/mcp-apps)**
*   **[本地校验（`agy plugin validate`）并提交到 Marketplace](https://antigravity.google/docs/build-plugins#validating-and-publishing-plugins)**
