---
title: "插件参考（Plugins reference）"
linkTitle: "插件参考"
date: 2026-12-15
originalTitle: "Plugins reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/plugins"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：参考文档定义两种插件格式：Agent Plugins 在根目录使用 `plugin.json`（skills、MCP servers），Grok Build Plugins 使用 `.cursor-plugin/plugin.json`（skills、MCP servers、rules、agents、commands、hooks、variables）。Grok Build Plugin manifest 仅 `name` 必填，`version`、`author`、`logo`、各组件路径和 `variables`（JSON Schema，仅接受 `type`、`title`、`description`、`default`、`enum`、`const`、`properties`、`required`、`items` 及长度/数值约束等固定关键字，密钥值在 dashboard 配置）等字段可选；未显式指定路径时按 `skills/`、`rules/`、`agents/`、`commands/`、`hooks/hooks.json`、`mcp.json` 和根 `SKILL.md` 自动发现，显式字段会替代对应目录发现。`mcp.json` 中展开 `${CURSOR_PLUGIN_ROOT}` 与 `${CLAUDE_PLUGIN_ROOT}`，但不展开标准的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}`；插件 MCP server 在审批提示中显示为 `plugin-<plugin>-<server>`。多插件仓库用根目录 `.cursor-plugin/marketplace.json`（整文件不超过 10 MB），提交清单要求 manifest 路径为相对路径且不含 `..`。

**保留理由**：提供 manifest 字段、组件默认发现路径、变量 Schema 限制、hook 事件列表和多插件 marketplace 解析与提交清单等实现细节。

---

插件参考（Plugins reference）

> [!NOTE]
> 另一个界面（On the other surface）
>
> 本页介绍 Agents Window。关于 Terminal UI，参见 [`config.toml` 的 `[plugins]` 部分](https://docs.grok.com/build/settings/reference#skills-plugins-and-compat)。

构建、组织和提交 Grok Build 插件的参考文档。插件将 rules、skills、agents、commands、MCP servers 和 hooks 打包为可在 Grok Build 编辑器中使用的可分发包。

如果你从零开始，请使用[插件模板仓库](https://github.com/cursor/plugin-template)。

## 支持的插件格式

Grok Build 加载两种格式的插件，由它们的清单位置区分：

| 格式 | 清单位置 | 组件 |
|:-------|:------------------|:-----------|
| [Agent Plugins](https://agent-plugins.org)（开放标准） | 插件根目录的 `plugin.json` | Skills、MCP servers |
| Grok Build Plugins | `.cursor-plugin/plugin.json` | Skills、MCP servers、rules、agents、commands、hooks、variables |

符合 [Agent Plugins 规范](https://github.com/agentplugins/agent-plugins-spec)的插件可以在 Grok Build 中加载。Grok Build 不会在 `mcp.json` 中展开标准的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 变量；参见 [MCP servers](#mcp-servers)。本参考其余部分介绍 Grok Build 插件格式，该格式与标准并行开发，并支持完整的 Grok Build 组件集。

## 插件结构

插件是一个目录，包含一个清单文件以及你的插件资源：

**Agent 插件（Agent Plugin）**

```text
my-plugin/
├── plugin.json            # Required: Agent Plugins manifest
├── skills/                # Agent Skills
│   └── code-reviewer/
│       └── SKILL.md
└── mcp.json               # MCP server definitions
```

Agent Plugins 标准定义了可移植的 skills 和 MCP servers。完整包和 schema 参考参见 [Agent Plugins 编写指南](https://agent-plugins.org/plugin-authors)。

**Grok Build 插件（Grok Build Plugin）**

```text
my-plugin/
├── .cursor-plugin/
│   └── plugin.json        # Required: Grok Build plugin manifest
├── rules/                 # Grok Build rules (.mdc files)
│   ├── coding-standards.mdc
│   └── review-checklist.mdc
├── skills/                # Agent skills
│   └── code-reviewer/
│       └── SKILL.md
├── agents/                # Custom agent configurations
│   └── security-reviewer.md
├── commands/              # Agent-executable commands
│   └── deploy.md
├── hooks/                 # Hook definitions
│   └── hooks.json
├── mcp.json               # MCP server definitions
├── assets/                # Logos and static assets
│   └── logo.svg
├── scripts/               # Hook and utility scripts
│   └── format-code.py
└── README.md
```

## Grok Build 插件清单

每个 Grok Build 插件都需要一个 `.cursor-plugin/plugin.json` 清单文件。下面各节介绍 Grok Build 插件字段、组件和 marketplace 功能。对于根目录的 Agent Plugins 清单，请使用[标准的清单参考](https://agent-plugins.org/plugin-authors/manifest)。

### 必填字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | 插件标识符。小写、kebab-case（字母数字、连字符和句点）。必须以字母数字字符开头和结尾。示例：`my-plugin`、`prompts.chat` |

### 可选字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `description` | string | 简要插件描述 |
| `version` | string | 语义化版本（例如 `1.0.0`） |
| `author` | object | 作者信息：`name`（必填）、`email`（可选） |
| `homepage` | string | 插件主页 URL |
| `repository` | string | 插件仓库 URL |
| `license` | string | 许可证标识符（例如 `MIT`） |
| `keywords` | array | 用于发现和分类的标签 |
| `logo` | string | 仓库中 logo 文件的相对路径（例如 `assets/logo.svg`），或绝对 URL。相对路径解析为 `raw.githubusercontent.com` URL。首选做法：将 logo 提交到仓库并使用相对路径。 |
| `rules` | string or array | 规则文件或目录的路径 |
| `agents` | string or array | agent 文件或目录的路径 |
| `skills` | string or array | skill 目录的路径 |
| `commands` | string or array | 命令文件或目录的路径 |
| `hooks` | string or object | hooks 配置文件路径，或内联 hook 配置 |
| `mcpServers` | string, object, or array | MCP 配置文件路径、内联 MCP 服务器配置，或二者之一的数组。覆盖默认的 `mcp.json` 发现。 |
| `variables` | object | 声明变量**名称**（token、连接字符串）的 JSON Schema。插件不存储秘密值；用户在 dashboard 中设置它们（**Plugins** → **Configure**）。会替换到 `${VAR}` 占位符中。参见[变量](#variables)。 |

### 清单示例

```json
{
  "name": "enterprise-plugin",
  "version": "1.2.0",
  "description": "Enterprise development tools with security scanning and compliance checks",
  "author": {
    "name": "ACME DevTools",
    "email": "devtools@acme.com"
  },
  "keywords": ["enterprise", "security", "compliance"],
  "logo": "assets/logo.svg"
}
```

## 变量（Variables）

使用 `variables` 声明用户指定配置的**名称**（以及类型/描述）——例如 HTTP MCP 服务器的 API token。插件只定义 schema，不包含秘密值本身。

团队管理员在 dashboard 的 **Plugins** 下设置实际值（安装时，或之后通过插件上的 **Configure**）。

不要将秘密值放入插件仓库。在 `mcp.json` 和其他插件配置中，只包含与 schema 中属性名称匹配的 `${VAR}` 占位符。

`.cursor-plugin/plugin.json`

```json
{
  "name": "example-plugin",
  "variables": {
    "type": "object",
    "properties": {
      "API_TOKEN": {
        "type": "string",
        "title": "API token",
        "description": "Bearer token for the example HTTP MCP"
      }
    },
    "required": ["API_TOKEN"]
  }
}
```

`mcp.json`

```json
{
  "mcpServers": {
    "example-api": {
      "url": "https://mcp.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}"
      }
    }
  }
}
```

顶层必须是 `{ "type": "object", "properties": { ... } }`。只接受一组固定的 JSON Schema 关键字（`type`、`title`、`description`、`default`、`enum`、`const`、`properties`、`required`、`items`，以及常见长度/数值约束）。

## Grok Build 插件组件发现

当清单没有为某类组件指定显式路径时，解析器使用**基于文件夹的自动发现**：

| 组件 | 默认位置 | 发现方式 |
|:----------|:----------------|:-------------------|
| Skills | `skills/` | 每个包含 `SKILL.md` 文件的子目录 |
| Rules | `rules/` | 所有 `.md`、`.mdc` 或 `.markdown` 文件 |
| Agents | `agents/` | 所有 `.md`、`.mdc` 或 `.markdown` 文件 |
| Commands | `commands/` | 所有 `.md`、`.mdc`、`.markdown` 或 `.txt` 文件 |
| Hooks | `hooks/hooks.json` | 解析 hook 事件名称 |
| MCP Servers | `mcp.json` | 解析服务器条目 |
| Root Skill | 插件根目录的 `SKILL.md` | 视为单 skill 插件（仅在没有 `skills/` 目录且 manifest 没有 `skills` 字段时） |

如果清单字段**被**指定（例如 `"skills": "./my-skills/"`），它会**替代**该组件的文件夹发现。默认文件夹不会被同时扫描。

## Rules 格式

Rules 是向 AI 提供持久指导的 `.mdc` 文件。将它们放在 `rules/` 目录中。

Rules 需要带有元数据的 YAML frontmatter：

`rules/prefer-const.mdc`

```text
---
description: Prefer const over let for variables that are never reassigned
alwaysApply: true
---

prefer-const: Always use `const` for variables that are never reassigned.
Only use `let` when the variable needs to be reassigned. Never use `var`.
```

### Rule frontmatter 字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `description` | string | 规则作用的简要描述 |
| `alwaysApply` | boolean | 如果为 `true`，规则适用于所有文件。如果为 `false`，规则可按需使用。 |
| `globs` | string or array | 规则适用的文件模式（例如 `"**/*.ts"`） |

完整文档参见 [Rules](https://docs.grok.com/build/agents-window/rules)。

## Skills 格式

Skills 是定义在 `SKILL.md` 文件中的专门能力。每个 skill 位于 `skills/` 下自己的目录中。

Skills 需要带有元数据的 YAML frontmatter：

`skills/api-designer/SKILL.md`

```text
---
name: api-designer
description: Design RESTful APIs following OpenAPI 3.0 specification.
  Use when designing new API endpoints, reviewing API contracts,
  or generating API documentation.
---

# API Designer Skill

## When to use

- Designing new API endpoints
- Reviewing API contracts
- Generating API documentation

## Instructions

1. Follow REST conventions for resource naming
2. Use appropriate HTTP methods (GET, POST, PUT, DELETE, PATCH)
3. Include proper error responses with standard HTTP status codes
4. Document all endpoints with OpenAPI 3.0 specification
5. Use consistent naming conventions (kebab-case for URLs, camelCase for JSON)
```

### Skill frontmatter 字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | skill 标识符（小写、kebab-case） |
| `description` | string | skill 作用及何时使用的描述 |

完整文档参见 [Skills](https://docs.grok.com/build/agents-window/skills)。

## Agents 格式

Agents 是定义自定义 agent 行为和提示词的 markdown 文件。将它们放在 `agents/` 目录中。

Agents 需要带有元数据的 YAML frontmatter：

`agents/security-reviewer.md`

```text
---
name: security-reviewer
description: Security-focused code reviewer that checks for
  vulnerabilities and proven approaches
---

# Security Reviewer

You are a security-focused code reviewer. When reviewing code:

1. Check for injection vulnerabilities (SQL, XSS, command injection)
2. Verify proper authentication and authorization
3. Look for sensitive data exposure (API keys, passwords, PII)
4. Ensure secure cryptographic practices
5. Review dependency security and known vulnerabilities
6. Check for proper input validation and sanitization
```

### Agent frontmatter 字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | agent 标识符（小写、kebab-case） |
| `description` | string | agent 用途的简要描述 |

## Commands 格式

Commands 是定义 agent 可执行操作的 markdown 或文本文件。将它们放在 `commands/` 目录中。

Commands 支持 `.md`、`.mdc`、`.markdown` 和 `.txt` 扩展名。它们可以包含 YAML frontmatter：

`commands/deploy-staging.md`

```text
---
name: deploy-staging
description: Deploy the current branch to the staging environment
---

# Deploy to staging

Steps to deploy to staging:
1. Run tests
2. Build the project
3. Push to staging branch
```

### Command frontmatter 字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | 命令标识符（小写、kebab-case） |
| `description` | string | 命令功能的简要描述 |

## Hooks 格式

Hooks 是由 agent、Tab 或工作区事件触发的自动化脚本。在 `hooks/hooks.json` 中定义它们：

`hooks/hooks.json`

```json
{
  "hooks": {
    "afterFileEdit": [
      {
        "command": "./scripts/format-code.sh"
      }
    ],
    "beforeShellExecution": [
      {
        "command": "./scripts/validate-shell.sh",
        "matcher": "rm|curl|wget"
      }
    ],
    "sessionEnd": [
      {
        "command": "./scripts/audit.sh"
      }
    ]
  }
}
```

### 可用 hook 事件

* **Agent hooks**：`sessionStart`、`sessionEnd`、`preToolUse`、`postToolUse`、`postToolUseFailure`、`subagentStart`、`subagentStop`、`beforeShellExecution`、`afterShellExecution`、`beforeMCPExecution`、`afterMCPExecution`、`beforeReadFile`、`afterFileEdit`、`beforeSubmitPrompt`、`preCompact`、`stop`、`afterAgentResponse`、`afterAgentThought`
* **Tab hooks**：`beforeTabFileRead`、`afterTabFileEdit`
* **App 生命周期 hooks（App lifecycle hooks）**：`workspaceOpen`

完整文档参见 [Hooks](https://docs.grok.com/build/agents-window/hooks)。

## MCP 服务器

两种格式都将 `mcp.json` 放在插件根目录。Agent Plugins 使用标准的 schema 并声明每个服务器的传输方式。Grok Build Plugins 可以使用 Grok Build 变量，并从 `command` 或 `url` 推断传输方式。

**Agent 插件（Agent Plugin）**

`mcp.json`

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "code-review": {
      "type": "stdio",
      "command": "./bin/code-review",
      "cwd": "${CURSOR_PLUGIN_ROOT}"
    }
  }
}
```

> [!NOTE]
>
> Grok Build 会在 `command`、`args`、`env` 值和 `cwd` 中将 `${CURSOR_PLUGIN_ROOT}` 和 `${CLAUDE_PLUGIN_ROOT}` 展开为插件的安装路径。它不会展开标准的 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 变量，因此请使用 `${CURSOR_PLUGIN_ROOT}` 表示插件根目录。

关于支持的传输方式、路径和数据目录，参见 [Agent Plugins MCP 参考](https://agent-plugins.org/plugin-authors/mcp-servers)。

**Grok Build 插件（Grok Build Plugin）**

Grok Build Plugins 会自动发现 `mcp.json`。只有在使用自定义路径或内联配置时，才在 `.cursor-plugin/plugin.json` 中指定 `mcpServers`。

`mcp.json`

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_CONNECTION_STRING": "${POSTGRES_URL}"
      }
    }
  }
}
```

> [!NOTE]
>
> `${POSTGRES_URL}` 是一个[插件变量](#variables)占位符（不是 shell 的 `${env:...}`）。在 `plugin.json` 的 `variables` 下声明变量名称，在插件配置中只放占位符，并在 dashboard 的 **Plugins** → **Configure** 下设置值。由插件管理的 MCP 配置在 dashboard 中是只读的。

插件 MCP 服务器会以 `plugin-` 前缀加上插件名和服务器名显示。例如，名为 `my-plugin` 的插件中的 `postgres` 服务器在审批提示中显示为 `plugin-my-plugin-postgres`。

完整文档参见 [MCP](https://docs.grok.com/build/agents-window/mcp)。

## Logo

将 logo 提交到你的仓库，并使用相对路径引用：

```json
{
  "name": "my-plugin",
  "logo": "assets/logo.svg"
}
```

相对路径会根据仓库和提交 SHA 解析为 `raw.githubusercontent.com` URL。例如，`acme/plugins` 仓库在提交 `abc123` 中的 `assets/logo.svg` 解析为：

```text
https://raw.githubusercontent.com/acme/plugins/abc123/my-plugin/assets/logo.svg
```

也接受绝对 GitHub user content URL（以 `http://` 或 `https://` 开头）。

## Grok Build 多插件仓库

单个 Git 仓库可以使用 **marketplace 清单**包含多个插件。将其放在仓库根目录的 `.cursor-plugin/marketplace.json`。

### Marketplace 清单格式

```json
{
  "name": "my-marketplace",
  "owner": {
    "name": "Your Org",
    "email": "plugins@yourorg.com"
  },
  "metadata": {
    "description": "A collection of developer tool plugins"
  },
  "plugins": [
    {
      "name": "plugin-one",
      "source": "plugin-one",
      "description": "First plugin"
    },
    {
      "name": "plugin-two",
      "source": "plugin-two",
      "description": "Second plugin"
    }
  ]
}
```

### Marketplace 清单字段

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | **（必填）** Marketplace 标识符（kebab-case） |
| `owner` | object | **（必填）** `name`（必填）、`email`（可选） |
| `plugins` | array | **（必填）** 插件条目数组。整个清单文件必须为 10 MB 或更小。 |
| `metadata` | object | 可选。`description`、`version`、`pluginRoot`（所有插件源的路径前缀） |

### 插件条目字段

`plugins` 数组中的每个条目支持：

| 字段 | 类型 | 描述 |
|:------|:-----|:-----------|
| `name` | string | **（必填）** 插件标识符（kebab-case） |
| `source` | string or object | 插件目录路径，或包含 `path` 和选项的对象 |
| `description` | string | 插件描述 |
| `version` | string | 语义化版本 |
| `author` | object | 作者信息 |
| `homepage` | string | URL |
| `repository` | string | URL |
| `license` | string | 许可证标识符 |
| `keywords` | array | 搜索标签 |
| `logo` | string | logo 的相对路径或 URL |
| `category` | string | 插件类别 |
| `tags` | array | 额外标签 |
| `skills`, `rules`, `agents`, `commands` | string or array | 组件文件的路径 |
| `hooks` | string or object | hooks 配置路径或内联配置 |
| `mcpServers` | string or object | MCP 配置路径或内联配置 |
| `variables` | object | 声明变量名称的 JSON Schema（值在 dashboard **Plugins** → **Configure** 中设置）。优先使用 `plugin.json`；如果两者都设置，清单中的值优先。参见[变量](#variables)。 |

### 解析方式

对于 `"source": "my-plugin"` 的 marketplace 条目：

1. 解析器查找 `my-plugin/.cursor-plugin/plugin.json`
2. 如果找到，则将该插件的清单与 marketplace 条目合并（清单中的值优先）
3. 组件发现在 `my-plugin/` 目录内运行，若指定了清单路径则使用该路径，否则回退到基于文件夹的发现

### 多插件仓库示例

```text
my-plugins/
├── .cursor-plugin/
│   └── marketplace.json       # Lists all plugins
├── eslint-rules/
│   ├── .cursor-plugin/
│   │   └── plugin.json        # Per-plugin manifest
│   └── rules/
│       ├── prefer-const.mdc
│       └── no-any.mdc
├── docker/
│   ├── .cursor-plugin/
│   │   └── plugin.json
│   ├── skills/
│   │   ├── containerize-app/
│   │   │   └── SKILL.md
│   │   └── setup-docker-compose/
│   │       └── SKILL.md
│   └── mcp.json
└── README.md
```

## 提交插件

插件由 Grok Build 团队审查。要提交：

1. **创建你的插件**

   为 Agent Plugin 添加有效的根目录 `plugin.json`，或为 Grok Build Plugin 添加 `.cursor-plugin/plugin.json`。

2. **托管在 Git 仓库中**

   将你的插件推送到公开的 Git 仓库。将 logo 提交到仓库（可选但推荐）。

3. **提交你的插件**

   前往 [Marketplace 的发布页面](https://cursor.com/marketplace/publish)并提交你的仓库链接。

### 提交清单

* 插件具有有效的根目录 `plugin.json` 或 `.cursor-plugin/plugin.json` 清单
* `name` 唯一、小写、kebab-case（例如 `my-awesome-plugin`）
* `description` 清楚说明插件的用途
* 所有包含的组件都有有效的文件和 frontmatter
* logo 已提交到仓库，并使用相对路径引用（如果提供）
* `README.md` 记录了用法和任何配置
* Agent Plugins 符合 [Agent Plugins schema](https://agent-plugins.org/schemas)
* 使用变量的 Grok Build Plugins 在清单 schema 中声明了来自 `mcp.json` 的每个 `${VAR}`
* 清单中的所有路径都是相对路径且有效（没有 `..`，没有绝对路径）
* 插件已在本地测试
* Grok Build 多插件仓库在仓库根目录具有 `.cursor-plugin/marketplace.json`，且插件名称唯一
