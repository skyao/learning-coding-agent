---
title: "文档：向其他 Claude Code 会话发送消息"
linkTitle: "跨会话消息"
date: 2026-12-15
originalTitle: "Message your other Claude Code sessions"
sourceUrl: "https://code.claude.com/docs/en/cross-session-messaging"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：跨会话消息功能让 Claude 在一个 Claude Code 会话中向另一个会话发送消息，消息仅是 Claude 写的文本，不包含发送方的对话历史或文件。该功能要求 macOS 和 Linux（含 WSL 2）上 Claude Code v2.1.224 或更高版本，原生 Windows 上要求 v2.1.234 或更高版本，满足要求后默认开启。Claude 通过 ListAgents 发现目标、用 SendMessage 发送，可在会话间传递发现、状态或决定；从 v2.1.232 起可用 @ 提及指定会话，v2.1.236 起可请求在被监视会话下次空闲或退出时收到一次通知，12 小时内无通知则丢弃订阅。接收方可设置 crossSessionInbound 为 accept、hold 或 refuse 控制入站消息；本机消息经每会话套接字或命名管道传输，不经过 Anthropic 服务器；跨机器会话消息经 Anthropic 服务器和 Remote Control 传输，云会话消息则经 Anthropic 服务器直接到达。

**保留理由**：说明了跨会话消息的发送与接收机制、通知订阅、入站控制、跨机器传输路径以及版本与安全限制等操作细节。

---

向你的其他 Claude Code 会话发送消息

> 让 Claude 列出并向你这台机器上的其他 Claude Code 会话发送消息，也可触达其他机器上或云端的会话。

> [!NOTE]
>
> 跨会话消息（cross-session messaging）需要 macOS 和 Linux（包括 WSL 2 内的 Linux）上的 Claude Code v2.1.224 或更高版本。在原生 Windows 上，需要 Claude Code v2.1.234 或更高版本。当会话满足要求时，消息功能默认开启，无需启用任何东西。提供商要求和如何确认会话已具备该功能的说明见[可用性](#availability)。

跨会话消息让 Claude 能把一条消息从你的一个 Claude Code 会话投递到另一个会话。当一个会话中的变更破坏了另一个会话正在构建的内容时，Claude 可以在你注意到之前警告该会话。当一个会话解决了另一个会话正被阻塞的问题时，Claude 可以把答案传过去。

消息是一个 Claude 写给另一个 Claude 的一段文本，绝不是发送方的对话历史或文件。如需转移整个对话或其上下文，请改用[恢复会话](https://code.claude.com/docs/en/sessions.md#resume-a-session)。

## 何时使用跨会话消息

当一个会话在任务进行中拥有另一个会话所需的信息时，就使用消息功能。Claude 看到需要时可以先自行发送消息，例如在做出影响另一个会话正在做的工作的变更之后；你也可以要求它发送。常见情形包括：

* **交接发现**：当一个会话发现破坏性变更或做出决定时，Claude 将其总结给正在处理受影响区域的会话，而不必由你在那里重新解释。
* **协调并行工作树（worktree）**：当多个会话在各自的[工作树](https://code.claude.com/docs/en/worktrees.md)中处理同一个仓库时，Claude 可以告诉其他会话合并了什么。
* **从长时间运行的工作获取状态**：让迁移或测试运行向你正在关注的会话汇报，或者你直接在那里询问它。如果该会话在这台机器上，Claude 还可以[请求在该会话下次空闲或退出时收到一次通知](#get-a-notice-when-another-session-goes-idle)。
* **跨机器发送消息**：触达你在另一台机器上或云端的某个会话。

## 向另一个会话发送消息

当你的一个会话得知了另一个会话需要的信息，例如一项发现、一个状态或一个决定时，Claude 会把它传递过去，而不用你在终端之间复制粘贴。Claude 用 `ListAgents` 发现目标，用 `SendMessage` 发送，因此你从不亲自调用这两个工具。Claude 可以不经要求就决定发送消息，你也可以提示它发送。

要亲自发出提示，告诉 Claude 你想让另一个会话知道或做什么。下面这个例子是你输入的提示词，而不是 Claude 发出的消息：

```text
Ask the session running in my other terminal whether the migration finished
```

实际消息由 Claude 自己撰写，因此你的提示词可以把内容留给 Claude 决定。下面这个提示词要求一份总结，但未规定措辞，Claude 发送的内容会有所不同：

```text
Explain what we just did to the session working on the payments API
```

要自己指定目标，可以在提示词中提及该会话：输入 `@` 后跟会话名称的前几个字母，然后从自动补全列表中选择该会话，方式与 [@ 提及子代理](https://code.claude.com/docs/en/sub-agents.md#invoke-subagents-explicitly)相同。需要 Claude Code v2.1.232 或更高版本。Claude Code 会插入该提及，例如 `@api-worker`，并告诉 Claude 它指代哪个会话，因此 Claude 无需先列出你的会话就能向该会话发送消息。下面这个提示词通过提及来指定目标：

```text
Let @api-worker know the schema migration finished
```

自动补全会列出你这台机器上其他活跃会话。有两种情况需要的不仅是名称前几个字母：

* **位于这台机器之外的会话**：云端或远程控制（Remote Control）会话只有在 Claude 列出过或向你这台机器之外的会话发送过消息之后才会出现在自动补全中，因此请先让 Claude 列出它们。
* **名称包含空格或字母、数字、连字符和下划线之外的其他字符**：用双引号括起来输入，例如 `@"release notes"`。当你从自动补全中选择该会话时，Claude Code 会为你插入引号。

你也可以不用选择器直接输入提及。当有多个活跃会话响应所提及的名称时，Claude 会在发送前询问你指的是哪一个。

关于 Claude 撰写的消息到达时是什么样子（包括一个示例），见[消息长什么样](#what-a-message-looks-like)。

### 消息投递

接收方的 Claude 会在活跃回合的工具调用间隙读取消息。当接收方会话空闲时，Claude Code 会以该消息开启一个新回合。

来自另一个会话的消息以纯文本形式到达。如果消息用 `@` 提及了某个文件或 [MCP 资源](https://code.claude.com/docs/en/mcp.md#use-mcp-resources)，Claude 看到的就是原样写出的提及，Claude Code 不会附加任何内容，无论该消息是开启新回合还是在回合进行中到达。Claude 仍可用自己的工具在接收机器上打开被提及的路径，但须遵守该会话的权限。

Claude Code 在以下情况下会拒绝消息：

* 消息[超过大小上限](#limitations)。Claude Code 会在发送会话中、消息发出之前拒绝它。
* 发往本机某个会话的快速突发消息已达到[该会话收件箱接受的上限](#limitations)。Claude Code 会拒绝之后发往该会话的消息。
* 位于这台机器之外的会话被[列为无法接收跨会话消息](#message-sessions-on-other-machines)。Claude Code 会在发送会话中、消息离开这台机器之前拒绝它。
* 本机上的回复目标未通过安全检查，例如目标是一个符号链接。[拒绝发送跨会话消息](https://code.claude.com/docs/en/errors.md#refusing-to-send-a-cross-session-message)列出了这些检查。

接收方会话会根据各自的[入站控制](#control-inbound-messages)检查每条到达的消息，检查会以三种结果之一结束：

* **已投递**：Claude Code 将消息传递给接收方的 Claude。
* **已搁置**：Claude Code 将消息放在一边，暂不投递。只有当你批准，或之后的模式或设置更改允许时，被搁置的消息才会到达 Claude。
* **已拒绝**：Claude Code 丢弃消息，不进行投递。

消息一旦投递，就会像你输入的提示词一样计入[用量](https://code.claude.com/docs/en/costs.md)。接收方的 Claude 可以用 `SendMessage` 回复发送方，但[来自其他机器和云会话的回复](#replies-from-other-machines-and-cloud-sessions)以及[关闭跨会话消息](#turn-off-cross-session-messaging)下所列的情形除外。

权限边界仍按会话区分。Claude 会被指示永远不要向另一个会话请求在本会话中已被拒绝或阻止、或本会话权限设置会阻止的操作，而应把该类工作转回给你。在接收端，[接收会话自身的权限提示和规则仍然适用](#how-a-session-treats-an-incoming-message)于消息所请求的任何操作。

### 当另一个会话空闲时获取通知

Claude 可以要求你这台机器上的某个会话在该会话下次空闲或退出时发回一次通知。这里的空闲是指会话完成了一个回合且没有排队内容。当你正在等待另一个会话中的长任务，并希望完成时得到通知而不是反复查看时，可以使用它。两个会话都需要 Claude Code v2.1.236 或更高版本。

#### 请求通知

告诉 Claude 你在等什么。下面这个提示词请求迁移会话发来通知：

```text
Tell me when the migration session finishes what it's working on
```

Claude 通过 `SendMessage` 工具的 `notify_when_idle` 输入进行订阅，既可以附加在它本来就要发送的消息上，也可以单独订阅。单独订阅时，Claude Code 不会在受监视会话中开启新回合或消耗 token；如果该会话已经空闲，会立即发送通知。附加在消息上时，Claude Code 会先投递消息，之后再发送通知。

#### 各会话显示的内容

受监视会话会显示一行文字，说明有另一个进程请求在该会话下次空闲时得到通知。发起请求的会话会把通知显示为一行，指明受监视的会话。该行可包含该会话回合结束的时间以及该回合的一行状态。如果发起请求的会话处于空闲状态，Claude Code 会以该通知开启一个新回合。

#### 限制

如果在 12 小时内没有收到通知，Claude Code 会丢弃该订阅并告知 Claude，以免它一直等待。

每一方的[入站控制](#control-inbound-messages)都像对待消息一样对待通知：

* **任一方为 `refuse`**：不会收到任何内容。受监视会话会丢弃请求而不记录或回应，因此订阅会在 12 小时后无响应而到期；处于 `refuse` 的请求方会话也永远不会订阅。
* **任一方为 `hold`**：通知到达时会少一些内容。受监视会话会省略那一行状态，发起请求的会话会在你的记录中显示通知，但不会将其投递给 Claude。

只有你的主对话中的 Claude 才能订阅，而且只能订阅你这台机器上的会话。当 Claude 向任何其他目标请求通知时，例如队友、子代理或这台机器之外的会话，Claude Code 会拒绝整个调用，包括其中附带的任何消息。

### 查看 Claude 可触达哪些会话

Claude 会自行找到消息的目标，因此你无需在要求它发送之前运行任何东西。要亲自查看 Claude 可以触达哪些会话，请运行 `/list-agents` 命令。第一行（如果存在）是当前会话自己的名称，也就是你的其他会话用来向它发送消息的名称。下面的各行是 Claude 可以触达的会话：

* **子代理（subagent）**：在当前会话内部运行的代理。
* **队友（teammate）**：当前会话自己所属的[代理团队（agent team）](https://code.claude.com/docs/en/agent-teams.md)队友。
* **你的其他本地会话**：在同一台机器上运行的 Claude Code 会话，包括[后台会话](https://code.claude.com/docs/en/agent-view.md)。会话只有在绑定[收件箱套接字](#the-sessions-inbox-socket)后才会出现。
* **你的[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)**：在当前会话连接到[远程控制（Remote Control）](https://code.claude.com/docs/en/remote-control.md)期间显示。
* **你在其他机器上的远程控制会话**：在当前会话连接到[远程控制](https://code.claude.com/docs/en/remote-control.md)期间显示，并标记为 `Remote Control`。如果某个会话的远程控制连接已断开，Claude Code 会将其状态显示为 `offline`。

当当前会话连接到[远程控制](https://code.claude.com/docs/en/remote-control.md)时，Claude Code 会在 `/list-agents` 输出中隐去你本地会话的一些细节，但不会改变 Claude 自己寻找要发消息的会话时看到的内容：

* **工作目录**：省略每个本地会话的工作目录。
* **会话名称**：省略它无法归因于某个人的任何会话名称，因此没有名称的行会显示为 `(unnamed session)`。
* **第一行**：省略带有当前会话自身名称的那一行，除非自你启动或上次恢复该会话以来，你在这个终端用 `--name` 或带名称的 `/rename` 输入过该名称。

当输出列出了任何内容时，末尾会有一条说明，表示部分细节已被隐去。在会话自己的键盘上运行 `/rename` 后输入一个未使用的名称，即可为该会话取一个会出现在输出中的名称。

会话响应你用 [`/rename`](https://code.claude.com/docs/en/commands) 命令或 [`--name`](https://code.claude.com/docs/en/cli-reference#cli-flags) 标志设置的名称。如果你没有设置，Claude Code 会自行命名该会话。对于交互式会话，这就是[运行中会话列表](https://code.claude.com/docs/en/sessions.md#name-your-sessions)中显示的名称。

除非当前会话连接到远程控制，Claude Code 会在 `/list-agents` 输出中显示每个本地会话的工作目录，这样当同名会话在不同目录中运行时你可以分辨它们。Claude 按有多少个活跃会话响应这个名称，以两种方式之一来寻址消息：

* **只有一个会话响应此名称**：Claude Code 仅凭名称投递消息。
* **多个会话共享此名称，或 Claude Code 无法检查你所有会话运行的位置**：Claude 会在其列表的每一行添加一个短标识符，并在地址中使用该标识符。

### 向其他机器上的会话发送消息

消息如何传输、是否经过 Anthropic 服务器，取决于目标会话运行在哪里：

| 另一个会话运行的位置 | 消息如何传输 |
| :- | :- |
| 在这台机器上 | 在 macOS 和 Linux 上通过每会话套接字，在原生 Windows 上通过每会话命名管道，绝不经过 Anthropic 服务器 |
| 在你的另一台机器上 | 经过 Anthropic 服务器，经由那台机器的[远程控制](https://code.claude.com/docs/en/remote-control.md)连接到达 |
| 在[云端](https://code.claude.com/docs/en/claude-code-on-the-web.md) | 经过 Anthropic 服务器，直接到达云会话 |

与你的另一台机器上的会话开启对话需要 Claude Code v2.1.225 或更高版本。

某个会话在[列表](#see-which-sessions-claude-can-reach)中的行可以显示一种条件，它会改变 Claude 向该会话发消息时发生的情况：

* **`offline`**：该会话的远程控制连接已断开。消息会发出，但只有在那个会话所在的机器重新连接后才会到达。
* **`can't receive cross-session messages (off in that session)`**：该会话[不具备消息功能](#availability)，或者其 [`crossSessionInbound`](https://code.claude.com/docs/en/settings-reference#crosssessioninbound) 值为 `refuse`。Claude Code 会在消息离开这台机器之前拒绝发往该会话的消息。Claude 的 `SendMessage` 调用下的结果以 `Not sent` 开头并说明原因。一旦该会话中修复了原因，之后的列表就不再显示此条件，Claude 也可以向该会话发消息。

容器内的会话与宿主机上的会话无法相互触达。同一容器内的两个会话仍可互相发消息，包括在[自托管运行器](https://code.claude.com/docs/en/self-hosted-environments)上。WSL 2 内的会话与同一台计算机上的原生 Windows 会话也无法相互触达。

如果要让 Claude 的消息离开这台机器之前必须得到你的批准，请设置 [`isolatePeerMachines`](#require-approval-for-cross-machine-messages)。

#### 来自其他机器和云会话的回复

[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)（包括在[自托管运行器](https://code.claude.com/docs/en/self-hosted-environments)上运行的云会话）无法使用 `SendMessage` 回复来自另一台机器的消息，即使该消息带有[回复地址](#what-a-message-looks-like)。消息仍会到达。请在 [claude.ai/code](https://claude.ai/code) 的该云会话记录中查看其回复。

要收到你的另一台机器上某个会话的回复，请在 Claude 发送消息之前将你的会话连接到远程控制。否则消息不携带[回复地址](#what-a-message-looks-like)，接收方的 Claude 无法回复。

## 会话如何处理传入消息

当会话 A 向会话 B 发送消息时，Claude Code 会告诉 B 的 Claude 该消息来自另一个会话而非你，并限制该消息能做什么：

* **不能批准任何事项**：来自另一个会话的消息永远不算你的同意，因此不能代表你回答待处理的权限提示。
* **命令不会运行**：消息文本中的命令（例如 `/compact`）会以纯文本形式到达。Claude Code 从不执行它。
* **权限提示仍会弹出**：如果根据该消息行动需要接收会话没有的权限，你会看到与其他任何工作相同的提示。

### 消息长什么样

当消息到达时，Claude Code 会在对话中将其显示为一行较暗的预览，该预览行此后会保留在对话中。预览带有发送者的名称和消息的第一行，过长时用 `…` 截断，例如 `› Message from @api-worker: Schema migration finished (ctrl+o to expand)`。

以下任一方式都会向你显示全文：

* 按 `Ctrl+O` 打开[记录查看器](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer)，在发送者的会话名称下阅读全文。

  如果 Claude 正忙且尚未收到该消息，请滚动到记录的末尾，那里会在 `Waiting to be delivered` 下列出该消息。需要 Claude Code v2.1.309 或更高版本。

* 在[全屏渲染](https://code.claude.com/docs/en/fullscreen.md#use-the-mouse)中，点击省略了部分消息的预览行即可就地展开。

* 在带 [`--verbose`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动的会话中，Claude Code 会显示全文而不是预览。

预览缩短的只是你看到的内容。无论你是否展开，Claude 都会读取完整消息。

Claude 收到的消息带有发送者名称和回复地址，但[单向跨机器消息](#message-sessions-on-other-machines)除外，它不带回复地址。

下面这个例子是一个 Claude 写给另一个 Claude 的消息，展开后全文如下：

```text
Schema migration finished
The new column is tenant_id, and rebasing on main is safe now.
```

### 控制入站消息

设置 [`crossSessionInbound`](https://code.claude.com/docs/en/settings-reference#crosssessioninbound) 来选择会话如何处理从你的其他会话到达的消息：

| 值 | 行为 |
| :- | :- |
| `accept` | Claude Code 将每条消息投递给 Claude |
| `hold` | Claude Code 为每条消息显示一条通知但不投递。如果之后有 `accept` 生效，则按[优先级规则](https://code.claude.com/docs/en/settings-reference.md#crosssessioninbound)，Claude Code 会放出被搁置的消息 |
| `refuse` | Claude Code 丢弃每条消息，不进行投递 |

除了编辑设置文件，你还可以在 `/config` 的 **Messages from your other sessions** 一行中选择该值。Claude Code 会将你选择的值写入用户设置。该行需要 Claude Code v2.1.232 或更高版本；当托管设置或 `--settings` 标志设置了该键时不会出现，因为此时用户设置的值不会生效。Claude Code 拒绝针对该键使用 `/config crossSessionInbound=value` 简写。

要查看哪个值生效，请遵循[设置参考](https://code.claude.com/docs/en/settings-reference.md#crosssessioninbound)中的 `crossSessionInbound` 优先级规则。

当没有值生效时，Claude Code 会根据两个会话的权限模式逐条消息决定。它把[绕过权限提示](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)的会话归为一类，其他所有会话归为另一类。在可绕过权限的交互式终端会话中，计划模式算作绕过；[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)、`acceptEdits` 和 `dontAsk` 算作会提示权限：

* **接收会话提示权限**：Claude Code 投递每条消息。只有当发送会话表明自己绕过权限提示时，它才会搁置一条消息等待你批准。
* **接收会话绕过权限提示**：Claude Code 搁置每条消息等待你批准。只有当发送会话表明自己也绕过权限时，它才会投递该消息。

当默认规则在交互式终端会话中搁置消息时，Claude Code 会在那里打开批准对话框。对话框显示发送者和预览：

* **Approve** 将该条消息投递给 Claude。
* **Deny** 或关闭对话框会丢弃它。
* 当对话框在 [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) 截止时间之后仍未被回答时，Claude Code 会关闭它并丢弃消息。截止时间默认为五分钟。
* 当没有终端连接到[后台会话](https://code.claude.com/docs/en/agent-view.md)时，Claude Code 会让对话框在超过截止时间后保持打开。在你连接之后，如果对话框在整整一个截止时间段内仍未被回答，Claude Code 会关闭它并丢弃消息。
* 如果消息被搁置期间当前会话的权限模式类别发生变化，Claude Code 会重新应用入站规则，投递此时被接受的消息，并显示一条通知。

桌面 App 无法显示批准对话框，因此被搁置的消息会一直等到 `dialogExpiry` 截止时间，如[非交互式会话](#non-interactive-sessions)中所述。

Claude Code 最多搁置 100 条消息，超过后丢弃最旧的。

### 非交互式会话

Claude Code 为 [`claude -p`](https://code.claude.com/docs/en/headless) 会话绑定收件箱套接字，方式与交互式会话相同，因此长时间运行的 `-p` 工作进程可以接收消息并出现在列表中。当你在[裸模式（bare mode）](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)下启动会话时，Claude Code 不会绑定套接字，因此该会话无法接收消息，也不会出现在代理列表中。

`-p` 会话无法显示批准对话框。当[入站默认规则](#control-inbound-messages)在那里搁置一条消息时，Claude Code 会按对话框相同的 [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) 截止时间保留它，默认五分钟：

* **截止之前**：如果模式或设置更改允许该消息，Claude Code 会投递它。
* **超过截止时间**：Claude Code 丢弃消息，并向它能触达的发送方报告其已过期。

将 `dialogExpiry` 设为 `"never"`，可让默认搁置的消息一直保留到会话结束。由显式 `hold` 设置搁置的消息不会过期；当之后有 `accept` 生效时，Claude Code 会投递它。

要让 `-p` 工作进程无人值守地接收消息，请在其 `--settings` 值中把 `crossSessionInbound` 设为 `accept` 后启动它。用户设置中的 `accept` 也可以生效，但会应用于你运行的每个会话。

### 会话的收件箱套接字

当你预期的某个会话不在代理列表中、你想让脚本或钩子向某个会话发送内容，或者沙盒中的命令无法触达套接字时，请阅读本节。

Claude Code 为每个启用了跨会话消息的会话绑定一个收件箱套接字，机器上的其他会话通过它投递消息。在 macOS 和 Linux（包括 WSL 2 内的 Linux）上，该套接字是 Unix 域套接字；在原生 Windows 上是命名管道。哪些会话类型会绑定套接字，见[非交互式会话](#non-interactive-sessions)。

你可以在两个地方找到套接字的路径：

* `/status` 会在 `Peer address` 一行中显示它。路径以 `uds:` 为前缀。
* Claude Code 将它作为 [`CLAUDE_CODE_MESSAGING_SOCKET`](https://code.claude.com/docs/en/env-vars#variables) 环境变量导出给[钩子](https://code.claude.com/docs/en/hooks.md)和 Bash 命令：
  * 在以消息功能开启状态启动的会话中，Claude Code 会在任何钩子运行之前导出该变量，包括 `SessionStart`。

在 macOS 和 Linux 上，Claude Code 将套接字限制为你的操作系统用户。在原生 Windows 上，则要求每个连接先用一个只有你的操作系统用户可读的密钥进行认证。无论哪种方式，在共享机器上，其他用户的会话都无法向它投递消息。

在 macOS 和 Linux 上，Claude Code 还拒绝在它无法接受的目录中创建套接字，例如由另一个用户拥有的目录，并改用每用户私有的目录 `/tmp/cc-socks-<uid>`。当它无法接受任何目录时，会话在没有收件箱的情况下运行：Claude Code 会显示一条通知，`/status` 会在 `Peer address` 一行中显示 `unavailable` 和原因，[`--debug`](https://code.claude.com/docs/en/cli-reference#cli-flags) 日志会记录完整的拒绝信息。

除了套接字路径，Claude Code 还导出每会话令牌 [`CLAUDE_CODE_MESSAGING_TOKEN`](https://code.claude.com/docs/en/env-vars#variables)。向自己会话的套接字发送内容的脚本可以在其连接的第一行发送 `{"type":"auth","token":"<token>"}`，其中 `<token>` 是 `CLAUDE_CODE_MESSAGING_TOKEN` 的值。Claude Code 是否要求这一行取决于平台：

* **macOS 和 Linux（包括 WSL 2）**：该行可选。
* **原生 Windows**：该行必需。Claude Code 会关闭第一行不是有效认证行的任何连接，并且不会从该连接投递任何内容。

只有当你要发送的消息准备好时才打开连接。Claude Code 会关闭 30 秒内未发送完整一行的连接，因此请先捕获慢速命令的输出，然后再打开连接发送它。

Claude Code 让到达套接字的消息经过与任何其他对等消息相同的[入站控制](#control-inbound-messages)，但有一个例外和一个前提：

* **自身子进程消息**：当没有适用的 `crossSessionInbound` 值时，Claude Code 会投递经它验证来自该会话自身子进程的消息，例如钩子或 Bash 命令向自己会话的套接字发送的内容。
  * 在 Linux（包括 WSL 2 内）上，即使子进程已经退出，Claude Code 也可以通过进程证据进行验证。在 macOS 上，只有当发送进程仍在运行时才能以这种方式验证；而在 Claude Code 以进程 ID 1 运行的容器中，它根本没有进程证据。在原生 Windows 上也没有。
  * 在 macOS 上发送进程退出后，以及在 Claude Code 以进程 ID 1 运行的容器中，缺少该进程证据，Claude Code 改为验证在打开连接的认证行中发送了会话导出的 [`CLAUDE_CODE_MESSAGING_TOKEN`](https://code.claude.com/docs/en/env-vars#variables) 的子进程。在原生 Windows 上，该令牌是 Claude Code 验证自身子进程消息的唯一方式。
  * 当 Claude Code 无法以两种方式中的任何一种验证时，它会像对待任何其他未声明权限类别的消息一样对待该消息，因此绕过权限提示的会话会将其搁置等待你批准。
* **沙盒会话**：通过沙盒的 Unix 套接字设置 [`sandbox.network.allowAllUnixSockets` 和 `sandbox.network.allowUnixSockets`](https://code.claude.com/docs/en/settings-reference#sandbox-settings)，控制 Bash 命令能否从[沙盒](https://code.claude.com/docs/en/sandboxing.md)内部触达套接字。

## 限制跨会话消息

除了逐条消息的默认规则之外，你还可以用两种方式收窄消息功能。要求 Claude 的消息离开机器之前得到你的批准，或者为某个会话或组织关闭消息功能。

### 要求跨机器消息经过批准

将 [`isolatePeerMachines`](https://code.claude.com/docs/en/settings-reference#isolatepeermachines) 设为 `true`，可要求 Claude 的 `SendMessage` 到达这台机器之外的会话之前必须得到你的明确批准：

```json
{
  "isolatePeerMachines": true
}
```

设置此项后，即使处于跳过常规权限提示的 `bypassPermissions` 模式，Claude Code 也会在 Claude 发往这台机器之外的会话的消息离开之前请求你批准。任何设置作用域中的 `true` 都会生效，因此一个签入仓库的项目文件可以开启此要求，但不能将其关闭。

### 关闭跨会话消息

接收和发送是分开的控制项，因此按需关闭任一方向，或两个都关闭。用 `crossSessionInbound` 控制到达的消息，用权限规则控制这里的 Claude 可以发送或列出什么：

* **停止接收**：将 `crossSessionInbound` 设为 `refuse`，Claude Code 会丢弃入站对等消息而不投递。对于项目或本地设置，`refuse` 优先于其他所有来源；对于用户设置，除非托管设置或 `--settings` 标志设置了值，否则它生效。
* **停止发送和列出**：添加指明 `SendMessage` 和 `ListAgents` 的[权限拒绝规则](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)。两者都只使用不带说明符的裸工具名。

管理员可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中为组织关闭两端，将拒绝规则与 `refuse` 组合：

```json
{
  "permissions": {
    "deny": ["SendMessage", "ListAgents"]
  },
  "crossSessionInbound": "refuse"
}
```

设置此项后，Claude Code 仍会为每个会话绑定收件箱套接字，但会丢弃到达其上的每条消息，不向 Claude 投递任何内容。拒绝 `SendMessage` 还会移除向子代理和代理团队队友发送消息的能力，因为同一个工具同时服务两者。拒绝消息的会话在其自身的 `/status` 或同一机器上其他会话的列表中都不会显示可见变化，因此要确认它，请检查适用于该会话的设置文件，而不是它的状态。

## 可用性

跨会话消息需要 macOS、Linux 和 WSL 2 上的 Claude Code v2.1.224 或更高版本，以及原生 Windows 上的 v2.1.234 或更高版本。可用性以及 Claude 可以向哪些会话发消息，还取决于你的操作系统、提供商和配置：

* **操作系统**：在 macOS、Windows 和 Linux（包括 WSL 2 内的 Linux）上可用。

* **这台机器上的会话**：在所有提供商上都可用，包括 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 和 Microsoft Foundry，也适用于关闭了[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话。在这些提供商上以及关闭功能标志获取时，同机消息需要 Claude Code v2.1.248 或更高版本。Claude Code 通过[你机器上的每会话套接字](#the-sessions-inbox-socket)投递这些消息，绝不经过 Anthropic 服务器。

  要阻止某个会话接收这些消息，请将 [`crossSessionInbound`](#turn-off-cross-session-messaging) 设为 `refuse`。

* **这台机器之外的会话**：Claude 可以从连接到远程控制的会话中找到你的[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)和你在其他机器上的会话；这需要以 claude.ai 登录作为当前会话的活跃认证，并满足其他[远程控制要求](https://code.claude.com/docs/en/remote-control.md#requirements)。使用 API 密钥时，或在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上，Claude 无法找到这些会话。

要检查一个会话，输入 `/list-agents`，它也可以写成 `/peers`。结果会区分会话是没有该功能，还是其中存在更窄的限制阻止了消息，例如缺少 `SendMessage` 工具或发送被拒绝：

* **`/list-agents` 无法识别**：该会话没有跨会话消息功能。请逐个对照上面的要求，先运行 `claude --version` 检查版本要求。
* **`/list-agents` 可用但发送没有到达**：消息功能已开启，存在更窄的限制：
  * **拒绝规则**：[权限拒绝规则](#turn-off-cross-session-messaging)移除了 `SendMessage` 和 `ListAgents` 工具。
  * **入站控制**：[接收会话的入站控制](#control-inbound-messages)可以搁置或丢弃你发送的内容。
  * **缺少云会话**：云会话只有在当前会话连接到[远程控制](https://code.claude.com/docs/en/remote-control.md)时才会出现。
  * **缺少其他机器上的会话**：你的另一台机器上的会话只有在启用[远程控制](https://code.claude.com/docs/en/remote-control.md)运行且当前会话也已连接时才会出现。
  * **其他机器上的会话为 `offline`**：发给列为 `offline` 的会话的消息会发出，但[只有在那台会话所在机器重新连接后才会到达](#message-sessions-on-other-machines)。
  * **云会话或其他机器上的会话显示 `can't receive cross-session messages`**：发给带此条件列出的会话的消息[不会离开这台机器](#message-sessions-on-other-machines)，且 `SendMessage` 下的结果以 `Not sent` 开头。
  * **会话之间长时间往来**：如果交换在[多次回复后暂停或停止](#limitations)，请在发送会话中输入提示词以恢复它。
  * **缺少较旧的云会话或其他机器上的会话**：Claude Code 读取这些会话列表时从最新开始，并在有限页数后停止，因此 Claude 无法按名称向落在其后的会话发送消息。

在具有消息功能的会话中，`/status` 还会显示一行 `Peer address`，给出会话自身的收件箱地址；或者当 Claude Code [无法设置收件箱](#the-sessions-inbox-socket)时显示 `unavailable` 及原因。

## 限制

此处的限制是消息通道本身的属性，适用于该功能运行的任何位置。平台和提供商方面的缺口请改为参见[可用性](#availability)。

* **仅限纯文本**：Claude 跨会话只发送纯文本。结构化的[代理团队](https://code.claude.com/docs/en/agent-teams.md)协议消息仍留在团队内部。
* **同机消息大小有上限**：一旦发往这台机器上某个会话的消息序列化后超过约一百万字符，Claude Code 就会拒绝该消息。拒绝信息会[指明确切大小](https://code.claude.com/docs/en/errors.md#message-too-large-for-cross-session-delivery)。不会有任何内容到达接收会话。
* **发往单个会话的快速突发在发送方被拒绝**：一旦快速突发发往这台机器上某个会话的消息达到该会话收件箱接受的上限，Claude Code 会在发送会话中拒绝之后的发送。[拒绝信息会说明该突发](https://code.claude.com/docs/en/errors.md#too-many-messages-to-this-session-just-now)，并告诉 Claude 将其余内容合并为一条消息或等待。
* **消息循环会被节流**：在接收会话中，Claude Code 会按发送方限制重复消息的速率，丢弃短时间窗口内到达的相同重复消息，并最多排队 50 条已接受的消息供 Claude 读取。
* **这台机器上较慢的循环可以继续**：两个会话如果相互回复得足够慢而未被节流，可以在没有你提示的情况下交换数千条消息，且每条投递的消息都会[计入用量](#message-delivery)。要停止交换，结束其中一个会话，或[阻止它接收消息](#turn-off-cross-session-messaging)。要结束一个[后台会话](https://code.claude.com/docs/en/agent-view.md#attach-to-a-session)，连接到它并运行 `/stop`。
* **长时间往来后发送可能暂停**：如果某个会话的 `SendMessage` 结果以 `Not delivered: this session keeps answering other sessions` 开头，请在该会话中输入提示词以恢复发送。
* **某些长回复链可能被截断**：当回复链变长时，投递可能停止，例如包括[这台机器之外](#message-sessions-on-other-machines)会话的回复链。要继续往来，请在链中某个会话里输入提示词。

## 相关资源

* [子代理](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)和[代理团队](https://code.claude.com/docs/en/agent-teams.md#messages-between-agents)：单个会话或团队内部的消息传递
* [后台代理](https://code.claude.com/docs/en/agent-view.md)：分派并监控你可能要向其中发消息的并行会话
* [远程控制](https://code.claude.com/docs/en/remote-control.md)：连接当前会话以触达你在其他机器上的会话
* [通道（Channels）](https://code.claude.com/docs/en/channels.md)：将外部事件（如 CI 结果或聊天消息）推送到会话中
* [设置](https://code.claude.com/docs/en/settings-reference.md#all-settings)：`crossSessionInbound`、`isolatePeerMachines` 和 `dialogExpiry`
* [权限模式](https://code.claude.com/docs/en/permission-modes.md)：入站默认规则两个类别背后的模式
* [工具参考](https://code.claude.com/docs/en/tools-reference.md)：工具表中的 `ListAgents` 和 `SendMessage` 行
* [并行运行代理](https://code.claude.com/docs/en/agents.md)：比较 Claude Code 运行多个代理的方式
