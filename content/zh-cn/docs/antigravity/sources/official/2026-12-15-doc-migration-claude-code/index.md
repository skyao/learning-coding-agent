---
title: "从 Claude Code 迁移配置"
linkTitle: "从 Claude Code 迁移"
date: 2026-12-15
originalTitle: "Migrate from Claude Code"
sourceUrl: "https://antigravity.google/docs/migration/claude-code/"
altUrls: ["https://antigravity.google/docs/migration/claude-code.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity App 内置的 `migrate-agent-settings` 技能可将 Claude Code 的 MCP 服务器、skills、slash commands、自定义 subagent 和 `CLAUDE.md` 指令导入到 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件中，不修改也不删除现有 `~/.claude/` 文件，插件可随时禁用或卸载。`~/.claude/plugins/` 下的插件需用可选 CLI 命令 `agy plugin import claude` 导入。Hooks、`settings.json` 中的权限、旧版 SSE MCP 服务器和超过 24 KB 的指令文件不会自动迁移，`CLAUDE.md` 按 24 KB 规则文件上限处理。名称冲突的 MCP 服务器或子 agent 会加上 `claude-` 前缀。

**保留理由**：给出官方迁移工具的导入范围、目录映射与不可自动迁移项，并明确 24 KB 规则文件上限和可逆插件机制，是评估从 Claude Code 切换成本的直接依据。

---

从 Claude Code 迁移

适用平台：Antigravity App、Antigravity CLI

直接在 **Antigravity App** 中导入你的 Claude Code MCP 服务器、技能（skills）、斜杠命令（slash commands）、自定义子智能体（subagents）和 `CLAUDE.md` 指令——无需使用 CLI 命令。如果你还在 `~/.claude/plugins/` 下安装了 Claude Code 插件，也可以通过一条 CLI 命令选择性地导入它们。

可逆且无破坏性

Antigravity 会把导入的设置写入 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件，并且绝不会编辑或删除你现有的 `~/.claude/` 文件。你可以随时禁用或删除该插件，而不会影响设置的其他部分。

## 在 Antigravity App 中导入

最快速的迁移方式就是直接在 **Antigravity App** 中操作——无需终端命令，也无需手动复制文件。

1. **开始导入**

    打开 **Antigravity App**，通过以下三种方式之一触发内置迁移：

    * **从主页开始**：如果你在[上手引导（onboarding）](https://antigravity.google/docs/getting-started)中选择了 **Software Engineering**，请点击输入框上方的 **Bring over my setup from other Agentic Developer Tools**。

    * **内置技能**：在任意对话中输入 `/migrate-agent-settings` 来运行内置迁移[技能](https://antigravity.google/docs/skills)。

    * **自然语言**：直接向智能体提出请求：

        ```prompt
        Import my setup from Claude Code into Antigravity.
        ```

2. **确认要导入的内容**

    智能体会扫描你的 Claude Code 路径（以及当前打开工作区的 `.mcp.json`，如果有打开的工作区），并按类别分组呈现摘要，同时说明将跳过哪些内容及原因。它绝不会在聊天中打印密钥值，例如 API 密钥、令牌（token）或 `Authorization` 请求头。

    在写入任何文件之前，请确认：

    * 是导入全部内容，还是排除特定条目（例如仅限工作区的 MCP 服务器，否则它们会在新插件中全局生效）。
    * 新插件的名称（默认为 `migrated-settings`）。
3. **完成并配置 MCP 变量**

    Antigravity 会创建 `~/.gemini/config/plugins/<plugin-name>/`，其中包含 `plugin.json`、`mcp_config.json`、`skills/`、`agents/` 和 `rules/`，验证其中的 JSON 文件，并为你提供一个指向 **Customizations** 中该插件的直达链接。

    * 如果没有 MCP 服务器声明 `variables`，插件会自动加载，其技能、规则、智能体和 MCP 服务器将在你下一个回合准备就绪。
    * 如果任何服务器在其 `variables` 列表中声明了 `${VAR}` 占位符，插件启动时处于**禁用**状态。打开插件页面，填写所需的值，然后开启插件。

* * *

## 自动迁移的内容

**Antigravity App** 内置的 `migrate-agent-settings` [技能](https://antigravity.google/docs/skills)会把以下所有内容导入 `~/.gemini/config/plugins/<name>/`（已安装的 `~/.claude/plugins/` 除外，它们使用 CLI 导入）：

| Claude Code 来源 | 插件中的目标位置 | 导入方式 |
| --- | --- | --- |
| `~/.claude.json`（`mcpServers`） | `mcp_config.json` | **Antigravity App**（内置技能） |
| `<workspace>/.mcp.json` | `mcp_config.json` | **Antigravity App**（内置技能） |
| `~/.claude/skills/*/SKILL.md` | `skills/<skill>/SKILL.md` | **Antigravity App**（内置技能） |
| `~/.claude/commands/*.md` | `skills/<cmd>/SKILL.md` | **Antigravity App**（内置技能） |
| `~/.claude/agents/*.md` | `agents/<agent>.md` | **Antigravity App**（内置技能） |
| `~/.claude/CLAUDE.md` | `rules/claude.md` | **Antigravity App**（内置技能） |
| `~/.claude/plugins/` _（可选）_ | `~/.gemini/config/plugins/<plugin-name>/` | **Antigravity CLI**（`agy plugin import claude`） |

### Claude Code 文件如何转换

* **技能（`~/.claude/skills/*/SKILL.md`）**：完整复制，包括 `scripts/` 和 `references/`。由于 Antigravity 要求每个 `SKILL.md` 都必须有 `name` 和 `description` 的 YAML frontmatter，迁移会自动补全缺失的 frontmatter。

* **斜杠命令（`~/.claude/commands/*.md`）**：转换为以各文件命名的技能，这样你仍可使用 `/<name>` 调用它们。`$ARGUMENTS` 和 `$1` 等占位符会被改写为自然语言指令。

* **子智能体（`~/.claude/agents/*.md`）**：保留系统提示词（system prompt）正文，设置 `subagent: true` 和 `mainAgent: false`，丢弃 `model` 和 `color`，并将 Claude Code 的工具授权映射到 Antigravity 的原生工具：

    | Claude Code 工具 | Antigravity 工具 |
    | --- | --- |
    | `Read`、`Glob`、`Grep` | `read_file` |
    | `Edit`、`MultiEdit` | `edit_file` |
    | `Write` | `write_file` |
    | `Bash` | `run_command`、`manage_task` |
    | `WebSearch`、`WebFetch` | `search_web` |

* **全局指令（`~/.claude/CLAUDE.md`）**：转换为带有 `trigger: always_on` 的 `rules/claude.md`。仅适用于 Claude Code 的工具专属行会被移除，并在最终摘要中报告。

* **名称冲突**：如果导入的 MCP 服务器或子智能体与现有的 Antigravity 服务器或内置智能体（`self`、`browser`、`research`、`deepagent`、`review-agent`）冲突，Antigravity 会为它加上 `claude-` 前缀（例如 `claude-github` 或 `claude-reviewer`）。


* * *

## 通过 CLI 导入插件（可选）

只有当你在 `~/.claude/plugins/` 下安装了 Claude Code 插件（包括记录在 `~/.claude/plugins/installed_plugins.json` 中的用户级市场安装项）时，才需要执行这一步。上面提到的其他所有内容都已由 **Antigravity App** 处理。

```bash
# Import all enabled user-scope Claude Code plugins
agy plugin import claude

# Verify imported plugins and component counts
agy plugin list
```

下面的演示会从 `~/.claude/plugins/` 导入 `release-tools` 插件，用 `agy plugin list` 验证转换后的技能和 MCP 服务器，然后启动 `agy`，从斜杠命令菜单调用导入的 `/release-tools:deploy-check` 技能：

端到端 CLI 演示：检查 ~/.claude/plugins/release-tools，用 agy plugin import claude 导入，查看 agy plugin list，并在 agy 中调用 /release-tools:deploy-check。

### CLI 导入选项

```bash
# Import a single local Claude Code plugin directory
agy plugin import /path/to/my-claude-plugin

# Re-import plugins that were already imported earlier
agy plugin import claude --force

# Import from both Claude Code and Gemini CLI in one command
agy plugin import
```

导入 Claude Code 插件时，`agy plugin import claude` 会自动：

* 将 `.claude-plugin/plugin.json` 转换为原生的 `plugin.json` 清单。
* 复制 `skills/` 以及清单的 `skills` 字段中列出的任何额外技能文件夹。
* 将 `commands/*.md` 转换为 Antigravity 技能。
* 迁移 `.mcp.json` 服务器定义并解析 `${CLAUDE_PLUGIN_ROOT}` 路径。
* 将受支持的钩子事件（hook events）和工具匹配器转换为 `hooks.json`。

注意

`agy plugin import claude` 会导入 `~/.claude/plugins/` 下已启用的**用户级**安装项和顶层目录。项目级和本地级安装项会被跳过，因为导入的 Antigravity 插件会应用于所有工作区；如果你想把某个插件全局导入，请直接传入该插件的目录路径。

* * *

## 不会自动迁移的内容

有些 Claude Code 设置与 Antigravity 的模型差异足够大，因此会有意跳过，并在迁移摘要中报告：

* **`~/.claude/settings.json` 中的钩子和权限**：Claude Code 的工具名称和允许列表语法与 Antigravity 不同。请使用[生命周期钩子（Lifecycle hooks）](https://antigravity.google/docs/hooks)和[权限（Permissions）](https://antigravity.google/docs/permissions)直接配置这些内容。
* **旧版 SSE MCP 服务器**：使用 `"type": "sse"` 或不带 Streamable HTTP 的旧版 `/sse` 端点的服务器会被标记出来，而不是原样复制。请切换到该服务器的 Streamable HTTP URL，或用 stdio 桥接 `npx -y mcp-remote <url>` 将其包装。
* **超过 24 KB 的指令文件**：每个 Antigravity 规则文件有 24 KB 的限制。如果你的 `CLAUDE.md` 超过 24 KB，智能体会报告这一情况，而不是静默截断，以便你将其拆分为更聚焦的规则或技能。

* * *

## 禁用或还原迁移

由于所有迁移项目都位于 `~/.gemini/config/plugins/<plugin-name>/` 内，还原只需一个操作：

* **Antigravity App**：打开 **Customizations** > **Installed**，选择你迁移的插件（例如 `migrated-settings`），然后将其关闭或卸载。
* **Antigravity CLI**：运行 `agy plugin disable <plugin-name>` 将其暂停，或运行 `agy plugin uninstall <plugin-name>` 将其彻底移除。

## 相关文档

* **[从 Codex 迁移（Migrate from Codex）](https://antigravity.google/docs/migration/codex)**：引入 Codex 的 `config.toml` MCP 服务器、技能、提示词和 `AGENTS.md`。
* **[从 Cursor 迁移（Migrate from Cursor）](https://antigravity.google/docs/migration/cursor)**：转换 Cursor 的 `.mdc` 规则和 `mcp.json` 配置。
* **[从 Gemini CLI 迁移（Migrate from Gemini CLI）](https://antigravity.google/docs/cli/gcli-migration)**：导入 Gemini CLI 扩展、技能和 MCP 服务器。
* **[插件（Plugins）](https://antigravity.google/docs/plugins)**：安装、检查、启用、禁用和验证 Antigravity 插件。
* **[智能体技能（Agent skills）](https://antigravity.google/docs/skills)**、**[MCP](https://antigravity.google/docs/mcp)** 和 **[规则（Rules）](https://antigravity.google/docs/rules)**：了解 Antigravity 如何发现和加载自定义配置。
