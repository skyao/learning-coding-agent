---
title: "CLI 命令参考"
linkTitle: "CLI 命令参考"
date: 2026-12-15
originalTitle: "CLI commands"
sourceUrl: "https://antigravity.google/docs/cli/reference/"
altUrls: ["https://antigravity.google/docs/cli/reference.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：汇总 Antigravity CLI 的 TUI 斜杠命令、默认快捷键、启动 flags、agy 子命令和 settings.json 配置项。斜杠命令覆盖 /agents、/boost、/browser、/btw、/compact、/diff、/fork、/goal、/plan、/swarm、/teamwork、/voice 等，并标注 /codesearch 已移除、/settings 是 /config 别名等。启动 flags 包括 --mode（auto 需要终端沙箱，v1.3.5+ macOS/Linux、v1.4.4+ Windows，且不适用于商业/企业账号）、--model、--effort、--sandbox、--dangerously-skip-permissions、--remote-agent、--settings 等；子命令有 agy acp、agents、conversations、login、mcp、models、mic-serve、plugin、remote-control、update、usage（v1.5.22+）。settings.json 位于 ~/.gemini/antigravity-cli/settings.json，列出 agentMode、toolPermission、artifactReviewPolicy、enableTerminalSandbox、historySize（默认 2000，-1 保留全部，0 清空）、usageIndicators、permissions、orchestrator、voice 等键及默认值，如 agentMode 在可用时默认 auto（v1.5.7+）。环境变量包括 AGY_CLI_GRAPHICS 和 AGY_CLI_OSC94。

**保留理由**：唯一按表列出 CLI 全部斜杠命令与别名、快捷键、启动 flags、子命令、settings.json 每个配置键的默认值与可用版本，以及渲染相关环境变量，是核对 CLI 行为与版本差异的基准。

---

CLI 命令

适用于：Antigravity CLI

查阅以下表格，其中列出所有 TUI 斜杠命令、默认键盘快捷键、命令行 flags、命令行子命令和 JSON 配置参数。

## 核心斜杠命令

在提示词框中输入 `/` 打开预输入式命令选择菜单。

| 命令 | 分类 | 别名 | 执行用途 |
| --- | --- | --- | --- |
| **`/add-dir <path>`** | 实用工具 | — | 将目录路径添加到活动工作区。 |
| **[`/agents`](https://antigravity.google/docs/cli/commands/agents)** | 工具与任务 | — | 打开 [Agent Manager 面板](https://antigravity.google/docs/cli/commands/agents)以切换自定义智能体并监控后台子智能体。 |
| **[`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations)** `[request]` | 工具与任务 | — | 加载[自定义参考](https://antigravity.google/docs/commands/agy-customizations)，让智能体可以创建、修复或解释规则、技能、插件、钩子和 MCP 服务器。 |
| **[`/antigravity-guide`](https://antigravity.google/docs/commands/antigravity-guide)** `[question]` | 实用工具 | — | 询问如何使用或配置 Antigravity，并从[官方文档](https://antigravity.google/docs)获取答案。 |
| **`/artifact`** | 工具与任务 | — | 打开 Artifact Review 面板。 |
| **[`/boost`](https://antigravity.google/docs/boost)** `<task>` | 推理 | — | 按需运行多智能体深度推理循环。 |
| **[`/browser`](https://antigravity.google/docs/commands/browser)** `<task>` | 工具与任务 | — | 将网页浏览、UI 验证和浏览器内调试委派给[浏览器子智能体](https://antigravity.google/docs/commands/browser)。 |
| **[`/btw`](https://antigravity.google/docs/commands/btw) `<query>`** | 实用工具 | — | 在[后台提出一个附带问题](https://antigravity.google/docs/commands/btw)，不打断主对话。 |
| **[`/changelog`](https://antigravity.google/docs/cli/commands/changelog)** | 实用工具 | — | 打开[交互式发行说明查看器](https://antigravity.google/docs/cli/commands/changelog)，或在无头模式下打印 CLI 变更。 |
| **`/clear`** | 实用工具 | `/new` | 清空终端并重置活动对话上下文。 |
| **[`/codesearch`](https://antigravity.google/docs/cli/commands/codesearch)** | 实用工具 | `/cs`、`/search` | 已从 Antigravity CLI 移除。输入 `/codesearch`、`/cs` 或 `/search` 会打印移除提示，不再打开搜索面板。 |
| **[`/compact`](https://antigravity.google/docs/commands/compact) `[message]`** | 对话 | — | 将目前的对话总结为[压缩检查点（compaction checkpoint）](https://antigravity.google/docs/commands/compact)以释放上下文，并可选地用 `<message>` 继续。 |
| **`/config`** | 配置 | `/settings` | 打开交互式 Settings Editor 浮层。 |
| **[`/context`](https://antigravity.google/docs/cli/commands/context)** | 实用工具 | — | 打开[上下文用量可视化面板](https://antigravity.google/docs/cli/commands/context)。 |
| **`/copy [n|btw]`** | 实用工具 | — | 复制最近一条智能体响应、倒数第 n 条响应，或最新的 [`/btw`](https://antigravity.google/docs/commands/btw) 回答。 |
| **`/credentials [list|delete <credential-id>]`** | 账户 | `/creds` | 在 [Remote Agents](https://antigravity.google/docs/remote-agents?tab=cli) 会话中管理云端凭据和机密。不带参数运行时以掩码输入添加或轮换机密。 |
| **[`/credits`](https://antigravity.google/docs/cli/commands/credits)** | 账户 | — | 查看剩余 AI 积分和购买链接。 |
| **[`/diff`](https://antigravity.google/docs/cli/commands/diff)** | 实用工具 | — | 打开[交互式差异查看器](https://antigravity.google/docs/cli/commands/diff)以查看改动、轮次和提交。 |
| **[`/effort`](https://antigravity.google/docs/cli/commands/effort) `[level]`** | 配置 | — | 设置或检查当前模型的[推理投入级别](https://antigravity.google/docs/cli/commands/effort)（`low` 到 `max`，取决于模型）。 |
| **`/exit`** | 核心 | `/quit` | 关闭 TUI 会话并恢复你的宿主 shell。 |
| **`/feedback`** | 实用工具 | — | 打开反馈提交面板。 |
| **[`/fork`](https://antigravity.google/docs/fork?tab=cli)** `[project_id]` | 对话 | `/branch` | [将当前对话分叉](https://antigravity.google/docs/fork?tab=cli)为新的并行会话，可选地放到另一个项目中。 |
| **[`/goal`](https://antigravity.google/docs/commands/goal)** `<objective>` | 推理 | — | 自主运行直到[目标被验证完成](https://antigravity.google/docs/commands/goal)，中间不暂停。 |
| **[`/grill-me`](https://antigravity.google/docs/commands/grill-me)** `[task]` | 规划 | — | 让智能体在开始工作前[逐个问题向你访谈](https://antigravity.google/docs/commands/grill-me)，每个问题都附带一个推荐答案。 |
| **`/help`** | 实用工具 | — | 打开帮助面板，显示命令和快捷键。 |
| **`/hooks`** | 工具与任务 | — | 浏览活动的前置／后置格式化脚本钩子。 |
| **`/keybindings`** | 配置 | — | 打开交互式 Keyboard Shortcut Editor。 |
| **[`/learn`](https://antigravity.google/docs/commands/learn)** `[instruction]` | 工具与任务 | — | 通过可审阅的提案，将会话中的纠正捕获为持久的[规则或技能](https://antigravity.google/docs/commands/learn)。 |
| **`/logout`** | 账户 | — | 断开你的账号配置文件，并从安全 keyring 中清除身份验证令牌。 |
| **`/mcp`** | 工具与任务 | — | 打开 Model Context Protocol (MCP) 服务器管理器。 |
| **`/migrate-agent-settings`** | 配置 | — | 发现并将 MCP 服务器、技能、斜杠命令、子智能体和指令文件从 Claude Code、Codex、Cursor 和 Gemini CLI 迁移到一个 Antigravity 插件中。 |
| **`/model`** | 配置 | — | 选择你偏好的推理模型（跨会话持久保存）。若不更改默认模型而在另一个模型上运行单条提示词，请使用 `/model <model> <prompt>`。 |
| **`/open <path>`** | 实用工具 | — | 强制在系统默认编辑器中打开该路径。 |
| **[`/permissions`](https://antigravity.google/docs/cli/commands/permissions)** | 配置 | — | 打开交互式工具权限管理器面板。 |
| **[`/plan`](https://antigravity.google/docs/plan)** `[task]` | 规划 | — | 探索代码库、澄清需求，并起草可审阅的[实施计划](https://antigravity.google/docs/implementation-plan)。 |
| **[`/plugin`](https://antigravity.google/docs/plugins?tab=cli)** | 工具与任务 | `/plugins` | 打开交互式 [Plugins Manager](https://antigravity.google/docs/marketplace?tab=cli)，或运行内联的 `install`、`uninstall`、`enable`、`disable` 和 `list` 命令。 |
| **`/projects`** | 对话 | — | 创建和编辑本地项目，或在 [Remote Agents](https://antigravity.google/docs/remote-agents?tab=cli) 会话期间创建和编辑云端项目。 |
| **`/rename <name>`** | 对话 | — | 重命名当前会话线程。 |
| **[`/remote-control`](https://antigravity.google/docs/remote-control?tab=cli#interactive-mode) `[on/off]`** | 实用工具 | — | 切换活动终端会话的 Remote Control。 |
| **[`/resume`](https://antigravity.google/docs/cli/commands/resume)** | 对话 | `/switch`、`/conversation` | 打开[对话选择器浮层](https://antigravity.google/docs/cli/commands/resume)以选择并加载之前的线程。 |
| **`/rewind`** | 对话 | `/undo` | 将对话历史回滚到之前的一条消息。 |
| **[`/schedule`](https://antigravity.google/docs/commands/schedule)** `<when> <task>` | 工具与任务 | — | 设置一个[一次性定时器或重复 cron 计划](https://antigravity.google/docs/commands/schedule)，以指令唤醒智能体。 |
| **`/skills`** | 工具与任务 | — | 浏览已加载的本地和全局 Agent Skills。运行 `/skills reload` 从磁盘重新加载技能。 |
| **[`/statusline`](https://antigravity.google/docs/cli/commands/statusline)** | 配置 | — | 打开状态栏自定义浮层。 |
| **`/tasks`** | 工具与任务 | — | 打开 Task Manager 面板以监控后台 shell 执行日志。 |
| **[`/swarm`](https://antigravity.google/docs/swarm)** `<task>` | 推理 | — | 运行一个由具名 worker 和验证者组成的 [swarm](https://antigravity.google/docs/swarm)，他们在共享消息板上协作。 |
| **[`/swarm board`](https://antigravity.google/docs/swarm#live-board)** | 推理 | — | 全屏打开[实时 swarm 黑板](https://antigravity.google/docs/swarm#live-board)（Alt+S）。 |
| **[`/teamwork`](https://antigravity.google/docs/teamwork)** `<task>` | 推理 | — | 为长周期项目启动[协作式多智能体团队](https://antigravity.google/docs/teamwork)（付费套餐）。 |
| **`/thinking [on|off]`** | 配置 | — | 切换是否在模型思考时将完整思考过程流式显示在记录中，并在完成后保持展开（保存为 `settings.json` 中的 `showThinking`）。 |
| **[`/title`](https://antigravity.google/docs/cli/commands/title) `[on/off]`** | 配置 | — | 切换或设置终端窗口标题更新。 |
| **[`/usage`](https://antigravity.google/docs/cli/commands/usage)** | 实用工具 | `/quota` | 显示模型配额用量。 |
| **[`/voice`](https://antigravity.google/docs/cli/commands/voice)** | 实用工具 | — | 通过语音与智能体对话（`/voice live`）或口述一条提示词（`/voice dictate`）。`/record` 始终执行口述。 |

## 默认键绑定

以下表格列出将全局、提示词、导航和审批操作映射到键盘快捷键的命令。在 macOS 上，Ctrl 快捷键保持为 Ctrl，Alt 快捷键开箱即用 Option 键，无需更改终端的 Option-as-Meta 设置（设置 `AGY_CLI_MAC_OPTION_AS_ALT=0` 可禁用）。

### 全局控制

无论当前聚焦的是哪个面板、浮层或提示词，这些热键始终有效。

| 按键 | TUI 命令 | 动作行为 |
| --- | --- | --- |
| Esc | `cli.escape` | 关闭活动面板、停止活动流，或清空空提示词。 |
| Esc 两次 | `cli.escape` | 在智能体空闲且提示词为空时，全屏模式打开[记录模式](https://antigravity.google/docs/cli/conversations#browsing-and-rewinding-with-transcript-mode)，或在内联模式下打开仅聊天回退选择器（`v1.5.19+`）。 |
| Ctrl + C | `cli.escape` | 中断智能体当前轮次。没有任务运行时，连按两次退出 CLI。 |
| Ctrl + D | `cli.exit` | 退出 CLI 会话（仅在提示词框为空时）。 |
| Ctrl + L | `cli.clear_screen` | 刷新并清空可视终端缓冲区。 |

### 提示词焦点按键

在提示词框内输入指令时，这些按键有效。

| 按键 | TUI 命令 | 动作行为 |
| --- | --- | --- |
| Enter | `cli.enter` | 将你的提示词或当前菜单选项提交给智能体。 |
| Shift + Enter / Ctrl + J | `prompt.insert_newline` | 插入一个干净的换行而不提交。 |
| Shift + Tab | `cli.cycle_mode` | 在执行模式间循环（`default` > `accept-edits` > `auto` > `plan`；`auto` 仅在可用时出现）。 |
| Ctrl + V | `edit.paste` | 将图形媒体文件或剪贴板块粘贴到提示词中。 |
| Ctrl + O | `view.toggle_trajectory` | 展开或折叠详细的工具推理输出。 |
| Ctrl + R | `view.review_artifact` | 打开 Artifact Review 面板。 |
| Ctrl + G | `edit.open_editor` | 在外部编辑器中打开你的提示词（由 `editor` 设置决定，默认为 `$EDITOR`）。 |
| Alt + J | `subagent.jump_to_waiting` | 立即将焦点切换到下一个等待确认的子智能体。 |
| Ctrl + K | `subagent.approve_fast` | 立即批准状态提醒中列出的待处理子智能体操作。 |
| Alt + S | `swarm.board` | 全屏打开[实时 swarm 黑板](https://antigravity.google/docs/swarm#live-board)。 |
| Alt + X | `swarm.dismiss` | 关闭已完成 swarm 的[状态行](https://antigravity.google/docs/swarm#live-status-line)。 |
| Ctrl + A | `—` | 将提示词插入光标移到行首。 |
| Ctrl + E | `—` | 将提示词插入光标移到行尾。 |
| Ctrl + \_ / Ctrl + Shift + \- | `edit.undo` | 撤销上一次编辑。 |
| Ctrl + Shift + Z | `edit.redo` | 重做上一次撤销的文本操作。 |
| Ctrl + D | `—` | 向前删除（仅在提示词框非空时）。 |
| F5 | `voice.start_dictation` | 开始或停止[语音口述](https://antigravity.google/docs/cli/commands/voice)。 |
| F6 | `live.toggle` | 开始实时语音通话，或在活动通话期间切换静音。 |
| Shift + F6 | `live.mute` | 将活动的实时语音通话静音或取消静音。 |
| F7 | `live.stop` | 结束活动的实时语音通话。 |

### 导航与滚动

这些按键在选择面板、菜单和可滚动文本框中有效。

| 按键 | TUI 命令 | 动作行为 |
| --- | --- | --- |
| ↑ / ↓ | `navigation.up` / `navigation.down` | 将高亮选中项向上或向下滚动一项。 |
| PgUp / Shift + ↑ | `navigation.page_up` / `navigation.half_page_up` | PgUp 将活动文本视口向上滚动一页；Shift + ↑ 向上滚动半页。 |
| PgDn / Shift + ↓ | `navigation.page_down` / `navigation.half_page_down` | PgDn 将活动文本视口向下滚动一页；Shift + ↓ 向下滚动半页。 |
| ← / → | `navigation.left` / `navigation.right` | 在多页结构（如 Session Picker）内切换页面。 |
| Tab | `navigation.tab` | 确认高亮的斜杠命令自动补全选项。 |

### 工具确认

这些按键在确认提示期间有效。

| 按键 | TUI 命令 | 动作行为 |
| --- | --- | --- |
| y | `confirm.yes` | 授权所提议的工具、命令或活动产物。 |
| n | `confirm.no` | 拒绝所提议的工具、命令或活动产物。 |
| Shift + A | `—` | （在 Review 面板内）一次性批准所有生成的产物（内置快捷键）。 |

## 命令行 flags

启动 `agy` 时传入启动 flags 以配置会话或以非交互方式运行：

| Flag | 默认值 | 描述 |
| --- | --- | --- |
| **`--mode`** | `""` | 为此会话设置智能体[执行模式](https://antigravity.google/docs/cli/modes)：`accept-edits`、`auto`（macOS 和 Linux 上 `v1.3.5+`，Windows 上 `v1.4.4+`；需要终端沙箱；商业或企业账号不可用；如果不可用，CLI 以 `default` 模式运行，且 Shift+Tab 和 `/config` 中隐藏 `auto`）或 `plan`。 |
| **`--model`** | — | 为当前 CLI 会话选择模型（参见 `agy models`）。 |
| **`--effort`** | — | 为当前 CLI 会话设置[推理投入](https://antigravity.google/docs/cli/commands/effort)（`low` 到 `max`，取决于模型）。 |
| **`--agent`** | — | 为当前 CLI 会话选择智能体（参见 `agy agents`）。 |
| **`--add-dir`** | `[]` | 向工作区添加目录（可重复）。 |
| **`-c`**、**`--continue`** | `false` | 继续最近的对话。 |
| **`--conversation`** | — | 按 ID 恢复之前的对话。 |
| **`-i`**、**`--prompt-interactive`** | — | 以交互方式运行初始提示词并继续会话。 |
| **`-p`**、**`--print`**、**`--prompt`** | — | 在[无头模式](https://antigravity.google/docs/cli/headless)下非交互地运行单条提示词并打印响应。 |
| **`--output-format`** | `text` | 打印模式的输出格式（`text`、`json`、`stream-json`）。 |
| **`--input-format`** | `text` | 打印模式的输入格式（`text`、`stream-json`）。 |
| **`--json-schema`** | — | JSON schema 字符串或 schema 文件路径，用于在打印模式下强制结构化输出。 |
| **`--print-timeout`** | `0s` | 打印模式的可选时限（`0` 表示等待直到该轮完成）。 |
| **`--disable-slash-commands`** | `false` | 在打印模式下禁用斜杠命令和技能展开。 |
| **`--sandbox`** | `false` | 在启用操作系统隔离限制的终端沙箱中运行（在 `v1.4.4+` 中，如果你的机器上沙箱不可用则无效果）。 |
| **`--settings`** | `""` | 仅为此会话覆盖 `settings.json` 键（从不保存到磁盘）。传入以 `{` 开头的内联 JSON 对象或 JSON 文件路径。 |
| **`--dangerously-skip-permissions`** | `false` | 不经提示自动批准所有工具权限请求。 |
| **`--remote-control`** | `false` | 启动时为此 CLI 会话创建 [Remote Control](https://antigravity.google/docs/remote-control?tab=cli) 连接。 |
| **`--remote-agent`** | `false` | 在 [Remote Agents](https://antigravity.google/docs/remote-agents?tab=cli) 上运行该会话的对话。配合 `--project` 时，它们会在具有该名称或 ID 的远程项目中打开；否则在本机的默认远程项目中打开。 |
| **`--project`** | — | 当前 CLI 会话的项目 ID 或项目名称。 |
| **`--new-project`** | `false` | 为此会话创建新项目。 |
| **`--log-file`** | — | 覆盖 CLI 日志文件路径。 |

## 命令行子命令

直接从 shell 运行独立的 `agy <subcommand>` 命令，无需启动交互式 TUI：

| 子命令 | 描述 |
| --- | --- |
| **`agy acp`** | 启动 [Agent Client Protocol (ACP)](https://antigravity.google/docs/cli/acp) stdio 服务器。 |
| **`agy agents`**（`agent`） | 列出可用的自定义智能体。 |
| **`agy changelog`** | 显示[变更日志和发行说明](https://antigravity.google/docs/cli/commands/changelog)。 |
| **`agy conversations`** | [列出、清理和压缩已保存的对话](https://antigravity.google/docs/cli/conversations#listing-cleaning-and-compacting-saved-conversations)（`list`、`clean`、`compact`）。 |
| **`agy help`** | 显示子命令的帮助。 |
| **`agy install`** | 配置环境路径和 shell 设置（[安装](https://antigravity.google/docs/install?tab=cli)）。 |
| **`agy login`** | 登录账号而不启动 TUI。支持 `--no-browser`（打印登录 URL 并粘贴授权码）和 `--status`（检查身份验证状态，已登录退出码为 `0`，否则为 `1`）。 |
| **`agy logout`** | 退出登录并从 keyring 清除保存的凭据。 |
| **`agy mcp`** | 管理 [MCP 服务器](https://antigravity.google/docs/mcp?tab=cli)（`add`、`remove`、`list`、`enable`、`disable`）。 |
| **`agy mic-serve`** | 将此机器的麦克风提供给另一台主机上的 Antigravity CLI 会话。 |
| **`agy models`** | 列出可用的[模型](https://antigravity.google/docs/models)。 |
| **`agy plugin`**（`plugins`） | 管理[插件](https://antigravity.google/docs/plugins?tab=cli)（`install`、`uninstall`、`list`、`enable`、`disable`）。 |
| **`agy remote-control`** | 管理 [Remote Control](https://antigravity.google/docs/remote-control?tab=cli) 后台守护进程（`start`、`status`、`stop`）。 |
| **`agy update`** | 将 Antigravity CLI 更新到最新版本。 |
| **`agy usage`** | 不启动 TUI 显示你的[模型配额](https://antigravity.google/docs/cli/commands/usage)（`v1.5.22+`）。可为脚本添加 `--json` 或 `--output-format`（`text`、`json`、`stream-json`）。 |

## 配置键（`settings.json`）

本节列出你可以在 `~/.gemini/antigravity-cli/settings.json` 中设置的每个键及其类型和默认值。省略的键使用其默认值。关于 CLI 如何读取和保存该文件，以及接受对象值的键，请参阅 [CLI 设置](https://antigravity.google/docs/settings?tab=cli)。

### `settings.json` 示例

```json
{
    "agentMode": "auto",
    "colorScheme": "tokyo night",
    "altScreenMode": "always",
    "toolPermission": "proceed-in-sandbox",
    "notifications": true,
    "enableTerminalSandbox": true
}
```

要在 VS Code 等编辑器中获得自动补全和校验，请在文件顶部添加 `"$schema": "https://antigravity.google/schemas/v1/settings.json"`。详情请参阅[编辑器自动补全与校验](https://antigravity.google/docs/settings?tab=cli#editor-autocomplete-and-validation)。

| 选项键名 | 值类型 | 系统默认值 | 参数特性与选项 |
| --- | --- | --- | --- |
| **`agentMode`** | string | 可用时为 `"auto"`（`v1.5.7+`），否则为 `""`（默认模式） | 默认启动[执行模式](https://antigravity.google/docs/cli/modes)：`""`（标准 `default` 模式）、`"accept-edits"`（自动批准工作区文件编辑）、`"auto"`（macOS 和 Linux 上 `v1.3.5+`，Windows 上 `v1.4.4+`；需要终端沙箱；自动批准工作区编辑，在 `v1.5.14+` 中允许无需提示读取工作区外的文件，自动批准其他 VCS 仓库中的安全编辑以及在安全的非隐藏、非系统路径上的不覆盖添加，而其他工作区外写入仍会提示，默认在终端沙箱中运行命令，并自动检查任何需要在沙箱外运行的命令，使安全、可逆的命令无需提示即可运行，而不可逆操作仍会提示；商业或企业账号不可用；如果不可用，CLI 以 `default` 模式运行，且 Shift + Tab 和 `/config` 中隐藏 `auto`）或 `"plan"`（在编写代码前研究和列出步骤）。可按会话用 `--mode` 覆盖。 |
| **`colorScheme`** | string | `"terminal"` | 配色主题：`"light"`、`"solarized light"`、`"colorblind-friendly light"`、`"dark"`、`"solarized dark"`、`"colorblind-friendly dark"`、`"tokyo night"`、`"terminal"`（继承原生 shell 颜色）或 `"adaptive"`（`v1.5.23+`；当终端背景在浅色和深色之间变化时，在 `lightColorScheme` 和 `darkColorScheme` 之间切换）。 |
| **`lightColorScheme`** | string | `"light"` | `"adaptive"` 在浅色终端背景上使用的方案：`"light"`、`"solarized light"`、`"colorblind-friendly light"` 或 `"terminal"`（`v1.5.23+`）。被其他配色方案忽略。 |
| **`darkColorScheme`** | string | `"dark"` | `"adaptive"` 在深色终端背景上使用的方案：`"dark"`、`"solarized dark"`、`"colorblind-friendly dark"`、`"tokyo night"` 或 `"terminal"`（`v1.5.23+`）。被其他配色方案忽略。 |
| **`altScreenMode`** | string | `"default"` | 屏幕缓冲区使用方式：`"default"`（内联渲染对话，并在备用屏幕中打开全屏视图）、`"always"`（整个 TUI 在备用屏幕中运行）或 `"never"`（从不使用备用屏幕；仅在 `settings.json` 中可用）。 |
| **`toolPermission`** | string | `"request-review"` | 全局安全预设：`"request-review"`（对写入、bash、web 和 MCP 工具提示，除非有允许规则覆盖）、`"proceed-in-sandbox"`（沙箱开启且命令在沙箱内运行时，无需提示即可运行终端命令；在 `v1.4.4+` 中，如果沙箱不可用则行为同 `"request-review"`）、`"always-proceed"`（无需提示即可运行命令、web 请求和 MCP 工具，除非匹配询问或拒绝规则）或 `"strict"`（每个工具操作前都提示，包括文件读取，即使匹配允许规则）。拒绝规则在任何模式下都适用。 |
| **`artifactReviewPolicy`** | string | `"asks-for-review"` | 当智能体就某个产物（例如实施计划）征求反馈时，是否等待你的审阅：`"asks-for-review"`（总是等待）、`"agent-decides"`（目前与 `"asks-for-review"` 相同）或 `"always-proceed"`（从不等待）。不影响文件编辑。 |
| **`notifications`** | boolean | `false` | 当智能体需要你的批准或回答，或完成其轮次时，响铃并显示桌面通知。 |
| **`showTips`** | boolean | `true` | 在智能体生成响应时显示有用的使用提示。 |
| **`showFeedbackSurvey`** | boolean | `true` | 活动任务完成时定期显示质量反馈调查。 |
| **`editor`** | string | `"auto"` | 用于打开产物和文件以及撰写提示词（Ctrl + G）的外部编辑器：`"auto"`（使用 `$EDITOR`，然后回退到 `vim`，Windows 上回退到 `edit` 和 `notepad`）、`"vim"`、`"emacs"` 或任何其他编辑器命令。 |
| **`editorMode`** | string | `"default"` | 提示词编辑模型：`"default"`（平面文本编辑）或 `"vim"`（模态编辑）。与选择外部程序的 `editor` 不同。参见 [Vim 编辑器模式](https://antigravity.google/docs/cli/vim-editor-mode)。 |
| **`vimInsertFirst`** | boolean | `false` | 以插入模式开始 Vim 编辑，并让单独的 Enter 提交。需要将 `editorMode` 设为 `"vim"`。 |
| **`allowNonWorkspaceAccess`** | boolean | `false` | 允许智能体读取和编辑工作区文件夹之外的文件，受 `toolPermission`、`agentMode` 和你的权限规则约束（在 `v1.5.14+` 的 `auto` 模式下，默认已允许读取工作区外文件，其他 VCS 仓库中的安全编辑以及安全的非隐藏、非系统路径上的不覆盖添加会自动批准；其他工作区外写入仍会询问，除非此设置为 `true` 或匹配 `write_file` 允许规则）。 |
| **`enableTerminalSandbox`** | boolean | `false` | 将智能体启动的所有本地执行命令限制在操作系统隔离环内（在 `v1.4.4+` 中，如果你的机器上沙箱不可用则无效果）。 |
| **`useG1Credits`** | boolean | `false` | 在套餐配额用完后使用你的 AI 积分进行模型请求。商业账号不可用。 |
| **`verbosity`** | string | `"medium"` | 可视详细程度：`"high"`（完整渲染每次工具调用、命令和思考）、`"medium"`（将相关工具调用和思考分组为摘要，同时保持命令和响应可见）或 `"low"`（仅渲染响应，并将工具活动折叠为 token 用量摘要）。 |
| **`runningLightSpeed`** | string | `"medium"` | 可视运行灯进度动画速度：`"fast"`、`"medium"`、`"slow"` 或 `"off"`。 |
| **`copyOnSelect`** | boolean | `true` | 在 alt-screen 模式下，松开鼠标选择时复制文本到剪贴板。为 `false` 时，产物查看器使用终端自身的文本选择。 |
| **`usageIndicators`** | string\[\] | `[]` | 可选择启用的提示词周围实时用量指示器（`/config` 中的 **Usage Indicators**；按 Space 切换并实时预览）：`"context"`（上下文窗口用量，以对齐自动压缩上限的取整百分比显示，例如 `ctx 42%`，位于底部提示词分隔线上）、`"quota"`（当前模型剩余配额条和百分比，显示在内置状态栏中）和 `"reset"`（当前模型配额重置的剩余时间，显示在内置状态栏中）。 |
| **`hideActiveItems`** | boolean | `false` | 隐藏提示词框下方的活动子智能体和后台任务列表（`/config` 中的 **Show Active Tasks**）。 |
| **`pickerGrouping`** | string | `"none"` | [`/resume`](https://antigravity.google/docs/cli/commands/resume) 选择器如何列出对话：`"none"`（单个列表，最近优先）或 `"grouped"`（按工作区分组）。 |
| **`queuedMessages`** | string | `"queue"` | 智能体工作时发送的消息如何处理：`"queue"`（保留到当前轮次结束）或 `"send-immediately"`（发送到当前轮次；智能体在当前步骤之后读取）。 |
| **`clearScrollbackOnResize`** | boolean | `true` | 在内联渲染中，当 CLI 重绘对话时（例如你调整窗口大小后）清空终端的回滚缓冲区。 |
| **`disableSlashCommands`** | boolean | `false` | 在[无头模式](https://antigravity.google/docs/cli/headless)（`-p`）下，以 `/` 开头的提示词会按原样发送，而不是运行斜杠命令或技能。与 `--disable-slash-commands` 相同。 |
| **`historySize`** | integer | `2000` | 保存在磁盘上的提示词历史条目数，在 CLI 退出时裁剪：`-1` 保留所有条目，`0` 清空历史。 |
| **`model`** | string | `""` | 你用 `/model` 选择的模型，按其标签保存。 |
| **`modelProvider`** | string | `""` | `"gemini"` 表示使用 `GEMINI_API_KEY` 中的密钥直接向 Gemini API 发送模型请求（[使用 Gemini API 密钥](https://antigravity.google/docs/install#using-a-gemini-api-key)）。 |
| **`showThinking`** | boolean | `false` | 在模型思考时将完整思考过程流式显示在记录中，并在完成后保持展开。用 `/thinking [on|off]` 切换。 |
| **`trustedWorkspaces`** | string\[\] | `[]` | 当 CLI 询问时你选择信任的文件夹。CLI 会为你添加条目。 |
| **`useTerminalCursor`** | boolean | `false` | 使用终端自身的光标形状而不是块状光标。 |
| **`permissions`** | object | — | 智能体工具的允许、询问和拒绝规则。参见 [`permissions`](https://antigravity.google/docs/settings?tab=cli#permissions)。 |
| **`statusLine`** | object | — | 自定义状态栏脚本。参见 [`statusLine` 与 `title`](https://antigravity.google/docs/settings?tab=cli#statusline-and-title)。 |
| **`title`** | object | — | 自定义终端标题脚本。参见 [`statusLine` 与 `title`](https://antigravity.google/docs/settings?tab=cli#statusline-and-title)。 |
| **`sandboxProxy`** | object | — | 沙箱内终端命令的 HTTP 代理。参见 [`sandboxProxy`](https://antigravity.google/docs/settings?tab=cli#sandboxproxy)。 |
| **`customModelsConfig`** | object | — | Gemini API 密钥设置的额外模型。参见 [`customModelsConfig` 与 `gcp`](https://antigravity.google/docs/settings?tab=cli#custommodelsconfig-and-gcp)。 |
| **`gcp`** | object | — | 由 **Use a Google Cloud project** 登录保存。参见 [`customModelsConfig` 与 `gcp`](https://antigravity.google/docs/settings?tab=cli#custommodelsconfig-and-gcp)。 |
| **`orchestrator`** | object | — | Orchestrator 模式的模型覆盖（`planner` 和 `executor`）。参见 [`orchestrator`](https://antigravity.google/docs/settings?tab=cli#orchestrator)。 |
| **`voice`** | object | — | 持久的 [`/voice`](https://antigravity.google/docs/cli/commands/voice) 偏好设置（`voiceMode`、`voice`、`fullDuplex`、`volume`、`playbackSpeed`）。当 `voice` 不存在时也会读取旧版 `live` 键。参见 [`voice`](https://antigravity.google/docs/settings?tab=cli#voice)。 |

`/config` 中的 **Enable Telemetry** 没有对应的 `settings.json` 键：CLI 将该选择与你的账号一起保存。

## 环境变量

以下环境变量覆盖 Antigravity CLI 的终端渲染行为：

| 变量 | 取值 | 描述 |
| --- | --- | --- |
| **`AGY_CLI_GRAPHICS`** | `kitty`, `iterm2`, `off`, `none`, `false`, `0` | 强制某种内联终端图形协议或禁用内联图形（替代 `CLI_GRAPHICS`）。在 `tmux` 3.3+ 内，设置 `set -g allow-passthrough on` 并设置 `AGY_CLI_GRAPHICS=kitty` 以启用按需选择的 Kitty 图形透传。 |
| **`AGY_CLI_OSC94`** | `on`, `off` | 覆盖 [OSC 9;4 终端进度条](https://antigravity.google/docs/cli/statusline#terminal-progress-bar-osc-94)的自动检测。 |

## 后续步骤

了解如何安全地部署权限策略、沙箱以及自定义插件：

*   **[CLI 设置](https://antigravity.google/docs/settings?tab=cli)**：使用交互式 `/config` 面板，选择渲染模式，并了解 CLI 如何读取和保存 `settings.json`。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：强制执行命令行隔离规则。
*   **[插件与技能](https://antigravity.google/docs/plugins?tab=cli)**：创建你自己的自定义技能斜杠命令。
*   **[安装与身份验证](https://antigravity.google/docs/install)**：更新你的 CLI 安装。
