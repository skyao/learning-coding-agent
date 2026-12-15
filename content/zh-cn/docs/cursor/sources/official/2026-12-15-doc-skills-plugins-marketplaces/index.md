---
title: "Skills、Plugins 与 Marketplaces（Terminal UI）"
linkTitle: "Skills 与插件"
date: 2026-12-15
originalTitle: "Skills, plugins & marketplaces"
sourceUrl: "https://docs.grok.com/build/features/skills-plugins-marketplaces"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Skills 是包含 Markdown 指令、脚本和资源的可复用文件夹，Grok 从 `./.grok/skills/`、`~/.grok/skills/`、已启用插件的 `skills/` 目录和 `[skills] paths` 发现，用户可调用的技能也会成为斜杠命令。`SKILL.md` 以 YAML frontmatter 开头，支持 `name`、`description`、`when-to-use`、`paths`、`allowed-tools`、`argument-hint`、`user-invocable`、`disable-model-invocation` 与 `metadata` 等字段。插件为 Grok 增加技能、agent、hooks、MCP 与 LSP 服务器，市场来源配置在 `[[marketplace.sources]]`，TUI 可用 `/plugins`、`/hooks`、`/skills` 或 `/mcps` 打开统一扩展弹窗。Grok 还声称与 Claude Code 零配置兼容，会读取 Claude Code 的市场、插件、技能、MCP、agent、hooks 与 `CLAUDE.md`，同时读取 `AGENTS.md` 系列和 `~/.agents/skills/`、`~/.agents/commands/`。

**保留理由**：集中说明技能发现与 SKILL.md frontmatter 字段、插件/hooks/市场来源及与 Claude Code 和 AGENTS.md 的兼容范围。

---

Skills、Plugins 与 Marketplaces

本页介绍的是 Terminal UI。关于 Agents Window，请参见 [Agents Window 中的技能（Skills）](/build/agents-window/skills)。

## 技能（Skills）

技能（skills）是包含 Markdown 指令、脚本文件和资源的可复用文件夹，供智能体使用。

Grok 从以下位置发现技能：

* `./.grok/skills/`（向上逐级查找至仓库根目录）
* `~/.grok/skills/`
* 任何已启用插件的 `skills/` 目录
* `~/.grok/config.toml` 中 `[skills] paths` 下的额外路径

用户可调用的技能还会显示为斜杠命令（slash commands），例如 `/<skill-name>`。

`SKILL.md` 以 YAML frontmatter 开头。多余的键会被忽略。

| 字段 | 描述 |
| ----- | ----------- |
| `name` | 标识符。省略时使用目录名。 |
| `description` | 它的作用以及何时使用。省略时使用正文第一段。 |
| `when-to-use` | 额外的触发短语。别名：`when_to_use`。 |
| `paths` | Gitignore 通配符模式（glob）。在触及匹配的文件之前保持隐藏。 |
| `allowed-tools` | 不授予也不限制工具。接受 YAML 列表或以逗号/空格分隔的字符串。 |
| `argument-hint` | 斜杠命令的自动补全提示。 |
| `user-invocable` | 显示为斜杠命令。默认 `true`。设为 `false` 会对你和模型都隐藏。只有字面量 `true` 才算数；`yes` 视为 false。 |
| `disable-model-invocation` | 仅作为斜杠命令；不自动调用。默认 `false`。 |
| `metadata` | 字符串映射。`author` 和 `short-description` 会显示在 UI 中。 |

Grok 接受 `model`、`effort`、`license` 和 `compatibility`，但不会应用它们。

## 插件

插件（plugins）为 Grok 增加额外的技能、智能体、钩子（hooks）、MCP 服务器和 LSP 服务器。

Grok 从以下位置加载插件：

* `./.grok/plugins/`
* `~/.grok/plugins/`
* 通过市场（marketplace）安装的，位于 `~/.grok/plugins/marketplaces/` 下
* `~/.grok/config.toml` 中 `[plugins] paths` 下的额外路径
* CLI 上的 `--plugin-dir <PATH>`

在 TUI 中通过同一个扩展弹窗（extensions modal）管理插件、钩子、技能和 MCP 服务器——用 `/plugins`、`/hooks`、`/skills` 或 `/mcps` 中任意一个命令打开它。

## 钩子

钩子在工具和会话的生命周期事件上运行脚本，例如在工具调用之前或之后。

Grok 从以下位置发现钩子：

* `~/.grok/hooks/`（额外根目录通过 `~/.grok/hooks-paths` 指定）
* 项目中的 `.grok/hooks/`（需要 `/hooks-trust`）
* 已启用的插件

插件钩子的环境中还会提供 `GROK_PLUGIN_ROOT` 和 `GROK_PLUGIN_DATA`。关于事件、JSON 格式和脚本约定，请参见 [钩子（Hooks）](/build/features/hooks)。

## 市场

TUI 包含一个市场（Marketplace）标签页，用于浏览已配置来源中的插件并进行安装。

市场来源来自 `~/.grok/config.toml` 中的 `[[marketplace.sources]]` 以及 `~/.grok/plugins/known_marketplaces.json`。

## 子智能体

子智能体（subagents）会派生独立的子会话，以并行处理任务。类型和 persona 见 [子智能体](/build/features/subagents)。

## 与 Claude Code 的兼容性

Grok 与 Claude Code 完全兼容，无需任何配置。

Grok 会自动读取 Claude Code 的市场、插件、技能、MCP、智能体、钩子和指令文件（`CLAUDE.md`、`Claude.md`、`CLAUDE.local.md` 以及 `.claude/rules/`），同时读取 `.grok/`。无需额外设置。

## 与 Agents.md 的兼容性

Grok 还会读取 `AGENTS.md` 指令文件家族（`AGENTS.md`、`Agents.md`、`AGENT.md`），从当前工作目录（cwd）向上逐级查找至仓库根目录——参见 [AGENTS.md](/build/features/project-rules)——并从以下位置发现用户级技能和命令：

* `~/.agents/skills/`
* `~/.agents/commands/`
