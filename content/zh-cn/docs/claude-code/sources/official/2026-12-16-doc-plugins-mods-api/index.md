---
title: "文档：使用 mods API"
linkTitle: "mods API"
date: 2026-12-16
originalTitle: "Use the mods API"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/api"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：mods API 是 mod 用来执行操作的方法集合，每个 hook 都以 `$` 作为第一个参数接收，方法按 `$.ui`、`$.fs` 等命名空间分组。mod 可在 `session.start` hook 中注册用户命令（`$.command.register`）和给 Claude 调用的工具（`$.tool.register`），工具对外的全名为 `mcp__` 加插件名再加注册名。`$.model.complete` 和 `$.model.fork` 可调用模型，其中 `$.model.complete` 支持 prompt caching：数组块写法需 Claude Code v2.1.292 或更高，缓存 TTL 默认 5 分钟（设置 `subagentPromptCacheTtl` 为 `1h` 可延长到一小时），每次请求最多 4 个缓存断点。后台工作可用 `$.clock.every` 和 `$.clock.after` 定时，`$.prompt.submit` 可从后台任务发起新轮次。文件、进程和网络通过 `$.fs`、`$.process`、`$.http`、`$.store`、`$.env`、`$.settings`、`$.session`、`$.mcp`、`$.wasm` 访问，权限与运行 Claude Code 的用户相同；`$.process.run` 默认超时 30 秒，`$.http.fetch` 最多跟随 5 次重定向，`$.wasm.compile` 可编译最大 64 MiB 的文件。

**保留理由**：系统列出了 mod 可调用的全部 API 命名空间、命令与工具注册方式、模型调用与缓存限制、后台定时任务，以及文件、进程、网络和设置读取的权限与规则。

---

> 在 Claude Code mod 中调用 mods API，以添加命令和工具、调用模型、定时运行工作、向其他会话发送消息，并访问文件和网络。

mods API 是 mod 用来执行操作的一组方法：添加命令和工具、调用模型、在事件之间运行工作，以及访问文件系统、进程和网络。每个钩子（hook）都将其作为第一个参数 `$` 接收，方法按命名空间分组，例如 `$.ui` 和 `$.fs`。[事件（Events）](https://code.claude.com/docs/en/plugins/mods/events.md)决定钩子何时运行，而 mods API 是钩子运行时调用的接口。

在从这里开始之前，先构建你的[第一个 mod](https://code.claude.com/docs/en/plugins/mods/create.md)。查看每个方法，请参阅[类型声明](https://code.claude.com/docs/en/plugins/mods/reference.md#look-up)。

## 添加命令或工具

mod 可以添加供用户运行的命令和供 Claude 调用的工具。在 `session.start` 钩子中注册这两者。Claude Code 在第一个提示词之前等待该钩子，因此你注册的内容从第一轮起就可用。

### 添加命令

命令是给用户用的。注册它，然后处理其名称对应的 [`command.run`](https://code.claude.com/docs/en/plugins/mods/reference#commands-and-configuration)。这个示例添加了一个 `/standup` 命令，它接受一个可选的天数：

```javascript
on('session.start', async ($, e, next) => {
  // Add /standup to the command list, with the description the user sees there
  await $.command.register({ name: 'standup', description: 'Summarize what changed today', argumentHint: '[days]' })
  return next(e)
})

// The matcher limits the hook to /standup, so other commands don't reach it
on('command.run', { command: 'standup' }, async ($, e) => {
  // e.args is the text typed after the command name, or an empty string
  return { text: 'Summary for the last ' + (e.args || '1') + ' day(s): ...' }
})
```

会话开始后，当你输入 `/` 时看到的列表中会显示 `/standup` 及它的描述。`argumentHint` 会显示在你输入命令和空格后的提示中，如 `/standup [days]`。当你运行 `/standup 3` 时，第二个钩子返回 `Summary for the last 3 day(s): ...`，对话记录（transcript）会在插件名之后显示该文本。该钩子从不调用 `next`，因为该命令除了你的行为之外没有其他行为。

你返回的 `text` 会打印在对话记录中，Claude 也会读取它，除非你[对 Claude 隐藏它](#hide-command-text-from-claude)。要什么都不打印——例如只打开一个[面板](https://code.claude.com/docs/en/plugins/mods/interface.md#pick-where-to-draw)的命令——返回 `{}`。要让命令在 Claude 工作时也能运行，请在注册中添加 `immediate: true`。

选择一个没有被内置命令使用的名称。在会话中输入 `/` 可以查看它们。`$.command.register` 对被占用的名称会抛出错误，消息类似 `"/focus" refused: it is the built-in /focus`。抛出异常的钩子会被跳过，因此你的 `session.start` 钩子剩余部分也不会运行。请在该钩子的最后注册命令，或者用 `try` 和 `catch` 包裹调用。

#### 对 Claude 隐藏命令文本

要打印命令文本而不让 Claude 读取，请从某个不调用 [`next`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function) 的钩子返回 `{ text, isTextDisplayOnly: true }`，并且不要在注册中开启 `immediate`。否则，或在 v2.1.326 之前，Claude 可以读取该文本。

#### 设置非交互运行的退出码

要在 shell 中运行 `claude -p "/standup"` 时设置退出码，从 `command.run` 钩子返回 `exitCode` 字段，取值为 0 到 255 的整数。让该命令成为整个提示词，并从钩子返回而不调用 [`next`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function)。如果你传入 [`--output-format stream-json`](https://code.claude.com/docs/en/cli-reference#cli-flags)，Claude Code 会忽略该字段。

### 添加工具

工具是给 Claude 用的。用一个名称、一段 Claude 读取的描述，以及一个输入 JSON Schema 来注册它。Claude 会以更长的名称看到它，该名称由 `mcp__`、你插件的名称、两个下划线和注册的名称组成。你在一个按该完整名称过滤的 [`tool.call`](https://code.claude.com/docs/en/plugins/mods/events#guard-or-change-a-tool-call) 钩子中处理其调用。这个示例来自名为 `my-mod` 的插件，注册了 `ticket`，因此完整名称是 `mcp__my-mod__ticket`。它给 Claude 一个在问题跟踪器中查询工单的工具：

```javascript
on('session.start', async ($, e, next) => {
  await $.tool.register({
    name: 'ticket',
    // Claude decides when to call the tool from this description
    description: 'Look up a ticket by its id and return its title and status',
    // The arguments Claude has to send: one required string named id
    inputSchema: { type: 'object', properties: { id: { type: 'string' } }, required: ['id'] },
  })
  return next(e)
})

// The full tool name is mcp__, the plugin's name, and the registered name
on('tool.call', { tool: 'mcp__my-mod__ticket' }, async ($, e) => {
  // The tool's arguments are fields of e, so the id is e.id
  const response = await $.http.fetch('https://tickets.example.com/api/' + encodeURIComponent(e.id))
  // Return a result either way, so Claude learns when the lookup failed
  return { result: response.ok ? response.text : 'Lookup failed with status ' + response.status }
})
```

当你询问某个工单时，Claude 可以用它的 id 调用 `mcp__my-mod__ticket`。第二个钩子获取该工单并返回响应体，Claude 将响应体作为工具结果读取。当服务器以错误状态响应时，Claude 会读取 `Lookup failed with status` 和状态码数字。

> [!TIP]
>
> 当 [MCP 工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)延迟加载一个已注册的工具时，Claude 能看到其名称但在搜索到它之前看不到它的描述。如果你希望 Claude 每轮都考虑该工具，请在注册中添加 [`isDeferred: false`](https://code.claude.com/docs/en/plugins/mods/reference#tools) 以[提前完整加载该工具](https://code.claude.com/docs/en/mcp.md#exempt-a-server-from-deferral)。该字段需要 Claude Code v2.1.293 或更高版本，更早的版本会忽略它。

## 调用模型

mod 可以发送自己的模型请求来做小任务，例如对文本进行分类或总结。`$.model.complete` 单独发送你的提示词，`$.model.fork({ prompt })` 则发送当前对话并在末尾附上你的提示词。

下表比较当你给 `$.model.complete` 传入文本 `prompt` 且不带 [`tools` 或 `from` 选项](https://code.claude.com/docs/en/plugins/mods/create#get-the-types-for-your-build)时，两种请求各自包含什么：

| 请求中的内容 | `$.model.complete` | `$.model.fork` |
| :- | :- | :- |
| 模型 | 你传入的 `model` | 会话的模型 |
| 系统提示词 | 一段简短的[归属块](https://code.claude.com/docs/en/llm-gateway-protocol.md#system-prompt-attribution-block)，然后是你传入的 `system`（如果有） | 会话的系统提示词 |
| 消息 | 一条用户消息，即你的 `prompt` | 目前为止的对话，然后是你的 `prompt` 作为用户消息 |
| CLAUDE.md 及其他项目上下文 | 不包含 | 包含，与对话上一次请求相同 |
| 工具 | 无 | Claude 的工具，模型无法调用它们 |

fork 会重复对话的上一次请求，因此在对话仍处于缓存状态时，Claude API 的大部分内容可以从[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md)提供。

两种调用都使用会话的凭据，因此会计入用户的计划、API 密钥或云提供商的账单。[适合你的构建的类型](https://code.claude.com/docs/en/plugins/mods/create.md#get-the-types-for-your-build)文档中说明了每个 `$.model` 方法。

### 发送单个提示词

将 `model` 和 `prompt` 传给 `$.model.complete`。`prompt` 会成为用户消息。要给模型指令，例如角色或输出格式，还可以传入 `system`，它会成为系统提示词。

这个钩子响应一个 `/triage` 命令（[注册为命令](#add-a-command)），让一个小模型为命令后面输入的文本打标签：

```javascript
on('command.run', { command: 'triage' }, async ($, e) => {
  const r = await $.model.complete({
    model: 'haiku',
    // The system prompt sets the job, and the prompt carries the text to label
    system: 'Reply with one word: bug, feature, or question.',
    prompt: e.args,
    // One word needs few tokens, and the call gives up after 15 seconds
    maxTokens: 20,
    timeoutMs: 15000,
  })
  // r.text exists only when the model answered, so check r.isAnswered first
  const label = r.isAnswered ? r.text.trim() : 'unknown'
  return { text: 'Label: ' + label }
})
```

当你运行 `/triage the export button does nothing` 时，mod 会把该文本发送给模型并打印其回答，例如 `Label: bug`。当模型没有回答时，标签为 `unknown`。

Claude API 失败不会让调用被拒绝，因此请检查 `r.isAnswered`，并在为 `false` 时读取 `r.reason`。如果请求是 Claude Code 不会发送的（例如你的组织阻止的模型），调用会被拒绝。

[适合你的构建的类型](https://code.claude.com/docs/en/plugins/mods/create.md#get-the-types-for-your-build)列出了其他选项，例如 `effort`，而[限制](https://code.claude.com/docs/en/plugins/mods/reference.md#limits)给出了 `maxTokens` 的默认值。

### 使用提示词缓存

`$.model.complete` 支持 Claude API 的[提示词缓存](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)。API 会缓存请求的开头，称为前缀，直到你设置的[缓存断点](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#explicit-cache-breakpoints)。如果每次调用都以相同的长静态内容开头，例如指令或参考资料，请在该内容末尾设置断点。之后的调用便从缓存读取这部分，而不必支付完整的输入价格。

要设置断点，请将 `prompt` 作为 `{ text }` 块数组传入而不是字符串，并在静态内容的最后一个块中添加 `cache: true`。Claude Code 会用 API 的 `cache_control` 字段发送该块。`system` 也接受相同的数组形式。要在两者之间选择，见[在 `prompt` 和 `system` 之间选择](#choose-between-prompt-and-system)。

> [!NOTE]
>
> 块数组需要 Claude Code v2.1.292 或更高版本。更早的版本会在 `prompt` 中遇到数组时以一条末尾为 `takes { model, prompt } (host check)` 的错误拒绝，并且会忽略 `system` 中的数组，不将其放入请求。

这个版本的 [`/triage` 钩子](#send-one-prompt) 会在要标注的文本之前发送一长组标注规则，并在规则之后放置断点。`RULES` 是你自己的字符串：

```javascript
on('command.run', { command: 'triage' }, async ($, e) => {
  const r = await $.model.complete({
    model: 'haiku',
    prompt: [
      // Identical on every call, so it forms the cached prefix
      { text: RULES, cache: true },
      // Changes on every call, so it goes after the breakpoint
      { text: e.args },
    ],
  })
  return { text: 'Label: ' + (r.isAnswered ? r.text.trim() : 'unknown') }
})
```

TTL 和断点数量有如下限制：

* **TTL**：缓存条目在其最后一次使用后持续五分钟。TTL 来自用户的 Claude Code 设置，而不是调用。要持续一小时，请将 [`subagentPromptCacheTtl`](https://code.claude.com/docs/en/prompt-caching#choose-the-ttl-yourself) 设为 `1h`。
* **每次请求的断点数**：API 接受[最多四个](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#when-to-use-multiple-breakpoints)，再多一个会以 `r.reason` 中的 `api-error` 返回

#### 在 `prompt` 和 `system` 之间选择

将你的调用共享的静态内容放在 `prompt` 的开头，除非你确定请求直接发往 Claude API：

* **直接发往 Claude API，使用 API 密钥或 Claude 订阅**：两个字段都可以
* **通过 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 或 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)**：使用 `prompt`。Claude Code 会在系统提示词开头放置一个[归属块](https://code.claude.com/docs/en/llm-gateway-protocol.md#system-prompt-attribution-block)，其指纹来自用户消息的开头。`api.anthropic.com` 端点会在缓存前剥离该块。其他端点会将其作为提示词的一部分接收，因此当 `prompt` 开头不同时，`system` 中的断点可能无法命中。
* **在其他人运行的 mod 中**：使用 `prompt`，因为你不能选择他们的提供商

`system` 在接续中先于 `prompt`，因此 `prompt` 中的断点也会覆盖 `system`，而 `system` 不同的调用会错过缓存。

#### 检查缓存命中

`$.model.complete` 的结果有一个 `usage` 对象，包含 API 的[缓存字段](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#tracking-cache-performance)。`usage.cache_creation_input_tokens` 统计调用写入缓存的 token 数，`usage.cache_read_input_tokens` 统计它从缓存读取的 token 数。缓存生效时，第一次调用写入 token，TTL 内之后的调用读取它们。

如果每次调用都写入而没有任何读取，说明各次调用的前缀不同，或调用间隔超过了 TTL。对于不同的前缀，见[在 `prompt` 和 `system` 之间选择](#choose-between-prompt-and-system)。

如果模型回答了的调用中两个字段都保持为零，则没有任何内容被缓存。检查以下每个原因：

* **前缀太短**：API 不会缓存短于模型[最小长度](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-limitations)的前缀，并且不返回错误
* **提示词缓存被禁用**：当某个 [`DISABLE_PROMPT_CACHING` 变量](https://code.claude.com/docs/en/prompt-caching#disable-prompt-caching)适用于该模型时，Claude Code 会移除断点并以未缓存方式发送文本
* **你的网关剥离了 `cache_control`**：网关可能[移除该字段并仍返回成功](https://code.claude.com/docs/en/prompt-caching.md#where-the-cache-lives)
* **另一个 mod 改写了文本开头**：Claude Code 随后会[不带断点发送它](#what-a-model-complete-hook-receives)

### `model.complete` 钩子接收什么

要观察或更改其他 mod 的请求，请钩住 [`model.complete`](https://code.claude.com/docs/en/plugins/mods/reference#mods-api-calls) 事件。对于带文本 `prompt` 且不带 [`tools` 或 `from` 选项](https://code.claude.com/docs/en/plugins/mods/create#get-the-types-for-your-build)的请求，从这些字段读取文本：

* **`e.prompt`**：始终是字符串。当调用方传入数组时，它是各块文本按顺序拼接的结果。
* **`e.system`**：以相同方式构建的字符串，或在调用方未传入 `system` 时不存在
* **`e.promptBlocks` 和 `e.systemBlocks`**：调用方传入的数组；每个字段在调用方为该字段传入数组时存在

要更改文本，请在事件副本上调用 `next`，带上新的 `prompt` 或 `system`。要保留调用方的[缓存断点](#use-prompt-caching)，请将你的文本添加到末尾，例如 `next({ ...e, prompt: e.prompt + NOTE })`。

## 在后台运行工作

持续时间超过单个事件的工作，例如每分钟检查一次某事，运行在你从 `session.start` 启动的定时器上。钩子本身只为一个事件运行，其自身执行时间有[时间限制](https://code.claude.com/docs/en/plugins/mods/reference.md#limits)。

`$.clock.every` 和 `$.clock.after` 取代 `setInterval` 和 `setTimeout`，第一个参数是毫秒为单位的延迟：`$.clock.after(5000, fn)` 在五秒后调用一次 `fn`。每个都返回带 `cancel()` 方法的定时器，`await $.clock.now()` 给出以毫秒为单位的时间。

这个钩子每分钟查询一次拉取请求的检查，并在提示词下方显示结果。`summarize` 是你自己的函数，用来把命令的 JSON 输出转换成几个词：

```javascript
on('session.start', async ($, e, next) => {
  // Call the function every 60,000 milliseconds, starting one minute from now
  $.clock.every(60_000, async () => {
    const status = await $.process.run(['gh', 'pr', 'checks', '--json', 'state'])
    // Replace the line under the prompt with the latest summary
    $.ui.status('checks: ' + summarize(status.stdout))
  })
  // Return without waiting for the timer, so the session starts right away
  return next(e)
})
```

会话像往常一样启动。一分钟后，提示词下方出现一行，带有 `⚠`、mod 的名称，然后是 `checks:` 和你的摘要。之后每分钟替换一次。定时器回调在任何事件之外运行，因此它在各轮持续运行，也不会启动一轮。如果回调抛出异常，错误会进入[调试日志](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#read-the-debug-log)，定时器会在下一个间隔再次运行。

### 在不启动轮次的情况下显示内容

后台作业可以向用户显示内容而不启动轮次。以下每个调用把文本放到不同位置：

| 调用 | 用户看到什么 |
| :- | :- |
| `$.ui.status(text)` | 提示词下方的一行，保持到你更改它为止。它以 `⚠` 和 mod 的名称开头，例如 `⚠ my-mod: checks: 3 passing`。 |
| `$.ui.toast(text)` | 一个带 mod 名称的 toast 通知，几秒后消失。在[全屏渲染](https://code.claude.com/docs/en/fullscreen.md)中是右上角的框，在经典渲染器中则是提示词下方右侧的一行。 |
| `$.ui.log(text)` | 对话记录中带 mod 名称的暗淡一行，例如 `my-mod: build finished`。Claude 不读取它。 |
| `$.ui.notify(text)` | 来自其终端的通知，位于 Claude Code 之外，按照其 [`preferredNotifChannel`](https://code.claude.com/docs/en/settings-reference#preferrednotifchannel) 设置的方式发送。mod 的名称是标题，除非你传入非空的 `{ title }`，此时会按你给出的内容显示。 |

`$.ui.notify` 是这些调用中唯一会返回结果的。当用户的通道将通知写入其终端时，它解析为 `{ isSent: true, channel }`。`channel` 是发送它的设置值，例如 `kitty` 或 `terminal_bell`。`terminal_bell` 通道会响铃，既不显示你的文本也不显示标题。

否则调用解析为 `{ isSent: false, reason }`：

| `reason` | 含义 |
| :- | :- |
| `disabled` | 用户将 `preferredNotifChannel` 设为 `notifications_disabled` |
| `no-channel` | 设置为 `auto` 且其终端没有 Claude Code 可以发送的通知 |
| `no-surface` | 会话没有终端，例如 `-p` 运行、Agent SDK、桌面应用、VS Code 扩展或云会话。也用于在会话启动前（mod 加载期间）发出的调用，以及在 Claude Code 正在退出时发出的调用 |
| `refused` | 另一个 mod 在 `ui.notify` 上的钩子代替 Claude Code 回答但未发送 |

当 `text` 不是字符串、另一个 mod 在 `ui.notify` 上的钩子返回 `{ deny }`，或向终端写入失败时，调用会拒绝而不是解析。

你的 mod 不能选择通道，Claude Code 也不限制 mod 通知的频率。用户的设置是唯一的开关。

当调用到达正在运行的会话时，用户的 [`Notification` 钩子](https://code.claude.com/docs/en/hooks#notification)会以类型 `plugin_notification` 运行。即使回答为 `disabled`，以及在回答为 `no-surface` 的无终端会话中，它们也会运行。会话启动前或 Claude Code 退出时发出的调用不会运行任何钩子。你的 mod 调用 `$.ui.notify` 所在的钩子会被排除在那次运行之外，因此一个会发送通知的 `classic.Notification` 钩子不会为自己的通知再次被调用。

终端不会报告是否显示了通知，因此 `isSent: true` 表示它已发送，而不是用户看到了它。

这个示例在主对话的一轮结束且没有中断时发送通知，并在没有带文本的通知发出时回退到 toast。它不在把事件传下去之前等待通知，因为用户的 `Notification` 钩子先运行，而且可能需要一段时间：

```javascript
on('turn.complete', ($, e, next) => {
  const isMainTurn = e.agentId === undefined && !e.isAborted
  const fallBack = () => $.ui.toast('Turn finished')
  if (isMainTurn) {
    $.ui.notify('Turn finished').then(sent => {
      const hasText = sent.isSent && sent.channel !== 'terminal_bell'
      if (!hasText) fallBack()
    }, fallBack)
  }
  return next(e)
})
```

在 [VS Code 扩展](https://code.claude.com/docs/en/plugins/mods/interface.md#draw-in-the-vs-code-extension)中，状态行和 toast 改为显示在提示词框上方，日志行显示在对话中。

### 从后台任务启动轮次

当后台任务发现需要 Claude 关注的事情时，它可以通过 `$.prompt.submit({ text })` 提交提示词来启动一轮。Claude 会在一句将其 mod 署名为发送者的话之后读取该文本。要把它作为用户自己的话发送、不带那句话，请添加 `asUser: true`。该调用会等待会话空闲，然后启动新轮次。它在该轮次开始时解析，因此不要在 Claude 正工作时运行的处理器中 `await` 它。

### 停止后台工作

模块重新加载后定时器会停止。对于钩子内的长时间运行工作，`next.signal` 是一个 `AbortSignal`，当你的钩子正在处理的事件被放弃时（例如用户中断时）会中止。请把它传给任何长时间运行的调用。

### 用户中断轮次后的调用和后台工作

结果或错误中的原因 `the session was stopped and nobody has sent input since` 表示用户停止了正在运行的一轮，例如用 Esc 或 **Stop**。中断之后，在用户下一次输入（例如在提示词处发送消息）之前，在会话中启动新工作的调用会被拒绝。

除 `$.prompt.submit` 和 `$.command.run` 外，这种中断后对调用和后台工作的处理需要 Claude Code v2.1.304 或更高版本。

#### 重试被拒绝或丢弃的调用

在 [`turn.complete`](https://code.claude.com/docs/en/plugins/mods/events#follow-a-turn) 钩子中再次发起被拒绝或丢弃的调用。调用会一直被拒绝，直到用户下一次输入，而且没有任何机制会替你排队或重复它们。

当调用的结果或错误包含以下某个字符串时，保留其参数以便稍后重试：

* **`the session was stopped and nobody has sent input since`**：调用被拒绝
* **`was removed from the queue before it ran`**：提示词或命令在运行前离开队列并被丢弃，例如用户停止该轮时

在这个示例中，从你的后台任务调用 `submitPrompt`，以取代 [`$.prompt.submit`](#start-a-turn-from-a-background-job)。将 `pendingText` 变量和 `submitPrompt` 函数放在 [`register`](https://code.claude.com/docs/en/plugins/mods/reference#files) 上方，并把 `turn.complete` 钩子放在其中，因为[校验](https://code.claude.com/docs/en/plugins/mods/create.md#check-what-claude-code-reads-from-your-mod)会拒绝将传入 `register` 内声明的函数的 `$`。当结果或错误带有这些字符串之一时，`submitPrompt` 把文本保存在 `pendingText` 中，供 `turn.complete` 钩子再次提交：

```javascript
// The text of the last refused or dropped prompt, or null
let pendingText = null

async function submitPrompt($, text) {
  let reason
  try {
    const result = await $.prompt.submit({ text })
    reason = result?.drop ?? ''
  } catch (error) {
    reason = String(error?.message ?? error)
  }
  if (reason.includes('the session was stopped and nobody has sent input since') ||
      reason.includes('was removed from the queue before it ran')) {
    pendingText = text
  }
  // Any other result or error isn't retried
}

on('turn.complete', async ($, e, next) => {
  if (pendingText !== null) {
    const text = pendingText
    // Empty pendingText before retrying, so that a second run of this hook
    // doesn't submit the same text.
    pendingText = null
    // Not awaited: the hook would stay open until the new turn starts
    submitPrompt($, text)
  }
  return next(e)
})
```

在用户下一次输入之前，`turn.complete` 可能为被中断的那一轮本身以及某个子代理的一轮触发，此时发出的调用会再次被拒绝。在这种情况下，`submitPrompt` 会把文本留到之后的 `turn.complete`。

对于会被拒绝的调用（例如 `$.command.run`），捕获错误并像 `submitPrompt` 检查 `reason` 那样检查其消息。

#### 被拒绝的调用返回什么

在结果中，`<reason>` 代表调用被拒绝的原因。中断之后，该原因是 `the session was stopped and nobody has sent input since`。对于其他原因，见[在 `claude -p` 运行和 Agent SDK 会话中被拒绝的调用](#calls-refused-in-non-interactive-runs)。

| 某些被拒绝的调用 | 结果 |
| :- | :- |
| `$.prompt.submit` | 解析为 `{ drop: '<reason>' }` 并且不排队任何提示词 |
| `$.command.run` | 以错误拒绝，其消息以 `<reason>` 结尾 |
| [`$.agent.spawn`](https://code.claude.com/docs/en/plugins/mods/reference#mods-api-methods) | 解析为 `{ deny: '<reason>' }` 并且不启动子代理 |
| 发给已结束子代理的 `$.session.send` | 解析为 `{ isDelivered: false, reason: 'Agent "<id>" was not resumed: <reason>.' }`，其中 `<id>` 是子代理的 id。仍在运行的子代理会收到消息。 |
| 发给[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友的 `$.session.send` | 解析为 `{ isDelivered: false, reason: 'Teammate "<name>" was not messaged: <reason>.' }`，其中 `<name>` 是队友的名称 |
| 对带 `run_in_background: true` 的 Bash、Monitor 或 CronCreate 的 [`$.tool.call`](https://code.claude.com/docs/en/plugins/mods/reference#mods-api-methods) | 解析为 `{ deny: '<tool> was not run: it starts background work, a schedule or a goal, and <reason>' }`，其中 `<tool>` 是工具名称 |

在交互式会话中，中断之后若这些 `$.session.send` 或 `$.tool.call` 调用之一被拒绝，用户可以看到 [`type a message to continue` toast](https://code.claude.com/docs/en/plugins/mods/troubleshoot#stopped-type-a-message-to-continue)。

#### 中断前你的 mod 启动的工作

用户停止正在运行的一轮后（例如用 Esc），你的 mod 已经启动的部分工作会被丢弃，部分工作会等待用户的下一次输入。

| 工作 | 在用户下一次输入之前会发生什么 | 该怎么做 |
| :- | :- | :- |
| 仍在队列中的来自 `$.prompt.submit` 的提示词 | 被丢弃。调用解析为 `{ drop: 'the prompt was removed from the queue before it ran' }`。 | 按[重试被拒绝或丢弃的调用](#retry-a-refused-or-dropped-call)所示再次提交 |
| 仍在队列中的来自 `$.command.run` 的命令 | 被丢弃。调用以一条包含 `the command was removed from the queue before it ran` 的错误消息拒绝。 | 按[重试被拒绝或丢弃的调用](#retry-a-refused-or-dropped-call)所示再次运行 |
| 用 CronCreate 之类的工具安排的一次性任务，在用户下一次输入之前到期 | 此时不会启动轮次，而是在那次输入之后运行 | 无需处理 |
| 用 CronCreate 之类的工具安排的重复任务，在用户下一次输入之前到期 | 此时不会启动轮次。该任务错过那次运行并保留其计划。 | 无需处理 |
| 你的 mod 启动的监视器发出的事件 | 监视器继续运行，Claude Code 丢弃监视器在运行期间产生的事件。 | 无法处理 |
| 你的 mod 生成、之后通过 `$.session.send` 恢复的子代理在用户下一次输入之前结束 | 它的完成通知会等待，并在那次输入之后到达对话 | 无需处理 |
| 来自 `$.tool.call` 的前台 Bash 或 PowerShell 命令，在用户停止该轮时已经运行，并在用户下一次输入之前达到超时 | 在超时时被停止，而不是[转入后台](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)。调用解析时设置 `isError`，输出包含行 `Ended instead of moving to the background: plugins' input is held, by a Stop or by the host's limits.` | 在用户下一次输入之后再次运行，如[重试被拒绝或丢弃的调用](#retry-a-refused-or-dropped-call)所示 |

### 在 `claude -p` 运行和 Agent SDK 会话中被拒绝的调用

在 `claude -p` 运行或 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 会话中，`{ drop: 'the run reached its --max-turns limit' }` 这样的结果表示该运行拒绝了你的 mod 的调用。

被拒绝的 `$.prompt.submit` 解析为 `{ drop: '<reason>' }`。其他被拒绝的调用，例如 `$.command.run` 和 `$.agent.spawn`，给出[被拒绝的调用返回什么](#what-refused-calls-return)中所示的结果，用原因替换 `<reason>`。在下面查找你的 `<reason>` 以了解如何处理：

* **`the run reached its --max-turns limit`**：来自你的 mod 的提示词及其生成的子代理的轮次会计入 [`--max-turns`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 Agent SDK 的[轮次限制](https://code.claude.com/docs/en/agent-sdk/configuration.md#limit-turns-and-spend)。要获得更多轮次，请以更高的限制启动运行。如果无法做到，请让你的 mod 停止发出被拒绝的调用。如果运行再次接受来自用户或 SDK 应用的提示词，轮次计数会重置，运行会再次接受调用。
* **`the run is past its --max-budget-usd limit`**：以更高的 `--max-budget-usd` 启动运行，或提高 Agent SDK 的[支出限制](https://code.claude.com/docs/en/agent-sdk/configuration.md#limit-turns-and-spend)。如果无法做到，请让你的 mod 停止发出被拒绝的调用。该限制适用于运行到目前为止的总成本。当运行接受另一个提示词时，总成本会继续累加，因此重试会返回相同的原因。
* **`the host has ended its input`**：例如，SDK 应用结束了它的[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)，或者用 [`--input-format stream-json`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动的运行的 stdin 已关闭。运行正在结束，不再接受输入，因此重试会返回相同的原因。请让你的 mod 停止发出被拒绝的调用。如果你自己启动运行，下次要让该输入保持打开，直到你的 mod 不再有调用要发出。
* **`the session was stopped and nobody has sent input since`**：运行被[中断](#calls-and-background-work-after-the-user-interrupts-a-turn)，例如用 Agent SDK 的 [`interrupt()`](https://code.claude.com/docs/en/agent-sdk/typescript#query-object)。要在用户或 SDK 应用的下一条消息之后再次发起调用，请遵循[重试被拒绝或丢弃的调用](#retry-a-refused-or-dropped-call)。

### 加载了你的 mod 的 `claude -p` 运行永不退出

如果你的 mod 在每一轮结束时提交一个提示词，每个提示词都会启动另一轮。没有 [`--max-turns`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 `--max-budget-usd` 时，加载了该 mod 的 `claude -p` 运行会一直持续到你亲自停止它。

要让运行自行结束，请在 shell 中的命令里添加任一标志。如果是其他人启动运行，请让你的 mod 在完成工作后停止提交提示词。此命令添加 `--max-turns`：

```bash
claude -p "find the TODOs" --max-turns 5
```

一旦运行达到该限制，mod 的下一个提示词会被[拒绝](#calls-refused-in-non-interactive-runs)而不是启动一轮，运行随即结束。

如果运行仍然超过限制，请在你的 shell 中运行 `claude --version`，如果你的版本早于 v2.1.304，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)。从 v2.1.299 起，mod 的提示词会在达到限制时被拒绝。如果你的 mod 生成子代理，从 v2.1.304 起，它们的轮次也计入 `--max-turns`。

## 在会话之间收发消息

mod 可以向你的另一个会话、此会话的某个子代理，或它的[智能体团队](https://code.claude.com/docs/en/agent-teams.md)中的队友发送纯文本消息。它也可以观察到达和离开的消息。

要发送消息，调用 `$.session.send({ to, text })`，它进行的投递与 SendMessage 工具相同。根据接收者设置 `to`：

* **你的另一个会话**：`{ sessionId }`
* **子代理或队友**：`{ agentId }`，id 来自 `$.agent.list()`
* **你收到的某条消息的发送者**：该消息来自的字符串地址

消息排队后调用解析为 `{ isDelivered: true }`。没有投递任何内容时，解析为 `{ isDelivered: false, reason }`，`reason` 说明原因。

这个钩子响应一个 `/ping` 命令（[注册为命令](#add-a-command)），向你在命令后输入其 id 的会话询问状态：

```javascript
on('command.run', { command: 'ping' }, async ($, e) => {
  // e.args is the session id typed after /ping
  const sent = await $.session.send({ to: { sessionId: e.args }, text: 'Status? One line.' })
  // The call resolves either way, so check isDelivered to learn what happened
  if (!sent.isDelivered) $.ui.toast('Not delivered: ' + sent.reason)
  // An empty result prints nothing in this session's transcript
  return {}
})
```

消息排队后，你的会话中不会出现任何内容，另一个会话的 Claude 会读取 `Status? One line.`。没有投递任何内容时，toast 通知会给出原因。

`session.receive` 和 `session.send` 让 mod 可以观察消息。从两者返回 `next(e)` 以将每条消息原样传递：

| 事件 | 何时触发 | 有用字段 |
| :- | :- | :- |
| `session.receive` | 一条消息到达此会话，在 Claude 读取它之前 | `e.text`，以及 `e.origin.kind`，例如来自另一个会话或代理的 `peer` 或 `peer-send-message`、`task-notification` 或 `scheduled-trigger`。返回 `{ consumed: reason }` 以阻止 Claude 读取它。 |
| `session.send` | 一条消息即将离开，来自 SendMessage 工具或某个 mod | `e.to`、`e.text` 和 `e.origin.kind`，后者为 `model` 或 `plugin` |

设置为[拒绝入站消息](https://code.claude.com/docs/en/cross-session-messaging.md#control-inbound-messages)的会话会在 `session.receive` 触发之前拒绝消息，因此钩子永远看不到它。被保留等待你批准的消息会先到达钩子，因此 mod 可以读取你尚未批准的消息。当消息未投递时，钩子的 `next(e)` 会拒绝。

收到的消息上的发送者名称是发送者所写的任何内容，因此不要根据它作出决定。

## 访问文件、进程和网络

mod 通过 mods API 访问文件系统、进程和网络，权限与运行 Claude Code 的用户相同。hooks 模块本身没有 Node.js API，没有 `setTimeout` 这类定时器全局对象，也没有自己的网络或文件访问。标准 JavaScript 和 Web API（例如 `URL`、`TextEncoder`、`AbortController` 和 `crypto.subtle`）可用。下面每个命名空间涵盖一种访问：

| 命名空间 | 作用 |
| :- | :- |
| `$.fs` | `read(path)`、`write(path, text)`、`exists(path)`、`stat(path)` 和 `list(path)` 对文件和目录生效 |
| `$.process` | `run(['git', 'status'])` 启动命令并在其退出时解析。`spawn` 流式传输长时间运行命令的输出。`open({ argv: ['cat'] })` 启动一个你可以写入和读取的进程。它解析时带有 `token` 字段，你把它传给 `send`、`read`、`signal`、`end` 和 `close`，例如 `read({ token })`。`open` 需要 Claude Code v2.1.336 或更高版本。 |
| `$.http` | 通过 `http` 或 `https` 执行 `fetch(url, init)`。在响应体读取完后解析为 `{ status, ok, headers, text }`。 |
| `$.store` | 你插件专用的 JSON 键值存储，在同一台机器的本地会话之间保留。值在本地和 Anthropic 托管的云会话中保留多久，见[保留状态](https://code.claude.com/docs/en/plugins/mods/interface.md#keep-state)。 |
| `$.env` | `get` 和 `set` 环境变量。将名称写成字符串字面量。 |
| `$.settings` | `read()` 解析为所有设置的合并对象。用 `{ source }` 或 `{ key }` 时，改为解析为[单个来源的设置或单个键的值](#read-one-source-or-one-key)。 |
| `$.session` | `messages()` 以 `{ role, text, toolUses }` 列表形式返回对话记录。还有工作目录、模型等。[`usage()`](https://code.claude.com/docs/en/plugins/mods/reference#mods-api-methods) 返回上下文窗口使用量和计划限制。 |
| `$.mcp` | 在已连接的 MCP 服务器上 `call` 一个工具 |
| `$.wasm` | `compile('./engine.wasm')` 将最大 64 MiB 的文件转换为可传给 `WebAssembly.instantiate` 的模块。将路径写成相对于调用文件的字符串字面量。需要 Claude Code v2.1.326 或更高版本。 |

文件、进程和请求各有几条自己的规则：

* **路径**：在 `$.fs` 和 `$.process` 中，相对路径相对于会话的工作目录解析，或相对于钩子正在处理其事件的子代理的工作目录解析
* **`$.fs.list`**：返回单个目录的条目，形式为 `{ name, kind, size, isLink, mtimeMs }`，不递归。`mtimeMs` 字段是文件的修改时间（自纪元以来的毫秒数），对于其他类型的条目为 `0`。
* **`$.process.run`**：接受参数列表且不使用 shell。无论退出码如何，都解析为 `{ exitCode, stdout, stderr }`。如果程序无法启动或在超时时仍在运行，则以错误拒绝；超时默认 30 秒，因此请用 `try` 和 `catch` 包裹它。
* **`$.http.fetch`**：最多跟随五次重定向。重定向到不同源时，它只保留你设置的 `accept`、`accept-language`、`content-type` 和 `user-agent` 请求头，丢弃其余部分，因此依赖其他请求头（例如 `Authorization`）的请求在该重定向之后可能失败。[限制](https://code.claude.com/docs/en/plugins/mods/reference.md#limits)给出其超时和响应体大小。

这些调用中的每一个本身都是一个事件，以不带 `$.` 的命名空间和方法命名，例如 `$.fs.read` 对应 `fs.read`。位于[调用链更早位置](https://code.claude.com/docs/en/plugins/mods/events.md#the-order-mods-run-in)的 mod 可以观察、改写或拒绝你的调用，组织的限制 mod 访问的方式正是如此。

mod 可以在命令已经产生输出或退出之后拒绝你的 `$.process.spawn` 调用，命令所做的任何事都不会撤销。此时调用以一条消息拒绝，消息以以下某个字符串加上拒绝 mod 的原因结尾：

* **`$.process.spawn started, and a plugin withheld its result:`**：拒绝的 mod 尚未将命令输出读到最后。如果命令仍在运行，Claude Code 会停止它。
* **`$.process.spawn ran, and a plugin withheld its result:`**：拒绝的 mod 已经将命令输出读到最后，因此命令已退出

### 读取全部设置、单个来源或单个键

`$.settings.read()` 解析为一个对象，按[优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)合并所有使用中的来源的设置。传入 `{ source }` 改为读取一个来源，传入 `{ key }` 读取一个键，或两者都传：

| 调用 | 解析为 |
| :- | :- |
| `$.settings.read()` | 合并后的设置作为一个对象。其顶层键与 `settings.json` 文件相同，例如 `permissions` 和 `hooks`。 |
| `$.settings.read({ source: 'policy' })` | 该单个来源的设置作为一个对象，当该来源没有任何设置时为 `{}` |
| `$.settings.read({ key: 'spinnerTipsEnabled' })` | 该键在合并设置中的值，当该键未设置时为 `undefined` |
| `$.settings.read({ key: 'spinnerTipsEnabled', source: 'user' })` | 该键在该单个来源中的值，当该来源未设置它时为 `undefined` |

对于 `source`，传入要读取的设置来源名称：

* **`user`**：`~/.claude/settings.json`
* **`project`**：`.claude/settings.json`
* **`local`**：`.claude/settings.local.json`
* **`flag`**：你通过 `--settings` 传入的内容，以及 SDK 的内联设置
* **`policy`**：[托管设置](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)

对于 `key`，传入一个顶层键的准确名称，而不是进入嵌套对象的点分路径。`key` 参数需要 Claude Code v2.1.304 或更高版本。

## 下一步

* [响应事件](https://code.claude.com/docs/en/plugins/mods/events.md)：钩住工具调用、提示词和轮次
* [在界面中绘制](https://code.claude.com/docs/en/plugins/mods/interface.md)：在面板中或提示词上方显示你的 mod 收集的内容
* [测试 mod](https://code.claude.com/docs/en/plugins/mods/test.md)：在测试中模拟这些调用中的任意一个
* [Mods 参考](https://code.claude.com/docs/en/plugins/mods/reference.md)：查找方法的位置，以及限制
