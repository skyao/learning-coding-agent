---
title: "文档：创建 Claude Code 插件"
linkTitle: "创建插件"
date: 2026-12-16
originalTitle: "Create a Claude Code plugin"
sourceUrl: "https://code.claude.com/docs/en/plugins/create"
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

**内容摘要**：Claude Code 插件是包含 skills、agents、hooks、MCP servers 以及 `plugin.json` 清单的目录，Claude Code 将其作为一个单元加载，便于共享、跨项目安装或发布版本。文档从空目录开始创建一个只含 greeting skill 的 `my-first-plugin`，讲解 `.claude-plugin/plugin.json` 的必需字段 `name` 与 `description`、`version`、`author`，并用 `claude plugin validate` 校验、`claude --plugin-dir` 加载。它还介绍不依赖 marketplace 的开发方式：`--plugin-dir` 可加载目录或 `.zip`、`--plugin-url` 从 URL 获取归档、`claude plugin init` 在 `~/.claude/skills/` 生成自动加载插件，或用环境变量 `CLAUDE_CODE_PLUGIN_DIRS` 指定路径。文末给出测试调试步骤（`/reload-plugins`、`/plugin`、`claude plugin list`、`claude plugin eval`）以及把已有 `.claude/` 配置复制迁移为插件的流程。

**保留理由**：提供从零创建插件的目录布局、清单字段和校验命令，以及不经 marketplace 的多种本地加载、跨会话自动加载和 `.claude/` 迁移的具体操作。

---

> 从空目录构建你的第一个 Claude Code 插件，无需市场（marketplace）即可测试它，并转换已有的 .claude/ 设置。

插件（plugin）是包含技能（skills）、代理（agents）、钩子（hooks）和 MCP 服务器，外加一个名为清单（manifest）的 `plugin.json` 文件（用于命名插件）的目录。Claude Code 将该目录作为一个单元加载，因此你可以与他人共享它、在多个项目中安装它，或将它发布到市场。

本页面向编写自己插件的人。

> [!NOTE]
>
> 以下情形在其他页面中介绍：
>
> * **安装别人的插件**：见[安装插件](https://code.claude.com/docs/en/plugins/install.md)
> * **不确定是否需要插件**：见概述中的[判断是否需要插件](https://code.claude.com/docs/en/plugins/overview.md#decide-whether-you-need-a-plugin)
> * **你的插件用户位于 claude.ai 或 Cowork**：同一文件夹也可以用不同的组件子集安装到那里。见[插件结构与测试](https://claude.com/docs/plugins/build)和[组件支持表](https://claude.com/docs/plugins/platform-support#compare-component-support-by-app)

从与你当前情况匹配的节开始：

* **还没有任何内容**：按照[创建你的第一个插件](#create-your-first-plugin)，然后[不依赖市场进行开发](#develop-without-a-marketplace)和[测试与调试](#test-and-debug)。
* **`.claude/` 下已有文件**：先做一次第一个插件的演练以了解布局，然后按照[转换已有的 `.claude/` 设置](#convert-an-existing-claude-setup)。

## 决定何时使用插件

技能、代理、钩子和 MCP 服务器都可以在你的项目或主目录中独立工作。当这套独立设置只服务一个项目或只服务你时，保持它。当你想要与他人共享这套设置、在多个项目中安装它或发布带版本的发行版时，就制作一个插件。

当你把独立的技能、代理、钩子和 MCP 配置移入插件时，它们的位置和名称会发生变化：

* **文件放在哪里**：放在插件自己的目录（称为插件根目录）下，作为 `skills/`、`agents/`、`hooks/hooks.json` 和 `.mcp.json`。
* **如何命名**：插件技能和代理会获得插件名称作为前缀，例如 `/my-plugin:hello`，这样两个插件可以各自提供一个 `hello` 技能而不冲突。

要把已有的设置移入插件，见[转换已有的 `.claude/` 设置](#convert-an-existing-claude-setup)。

## 创建你的第一个插件

在这个演练中，你会创建一个只包含一个技能（一个问候技能）作为唯一组件的插件，并用 `--plugin-dir` 运行它，该标志会为一个会话加载插件而无需安装。插件可以包含[组件](https://code.claude.com/docs/en/plugins/components.md)的任意混合（例如技能、代理、钩子和 MCP 服务器），没有哪个组件是必需的；一个技能是展示布局的最小示例。

你需要[安装并登录](https://code.claude.com/docs/en/quickstart.md#step-1-install-claude-code) Claude Code。

在你想要保存插件的目录（例如 `~/projects`）中打开终端，并在其中运行这些步骤中的命令。你可以把插件放在任何地方，因为启动会话时会把它的路径传给 Claude Code。

**1. 创建插件目录**

创建插件目录，并在其中创建一个 `.claude-plugin/` 文件夹来存放清单：

```bash
mkdir -p my-first-plugin/.claude-plugin
```

**2. 编写清单**

[清单](https://code.claude.com/docs/en/plugins/manifest-reference.md)是一个名为 `plugin.json` 的 JSON 文件，它告诉 Claude Code 插件的名称并描述插件。把这份内容保存为 `my-first-plugin/.claude-plugin/plugin.json`：

```json my-first-plugin/.claude-plugin/plugin.json
{
  "name": "my-first-plugin",
  "description": "A greeting plugin to learn the basics",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  }
}
```

这四个字段的作用是：

* **`name`**：必需。它标识插件，并成为插件提供的每个技能和代理的前缀。不要在它里面放空格。
* **`description`**：用户在 `/plugin` 中看到的插件文本。
* **`version`**：可选。设置它会让用户停留在该版本，直到你更改它；[发布新版本](https://code.claude.com/docs/en/plugins/host-marketplace.md#release-a-new-version)说明了何时设置或省略它。
* **`author`**：给谁署名。其中的 `name` 是必需的；`email` 和 `url` 是可选。

其他字段见[清单参考](https://code.claude.com/docs/en/plugins/manifest-reference.md#fields)。

只有 `plugin.json` 放进 `.claude-plugin/`。你接下来添加的技能直接放在 `my-first-plugin/` 下，与那个文件夹同级。

**3. 添加技能**

这个插件的唯一组件是一个技能。每个技能是 `skills/` 下的一个目录，其中包含一个 `SKILL.md` 文件。创建该技能的目录：

```bash
mkdir -p my-first-plugin/skills/hello
```

然后创建 `my-first-plugin/skills/hello/SKILL.md`，内容如下：

```markdown my-first-plugin/skills/hello/SKILL.md
---
name: hello
description: Greet the user with a friendly message
disable-model-invocation: true
---

Greet the user warmly and ask how you can help them today.
```

`disable-model-invocation: true` 行表示 Claude 不会自行运行该技能。对于希望 Claude 自行运行的技能，请删除该行。该技能的命令由插件名称和技能名称组合而成，因此你以 `/my-first-plugin:hello` 运行它。关于其他 frontmatter 字段，见[技能 frontmatter 参考](https://code.claude.com/docs/en/skills.md#frontmatter-reference)。

**4. 校验插件**

在运行任何内容之前检查清单和技能的 frontmatter：

```bash
claude plugin validate ./my-first-plugin
```

该命令会打印它检查的清单路径和 `✔ Validation passed`。如果它改为打印 `✘ Validation failed`，结果行上方的每一行都会指出要修复的字段。在 [`claude plugin validate` 报告错误](https://code.claude.com/docs/en/plugins/troubleshooting#claude-plugin-validate-reports-errors)下查找每条消息。

**5. 带插件运行 Claude Code**

启动一个加载了该插件的会话：

```bash
claude --plugin-dir ./my-first-plugin
```

Claude Code 启动后，运行该技能：

```text
/my-first-plugin:hello
```

Claude 会回复问候语。

该插件只会在你用 `--plugin-dir` 启动的会话中加载。要在不带该标志的情况下继续处理它，或测试 `.zip` 构建，见[不依赖市场进行开发](#develop-without-a-marketplace)。

要让 Claude 和你一起搭建并检查一个更大的插件，请从 `claude-plugins-official` 市场[安装](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin) Anthropic 的 `plugin-dev` 插件，它增加了用于编写技能、钩子和 MCP 服务器等组件以及校验已完成插件的技能和代理。安装后，运行 `/plugin-dev:create-plugin`，随后附上你想要插件的描述，Claude 会带你完成设计、创建和校验。

### 共享你的插件

你用[创建你的第一个插件](#create-your-first-plugin)构建的插件只存在于你的机器上。当它准备好给其他人使用时，有三种方式把它交给他们：

* **直接发给少数人**：给他们插件的目录或它的 `.zip`，不需要发布任何内容。见[不通过市场共享插件](https://code.claude.com/docs/en/plugins/publish.md#share-a-plugin-without-a-marketplace)。
* **在你自己的市场中列出它**：队友添加一次你的市场，然后按名称安装插件，他们就会收到你的更新。见[通过你自己的市场发布](https://code.claude.com/docs/en/plugins/publish.md#publish-through-your-own-marketplace)。
* **提交到 Anthropic 的目录**：通过审查后，人们可以在 claude.ai 和 Cowork 中添加它，它会通过他们的账户到达 Claude Code。见[提交到 Anthropic 的目录](https://code.claude.com/docs/en/plugins/publish.md#submit-to-anthropics-directory)。

### 插件布局

每一类[组件](https://code.claude.com/docs/en/plugins/components.md)，例如技能、代理、钩子和 MCP 服务器，都放在插件根目录下的固定目录中，插件根目录就是你传给 `--plugin-dir` 的目录。只添加你使用的目录。要逐层浏览一个完整的插件目录并阅读每个文件的作用，请打开[插件浏览器](https://code.claude.com/docs/en/plugins/components.md#explore-the-plugin-directory)。

下表列出大多数插件起初会有的目录，[完整布局](https://code.claude.com/docs/en/plugins/manifest-reference.md#standard-layout)列出了其余目录。

| 位置 | 内容 |
| :- | :- |
| `.claude-plugin/plugin.json` | 清单。当你用 `--plugin-dir` 加载一个插件而它没有清单时，Claude Code 会用它的目录名来命名插件 |
| `skills/` | 每个技能一个 `<name>/SKILL.md` 目录 |
| `commands/` | 扁平的 Markdown 文件，是技能的较早形式。新插件请使用 `skills/` |
| `agents/` | 每个子代理一个 Markdown 文件 |
| `hooks/hooks.json` | 钩子配置：一个顶层 `"hooks"` 键，其值的形状与设置文件中的 `hooks` 相同 |
| `.mcp.json` | MCP 服务器定义 |

> [!WARNING]
>
> 只有 `plugin.json` 放进 `.claude-plugin/`。保存在那里的组件不会被加载。
>
> 插件根目录是插件自己的目录，而不是 `~/.claude/` 本身。保存在 `~/.claude/.mcp.json` 的 `.mcp.json` 不会被加载。

## 不依赖市场进行开发

运行你正在编写的插件不需要[市场](https://code.claude.com/docs/en/plugins/overview.md#get-plugins-from-a-marketplace)。直接从磁盘或 URL 加载它即可：

* [`--plugin-dir`](#load-a-directory-or-archive-for-one-session)：为一个会话加载一个目录或 `.zip` 归档。
* [`--plugin-url`](#fetch-an-archive-from-a-url-for-one-session)：为一个会话从 URL 获取一个 `.zip` 归档。
* [`claude plugin init`](#scaffold-a-plugin-that-loads-every-session)：在 `~/.claude/skills/` 下搭建一个跨会话加载的插件。

如果以不同方式加载的两个插件名称相同，见[名称冲突](https://code.claude.com/docs/en/plugins/loading.md#name-conflicts)了解 Claude Code 保留哪一个。

### 为一个会话加载插件

你可以用三种方式为单个会话加载插件：

* 从磁盘上的目录或 `.zip` 归档通过 `--plugin-dir`
* 通过 `--plugin-url` 从 URL 加载
* 当你不能添加标志时，从环境变量加载

当你在会话期间编辑插件文件时，运行 `/reload-plugins` 加载更改。

#### 从目录或 `.zip` 加载插件

当你从 shell 启动 `claude` 时，把 `--plugin-dir` 和插件的根目录或它的 `.zip` 归档一起传入。重复该标志可加载多个插件：

```bash
claude --plugin-dir ./my-first-plugin --plugin-dir ./other-plugin.zip
```

#### 加载插件文件夹

要从一个位置加载多个插件，传入存放它们的文件夹，例如 `--plugin-dir ./plugins`。加载插件文件夹需要 Claude Code v2.1.265 或更高版本。

如果该文件夹没有 `.claude-plugin/` 目录，且顶层没有插件组件，Claude Code 会将其视为插件文件夹。随后，每个具有 `.claude-plugin/plugin.json` 清单且名称不以 `.` 开头的直接子文件夹都会作为单独的插件加载。文件夹中的其他所有内容都会被跳过，不会报错。如果某个插件未加载，请检查其子文件夹名称和清单。

你也可以传入一个在插件文件夹旁边带有 `.claude-plugin/marketplace.json` 的文件夹。只要该 `.claude-plugin/` 目录中没有 `plugin.json`，插件文件夹仍然会加载。不会从市场文件安装或启用任何内容，因为 Claude Code 不读取它。从这样的文件夹加载插件需要 Claude Code v2.1.281 或更高版本。

在交互式会话中，你也可以在启动后添加和移除该文件夹中的插件：

* 你添加的子文件夹一旦存在清单，就会作为新插件加载，除非其名称以 `.` 开头。
* 当你移除子文件夹时，其插件会卸载。

每次发生这类更改时，会话中都会出现一条消息。如果对话中途加载或卸载插件会使[提示缓存](https://code.claude.com/docs/en/prompt-caching.md#enabling-or-disabling-a-plugin)失效，则改为暂缓该更改，消息会告诉你运行 `/reload-plugins` 来应用它。

#### 从 URL 加载插件

当你从 shell 启动 `claude` 时，把 `--plugin-url` 和 `.zip` 归档的地址一起传入，例如你的 CI 发布的构建产物：

```bash
claude --plugin-url https://example.com/my-first-plugin.zip
```

Claude Code 在启动时下载该归档。要加载多个，请重复该标志，或在一个带引号的参数中传入以空格分隔的 URL。

只把这个标志指向你控制或信任的归档。

如果 Claude Code 无法获取该归档，或归档无效，它会在没有该插件的情况下启动，并记录一个插件加载错误，你可以在 `/plugin` 管理器的 **Errors** 标签页中查看。

#### 从环境变量加载插件

要在无法添加 `--plugin-dir` 标志的会话中加载插件，请改为在 [`CLAUDE_CODE_PLUGIN_DIRS`](https://code.claude.com/docs/en/env-vars#variables) 环境变量中列出它们的绝对路径。Claude Code 加载每个路径的方式与加载 `--plugin-dir` 路径相同。这些插件会与任何通过 `--plugin-dir` 传入的插件一起额外加载。[项目和本地设置不能设置此变量](https://code.claude.com/docs/en/settings-reference.md#variables-claude-code-ignores-in-env)。`CLAUDE_CODE_PLUGIN_DIRS` 需要 Claude Code v2.1.280 或更高版本。

托管设置可以关闭 `--plugin-dir` 和 `CLAUDE_CODE_PLUGIN_DIRS`。见[为一个会话加载插件的标志](https://code.claude.com/docs/en/plugins/cli-reference.md#flags-that-load-a-plugin-for-one-session)。要连同插件所依赖的插件一起测试它，见[在本地测试插件及其依赖](https://code.claude.com/docs/en/plugins/dependencies.md#test-a-plugin-and-its-dependency-locally)。

### 让插件在每个会话中加载

你的个人技能目录是 `~/.claude/skills/`，其中包含 `.claude-plugin/plugin.json` 的文件夹就是一个技能目录插件（skills-directory plugin）。除非你的管理员[阻止了技能目录插件](https://code.claude.com/docs/en/plugins/loading.md#skills-directory-plugins-blocked-by-managed-settings)，否则 Claude Code 会在会话启动时加载每一个这样的插件，不需要标志也不需要安装步骤。`claude plugin init` 可以为你搭建一个。

#### 用 `claude plugin init` 搭建插件

`claude plugin init` 会在 `~/.claude/skills/` 下写入一个入门插件。从你的 shell 搭建一个：

```bash
claude plugin init my-tool
```

该命令创建 `~/.claude/skills/my-tool/`，其中包含 `.claude-plugin/plugin.json` 和一个根 `SKILL.md`。它会打印 `✔ Created plugin "my-tool" at ~/.claude/skills/my-tool`，随后是 `It will auto-load next session as my-tool@skills-dir. Run /reload-plugins to load it now.`

传入 `--with skills` 让 `claude plugin init` 为你在 `skills/` 下搭建一个技能。其他 `--with` 值见[插件命令参考](https://code.claude.com/docs/en/plugins/cli-reference.md#plugin-init)。

#### 为插件的技能命名

`~/.claude/skills/my-tool/SKILL.md` 处的根技能也是一个个人技能，因此你以 `/my-tool` 调用它，而不是 `/my-tool:my-tool`。你在插件内部 `skills/` 下添加的技能会获得插件名称前缀，例如 `/my-tool:example`。

#### 停止加载插件

要停止加载搭建好的插件，请删除其目录，或在 shell 中运行 `claude plugin disable my-tool@skills-dir`，使用 `claude plugin init` 打印的 `my-tool@skills-dir` 名称。在 ID `my-tool@skills-dir` 中，`skills-dir` 所在的位置通常会是市场名称，因为该插件从你的技能目录加载，而不是从市场加载。

#### 通过仓库共享插件

`claude plugin init` 把插件写入你的个人技能目录 `~/.claude/skills/`，这台机器上的所有项目共享该目录。要让一个插件在一个仓库中对所有人加载，请自行在 `<project>/.claude/skills/<name>/` 处创建相同的布局，包括其中的 `.claude-plugin/plugin.json`。关于 Claude Code 加载它的条件，见[通过仓库共享的插件](https://code.claude.com/docs/en/plugins/loading.md#plugins-shared-through-a-repository)。

## 测试与调试

当对插件的更改没有显示出来时，请按顺序执行这些检查。每一项都会告诉你 Claude Code 对该插件做了什么：

1. 在你的 shell 中运行 `claude plugin validate <path>`。它检查清单以及每个技能、代理和命令文件的 frontmatter，并在 `Validation passed` 时以 `0` 退出。添加 `--strict` 也会在出现警告时失败。退出码和目录处理见[插件命令参考](https://code.claude.com/docs/en/plugins/cli-reference.md#plugin-validate)。
2. 在正在运行的会话中，运行 `/reload-plugins` 应用你在磁盘上所做的编辑。它会打印一行带计数的 `Reloaded:`。然后输入技能的 `/plugin-name:skill` 命令，或在 `/plugin` 的 **Installed** 标签页中查找该插件，确认技能已加载。
3. 在同一会话中，运行 `/plugin`。**Installed** 标签页会列出你的插件，并在插件详情中列出 Claude Code 找到的组件。**Errors** 标签页列出加载失败的内容及原因，例如清单中不存在的路径。
4. 回到你的 shell，运行 `claude plugin list`。它以各自的节打印仅会话插件和技能目录插件，并显示 `Status: ✔ loaded` 或加载错误。要包含你正在开发的插件，请在 `plugin list` 之前传入带其路径的 `--plugin-dir`。
5. 如果你的插件位于技能目录中而 `claude plugin list` 不打印它，且那里或 `/plugin` 中也没有错误，见[被托管设置阻止的技能目录插件](https://code.claude.com/docs/en/plugins/loading.md#skills-directory-plugins-blocked-by-managed-settings)。

要检查 MCP 服务器，请在会话中运行 `/mcp` 查看服务器状态。服务器健康时，`/mcp` 会将其列为已连接。如果没有，见[无法启动的 MCP 服务器](https://code.claude.com/docs/en/plugins/troubleshooting.md#invalid-mcp-server-config-for-and-mcp-servers-that-dont-start)。

要检查钩子，按[调试钩子](https://code.claude.com/docs/en/hooks.md#debug-hooks)所述开启调试日志，并触发它匹配的事件。例如，让 Claude 编辑一个文件以触发 `PostToolUse` 钩子。然后阅读调试日志。

接下来的几节介绍你在开发时最可能遇到的失败，[故障排查页面](https://code.claude.com/docs/en/plugins/troubleshooting.md#build-a-plugin)包含每项的完整条目。

### 找不到组件路径

`/plugin` 的 **Errors** 标签页显示 `<component> path not found: <path>`，例如 `commands path not found`。你清单中的组件路径（例如 `commands`、`skills`、`agents` 或 `hooks`）没有指向任何内容。修复路径或创建该目录，然后在会话中运行 `/reload-plugins`。见 [`commands path not found`](https://code.claude.com/docs/en/plugins/troubleshooting#commands-path-not-found)。

### 在市场根目录使用 `--plugin-dir` 不会加载 `plugins/` 下的插件

`--plugin-dir` 接收插件的根目录，即包含 `.claude-plugin/plugin.json` 和 `skills/` 等组件目录的目录。如果你改为指向市场根目录，Claude Code 不会读取 `marketplace.json`，因此 `plugins/` 下的插件不会加载，而且你看不到错误。把该标志指向一个插件的文件夹，或添加该市场。见[故障排查条目](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-dir-loads-a-plugin-with-no-components)。

### 插件已加载但缺少技能

`skills/` 目录位于 `.claude-plugin/` 内，或清单中的 `skills` 条目指向一个文件。把 `skills/` 移到插件根目录，让每个 `skills` 条目指向包含 `SKILL.md` 的目录，然后在会话中运行 `/reload-plugins`。见[插件已加载但缺少技能](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-loads-but-its-skills-are-missing)。

### `userConfig` 对话框从不出现

当你用 `--plugin-dir` 加载插件或在 shell 中运行 `claude plugin install` 时，其 [`userConfig`](https://code.claude.com/docs/en/plugins/components#user-configuration) 选项的对话框不会打开。在插件已加载的情况下，在会话中运行 `/plugin configure <plugin-name>` 打开该对话框。见 [`userConfig` 对话框的故障排查](https://code.claude.com/docs/en/plugins/troubleshooting#the-userconfig-dialog-never-appears)。

### 检查插件是否改变了 Claude 的行为

一个加载无误的插件仍可能无法按你预期的方式引导 Claude。`claude plugin eval` 在你的 shell 中运行，它会分别在有插件和无插件的情况下运行你的测试用例并对差异评分。见[用评估测试插件](https://code.claude.com/docs/en/plugin-evals.md)，从[创建你的第一个评估套件](https://code.claude.com/docs/en/plugin-evals.md#create-your-first-eval-suite)开始。

## 转换已有的 `.claude/` 设置

如果你已经在项目的 `.claude/` 目录下有技能、代理或钩子，你可以把它们移入插件而无需重写。

从项目根目录（包含 `.claude/` 的目录）运行这些步骤中的命令，因为 `cp` 路径是相对于它的。

**1. 创建插件结构**

在 `.claude/` 旁边创建插件目录及其 `.claude-plugin/` 文件夹。之后你可以把插件移到任何地方。

```bash
mkdir -p my-plugin/.claude-plugin
```

创建 `my-plugin/.claude-plugin/plugin.json`：

```json my-plugin/.claude-plugin/plugin.json
{
  "name": "my-plugin",
  "description": "Migrated from standalone configuration",
  "version": "1.0.0"
}
```

**2. 复制已有文件**

把你拥有的每个配置目录复制到插件根目录，对没有的目录跳过对应的命令。

```bash
cp -r .claude/commands my-plugin/
```

```bash
cp -r .claude/agents my-plugin/
```

```bash
cp -r .claude/skills my-plugin/
```

运行 `ls -a my-plugin` 确认你复制的每个目录都出现在 `.claude-plugin` 旁边。

**3. 移动钩子**

如果你在 `.claude/settings.json` 或 `.claude/settings.local.json` 中有钩子，请创建一个 hooks 目录：

```bash
mkdir -p my-plugin/hooks
```

创建 `my-plugin/hooks/hooks.json`，并把设置文件中的 `hooks` 对象复制进去。格式相同。

这个示例展示了形状，其中有一个钩子对 Claude 写入或编辑的每个文件运行 linter。请把示例替换为你自己的 `hooks` 对象。

```json my-plugin/hooks/hooks.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npm run lint:fix -- \"$f\"" }]
      }
    ]
  }
}
```

**4. 测试迁移后的插件**

为一个会话加载该插件：

```bash
claude --plugin-dir ./my-plugin
```

按新名称检查每个组件：

* **技能**：对原先是 `/deploy` 的技能运行 `/my-plugin:deploy`。
* **子代理**：对原先是 `reviewer` 的代理，让 Claude 使用 `my-plugin:reviewer` 代理。
* **钩子**：触发每个钩子匹配的事件。

如果缺少某些内容，请按[测试与调试](#test-and-debug)逐项检查。

当原始文件仍在 `.claude/` 下时，它们会与插件的副本一起保持加载：

* **技能和代理**：插件的技能和代理带有 `my-plugin:` 前缀。`/deploy` 和 `/my-plugin:deploy` 都能用，Claude 会把 `reviewer` 和 `my-plugin:reviewer` 视为两个子代理。
* **钩子**：钩子没有前缀，因此同时存在于设置文件和 `hooks/hooks.json` 中的钩子会在每次其事件触发时运行两次。

在你确认插件正常工作后，从 `.claude/` 中删除原始文件，并从设置文件中移除 `hooks` 对象。

## 下一步

* [插件组件](https://code.claude.com/docs/en/plugins/components.md)：向你的插件添加代理、钩子、MCP 服务器、LSP 服务器和用户配置
* [用评估测试插件](https://code.claude.com/docs/en/plugin-evals.md)：编写评估用例并用 `claude plugin eval` 运行它们，以检查插件多可靠地引导 Claude 的行为
* [发布插件](https://code.claude.com/docs/en/plugins/publish.md)：为它定版本、放入市场并提交审查
* [插件结构与测试](https://claude.com/docs/plugins/build)：同一个插件文件夹可以安装到 claude.ai 和 Cowork。有些组件仅限 Claude Code，[组件支持表](https://claude.com/docs/plugins/platform-support#compare-component-support-by-app)列出了哪些组件在每个界面加载
* [插件清单参考](https://code.claude.com/docs/en/plugins/manifest-reference.md)：每个 `plugin.json` 字段、路径规则和目录
* [技能](https://code.claude.com/docs/en/skills.md)：编写插件提供的技能
* [claude-plugins-official 仓库中 Anthropic 的插件](https://github.com/anthropics/claude-plugins-official/tree/main/plugins)：本页布局的完整可运行示例，例如 `feature-dev` 和 `code-review`
