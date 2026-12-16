---
title: "文档：为插件添加组件"
linkTitle: "插件组件"
date: 2026-12-16
originalTitle: "Add components to a plugin"
sourceUrl: "https://code.claude.com/docs/en/plugins/components"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档逐一说明 Claude Code 插件可添加的组件类型及其默认位置：skills（`skills/<name>/SKILL.md`）、commands、agents（`agents/*.md`）、hooks（`hooks/hooks.json`）、MCP servers（`.mcp.json`）、LSP servers（`.lsp.json`）、`bin/` 可执行文件、themes、output styles、workflows、channels 和 monitors。每种组件都配有可通过校验的最小示例，说明加载后显示的名字（如 `/my-plugin:review`、`plugin:my-plugin:db`）以及可替换默认位置的 manifest 键。文档还介绍通过 `userConfig` 向用户请求配置值（敏感值存入凭据存储、可用 `/plugin configure` 打开对话框），以及 `${CLAUDE_PLUGIN_ROOT}`、`${CLAUDE_PLUGIN_DATA}`、`${CLAUDE_PROJECT_DIR}` 等路径变量和依赖数据安装方式。文中也列出限制，例如 monitors 不在 `-p` 非交互模式启动、`bin/` 目录在 claude.ai 和 Cowork 不安装。

**保留理由**：汇总插件全部组件类型的文件位置、命名规则、manifest 键和最小有效示例，并给出 `userConfig` 对话框行为、路径变量替换和组件级版本/限制细节。

---

> 为 Claude Code 插件添加技能、钩子、MCP 服务器和其他组件类型，每种类型都配有可通过校验的示例。

Claude Code 插件由组件（component）构建，例如技能（skill）、子代理（subagent）、钩子（hook）和 MCP 服务器。每个组件在插件中都有一个默认文件夹、一个位于 `.claude-plugin/plugin.json` 的可选清单（manifest）键（用来替换默认文件夹或在默认文件夹之外追加），以及一个用户能看到的名字。每个键的完整字段表见[清单参考](https://code.claude.com/docs/en/plugins/manifest-reference.md#fields)。

本页说明如何向一个已经能加载的插件添加组件。

添加组件后，在运行中的会话里运行 `/reload-plugins`，或启动一个新会话，让 Claude Code 加载它。要在加载前检查组件的文件，请在插件目录下于 shell 中运行 [`claude plugin validate .`](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate)。

> [!NOTE]
>
> 以下情况在其他页面中介绍：
>
> * **构建你的第一个插件**：从[创建插件](https://code.claude.com/docs/en/plugins/create.md)开始
> * **安装别人的插件**：见[安装插件](https://code.claude.com/docs/en/plugins/install.md)
> * **你的插件用户在 claude.ai 上或在 Cowork 中**：那里加载的是另一组组件。见[插件结构与测试](https://claude.com/docs/plugins/build)和[组件支持表](https://claude.com/docs/plugins/platform-support#compare-component-support-by-app)

## 浏览插件目录

浏览器展示一个示例插件 `my-plugin`，它的这些组件都位于默认位置：

* 一个评审技能和一个 `about` 命令
* 一个 security-review 子代理
* 一个在 Claude 编辑文件后格式化文件的钩子，以及它调用的 `scripts/` 文件夹
* 一个日志监视器
* 一个输出样式和一个配色主题
* 一个 route-audit 工作流
* 一个 `hello-plugin` 可执行文件
* 一个本地 MCP 服务器和一个 Go 语言服务器

每个文件都是其格式的最小有效示例，用来展示形态而不是实用：真正的技能或代理带有完整指令，通常还有支撑文件；真正的钩子或监视器会做实际工作。浏览器之后的各节使用相同的文件作为示例，并链接到更完整的示例。选择一个文件或文件夹，可以阅读它的用途、查看其中放什么，并找到介绍它的那一节。

插件中包含什么

这个示例插件 `my-plugin` 在此列出了它的各个组件，每个都在默认位置。选择一个文件或文件夹，阅读它的用途并查看其中放什么。

插件目录

my-plugin/

选中的部分

[清单](https://code.claude.com/docs/en/plugins/manifest-reference.md)是插件 `.claude-plugin/` 目录中的 `plugin.json` 文件。它包含插件的元数据，以及 Claude Code 向用户询问的 `userConfig` 值。Claude Code 在没有清单时也会加载插件。文件内只有 `name` 是必填的。在这个文件里，`description` 是用户在 `/plugin` 中看到的插件文本，`version` 让用户保持在该版本，直到你更改它：

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Review, formatting, and database tools for this team"
}
```

[技能](https://code.claude.com/docs/en/skills.md)是一个 `SKILL.md` 文件。把每个技能保存在 `skills/` 下它自己的目录中。Claude 会读取每个技能的 `description`，当用户请求的内容与之匹配时——例如在这里请 Claude 评审一个拉取请求——Claude 就加载该技能的指令并遵循它们。用户也可以直接以 `/my-plugin:review` 运行它：

```markdown
---
description: Reviews a pull request for style and test coverage. Use when asked to review code.
---

Review the changed files. Report style problems first, then missing tests.
```

命令（command）是用户按名称运行的一个 Markdown 文件。命令是较旧的格式：技能同样按名称运行，并且还可以在自己的目录中携带支撑文件，因此请把新内容写成技能，只把已有的文件保留在 `commands/` 中。这个文件会变成 `/my-plugin:about`，并采用与技能相同的 frontmatter：

```markdown
---
description: Summarize the repository
---

Summarize what this repository does in three sentences.
```

[子代理](https://code.claude.com/docs/en/sub-agents.md)是一个独立的助手，拥有自己的指令和上下文窗口，Claude 可以把任务委派给它并取回结果。`agents/` 下的每个 Markdown 文件定义一个子代理：frontmatter 为它命名并说明何时使用它，正文是它的系统提示词。这个子代理名为 `my-plugin:security-reviewer`，用户可以用 `@agent-my-plugin:security-reviewer` 调用它：

```markdown
---
name: security-reviewer
description: Reviews code changes for security issues. Use after edits to authentication or input handling.
model: sonnet
---

You are a security reviewer. Read the changed files and report injection, authentication, and secrets-handling risks.
```

[钩子](https://code.claude.com/docs/en/hooks-guide.md)在 Claude Code 生命周期的某个时间点自动运行某样东西，例如每次编辑文件之后：一个 shell 命令、一个 HTTP 请求、一次 MCP 工具调用、一个发给模型的提示词或一个子代理。把插件的钩子保存在插件根目录的 `hooks/hooks.json` 中。这个钩子在 Claude 写入或编辑文件后运行插件的 `scripts/format.sh`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh\""
          }
        ]
      }
    ]
  }
}
```

监视器（monitor）是 Claude Code 在会话开始时于后台启动并一直运行到会话结束的 shell 命令。它打印的内容会作为通知送达 Claude。`when` 字段可以让它在某个具名技能第一次运行时才启动。这个监视器跟踪一个错误日志：

```json
[
  {
    "name": "error-log",
    "command": "tail -F ./logs/error.log",
    "description": "Application error log"
  }
]
```

插件可以包含[输出样式](https://code.claude.com/docs/en/output-styles.md)，用来改变 Claude 格式化回复和措辞的方式。把每个输出样式保存为 `output-styles/<name>.md`。这个输出样式在 `/output-style` 中显示为 `my-plugin:terse`：

```markdown
---
name: terse
description: Answer in as few words as possible
keep-coding-instructions: true
---

Keep every reply short. Skip preambles and summaries.
```

插件可以为 Claude Code 界面包含[配色主题](https://code.claude.com/docs/en/terminal-config.md#create-a-custom-theme)。把每个主题保存为 `themes/<slug>.json`。这个主题在 `/theme` 中显示为 `Dracula`，并标明来自 `my-plugin`：

```json
{
  "name": "Dracula",
  "base": "dark",
  "overrides": {
    "claude": "#bd93f9",
    "error": "#ff5555"
  }
}
```

`workflows/` 文件夹存放[工作流](https://code.claude.com/docs/en/workflows.md) `.js` 文件：一个 `meta` 块，然后是一个编排多个子代理的脚本主体。这个工作流以 `/my-plugin:audit-routes` 运行：

```javascript
export const meta = {
  name: 'audit-routes',
  description: 'Audit every route handler for missing auth checks',
}

const found = await agent('List every .ts file under src/routes/.', {
  schema: { type: 'object', required: ['files'], properties: { files: { type: 'array', items: { type: 'string' } } } },
})

const audits = await pipeline(found.files, file =>
  agent(`Audit ${file} for missing authentication checks.`, { label: file }),
)

return audits.filter(Boolean)
```

`bin/` 是插件分发命令行工具的方式。插件启用期间，Claude Code 会把这个文件夹加入它运行命令所用 shell 的 `PATH`，这样 Claude 或技能中的指令就可以按名称运行该工具，而无需用户安装任何东西。有了这个[可执行文件](#executables)，`hello-plugin` 就是 Claude 可以运行的一个命令：

```bash
#!/bin/bash
echo "hello from my-plugin"
```

`hooks/hooks.json` 中的钩子运行一个脚本，这个文件夹就是示例中存放该脚本的地方。`scripts/` 这个名称是一种约定，而不是 Claude Code 会查找的东西：钩子通过路径 `${CLAUDE_PLUGIN_ROOT}/scripts/format.sh` 指向该文件。格式化脚本可能像这样：

```bash
#!/bin/bash
npx prettier --write .
```

[MCP 服务器](https://code.claude.com/docs/en/mcp.md)给 Claude 提供来自外部系统的工具。在插件根目录的 `.mcp.json` 中声明它。这个 MCP 服务器从插件内的一个脚本启动本地服务器，并在 `/mcp` 中显示为 `plugin:my-plugin:db`：

```json
{
  "mcpServers": {
    "db": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"]
    }
  }
}
```

LSP 服务器为某种语言给 Claude 提供[诊断和代码导航](https://code.claude.com/docs/en/plugins/code-intelligence.md)。在插件根目录的 `.lsp.json` 中声明该服务器。这个 LSP 服务器为 `.go` 文件连接 Go 语言服务器：

```json
{
  "gopls": {
    "command": "gopls",
    "args": ["serve"],
    "extensionToLanguage": {
      ".go": "go"
    }
  }
}
```

## 添加每种组件

下面各节分别介绍一种组件：它的文件在插件中的位置、一个可通过校验的示例、插件加载后用户看到什么，以及更改默认位置的清单键。按你插件的需要添加；没有哪种是必需的。

### 技能

[技能](https://code.claude.com/docs/en/skills.md)是一个 `SKILL.md` 文件，当它的描述与任务匹配时，Claude 可以加载它。用户也可以把它作为命令运行。把每个技能保存在 `skills/` 下它自己的目录中：

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── review/
        └── SKILL.md
```

给 `SKILL.md` 一个 `description`，让 Claude 知道何时使用它：

```markdown skills/review/SKILL.md
---
description: Reviews a pull request for style and test coverage. Use when asked to review code.
---

Review the changed files. Report style problems first, then missing tests.
```

加载插件后，`/my-plugin:review` 会运行该技能。命令名以及谁可以调用它遵循以下规则：

* **命令名**：`/<plugin>:<directory>`，因此 `my-plugin` 中的 `skills/review/SKILL.md` 是 `/my-plugin:review`。如果你在 frontmatter 中设置 `name`，它会替换最后一段，插件前缀保留。见[技能如何获得命令名](https://code.claude.com/docs/en/skills.md#how-a-skill-gets-its-command-name)
* **谁调用它**：Claude、用户或两者，由 frontmatter 控制。见[控制谁调用技能](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill)

你也可以把技能放在默认的 `skills/` 目录之外：

* **额外目录**：在 `skills` 清单键中列出它们。它们会添加到默认的 `skills/` 扫描中，而不是替换它，这一点与 `commands` 和 `agents` 不同
* **插件根目录下的单个技能**：在没有 `skills/` 目录且没有 `skills` 清单键时，插件根目录下的 `SKILL.md` 会作为一个技能加载。在它的 frontmatter 中设置 `name`，否则通过市场安装时，技能会以它的[缓存目录](https://code.claude.com/docs/en/plugins/loading.md#find-plugins-on-disk)而不是你的插件命名

要在插件中放入指令，就把它们写成技能。Claude Code 不会加载插件根目录下的 `CLAUDE.md`，并且 `claude plugin validate` 会警告 `CLAUDE.md at the plugin root is not loaded as project context`。

如果某条规则必须每次都成立，例如[阻止对受保护文件的编辑](https://code.claude.com/docs/en/hooks-guide.md#block-edits-to-protected-files)，就把它作为[钩子](#hooks)加入插件。要在钩子和技能之间做选择，见[比较相似功能](https://code.claude.com/docs/en/features-overview.md#compare-similar-features)下的 Hook vs Skill 标签页。如果你还发布 MCP 服务器，见[在插件技能与 MCP 技能之间选择](https://code.claude.com/docs/en/mcp.md#choose-between-plugin-skills-and-mcp-skills)来决定每个技能放在哪里。

frontmatter 字段和支撑文件见[技能](https://code.claude.com/docs/en/skills.md)。

### 命令

命令是用户按名称运行的单个 Markdown 文件，例如 `/my-plugin:about`。

> [!NOTE]
>
> 命令是较旧的格式，[技能](#skills)在新增工作中取代了它们。技能同样按名称运行，并且可以在自己的目录中携带支撑文件。把 `commands/` 留给从 `.claude/commands/` 迁移过来的文件。

把命令保存在 `commands/<file>.md`，它就会变成 `/<plugin>:<file>`。子目录会增加一段，因此 `commands/db/migrate.md` 是 `/my-plugin:db:migrate`。

命令文件采用与技能相同的 frontmatter。

#### 在清单中定义命令

只有当你希望把命令文件保存在 `commands/` 之外的位置，或者想在 `plugin.json` 中定义一条简短命令而不单独使用 Markdown 文件时，才需要这样做。设置 `commands` 清单键，Claude Code 就会读取它而不是扫描 `commands/`。该键接受一个路径、一个路径数组，或一个把每个命令名映射到 `source` 文件或内联 `content` 的对象。

这个清单内联定义 `/my-plugin:about`，没有 Markdown 文件：

```json .claude-plugin/plugin.json
{
  "name": "my-plugin",
  "commands": {
    "about": {
      "content": "Summarize what this repository does in three sentences.",
      "description": "Summarize the repository"
    }
  }
}
```

加载插件并在会话中运行 `/my-plugin:about`，确认它已加载。

完整键语法见 [`commands`](https://code.claude.com/docs/en/plugins/manifest-reference#commands)。

### 代理

[子代理](https://code.claude.com/docs/en/sub-agents.md)是一个独立的助手，拥有自己的指令和上下文窗口，Claude 可以把任务委派给它。`agents/` 下的每个 Markdown 文件定义一个子代理：

```markdown agents/security-reviewer.md
---
name: security-reviewer
description: Reviews code changes for security issues. Use after edits to authentication or input handling.
model: sonnet
---

You are a security reviewer. Read the changed files and report injection, authentication, and secrets-handling risks.
```

这个代理名为 `my-plugin:security-reviewer`，用户可以用 `@agent-my-plugin:security-reviewer` [显式调用它](https://code.claude.com/docs/en/sub-agents.md#invoke-subagents-explicitly)。名称形式为 `<plugin>:<name>`，其中 `<name>` 来自 frontmatter 的 `name` 字段，该字段缺失时来自文件名。

`agents` 清单键会替换 `agents/` 扫描。

#### 在子文件夹中组织代理

你可以把插件的代理文件放在 `agents/` 的子文件夹中。Claude Code [递归加载它们](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope)，并用冒号连接插件名、每个子文件夹名和文件名，组成代理的限定名称。例如，名为 `my-plugin` 的插件中，`agents/review/security.md` 加载为 `my-plugin:review:security`。有两个设置会改变该名称：

* frontmatter 的 `name`：它只替换文件名，因此 `agents/review/security.md` 中的 `name: audit` 加载为 `my-plugin:review:audit`
* 清单的 [`agents`](https://code.claude.com/docs/en/plugins/manifest-reference#fields) 字段：在那里列出的文件加载时不带子文件夹名，因此 `"agents": "./custom/review/security.md"` 加载为 `my-plugin:security`

#### 插件代理的 frontmatter 字段

插件代理的 frontmatter 遵循以下规则：

* **支持的字段**：`name`、`description`、`model`、`effort`、`maxTurns`、`autoCompactWindow`、`tools`、`disallowedTools`、`skills`、`memory`、`background`、`omitClaudeMd`、`isolation`、`color`，以及 `experimental` 的 `cacheTtl` 键。`isolation` 唯一有效的值是 `"worktree"`。每个字段的用途见[支持的 frontmatter 字段](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields)
* **忽略的字段**：`permissionMode`、`hooks`、`mcpServers` 和 `initialPrompt`。代理文件不能自行添加钩子或 MCP 服务器，因此请改为把它们作为插件的[钩子](#hooks)和 [MCP 服务器](#mcp-servers)添加
* **`name` 超过 256 个字符**：Claude Code 会忽略它，并用文件名为代理命名，与字段缺失时相同
* **frontmatter 无法解析**：代理仍会加载，但忽略所有字段。它以文件名命名，描述显示为 `Agent from my-plugin plugin`。在 shell 中运行 [`claude plugin validate`](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate) 可找出这些文件

每个字段的作用和优先级规则见[子代理](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields)。

### 钩子

[钩子](https://code.claude.com/docs/en/hooks-guide.md)在 Claude Code 生命周期的某个时间点自动运行某样东西，例如每次编辑文件之后：一个 shell 命令、一个 HTTP 请求、一次 MCP 工具调用、一个发给模型的提示词或一个子代理。把插件的钩子保存在插件根目录的 `hooks/hooks.json` 中，放在顶层的 `"hooks"` 键下，形状与 `settings.json` 中的 `hooks` 对象相同。这样你就可以原样复制一个已有的设置钩子。

这个钩子在每次 `Write` 或 `Edit` 之后运行一个内置脚本：

```json hooks/hooks.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh\""
          }
        ]
      }
    ]
  }
}
```

把脚本保存到 `scripts/format.sh` 并使其可执行。

加载插件并请 Claude 编辑一个文件。退出码为 0 的 `PostToolUse` 钩子在对话记录中什么都不显示，因此请用[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)或脚本自身改动的结果来确认它运行过。

`hooks/hooks.json` 中的钩子和 `hooks` 清单键中的钩子都会加载。每个事件及其载荷见[钩子事件](https://code.claude.com/docs/en/hooks.md#hook-events)。

当另一个已启用的插件同名时，两者中只有一个会注册它的 `hooks/hooks.json` 钩子，另一个的钩子会被忽略。至于注册哪一个，以及 `/plugin` 中会告知你的提示，见[两个已启用插件同名时的钩子](https://code.claude.com/docs/en/plugins/loading.md#hooks-when-two-enabled-plugins-share-a-name)。

要把钩子写成在 Claude Code 内部运行并能在其界面中绘制的 JavaScript 函数，请在同一 `hooks/hooks.json` 的 `modules` 键下列出一个模块文件。带有这种模块的插件就是一个 mod。见[创建 mod](https://code.claude.com/docs/en/plugins/mods/create.md)。

#### 插件钩子何时触发

插件的钩子不会等待插件的某个技能或命令被使用。Claude Code 在会话加载插件时注册它们，此后它们会在各自的事件上触发。要限制钩子何时运行，请收窄它的 `matcher`。

如果钩子始终不触发，见[不触发的钩子](https://code.claude.com/docs/en/plugins/troubleshooting.md#failed-to-load-hooks-from-and-hooks-that-dont-fire)。

#### 环境、引号与匹配 MCP 工具

钩子的环境、`${CLAUDE_PLUGIN_ROOT}` 的引号处理，以及插件自身 MCP 工具的匹配器按以下方式工作：

* **环境**：每个钩子进程的环境中都接收 `CLAUDE_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_DATA`，另外每个[用户配置](#user-configuration)值对应一个 `CLAUDE_PLUGIN_OPTION_<KEY>`，因此你的脚本可以从环境中读取它们
* **引号**：当 `command` 没有 `args` 时，它通过 shell 运行，因此要用双引号包住 `${CLAUDE_PLUGIN_ROOT}` 路径，就像[钩子](#hooks)下的 `hooks/hooks.json` 示例那样，让展开后的路径保持为一个 shell 单词。当你改为传入 `args` 时，每个元素都作为单个参数传入，不经过 shell，也不需要引号。见[exec 形式与 shell 形式](https://code.claude.com/docs/en/hooks.md#exec-form-and-shell-form)
* **匹配插件自身的 MCP 工具**：该插件声明的 [MCP 服务器](#mcp-servers)中的工具名为 `mcp__plugin_<plugin>_<server>__<tool>`，因此请在匹配器中写入这个全名。只写服务器名的匹配器永远不会命中。见[匹配 MCP 工具](https://code.claude.com/docs/en/hooks.md#match-mcp-tools)

### MCP 服务器

MCP 服务器给 Claude 提供来自外部系统的工具。在插件根目录的 `.mcp.json` 中声明它，形状与[项目 `.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope)相同。这个 `.mcp.json` 声明一个名为 `db` 的服务器：

```json .mcp.json
{
  "mcpServers": {
    "db": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"]
    }
  }
}
```

你也可以省略 `mcpServers` 包装层，把 `db` 放在文件顶层。

加载插件并运行 `/mcp`，确认服务器显示为 `plugin:my-plugin:db`。

`claude plugin validate` 会检查 `.mcp.json`，并把 Claude Code 在加载时会丢弃的服务器条目报告为错误。需要 Claude Code v2.1.281 或更高版本。

至于错误条目在加载时显示在哪里，见[无法启动的 MCP 服务器](https://code.claude.com/docs/en/plugins/troubleshooting.md#invalid-mcp-server-config-for-and-mcp-servers-that-dont-start)。

`mcpServers` 清单键接受内联服务器映射、指向 JSON 文件的路径，或这些内容的数组。当清单中的服务器与 `.mcp.json` 中的某个服务器同名时，清单服务器会替换它。

#### 触达 claude.ai 和 Cowork 上的用户

本地 stdio 服务器（例如 [MCP 服务器](#mcp-servers)下的 `db` 服务器）会在 Claude Code 中运行，也会在 Claude Desktop 应用中运行于你机器上的 Cowork 会话中运行，但不会在 claude.ai 上运行。要也触达那里的用户，请用 `https://` URL 引用远程服务器，claude.ai 和 Cowork 会把它作为连接器（connector）提供给用户，如[将 MCP 连接器与其技能捆绑](https://claude.com/docs/plugins/build#bundle-an-mcp-connector-with-its-skill)所示。

#### 服务器名、工具名与重载

服务器的名称、变量替换和重载行为遵循以下规则：

* **服务器名**：`plugin:<plugin>:<server>`，因此 `my-plugin` 中的 `db` 服务器在 `/mcp` 中是 `plugin:my-plugin:db`。在 [`mcp_tool` 钩子](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)中为服务器命名时也使用相同形式
* **工具名**：`mcp__plugin_<plugin>_<server>__<tool>`，因此该 `db` 服务器上的 `query` 工具是 `mcp__plugin_my-plugin_db__query`。在[权限规则](https://code.claude.com/docs/en/permissions.md)和[钩子匹配器](#hooks)中使用的就是这个名字
* **替换**：`${CLAUDE_PLUGIN_ROOT}` 和其他[路径变量](#path-variables-and-persistent-data)会在 `command`、`args` 和 `env` 中替换。`args` 中不需要加引号，因为每个元素都作为单个参数传入
* **重载**：当用户运行 `/reload-plugins` 且[重载生效](https://code.claude.com/docs/en/plugins/cli-reference.md#reloads-that-change-mcp-tools)时，配置未变的服务器保持连接。配置发生变化的服务器重新连接，被移除的服务器会断开连接

#### 包含打包的 MCPB 服务器

`mcpServers` 键也接受以 [MCPB 文件](https://github.com/modelcontextprotocol/mcpb)形式打包的服务器，其扩展名为 `.mcpb` 或较旧的 `.dxt`。把该键指向文件，可以是插件内的路径或 `https://` URL：

```json .claude-plugin/plugin.json
{
  "name": "my-plugin",
  "mcpServers": "./servers/db.mcpb"
}
```

服务器的名称来自捆绑包清单中的 `name`。

捆绑包自身的清单可以在 `user_config` 块中声明服务器需要用户提供的设置。带有必需设置但尚无保存值的捆绑服务器不会启动。`/plugin` 的 **Errors** 标签页会显示 `Bundled MCP server "<name>" was not started: it needs configuration`。

用户通过以下两种方式之一提供值：

* **在 `/plugin` 中**：对于来自市场的插件，在 **Installed** 标签页选择它，然后选择 **Configure**
* **安装时从 shell 提供**：向 `claude plugin install` 传入 [`--config <server>.<key>=<value>`](https://code.claude.com/docs/en/plugins/cli-reference#plugin-install)。需要 Claude Code v2.1.285 或更高版本，且仅适用于打包在插件内的捆绑包。

传输和认证见 [MCP](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)。

### LSP 服务器

LSP 服务器为某种语言给 Claude 提供诊断和代码导航。如果[官方代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)已经覆盖你的语言，请安装它而不是自己编写一个。否则在插件根目录的 `.lsp.json` 中声明该服务器：

```json .lsp.json
{
  "gopls": {
    "command": "gopls",
    "args": ["serve"],
    "extensionToLanguage": {
      ".go": "go"
    }
  }
}
```

该文件把每个服务器名直接映射到其配置，映射外没有包装对象。`command` 是二进制文件的名称，参数放在 `args` 中。`extensionToLanguage` 至少需要一个扩展名，每个扩展名以 `.` 开头。

无效的 `.lsp.json` 文件仍会通过 `claude plugin validate` 命令。要检查该文件，请加载插件并打开 `/plugin` 的 **Errors** 标签页。如果有任何条目无效，你会看到 `Invalid LSP server config for ".lsp.json"`，并且 Claude Code 会跳过该文件。

插件配置连接但不安装服务器二进制文件，并且每个文件扩展名只配一个服务器：

* **缺少二进制文件**：Claude Code 从用户的 `PATH` 按名称启动 `command`。二进制文件不在时，服务器启动失败，`claude --debug` 会记录 `LSP server <name> failed to start`
* **扩展名冲突**：当两个已启用的服务器声明同一个扩展名时，无论是来自一个插件还是两个插件，先注册的服务器处理这些文件，另一个服务器不会用于它们。`/plugin` 的 **Errors** 标签页会显示警告 `LSP server "<name>" is not used for <ext> files`

`lspServers` 清单键以内联方式接受相同的映射、指向 JSON 文件的路径，或这些内容的数组，其中的服务器会添加到 `.lsp.json` 中的服务器。当清单中的服务器与 `.lsp.json` 中的某个服务器同名时，清单服务器会替换它。

`transport`、超时、重启和其他字段见 [`lspServers`](https://code.claude.com/docs/en/plugins/manifest-reference#lspservers)。

日志输出发送到 stderr，而不是 stdout。Claude Code 只把服务器的 stdout 当作协议消息读取，并接受最大 64 KiB 的消息头和最大 32 MiB 的消息体。

Claude Code 会断开超过任一限制或向 stdout 写入非协议输出的服务器，并把这次断开计为 `restartOnCrash` 和 `maxRestarts` 的一次崩溃。使用 `--debug` 运行时，Claude Code 会把指明原因的错误写入调试日志。

#### 配置启动缓慢的语言服务器

如果你的语言服务器启动缓慢，请从服务器的 [`.lsp.json` 或 `lspServers` 条目](https://code.claude.com/docs/en/plugins/manifest-reference#lspservers)中省略 `startupTimeout`，并把 `requestTimeout` 设为高于回答 initialize 请求所需的时间。如果不设置 `requestTimeout`，请求会在 `60000` 毫秒后超时。启动缓慢的结果取决于你是否设置了 `startupTimeout`：

* **未设置**：请求会等待服务器。如果启动所需时间超过 `requestTimeout`，Claude 的 [LSP 工具](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)调用会立即返回 `is still starting` 错误，直到服务器就绪
* **已设置**：如果服务器没有在 `startupTimeout` 内启动，等待的请求失败，Claude Code 停止该服务器。Claude Code 会在下一次请求时重启它，最多重启 `maxRestarts` 次，默认是三次。如果最后一次重启也超时，或者你把 `restartOnCrash` 设为 `false`，服务器会保持停止，直到你运行 `/reload-plugins`

### 可执行文件

插件启用期间，插件根目录 `bin/` 中的文件位于 Bash 工具所用 shell 的 `PATH` 上，因此 Claude 可以把它们作为裸命令运行。Claude 用 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)在[沙箱](https://code.claude.com/docs/en/sandboxing.md)之外运行的命令也能在其 `PATH` 上找到它们，而沙箱中的 PowerShell 命令则不能。添加一个可执行脚本：

```bash bin/hello-plugin
#!/bin/bash
echo "hello from my-plugin"
```

用 `chmod +x bin/hello-plugin` 使其可执行，然后加载插件。当你请 Claude 运行 `hello-plugin` 时，Bash 工具结果会显示该脚本的输出。

插件的 `bin/` 目录排在用户自己的 `PATH` 条目之后，因此插件无法遮蔽 `git`、`ls` 或其他系统命令。

claude.ai 和 Cowork 不会安装带有顶层 `bin/` 目录的插件，包括你[通过 claude.ai 组织设置分发](https://claude.com/docs/plugins/org-sync#keep-executables-out-of-the-top-level-bin-directory)的插件。

### 主题与输出样式

插件可以包含配色主题和输出样式。两者都会出现在与用户自己的内容相同的选择器中。对于其中任何一种，设置清单键都会替换文件夹扫描。

| 组件 | 保存为 | 格式 | 显示于 | 清单键 |
| :- | :- | :- | :- | :- |
| 主题 | `themes/<slug>.json` | 用户在 `~/.claude/themes/` 中编写的[自定义主题文件](https://code.claude.com/docs/en/terminal-config.md#create-a-custom-theme)格式 | `/theme`，位于文件的 `name` 下 | `experimental.themes` |
| 输出样式 | `output-styles/<name>.md` | [自定义输出样式](https://code.claude.com/docs/en/output-styles.md#create-a-custom-output-style)格式，带有 `name` 和 `description` frontmatter | `/output-style`，显示为 `<plugin>:<name>` | `outputStyles` |

插件主题是只读的，因此当用户在 `/theme` 中编辑一个插件主题时，编辑会作为副本保存到用户自己的主题目录中。

这个主题在深色预设上重新着色提示词强调色和错误文本：

```json themes/dracula.json
{
  "name": "Dracula",
  "base": "dark",
  "overrides": {
    "claude": "#bd93f9",
    "error": "#ff5555"
  }
}
```

### 通道

[通道](https://code.claude.com/docs/en/channels.md)让外部系统（例如聊天应用）把消息发送到会话中。在插件中，通道是 MCP 服务器之一，外加一个绑定到它的 `channels` 条目，该条目可以询问自己的配置。这个清单把通道绑定到一个 `telegram` 服务器，并询问一个机器人令牌：

```json .claude-plugin/plugin.json
{
  "name": "my-plugin",
  "mcpServers": {
    "telegram": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"],
      "env": { "BOT_TOKEN": "${user_config.bot_token}" }
    }
  },
  "channels": [
    {
      "server": "telegram",
      "userConfig": {
        "bot_token": {
          "type": "string",
          "title": "Bot token",
          "description": "Telegram bot token",
          "sensitive": true
        }
      }
    }
  ]
}
```

`server` 必须与 `mcpServers` 中的某个键匹配。每个通道的 `userConfig` 采用与[顶层 `userConfig` 键](#user-configuration)相同的形状。

服务器必须实现什么，以及用户如何启用通道插件，见通道参考中的[打包为插件](https://code.claude.com/docs/en/channels-reference.md#package-as-a-plugin)。字段表见 [`channels`](https://code.claude.com/docs/en/plugins/manifest-reference#channels)。

### 监视器

监视器是在整个会话期间于后台运行的 shell 命令。它打印的内容会作为通知送达 Claude，因此 Claude 无需被要求观察，就能响应日志或状态变化。把条目保存在 `monitors/monitors.json` 中：

```json monitors/monitors.json
[
  {
    "name": "error-log",
    "command": "tail -F ./logs/error.log",
    "description": "Application error log"
  }
]
```

该命令在 shell 中运行，工作目录是会话的当前工作目录。它以你的完整用户权限运行，并且在[沙箱](https://code.claude.com/docs/en/sandboxing.md)之外运行。

监视器的命令在启动位置和可引用的内容上有限制：

* **交互式会话**：插件监视器不会在带 `-p` 标志的非交互模式下启动
* **最低版本**：在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上，或者设置了 `DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，监视器需要 Claude Code v2.1.310 或更高版本。该要求在[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)关闭时适用
* **无用户配置**：`command` 从环境获得[路径变量](#path-variables-and-persistent-data)和 `${ENV_VAR}`，但绝不会获得 `${user_config.*}`。引用这类值的监视器不会启动，并且监视器进程也不会接收 `CLAUDE_PLUGIN_OPTION_<KEY>`
* **会话中途禁用**：如果你在会话中途禁用一个插件，Claude Code 不会停止已经在运行的监视器。它们会在会话结束时停止

`experimental.monitors` 清单键以内联方式接受相同的数组或指向 JSON 文件的路径，读取它时会代替 `monitors/monitors.json`。

`when` 触发器和其余字段见 [`monitors`](https://code.claude.com/docs/en/plugins/manifest-reference#monitors)。

## 向用户询问配置值

在 `userConfig` 清单键中声明插件需要用户提供的值，这样用户就不必自己编辑 `settings.json`。每个选项会出现在对话框中，以其 `title` 作为标签，下方是其 `description`。

对于令牌或密码，设置 `"sensitive": true`。对话框随后会遮蔽输入，该值会存储在 [Claude Code 的凭据存储](https://code.claude.com/docs/en/settings-reference.md#pluginconfigs)中，而不是 `settings.json` 中。

这个清单询问一个端点和令牌：

```json .claude-plugin/plugin.json
{
  "name": "my-plugin",
  "userConfig": {
    "api_url": {
      "type": "string",
      "title": "API URL",
      "required": true,
      "description": "Base URL of your team's API"
    },
    "api_token": {
      "type": "string",
      "title": "API token",
      "required": true,
      "description": "Token for your team's API",
      "sensitive": true
    }
  }
}
```

### 配置对话框何时出现

当用户在会话中执行以下任一操作时，配置对话框会打开：

* 用 `/plugin` 或 `/plugin install` 安装插件，并且有标记为 `required` 的选项没有 `default` 值且尚未设置
* 在 `/plugin` 的 **Installed** 标签页中启用插件，并且有选项尚未设置

要随时打开同一个对话框，用户可以运行 `/plugin configure <plugin>@<marketplace>`。

用户从 VS Code 扩展的[插件对话框](https://code.claude.com/docs/en/plugins/install.md#configure-a-plugin-in-vs-code)安装插件后，表单会询问标记为 `required` 且没有 `default` 值的未设置选项。

`claude plugin install` shell 命令永远不会提示输入 `userConfig` 值。要从 shell 设置值，可以在安装时以 `--config KEY=VALUE` 传入每个值，或之后把 JSON 对象通过管道传给 [`claude plugin configure --values-stdin`](https://code.claude.com/docs/en/plugins/cli-reference#plugin-configure)。

当选项仍未设置时，`claude plugin install` 会打印一行 `userConfig options not yet set`。该行的确切文本见 [`userConfig` 对话框始终不出现](https://code.claude.com/docs/en/plugins/troubleshooting#the-userconfig-dialog-never-appears)。

选项字段、每个值存储在哪里、组件如何引用已保存的值，以及哪些字段拒绝 `${user_config.*}`，见[用户配置](https://code.claude.com/docs/en/plugins/manifest-reference.md#user-configuration)。

## 引用插件路径并存储数据

你并不知道插件会安装在哪里，因此请通过以下变量而不是固定路径来引用它的文件和数据。它们会在技能、命令和代理内容中，在钩子和监视器命令中，以及在 MCP 和 LSP 服务器配置中被替换。它们也会导出到钩子、MCP 和 LSP 进程：

* **`${CLAUDE_PLUGIN_ROOT}`**：插件的安装目录。每个版本都有自己的[缓存目录](https://code.claude.com/docs/en/plugins/loading.md#find-plugins-on-disk)，因此插件更新时路径会变化。不要在这里写入状态
* **`${CLAUDE_PLUGIN_DATA}`**：一个在更新后仍然保留的目录，用于 `node_modules`、虚拟环境和缓存。它解析为 `~/.claude/plugins/data/<id>/`，在首次引用时创建
* **`${CLAUDE_PROJECT_DIR}`**：项目根目录，与钩子接收到的值相同

在数据目录路径中，`<id>` 是插件标识符，其中除字母、数字、`_` 和 `-` 之外的每个字符都替换为 `-`，因此 `my-plugin@my-marketplace` 变成 `my-plugin-my-marketplace`。

在 Windows 上，大多数替换后的路径使用正斜杠，例如 `C:/Users/you/...`。在 [exec 形式钩子](https://code.claude.com/docs/en/hooks.md#exec-form-and-shell-form)中，以及通过 PowerShell（未安装 Git Bash 时 Windows 上的默认 shell）运行的钩子中，它们保留原生的反斜杠。

### 将依赖安装到数据目录

对于通过市场安装的插件，Claude Code 在缓存插件时会自动安装符合条件的 [Node.js 包依赖](https://code.claude.com/docs/en/plugins/loading.md#node-js-package-dependencies)，因此你可能不需要自己安装它们。当你需要自己安装时，这个 `SessionStart` 钩子会在首次运行时把 `node_modules` 安装到 `${CLAUDE_PLUGIN_DATA}`，并在更新改变 `package.json` 后再次安装：

```json hooks/hooks.json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "diff -q \"${CLAUDE_PLUGIN_ROOT}/package.json\" \"${CLAUDE_PLUGIN_DATA}/package.json\" >/dev/null 2>&1 || (cd \"${CLAUDE_PLUGIN_DATA}\" && cp \"${CLAUDE_PLUGIN_ROOT}/package.json\" . && npm install) || rm -f \"${CLAUDE_PLUGIN_DATA}/package.json\""
          }
        ]
      }
    ]
  }
}
```

首次会话之后，`~/.claude/plugins/data/<id>/node_modules` 就存在了。MCP 服务器随后可以在其 `env` 中把 `NODE_PATH` 设为 `${CLAUDE_PLUGIN_DATA}/node_modules`。哪些字段替换哪个变量，见[环境变量](https://code.claude.com/docs/en/plugins/manifest-reference.md#environment-variables)。

## 后续步骤

* [插件清单参考](https://code.claude.com/docs/en/plugins/manifest-reference.md)：`plugin.json` 字段、路径规则与标准布局
* [用评测测试插件](https://code.claude.com/docs/en/plugin-evals.md)：检查你添加的组件是否按你期望的方式改变 Claude 的行为
* [发布和分发插件](https://code.claude.com/docs/en/plugins/publish.md)：为插件设定版本并把它放入市场
* [插件故障排查](https://code.claude.com/docs/en/plugins/troubleshooting.md)：组件无法加载或钩子未触发时该怎么办
