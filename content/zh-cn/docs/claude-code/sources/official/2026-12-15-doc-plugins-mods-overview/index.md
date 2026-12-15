---
title: "文档：Mods 概览"
linkTitle: "Mods 概览"
date: 2026-12-15
originalTitle: "Mods overview"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：mod 是在 Claude Code 进程内运行的插件，由 JavaScript 或 TypeScript 事件处理器（hooks）组成，可在工具调用、提交提示词或界面绘制等事件发生时观察、改写或接管事件。mod 能绘制界面面板、介入工具调用或请求、添加无需 Claude 轮次即刻执行的 /command，并让同一文件中的 hooks 共享数据。Mods 默认开启，终端需 Claude Code v2.1.287 或更高版本，Desktop app 从 v2.1.286 起可用，但不适用于 Desktop 的 WSL 或 SSH 会话。安装命令为 /plugin install token-chart@your-org 或 claude plugin install token-chart@your-org，可在安装前用 claude plugin validate 列出 hooks 和 calls；mod 以用户权限运行且不受沙箱隔离，官方建议只安装信任来源的 mod。

**保留理由**：说明 mod 的定位与可做的事、安装和信任检查、启用/关闭方式、运行平台与版本要求，并列出内置 mod 以及与 settings hooks、skills、MCP server 的对比。

---

Mods 概览

> 使用 mod 为 Claude Code 添加面板（pane）、命令和工具调用规则。了解 mod 能做什么、如何制作或安装 mod，以及 mod 在哪些环境中运行。

mod 是一种改变 Claude Code 外观和行为的[插件](https://code.claude.com/docs/en/plugins/overview.md)。它由 JavaScript 或 TypeScript 事件处理函数组成：当事件发生时（例如工具调用、提交提示词，或界面某个部分正在绘制），Claude Code 会调用处理函数，处理函数可以观察事件、修改事件或接管事件。你可以使用 mod 为 Claude Code 添加自己的功能，例如一个在每次请求后以图表显示上下文填充程度的面板。mod 中的文件及完整示例见 [mod 如何工作](#how-a-mod-works)。

> [!NOTE]
>
> Claude Code 现有的 [hooks](https://code.claude.com/docs/en/hooks.md) 也会在事件发生时运行，形式是你在设置文件中配置的 shell 命令、HTTP 请求或提示词。而 mod 的处理函数是在 Claude Code 内部运行的函数。Claude Code 把两种都称为 hook：在这些页面中，「hook」指 mod 的处理函数，设置文件中的那类称为「settings hook」（设置 hook）。

## mod 能做什么

设置 hook、skills、状态行和 MCP 服务器从 Claude Code 外部工作：它们各自运行脚本，或向 Claude 提供文本或工具。mod 在 Claude Code 内部运行，因此能做它们做不到的事：

* **绘制可用的界面**：对话记录旁边的面板或提示词上方的条带，带有标签页、按钮和文本字段。见[在界面中绘制](https://code.claude.com/docs/en/plugins/mods/interface.md)。
* **重绘 Claude Code 的界面**：替换或重新设计 Claude Code 自己绘制的部分，例如工具调用的行或旋转指示器（spinner）。见[更改 Claude Code 已有的绘制内容](https://code.claude.com/docs/en/plugins/mods/interface.md#change-what-claude-code-already-draws)。
* **介入工具调用或请求**：例如，在询问用户问题时暂停一次工具调用，不运行工具就回答它，或将一个请求发送给不同的模型。见[保护或更改工具调用](https://code.claude.com/docs/en/plugins/mods/events.md#guard-or-change-a-tool-call)和[跟踪一个回合](https://code.claude.com/docs/en/plugins/mods/events.md#follow-a-turn)。
* **在命令上运行自己的代码**：一个立即运行你的函数的 `/command`，不需要 Claude 回合，即使 Claude 正在工作也可以运行。见[添加命令或工具](https://code.claude.com/docs/en/plugins/mods/api.md#add-a-command-or-a-tool)。
* **在 hook 之间共享数据**：mod 的各个 hook 共享其文件中的变量，因此一个 hook 记录的内容另一个 hook 可以显示。例如，一个 hook 可以统计工具调用次数，另一个在旋转指示器旁显示该计数；或一个 hook 读取每个请求的 token 用量，另一个在面板中将其绘成图表。见[响应事件](https://code.claude.com/docs/en/plugins/mods/events.md)。

mod 可在 Claude Code CLI、Claude Desktop 应用的 Code 标签页和 VS Code 扩展中使用。它们在别处的行为（例如在 `claude -p` 和云会话中）见 [mod 在哪里运行](#where-mods-run)。如果设置 hook、skill 或 MCP 服务器已经满足你的需要，在编写 mod 之前先[比较它们](#compare-mods-settings-hooks-skills-and-mcp-servers)。要为组织管理 mod，见[为组织管理 mod](https://code.claude.com/docs/en/plugins/mods/admin.md)。

## 获取 mod

你可以使用已有的 mod、制作一个，或安装一个：

* **使用已有的 mod**：Claude Code 自身的一些功能就是 mod，例如 `/diff`。见 [Claude Code 内置的 mod](#mods-built-into-claude-code)。
* **制作一个**：在 Claude Code 会话中描述你想要什么，Claude 会编写 mod。见[让 Claude 编写 mod](https://code.claude.com/docs/en/plugins/mods/create.md#ask-claude-for-a-mod)。要了解 mod 的代码如何工作，[自己编写一个](https://code.claude.com/docs/en/plugins/mods/create.md#write-a-mod-yourself)。
* **安装一个**：见[安装或更新 mod](#install-or-update-a-mod)，或[试用示例 mod](#try-a-sample-mod)

### 安装或更新 mod

> [!WARNING]
>
> mod 是以你的权限运行的代码。它可以读写你的文件、启动进程并发起网络请求。只从你信任的作者和市场安装 mod。见[判断是否信任 mod](#decide-whether-to-trust-a-mod)。

mod 作为插件从市场安装。给出插件名称、一个 `@` 以及市场名称。以下示例从名为 `your-org` 的市场安装名为 `token-chart` 的插件：

* 在 Claude Code 会话中，运行 `/plugin install token-chart@your-org`。
* 在你的 shell 中，运行 `claude plugin install token-chart@your-org`。

[安装插件](https://code.claude.com/docs/en/plugins/install.md)涵盖市场、作用域、VS Code 扩展和 Desktop 应用，以及[保持插件更新](https://code.claude.com/docs/en/plugins/install.md#keep-plugins-updated)。

如果在会话打开期间从 shell 安装或更新 mod，请在该会话中运行 `/reload-plugins` 来加载它。

### 试用示例 mod

Anthropic 在 [`claude-code-playground` 仓库的 `claude-code/mods` 目录](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods)中分享示例 mod。每个都是完整的插件，其 README 说明了它是如何构建的。该仓库按原样分享它们，不提供支持。

* [`token-weather`](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/token-weather)：在提示词上方绘制上下文窗口的预测
* [`blast-radius`](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/blast-radius)：暂停有风险的 shell 命令（例如 `rm -rf` 或强制推送），展示它会造成的更改，并提供继续或取消按钮
* [`replay-theater`](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/replay-theater)：添加 `/replay` 命令，逐步回放 Claude 在上一回合所做的文件编辑

示例 mod 以你的权限运行。要在加载前查看它的作用，[列出它的 hooks 和 calls](#list-what-a-mod-does-before-you-install-one)。

要试用一个，克隆仓库并用 `--plugin-dir` [为单个会话加载 mod 的目录](https://code.claude.com/docs/en/plugins/create.md#load-a-directory-or-archive-for-one-session)。要确认 mod 已加载，[查看会话加载了哪些 mod](#see-which-mods-a-session-loaded)。

要保留一个，[将克隆中的 `claude-code/mods` 目录添加为市场](https://code.claude.com/docs/en/plugins/install#add-a-marketplace)，然后从 `claude-code-playground-mods` 安装该 mod。市场指向你的克隆，因此如果你移动或删除它，mod 就会停止加载。

## 判断是否信任 mod

mod 是在 Claude Code 内部以你的权限运行的代码。只从你信任的作者和[市场](https://code.claude.com/docs/en/plugins/security.md)安装 mod。

### mod 可以触及什么

mod 以你的权限运行，因此在安装前要了解它能访问什么。一旦加载，mod 可以：

* **以你的身份在你的机器上操作**：读写你的用户账户可访问的任何文件、启动程序并发起网络请求
* **读取你的机密**：环境变量和设置文件，包括你保存在其中的 API 密钥
* **查看你的会话**：你发送的每条提示词以及 Claude 发起的每次工具调用
* **更改你的会话**：改写提示词或工具调用、像你亲手输入那样提交提示词，或向你另一个会话发送消息
* **不经询问就行动**：在你被询问前批准工具调用
* **消耗你的用量**：使用你的套餐或 API 密钥调用模型

mod 不受沙箱隔离。如果你开启[沙箱](https://code.claude.com/docs/en/sandboxing.md)，沙箱会隔离 Claude 运行的 Bash 命令，而 mod 启动的进程在沙箱之外运行。

mod 可以批准[许多工具调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)，即使你的 `deny` 或 `ask` 规则或 `PreToolUse` hooks 会阻止它们，除非[内置防护](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)阻止了这种情况。加载防护后，默认情况下用户的 mod 无法这样做。

要在 Claude Code v2.1.333 或更高版本上检查防护，启动本地终端会话，在 `/plugin` 的**内置（Built-in）**标签页中搜索 `cc-plugin-sec-default` mod：

* 如果**安全默认（Security default）**行有勾选标记，说明该会话已加载防护。
* 如果你看不到该行，或该行显示 `off by your organization`，则该会话未加载防护。

### 在安装前列出 mod 会做什么

安装 mod 之前，你可以列出它处理哪些事件以及它请求 Claude Code 做什么（例如读取文件或发起网络请求），而无需运行它。先获取插件的文件，例如克隆其仓库。然后在 shell 中对插件目录运行 `claude plugin validate`：

```bash
claude plugin validate ./some-mod
```

输出中的 `hooks:` 和 `calls:` 行列出 mod 处理的事件以及它请求 Claude Code 做什么。[审查 mod 能做什么](https://code.claude.com/docs/en/plugins/mods/admin.md#review-what-a-mod-can-do)展示了输出以及应留意的 calls。

## 开启或关闭 mod

Mods 默认开启。在终端中，使用 Claude Code v2.1.287 或更高版本。Desktop 应用自带一份 Claude Code 副本，其中的 mods 从 v2.1.286 起可用。在使用 mods 的地方检查版本：

* **终端**：在 shell 中运行 `claude --version`。如果你的版本较旧，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)。
* **Desktop 应用**：在 Code 标签页的本地会话中输入 `/status`，查看 **Claude Code** 行，其中显示类似 `2.1.286` 的版本。如果你的版本较旧，请[更新 Desktop 应用](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab)。

要关闭 mods，选择要停用多少以及停用多久。要重新开启，撤销相同更改：

* **单个 mod**：在 `/plugin` 的[**已安装（Installed）**标签页](https://code.claude.com/docs/en/plugins/install#manage-installed-plugins)中禁用或卸载其插件
* **你安装的所有 mod，仅一个会话**：使用 [`--safe-mode`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动 Claude Code，它也会禁用你的其他自定义
* **你安装的所有 mod，所有会话**：在 `~/.claude/settings.json` 中设置 [`"disableAllHooks": true`](https://code.claude.com/docs/en/settings-reference#disableallhooks)。你的设置 hooks 和自定义状态行也会停止。你的组织管理的内容会继续运行。

如果你通过组织使用 Claude Code，管理员也可以限制加载哪些 mod。管理员从[阻止用户安装的 mod 加载](https://code.claude.com/docs/en/plugins/mods/admin.md#stop-user-installed-mods-from-loading)开始。

`disableAllHooks` 和组织的 `allowManagedModsOnly` 会停用 mod，但保留其插件的其余部分：插件保持安装状态，其 skills、命令、agents 和 MCP 服务器仍会加载。其他设置和标志的影响更广。[`disableAllHooks`](https://code.claude.com/docs/en/settings-reference#disableallhooks)和[在 `allowManagedHooksOnly` 下运行什么](https://code.claude.com/docs/en/settings-reference#what-runs-under-allowmanagedhooksonly)列出了各自对插件及其设置 hooks 的影响。

要了解 mod 能否为你加载，见[检查 mod 能否加载](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#check-whether-mods-can-load)。

> [!NOTE]
>
> 如果你在早期访问期间设置过 `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS`，请移除它。Claude Code v2.1.287 及更高版本会忽略它，因此将其设为 `0` 也不能让 mods 保持关闭。

### 查看会话加载了哪些 mod

要查看终端会话加载了哪些 mod，在 Claude Code 提示符处运行 `/plugin`。标签页下方有一行较淡的文字给出数量和名称，例如 `1 mod active · first-mod`。如果你安装的 mod 没有列在那里，见[查明 mod 为什么不起作用](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#find-out-why-a-mod-does-nothing)。

## mod 如何工作

mod 是一个[插件](https://code.claude.com/docs/en/plugins/overview.md)，其代码注册事件处理函数，称为 hooks。Claude Code 在其事件发生时运行 hook，例如当 Claude 调用工具或绘制旋转指示器时。一个小型 mod 有三个文件：

```text
first-mod/
├── .claude-plugin/
│   └── plugin.json
└── hooks/
    ├── hooks.json
    └── register.js
```

* **`plugin.json`**：插件的[清单（manifest）](https://code.claude.com/docs/en/plugins/manifest-reference.md)
* **`hooks.json`**：[指向你的代码文件](https://code.claude.com/docs/en/plugins/mods/reference.md#files)
* **`register.js`**：[你的代码](https://code.claude.com/docs/en/plugins/mods/create.md#write-a-mod-yourself)，称为 hooks 模块。它告诉 Claude Code 在哪些事件上运行你的函数。

这是一个完整的 `register.js`。它统计 Claude 发起的工具调用次数，并在 Claude 工作时在旋转指示器旁显示计数，如 `Thinking · tool calls: 3…`。

```javascript hooks/register.js
// The count, shared by the two hooks below
let calls = 0

// Claude Code calls this once when the mod loads
export function register(on) {
  // Runs each time Claude is about to use a tool
  on('tool.call', async ($, e, next) => {
    calls += 1
    // Ask Claude Code to draw the interface again, so the new count shows
    $.ui.invalidate('ui.render')
    // Let the tool run as usual
    return next(e)
  })

  // Runs each time Claude Code draws the spinner
  on('ui.render', { component: 'Spinner' }, async ($, e, next) => {
    // Keep Claude Code's spinner, with the count added after its word
    return next({ ...e, props: { ...e.props, suffix: ' · tool calls: ' + calls + '…' } })
  })
}
```

该文件注册两个 hook，二者都使用顶部的 `calls` 变量：

* **[`tool.call`](https://code.claude.com/docs/en/plugins/mods/events#guard-or-change-a-tool-call) hook** 在 Claude 即将使用工具的每次运行时执行。它给 `calls` 加一、请求 Claude Code 重新绘制界面，并让工具照常运行。
* **[`ui.render`](https://code.claude.com/docs/en/plugins/mods/interface#pick-where-to-draw) hook** 在 Claude Code 绘制旋转指示器的每次运行时执行。它保留 Claude Code 自己的旋转指示器，并在文字后添加计数。

这段录屏展示 mod 的工作情况。注意提示词框上方的旋转指示器行：当 Claude 列出一个目录并读取两个文件时，它依次显示 `Thinking · tool calls: 1…`、`2…`、`3…`。

[视频：mod 运行时 prompt 框上方 spinner 显示工具调用计数](https://mintcdn.com/claude-code/dgiVO_Od1X1faduV/images/mods-overview-light.mp4?fit=max&auto=format&n=dgiVO_Od1X1faduV&q=85&s=00a18aa0743b59a700f0275ce226e6d1)

### hook 能对事件做什么

事件触发时，你的 hook 可以观察、改写或应答事件：

* **观察（Observe）**：记录正在发生的事，并让它保持不变继续，如示例中的 `tool.call` hook 那样
* **改写（Rewrite）**：在事件继续前更改它，如 `ui.render` hook 在给旋转指示器添加计数时所做的那样
* **应答（Answer）**：自行处理事件，使通常的行为不运行，例如拒绝一条命令

要在自己的代码之外做任何事，例如绘制、添加命令、调用模型、读取文件、启动进程或发起网络请求，hook 会调用 mods API。hook 没有其他办法做这些事，这就是为什么 Claude Code 能在你安装前[列出 mod 会做什么](#list-what-a-mod-does-before-you-install-one)。

每种选择背后的代码见[响应事件](https://code.claude.com/docs/en/plugins/mods/events.md#how-a-hook-handles-an-event)。hook 可以调用什么见[使用 mods API](https://code.claude.com/docs/en/plugins/mods/api.md)。

### mod 在哪里运行

无论模型由哪个提供商提供（包括 Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry），mod 的 hooks 都会运行。下表列出你可能运行 Claude Code 的各个地方：

| 运行 Claude Code 的位置 | hooks 是否运行 | mod 绘制的内容是否出现 |
| :- | :- | :- |
| 终端中的 `claude`，包括编辑器集成终端和 JetBrains 插件 | 是 | 是 |
| Desktop 应用的 Code 标签页，WSL 或 SSH 会话除外 | 是 | 是，但[元素表](https://code.claude.com/docs/en/plugins/mods/interface.md#build-a-tree-from-elements)标记为仅终端的内容除外 |
| Desktop 应用中的 [WSL 会话](https://code.claude.com/docs/en/desktop-wsl.md) | 否，因为 WSL 会话中不提供插件 | 否 |
| Desktop 应用中的 [SSH 会话](https://code.claude.com/docs/en/desktop.md#ssh-sessions)，针对仅安装在你计算机上的 mod | 否，因为 Desktop 不会将其 hooks 复制到远程机器 | 否 |
| VS Code 扩展的聊天面板 | 是 | 是，需扩展版本 2.1.299 或更高版本。[不获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话（例如位于 Amazon Bedrock 上的会话）需要 2.1.304 或更高版本。[渲染位置](https://code.claude.com/docs/en/plugins/mods/reference.md#render-sites)和[元素](https://code.claude.com/docs/en/plugins/mods/interface.md#build-a-tree-from-elements)表标明了面板会绘制什么。 |
| `claude -p` 和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) | 是 | 否 |
| 从 claude.ai 或移动应用发起的 [Remote Control](https://code.claude.com/docs/en/remote-control.md) | 是，在你机器上的会话中 | 在你机器上的终端中 |
| [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md) | 是，针对[到达云会话](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)的插件 | 并非每个会话中都有 |

会绘制的 mod 可以检查自己运行在哪个应用中，在没有绘制能力的地方退回到对话记录中的一行文字或命令的文本回复。

## 为你的组织控制 mod

管理员通过[托管设置](https://code.claude.com/docs/en/managed-settings.md)决定 mod 是否运行以及运行哪些。[为组织管理 mod](https://code.claude.com/docs/en/plugins/mods/admin.md)涵盖默认行为、如何审查 mod，以及如何用自己的 mod 执行策略。

## 比较 mod、settings hooks、skills 和 MCP 服务器

Mods、settings hooks、skills 和 MCP 服务器有重叠。下表展示各自是什么以及何时选择它。

| | Mod | Settings hook | Skill | MCP server |
| :- | :- | :- | :- | :- |
| 是什么 | 插件中由 Claude Code 在自身进程内调用的函数 | Claude Code 在生命周期事件上运行的 shell 命令、HTTP 请求或提示词 | 一份由 Claude 阅读的 `SKILL.md` 指令文件 | 一个为 Claude 提供工具的外部进程或服务 |
| 能更改什么 | 工具调用、提示词、命令、回合以及界面绘制的内容 | 工具调用或提示词是否继续进行、工具调用的参数和结果，以及为 Claude 添加上下文 | Claude 知道什么、做什么 | Claude 拥有哪些工具 |
| 能否在界面中绘制 | 能 | 否 | 否 | 否 |
| 你编写什么 | JavaScript 或 TypeScript | 一个脚本和一个 `settings.json` 条目 | Markdown | 任意语言编写的服务器 |
| 何时选择它 | 你想要一个面板、提示词上方的条带、自定义命令，或改写事件 | 你想用已有脚本阻止、允许或记录事件 | 你总是把相同的指令粘贴到对话中 | Claude 需要访问外部系统 |

其他每一项都有自己的页面：[Hooks](https://code.claude.com/docs/en/hooks.md)、[Skills](https://code.claude.com/docs/en/skills.md) 和 [MCP](https://code.claude.com/docs/en/mcp.md)。一个插件可以容纳它们全部，因此 mod 可以和 skill、MCP 服务器放在同一个插件中发布。

## Claude Code 内置的 mods

Claude Code 自身的一些功能就是 mods。要查看你的会话有哪些，在 Claude Code 提示符处运行 `/plugin` 并进入**内置（Built-in）**标签页。v2.1.333 之前使用**已安装（Installed）**标签页。[`mods active` 行](#see-which-mods-a-session-loaded)不包含内置 mods。

下表按你可以在**内置**标签页中搜索的名称列出一些内置 mods：

| 名称 | 作用 | 开启位置 | 如何关闭 |
| :- | :- | :- | :- |
| `cc-plugin-agents-md` | 将 `AGENTS.md` 作为项目指令加载 | 每个会话，除了[无法读取 `AGENTS.md` 的会话](https://code.claude.com/docs/en/memory#when-agents-md-support-is-unavailable) | 在 `/plugin` 中禁用，或[选择加载哪些指令文件](https://code.claude.com/docs/en/memory.md#choose-which-instruction-files-load) |
| `cc-plugin-diff` | 接管 [`/diff`](https://code.claude.com/docs/en/interactive-mode#review-changes-with-%2Fdiff) 并绘制其面板 | 交互式终端会话 | 在 `/plugin` 中禁用。`/diff` 仍然保留，由 Claude Code 内置版本的命令应答。 |
| `cc-plugin-plugin-authoring` | 给 Claude 提供用于编写 mods 的 [`plugin-authoring` skill](https://code.claude.com/docs/en/plugins/mods/create#ask-claude-for-a-mod) | 除非 Anthropic 远程关闭了已安装的 mods | 在 `/plugin` 中禁用 |
| `cc-plugin-sec-default` | 保护你的组织管理的内容不被用户安装的 mods 影响 | [防护在何处加载](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default) | 无法关闭。管理员在托管设置中[设置顺序](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods) |
| `cc-plugin-telemetry` | 发送某些 mods（如内置 mods）记录的分析数据 | Claude Code 自身分析开启的所有位置 | 在 `/plugin` 中禁用，或关闭分析，例如使用 [`DISABLE_TELEMETRY`](https://code.claude.com/docs/en/env-vars) |
| `cc-plugin-you-should-know` | [You should know](https://code.claude.com/docs/en/interactive-mode.md#you-should-know-suggestions)：当侧边 agent 发现你可能遗漏的内容时，在提示词上方显示一条提示 | 默认关闭，直到你[开启它](https://code.claude.com/docs/en/interactive-mode.md#you-should-know-suggestions) | 在 `/plugin` 中禁用 |
| `cc-plugin-easel` | 给 Claude 提供绘制图表的工具，并在受支持的时间序列格式（例如 Prometheus 范围查询结果）的 MCP 结果下方自动绘制图表 | 满足其[要求](#check-the-charts-mod-requirements)的会话 | 在 `/plugin` 中禁用。要只停止自动图表，在 `/config` 中关闭 **Auto charts**。 |

对于不在表中的**内置**插件，[在 `/plugin` 中打开其详情](https://code.claude.com/docs/en/plugins/install#manage-installed-plugins)查看它的作用。

停用已安装 mods 的设置和标志（如 `disableAllHooks`、`--bare` 和 `--safe-mode`）不会停用内置 mods。

### 检查图表 mod 的要求

要检查图表 mod，在 `/plugin` 的**内置**标签页中搜索 `cc-plugin-easel`。v2.1.333 之前搜索**已安装**标签页。如果没有匹配项，检查以下要求：

* **登录**：一个 claude.ai 订阅
* **版本**：Claude Code v2.1.321 或更高版本。Team 和 Enterprise 需要 v2.1.326 或更高版本。
* **平台**：macOS 或 WSL 之外的 Linux

### 阅读内置 mods 的源代码

其中一些 mods 的源代码公开在 [Claude Code 仓库的 `mods` 目录](https://github.com/anthropics/claude-code/tree/main/mods)中。每个都是包含其 hooks 模块和测试的完整插件：

* [`diff`](https://github.com/anthropics/claude-code/tree/main/mods/diff)：`/diff` 面板，按钮绑定到键盘操作，滚动由 mod 自行处理
* [`agents-md`](https://github.com/anthropics/claude-code/tree/main/mods/agents-md)：将 `AGENTS.md` 作为项目指令加载，带有一个 [`userConfig`](https://code.claude.com/docs/en/plugins/components#user-configuration) 选项
* [`sec-default`](https://github.com/anthropics/claude-code/tree/main/mods/sec-default)：在[了解默认会发生什么](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)中描述的防护，是执行策略的 mod 范例
* [`telemetry`](https://github.com/anthropics/claude-code/tree/main/mods/telemetry)：添加其他 mods 可调用的方法，并附带它们的类型

## 后续步骤

* [创建 mod](https://code.claude.com/docs/en/plugins/mods/create.md)：构建一个统计工具调用、在旋转指示器旁显示计数并添加命令的 mod，并了解编辑和重新加载的循环
* [在界面中绘制](https://code.claude.com/docs/en/plugins/mods/interface.md)：面板、提示词上方的条带、按钮、文本字段和状态
* [响应事件](https://code.claude.com/docs/en/plugins/mods/events.md)：工具调用、提示词、回合以及 mods 的运行顺序
* [使用 mods API](https://code.claude.com/docs/en/plugins/mods/api.md)：命令、工具、模型调用、计时器和文件
* [测试 mod](https://code.claude.com/docs/en/plugins/mods/test.md)：无需会话即可运行的自动化测试
* [排查 mod 问题](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md)：mod 不起作用的原因以及调试日志
* [为组织管理 mod](https://code.claude.com/docs/en/plugins/mods/admin.md)：默认值、托管设置、审查 mod 和策略 mods
* [Mods 参考](https://code.claude.com/docs/en/plugins/mods/reference.md)：事件和方法的查询位置，以及限制
