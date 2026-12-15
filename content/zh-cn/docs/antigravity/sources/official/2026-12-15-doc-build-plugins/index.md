---
title: "构建插件"
linkTitle: "构建插件"
date: 2026-12-15
originalTitle: "Build plugins"
sourceUrl: "https://antigravity.google/docs/build-plugins/"
altUrls: ["https://antigravity.google/docs/build-plugins.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档说明如何把 skills、MCP servers、自定义 agents/subagents、rules 与 lifecycle hooks 打包成带 `plugin.json` 的版本化插件目录：清单要求 `name` 为小写 kebab-case，`suggestedPrompts` 最多 3 条，插件内可用 `${PLUGIN_ROOT}` 与 `${PLUGIN_DATA}` 路径变量。插件用 `agy plugin validate`（支持 `--strict` 与 `--json`）校验、用 `agy plugin install` 本地安装，或通过合作方表单提交到 Antigravity Marketplace。文档还规定 MCP 的 OAuth 回调地址（本地与 Remote Agents 各一个）、`hooks.json` 的 `PreToolUse`/`PostToolUse`/`Stop` 等事件及命令须以退出码 0 输出 JSON（非零退出记录错误并忽略，fail open），并说明跨客户端 Agent Plugins 规范 1.0.0 与 1.1.0 的支持版本（App `v2.29.0+` / `v2.39.0+`，CLI `v1.5.9+`）以及 `auth.json` 重定向主机白名单规则。

**保留理由**：完整给出插件清单字段、组件规范、校验级别、多工具仓库处理、OAuth 回调差异和 Agent Plugins 兼容版本，是分析 Antigravity 扩展打包与分发机制的核心规范资料。

---

构建插件

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

你可以把[技能（skills）](https://antigravity.google/docs/skills)、[模型上下文协议（Model Context Protocol，MCP）服务器](https://antigravity.google/docs/mcp)、[自定义智能体（agent）和子智能体（subagents）](https://antigravity.google/docs/subagents)、[规则（rules）](https://antigravity.google/docs/rules) 以及 [生命周期钩子（lifecycle hooks）](https://antigravity.google/docs/hooks) 打包到一个带版本号的插件（plugin）目录中。在本地用 `agy plugin validate` 校验后，你可以跨工作区分享插件、从 GitHub 仓库分发，或提交到 [Antigravity Marketplace](https://antigravity.google/docs/marketplace)。

提示

想要安装、配置或使用现有插件？请参阅 **[插件指南](https://antigravity.google/docs/plugins)** 或浏览 **[Marketplace 指南](https://antigravity.google/docs/marketplace)** 中的精选插件。

## 快速开始：创建你的第一个插件

通过三个步骤创建一个可用的、带自定义技能的 Antigravity 插件，并在本地校验：

1.  **创建插件目录和 `plugin.json` 清单**

    每个插件都需要在 `<plugin-root>/plugin.json`（或 `<plugin-root>/.antigravity-plugin/plugin.json`）处有一个 `plugin.json` 清单：

    ```bash
    mkdir -p my-first-plugin/skills/hello
    ```

    创建 `my-first-plugin/plugin.json`：

    ```json
    {
      "$schema": "https://antigravity.google/schemas/v1/plugin.json",
      "name": "my-first-plugin",
      "displayName": "My First Plugin",
      "version": "1.0.0",
      "description": "Starter plugin that greets the user in Antigravity.",
      "suggestedPrompts": [
        "Greet me and explain how this plugin is structured"
      ]
    }
    ```

2.  **添加技能（`skills/hello/SKILL.md`）**

    创建 `my-first-plugin/skills/hello/SKILL.md`：

    ```markdown
    ---
    name: hello
    description: >-
      Greet the user warmly and explain how this plugin works. Use when
      the user asks for a greeting or wants to test my-first-plugin.
    ---
    
    Greet the user by name if known, confirm that `my-first-plugin` is
    active, and briefly summarize the components an Antigravity plugin
    can bundle (skills, MCP servers, subagents, rules, and hooks).
    ```

3.  **在本地校验并安装**

    使用 `agy plugin` CLI 校验清单并在本地安装插件：

    ```bash
    # Validate plugin.json, MCP servers, and component discovery
    agy plugin validate --strict ./my-first-plugin
    
    # Install the plugin into your local Antigravity environment
    agy plugin install ./my-first-plugin
    
    # Verify the plugin is installed and enabled
    agy plugin list
    ```

安装后，打开 Antigravity 并在聊天中调用 `/hello`，或点击插件详情页 **Customizations > Installed** 下的起始提示词标签（chip）。

## 目录结构

插件是一个目录，包含必需的清单文件（`plugin.json`），以及可选的文档、视觉资源和自定义组件文件或子目录：

```text
plugins/<plugin-name>/
├── plugin.json               # Required manifest (or .antigravity-plugin/plugin.json)
├── README.md                 # Optional pre-install documentation in Marketplace UI
├── assets/                   # Optional visual assets (for example, assets/logo.svg)
│   └── logo.svg
├── scripts/                  # Optional helper scripts (executable 0755 in Marketplace bundles)
├── mcp_config.json           # Optional MCP server definitions
├── hooks.json                # Optional lifecycle hooks definition
├── skills/                   # Optional skills directory
│   └── <skill-name>/
│       ├── SKILL.md          # Required skill instructions and YAML frontmatter
│       ├── scripts/          # Optional skill-scoped helper scripts (executable 0755)
│       └── references/       # Optional reference docs loaded on demand
├── agents/                   # Optional custom agent and subagent templates
│   └── <agent-name>.md
└── rules/                    # Optional rules directory
    ├── AGENTS.md             # Optional always-on plugin rule
    └── <rule-name>.md        # Optional frontmatter-configured rule
```

*   **清单位置（`plugin.json` 或 `.antigravity-plugin/plugin.json`）**：对于独立的 Antigravity 插件，把 `plugin.json` 放在 `<plugin-root>/plugin.json`；对于同时提供 `.claude-plugin/plugin.json` 或 `.cursor-plugin/plugin.json` 的多提供商仓库，放在 `<plugin-root>/.antigravity-plugin/plugin.json`（`.antigravity-plugin/plugin.json` 优先于根目录 `plugin.json`）。将组件目录（`skills/`、`agents/`、`rules/`、`scripts/`、`mcp_config.json` 和 `hooks.json`）保留在 `<plugin-root>`。对于遵循开放 [Agent Plugins 规范](#agent-plugins-specification-100-and-110)的跨客户端插件，在 `plugin.json` 中声明 `agent-plugins.org` 的 `$schema`，在 `mcp.json` 中定义 MCP 服务器，并将 Antigravity 专用覆盖项放在 `com.google.antigravity/` 中。

*   **安装前文档（`README.md`）**：在 `<plugin-root>/README.md`（或 `.antigravity-plugin/README.md`）放置 `README.md`，以便在安装前的 Marketplace 详情视图中说明设置前提、包含的工具和示例工作流：

    ![Antigravity App 中的插件详情视图，显示作为起始提示词的 suggestedPrompts、Overview、Skills、MCP、Agents 和 Rules 标签页，以及渲染后的 README.md](images/img-01-79e982.png)

### 清单文件（`plugin.json`）

每个插件都需要一个 `plugin.json` 文件，用于将该目录标识为一个插件，并定义其元数据、展示字段和署名信息：

```json
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "acme-cloud",
  "displayName": "Acme Cloud",
  "version": "1.2.0",
  "description": "Deploy and monitor Acme Cloud services in Antigravity.",
  "logo": "assets/logo.svg",
  "suggestedPrompts": [
    "List my failing Acme Cloud deployments from the last 24 hours",
    "Create a staging environment for the current branch",
    "Audit our Acme Cloud IAM policies for overly broad permissions"
  ],
  "author": {
    "name": "Acme Corp",
    "url": "https://acme.example.com"
  },
  "homepage": "https://docs.acme.example.com/antigravity-plugin",
  "repository": "https://github.com/acme/acme-antigravity-plugin",
  "license": "Apache-2.0",
  "keywords": ["acme", "cloud", "deployments", "monitoring"]
}
```

#### 字段参考

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | String | **是**（CLI 和 Marketplace）/ 可选（本地文件夹） | 插件唯一、可供机器读取的小写 `kebab-case` 标识符（`^[a-z0-9]+(-[a-z0-9]+)*$`）。`agy plugin validate --strict`、`agy plugin install` 和 Marketplace 要求提供该字段；从本地目录加载且没有 `name` 时默认为文件夹名。为捆绑的 MCP 服务器提供命名空间（`<name>_<server>`）。 |
| `displayName` | String | **是**（Marketplace）/ 可选（本地） | 显示在 Marketplace 卡片和插件列表中、替代 `name` 的人类可读产品或品牌标题（例如 `"Acme Cloud"`）。省略 `"Plugin"` 或 `"MCP"` 等后缀，且不要以 `"Antigravity"`、`"Gemini"`、`"Claude"` 或 `"Cursor"` 开头。 |
| `description` | String | **是**（Marketplace）/ 可选（本地） | 用 1–2 句话简洁概述插件用途和能力，显示在 Marketplace 卡片和插件列表中（建议 120–160 个字符）。 |
| `version` | String | **是**（Marketplace）/ 可选（本地） | 插件版本字符串（建议使用 `MAJOR.MINOR.PATCH` 语义化版本，如 `"1.2.0"`）。每次发布都递增，以便已安装的客户端检测到更新。 |
| `logo` | String | **是**（Marketplace）/ 可选（本地） | 插件内捆绑的 1:1 方形图标的相对路径（`.svg`、`.png`、`.jpg`、`.jpeg` 或 `.webp`，`>= 128x128px`，带约 10% 透明内边距，如 `"assets/logo.svg"`）。必须同时在浅色和深色主题下清晰可辨。 |
| `suggestedPrompts` | String\[\] | 建议填写 | 最多 **3** 条可操作的起始提示词，以可点击的标签形式显示在插件详情页上。 |
| `skills` | String 或 String\[\] | 否 | 额外的技能目录，相对于 `<plugin-root>`，在默认 `skills/` 文件夹之外额外加载（例如 `["./extra-skills"]`）。使用默认 `skills/` 目录时省略。 |
| `disabled` | Boolean | 否 | 首次安装时插件是否以禁用状态启动（默认 `false`）。用户手动启用或禁用的选择优先。 |
| `author` | String 或 Object | **是**（Marketplace）/ 可选（本地） | 发布者署名，字符串或 `{ "name": "Org Name", "url": "https://example.com" }`（`url` 必须使用 `https://`）。 |
| `homepage` | String | 建议填写 | 指向插件文档或产品落地页的公开 `https://` URL。 |
| `repository` | String | 否 | 公开的 `https://` 源代码仓库 URL（例如 `"https://github.com/acme/acme-antigravity-plugin"`）。 |
| `license` | String | 建议填写 | SPDX 许可证标识符（例如 `"Apache-2.0"`、`"MIT"` 或 `"Proprietary"`）。 |
| `keywords` | String\[\] | 建议填写 | 用于 Marketplace 搜索和筛选的小写搜索关键词。 |

#### 自动校验

要在 VS Code 或 JetBrains IDE 等编辑器中启用自动补全和校验，请包含指向官方 schema URL 的 `$schema` 键：

```json
"$schema": "https://antigravity.google/schemas/v1/plugin.json"
```

你也可以在终端使用 `agy plugin validate` 校验清单及所有捆绑组件：

```bash
agy plugin validate --strict ./my-plugin
```

如果你的仓库还包含其他工具的配置文件，请参阅[多工具仓库中的警告](#warnings-in-multi-tool-repositories)了解预期警告和 CI 检查的指导。

#### 完整 JSON schema

官方 JSON schema 托管在 `https://antigravity.google/schemas/v1/plugin.json`：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://antigravity.google/schemas/v1/plugin.json",
  "title": "Antigravity plugin manifest",
  "type": "object",
  "required": ["name"],
  "additionalProperties": false,
  "properties": {
    "$schema": { "type": "string" },
    "name": {
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
    },
    "displayName": { "type": "string" },
    "description": { "type": "string" },
    "version": { "type": "string" },
    "disabled": { "type": "boolean", "default": false },
    "logo": { "type": "string" },
    "suggestedPrompts": {
      "type": "array",
      "items": { "type": "string", "pattern": "\\S" },
      "maxItems": 3
    },
    "skills": {
      "oneOf": [
        { "type": "string", "pattern": "\\S" },
        { "type": "array", "items": { "type": "string", "pattern": "\\S" } }
      ]
    },
    "author": {
      "anyOf": [
        { "type": "string" },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "name": { "type": "string" },
            "email": { "type": "string" },
            "url": { "type": "string" }
          }
        }
      ]
    },
    "homepage": { "type": "string" },
    "repository": { "type": "string" },
    "license": { "type": "string" },
    "keywords": {
      "type": "array",
      "items": { "type": "string" }
    },
    "extensions": {
      "type": "object",
      "additionalProperties": { "type": "object" }
    }
  }
}
```

### 支持的组件

插件可以相对于 `<plugin-root>` 捆绑以下组件的任意组合：

| 组件 | 默认路径 | 用途 |
| --- | --- | --- |
| **[技能](#agent-skills)** | `skills/<skill-name>/SKILL.md` | 任务特定的流程说明、脚本和参考文档，按需加载或通过 `/<skill-name>` 加载。 |
| **[MCP 服务器](#mcp-servers)** | `mcp_config.json` | 远程 HTTPS 或本地 `stdio` 的 Model Context Protocol 工具服务器，包括 OAuth 和提示用户输入的凭据变量。 |
| **[子智能体](#subagents)** | `agents/<agent-name>.md` | 专用的自定义智能体和子智能体，带各自的系统提示词、模型档位和工具允许列表。 |
| **[规则](#rules)** | `rules/AGENTS.md` 或 `rules/<rule-name>.md` | 持久的行为约束、领域护栏或按 glob 限定的编码标准。 |
| **[生命周期钩子](#lifecycle-hooks)** | `hooks.json` | 在智能体生命周期事件和工具调用时进行检查、阻止或增强的同步 shell 命令或提示词评估。 |

### 插件路径变量

已安装的插件会解压到一个只读插件目录（`~/.gemini/config/plugins/<plugin-name>`），该目录会在插件更新时被替换。为了让插件跨机器和操作系统保持自包含，请在插件的 MCP 服务器配置中引用这些变量，而不是硬编码绝对路径：

| 变量 | 解析为 |
| --- | --- |
| `${PLUGIN_ROOT}` | 只读插件根目录的绝对路径（`~/.gemini/config/plugins/<plugin-name>`）。会在 MCP 服务器定义的 `args`、`cwd` 和自定义 `env` 值中展开，并自动在每个插件 MCP 服务器环境中导出为 `PLUGIN_ROOT`。 |
| `${PLUGIN_DATA}` | 在插件工作区外为该插件创建的持久、可写数据目录的绝对路径。会在 `args`、`cwd` 和自定义 `env` 值中展开，并自动在每个插件 MCP 服务器环境中导出为 `PLUGIN_DATA`。 |
| `${VARIABLE_NAME}` | 在 `mcpServers.<server>.variables` 中声明的用户提供的凭据或配置值（在 `command`、`args`、`env`、`url`、`headers` 和 `oauth` 中展开）。 |

注意

*   **在 `SKILL.md` 内**：使用相对于技能目录的路径来引用同一技能文件夹内捆绑的辅助脚本和文档（例如 `scripts/check.mjs` 或 `references/checklist.md`）。
*   **在 `hooks.json` 内**：钩子命令会自动以 `<plugin-root>` 作为工作目录（`cwd`）执行，应使用相对路径（例如 `node ./scripts/policy.mjs`），而不是 `${PLUGIN_ROOT}`。

Antigravity 会自动为每个插件 MCP 服务器进程设置 `PLUGIN_ROOT` 和 `PLUGIN_DATA` 环境变量，并在 MCP 服务器配置的 `args`、`cwd` 和自定义 `env` 键中展开 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}`：

```json
{
  "mcpServers": {
    "my-local-mcp-server": {
      "command": "python3",
      "args": ["${PLUGIN_ROOT}/scripts/mcp_server.py"],
      "env": {
        "CACHE_DIR": "${PLUGIN_DATA}/cache"
      }
    }
  }
}
```

所有受支持的 MCP 服务器属性，请参阅 [MCP 配置结构](https://antigravity.google/docs/mcp#mcp-configuration-structure)。

* * *

## 编写插件组件

### 智能体技能

[技能（Skills）](https://antigravity.google/docs/skills) 把领域特定的说明、脚本和参考文件打包在 `skills/<skill-name>/SKILL.md`。会话启动时，上下文只加载每个技能的 `name` 和 `description`；当智能体触发该技能或用户运行 `/<skill-name>` 时，才按需加载完整的 `SKILL.md` 正文。

```text
skills/
└── deploy-service/
    ├── SKILL.md           # Required: YAML frontmatter and instructions
    ├── scripts/           # Optional: helper scripts (executable 0755)
    ├── references/        # Optional: reference docs read on demand
    └── assets/            # Optional: templates or static files
```

```markdown
---
name: deploy-service
description: >-
  Deploy and verify a service on Acme Cloud. Use when the user asks to
  deploy, roll out, or promote a service to staging or production.
---

## Instructions
1. Run `node scripts/check-credentials.mjs` from this skill directory to
   verify active Acme Cloud credentials.
2. Follow the rollout checklist in `references/rollout-checklist.md`.
```

| Frontmatter 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | **是** | 小写 `kebab-case` 标识符（`1–64` 个字符），**必须与父目录名一致**（`skills/<name>/SKILL.md`）。在聊天中暴露为 `/<name>`。 |
| `description` | **是** | 同时说明该技能**做什么**以及智能体**何时**应触发它（`1–1,024` 个字符）。 |
| `disable-model-invocation` | 否 | 为 `true` 时，阻止模型自动调用，使该技能仅在通过 `/<name>` 显式调用时运行。默认为 `false`。 |
| `license` / `compatibility` | 否 | 可选的许可证标识符或环境前提（例如所需的 CLI 工具或网络访问）。 |

### MCP 服务器

插件可以使用 `<plugin-root>/mcp_config.json` 中标准的 `mcpServers` 对象结构捆绑 [MCP 服务器](https://antigravity.google/docs/mcp)定义。运行时，每个服务器键 `<server-key>` 都以插件名作为命名空间：`<plugin-name>_<server-key>`。

*   **远程 HTTPS（`url` / `serverUrl`）与本地 `stdio`（`command` + `args`）**：优先使用远程 HTTPS MCP 端点或跨平台的 Node.js 脚本（`"command": "node"`），让你的插件能在 macOS、Linux 和 Windows 上工作。
*   **提示用户输入的凭据（`variables`）与 OAuth（`oauth`）**：在服务器条目内（`mcpServers.<server>.variables`）声明 `variables`，以便在启用插件前通过设置对话框提示用户输入 API 密钥；或者配置 `oauth` 进行基于浏览器的登录。
*   **Remote Agents 兼容性**：[Remote Agents](https://antigravity.google/docs/remote-agents) 在隔离的无头环境中运行，无法在 CLI 或 `stdio` 进程中完成交互式本地浏览器登录。要支持 Remote Agents，请提供带 OAuth 或提示用户输入的请求头 `variables` 的托管 HTTPS MCP 服务器，或确保插件使用的任何 CLI 工具接受通过环境变量传入凭据，而不是要求交互式本地浏览器登录。

```json
{
  "mcpServers": {
    "cloud-oauth": {
      "url": "https://mcp.acme.example.com/v1/mcp",
      "oauth": {
        "clientId": "antigravity-marketplace-client"
      }
    },
    "cloud-token": {
      "url": "https://api.acme.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ACME_API_TOKEN}"
      },
      "variables": [
        {
          "name": "ACME_API_TOKEN",
          "title": "Acme Cloud API Token",
          "description": "Personal access token with read:services and deploy scopes.",
          "link": "https://console.acme.example.com/settings/tokens"
        }
      ]
    },
    "local-helper": {
      "command": "node",
      "args": [
        "${PLUGIN_ROOT}/scripts/mcp-server.mjs",
        "--data-dir",
        "${PLUGIN_DATA}"
      ]
    }
  }
}
```

| 变量字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | String | **是** | 变量标识符（例如 `"ACME_API_TOKEN"`），在 `command`、`args`、`env`、`url` 或 `headers` 中插值为 `${ACME_API_TOKEN}`。 |
| `title` | String | 否 | 凭据设置提示中显示的人类可读标签（默认为 `name`）。 |
| `description` | String | 否 | 说明应提供什么值以及所需 token 权限范围的帮助文本。 |
| `link` | String | 否 | 用户点击创建或查找凭据时打开的 URL。 |

注意

当插件声明 MCP `variables` 时，通过 `agy plugin install` 安装后插件会保持禁用状态（`It is disabled until its MCP servers are configured: open /plugin and turn it on to fill them in.`），并且 `agy plugin enable <name>` 会提示你通过 CLI 中的 `/plugin` 或 Antigravity App 中的 **Customizations** 面板交互式配置这些变量。只声明 `oauth`（没有 `variables`）的插件会以启用状态安装，并在 MCP 服务器连接时提示进行浏览器登录。

#### 面向本地界面和 Remote Agents 的 OAuth

托管 HTTPS MCP 插件可以在本地界面（Antigravity App、Antigravity CLI 和 Antigravity IDE）以及 [Remote Agents](https://antigravity.google/docs/remote-agents) 上对用户进行认证。如何配置 OAuth 提供商取决于它是否支持 [RFC 7591 动态客户端注册（Dynamic Client Registration，DCR）](https://datatracker.ietf.org/doc/html/rfc7591)：

*   **开放式动态客户端注册（RFC 7591）**：如果你的授权服务器暴露 `registration_endpoint` 并接受任意 `https://` 重定向 URI，则无需手动加入允许列表或预注册客户端。Antigravity 会动态注册自己的 OAuth 客户端（本地界面上为 `Google Antigravity`，Remote Agents 上为 `Google Antigravity Remote`），并自动发送匹配的重定向 URI。

*   **带重定向 URI 允许列表的动态客户端注册**：如果你的授权服务器在注册时限制 `redirect_uris`，请将**两个**回调 URI 都加入允许列表（添加 Remote Agents 条目时保留本地条目）：

    ```text
    # Antigravity App, Antigravity CLI, and Antigravity IDE
    https://antigravity.google/oauth-callback
    
    # Antigravity Remote Agents (antigravity.google.com)
    https://antigravity.google.com/oauth/callback
    ```

*   **不使用动态客户端注册（预注册 OAuth 客户端）**：在你的 OAuth 客户端上注册上面两个重定向 URI：

    *   **公共 PKCE 客户端（无客户端密钥）**：直接在插件的 `mcp_config.json` 中声明 `oauth.clientId`（如上面的 `cloud-oauth` 示例所示）。
    *   **机密客户端（需要客户端密钥）**：不要在已发布插件的 `mcp_config.json` 中提交明文 `clientSecret`。请通过 [Antigravity Marketplace 合作伙伴接入表单](https://forms.gle/2EX5RFYPoJe1UgxR9) 或你的 Google 合作伙伴联系人，共享预注册的 OAuth 客户端凭据供 Remote Agents 使用。

注意

[客户端 ID 元数据文档（Client ID Metadata Documents，CIMD）](https://antigravity.google/docs/mcp#client-id-metadata-document-cimd)在本地界面（Antigravity App、Antigravity CLI 和 Antigravity IDE 2.6.0 或更高版本）上受支持，但 Remote Agents 不使用。完整的 OAuth 发现、PKCE、CIMD 和 DCR 细节，请参阅 [MCP 指南中的 OAuth](https://antigravity.google/docs/mcp#oauth)。

捆绑的 MCP 服务器会显示在插件详情页的 **MCP** 标签页中：

![Antigravity App 中 Dart and Flutter 插件详情视图的 MCP 标签页，列出捆绑的 dart-mcp-server](images/img-02-84dc4e.png)

要为插件的 MCP 工具附加交互式 HTML 视图（内联卡片、侧边面板看板、整页侧栏视图或自定义文件查看器），请参阅 **[MCP Apps 指南](https://antigravity.google/docs/mcp-apps)**。

### 子智能体

在 `agents/<agent-name>.md`（或 `agents/<agent-name>/agent.md`）下以 Markdown 文件定义专用的[自定义智能体和子智能体](https://antigravity.google/docs/subagents)。捆绑的智能体可以作为后台**子智能体**由主智能体委派任务（`subagent: true`），和/或由用户直接选为**主会话智能体**（`mainAgent: true`）：

```markdown
---
name: security-reviewer
description: >-
  Reviews code changes and infrastructure configs for security
  vulnerabilities. Delegate to this agent before deploying.
model: pro
mainAgent: true
subagent: true
commandExecutionPolicy: sandbox
tools:
  - read_file
  - search_web
  - send_message
inheritMcp: true
---

You are a read-only security specialist. Audit the requested files for
hardcoded secrets, injection risks, and overly permissive IAM roles.
Return a prioritized findings table with file paths and line numbers.
```

| Frontmatter 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `name` | _（必填）_ | 唯一的智能体标识符（`kebab-case`）。 |
| `description` | _（必填）_ | 说明父智能体何时以及为何应把工作委派给该智能体（或在 UI/CLI 中选中该智能体时它做什么）。 |
| `mainAgent` | `true` | 为 `true` 时，用户可以在 App 中、通过 CLI 中的 `/agents`，或在终端中通过 `agy --agent <name>` 将该智能体选为主会话智能体。 |
| `subagent` | `true` | 为 `true` 时，主智能体可以通过 `invoke_subagent` 在后台启动该智能体。 |
| `model` | `"inherit"` | 作为子智能体被调用时的模型档位（`"inherit"`、`"flash_lite"`、`"flash"` 或 `"pro"`）。 |
| `tools` | 所有工具 | 内置工具的允许列表（`send_message` 始终包含）。省略文件编辑和 shell 工具可创建只读审查智能体。 |
| `commandExecutionPolicy` | `"sandbox"` | shell 命令的自动执行策略（`"off"`、`"auto"`、`"eager"` 或 `"sandbox"`）。 |
| `skills` | `[]` | 该智能体加载的技能路径可选列表（例如 `skills/deploy-service`）。 |
| `inheritMcp` / `inheritCustomizations` | `true` | 控制该智能体是否继承工作区 MCP 服务器（`inheritMcp`）以及技能、规则和钩子（`inheritCustomizations`）。 |

提示

插件安装后，你可以在终端用 `agy agents` 列出其捆绑的智能体，并使用 `agy --agent <agent-name>` 直接以某个捆绑智能体启动会话。

捆绑的自定义智能体和子智能体会显示在插件详情页的 **Agents** 标签页中：

![Antigravity App 中 Dart and Flutter 插件详情视图的 Agents 标签页，列出捆绑的 flutter\_a11y\_agent 自定义智能体](images/img-03-0c32be.png)

### 规则

[规则（Rules）](https://antigravity.google/docs/rules) 在 `<plugin-root>/rules/` 中定义持久的编码标准或领域护栏：

*   **`rules/AGENTS.md`（或 `rules/GEMINI.md`）**：插件启用时自动作为**始终开启**的规则加载（无需 YAML frontmatter）。
*   **具名规则文件（`rules/<rule-name>.md`）**：包含带 `trigger` 模式（`always_on`、`model_decision`、`glob` 或 `manual`）的 YAML frontmatter。对于 `glob` 触发器，`globs` 必须是**逗号分隔的字符串**：

```markdown
---
trigger: glob
globs: "**/*.tf, **/*.tfvars, infra/**/*.yaml"
description: Terraform and infrastructure naming conventions
---

- All Terraform resources must include `environment` and `owner` tags.
- Never use `0.0.0.0/0` in ingress security group rules without an
  explicit waiver comment.
```

| `trigger` 值 | 必填字段 | 行为 |
| --- | --- | --- |
| `always_on` | _（无）_ | 插件启用期间注入到每个对话会话中。 |
| `model_decision` | `description` | 当智能体判断该规则的 `description` 与当前任务匹配时动态加载。 |
| `glob` | `globs`（String） | 当上下文中出现匹配逗号分隔 glob 模式的文件时自动激活。 |
| `manual` | _（无）_ | 仅在用户通过 `@<rule-name>` 显式引用时激活。 |

捆绑的规则会显示在插件详情页的 **Rules** 标签页中：

![Antigravity App 中 Dart and Flutter 插件详情视图的 Rules 标签页，列出捆绑的 flutter-hot-reload.md 规则](images/img-04-b6ff44.png)

### 生命周期钩子

在 `<plugin-root>/hooks.json` 中定义同步的[生命周期钩子](https://antigravity.google/docs/hooks)。`hooks.json` 中每个顶层键是一个具名钩子组，映射到生命周期事件数组（`PreToolUse` 和 `PostToolUse` 将处理程序包装在 `{ "matcher": "...", "hooks": [...] }` 中，而 `SessionStart`、`PreInvocation`、`PostInvocation` 和 `Stop` 接受扁平的处理程序对象数组）。

命令钩子运行时的工作目录（`cwd`）设为 `<plugin-root>`，从 `stdin` 接收 JSON 格式的事件上下文，必须以退出码 **`0`** 退出并向 `stdout` 写入 JSON 响应对象（例如 `PreToolUse` 中的 `{"decision": "deny", "reason": "..."}` 或 `Stop` 中的 `{"decision": "continue", "reason": "..."}`）。任何非零退出码都会记录为钩子执行错误并被忽略（fail open，失败时放行）：

```json
{
  "policy-guard": {
    "enabled": true,
    "PreToolUse": [
      {
        "matcher": "run_command|edit_file",
        "hooks": [
          {
            "type": "command",
            "command": "node ./scripts/policy.mjs",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": "node ./scripts/verify.mjs",
        "timeout": 15
      }
    ]
  }
}
```

| 事件 | 触发时机 | `"matcher"` 目标 | 常见 `stdout` JSON 响应（退出码 `0`） |
| --- | --- | --- | --- |
| `SessionStart` | 初始化新对话时 | _（无——扁平处理程序数组）_ | 返回 `{"injectSteps": [{"userMessage": "..."}]}` 以注入启动上下文。 |
| `PreInvocation` | 模型处理用户轮次之前 | _（无——扁平处理程序数组）_ | 返回 `{"injectSteps": [...]}` 以在模型生成前附加动态上下文。 |
| `PostInvocation` | 模型完成其响应轮次之后 | _（无——扁平处理程序数组）_ | 返回 `{"injectSteps": [...], "terminationBehavior": "force_continue"}` 以进行轮次后检查。 |
| `PreToolUse` | 工具执行之前 | 工具名正则（`"run_command"`、`"edit_file|write_file"`、`"call_mcp_tool|mcp_.*"`） | 返回 `{"decision": "deny", "reason": "..."}` 阻止，返回 `"ask"` / `"force_ask"` 提示，或返回 `"overwrite": {...}` 重写参数。 |
| `PostToolUse` | 工具完成之后 | 工具名正则 | 接收工具调用及任何错误。在 Antigravity App `v2.38.0` 及更高版本和 Antigravity CLI `v1.5.22` 及更高版本中，还会接收工具输出（`result`）。返回 `{}`，或返回 `{"overwriteResult": "..."}`（App `v2.38.0+`、CLI `v1.5.21+`）以替换智能体看到的输出。 |
| `Stop` | 智能体循环结束之前 | _（无——扁平处理程序数组）_ | 返回 `{"decision": "continue", "reason": "..."}` 阻止完成并让智能体继续运行直到检查通过，或返回 `{}` 允许停止。 |

* * *

## Agent Plugins 规范（1.0.0 和 1.1.0）

除了原生 Antigravity 插件格式外，Antigravity 还支持遵循开放 [Agent Plugins 规范](https://agent-plugins.org/specification)（`agent-plugins.org`）的可移植插件。当你希望把单个插件包分发到多个兼容的 AI 编程工具，同时把 Antigravity 专用设置隔离在 `com.google.antigravity` 命名空间中时，请使用此格式。

*   **Agent Plugins 1.0.0**：在 Antigravity App `v2.29.0` 及更高版本和 Antigravity CLI `v1.5.9` 及更高版本中受支持。
*   **Agent Plugins 1.1.0**（新增可移植的 `hooks.json`，包括 `UserPromptSubmit`）：在 Antigravity App `v2.39.0` 及更高版本中受支持。

### 规范 `$schema` URL

Antigravity 根据 `plugin.json` 中的 `$schema` URL 识别 Agent Plugins 包。插件中的任何 `mcp.json` 或 `hooks.json` 都必须声明匹配的发布版本。声明不受支持的 `agent-plugins.org` schema 版本的插件会被拒绝，不会加载。

| 文件 | Agent Plugins 1.0.0 `$schema` | Agent Plugins 1.1.0 `$schema` |
| --- | --- | --- |
| `plugin.json` | `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json` | `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json` |
| `mcp.json` | `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json` | `https://agent-plugins.org/schemas/1.1.0/mcp.schema.json` |
| `hooks.json` | _（1.0.0 不支持）_ | `https://agent-plugins.org/schemas/1.1.0/hooks.schema.json` |

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/plugin.schema.json",
  "name": "acme-portable",
  "version": "1.0.0",
  "description": "Cross-client Acme Cloud plugin.",
  "extensions": {
    "com.google.antigravity": {}
  }
}
```

当插件声明 Agent Plugins 的 `$schema` 时，技能仅从 `skills/<skill-name>/SKILL.md` 加载（原生 `plugin.json` 的 `skills` 路径列表会被忽略）。

### 可移植 MCP 服务器（`mcp.json`）与 Antigravity 覆盖层

Agent Plugins 包在 `<plugin-root>/mcp.json` 的 `mcpServers` 下声明 MCP 服务器。每个服务器都必须指定 `type`：

| 传输方式（`type`） | 受支持的 `mcp.json` 字段 |
| --- | --- |
| `"stdio"` | `type`、`command`、`args`、`env`、`cwd` |
| `"streamable-http"` | `type`、`url`、`headers` |

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/mcp.schema.json",
  "mcpServers": {
    "acme-api": {
      "type": "streamable-http",
      "url": "https://mcp.acme.example.com/v1/mcp"
    },
    "acme-local": {
      "type": "stdio",
      "command": "node",
      "args": ["${PLUGIN_ROOT}/scripts/mcp-server.mjs"]
    }
  }
}
```

要配置 `mcp.json` 无法表达的 Antigravity 专用 MCP 字段，请在 `<plugin-root>/com.google.antigravity/mcp_config.json` 添加一个覆盖文件，并使用与 `mcp.json` 相同的服务器名称。Antigravity 会把这些覆盖字段合并到匹配的 `mcp.json` 服务器上：

| 覆盖字段 | 用途 |
| --- | --- |
| `authProviderType` | 为服务器选择内置的认证提供商类型。 |
| `oauth` | 配置 OAuth 客户端元数据（例如 `clientId`）。 |
| `tools`、`enabledTools`、`disabledTools` | 控制向智能体暴露服务器的哪些工具。 |
| `timeoutSeconds` | 设置每次调用的请求超时（秒）。 |
| `disabled` | 为 `true` 时默认禁用该服务器。 |

传输字段（`command`、`args`、`url` 和 `headers`）仍以 `mcp.json` 为准。在 `com.google.antigravity/mcp_config.json` 中列出但未在 `mcp.json` 中声明的服务器会被忽略。

### 可移植钩子（`hooks.json`，1.1.0）

在 Agent Plugins 1.1.0 中，`<plugin-root>/hooks.json` 使用可移植 schema（`https://agent-plugins.org/schemas/1.1.0/hooks.schema.json`），顶层为一个 `hooks` 对象，将事件名映射到处理程序数组。每个处理程序指定一个 `command`（`PATH` 上的裸可执行文件名，或在 `<plugin-root>` 内解析的 `./` 路径）和一个可选的 `args` 数组。Antigravity 在 `args` 中展开 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}`，在环境中导出 `PLUGIN_ROOT` 和 `PLUGIN_DATA`，将工作目录设为 `<plugin-root>`，并应用 `30` 秒超时。

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json",
  "hooks": {
    "UserPromptSubmit": [
      {
        "command": "node",
        "args": ["${PLUGIN_ROOT}/scripts/check-prompt.mjs"]
      }
    ],
    "PreToolUse": [
      {
        "command": "./scripts/guard-tool.sh"
      }
    ]
  }
}
```

可移植钩子使用 `snake_case` JSON 协议（通过 `stdin` 和 `stdout`），且对工具事件适用于所有工具（没有 `matcher` 字段）。无意见时返回空输出，或返回单个 JSON 对象。执行错误、非零退出码、超时或无效 JSON 均按 fail open 处理（记录并忽略）。

| 事件 | 关键 `stdin` 字段 | 受支持的 `stdout` JSON（退出码 `0`） | 行为 |
| --- | --- | --- | --- |
| `SessionStart` | `hook_event_name`、`session_id`、`cwd` | `{"additional_context": "..."}` | 在第一次模型调用前注入上下文。不会为子智能体或工作流 worker 运行。 |
| `UserPromptSubmit` | `hook_event_name`、`session_id`、`cwd`、`prompt` | `{"additional_context": "..."}` 或 `{"decision": "deny", "reason": "..."}` | 在用户消息到达智能体之前运行。被拒绝的提示词永远不会排队或添加到对话中。 |
| `PreToolUse` | `hook_event_name`、`session_id`、`cwd`、`tool_use_id`、`tool_name`、`tool_input` | `{"decision": "allow"}` 或 `{"decision": "deny", "reason": "..."}` | `"allow"` 交给其余钩子和权限检查；任何 `"deny"` 会阻止工具调用，并把所有拒绝原因返回给智能体。 |
| `PostToolUse` | `hook_event_name`、`session_id`、`cwd`、`tool_use_id`、`tool_name`、`tool_input`、`tool_result` | `{"additional_context": "..."}` | 将上下文追加到向智能体显示的工具结果中（如果工具失败或返回空文本则跳过）。 |
| `Stop` | `hook_event_name`、`session_id`、`cwd`、`continuation_active` | `{"decision": "continue", "reason": "..."}` | 使用返回的每个原因让智能体继续运行。仅对顶层对话的正常完成运行。 |

### 校验可移植插件包

`agy plugin validate` 会检测 `plugin.json` 中的 1.0.0 和 1.1.0 `$schema`，并按匹配的规范规则校验插件，包括：

*   按声明的规范版本检查 `mcp.json`，并校验 `com.google.antigravity/mcp_config.json` 中的覆盖字段。
*   校验 1.1.0 可移植 `hooks.json` 文件，包括 `UserPromptSubmit` 处理程序、命令包含规则、无效参数，以及本地 `./` 钩子脚本路径在插件中不存在时的警告。

* * *

## 插件 `auth.json` 重定向允许列表

在 `<plugin-root>/auth.json` 中为沙箱插件 CLI 声明凭据提供商的插件，可以在提供商条目上设置 `additionalAllowedUnauthenticatedHTTPHosts`，用于当 API 将下载或资源请求重定向到无法列入 `domains` 的动态主机（例如按租户的存储或 CDN 子域名）时：

```json
{
  "providers": {
    "acme-storage": {
      "type": "oauth2",
      "domains": ["api.acme.example.com"],
      "clis": ["acme"],
      "additionalAllowedUnauthenticatedHTTPHosts": [
        "*.sharepoint.com",
        "downloads.acme-cdn.example.net"
      ]
    }
  }
}
```

| 规则 | 行为 |
| --- | --- |
| **支持的主机格式** | 裸 ASCII 主机名（不含协议、端口、路径、空白或用户信息），或以单个 `*.` 开头的子域名通配符，且 `*.` 后至少有两个域名标签（例如 `"*.sharepoint.com"`）。 |
| **公共后缀限制** | 通配符不能跨越公共后缀（例如 `"*.co.uk"` 会被拒绝）；请改为指定该后缀下的注册域名。 |
| **不转发凭据** | 凭据永远不会注入或转发到 `additionalAllowedUnauthenticatedHTTPHosts` 中的主机。只有 `domains` 中的主机接收注入的凭据。 |
| **沙箱范围** | 仅在该提供商所服务的插件 CLI 的沙箱内放宽网络访问。主智能体沙箱不变，受其他插件 CLI 限制的主机仍被拒绝。 |

* * *

## 校验和发布插件

### 在本地校验和测试（`agy plugin validate`）

在分发插件或提交到 Marketplace 之前，先校验插件目录并在本地测试安装。`agy plugin validate` 使用与 Antigravity 相同的加载器读取插件，并按严重程度对发现的问题分组：

*   **Error**：加载器跳过该文件或插件，或者组件无法启动或应用。始终以非零退出码退出。
*   **Warning**：插件会加载，但某个文件或字段被忽略、回退到默认值，或阻止 Marketplace 发布（例如非 kebab-case 的 `name`、缺少 `version` 或无效的 `logo` 路径）。默认以 `0` 退出；传入 `--strict` 可让警告也导致失败。
*   **Note**：关于插件如何加载的信息性细节（例如 MCP `variables` 使插件在配置前保持禁用，或缺少 `logo` 时显示通用图标）。绝不会导致校验失败。

```bash
# Validate plugin.json, MCP servers, hooks, and component discovery
agy plugin validate ./my-plugin

# Fail on warnings as well as errors (recommended for standalone plugins)
agy plugin validate --strict ./my-plugin

# Print the validation report as machine-readable JSON
agy plugin validate --json ./my-plugin

# Install the local plugin folder into your profile
agy plugin install ./my-plugin

# Inspect discovered components in JSON format
agy plugin list --json
```

### 多工具仓库中的警告

#### 为什么会出现这些警告

当插件目录中的某个文件被 Antigravity 加载器忽略或遮蔽时，`agy plugin validate` 会发出警告。在单工具仓库中，这有助于发现意外配置错误（例如把 MCP 配置命名为 `.mcp.json` 而不是 `mcp_config.json`，或把插件规则放在 `AGENTS.md` 而不是 `rules/AGENTS.md`）。

在同时支持其他 AI 编程工具或贡献者文档的多工具仓库中，Antigravity 忽略面向其他工具的文件是预期行为：

| 文件 | 在 Antigravity 中的行为 |
| --- | --- |
| `.mcp.json` 和 `mcp.json` | Antigravity 忽略 `.mcp.json`，并在打包 Marketplace 包时将其排除。原生插件忽略 `mcp.json`（它们从 `mcp_config.json` 加载）；当 `plugin.json` 声明 [Agent Plugins 规范](#agent-plugins-specification-100-and-110)的 `$schema` 时，会加载 `mcp.json`。 |
| `plugin.json`（仓库根目录） | 存在 `.antigravity-plugin/plugin.json` 时会被安全遮蔽。`.antigravity-plugin/plugin.json` 在运行时优先，并在构建 Marketplace 包时提升为根目录的 `plugin.json`。 |
| `AGENTS.md`（仓库根目录） | 在仓库根目录被安全忽略，因为 Antigravity 仅从 `rules/` 加载插件规则（例如 `rules/AGENTS.md`）。这可以避免贡献者文档作为活动规则被注入最终用户会话。 |

其他工具专用的文件，如果 Antigravity 不会从原生插件加载（例如根目录的 `GEMINI.md`、`hooks/hooks.json` 或 `commands/`），也会发出类似警告，并且在其 Antigravity 等价物（`rules/`、`hooks.json` 和 `skills/`）已配置在插件根目录时可以保留在仓库中。

#### CI 建议

`agy plugin install` 和 Antigravity Marketplace 打包流水线都不会因被遮蔽或其他工具文件的 `--strict` 警告而阻塞。对于多工具仓库中的 CI 检查，请使用以下选项之一：

*   **运行不带 `--strict` 的 `agy plugin validate`**：任何校验错误都会失败（非零退出），同时允许多工具相关警告：

    ```bash
    agy plugin validate ./my-plugin
    ```

*   **用 `--json` 过滤已知的多工具文件**：对所有其他警告保持严格检查（例如非 kebab-case 的 `name`、缺少 `version` 或无效的 `logo` 路径），同时忽略对已知多工具文件的警告（`.mcp.json`、`mcp.json`、`AGENTS.md`，以及当 `.antigravity-plugin/plugin.json` 生效时被遮蔽的根目录 `plugin.json`）：

    ```bash
    # Exit non-zero on any error, or any warning outside known multi-tool files
    agy plugin validate --json ./my-plugin | jq -e '
      .manifest as $manifest |
      [.findings[] | select(
        .severity == "error" or (
          .severity == "warning" and
          (.file != ".mcp.json" and .file != "mcp.json" and .file != "AGENTS.md") and
          (.file != "plugin.json" or $manifest == "plugin.json")
        )
      )] | length == 0
    '
    ```

### 发布前检查清单与常见陷阱

在分享或提交插件之前，验证以下要求：

| 检查项 | 要求与修复 |
| --- | --- |
| **CLI 校验** | `agy plugin validate ./my-plugin` 以 `0` 个错误退出。独立插件传入 `--strict`，或在[多工具仓库](#warnings-in-multi-tool-repositories)中过滤预期的其他工具警告。 |
| **插件命名与品牌** | `name` 为小写 `kebab-case`（`^[a-z0-9]+(-[a-z0-9]+)*$`），且 `name` / `displayName` 表示你的产品或服务，不以 `"Antigravity"`、`"Gemini"`、`"Claude"` 或 `"Cursor"` 开头。 |
| **技能文件夹名** | 每个 `SKILL.md` 的 frontmatter `name` 与其父目录名匹配（`skills/<name>/SKILL.md`）。 |
| **规则 `globs` 格式** | `rules/<rule>.md` 中的 `globs` 是逗号分隔的字符串（`"**/*.tf, **/*.yaml"`），不是 YAML 数组。 |
| **MCP `variables` 作用域** | `variables` 在 `mcp_config.json` 的 `mcpServers.<server>.variables` 中声明（不在 `mcp_config.json` 根部），且 `PLUGIN_ROOT` / `PLUGIN_DATA` 不在 `"env"` 中重复。 |
| **钩子结构与路径** | `<plugin-root>/hooks.json` 把事件数组包装在具名钩子对象中，使用相对脚本路径（`./scripts/...`）而不是 `${PLUGIN_ROOT}`，并对 `Stop`、`SessionStart`、`PreInvocation` 和 `PostInvocation` 使用扁平处理程序数组。 |
| **捆绑的本地 logo 与可执行文件** | `plugin.json` 中的 `logo` 指向插件内捆绑的 1:1 方形文件（例如 `"assets/logo.svg"`），辅助可执行文件放在 `scripts/` 下，以便在 Marketplace 包中保留 `0755` 权限。 |
| **OAuth 重定向 URI 与客户端** | 使用 OAuth 的托管 HTTPS MCP 插件要么支持开放的 [RFC 7591 动态客户端注册](https://datatracker.ietf.org/doc/html/rfc7591)（接受任意 `https://` 重定向 URI），要么同时将 `https://antigravity.google/oauth-callback`（本地）和 `https://antigravity.google.com/oauth/callback`（Remote Agents）加入允许列表，要么提供预注册的 OAuth 客户端（绝不要在 `mcp_config.json` 中提交明文 `clientSecret`）。 |

### 发布到 Antigravity Marketplace

当你的插件通过 `agy plugin validate`（零错误，且 Antigravity 文件上没有未解决的警告）并包含完整的 `plugin.json`（`name`、`displayName`、`description`、`version`、`logo`、`suggestedPrompts` 和 `author`）、`README.md` 及捆绑的 logo 资源后，请通过 [Antigravity Marketplace 合作伙伴接入表单](https://forms.gle/2EX5RFYPoJe1UgxR9)提交。

### 分享插件的深度链接

插件在 Antigravity Marketplace 发布后，你可以在文档、发布说明或 GitHub `README.md` 中嵌入 `antigravity://` 深度链接，让已登录的用户直接跳转到 Antigravity App 中插件的详情页：

| 目标 | 深度链接 URL |
| --- | --- |
| **合作伙伴插件详情页** | `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/<plugin-name>` |
| **合作伙伴插件（短链接）** | `antigravity://plugin/<plugin-name>?marketplace=antigravity-plugins-partners` |
| **Google 插件详情页** | `antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/<plugin-name>` |
| **Google 插件（短链接）** | `antigravity://plugin/<plugin-name>` |
| **Marketplace 技能详情页** | `antigravity://customizations/marketplaces/<marketplace>/skills/<skill-name>` |
| **Marketplace 浏览标签页** | `antigravity://customizations/marketplaces` |

将 `<plugin-name>` 替换为已发布 `plugin.json` 清单中的 `name` 字段。如果链接指向未知的目录条目，Antigravity App 会安全地回退到 **Customizations > Marketplace** 浏览标签页。面向新用户时，请搭配指向 [下载 Antigravity](https://antigravity.google/download) 的链接；面向终端用户时，搭配相应的 CLI 安装命令：

```html
<!-- HTML link for partner documentation -->
<a href="antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/my-plugin">
  Open in Antigravity
</a>
```

```bash
# Install a published partner plugin from the Antigravity CLI
agy plugin install my-plugin@antigravity-plugins-partners

# Install a published Google plugin from the Antigravity CLI
agy plugin install my-plugin
```

你也可以使用 `https://antigravity.google/docs/marketplace/?plugin=<plugin-name>#browse-marketplace-plugins`，链接到[Marketplace 目录](https://antigravity.google/docs/marketplace/?plugin=stripe#browse-marketplace-plugins)中插件的网页卡片。

* * *

## 后续步骤

*   **[插件](https://antigravity.google/docs/plugins)**：了解如何在 Antigravity App、Antigravity CLI 和 Antigravity IDE 中安装、配置和使用插件。
*   **[Marketplace](https://antigravity.google/docs/marketplace)**：浏览并安装 Antigravity Marketplace 中的精选 Google 和合作伙伴插件。
*   **[技能](https://antigravity.google/docs/skills)**、**[MCP](https://antigravity.google/docs/mcp)**、**[MCP Apps](https://antigravity.google/docs/mcp-apps)**、**[自定义子智能体](https://antigravity.google/docs/subagents)**、**[规则](https://antigravity.google/docs/rules)** 和 **[生命周期钩子](https://antigravity.google/docs/hooks)**：深入了解各个自定义组件。
