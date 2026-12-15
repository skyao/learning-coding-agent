---
title: "自定义配置发现机制"
linkTitle: "配置发现机制"
date: 2026-12-15
originalTitle: "Customization discovery"
sourceUrl: "https://antigravity.google/docs/customization-discovery/"
altUrls: ["https://antigravity.google/docs/customization-discovery.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面说明 Antigravity 从工作区与个人两个作用域发现规则、skills、自定义 agent、插件、hooks 和 MCP 服务器的路径：工作区读取 `.agents/`、`AGENTS.md` 与 `GEMINI.md`，个人作用域读取 `~/.gemini/config/`、`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md` 及跨工具技能的 `~/.agents/skills/`。它会从工作区文件夹沿父目录检查到仓库根目录，不搜索工作区子文件夹，每个自定义目录只扫描一层深度，超出范围的条目可通过 `skills.json`、`rules.json`、`agents.json`、`plugins.json` 发现清单加载，并支持 `inherits`、`include_only`、`exclude`（不支持通配符）及仓库内 `personal_customization_dir` 个人目录配置。同名 skill 或自定义 agent 按个人仓库目录、工作区、`~/.gemini/config/`、`~/.agents/skills/`、内置项的顺序取舍，CLI 额外加载的 `~/.gemini/antigravity-cli/skills/` 与 `~/.gemini/skills/` 优先级最高。规则和 skills 每个回合前都会重读；App 在设置页与 Customizations 页查看加载结果，CLI 可用 `/skills` 查看并用 `/skills reload` 刷新。

**保留理由**：给出 Antigravity 自定义配置的完整搜索路径、扫描深度、清单字段、优先级冲突规则与各端查看/刷新命令，是理解其上下文和扩展加载机制的关键资料。

---

自定义配置发现机制

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

Antigravity 会从项目和主目录中的标准文件夹加载你的规则、技能、自定义智能体、插件、钩子和 MCP 服务器。使用本页可以确定某项自定义配置应该放在哪里、加载位于其他文件夹中的自定义配置，以及查看 Antigravity 发现了什么。

## Antigravity 查找的位置

Antigravity 从两个作用域读取自定义配置：

* **工作区（Workspace）**：项目中的 `.agents/` 文件夹，以及 `AGENTS.md` 和 `GEMINI.md` 文件。提交这些文件即可与团队共享。
* **个人（Personal）**：主目录中的 `~/.gemini/config/` 文件夹、`~/.gemini/AGENTS.md` 和 `~/.gemini/GEMINI.md`，以及用于跨工具智能体技能（Agent Skills）的 `~/.agents/skills/`。这些自定义配置适用于每个项目，在 Antigravity App 和 Antigravity CLI 中均生效。

两个作用域使用相同的布局。下表列出了每种自定义配置在 `.agents/` 或 `~/.gemini/config/` 中的位置：

| 自定义配置 | 在 `.agents/` 或 `~/.gemini/config/` 中的路径 |
| --- | --- |
| [规则（Rules）](https://antigravity.google/docs/rules) | `rules/*.md`、`AGENTS.md`、`GEMINI.md` |
| [技能（Skills）](https://antigravity.google/docs/skills) | `skills/<name>/SKILL.md` 或 `skills/<package>/<version>/SKILL.md` |
| [自定义智能体（Custom agents）](https://antigravity.google/docs/subagents) | `agents/<name>.md` 或 `agents/<name>/agent.md` |
| [插件（Plugins）](https://antigravity.google/docs/plugins) | `plugins/<plugin-folder>/` |
| [钩子（Hooks）](https://antigravity.google/docs/hooks) | `hooks.json` |
| [MCP 服务器（MCP servers）](https://antigravity.google/docs/mcp) | `mcp_config.json` |

插件还可以捆绑自己的技能、规则、自定义智能体、钩子和 MCP 服务器，这些内容会在插件启用期间加载。对于技能，Antigravity 还会全局扫描 `~/.agents/skills/`（优先级低于 `~/.gemini/config/skills/`）。Antigravity CLI 还会从 `~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/` 加载技能，Antigravity App 不会读取这些位置。

注意

Antigravity 也能识别名为 `.agent/`、`_agents/` 和 `_agent/` 的文件夹。新项目请使用 `.agents/`。

## 工作区文件夹与父目录

工作区文件夹是你进行工作的文件夹：

* **Antigravity App**：你添加到项目中的每个文件夹。
* **Antigravity CLI**：你启动 `agy` 时所在的文件夹，以及通过 `--add-dir` 或 `/add-dir` 添加的任何文件夹。

Antigravity 会检查工作区文件夹以及每一级父文件夹，直到其仓库根目录，例如包含 `.git` 的文件夹，或非共置（non-colocated）的 Jujutsu `.jj` 目录（包括用 `jj workspace add` 创建且没有 `.git` 文件夹的辅助工作区）。在每一级，它会读取 `AGENTS.md`、`GEMINI.md` 和 `.agents/` 文件夹。例如，如果你在 `services/api/` 中启动 CLI，Antigravity 会加载 `services/api/.agents/` 中的自定义配置以及仓库根目录下 `.agents/` 文件夹中的自定义配置。

Antigravity 不会搜索这些文件夹之外的位置：

* 它会在仓库根目录停止。如果工作区文件夹不在仓库中，它只会检查工作区文件夹。
* 它不会搜索工作区文件夹下的子文件夹。例如，如果你打开的是仓库根目录，即便智能体读取了 `src/routes/` 中的文件，Antigravity 也不会加载 `src/routes/AGENTS.md`。

## 扫描深度

Antigravity 对每个自定义配置文件夹只扫描一层深度。技能文件夹必须直接位于 `skills/` 中，规则文件必须直接位于 `rules/` 中。在下面的示例项目中，扫描会跳过 `rules/security/api-keys.md` 和 `skills/database/migrate-schema/`，因为二者各嵌套深了一层：

```text
bookmarks-api/
├── AGENTS.md
├── .agents/
│   ├── agents/
│   │   └── api-reviewer.md
│   ├── rules/
│   │   ├── api-conventions.md
│   │   └── security/
│   │       └── api-keys.md
│   ├── rules.json
│   ├── skills/
│   │   ├── add-endpoint/
│   │   │   └── SKILL.md
│   │   └── database/
│   │       └── migrate-schema/
│   │           └── SKILL.md
│   └── skills.json
└── tools/
    └── agent-skills/
        ├── load-test/
        │   └── SKILL.md
        └── seed-data/
            └── SKILL.md
```

要加载嵌套的条目，请将其上移一层，或在发现清单（discovery manifest）中列出它。自定义智能体遵循同样的规则：Antigravity 会加载 `agents/<name>.md` 和 `agents/<name>/agent.md`，但不会加载更深文件夹中的文件。对于带版本号的技能包（`skills/<package>/<version>/SKILL.md`，其中 `<version>` 是形如 `1.0.0` 或 `v2.1.0` 的 SemVer 目录名），Antigravity 会优先自动解析已定义的 `stable` 通道，否则使用最高的 SemVer 版本。

## 发现清单

发现清单是一个 JSON 文件，用于列出存储在标准文件夹之外、或嵌套深度超出扫描范围的定制配置。清单是对标准文件夹的补充，而不是替代它们。技能、规则、自定义智能体和插件各有自己的清单：`skills.json`、`rules.json`、`agents.json` 和 `plugins.json`。

把清单放在 `.agents/` 文件夹中可作用于单个项目，放在 `~/.gemini/config/` 中可作用于你的所有项目。Antigravity 会读取工作区文件夹到仓库根目录之间每个 `.agents/` 文件夹中的清单，因此仓库根目录的清单在你从子文件夹启动时也会生效。

示例项目使用了这个 `.agents/skills.json` 文件：

```json
{
  "entries": [
    {
      "path": "tools/agent-skills",
      "exclude": ["load-test"]
    },
    {
      "path": ".agents/skills",
      "include_only": ["database/migrate-schema"]
    }
  ]
}
```

第一个条目加载 `tools/agent-skills/` 中除 `load-test` 之外的所有技能。第二个条目添加了一层扫描会跳过的嵌套技能 `migrate-schema`。`rules.json` 文件的工作方式相同；例如，`"include_only": ["security/api-keys.md"]` 会加载该嵌套规则。在 `rules.json` 中列出的规则会保留其 frontmatter，因此其 `trigger` 设置仍然有效。

### 清单字段

清单支持以下顶层字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `entries` | 对象数组 | 要扫描的文件夹，或要加载的单个自定义配置。 |
| `inherits` | 对象数组 | 要包含的同类型其他清单。 |
| `exclude` | 字符串数组 | 要隐藏的自定义配置。Antigravity 会在所有位置跳过匹配项，包括你的个人文件夹。Antigravity CLI 中的例外情况见[哪项自定义配置胜出](#which-customization-wins)。 |

`entries` 和 `inherits` 中的每个对象支持以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `path` | 字符串 | 必填。在 `entries` 中，可以是 Antigravity 扫描一层深度的文件夹，或单个自定义配置所在的文件夹或文件。在 `inherits` 中，是另一个清单的路径。 |
| `include_only` | 字符串数组 | 仅加载匹配的条目。可以指定嵌套条目，例如 `database/migrate-schema`。 |
| `exclude` | 字符串数组 | 跳过匹配的条目。 |

### 路径与模式

Antigravity 按如下方式解析 `path` 字段：

* **在项目清单中**：相对路径从包含 `.agents/` 文件夹的文件夹开始，例如对于 `.agents/skills.json` 就是仓库根目录。如果该相对路径在那里不存在，Antigravity 会尝试从仓库根目录解析。
* **在个人清单中**：`entries` 中的相对路径从 `~/.gemini/config/` 开始。`inherits` 中请使用绝对路径或以 `~` 开头的路径。
* **绝对路径和主目录相对路径（`~`）** 在全局清单和工作区清单（`skills.json`、`plugins.json`、`rules.json`、`agents.json` 和 `workflows.json`）中均可用。开头的 `~` 和 `~/`（以及 Windows 上的 `~\`）会展开为你的主目录；`~user/...` 这类形式不会展开。

`include_only` 和 `exclude` 列表按名称或相对路径匹配条目：

* 文件夹名称，例如 `load-test`，用于存储在文件夹中的技能、插件和自定义智能体。
* 文件名，带或不带 `.md`，例如 `api-keys.md`，用于规则和自定义智能体文件。
* 嵌套条目的相对路径，例如 `database/migrate-schema`。

不支持通配符：`load-*` 这样的模式不会匹配 `load-test`。

### 跨项目共享自定义配置

要复用某个共享检出（checkout）中的自定义配置，请用绝对路径在清单中指向它。要加载该检出中已存在的清单，请将其添加到项目 `.agents/skills.json` 的 `inherits` 中，并可选用 `include_only` 或 `exclude` 缩小范围：

```json
{
  "inherits": [
    {
      "path": "/home/developer/team-config/.agents/skills.json",
      "include_only": ["fix-lint-errors"]
    }
  ]
}
```

当继承的清单位于项目之外的某个 `.agents/` 文件夹中时，它的相对路径从包含该 `.agents/` 文件夹的文件夹开始，本例中为 `/home/developer/team-config/`。

要在所有项目中加载共享技能，请改为将它们的文件夹列在个人 `~/.gemini/config/skills.json` 中。本页的截图使用的就是这一设置：

```json
{
  "entries": [
    { "path": "/home/developer/team-config/skills" }
  ]
}
```

## 共享仓库中的个人文件夹

有些团队会在共享仓库中为每个人保留一个文件夹。要让 Antigravity 从每个人自己的文件夹加载其自定义配置，请在仓库根目录添加一个 `.gemini/config.json` 文件：

```json
{
  "personal_customization_dir": "people/{user}"
}
```

Antigravity 会把 `{user}` 替换为 `USER` 环境变量中的用户名（Windows 上为 `USERNAME`），如果该变量未设置，则替换为你的操作系统账户名。它会从仓库根目录解析该路径，并读取其中的 `.agents/` 文件夹，例如 `people/alex/.agents/skills/`。该文件夹中的自定义配置优先级高于项目自身的 `.agents/` 文件夹。该文件夹中清单里的相对路径从仓库根目录开始解析。

## 哪项自定义配置胜出

当两个技能或两个自定义智能体同名时，Antigravity 按以下优先级顺序保留其一：

1. 仓库内的个人文件夹，前提是仓库设置了该文件夹。详情见[共享仓库中的个人文件夹](#personal-folders-in-a-shared-repository)。
2. 工作区，包括其 `.agents/` 文件夹中的清单。
3. 你的个人 `~/.gemini/config/` 文件夹，包括个人清单。
4. 你的个人 `~/.agents/skills/` 文件夹（仅限技能；名称冲突时 `~/.gemini/config/skills/` 胜出）。
5. 内置技能和智能体。

在 Antigravity CLI 中，`~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/` 中的技能优先级高于以上所有项，并且清单中的 `exclude` 列表不会隐藏它们。

规则不会相互替换：Antigravity 会加载它找到的每一条规则。来自插件的技能命名为 `<plugin>:<skill>`，因此不会与你的其他技能冲突。

## 检查 Antigravity 加载了什么

### Antigravity App

要查看适用于某个项目的所有内容，请按以下步骤操作：

1. 点击左侧边栏底部的 **Settings**。
2. 在 **Projects** 下选择该项目。如果未列出，点击 **Show All**。
3. 滚动到 **Customizations** 部分。

该部分会显示你的自定义配置使用了多少 token，随后是 **Skills**、**Rules**、**Plugins** 和 **Custom Agents** 列表。内置技能、个人文件夹中的技能和自定义智能体，以及你的个人 `AGENTS.md` 和 `GEMINI.md` 文件（各列为 **user\_global**）带有 **Global** 徽章，并显示在各自列表的顶部。其他技能、规则和自定义智能体（包括 `~/.gemini/config/rules/` 中的规则）没有徽章，除非项目有多个文件夹；此时项目中的条目会显示其文件夹名称。插件始终显示 **Global** 或 **Workspace** 徽章。下面的示例展示了 `bookmarks-api` 项目的 **Skills** 和 **Rules** 列表：

![Antigravity App 设置中 bookmarks-api 项目的 Customizations 部分，显示 Skills 列表末尾：带 Global 徽章的 write-commit-message，随后是工作区技能 add-endpoint、migrate-schema 和 seed-data；Rules 列表中有带 Global 徽章的 user\_global，随后是 AGENTS.md、api-conventions.md、api-keys.md 和 plain-language.md](images/img-01-b04d67.png)

要查看某个个人自定义配置来自哪里，请按以下步骤操作：

1. 点击左侧边栏中的 **Customizations**。
2. 点击 **Installed**。
3. 在 **Skills & Rules** 列表中，将鼠标悬停在条目的 **Global** 徽章上。如需先缩小列表范围，点击 **All**，并按 **Type**（**Skills** 或 **Rules**）或 **Source**（**Built In** 或 **Global**）筛选。

工具提示会显示 **Installed in**，后跟该条目的位置；或显示 **Included by**，后跟列出它的清单：

![Antigravity App 中 Customizations 页面的 Installed 标签，显示 Skills & Rules 列表顶部：All 筛选按钮，agy-customizations 和 antigravity-guide 技能上的 Built In 徽章，以及 fix-lint-errors 的 Global 徽章上方显示的提示 Included by ~/.gemini/config/skills.json](images/img-02-d72082.png)

### Antigravity CLI

运行 `/skills` 可列出可用技能，并按来源分组。该列表还包括在 Antigravity CLI 中不作为斜杠命令运行的内置技能，例如仅在 Antigravity App 中运行的 `migrate-workflows`：

![Antigravity CLI 中的 /skills 面板，列出工作区技能 add-endpoint 和 migrate-schema、内置技能、来自 ~/.gemini/config/skills 的 write-commit-message、来自 /home/developer/team-config/skills 的 fix-lint-errors，以及来自 tools/agent-skills 的 seed-data](images/img-03-7321bb.png)

按 ↑/↓ 高亮某个技能，按 Enter 查看其描述、路径和指令。按 Esc 返回列表，再按一次关闭面板。

注意

在 **Create new skills** 下，面板会为每个工作区文件夹列出一个 **Workspace** 路径，此外还有 `~/.gemini/antigravity-cli/skills/`（**Global**）和 `~/.gemini/skills/`（**Shared**）。Antigravity CLI 也会加载 **Global** 和 **Shared** 文件夹中的技能，并且它们优先于其他文件夹中的同名技能。Antigravity App 不会读取这些文件夹。要在 Antigravity App 和 Antigravity CLI 中同时使用某个个人技能，请将其放在 `~/.gemini/config/skills/` 中。

其他自定义配置有自己的命令：`/agents` 列出自定义智能体，`/hooks` 显示钩子，`/mcp` 打开 **MCP Servers** 面板，`/plugin` 打开 **Plugins** 面板。

## 更改何时生效

Antigravity 会在每个回合前重新读取你的规则和技能，因此新增或编辑的文件无需重启即可在下一个消息中生效。

### Antigravity App

当你打开 **Settings** 中的自定义配置列表以及 **Customizations** 页面时，Antigravity App 会刷新它们。

### Antigravity CLI

要在添加、编辑或移除技能后更新 `/skills` 列表和斜杠命令，请开始一个新对话或运行以下命令：

```text
/skills reload
```

CLI 会汇总变更内容——例如 `Reloaded 12 skills: 1 added, 0 updated, 0 removed.`

## 如果某项自定义配置未加载

请检查以下各项：

* **位置**：文件位于[Antigravity 查找的位置](#where-antigravity-looks)列出的某个文件夹中，处于工作区文件夹或直到仓库根目录的某个父文件夹中。
* **深度**：条目位于其文件夹内的一层，或有清单列出了它。
* **文件名**：技能使用 `SKILL.md`，规则和自定义智能体以 `.md` 结尾，MCP 服务器配置使用 `mcp_config.json`，每个插件在其文件夹或其 `.antigravity-plugin/` 或 `.gemini-plugin/` 子文件夹中都有一个 `plugin.json` 文件。
* **Frontmatter**：`SKILL.md` 和 `rules/` 中的每个规则文件以 YAML frontmatter 块开头，并且每条规则都设置了有效的 `trigger`。详情见[规则（Rules）](https://antigravity.google/docs/rules#yaml-frontmatter-and-activation-modes)。
* **清单**：JSON 有效，路径是绝对路径或相对于正确的文件夹，并且没有被任何 `exclude` 模式匹配。
* **名称冲突**：同名的另一个技能或自定义智能体没有胜出。见[哪项自定义配置胜出](#which-customization-wins)。

## 后续步骤

* [智能体技能（Agent skills）](https://antigravity.google/docs/skills)：编写技能并了解智能体如何使用它们。
* [规则（Rules）](https://antigravity.google/docs/rules)：设置规则触发器、文件包含范围和大小限制。
* [自定义子智能体（Custom subagents）](https://antigravity.google/docs/subagents)：使用 Markdown 定义自定义智能体。
* [插件（Plugins）](https://antigravity.google/docs/plugins)：将自定义配置打包并作为一个单元安装。
* [钩子（Hooks）](https://antigravity.google/docs/hooks)：在智能体循环的特定节点运行脚本。
* [MCP](https://antigravity.google/docs/mcp)：将 Antigravity 连接到外部工具和数据。
* [从工作流迁移到技能（Workflows to skills migration）](https://antigravity.google/docs/migration/workflows-to-skills)：用技能替换已弃用的工作流。
