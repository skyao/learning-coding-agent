---
title: "工具参考"
linkTitle: "内置工具参考"
date: 2026-12-02
originalTitle: "Tools reference"
sourceUrl: "https://code.claude.com/docs/en/tools-reference"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：页面列出 Claude Code 的内置工具及其是否需要权限，包括 Agent、Bash、Edit、Read、Write、Glob、Grep、LSP、Monitor、NotebookEdit、PowerShell、WebFetch、WebSearch、Skill、Workflow，以及任务、定时、worktree、MCP 资源相关的工具。工具名就是权限规则中使用的字符串，自定义工具通过 MCP 服务器添加。Bash 工具每条命令默认超时 2 分钟，上限 10 分钟；输出默认最多约 30,000 字符内联返回，超出部分存为文件并附预览，输出超过 5 GB 的命令会被终止。无人值守会话中的后台命令默认有 30 分钟时限，最长 2 小时，该时限需要 v2.1.285 或更高版本。Read 工具单次最多返回 25,000 token，拒绝整个超过 256 KB 的文本文件，PDF 超过 10 页时按页范围读取，每次最多 20 页。

**保留理由**：给出内置工具集的完整清单及 Bash、Read 等核心工具的超时、输出上限和后台命令规则，是研究工具集设计与 agent 循环细节的参考。

---

工具参考

> Claude Code 可以使用的工具参考，包括权限要求和各工具的行为。

Claude Code 可以使用一组内置工具，帮助它理解并修改你的代码库。工具名就是你在[权限规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)、[子智能体工具列表](https://code.claude.com/docs/en/sub-agents.md)和[钩子匹配器](https://code.claude.com/docs/en/hooks.md)中使用的确切字符串。

要控制 Claude 可以使用哪些工具以及何时先询问，可在设置中配置[权限规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)，或使用[钩子](https://code.claude.com/docs/en/hooks.md)、[子智能体的工具列表](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields)。每个接受工具名的位置见[用权限规则和钩子配置工具](#configure-tools-with-permission-rules-and-hooks)。

要添加自定义工具，连接一个 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)。要用可复用的、基于提示词的工作流扩展 Claude，写一个[技能](https://code.claude.com/docs/en/skills.md)，它通过已有的 `Skill` 工具运行，而不会新增一个工具条目。

> [!NOTE]
>
> 在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，由分类器替你做大多数权限提示的决定。`Permission required` 一列表示在[手动模式](https://code.claude.com/docs/en/permission-modes.md)下、对于工作目录内的路径，该工具是否会弹出提示。标记为「否」的文件访问工具（包括 `Read`、`Grep` 和 `Glob`）在访问[工作目录和附加目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外的路径时仍会提示，但 Claude Code 自身需要的文件除外。
>
> `Bash` 标记为「是」，但会无提示地运行一组内置的[只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)。

| 工具 | 描述 | 是否需要权限 |
| :- | :- | :- |
| `Agent` | 派生一个拥有自己上下文窗口的[子智能体](https://code.claude.com/docs/en/sub-agents.md)来处理任务。启用[智能体团队](https://code.claude.com/docs/en/agent-teams.md)后，带有 `name` 的调用可以改为启动一个[队友](https://code.claude.com/docs/en/agent-teams.md#how-claude-starts-agent-teams)。见 [Agent 工具行为](#agent-tool-behavior) | 否 |
| `Artifact` | 把一个 HTML 或 Markdown 文件发布到 claude.ai，作为[制品](https://code.claude.com/docs/en/artifacts.md)：一个私有的交互式页面。你可以用公开链接分享它，或在 Team 和 Enterprise 套餐下在组织内分享，其中公开分享需要 Owner [启用](https://code.claude.com/docs/en/artifacts.md#control-public-sharing)。需要 Pro、Max、Ultra、Team 或 Enterprise 套餐以及 `/login` 认证；见[可用性](https://code.claude.com/docs/en/artifacts.md#availability) | 是 |
| `AskUserQuestion` | 提出多项选择题，以收集需求或澄清含糊之处。问题默认会一直保持打开，直到你回答。见 [AskUserQuestion 工具行为](#askuserquestion-tool-behavior) | 否 |
| `Bash` | 在你的环境中执行 shell 命令。见 [Bash 工具行为](#bash-tool-behavior) | 是 |
| `CronCreate` | 在当前会话内安排一个循环或一次性的提示词。见[会话范围内的定时任务](https://code.claude.com/docs/en/scheduled-tasks.md) | 否 |
| `CronDelete` | 按 ID 取消一个会话范围内的定时任务 | 否 |
| `CronList` | 列出所有会话范围内的定时任务 | 否 |
| `Edit` | 对特定文件做有针对性的编辑。见 [Edit 工具行为](#edit-tool-behavior) | 是 |
| `EndConversation` | 结束会话，仅在少见的情况下使用：持续收到辱骂性输入，或你要求 Claude 结束会话并在之后确认。见 [EndConversation 工具行为](#endconversation-tool-behavior) | 否 |
| `EnterPlanMode` | 切换到计划模式，在写代码前设计方案 | 否 |
| `EnterWorktree` | 创建一个隔离的 [git worktree](https://code.claude.com/docs/en/worktrees.md) 并切换进去，或切换到一个已有的 worktree。见 [EnterWorktree 工具行为](#enterworktree-tool-behavior) | 某些 worktree |
| `ExitPlanMode` | 提交一份计划供批准，并退出计划模式 | 是 |
| `ExitWorktree` | 退出 worktree 会话，返回原始目录。对已在自己的工作目录中运行的子智能体不可用，例如使用 [`isolation: worktree`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields) 的子智能体。一旦 [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) 打开，会被移除或拒绝 | 在 v2.1.327 或更高版本上为「是」，用于在 Claude Code 无法检查某个 worktree 或发现工作有风险时移除它，比如有未推送的提交或 `git status` 列出的文件 |
| `Glob` | 基于模式匹配查找文件。在 macOS、Linux 和 WSL 上默认不存在。见 [Glob 工具行为](#glob-tool-behavior) | 否 |
| `Grep` | 在文件内容中搜索模式。在 macOS、Linux 和 WSL 上默认不存在。见 [Grep 工具行为](#grep-tool-behavior) | 否 |
| `ListAgents` | 列出 Claude 可以用 `SendMessage` 发消息的智能体：会话中的子智能体、[智能体团队](https://code.claude.com/docs/en/agent-teams.md)的队友、你本机上的其他 Claude Code 会话，以及在会话连接到[远程控制](https://code.claude.com/docs/en/remote-control.md)时，你的[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)和其他机器上的远程控制会话。支撑 `/list-agents` 命令。见[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)。需要 Claude Code v2.1.224 或更高版本，且只在[启用了跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md#availability)的会话中出现。队友行和显示本会话自身名称的第一行需要 v2.1.239 或更高版本 | 否 |
| `ListMcpResourcesTool` | 列出已连接的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)公开的资源，略过 [MCP Apps UI 资源](https://code.claude.com/docs/en/mcp.md#reference-mcp-resources)，后者是供宿主应用渲染的页面 | 否 |
| `ListPlugins` | 列出[为你的 claude.ai 账号启用的插件](https://code.claude.com/docs/en/plugins/loading.md#synced-plugins)。需要[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)或[桌面应用](https://code.claude.com/docs/en/desktop.md)。在[第三方提供方](https://code.claude.com/docs/en/third-party-integrations.md)上不可用 | 否 |
| `ListSkills` | 列出[为你的 claude.ai 账号启用的技能](https://code.claude.com/docs/en/skills.md#how-synced-skills-behave)。在与 `ListPlugins` 相同的会话中可用 | 否 |
| `LSP` | 通过语言服务器提供代码智能：跳转到定义、查找引用、报告类型错误和警告。见 [LSP 工具行为](#lsp-tool-behavior) | 否 |
| `Monitor` | 在后台运行一个命令，并把每一行输出回传给 Claude，让它能在对话进行中对日志条目、文件变化或轮询的状态作出反应。也可以打开 WebSocket，把每条进来的消息当作一个事件。见 [Monitor 工具](#monitor-tool) | 是 |
| `NotebookEdit` | 修改 Jupyter notebook 的单元格。见 [NotebookEdit 工具行为](#notebookedit-tool-behavior) | 是 |
| `PowerShell` | 原生执行 PowerShell 命令。可用性见 [PowerShell 工具](#powershell-tool) | 是 |
| `propose_skills` | 显示一张建议技能的卡片，供你审阅并保存到你的 claude.ai 账号。在某些云端会话中可用，比如云端 [Cowork](https://claude.com/docs/cowork/overview) 会话 | 否 |
| `PushNotification` | 从本地会话发送桌面通知，并在[远程控制](https://code.claude.com/docs/en/remote-control.md)下或在[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中发送手机推送。推送投递经由 Anthropic 托管的基础设施，从 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 或 Microsoft Foundry 无法访问 | 否 |
| `Read` | 读取文件的内容。见 [Read 工具行为](#read-tool-behavior) | 否 |
| `ReadMcpResourceTool` | 按 URI 读取某个特定的 MCP 资源 | 否 |
| `RemoteTrigger` | 在 claude.ai 上创建、更新、运行和列出[云端定时任务](https://code.claude.com/docs/en/routines.md)（原称 routines）。支撑 `/schedule` 命令。在 Claude Code v2.1.317 或更高版本上，创建、更改或运行任务需要权限。[`RemoteTrigger` 输入参考](https://code.claude.com/docs/en/agent-sdk/typescript#remotetrigger)记录了它的动作以及会移除该工具的组织策略。需要 Pro、Max、Ultra、Team 或 Enterprise 套餐。在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上不可用 | 某些动作 |
| `REPL` | 运行 Claude 在[代码模式](https://code.claude.com/docs/en/code-mode.md)中编写的 JavaScript。仅在代码模式开启时可用。关于 Claude Code 如何检查该代码中的工具调用，见[权限检查](https://code.claude.com/docs/en/code-mode.md#permission-checks) | 否 |
| `ReportFindings` | 以结构化列表报告代码审查的发现，每条发现包含文件、摘要和失败场景，以便 Claude Code 渲染它们，而不是把它们作为文本打印。当生效的代码审查指令要求它这样做时，Claude 会调用它。一条发现还可以带一个可选的 `category` 标识，如 `correctness` 或 `test-coverage`，在渲染出的列表中显示在文件位置旁边 | 否 |
| `ScheduleWakeup` | 重新安排[自适应节奏的 `/loop`](https://code.claude.com/docs/en/scheduled-tasks#let-claude-choose-the-interval)的下一次迭代。Claude 在每次迭代结束时调用它，来选择下一次运行的时间，从 1 分钟到 1 小时不等；你不会直接调用它。要改为结束循环，Claude 以 `stop: true` 调用它，这会取消待触发的唤醒。待触发的唤醒出现在 [Stop 钩子输入](https://code.claude.com/docs/en/hooks.md#stop-input)的 `session_crons` 中 | 否 |
| `SearchPlugins` | 搜索你的 claude.ai 插件目录。在与 `ListPlugins` 相同的会话中可用 | 否 |
| `SearchSkills` | 搜索 claude.ai 技能。在与 `ListPlugins` 相同的会话中可用 | 否 |
| `SendFeedback` | 起草一份关于 Claude Code 的反馈报告，涵盖产品问题或 Claude 在会话中的自身行为，并把它排入你机器上的队列供你审阅。在你选择发送草稿之前，Claude Code 什么都不发。见 [SendFeedback 工具行为](#sendfeedback-tool-behavior)。需要 Claude Code v2.1.238 或更高版本 | 否 |
| `SendMessage` | 给另一个智能体发消息：一个[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友、一个由 Claude [通过智能体 ID 或名称恢复](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)的[子智能体](https://code.claude.com/docs/en/sub-agents.md)，或你在本机或其他机器上的另一个 Claude Code 会话。给其他会话发消息需要 Claude Code v2.1.224 或更高版本。[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)说明了 Claude 能触达哪些会话、[消息到达时是什么样](https://code.claude.com/docs/en/cross-session-messaging.md#what-a-message-looks-like)，以及[当另一个会话空闲时 Claude 如何收到通知](https://code.claude.com/docs/en/cross-session-messaging.md#get-a-notice-when-another-session-goes-idle)。Claude 可以包含一个可选的 `summary` 输入，通常为 5-10 个词，Claude Code 会把它显示为一行预览。当 Claude 在[纯文本消息](https://code.claude.com/docs/en/cross-session-messaging.md#limitations)上省略它时，Claude Code 用消息的第一行作为摘要。对于超过 200 个字符的摘要，Claude Code 会用省略号截断 | 否 |
| `SendUserFile` | 把会话中的文件连同可选说明发送给你，让生成的报告、图表、截图或构建产物到达你的设备，而不只是在对话记录里被提到。可选的 `display` 输入控制呈现方式：`render` 在客户端内联打开文件，`attach` 只显示一张下载卡片，不设置时由客户端按文件类型决定。在[远程控制](https://code.claude.com/docs/en/remote-control.md)客户端已连接或处于[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)时可用。投递经由 Anthropic 托管的基础设施，因此该工具在 Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上不可用 | 否 |
| `ShareOnboardingGuide` | 上传 `ONBOARDING.md` 并返回一个队友可以在 Claude Code 中打开的分享链接。在指南写好后由 `/team-onboarding` 调用。面向 Team 和 Enterprise 套餐的 claude.ai 订阅用户可用 | 否 |
| `Skill` | 在主对话中执行一个[技能](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill)。对于设置了 `allowed-tools`、`disallowed-tools` 或 `hooks` 的技能，以及[来自 MCP 服务器的技能](https://code.claude.com/docs/en/mcp.md#approvals-for-mcp-skills)，可以弹出提示 | 某些技能 |
| `SubagentHandback` | 把子智能体的最终报告投递给接收该子智能体结果的对话。只在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下提供，给由 Agent 工具在本地运行、且不是 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) 的子智能体，并在终端 CLI、IDE 扩展、云端会话和 Agent SDK 中可用；分类器在报告投递前会审查它。需要 Claude Code v2.1.271 或更高版本 | 否 |
| `SuggestPluginInstall` | 显示一张[建议插件的卡片](https://code.claude.com/docs/en/claude-code-on-the-web.md#plugin-suggestions-in-the-conversation)，供你添加。在与 `ListPlugins` 相同的会话中可用 | 否 |
| `SuggestSkills` | 显示一张你可以添加的 claude.ai 技能卡片。在与 `ListPlugins` 相同的会话中可用 | 否 |
| `TaskCreate` | 在任务列表中创建一个新任务。默认只在 [Task 工具可用性](#task-tool-availability)下列出的模型上提供，其他模型需你主动启用 | 否 |
| `TaskGet` | 获取某个特定任务的完整详情。默认只在 [Task 工具可用性](#task-tool-availability)下列出的模型上提供，其他模型需你主动启用 | 否 |
| `TaskList` | 列出所有任务及其当前状态。默认只在 [Task 工具可用性](#task-tool-availability)下列出的模型上提供，其他模型需你主动启用 | 否 |
| `TaskOutput` | 在 v2.1.277 中移除。此前用于获取后台任务的输出；现在 Claude 用 `Read` 读取后台任务的[输出文件](https://code.claude.com/docs/en/interactive-mode.md#how-backgrounding-works) | 否 |
| `TaskStop` | 按 ID 停止正在运行的后台任务。它也接受一个[智能体团队队友](https://code.claude.com/docs/en/agent-teams.md)或一个具名的后台智能体，通过智能体 ID 或名称指定。当没有任务匹配该 ID 时，错误会按 ID 和描述列出正在运行的后台智能体，包括由另一个智能体派生的智能体 | 否 |
| `TaskUpdate` | 更新任务的状态、依赖、详情，或删除任务。默认只在 [Task 工具可用性](#task-tool-availability)下列出的模型上提供，其他模型需你主动启用 | 否 |
| `TodoWrite` | 管理会话的任务清单。默认禁用，改用 `TaskCreate`、`TaskGet`、`TaskList` 和 `TaskUpdate`。设置 `CLAUDE_CODE_ENABLE_TASKS=0`，可以在[拥有任务跟踪工具的会话](#task-tool-availability)中重新启用它 | 否 |
| `ToolSearch` | 当[工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)启用时，搜索并加载延迟加载的工具 | 否 |
| `WaitForMcpServers` | 等待一个或多个仍在后台连接的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)，使请求可以使用它们的工具而无需重启会话。当需要的服务器尚未连接时，Claude 会调用它。只在[工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)禁用时出现，因为启用时由 `ToolSearch` 处理等待 | 否 |
| `WebFetch` | 从指定的 URL 获取内容。见 [WebFetch 工具行为](#webfetch-tool-behavior) | 是 |
| `WebSearch` | 执行网络搜索。见 [WebSearch 工具行为](#websearch-tool-behavior) | 是 |
| `Workflow` | 运行一个[动态工作流](https://code.claude.com/docs/en/workflows.md)：一个编排许多子智能体在后台运行并返回一个合并结果的脚本 | 是 |
| `Write` | 创建或覆盖文件。见 [Write 工具行为](#write-tool-behavior) | 是 |

## 用权限规则和钩子配置工具

大多数情况下，由 Claude 决定何时使用这些工具，你在与 Claude 交互时不需要自己点名它们。你直接引用工具名，是在定义权限和其他配置的时候：

* 在设置的 [`permissions.allow`](https://code.claude.com/docs/en/settings-reference#permissions-allow) 和 [`permissions.deny`](https://code.claude.com/docs/en/settings-reference#permissions-deny) 中，以及 `/permissions` 界面里
* 在 `--allowedTools` 和 `--disallowedTools` 这两个 [CLI 参数](https://code.claude.com/docs/en/cli-reference.md)中
* 在 Agent SDK 的 [`allowedTools` 和 `disallowedTools`](https://code.claude.com/docs/en/agent-sdk/permissions#allow-and-deny-rules) 选项中
* 在[技能的 `allowed-tools`](https://code.claude.com/docs/en/skills#frontmatter-reference) frontmatter 中

这些位置都接受同一种规则格式 `ToolName(specifier)`。说明符取决于工具，有几种工具共用同一种格式：

| 规则格式 | 适用于 | 详情 |
| :- | :- | :- |
| `Bash(npm run *)` | Bash、Monitor | [命令模式匹配](https://code.claude.com/docs/en/permissions.md#bash) |
| `PowerShell(Get-ChildItem *)` | PowerShell | [命令模式匹配](https://code.claude.com/docs/en/permissions.md#powershell) |
| `Read(~/secrets/**)` | Read、Grep、Glob、LSP | [路径模式匹配](https://code.claude.com/docs/en/permissions.md#read-and-edit) |
| `Edit(/src/**)` | Edit、Write、NotebookEdit | [路径模式匹配](https://code.claude.com/docs/en/permissions.md#read-and-edit) |
| `Skill(deploy *)` | Skill | [技能名匹配](https://code.claude.com/docs/en/skills.md#restrict-claude’s-skill-access) |
| `Agent(Explore)` | Agent | [子智能体类型匹配](https://code.claude.com/docs/en/permissions.md#agent-subagents) |
| `WebFetch(domain:example.com)` | WebFetch | [域名匹配](https://code.claude.com/docs/en/permissions.md#webfetch) |
| `WebSearch` | WebSearch | 没有说明符；整体允许或拒绝该工具 |

要[匹配另一个工具的所有用法](https://code.claude.com/docs/en/permissions.md#match-all-uses-of-a-tool)，比如 `ExitPlanMode` 或 `ShareOnboardingGuide`，就不带括号写它的名字。要写更细的 deny 和 ask 规则，见[按输入参数匹配](https://code.claude.com/docs/en/permissions.md#match-by-input-parameter)。关于钩子的 `if` 条件，见[哪些工具接受模式](https://code.claude.com/docs/en/hooks-guide.md#filter-by-tool-name-and-arguments-with-the-if-field)。

一条 `Edit(...)` 的 allow 规则同时也授予对同一路径的读取权限，因此你不需要再配一条对应的 `Read(...)` 规则。一条 `Read(...)` 的 deny 规则也会在同一路径上阻止 Edit 和 Write 工具，包括在那里创建新文件，因为这两个工具都会改动 Claude 必须能读回的内容。对于 Write 工具，`Read` deny 检查需要 Claude Code v2.1.228 或更高版本。

钩子的 `matcher` 字段使用裸工具名，而不是带括号的规则格式。匹配规则见[匹配器模式](https://code.claude.com/docs/en/hooks.md#matcher-patterns)。关于各工具在钩子中传给 `tool_input` 的字段名，见 [PreToolUse 输入参考](https://code.claude.com/docs/en/hooks.md#pretooluse-input)。

## Agent 工具行为

Agent 工具在一个单独的上下文窗口中派生子智能体。子智能体自主完成它的任务，然后把结果返回给父对话。父对话看不到子智能体中间的工具调用或输出，只看得到最终结果。同一个工具还可以启动一个队友或一个 fork：

* **队友**：启用[智能体团队](https://code.claude.com/docs/en/agent-teams.md)后，带 `name` 的调用可以改为启动一个[队友](https://code.claude.com/docs/en/agent-teams.md#how-claude-starts-agent-teams)，它通过团队消息而不是返回结果来汇报
* **fork**：在开启 [fork 模式](https://code.claude.com/docs/en/sub-agents.md#turn-fork-mode-on-or-off)的地方，该工具可以启动一个 [fork 的子智能体](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，它继承完整的父对话，而不是从空白开始

要限制子智能体运行的轮数，在[子智能体定义](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields)中设置 `maxTurns`。

非 fork 的子智能体能使用哪些工具，取决于[子智能体定义](https://code.claude.com/docs/en/sub-agents.md)中的 `tools` 和 `disallowedTools` 字段：

* **两个字段都未设置**：子智能体继承所有[可用于子智能体的工具](https://code.claude.com/docs/en/sub-agents.md#available-tools)。
* **只设 `tools`**：子智能体得到列出的工具。启用 [`memory`](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory) 后，它还会得到 Read、Write 和 Edit。
* **只设 `disallowedTools`**：子智能体得到除列出者之外的每个父工具。
* **两者都设**：`disallowedTools` 优先。同时出现在两者中的工具会被移除。

无论哪种情况，最终解析出的集合都限于[可用于子智能体的工具](https://code.claude.com/docs/en/sub-agents.md#available-tools)：对子智能体不可用的工具永远不会被授予，即使列在 `tools` 中。当 `SubagentHandback` 工具表条目中的条件成立时，Claude Code 也会把该工具给子智能体，即使你没有把它写进 `tools`，或把它列在 `disallowedTools` 中。

如果 `tools` 里没有任何条目匹配到可用的工具，见[智能体将被以零个工具派生](https://code.claude.com/docs/en/errors.md#agent-would-be-spawned-with-zero-tools)。

派生子智能体本身不会弹出权限提示。子智能体运行时，Claude Code 会按你的权限规则检查它自己的工具调用。

你在哪里看到子智能体的权限提示，取决于它在前台还是后台运行。Claude Code 默认在后台运行子智能体，除了[在前台运行的几种情况](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)。

* **前台子智能体**在每次工具调用发生时，显示与主对话相同的权限提示。
* **后台子智能体**把你的主会话中的权限提示呈现出来。提示会写明是哪个子智能体在询问，按 Esc 会拒绝那一次工具调用，而不会停止子智能体。

要从一开始就[限制子智能体能触及的范围](https://code.claude.com/docs/en/sub-agents.md#control-subagent-capabilities)，收窄它的 `tools` 字段，例如把 Bash 从列表中排除，或者在设置中配置 deny 规则。

## AskUserQuestion 工具行为

Claude 在需要你做决定或澄清时，用 `AskUserQuestion` 向你提出多项选择题。通过选一个选项来回答，或通过 `Other` 行或备注字段输入你自己的文字。

### 问题自动继续超时

问题会一直保持打开，直到你回答。如果你希望某个你放着不答的问题最终关闭、让 Claude 在没有你的情况下继续，就把 [`askUserQuestionTimeout`](https://code.claude.com/docs/en/settings-reference#askuserquestiontimeout) 设置设为 `60s`、`5m` 或 `10m`，可以在你的用户 `settings.json` 中设置，也可以从 `/config` 的 **Question auto-continue timeout** 一行设置。

一个问题闲置这么久没有任何输入后，对话框会自动关闭：它提交你已经选中的选项，并告诉 Claude 你可能不在键盘旁，于是 Claude 按自己的判断继续，之后可以再问。最后 20 秒你会看到倒计时。按任意键可重启计时器。当你的终端报告其窗口处于聚焦状态时，计时器不会倒计时。

> [!NOTE]
>
> Claude 在[后台会话](https://code.claude.com/docs/en/agent-view.md)中、在[屏幕阅读器模式](https://code.claude.com/docs/en/accessibility.md)下，或在会话连接到[远程控制](https://code.claude.com/docs/en/remote-control.md)时提出的问题，会一直等到你回答。超时只适用于 `AskUserQuestion` 的多项选择题。

## Bash 工具行为

Bash 工具在单独的进程中运行每条命令。

### 命令之间会保留什么

* 在主会话中，只有在退出码为 0 的前台命令里，Claude 的 `cd` 才会延续到后续的 Bash 命令。该命令还必须结束于项目目录或某个[附加工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)内，比如你用 `--add-dir`、`/add-dir` 或设置中的 `additionalDirectories` 添加的目录。
  * 默认情况下，如果该命令结束在这些目录之外，Claude Code 会重置回项目目录，并在工具结果后追加 `Shell cwd was reset to <dir>`。
  * 要禁用这种延续，设置 `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR=1`。
  * 子智能体会话从不延续工作目录的变更。
* 环境变量不会保留。一条命令中的 `export` 在下一命令中不可用。
* Claude Code 启动一个非交互式 shell，对 Zsh source `~/.zshrc`、对 Bash source `~/.bashrc`，并把它捕获的别名、函数和 shell 选项应用到 Bash 命令上。

在启动 Claude Code 之前先激活你的 virtualenv 或 conda 环境。要让环境变量在 Bash 命令之间保留，在启动 Claude Code 之前把 [`CLAUDE_ENV_FILE`](https://code.claude.com/docs/en/env-vars) 设为一个 shell 脚本，或用 [SessionStart 钩子](https://code.claude.com/docs/en/hooks.md#persist-environment-variables)动态填充它。

### 超时和输出限制

每条命令都在超时限制下运行，由 Claude 管理：当它希望某条命令运行得比默认值更久时，会在该次调用中传入 `timeout` 参数。

两个[环境变量](https://code.claude.com/docs/en/env-vars.md)控制 Claude 从一条前台命令拿到什么：

* `BASH_DEFAULT_TIMEOUT_MS` —— Claude 不传超时值时的默认值；开箱即用为 2 分钟
* `BASH_MAX_TIMEOUT_MS` —— 与默认值一起，设定给 Claude 所请求值封顶的上限：生效的上限是两者中较大的那个，开箱即用为 10 分钟

在具有[后台命令时限](#time-limit-for-background-commands)的会话中，对于 Claude 在后台启动的命令，`timeout` 转而设定该命令在后台可以运行多久，使用该时限单独的默认值和最大值。[PowerShell 工具](#powershell-tool)遵循同样的超时规则，也读取这两个变量。

#### 输出限制

Claude Code 在命令运行过程中把它的输出流式写入一个工作文件；输出超过 5 GB 的命令会被终止。命令结束后，Claude Code 从该文件读回输出，读回量不超过下面描述的回读窗口。有多少输出内联到达 Claude，取决于 Claude Code 是否把该结果视为失败：

| 结果 | Claude 得到什么 |
| :- | :- |
| 有效 | 默认内联返回大约 30,000 个字符。超过后，返回保存到会话目录的文件的路径（超过 64 MiB 会被截断），外加最多 2,000 个字符的预览。预览显示输出的开头，在某些[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中显示开头和结尾。Claude 需要其余内容时读取或搜索该文件 |
| 失败 | 内联返回大约最多 10,000 个字符；超过后，从回读窗口中截取该长度的首尾摘录，不带文件路径 |

只有当 Claude Code 把退出码 1 认定为该命令的良性结果时，退出 1 的命令才算作 Bash 工具的有效结果：`grep`、`rg`、`egrep`、`fgrep`、`find`、`diff`、`test` 和 `[`，外加 `git diff` 和 `git grep`。其他任何退出 1 的命令都算失败，即使退出 1 是良性的信息性结果：`pgrep` 和 `jq -e` 的无匹配，`cmp` 的文件不同。

[`BASH_MAX_OUTPUT_LENGTH`](https://code.claude.com/docs/en/env-vars) 设定 Claude Code 从工作文件读回多少字符的输出到命令结果中：默认 30,000，硬上限 150,000。如果你的命令经常超出这个窗口，比如冗长的构建或完整的测试套件日志，就调高它。调高它会扩大回读窗口，而失败命令的摘录也是从这个窗口截取的。它不会提高内联上限：超过内联上限的有效结果无论此变量如何，都会以文件路径加预览的形式到达。

要改变有效结果内联到达 Claude 的量，改为设置 [`bashOutputMaxChars`](https://code.claude.com/docs/en/settings-reference#bashoutputmaxchars)，最多 128,000 个字符。它会同时设定内联上限和回读窗口的大小，此后 Claude Code 会忽略 `BASH_MAX_OUTPUT_LENGTH`。需要 Claude Code v2.1.261 或更高版本。

### 后台命令

对于开发服务器或监视构建这类长时间运行的进程，Claude 可以设置 `run_in_background: true`，把命令作为后台任务启动，并在它运行期间继续工作。用 `/tasks` 列出和停止后台任务。你在那里、或从桌面应用这样的已连接客户端停止一个任务后，Claude 会继续往下走，而不是等它。如果命令是由某个子智能体启动的，继续往下走的是那个子智能体。

#### 后台命令何时停止

[前台子智能体](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)启动的命令，在该子智能体运行结束时停止，无论它是完成、失败还是被中断。由主对话或后台子智能体启动的命令，在最终回复之后会继续运行，直到它退出、被停止或达到[时限](#time-limit-for-background-commands)。

当主对话启动的命令仍在运行时，带 `-p` 参数的非交互模式运行会[在给出结果后保持打开](https://code.claude.com/docs/en/headless.md#background-tasks-at-exit)，直到该命令退出或达到时限。后台子智能体启动的命令会在该运行退出时被停止。

#### 后台命令的时限

在无人值守运行的会话中，比如带 `-p` 参数的运行、Agent SDK 应用、CI 作业或云端会话，后台 Bash 和 PowerShell 命令有时限。你从终端、桌面应用或 VS Code 扩展操作的本地会话，后台命令没有时限。

该时限需要 Claude Code v2.1.285 或更高版本。在 v2.1.288 之前，它适用于每个会话。

时限从命令进入后台的那一刻开始计算：

* Claude 在后台启动的命令得到 30 分钟，或 Claude 随 `run_in_background` 传入的 `timeout`，上限为 2 小时
* 在前台启动、然后在超时时转入后台的命令，从转入时起得到 30 分钟

在带 `-p` 参数、提示词以文本形式而非通过 `--input-format stream-json` 传入的运行中，两个默认值都是 10 分钟而不是 30 分钟。

当后台命令达到时限时，Claude Code 会停止它并告诉 Claude 原因，如果工作仍需要，Claude 可以用更长的 `timeout` 重新启动该命令。停止通知为 `Background command "<description>" was stopped after reaching its background time limit`。

#### 提高后台命令的时限

有两个[环境变量](https://code.claude.com/docs/en/env-vars.md)可以提高这些时限，对 Bash 和 PowerShell 命令都一样。两者都以毫秒为单位，且都不能缩短时限：更低的值会让默认值和 2 小时上限保持不变。

* 把 `BASH_DEFAULT_TIMEOUT_MS` 设为高于 `1800000`，用该值取代 30 分钟的默认值，对 Claude 未传 `timeout` 启动的命令和转入后台的命令都适用。在提示词以文本形式传入的 `-p` 运行中，任何高于 `600000` 的值会取代其 10 分钟的默认值
* 把 `BASH_MAX_TIMEOUT_MS` 设为高于 `7200000`，可把 2 小时的上限提高到该值。把 `BASH_DEFAULT_TIMEOUT_MS` 设为高于 `7200000` 也会以同样方式提高上限

#### 转入后台的前台命令

当前台命令到超时仍未完成时，Claude Code 会把它转入后台而不是停止它，除非该命令以 `sleep` 开头。

设置 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`](https://code.claude.com/docs/en/env-vars#variables) 或在[精简模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)下运行会禁用自动转后台，于是达到超时的命令会被停止。

转入后台的命令，其结果会说明发生了什么：

* 当超时触发转后台时，结果会明确报告：`Command did not complete within its 120s timeout and was moved to the background`，其中的秒数与实际生效的超时一致，后面跟着任务 ID 和输出正在写入的文件的路径。
* 在交互式会话中，[后台子智能体的](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)命令可能在 3 分钟后、超时之前就转入后台。此时结果包含 `Command was moved to the background (ID: <id>) after running for 180s`。
* 转入后台的命令中的 `cd`、`pushd`、`popd` 或 `chdir` 永远不会延续：结果会说明 `Session cwd remains <dir>; directory changes made by the backgrounded command do not apply to subsequent commands.`，因此 Claude 不会对一个并未发生的目录变更采取行动。

### Linux 和 WSL 上的内存限制

在 Linux 和 WSL 上，把 [`CLAUDE_CODE_TOOL_MEMORY_LIMIT`](https://code.claude.com/docs/en/env-vars#variables) 设为 `4G` 这样的尺寸，以限制 Bash、PowerShell 和 [Monitor](#monitor-tool) 工具命令可以使用的内存，这样一次失控的构建不会占掉会话其余部分需要的内存。需要 Claude Code v2.1.233 或更高版本。在 v2.1.246 之前，Monitor 工具命令在这个限制之外运行。

* 尺寸可以写成字节数，或带 `K`、`M`、`G`、`T` 后缀。设为 `0`、`off`、`false`、`no` 或 `none` 可关闭限制。Claude Code 会忽略它无法按尺寸读取的其他值，比如 `4e9`。
* Claude Code 把一个会话的所有 Bash、PowerShell 和 Monitor 命令都算在同一个上限里，而不是每条命令单独计算。
* Claude Code 用 memory cgroup 施加该限制。当它无法建立 cgroup 时，命令在没有限制的情况下运行，`claude --debug` 的调试日志会说明原因。
* 在 Claude Code 启动的第一个进程打开该限制，或因关闭值、cgroup 设置失败而关闭它之后，Claude Code 会一直沿用该结果，直到你重新启动。要应用更改后或删除后的值，或修复后的设置，请再次启动 `claude`。
* 当命令无法保持在上限之下时，内核会杀掉一个命令，而它的结果中没有任何内容提到这个限制。

Claude Code 也可以把它启动的其他种类的进程算进同一个限制。把 [`CLAUDE_CODE_TOOL_MEMORY_CGROUP_EXCLUDE`](https://code.claude.com/docs/en/env-vars#variables) 设为一个逗号分隔的种类列表，列出要豁免于该限制的种类；Claude Code 会对不在你列表上的每一种施加限制。设为 `none` 限制所有种类，设为 `all-new` 只限制 Bash、PowerShell 和 Monitor 工具命令。需要 Claude Code v2.1.246 或更高版本。可以命名的种类：

* `mcp`：本地 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)
* `lsp`：[语言服务器](#lsp-tool-behavior)
* `hooks`：[钩子](https://code.claude.com/docs/en/hooks.md)命令
* `plugin`：[插件](https://code.claude.com/docs/en/plugins/overview.md)运行的命令
* `helper`：Claude Code 自己的辅助命令，比如 `git`
* `agent`：子 Claude Code 进程，比如[智能体队友](https://code.claude.com/docs/en/agent-teams.md)

无论你列了什么，这些规则都适用：

* **未知名称**：Claude Code 忽略它不认识的名称
* **变量未设置**：Claude Code 从 Anthropic 从服务器下发的配置中取得其他受限种类的集合，该集合可能随时间变化，因此当你需要一个不变的集合时，就设置该变量
* **权限把关钩子**：即使所有种类都受限，Claude Code 也会把能阻止或改变某个动作结果的钩子，以及这类钩子调用的任何 MCP 服务器，排除在限制之外，这样内核杀掉一个权限把关钩子时，不会让它本来在阻止的动作得以进行

## Edit 工具行为

Edit 工具做精确的字符串替换。它接收 `old_string` 和 `new_string`，把前者替换为后者。

一次编辑要生效，必须通过这些检查。在其中任何一项之前，被 [`Read` deny 规则](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules)匹配的路径会被拒绝，包括在那里创建新文件。

* **先读后改**：Claude 在当前对话中先读取文件再编辑它，被 [`PARTIAL view` 提示](#large-files)截断的读取不算数。Claude Opus 4.6、Claude Haiku 4.5 及更早的模型总是要求先读。较新的模型可以编辑一个未读过的文件，前提是读取它不需要权限提示，且 Read 工具可用。
* **匹配**：`old_string` 必须与文件中写的内容完全一致。哪怕只差一个空白字符或缩进，也会匹配不上。
* **唯一性**：`old_string` 必须只出现一次。当它出现多次时，Claude 要么提供一个更长的、带足够上下文以定位其中一处的字符串，要么设置 `replace_all: true` 全部替换。

一个在 Claude 上次读取之后在磁盘上发生过变化的文件，仍可以编辑，前提是 `old_string` 与当前内容完全且无歧义地匹配，并且 Claude Code 可以无提示地读取该文件。与文件当前内容匹配保证了这样做是安全的，结果会注明该文件带有其他改动，以便 Claude 在依赖周围内容的编辑之前重新读取它。在任何其他情况下，比如 `old_string` 已过时，或匹配到多处却没有 `replace_all`，Claude 会在编辑前重新读取文件。

Claude 在用 `cat` 或 `grep` 这样的 Bash 命令查看文件后，也可以编辑它而无需另外的 Read。这些命令是 `cat`、`nl`、`bat`、`batcat`、`head`、`tail`、`sed -n 'X,Yp'`、`grep`、`egrep`、`fgrep` 和 `rg`，每条只对一个文件运行，不带管道或重定向。如果命令没有打印文件的任何文本，比如搜索没有匹配到内容，先读后改的检查仍然适用。

当 Claude 以这种方式查看文件时，Claude Code 还会加载适用于该文件的[子目录 `CLAUDE.md`](https://code.claude.com/docs/en/memory#how-claude-md-files-load)和[路径范围的规则](https://code.claude.com/docs/en/memory.md#path-specific-rules)。关于你的 `Read` 和 `Edit` deny 规则覆盖哪些 Bash 命令，见 [Read 和 Edit 权限规则](https://code.claude.com/docs/en/permissions.md#read-and-edit)。

### 在 Perforce 中保护只读文件

要防止 Edit、Write 和 NotebookEdit 覆盖 Perforce 工作区中的只读文件，把 [`CLAUDE_CODE_PERFORCE_MODE`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`。这些工具随后会拒绝修改只读文件，并告诉 Claude 先运行 `p4 edit`。

### 非 UTF-8 文件

Edit、Write 和 [NotebookEdit](#notebookedit-tool-behavior) 工具会拒绝修改不是有效 UTF-8、且缺少小端 UTF-16 字节序标记的文件。被拒绝的文件包括以 Windows-1252 或 Shift-JIS 这类旧编码保存的非 ASCII 文本、二进制文件，以及含无效字节序列的 UTF-8。

[错误消息](https://code.claude.com/docs/en/errors.md#file-is-not-valid-utf-8)告诉 Claude 用一个保持文件编码的 shell 命令来做改动，或先询问你是否要把文件转换为 UTF-8。Claude 仍可以通过删除该文件再用 Write 创建来替换一个被拒绝的文件。新文件是 UTF-8，因此原编码会丢失。

## EndConversation 工具行为

EndConversation 工具结束当前会话。Claude 只在两种情况下使用它：

* 在 Claude 给出明确警告并且未能扭转对话之后，你仍继续发送辱骂性消息
* 你明确要求 Claude 结束会话，然后在 Claude 询问你是否仍要继续时加以确认

一般的沮丧、爆粗口，或任务进展不顺，都不算；请求有害内容也不算，Claude 会拒绝这类请求而不是结束会话。Claude Code 沿用与 claude.ai 相同的做法，后者可以[结束极少数的一类聊天](https://www.anthropic.com/research/end-subset-conversations)。

Claude 结束一个交互式会话后，会话会锁定。新的提示词和大多数命令会返回 `Claude ended this conversation. Start a new session (or /clear) to continue.`，只有 `/clear`、`/resume`、`/help`、`/exit` 和 `/feedback` 仍可运行。Claude Code 在会话记录中记下结束这一事实，因此恢复一个已结束的会话会恢复锁定；会话的历史不会被删除。

用 `-p` 参数在[非交互模式](https://code.claude.com/docs/en/headless.md)下恢复一个已结束的会话会报错并以代码 1 退出，这样脚本就不会把已结束的运行读作成功。

该工具从不请求权限，[PreToolUse 钩子](https://code.claude.com/docs/en/hooks.md#pretooluse)对它也不运行。只要还有其他工具存在，你也无法阻止它：点名 `EndConversation` 的 [deny 和 ask 规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)不生效，`--disallowedTools` 和 `--tools` 列表也无法移除它。这一豁免是有意为之：该工具除了结束对话之外什么都不做，从不读取或修改文件或数据，而这类保护措施只有在其适用的会话无法把它关掉时才成立。当你的 deny 规则移除了其他所有工具、同时也匹配 `EndConversation`（`"*"` 就是如此）时，Claude Code 也会移除它，而不是把它留成唯一的工具，除非有 allow 规则明确点名 `EndConversation`。一个移除了其他所有工具但不匹配 `EndConversation` 的 deny 列表会让它保留。

[子智能体](https://code.claude.com/docs/en/sub-agents.md)永远拿不到该工具。共享主对话工具列表的后台任务能看到它，但在那里调用它不会结束任何东西。

只有在以下条件全部成立时，该工具才会出现：

* **模型**：会话的模型是 Claude Opus 4.8、Claude Sonnet 5、Claude Fable 5，或这些系列中某一系列的更高版本。
* **界面**：交互式终端会话，包括 IDE 集成终端里的 `claude` 会话，[JetBrains 插件](https://code.claude.com/docs/en/jetbrains.md)就是以这种方式运行它的。其他界面不包含该工具，比如：
  * 非交互的 `-p` 运行
  * 通过 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) TypeScript 和 Python 包启动的会话
  * [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)面板，它自带一个 CLI
  * [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)
  * [云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)
* **启动模式**：不是 [`--bare`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) 会话。精简模式只加载 shell 和文件工具，因此该工具在那里从不被注册。
* **提供方**：在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、[Google Cloud 的 Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md) 或 [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 上不可用，通过[云网关](https://code.claude.com/docs/en/claude-apps-gateway)登录的会话也不可用。

## EnterWorktree 工具行为

EnterWorktree 工具创建一个隔离的 [git worktree](https://code.claude.com/docs/en/worktrees.md) 并切换进去。给定 `path` 时，它切换到已有的 worktree，而不是新建一个。

* **`path` 可以指定哪些 worktree**：首次进入时，目标可以是当前仓库的 worktree。在一个包含其他仓库的仓库中，它也可以是嵌套在其中的某个仓库的 worktree。
* **何时会提示你**：`.claude/worktrees/` 之外的 `path` 会在进入前请求你的批准，因为它会把会话的工作目录和写权限移到那个位置。新建 worktree 以及 `.claude/worktrees/` 下的路径不会提示。在 v2.1.206 之前，Claude 进入 `.claude/worktrees/` 之外的路径不会提示。
* **从 worktree 内部**：在 worktree 会话内部，只有 `path` 形式可用，目标必须位于会话仓库的 `.claude/worktrees/` 下。对于工作目录被固定住的子智能体也是如此，比如 [`isolation: worktree`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)。
* **工具缺失时**：一旦 [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) 打开，Claude Code 会移除 `EnterWorktree` 和 `ExitWorktree`，或拒绝调用它们。要在 worktree 中继续工作，见 [Claude 没有 `EnterWorktree` 工具](https://code.claude.com/docs/en/worktrees#claude-has-no-enterworktree-tool)。

## Glob 工具行为

Glob 工具按名称模式查找文件。在 Windows 上，它是默认工具集的一部分。在 macOS、Linux 和 WSL 上，Claude Code 把 Glob 和 [Grep](#grep-tool-behavior) 排除在默认工具集之外，Claude 改用 Bash 工具通过 `find` 和 `grep` 搜索。在 Claude 的 shell 里，这两条命令运行的是 `bfs` 和 `ugrep` 的内嵌版本，搜索会以 `Bash` 调用的形式到达你的钩子和权限规则。

在 macOS、Linux 和 WSL 上，以下情况下你会重新得到 Glob 和 Grep 工具：

* 你在启动会话时在 [`--tools` 或 `--allowedTools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 中点名 `Glob` 或 `Grep`，或在对应的 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 选项中这样做。用 `--tools` 你会得到所列出的那些；在 `--allowedTools` 中点名任一工具会恢复两者。设置文件中的 allow 规则没有这个效果。
* 一条权限 [deny 规则](https://code.claude.com/docs/en/permissions.md#match-all-uses-of-a-tool)、`--disallowedTools` 参数或 [`--restricted`](https://code.claude.com/docs/en/cli-reference#cli-flags) 把 `Bash` 从会话中移除。
* 一个[子智能体](https://code.claude.com/docs/en/sub-agents.md#available-tools)在其 `tools` 字段中列出 `Glob` 或 `Grep`，并省略 `Bash`。所列工具只为该子智能体恢复，或当它通过 [`--agent`](https://code.claude.com/docs/en/sub-agents#invoke-subagents-explicitly) 或 `agent` 设置作为主会话智能体运行时，为整个会话恢复。

Glob 支持标准 glob 语法，包括用于递归目录匹配的 `**`：

* `**/*.js` 匹配任意深度的所有 `.js` 文件
* `src/**/*.ts` 匹配 `src/` 下的所有 `.ts` 文件
* `*.{json,yaml}` 匹配当前目录中的 `.json` 和 `.yaml` 文件

结果按修改时间排序，上限为 100 个文件。如果触及上限，Claude 会在结果中看到一个截断标志，可以收窄模式。

Glob 默认不遵守 `.gitignore`，因此它会在受跟踪的文件旁边找到被 gitignore 的文件。这一点与 [Grep](#grep-tool-behavior) 不同，后者会跳过被 gitignore 的文件。要让 Glob 遵守 `.gitignore`，在启动 Claude Code 之前设置 `CLAUDE_CODE_GLOB_NO_IGNORE=false`。

Claude Code 在检查搜索目录是否存在之前，就先决定一次 Glob 调用的权限。对于[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外一个不存在的 `path`，它仍会执行读取权限检查，因此对某个路径的权限提示并不意味着该路径存在。

包含空字节的 `pattern` 或 `path` 值会返回一个错误，要求 Claude 移除它。

## Grep 工具行为

Grep 工具在文件内容中搜索模式。在 macOS、Linux 和 WSL 上，Grep 在与 Glob 相同的条件下默认不存在。关于两个工具何时可用，见 [Glob 工具行为](#glob-tool-behavior)。

Grep 构建在 [ripgrep](https://github.com/BurntSushi/ripgrep) 上，使用 ripgrep 的正则语法，而不是 POSIX grep。含有正则元字符的模式需要转义。例如，在 Go 代码中查找 `interface{}` 需要使用模式 `interface\{\}`。

被 ripgrep 拒绝的模式、glob 或文件类型会返回一个包含 ripgrep 诊断信息的错误，这样 Claude 可以修正输入并重新搜索。在 v2.1.208 之前，Claude Code 会把被拒绝的输入报告为 `No files found`，而不是错误，即使被搜索的文本确实存在于目标文件中。

三种输出模式控制返回什么：

* `files_with_matches`：只有文件路径，没有行内容。这是默认值。
* `content`：匹配的行，带文件和行号。当工具的 `offset` 参数指向某个有匹配的模式最后一处匹配之后时，Grep 返回 `No entries at this offset`，于是 Claude 会放宽或重置偏移量，而不是断定该模式没有匹配。
* `count`：每个文件的匹配数，后面是所有匹配文件的总计。即使工具的 `head_limit` 或 `offset` 参数截断了列出的逐文件条目，总计仍覆盖每一处匹配。

Claude 可以用 `glob` 参数按文件限定结果，比如 `**/*.tsx`，或用 `type` 参数按语言限定，比如 `py` 或 `rust`。默认情况下，模式在单行内匹配。Claude 可以设置 `multiline: true` 跨行边界匹配。

Grep 遵守 `.gitignore`，因此被 gitignore 的文件会被跳过。要搜索一个被 gitignore 的文件，Claude 直接传入它的路径。

Claude Code 在检查搜索的 `path` 是否存在之前，就先决定一次 Grep 调用的权限。对于[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外一个不存在的 `path`，它仍会执行读取权限检查，因此对某个路径的权限提示并不意味着该路径存在。

## LSP 工具行为

LSP 工具从运行中的语言服务器给 Claude 提供代码智能。每次文件编辑后，它会自动报告类型错误和警告，让 Claude 无需单独的构建步骤就能修复问题。Claude 也可以直接调用它来浏览代码：

* 跳转到符号的定义
* 查找对某个符号的所有引用
* 获取某个位置上的类型信息
* 列出文件中的符号
* 在整个工作区中按名称搜索符号
* 查找某个接口的实现
* 追踪调用层级

在你为你的语言安装[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)之前，Claude Code 让该工具保持不生效。在[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，Claude Code 不启动插件的语言服务器，因此 LSP 工具在那里保持不生效。Claude Code 从插件取得语言服务器的配置，服务器二进制文件由你自己安装。

对于语言服务器无法启动的文件，Claude Code 对每次 LSP 调用返回错误结果。

## Monitor 工具

Monitor 工具让 Claude 在后台监视某个东西，并在它变化时作出反应，而不暂停对话。可以让 Claude：

* 跟踪一个日志文件，并在错误出现时标记出来
* 轮询一个 PR 或 CI 作业，并在状态变化时报告
* 监视一个目录的文件变化
* 跟踪你指定的任何长时间运行脚本的输出
* 连接到 WebSocket 数据流，并在每条消息到达时报告

对大多数监视，Claude 写一个小脚本，在后台运行它，并在每一行输出到达时收到它。对于已经在推送事件的服务器，Claude 可以打开一个 [WebSocket](#websocket-source)，而不用运行脚本。

Claude 启动的每次监视都有截止时间：默认 5 分钟，最多 30 分钟；在用 `-p` 给出单条提示词的[非交互](https://code.claude.com/docs/en/headless.md)运行中最多 10 分钟。

到截止时间监视结束。Claude 会收到一次通知，因此如果仍然需要，它可以重新启动监视。

让 Claude 取消监视，或结束会话，即可停止监视。当你停止一个启动了监视的[子智能体](https://code.claude.com/docs/en/sub-agents.md)时，比如从 `/tasks` 中停止，那些监视会随它一起停止。

Monitor 运行命令时使用与 [Bash 相同的权限规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)，因此你为 Bash 设置的 `allow` 和 `deny` 模式在这里同样适用。在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)生效期间，Claude Code 会搁置点名 `Monitor` 本身的 allow 规则，以及它[丢弃的其他宽泛 allow 规则](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)，因此分类器会像审查 Bash 命令那样审查 Monitor 命令。

在以下情况下，Monitor 需要最低版本或 Git Bash：

* **最低版本**：在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上，或设置了 `DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，Monitor 需要 Claude Code v2.1.310 或更高版本。该要求在[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)关闭时适用
* **Windows**：只有在安装了 [Git Bash](https://code.claude.com/docs/en/setup.md#set-up-on-windows) 时该工具才可用

插件可以声明监视，在插件生效时自动启动，而不必让 Claude 来启动它们。见[插件监视](https://code.claude.com/docs/en/plugins/components.md#monitors)。

### WebSocket 来源

当服务器已经通过 WebSocket 推送事件时，Claude 可以直接连接它，而不用写轮询脚本。每种 socket 活动要么变成一个事件，要么结束监视：

* **文本消息**：每条变成一个事件，即使消息跨越多行。
* **二进制消息**：不传递。Claude 改为收到一行占位文本，比如 `[binary frame, 512 bytes]`。
* **大于 1 MiB 的消息**：监视结束，所以在存在过滤数据流的地方订阅过滤后的数据流。
* **socket 关闭**：监视结束，Claude 收到关闭码。

WebSocket 监视使用 `ws` 输入代替 `command`，单次 Monitor 调用不能把两者组合。`ws` 输入有两个字段：

| 字段 | 必填 | 描述 |
| :- | :- | :- |
| `url` | 是 | 要连接的端点。必须是 `ws://` 或 `wss://` URL，不含内嵌凭据或空白，且只使用 ASCII 字符 |
| `protocols` | 否 | 在握手中提供的 WebSocket 子协议名称。每一项必须是有效的子协议 token，且列表不能含重复项 |

`timeout_ms` 截止时间也适用于 WebSocket 监视：监视在截止时间结束，`TaskStop` 可以提前取消它。

没有 `Monitor` allow 规则时，Claude 打开 WebSocket 之前会提示你；在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下改由分类器决定，除非有 [ask 规则](#bash-rules-that-deny-or-prompt-for-websocket-watches)适用。提示中不提供跳过同一主机后续提示的选项。

#### WebSocket 监视被拒绝的地址和主机

Claude Code 拒绝指向私有地址、链路本地地址或云元数据地址的 URL，包括你机器解析到这些地址的主机名。在[代理](https://code.claude.com/docs/en/network-config.md#proxy-configuration)之后，监视可以访问私有、链路本地或云元数据地址，除非代理阻止它，因为 Claude Code 不检查代理查到的地址。Claude Code 也拒绝 `sandbox.network.deniedDomains` 中的主机，以及当托管设置中设置了 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly) 时，托管允许列表之外的任何主机。

如果代理之后的监视失败并报 `could not resolve <host>`，请以 [`CLAUDE_CODE_PROXY_RESOLVES_HOSTS`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1` 重启 Claude Code v2.1.319 或更高版本，让代理去解析主机名。

#### 会拒绝或提示 WebSocket 监视的 Bash 规则

如果 Claude Code 拒绝一次打开 WebSocket 的 `Monitor` 调用，找一条写作 `Bash` 或 `Bash(*)` 的 [deny 或 ask 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)。如果它在你已有 `Monitor` allow 规则的情况下仍提示该调用，也做同样的查找。一条针对所有 Bash 命令的规则也会覆盖这些 WebSocket 监视：

* **deny 规则**：如果规则在会话启动时已就位，Claude 就没有 Monitor 工具，因此无法启动该监视。如果你在会话进行中添加该规则，Claude 的下一次 `Monitor` 调用会被拒绝。拒绝信息为 `Permission to use Monitor has been denied: it runs code as Bash does, and a rule denies Bash.`
* **ask 规则**：系统会要求你批准该监视。allow 规则、`PreToolUse` 钩子、`bypassPermissions` 模式或自动模式分类器都不能替你批准它。你可以从一个 [`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)批准它。在无人能回答的地方，比如 `dontAsk` 模式下，Claude Code 会拒绝该监视。

要让这些监视运行，把规则收窄到你指的那些命令，比如 `Bash(rm *)`。

ask 规则，以及你在会话进行中添加的 deny 规则，在 Claude Code v2.1.319 或更高版本中覆盖这些监视。

## NotebookEdit 工具行为

NotebookEdit 一次修改 Jupyter notebook 的一个单元格，通过 `cell_id` 定位单元格。

三种编辑模式控制对目标单元格做什么：

* `replace`：覆盖单元格的源代码。这是默认值。
* `insert`：在目标之后添加一个新单元格。没有 `cell_id` 时，新单元格放在 notebook 的开头。需要把 `cell_type` 设为 `code` 或 `markdown`。
* `delete`：移除目标单元格。

NotebookEdit 拒绝修改某些[非 UTF-8 文件](#non-utf-8-files)，比如一个 Windows-1252 编码的 notebook。

权限规则使用 `Edit(...)` 路径格式。像 `Edit(notebooks/**)` 这样的规则覆盖对该目录中文件的 NotebookEdit 调用。

### 替换单元格会清除文件中已保存的输出

当 NotebookEdit 替换一个代码单元格时，它的执行计数和已保存的输出会被清除。要恢复输出，请重新运行该单元格，以及任何使用它定义的函数或变量的单元格。VS Code 的流程见[使用 Jupyter notebook](https://code.claude.com/docs/en/vs-code.md#work-with-jupyter-notebooks)。

## PowerShell 工具

PowerShell 工具让 Claude 原生运行 PowerShell 命令。在 Windows 上，这意味着命令在 PowerShell 中运行，而不是经由 Git Bash。该工具如何变为可用取决于你的平台：

* **没有 Git Bash 的 Windows**：该工具自动启用。
* **安装了 Git Bash 的 Windows**：对 claude.ai 和 Console 账号，该工具默认开启；在 Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 会话中，设置 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` 以启用，或设为 `0` 以关闭。
* **Linux、macOS 和 WSL**：该工具需要主动启用。

你的 [PreToolUse 钩子](https://code.claude.com/docs/en/hooks.md#powershell)在 `tool_input.command` 中收到该工具的命令字符串，字段与 Bash 工具相同。

在检查 shell 命令的钩子中匹配 `Bash|PowerShell`；[PowerShell 钩子输入部分](https://code.claude.com/docs/en/hooks.md#powershell)解释了为什么只匹配 `Bash` 不够。

### 启用 PowerShell 工具

在你的环境中或在 `settings.json` 中设置 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`：

```json
{
  "env": {
    "CLAUDE_CODE_USE_POWERSHELL_TOOL": "1"
  }
}
```

在 Windows 上，把该变量设为 `0` 可关闭该工具。在 Linux、macOS 和 WSL 上，该工具需要 PowerShell 7 或更高版本：安装 `pwsh` 并确保它在你的 `PATH` 中。

在 Windows 上，Claude Code 会自动检测 PowerShell 7+ 的 `pwsh.exe`，并回退到 PowerShell 5.1 的 `powershell.exe`。该工具启用时，Claude 把 PowerShell 当作主 shell。安装了 Git Bash 时，Bash 工具仍可用于 POSIX 脚本。

Claude Code 仅以进程范围用 `-ExecutionPolicy Bypass` 启动 PowerShell，因此 `.ps1` 脚本和模块导入在默认的 Windows 安装上可以工作，而无需更改机器的策略。进程范围的绕过不会覆盖组策略 `MachinePolicy` 或 `UserPolicy`，因此企业策略仍然有效。要改为遵守机器实际生效的执行策略，设置 `CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1`。

### Bash deny 规则也会关闭 PowerShell 工具

在安装了 Git Bash 的 Windows 上，拒绝 Bash 也会为该会话关闭 PowerShell 工具。这适用于 `Bash(git push *)` 这类限定范围的规则，也适用于裸的 `Bash`，以及来自你的某个设置文件或 `--disallowedTools` 的规则。Claude Code 这样做是因为 `Bash` 规则不限制 PowerShell 工具，后者有[自己的权限规则](https://code.claude.com/docs/en/permissions.md#powershell)。如果让 PowerShell 保持开启，Claude 就可能在那里运行你的规则在 Bash 中拒绝的东西。

要在有一条 Bash deny 规则的同时保持 PowerShell 工具开启，做以下任一件事：

* 在你的环境中或在设置文件的 `env` 块中设置 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`，如[启用 PowerShell 工具](#enable-the-powershell-tool)所示。
* 向设置文件添加一条限定范围的 [`PowerShell` 权限规则](https://code.claude.com/docs/en/permissions#powershell)，比如 `PowerShell(git push *)` deny 规则。

没有其中任何一项时，一条限定范围的 Bash deny 规则会让 Bash 工具保持可用，而 Claude Code 会在没有警告的情况下关闭 PowerShell。一条移除整个 Bash 工具的规则会让 Claude 在该会话中没有 shell 工具。

### 设置、钩子和技能中的 shell 选择

还有三项设置控制在哪里使用 PowerShell：

* [`settings.json`](https://code.claude.com/docs/en/settings-reference#all-settings) 中的 `"defaultShell": "powershell"`：让交互式 `!` 命令经由 PowerShell 执行。需要启用 PowerShell 工具。
* 单个[命令钩子](https://code.claude.com/docs/en/hooks.md#command-hook-fields)上的 `"shell": "powershell"`：在 PowerShell 中运行该钩子。钩子直接启动 PowerShell，因此无论 `CLAUDE_CODE_USE_POWERSHELL_TOOL` 如何，这都有效。
* [技能 frontmatter](https://code.claude.com/docs/en/skills.md#frontmatter-reference)中的 `shell: powershell`：在 PowerShell 中运行 `` !`command` `` 块。需要启用 PowerShell 工具。

### PowerShell 命令中的工作目录和变量

默认情况下，当主会话中的前台 PowerShell 命令结束在你的[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外时，Claude Code 会重置回项目目录。要在每条命令后都重置，设置 `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR=1`。

PowerShell 命令会收到钩子通过 `CLAUDE_ENV_FILE` 持久化的变量，条件见 [PowerShell 命令中持久化的变量](https://code.claude.com/docs/en/hooks.md#persisted-variables-in-powershell-commands)。需要 Claude Code v2.1.296 或更高版本。

### PowerShell 中搜索和 `git diff` 的退出码 1

如果 Claude 在 PowerShell 工具中运行一个没有匹配到任何内容的 `grep` 或 `rg` 搜索时显示 `Error: Exit code 1`，该搜索并没有失败。你不需要做任何事。当搜索是更长命令的一部分时，可能出现该错误。例如，当 `rg` 以代码 1 退出时，`rg foo | Out-Null` 会显示错误，而 `rg foo` 不会。

PowerShell 工具可以把来自 `grep`、`rg`、`egrep`、`fgrep`、`findstr`、`git grep` 和 `git diff` 的退出码 1 算作正常结果。这些搜索用退出码 1 报告无匹配。对 `git diff` 而言，退出码 1 表示文件有差异。在带 `shell: powershell` 的技能中，Claude 运行时会显示该错误的命令[算作失败](https://code.claude.com/docs/en/skills.md#when-an-injected-command-fails)。

### Windows 编码和退出码

* 在 PowerShell 5.1 上，用 `>` 和 `>>` 的重定向写入 UTF-8 文件
* Claude Code 把通过管道传给原生命令标准输入的文本编码为 UTF-8
* Claude Code 捕获错误输出时不含 ANSI 转义序列
* 子进程等待标准输入的命令会收到文件结束符，而不是挂起
* 如果 `where.exe` 没有找到匹配，或 `fc.exe`、`diff.exe` 发现文件有差异，结果可能显示 `Error: Exit code 1`，尽管命令并没有失败。你不需要做任何事。
* 如果 `robocopy` 的 1 到 7 的退出码显示为错误，复制并没有失败，你不需要做任何事。`robocopy` 用 0 到 7 的退出码报告结果，比如已复制的文件，失败时用 8 或更高的代码。

### 预览限制

在预览期间，PowerShell 工具有以下已知限制：

* 不加载 PowerShell 配置文件
* 在 Windows 上不支持沙箱

## Read 工具行为

Read 工具接收一个文件路径，返回带行号的内容。

读取空文件会返回一条提示，说明文件存在但内容为空；`offset` 超过最后一行会返回一条提示，给出文件的行数。

除纯文本之外，Read 还处理几种文件类型：

* **图片**：PNG、JPEG、GIF 和 WebP 文件以 Claude 能看到的视觉内容返回，而不是原始字节。Claude Code 在发送前调整大图尺寸并重新压缩，以符合模型的图片大小限制，因此 Claude 可能看到的是一张大截图的缩小版。

  如果 Claude 漏掉了大图中精细的像素级细节，让它裁出你关心的区域（比如通过 Bash 用 ImageMagick），然后读取裁出的部分。

  Read 拒绝大于 128 MB 的图片文件，错误信息会让 Claude 调整图片尺寸或导出一份更小的副本，然后读取那份副本。如果 Claude 在错误处停下而没有这样做，见[文件太大，无法作为图片读取](https://code.claude.com/docs/en/errors.md#file-is-too-large-to-read-as-an-image)。
* **PDF**：Claude 整份读取短的 `.pdf` 文件。对于超过 10 页的 PDF，它用 `pages` 参数按范围读取，比如 `"1-5"`，一次最多 20 页。按页范围读取会用 poppler-utils 中的 `pdftoppm` 渲染页面，所以在 macOS 上用 `brew install poppler`、在 Debian 和 Ubuntu 上用 `apt-get install poppler-utils` 安装它。在 Windows 和其他平台上，安装一个把 `pdftoppm` 放到你 `PATH` 中的 poppler 构建。没有它，按页范围读取会失败并报 `pdftoppm is not installed`。
* **Jupyter notebook**：`.ipynb` 文件返回所有单元格及其输出，包括代码、markdown 和可视化。单元格合计超过 256 KB，或超过[令牌限制](#large-files)的 notebook 改为返回错误。Claude Code 拒绝读取超过 100 MB 的 notebook 文件；错误会告诉 Claude 如何改用 shell 命令读取 notebook 的一部分，比如一段单元格。

Read 只读取文件，不读取目录。Claude 用 `ls` 这样的 shell 命令列出目录内容。

Read 拒绝扩展名被它视为二进制的文件，比如 `.xlsx`、`.parquet`、`.heic` 或 `.zip`。被拒绝后 Claude 会继续工作：如果有适用于该文件类型的技能，错误会推荐它，否则推荐一个读取该格式的 shell 命令或脚本。如果你 [`@` 提及](https://code.claude.com/docs/en/common-workflows#reference-files-and-directories)了一个 Read 拒绝的文件，Claude 收到文件的路径，但收不到内容。

### 大文件

Claude 可以读取比单次 Read 调用所返回内容更大的文本文件。默认一次调用最多返回 25,000 个 token，或你在 [`CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`](https://code.claude.com/docs/en/env-vars) 中设置的值，并拒绝整个超过 256 KB 的文件，所以 Claude 用 `offset` 和 `limit` 分页读取更大的文件。在 Claude Code v2.1.296 或更高版本上，它可以在需要时（例如你要求给出整个文件）设置 `allow_large: true`，改为一次调用读取整个文件或一段很长的行范围。这种读取按会话[上下文窗口](https://code.claude.com/docs/en/context-window.md)中剩余的容量来确定大小，而不是按默认限制。图片、PDF 和 notebook 仍保持各自的限制。

当读取超出默认限制时，Claude 收到什么：

* **整个文件超出令牌限制**：文件的第一页，并带一条 `PARTIAL view` 提示，说明它收到了文件的多少内容，以及如何用 `offset` 和 `limit` 读取更多
* **整个文件超过 256 KB，或带 `offset` 或 `limit` 的读取超出令牌限制**：一个错误，让它用 `offset` 和 `limit` 读取一部分，或改用 [Grep](#grep-tool-behavior) 搜索特定内容

## SendFeedback 工具行为

Claude 起草的反馈是 Claude 替你写的一份关于 Claude Code 的反馈报告。它需要 Claude Code v2.1.238 或更高版本。Claude Code 把每份草稿保存在你机器上的 `~/.claude/feedback/drafts/` 下，在你发送之前什么都不会到达 Anthropic。Claude 在以下情况下用 SendFeedback 工具起草一份：

* 某个工具或命令一直失败
* 它无法帮你处理你要求的事
* 你指出它犯的错误，或它自己注意到一个错误
* 你要求它提交反馈

### Claude 起草时你会看到什么

Claude 把草稿排入队列后，你会看到提示词上方有一张带草稿标题的卡片。按 `1` 查看草稿，连按两次 `2` 按原样发送，或按 `0` 忽略它。被忽略的草稿仍留在你的队列中。你忽略一张卡片后，Claude Code 会询问是否关闭 Claude 起草的反馈。在你拒绝两次之后，它就不再询问。

默认情况下，一个会话中最多显示三张卡片；Anthropic 可以从服务器端调整该上限，无需发布新版本。超过上限之后，以及每当你把 [`feedbackDrafts`](https://code.claude.com/docs/en/settings-reference#feedbackdrafts) 设为 `quiet` 时，你只会在提示词页脚看到已排队草稿的数量。

### 审阅和编辑草稿

不带参数运行 `/feedback` 打开你的队列。它列出你所有会话中每一份已排队的草稿，包括你忽略过或从未看到过卡片的草稿。选一份草稿打开审阅，在那里你可以：

* 编辑标题、领域和详情
* 把 **Send transcript** 设为 `yes` 或 `no`。当 Claude 排队该草稿的那个会话的对话记录仍然可用时，它初始为 `yes`，会把那段对话发送给 Anthropic；`no` 则只发送报告
* 发送草稿、丢弃它，或留在队列中稍后处理

要改为自己写一份报告，按 `w` 打开标准反馈对话框。在 `/feedback` 后带上文字，以及 `/bug`，会直接打开该对话框。

### 发送草稿

你发送一份草稿时，Claude Code 以与 `/feedback` 报告相同的方式提交它，适用相同的[保留策略](https://code.claude.com/docs/en/data-usage.md#feedback-using-the-%2Ffeedback-command)，并从你的机器上删除该草稿。从卡片发送时，它会显示 `✓ Sent`；从队列发送时，它会关闭并给出一个回执 ID。

报告包含：

* 你的标题、领域和详情
* 环境信息，比如你的 Claude Code 版本、操作系统和模型
* 最近 API 请求的 ID
* 对话记录，当你在审阅界面把 **Send transcript** 保持为 `yes` 时。从卡片发送从不包含对话记录

Claude Code 在本地草稿中保留你的工作目录，以便找到对话记录，但不会发送该目录。

在[启用零数据保留的组织](https://code.claude.com/docs/en/zero-data-retention.md#features-disabled-under-zdr)中，以及应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织中，Claude Code 会把 SendFeedback 工具排除在你的会话之外。如果启用了零数据保留的组织中的某个会话仍然提供该工具，草稿会留在你的机器上，发送会失败并报 `Feedback collection is not available for organizations with custom data retention policies.`

### 丢弃或保留草稿

你丢弃一份草稿时，Claude Code 会从你的机器上删除它。你留在队列中的草稿会在 30 天后过期，或在 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) 更短时按后者过期。队列在你所有会话中一共保存 10 份草稿，当 Claude 排入第 11 份时，Claude Code 会删除最旧的那份。当你运行 `/exit` 而该会话的草稿仍在队列中时，Claude Code 会在退出前询问是审阅还是丢弃它们。

### 关闭 Claude 起草的反馈

在 `/config` 中把 **Claude-drafted feedback** 设为 `off`，这会写入 [`feedbackDrafts`](https://code.claude.com/docs/en/settings-reference#feedbackdrafts) 设置；或为单个会话设置 [`CLAUDE_CODE_SEND_FEEDBACK=0`](https://code.claude.com/docs/en/env-vars)。用其中任一项，Claude 都无法排队草稿。要保持起草开启但不显示卡片，改为把 `feedbackDrafts` 设为 `quiet`。管理员可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置 `feedbackDrafts`，它优先于你自己的设置。

### 没有 Claude 起草反馈的会话

Claude Code 在你自己机器上、使用 Claude API 而非云提供方的交互式终端会话中包含该工具。它把该工具排除在以下之外：

* 非交互的 `-p` 运行和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 会话，它们没有可用于审阅队列的界面
* [云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)，它们无法写入你机器上的队列
* 在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、[Google Cloud 的 Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md) 或 [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 上的会话
* 通过 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)并以其自己的密钥或令牌访问 Claude 的会话
* 你设置了 [`CLAUDE_CODE_SEND_FEEDBACK=0`](https://code.claude.com/docs/en/env-vars) 或 [`DISABLE_FEEDBACK_COMMAND=1`](https://code.claude.com/docs/en/env-vars)、把 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 设为任何非空值，或关闭了[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话
* 已关闭产品反馈的组织、[启用零数据保留的组织](https://code.claude.com/docs/en/zero-data-retention.md#features-disabled-under-zdr)，以及应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织
* Claude Code [在一次被拒绝的报告后停止提供反馈](https://code.claude.com/docs/en/errors.md#feedback-is-disabled-by-your-organizations-policy)的会话

## Task 工具可用性

任务跟踪工具 `TaskCreate`、`TaskGet`、`TaskUpdate`、`TaskList` 和 `TodoWrite`，默认只在 Opus 4.7、Sonnet 4.6、Haiku 4.5 及更早的模型上可用。在工具可用的任何地方，你会得到四个 Task 工具；当你设置 [`CLAUDE_CODE_ENABLE_TASKS=0`](https://code.claude.com/docs/en/env-vars) 时，改为得到 `TodoWrite`。

在其他所有模型上，除非你主动启用，Claude Code 会把这些工具排除在外。对于 Claude Code 不认识的模型 ID 也是如此，比如通过 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)提供的自定义模型名。在较新的模型上，Claude 无需书面的清单就能跟踪多步工作，而这些工具的定义和提醒会占用上下文。没有这些工具时，Claude 在工作过程中不会向[任务列表](https://code.claude.com/docs/en/interactive-mode.md#task-list)添加任何内容。

如果你想在一个默认没有这些工具的模型上使用它们，做以下任一件事：

* 在启动 Claude Code 之前导出 [`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`](https://code.claude.com/docs/en/env-vars)，例如 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude`。Claude Code 随后会在每个模型和每个提供方上提供同样的工具
* 在 [`--allowedTools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 中点名其中一个工具，例如 `claude --allowedTools TaskCreate`
* 在 [`--tools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 中列出这些工具，它会把会话的内置工具限制为所列出的那些。把你想要的工具和你使用的其他内置工具一起包含进去
* 在 Agent SDK 中，[`allowedTools` 和 `tools` 选项](https://code.claude.com/docs/en/agent-sdk/todo-tracking#model-availability)的作用与这两个参数相同

在[后台会话](https://code.claude.com/docs/en/agent-view.md)和[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，Claude Code 在每个模型上都提供同样的工具，无论是否列出。

这里描述的默认集合适用于 Claude Code v2.1.268 及更高版本。

### 子智能体和智能体团队中的任务跟踪工具

只有当你的会话拥有任务跟踪工具时，子智能体才有这些工具，无论子智能体运行的是什么模型。进程内的[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友在你的会话拥有这些工具时也拥有它们。分屏（[split-pane](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)）队友是一个独立的 Claude Code 进程，它[继承](https://code.claude.com/docs/en/agent-teams.md#permissions)你的 `--tools` 列表和 deny 规则，而不继承 `--allowedTools`，所以要检查你设置的内容：

* **没有 `--tools` 列表或 deny 规则，且队友的 `CLAUDE_CODE_ENABLE_TODO_TOOLS` 未设置**：队友拥有它自己模型默认带有的任务跟踪工具。
* **`CLAUDE_CODE_ENABLE_TODO_TOOLS` 在你的 shell 中导出**：Claude Code 传给队友一组固定的环境变量，不含你导出的那一个。要也为队友设置它，在你的 shell 中通过运行 `claude --settings '{"env":{"CLAUDE_CODE_ENABLE_TODO_TOOLS":"1"}}'` 来启动会话。队友也会得到你的 [`--settings`](https://code.claude.com/docs/en/settings#change-a-setting-for-one-session) 值。
* **`--tools` 点名了任务跟踪工具**：队友在任何模型上都有它们。
* **某个任务跟踪工具不在 `--tools` 中，或被 deny 规则点名**：队友缺少该工具。

没有 Task 工具时，智能体通过消息与它的团队协调，而不是通过[共享任务列表](https://code.claude.com/docs/en/agent-teams.md#assign-and-claim-tasks)。

## WebFetch 工具行为

Claude 用 WebFetch 在网页上查东西。URL 可以来自你，也可以来自 Claude，比如来自一个 [WebSearch](#websearch-tool-behavior) 结果。对大多数页面，Claude 看不到全文。它提出一个关于该页面的问题，由另一次模型调用读取页面并返回答案。

### 允许一个域名

终端和 VS Code 会话[默认以自动模式启动](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)。在自动模式下，抓取之前你不会看到提示，除非域名匹配某条 `ask` 规则。改由[分类器](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)审查该抓取，它可以阻止它。在手动模式和 `acceptEdits` 模式下，Claude Code 会请求你的权限。

要提前批准一个域名，向[设置文件](https://code.claude.com/docs/en/settings.md)添加一条 allow 规则，或在提示提供该选项时选择 **Yes, and don't ask again for `<domain>`**。这个示例允许 `example.com`：

```json
{
  "permissions": {
    "allow": ["WebFetch(domain:example.com)"]
  }
}
```

要确认，在会话中运行 `/permissions`。对话框会列出该规则。选中它可以查看它来自哪个设置。

| 要允许 | 使用这条规则 |
| :- | :- |
| 一个域名 | `WebFetch(domain:example.com)` |
| 它的子域名 | `WebFetch(domain:*.example.com)` |
| 每个站点 | `WebFetch` 或 `WebFetch(domain:*)`。见[两者的区别](https://code.claude.com/docs/en/permissions.md#allow-or-deny-every-fetch)。 |

有了 `domain:` allow 规则，[沙箱中的 Bash 命令](https://code.claude.com/docs/en/sandboxing.md#network-isolation)也可以访问该域名，除非[沙箱锁定](https://code.claude.com/docs/en/sandboxing.md#keep-developers-from-widening-the-policy)让沙箱忽略该规则。

### 阻止某个站点或关闭 WebFetch

| 目标 | 怎么做 |
| :- | :- |
| 阻止一个域名 | 把它的 `WebFetch(domain:...)` 规则加到 `deny` |
| 要求某个域名必须提示 | 把它的 `WebFetch(domain:...)` 规则加到 `ask` |
| 关闭 WebFetch | 把 `WebFetch` 加到 `deny`，或把 [`CLAUDE_CODE_DISABLE_WEB_FETCH`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1` |

在沙箱之外，如果 Bash 被允许，Claude 仍可以用 `curl`、`wget` 或其他工具访问任何 URL。见[各工具的权限规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)。

要把一条 `WebFetch` 规则应用到你的组织，把它放进[托管设置](https://code.claude.com/docs/en/managed-settings.md)。

### 排查意外的 WebFetch 提示和拒绝

如果一次抓取被阻止或被拒绝，或你看到意料之外的权限提示、或完全没有提示，在第一列中找到你看到的情况。

| 症状 | 修复 |
| :- | :- |
| 对你已允许的域名，抓取失败 | 该 URL 还必须通过 [WebFetch 域名安全检查](https://code.claude.com/docs/en/data-usage.md#webfetch-domain-safety-check)，除非你用 [`skipWebFetchPreflight`](https://code.claude.com/docs/en/settings-reference#skipwebfetchpreflight) 关闭该检查。见 [WebFetch 域名安全检查失败](https://code.claude.com/docs/en/errors.md#webfetch-domain-safety-check-failed)。 |
| 在自动模式下，抓取被阻止且你看不到提示 | 为该域名添加一条 allow 规则。如果是分类器阻止了抓取，你也可以在终端打开 `/permissions`，在 **Recently blocked** 标签下[批准该抓取](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)，好让 Claude 重试。 |
| 在 `claude -p` 或 Agent SDK 中，抓取被拒绝 | 这些运行[以手动模式启动](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-non-interactive-run-starts-in)，需要批准的调用会被拒绝。添加一条 allow 规则，或以自动模式启动。 |
| 你自己设置文件中的规则没有效果 | 如果你的组织设置了 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)，Claude Code 会忽略该规则。请管理员把它加到托管设置中。 |
| 把域名加到沙箱的 [`allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains) 后仍然提示 | WebFetch 不读那个列表，所以要添加一条 WebFetch allow 规则 |
| 对未允许的域名没有提示 | Claude Code 对一组内置的预批准文档域名跳过提示，在 `auto` 和 `bypassPermissions` 模式下也是如此。要仍然要求提示，为该域名添加一条 `ask` 规则。沙箱中的 Bash 命令不继承预批准的集合。 |
| claude.ai 的制品链接又带来一次提示 | 见[阅读与你分享的制品](https://code.claude.com/docs/en/artifacts.md#read-an-artifact-shared-with-you) |

### 排查失败的 WebFetch 请求

如果 Claude 说它无法抓取某个页面，在第一列中找出发生了什么。

| 症状 | 修复 |
| :- | :- |
| 在云端会话中，Claude 说网络阻止了该域名 | 在那里一条 allow 规则不够。还要[把该域名加入](https://code.claude.com/docs/en/cloud-environments.md#allow-specific-domains)云环境的网络访问。 |
| Claude 无法抓取本地或内网服务器 | WebFetch [拒绝 `localhost`](https://code.claude.com/docs/en/errors#webfetch-cannot-fetch-localhost) 以及任何不含点的主机名。让 Claude 通过 Bash 工具用 `curl` 访问该服务器。 |
| Claude 报告一次重定向并停在那里 | 让 Claude 抓取新的 URL。当重定向对主机的改变超过添加或去掉 `www.` 时，WebFetch 返回新 URL 而不返回页面内容。 |
| Claude 说下载超时 | 下载在五分钟后失败。要改变该限制，设置 [`CLAUDE_CODE_WEBFETCH_DEADLINE_MS`](https://code.claude.com/docs/en/env-vars#variables)。 |

### 排查缺失或过期的页面内容

Claude 的回复可能漏掉页面上任何 Claude 没有问到的内容。在终端中按 `Ctrl+O` 可以看到 Claude 问了什么、收到了什么答案。

| 症状 | 修复 |
| :- | :- |
| Claude 说页面没有涵盖你确定存在的内容 | 让 Claude 重新抓取该页面并告诉它要找什么。要原始页面，让它通过 Bash 工具对该 URL 运行 `curl`。 |
| Claude 漏掉长页面的结尾，或说其中一部分没有被读取 | 让 Claude 抓取页面的下一部分。这需要 Claude Code v2.1.290 或更高版本。[`web-fetch` 子智能体](#web-fetch-subagent)会完整读取最多约 48,000 个字符的页面，而 Claude 调用 WebFetch 时它读取前 100,000 个字符。 |
| Claude 描述的是某次近期变更之前的页面 | WebFetch 会复用它的页面副本 15 分钟。要改变时长，设置 [`CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS`](https://code.claude.com/docs/en/env-vars#variables)。 |

### 查明 WebFetch 为何不可用

如果 Claude 无法抓取任何页面，在会话中运行 `/status`，检查 `Organization configuration` 和 `Organization policy` 两行：

* **`Organization configuration` 列出 `HIPAA`**：WebFetch 已关闭。见[开发者会在 Claude Code 中看到什么](https://code.claude.com/docs/en/hipaa-setup.md#what-developers-see-in-claude-code)。
* **`Organization policy` 报告策略未加载并点名网络抓取**：按该行给出的任何修复建议操作。一个允许它的策略加载后，WebFetch 无需重启即可再次可用。

如果 `/status` 两者都不显示，在[设置文件](https://code.claude.com/docs/en/settings.md#find-or-create-your-settings-files)的 `deny` 下找 `WebFetch`，或找设为 `1` 的 `CLAUDE_CODE_DISABLE_WEB_FETCH`。要重新开启 WebFetch，移除该规则，或取消该变量的设置并启动一个新会话。请管理员移除[托管设置](https://code.claude.com/docs/en/settings.md#check-what-your-organization-enforces)中的规则。

### web-fetch 子智能体

`web-fetch` 是 Claude Code 内置的、替 Claude 读取网页的[子智能体](https://code.claude.com/docs/en/sub-agents.md#built-in-subagents)。当 Claude 需要某个页面时，它调用 [Agent 工具](#agent-tool-behavior)把 URL 和一个关于该页面的问题传给 `web-fetch`。该子智能体调用 WebFetch，读取页面，并把答案发给 Claude。

当你在 Claude Code v2.1.287 或更高版本上以 claude.ai 账号登录时，你的会话可以使用该子智能体。没有它时，Claude 自己调用 WebFetch，由 Claude Code 用于[后台任务](https://code.claude.com/docs/en/model-config.md#environment-variables)的模型读取页面。在如下配置中该子智能体是关闭的：

* 你[关闭了该子智能体](#turn-off-the-web-fetch-subagent)
* 你在 Claude Code v2.1.330 或更高版本上通过 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)连接
* Claude Code [不获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，比如在 Amazon Bedrock 上或设置了 `DISABLE_TELEMETRY` 时

这些迹象表明页面是由该子智能体抓取的：

* **终端**：权限提示的标题是 `Fetch · from the web-fetch agent`。以 `Received` 开头的那一行只显示一个大小，比如 `Received 87 bytes`。
* **VS Code**：抓取显示为一行 **Agent**
* **桌面应用或 claude.ai/code**：抓取显示为一行，打开后是一个子智能体面板
* **`claude -p` 或 Agent SDK**：在 [`system/init` 事件](https://code.claude.com/docs/en/headless#read-session-metadata)中，`agents` 列出 `web-fetch`，而 `tools` 不列出 `WebFetch`

#### web-fetch 子智能体运行在哪个模型上

默认情况下，`web-fetch` 子智能体运行在 `haiku` [模型别名](https://code.claude.com/docs/en/model-config.md#model-aliases)所指向的模型上。如果该子智能体无法使用那个模型，比如你的 [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 允许列表把它排除在外，它就运行在启动它的对话所用的同一模型上。要自己选择模型，[让每个子智能体都运行在一个模型上](https://code.claude.com/docs/en/sub-agents.md#run-every-subagent-on-one-model)。

#### web-fetch 子智能体与规则、钩子和 CLAUDE.md

你的 `WebFetch` [权限规则](https://code.claude.com/docs/en/permissions.md#webfetch)适用于 `web-fetch` 子智能体抓取的页面，匹配 `WebFetch` 的 `PreToolUse` 和 `PostToolUse` [钩子](https://code.claude.com/docs/en/hooks.md)也是如此。

| 你的配置 | 使用子智能体后有什么变化 | 该怎么做 |
| :- | :- | :- |
| 关于抓取哪些页面的 CLAUDE.md 指令 | 该子智能体启动时没有你的 CLAUDE.md 文件，包括你组织的托管版本 | 用 `WebFetch` 权限规则限制抓取 |
| `SubagentStart` 或 `SubagentStop` 钩子 | 对该子智能体只运行[托管设置](https://code.claude.com/docs/en/managed-settings.md)中定义的钩子 | 在任何其他设置文件中，使用匹配 `WebFetch` 的 `PreToolUse` 或 `PostToolUse` 钩子 |
| 解析 `WebFetch` 结果的 `PostToolUse` 钩子 | 结果是页面文本。当 Claude 自己调用 WebFetch 时，结果是对 Claude 问题的答案。 | 在钩子中同时处理页面文本和答案 |
| 阻止 `Agent` 调用的 `PreToolUse` 钩子 | Claude 用 `Agent` 工具启动子智能体，因此页面不会被抓取 | [关闭该子智能体](#turn-off-the-web-fetch-subagent) |

#### 关闭 web-fetch 子智能体

当你的配置依赖 Claude 自己调用 WebFetch 时，关闭 `web-fetch` 子智能体，例如当某个 `PreToolUse` 钩子阻止所有 `Agent` 调用时。把这条 [deny 规则](https://code.claude.com/docs/en/sub-agents.md#disable-specific-subagents)加到[设置文件](https://code.claude.com/docs/en/settings.md)中，或加到托管设置中以覆盖你的组织：

```json
{
  "permissions": {
    "deny": ["Agent(web-fetch)"]
  }
}
```

要确认，启动一个新会话，让 Claude 抓取一个页面，并检查[子智能体的迹象](#web-fetch-subagent)没有出现。在 `system/init` 事件中，`tools` 重新列出 `WebFetch`，而 `agents` 仍列出 `web-fetch`。

如果你的组织设置了 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)，Claude Code 会忽略你自己设置文件中的 deny 规则，因此请管理员把它加到托管设置中。

### 识别发往你站点的 WebFetch 请求

WebFetch 会设置一个以 `Claude-User` 开头的 `User-Agent` 头，以及一个偏好 Markdown 而非 HTML 的 `Accept` 头，这样支持内容协商的服务器可以直接返回 Markdown。

## WebSearch 工具行为

WebSearch 对 Anthropic 的[网络搜索](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)后端运行一次查询，返回结果标题和 URL。它不抓取结果页面。要读取 Claude 在搜索结果中找到的页面，它会接着用 [WebFetch](#webfetch-tool-behavior)。

该工具每次调用最多发出八次后端搜索。Claude 可以用 `allowed_domains` 把结果限定为只包含某些主机，或用 `blocked_domains` 排除它们。两个列表不能在单次调用中组合。

当搜索请求遇到过载的 API 时，Claude Code 会以退避策略重试；仍然失败的调用返回错误结果。

WebSearch 权限规则不接受说明符。`allow` 或 `deny` 中裸的 `WebSearch` 条目是唯一的形式。

搜索后端不可配置。要用其他提供方搜索，添加一个公开搜索工具的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)。

> [!NOTE]
>
> WebSearch 在 Claude API、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、[Google Cloud 上的 Claude 模型（Anthropic 托管）](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md)和 Microsoft Foundry 上可用。在 Google Cloud 的 Agent Platform 上，它适用于 Opus 4、Sonnet 4、Haiku 4.5 及更高版本。Amazon Bedrock 不公开服务端的网络搜索工具。

### 会话搜索限制

一个交互式终端会话有 200 次 WebSearch 调用的限制。来自主对话和[子智能体](https://code.claude.com/docs/en/sub-agents.md)的搜索（比如并行调研展开）都计入同一个限制。

当会话达到上限时，搜索在对话中显示为什么也没做的调用。Claude 会收到一条通知，告诉它用已收集的信息继续，在回答中说明这一点，如果它需要更多搜索，就请你提高上限。

要获得更多搜索，可以提高上限、等待限制回填，或开始一个新对话：

* **提高上限**：把 [`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`](https://code.claude.com/docs/en/env-vars#variables) 环境变量设为一个正整数，比如 `500`。上限可以提高，但不能关闭。
* **等待回填**：在 Claude Code v2.1.290 或更高版本上，交互式终端会话的限制以大约每小时 100 次调用回填。要改变速率，把 [`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`](https://code.claude.com/docs/en/env-vars#variables) 设为一个每小时的调用数，比如 `50`。
* **开始新对话**：在 Claude Code 提示符下运行 [`/clear`](https://code.claude.com/docs/en/commands#all-commands) 也会重置计数。如果清理后仍有能继续派生子智能体的工作存活，比如一个正在运行的工作流，计数则改为延续下去。

在带 `-p` 的[非交互模式](https://code.claude.com/docs/en/headless.md)中和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 中，限制按轮次而非按会话计算。一轮从你发送一条消息开始，到 Claude 完成回复结束。当你在此之后发送下一条消息或开始一次新的 `claude -p` 运行时，限制会重置，即使使用 [`--continue` 或 `--resume`](https://code.claude.com/docs/en/headless#continue-conversations) 也是如此。要更多搜索，提高 [`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`](https://code.claude.com/docs/en/env-vars#variables)，或用 [`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`](https://code.claude.com/docs/en/env-vars#variables) 设置回填速率。

## Write 工具行为

Write 工具用提供的完整内容创建新文件或覆盖已有文件。Write 拒绝覆盖某些[非 UTF-8 文件](#non-utf-8-files)，比如 Shift-JIS 文本。

Claude 在覆盖一个已有文件之前是否必须在当前对话中读取它，取决于模型和文件：

* Claude Opus 4.6、Claude Haiku 4.5 及更早的模型总是要求先读，因此对一个未读过的已有文件执行 Write 会失败并报错。
* 较新的模型可以覆盖一个它在本会话中从未读过的文件，条件与[先读后改](#edit-tool-behavior)相同：读取它不需要权限提示，且 Read 工具可用。
* Jupyter notebook，以及 Claude 只收到 [`PARTIAL view` 提示](#large-files)的部分读取的文件，在每个模型上都要求先读。

这一约束不适用于新文件。

用 Bash 查看文件也能满足这一要求，适用 [Edit 工具行为](#edit-tool-behavior)中描述的相同规则。

对于已有文件的部分修改，Claude 用 Edit 而不是 Write。

## 检查哪些工具可用

你的确切工具集取决于你的提供方、平台和设置。要检查一个运行中的会话加载了什么，直接问 Claude：

```text
What tools do you have access to?
```

Claude 会给出一个对话式的概述。要确切的 MCP 工具名，运行 `/mcp`。

> [!NOTE]
>
> [advisor 工具](https://code.claude.com/docs/en/advisor.md)是由 API 运行的[服务端工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)，而不是 Claude Code 实现的工具。它没有你可以在权限规则或钩子匹配器中引用的名称。

## 另见

* [MCP 服务器](https://code.claude.com/docs/en/mcp.md)：通过连接外部服务器添加自定义工具
* [权限](https://code.claude.com/docs/en/permissions.md)：权限系统、规则语法和按工具的模式
* [子智能体](https://code.claude.com/docs/en/sub-agents.md)：为子智能体配置工具访问权限
* [钩子](https://code.claude.com/docs/en/hooks-guide.md)：在工具执行前后运行自定义命令
