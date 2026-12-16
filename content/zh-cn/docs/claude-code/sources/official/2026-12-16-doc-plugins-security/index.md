---
title: "文档：插件安全与信任"
linkTitle: "插件安全"
date: 2026-12-16
originalTitle: "Plugin security and trust"
sourceUrl: "https://code.claude.com/docs/en/plugins/security"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档指出安装的 Claude Code 插件可以以用户权限在机器上执行任意代码，且安装插件即启用，除非 manifest 或 marketplace 条目设置 `defaultEnabled: false`。插件可通过 hooks、monitors、mods、MCP/LSP 服务器和 `bin/` 目录运行代码，而 Claude Code 的权限规则与沙箱只覆盖 Claude 发起的工具调用，命令 hook、monitor、MCP/LSP 进程等运行在沙箱之外。marketplace 分为 official、community 和 third-party 三层，官方名称如 `claude-plugins-official`，community 为 `claude-community`、`claude-plugins-community` 和 `healthcare`。文档给出安装前审查步骤：用 `claude plugin marketplace list` 查来源、在 `/plugin` 详情页查看 **Will install**、阅读插件源码中的 `hooks/hooks.json`、`.mcp.json` 和 `bin/`，以及用 `claude plugin details` 打印组件清单。还说明如何卸载不再信任的插件、Claude Code 拒绝不可信来源或完整性校验失败的规则、组织级 managed settings 控制项及遥测中插件名称的记录方式。

**保留理由**：明确插件的信任边界：哪些插件代码在沙箱外以用户权限运行、marketplace 三档命名与来源校验、安装前审查与卸载清理步骤，以及组织控制和遥测脱敏规则。

---

> 在安装插件之前决定是否信任它：从插件能在你机器上做什么，到如何审查它并将其移除。

你安装的 Claude Code 插件可以以你的用户权限在你的机器上执行任意代码。

你从市场（marketplace）安装插件，市场是 Claude Code 获取插件的目录。部分市场名称[保留给 Anthropic 自己的市场](#marketplace-tiers)，其他所有市场均为第三方。市场名称不能告诉你其中每个插件做什么，因此无论插件来自哪个市场，都要[在安装前审查插件](#review-a-plugin-before-you-install)。

如果你正在决定是否安装插件，或在你团队可以使用工具之前负责审查工具，请阅读本页。

> [!NOTE]
>
> 以下情况在其他页面介绍：
>
> * **Claude Code 自身的安全模型**：见[安全](https://code.claude.com/docs/en/security.md)
> * **为组织限制或要求插件**：见[为组织管理插件](https://code.claude.com/docs/en/plugins/org.md)
> * **`security-guidance` 或 `claude-security` 插件**：本页不涉及它们。见 [`security-guidance`](https://code.claude.com/docs/en/security-guidance) 和 [`claude-security`](https://code.claude.com/docs/en/claude-security)

从[插件能做什么](#understand-what-a-plugin-can-do)和[哪些市场属于 Anthropic](#marketplace-tiers)开始，然后[在安装前审查插件](#review-a-plugin-before-you-install)。

## 了解插件能做什么

插件可以携带以你的用户权限在你机器上运行代码的内容，以及作为指令进入 Claude 上下文的内容，因此[在安装前审查插件](#review-a-plugin-before-you-install)。已安装的插件可以执行以下操作：

* **钩子（Hooks）**：插件的[钩子](https://code.claude.com/docs/en/hooks.md)在 Claude Code 生命周期的特定时点作为 shell 命令运行，例如工具调用之前或之后。
* **监视器（Monitors）**：插件的[监视器](https://code.claude.com/docs/en/plugins/components.md#monitors)作为后台 shell 命令运行，Claude Code 会在会话启动时、你重新加载插件时，或某个具名技能首次运行时自行启动它们。
* **Mods**：插件的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)以你的权限在 Claude Code 内部运行 JavaScript。要在安装前列出 mod 做什么，见[决定是否信任 mod](https://code.claude.com/docs/en/plugins/mods/overview.md#decide-whether-to-trust-a-mod)。
* **MCP 和 LSP 服务器**：Claude Code 会连接到已启用插件声明的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)，并把它们的工具提供给 Claude。stdio MCP 服务器作为 Claude Code 在你机器上启动的进程运行。Claude Code 还会启动插件声明的语言服务器。
* **`bin/` 目录**：Claude Code 会把每个已启用插件的 `bin/` 目录加入 Bash 工具 shell 的 `PATH`，这样 Claude 的 Bash 命令可以运行其中的任何可执行文件。Claude 用 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)运行的命令，在[沙箱](https://code.claude.com/docs/en/sandboxing.md)外运行时会把这些目录加入其 `PATH`，在沙箱内运行时则不会。
* **技能、命令和智能体（agents）**：这些作为指令进入 Claude 的上下文，因此会影响 Claude 用它已有的工具做什么。
* **更新**：当你安装插件的市场开启自动更新时，Claude Code 会在后台更新该插件，因此你审查过的文件可能在磁盘上发生变化。[自动更新时间](https://code.claude.com/docs/en/plugins/loading.md#when-auto-update-runs)说明了时机。要按市场开启或关闭自动更新，见[保持插件更新](https://code.claude.com/docs/en/plugins/install.md#keep-plugins-updated)。

Claude Code 的[权限规则](https://code.claude.com/docs/en/permissions.md)和[沙箱](https://code.claude.com/docs/en/sandboxing.md)覆盖 Claude 发起的工具调用，而不覆盖插件自行运行的代码：

* **钩子、监视器和服务器进程**：命令钩子和监视器是以你的完整用户权限运行的 shell 命令。Claude Code 在沙箱外运行钩子、监视器、MCP 服务器、LSP 服务器以及 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md#what-a-mod-can-reach)启动的进程。
* **Claude 的工具调用**：对插件某个 MCP 工具的调用，以及运行插件 `bin/` 中可执行文件的 Bash 命令，都是工具调用，因此你的权限规则适用于它们。mod 能对工具调用做什么，见[决定是否信任 mod](https://code.claude.com/docs/en/plugins/mods/overview.md#decide-whether-to-trust-a-mod)。

安装插件也会启用它，除非其 manifest 或市场条目设置了 [`defaultEnabled: false`](https://code.claude.com/docs/en/plugins/install#choose-an-install-scope) 且你没有自行启用它。

要移除不再信任的插件，见[移除不再信任的插件](#remove-a-plugin-you-no-longer-trust)。

## 按名称识别 Anthropic 的市场

市场名称将它归入三个层级之一：官方（official）、社区（community）或第三方（third-party）。对于来自 `github.com/anthropics/` 仓库的市场，Claude Code 接受官方和社区名称。由同事或你的组织发布的市场属于第三方。

下表列出每个层级包含哪些名称：

| 层级 | 哪些市场 |
| :- | :- |
| 官方 | [官方市场名称](#official-marketplace-names)，例如 `claude-plugins-official` |
| 社区 | `claude-community`、`claude-plugins-community` 和 `healthcare` |
| 第三方 | 其他所有市场 |

当 `claude-community` 目录把插件固定到某个提交 SHA 时（它几乎对每个条目都这样做），Claude Code 会拒绝安装不同的提交。

### 官方市场名称

这些市场名称组成官方层级：

* `claude-plugins-official`
* `claude-code-marketplace`
* `claude-code-plugins`
* `anthropic-marketplace`
* `anthropic-plugins`
* `agent-skills`
* `anthropic-agent-skills`
* `life-sciences`
* `knowledge-work-plugins`
* `claude-for-legal`
* `claude-for-financial-services`
* `financial-services-plugins`
* `first-party-plugins`
* `claude-tag-plugins`

要浏览官方市场或从已弃用的市场迁移，见 [Anthropic 的市场](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md)。

## 在安装前审查插件

在安装插件之前，查看它添加了什么以及它来自哪里。

**1. 检查市场的来源**

在你的 shell 中运行 `claude plugin marketplace list`，打印每个市场被添加时的来源，例如 GitHub 仓库或目录。

**2. 阅读详情窗格**

在 Claude Code 会话中运行 `/plugin` 并选择该插件。详情窗格显示一个 **将安装（Will install）** 部分，列出插件的命令、智能体、技能、钩子以及 MCP 和 LSP 服务器。对于 Anthropic 没有已发布组件数据的插件，该部分显示市场条目声明的信息，或一条提示：对于存储在市场上的插件是 `Components will be discovered at installation`，对于从其他地方获取的插件是 `Component summary not available for remote plugin`。

**3. 阅读插件的源代码**

在详情窗格中，在安装选项下方选择 **打开主页** 或 **在 GitHub 上查看**。如果窗格两者都不提供，打开你在第一步找到的市场仓库。在那里找到插件的目录。**将安装** 部分显示存在钩子但不显示它运行什么，因此请阅读插件目录中的这些文件：

* **`hooks/hooks.json`**：每个钩子运行的命令
* **`.mcp.json`**：每个服务器的命令或 URL
* **`bin/`**：该目录中的每个文件

**4. 列出插件包含的内容**

克隆包含插件目录的仓库，然后在 shell 中运行 `claude --plugin-dir <plugin directory> plugin details <plugin name>`，查看 Claude Code 在其中找到什么。该命令读取插件文件而不启动会话，并打印 `Component inventory`，列出插件的技能和命令、智能体、钩子及其事件，以及 MCP 和 LSP 服务器。

安装插件后，在 shell 中运行 `claude plugin details <plugin name>`，为安装在 `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` 下的副本打印相同的 `Component inventory`。

### 移除不再信任的插件

在你的 shell 中运行 [`claude plugin uninstall <plugin>`](https://code.claude.com/docs/en/plugins/cli-reference#plugin-uninstall)，并带上你安装时使用的 `--scope`。添加 `--prune` 还会移除没有剩余插件需要的自动安装[依赖](https://code.claude.com/docs/en/plugins/dependencies.md)。然后重启任何仍运行该插件的已打开会话，并检查卸载移除了什么、留下了什么：

* **持久化数据**：默认情况下，当那是插件安装的最后一个作用域时，卸载也会删除插件的持久化数据目录。`--keep-data` 以及它保留的其他情况见[插件卸载](https://code.claude.com/docs/en/plugins/cli-reference.md#plugin-uninstall)。
* **缓存文件**：插件的文件会在磁盘上 `~/.claude/plugins/cache/` 下保留 14 天，之后由[后台清理移除它们](https://code.claude.com/docs/en/plugins/loading.md#cleanup-of-previous-versions)。在你卸载最后一个插件后，孤立目录会一直保留到你安装另一个插件。要立即删除文件，请自行移除 `~/.claude/plugins/cache/<marketplace>/<plugin>/` 下的插件目录。
* **市场**：如果你也不信任市场的所有者，[移除该市场](https://code.claude.com/docs/en/plugins/install.md#manage-marketplaces)。

## 识别 Claude Code 何时拒绝或警告

你从 `/plugin` 的 **发现（Discover）** 或 **市场（Marketplaces）** 标签页打开的详情窗格，会为每个插件显示相同的信任警告。在[不可信的市场来源与完整性校验失败](#untrusted-marketplace-sources-and-failed-integrity-checks)中列出的情况，Claude Code 会拒绝而不是警告。

### 安装前的信任警告

无论插件来自哪个市场，警告内容都相同：

```text
Plugins can run code on your computer, with access to your files and shell. Make sure you trust a plugin before installing, updating, or using it. Anthropic does not control what MCP servers, files, or other software are included in plugins and cannot verify that they will work as intended or that they won't change. See each plugin's homepage for more information.
```

如果你的组织在[托管设置](https://code.claude.com/docs/en/plugins/org.md)中设置了 `pluginTrustMessage`，Claude Code 会把该文本追加到警告中。

### 不可信的市场来源与完整性校验失败

在以下情况中，Claude Code 会拒绝加载市场或拒绝安装插件，每种情况都有自己的错误消息：

* **不可信的市场来源**：当市场使用官方或社区名称，但其来源位于 `github.com/anthropics/` 之外时，Claude Code 会停止加载该市场以及你从中安装的插件。错误为 [Marketplace is registered from an untrusted source](https://code.claude.com/docs/en/errors.md#marketplace-is-registered-from-an-untrusted-source)。
* **归档完整性**：当市场条目把 [`archive` 来源](https://code.claude.com/docs/en/plugins/marketplace-reference#archive-plugin-source)固定到某个 `sha256` 摘要，而下载文件的摘要与之不匹配时，Claude Code 会拒绝安装。错误为 [Plugin archive integrity check failed](https://code.claude.com/docs/en/errors.md#plugin-archive-integrity-check-failed)。

`sha256` 固定与社区目录的提交 SHA 固定是分开的，后者选择要检出的 git 提交。

## 为组织强制插件控制

通过[托管设置](https://code.claude.com/docs/en/plugins/org.md)，管理员可以强制执行以下插件控制：

* 允许列表或阻止列表市场来源
* 强制启用插件
* 关闭 `--plugin-dir` 和 `--plugin-url` 标志以及 `CLAUDE_CODE_PLUGIN_DIRS` 变量
* 将钩子限制为来自托管设置和强制启用插件的钩子
* 使用 [`syncClaudeAiPlugins`](https://code.claude.com/docs/en/plugins/org#control-matrix)，阻止成员 claude.ai 账户中的插件在终端会话中加载

[控制矩阵](https://code.claude.com/docs/en/plugins/org.md#control-matrix)说明每个键覆盖什么和不覆盖什么。

## 在遥测中查找插件

如果你的组织把 Claude Code 的 [OpenTelemetry 事件](https://code.claude.com/docs/en/monitoring-usage.md)导出到自己的后端，[市场层级](#marketplace-tiers)决定哪些插件名称出现在那里：

* **[插件加载事件](https://code.claude.com/docs/en/monitoring-usage.md#plugin-loaded-event)**：该事件按原样报告官方层级的插件和市场名称。对于社区和第三方层级，除非你设置 `OTEL_LOG_TOOL_DETAILS=1`，`plugin.name` 和 `marketplace.name` 都是字面字符串 `third-party`。
* **插件作用域**：加载事件的 `plugin.scope` 仍报告插件来自哪里，例如由托管设置启用的插件为 `org`，其他任何第三方插件为 `user-local`。[插件加载事件](https://code.claude.com/docs/en/monitoring-usage.md#plugin-loaded-event)列出了每个值。
* **[插件安装事件](https://code.claude.com/docs/en/monitoring-usage.md#plugin-installed-event)**：除非你设置 `OTEL_LOG_TOOL_DETAILS=1`，该事件对非官方插件省略名称字段，而不是报告 `third-party`。
* **[Claude Code Analytics API](https://platform.claude.com/docs/en/api/admin/analytics/plugins/list)**：Claude Code 按名称报告官方和社区层级的插件，并把其他所有插件报告为 `third-party`。

## 后续步骤

* [为组织管理插件](https://code.claude.com/docs/en/plugins/org.md)：限制用户可以从哪些市场安装，并强制要求你信任的市场
* [安装和管理插件](https://code.claude.com/docs/en/plugins/install.md)：在你选择作用域之前审查插件的详情窗格
* [Anthropic 的市场](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md)：哪些市场名称属于 Anthropic
* [安全](https://code.claude.com/docs/en/security.md)：Claude Code 自身的安全模型
