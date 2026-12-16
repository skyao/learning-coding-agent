---
title: "文档：用 mod 响应事件"
linkTitle: "mod 事件 hook"
date: 2026-12-16
originalTitle: "React to events with a mod"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/events"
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

**内容摘要**：mod 通过 `on(eventName, handler)` 注册事件 hook，hook 作为中间件链接收 `$`、事件 `e` 和 `next`，可观察、改写或直接返回结果短路事件；matcher 以对象字段过滤事件，字段可为单个值、值数组或正则表达式，事件名支持 `classic.*` 等通配符。`tool.call` 可拒绝、修改参数、重试、自行作答或扣留工具结果，`tool.check` 在 `PreToolUse` 之后、权限提示之前决定 `allow`、`ask` 或 `deny`。`prompt.submit` 可改写提示文本、追加 Claude 可见的上下文，或返回 `{ drop }` 停止提交；`turn.step` hook 需写成 async generator，可用 `next({ ...e, model })` 把请求改发给其他模型。多个 mod 的 hook 按来源排成一条链：内置 guard 与组织 mod、用户安装的 mod、`appendPlugins`、Claude Code 内置 mod；hook 失败时会根据是否已调用 `next` 决定跳过或保留结果，可用 `.catch` 处理器改为 fail closed。`{ plugin: '*' }` 需 Claude Code v2.1.323 或更高，`e.isReadOnly` 需 v2.1.304 或更高。

**保留理由**：说明 hook 的中间件链模型、matcher 与通配规则、各关键事件（tool.call、tool.check、prompt.submit、turn.step、settings.read 等）的返回结构与限权能力、mod 执行顺序和失败处理。

---

> 从 mod 处理 Claude Code 事件：观察、改写或应答工具调用、提示词和回合，过滤钩子处理哪些事件，并为与其他 mod 共存做好安排。

钩子（hook）是事件处理器（event handler），是 Claude Code 在某个具名事件发生时运行的函数。事件包括工具调用、提交的提示词、模型请求，以及会话的开始或结束。使用 [`on(eventName, handler)`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function) 函数注册钩子。

开始本页之前，先构建你的[第一个 mod](https://code.claude.com/docs/en/plugins/mods/create.md)。每个事件及其准确字段见[类型声明](https://code.claude.com/docs/en/plugins/mods/reference.md#look-up)。

## 钩子如何处理事件

钩子位于事件与 Claude Code 对该事件的处理之间，因此它可以观察事件、改写事件，或自行应答事件。它接收三个参数：[mods API](https://code.claude.com/docs/en/plugins/mods/api.md)（作为 `$`）、事件（作为 `e`）和下一个处理器（作为 `next`）。同一事件的处理器组成一条中间件链（middleware chain）。`next(e)` 调用下一个处理器——另一个 mod 的钩子，或者链末端的 Claude Code 自身行为——并解析为结果。你的钩子对 `next` 做什么，决定它采用三种做法中的哪一种。

### 观察事件

要观察事件而不改变它，完成你的工作并返回 `next(e)`。这个钩子记录 Claude 即将使用的每个工具：

```javascript
on('tool.call', async ($, e, next) => {
  // Runs before the tool does
  $.ui.log('Claude is about to use ' + e.tool)
  // Pass the event on unchanged
  return next(e)
})
```

在每个工具运行前，对话记录中会出现一行暗色文本，例如 `my-mod: Claude is about to use Bash`，其中 `my-mod` 是你的插件名。

要在事件之后采取操作，先 `await next(e)`，完成你的工作，然后返回结果。这个钩子在每个工具运行之后记录它：

```javascript
on('tool.call', async ($, e, next) => {
  // Let the tool run, and wait for its result
  const result = await next(e)
  // Runs after the tool does
  $.ui.log(e.tool + ' finished')
  // Give the result back unchanged
  return result
})
```

现在这一行会在每个工具完成后出现。两种方式下 Claude 读到的是同一个结果，因为钩子返回的是 `next(e)` 解析出的内容。

### 改写事件

要改变 Claude Code 处理的内容，请用事件修改后的副本调用 `next`。

这个钩子在提示词发送前去掉它的首尾空白：

```javascript
on('prompt.submit', async ($, e, next) => {
  // Pass on a copy of the event with its text changed
  return next({ ...e, text: e.text.trim() })
})
```

对于按纯文本输入的提示词，后续处理器和 Claude 收到的是去掉首尾空白后的提示词。

### 应答事件

要自行处理事件，请返回一个结果而不调用 `next`。这会短路整条链，因此后续的 mod 和 Claude Code 自身行为都不会运行。这个钩子拒绝每一条 Bash 命令：

```javascript
on('tool.call', { tool: 'Bash' }, async () => {
  // No call to next, so the command never runs
  return { deny: 'Bash is turned off in this project. Use the file tools.' }
})
```

当 Claude 尝试一条 Bash 命令时，命令不会运行，Claude 读到 `deny` 文本作为该工具的结果。每个事件都有自己的结果形状，[类型声明](https://code.claude.com/docs/en/plugins/mods/reference.md#look-up)中列出了它们。

### 过滤钩子处理哪些事件

要让钩子只对某些事件运行，请把过滤器作为第二个参数传给 `on`。Claude Code 把该过滤器称为匹配器（matcher）。它是一个对象，其字段会与事件的字段比较，只有当每个字段都匹配时钩子才运行。字段可以是一个值、一个允许值的数组或一个正则表达式。

这个示例中的每一行都为更窄的一组工具调用注册同一个函数 `hook`：

```javascript
// A string matches one value: Bash calls only
on('tool.call', { tool: 'Bash' }, hook)
// An array matches any value in it: Edit calls and Write calls
on('tool.call', { tool: ['Edit', 'Write'] }, hook)
// A regular expression matches by pattern: every tool of one MCP server
on('tool.call', { tool: /^mcp__github__/ }, hook)
```

`hook` 对一次 Bash、Edit 或 Write 调用运行一次，对调用名称以 `mcp__github__` 开头的工具运行一次。对任何其他工具（例如 Read）的调用不匹配这三者，因此 `hook` 不会为它运行。

事件名可以是通配符。`'classic.*'` 匹配每个[设置钩子事件](#hook-the-settings-hook-events)。`'*'` 匹配大多数事件，但不匹配[遥测事件](https://code.claude.com/docs/en/plugins/mods/reference.md#telemetry)，遥测事件使用自己的名称和 `{ to: 'collector' }` 过滤器。

每个事件每个匹配器只注册一次。如果你在没有匹配器的情况下为 `session.start` 调用两次 `on`，模块会加载失败并报 `on("session.start") is registered twice without a matcher`。把 mod 在会话启动时做的所有事情放进一个钩子。

#### 钩住其他 mod 的绘制和控件

要钩住其他 mod 的控件、面板或提示词上方的行，传入带 `plugin` 的匹配器。使用不带市场的 mod 名，例如 `{ plugin: 'other-mod' }`；要对每个 mod 生效则用 `{ plugin: '*' }`。没有 `plugin` 时，针对 `ui.press`、`ui.input`、`ui.select` 或 `ui.focus` 的钩子不会为其他 mod 的控件运行，而 `ui.render` 钩子会跳过它们的面板和提示词上方的行。

无匹配器的通配符钩子，例如 `on('*', hook)` 或 `on('ui.*', hook)`，仍会对每个 mod 运行。带匹配器的通配符也需要 `plugin`。

> [!NOTE]
>
> `{ plugin: '*' }` 需要 Claude Code v2.1.323 或更高版本。在 v2.1.323 之前，没有 `plugin` 的钩子对每个 mod 运行，而带 `{ plugin: '*' }` 的钩子不会运行。要在两个版本上都匹配每个 mod，请在 `ui.press`、`ui.input` 和 `ui.select` 上使用 `{ plugin: /./ }`。对于 `ui.focus` 和 `ui.render`，请使用 `on('ui.*', hook)` 并在 `next.event` 中检查事件名，例如 `if (next.event !== 'ui.focus') return next(e)`。

## 钩住 Claude 正在做的事

处理以下事件，以便在工具调用、提示词、回合或设置读取发生时查看或更改它们。每个事件以及钩子可以返回什么，见[类型声明](https://code.claude.com/docs/en/plugins/mods/reference.md#look-up)。

### 防护或更改工具调用

`tool.call` 钩子能看到 Claude 即将使用的每个工具，因此它可以拒绝调用、更改参数或放行。`tool.call` 在 Claude Code 即将运行工具时触发，包括子代理发出的调用和对 MCP 工具的调用。`e.tool` 是工具名，工具的参数是 `e` 的字段，例如 Bash 的 `e.command`。当你调用 `next(e)` 时，Claude Code 会运行权限检查，然后运行该工具。

这个钩子拒绝强制推送的 Bash 命令，并告诉 Claude 原因：

```javascript
// The matcher limits the hook to Bash calls, so e.command is the shell command
on('tool.call', { tool: 'Bash' }, async ($, e, next) => {
  if (/git push .*--force/.test(e.command)) {
    // Returning without calling next answers the event, so the command never runs
    return { deny: 'Force pushes are not allowed in this repository. Push to a new branch instead.' }
  }
  // Every other command goes on to the permission check and then to Bash
  return next(e)
})
```

当 Claude 尝试 `git push --force` 时，命令不会运行，也不会出现权限提示，因为钩子从未调用 `next`。Claude 读到 `deny` 文本作为该工具的结果，因此请把它写成 Claude 能照做的指令。其他每条 Bash 命令都与没有该 mod 时一样运行。

如果这个钩子抛出异常或超时，Claude Code 会跳过它，命令就像没有该 mod 一样继续。要改为拒绝该命令，请[添加 `.catch` 处理器](#handle-a-hook-that-fails)。

要在工具运行之后采取操作，先 `await next(e)`，完成你的工作，然后返回 `next` 给你的内容。这个钩子记录 Claude 更改的每个 `.mdx` 文件，使用 [`$.ui.log`](https://code.claude.com/docs/en/plugins/mods/api#show-something-without-starting-a-turn)，它会向对话记录添加一行 Claude 不会读取的暗色文本：

```javascript
on('tool.call', { tool: ['Edit', 'Write'] }, async ($, e, next) => {
  // Wait for the permission check and the tool, and keep what they produced
  const result = await next(e)
  // A refused or failed call has deny or isError set
  const changed = !result.deny && !result.isError
  if (changed && e.file_path.endsWith('.mdx')) $.ui.log('Claude changed ' + e.file_path)
  // Return the result as it came, so Claude reads what the tool returned
  return result
})
```

在 Claude 编辑或写入 `.mdx` 文件后，对话记录中的一行暗色文本会写出文件名。其他类型的文件，或者被拒绝、失败的调用，都不会记录任何内容。Claude 看到的调用没有变化，因为钩子返回的是它收到的结果。

你的钩子还可以更改调用、重试调用、自行应答调用，或者扣留结果：

* **更改调用**：把更改后的参数传给 `next`。
* **重试调用**：再次调用 `next(e)`。看到第一次结果的 `isError` 的钩子可以再次运行工具并返回那个结果。
* **自行应答调用**：不调用 `next`，返回一个带 `result` 字段的对象；对于内置工具，请让 `result` 具有该工具自身结果在你的构建的[类型](https://code.claude.com/docs/en/plugins/mods/create.md#get-the-types-for-your-build)中的形状。不会出现权限提示，工具也不会运行，因此你返回的结果就是 Claude 了解到的全部情况。
* **对 Claude 扣留结果**：在 `await next(e)` 之后返回 `{ deny: reason }`。Claude 读到你的原因，而不是 `next` 返回的内容。当工具已经运行时，该拒绝会阻止 Claude 看到其结果，但不会撤销工具做过的任何事。当工具运行并成功时，原因前面会有一条类似 `Bash ran, and a plugin withheld its result:` 的说明。

[托管设置](https://code.claude.com/docs/en/server-managed-settings.md)中的钩子会在任何 mod 的 `tool.call` 钩子之前运行。当托管钩子阻止该调用时，没有任何 mod 的 `tool.call` 钩子会为该调用运行。

#### 暂缓工具调用直到用户决定

要在工具运行前询问用户，请在 `tool.call` 钩子中调用 `$.ui.ask` 方法并等待回答。

这个示例中的 `RISKY` 模式匹配 `rm -r`、`rm -rf`、`git reset --hard`，以及带 `--force` 的 `git push`，并且漏掉其他写法，例如 `git push -f`。这个模块在运行匹配该模式的 Bash 命令前先询问：

```javascript
const RISKY = /\brm\s+-rf?\b|\bgit\s+reset\s+--hard\b|\bgit\s+push\b.*--force/

export function register(on) {
  on('tool.call', { tool: 'Bash' }, async ($, e, next) => {
    // Let every other command through without a question
    if (!RISKY.test(e.command)) return next(e)
    // Start from the safe answer, so a question nobody answers refuses the command
    let answer = 'Refuse'
    try {
      // The tool call waits here until the user picks one of the two labels
      answer = await $.ui.ask('Run this command? ' + e.command, ['Run it', 'Refuse'])
    } catch {
      // The user dismissed the question, or this is a claude -p run with nobody to ask
    }
    if (answer !== 'Run it') {
      // Answer without calling next, so the command doesn't run
      return { deny: 'The user declined this command. Ask before trying a different approach.' }
    }
    return next(e)
  })
}
```

当 Claude 尝试 `rm -rf build` 这样的命令时，问题中会带上该命令并出现，命令会等待回答：

* **用户选择 Run it**：钩子调用 `next(e)`，之后仍会运行通常的权限检查
* **用户选择 Refuse**：命令不运行，Claude 读到 `deny` 文本
* **用户输入回答**：`$.ui.ask` 解析为输入的文字。钩子把它与 `Run it` 比较，因此任何其他文字都会拒绝该命令
* **无人回答**：在 `claude -p` 运行中或用户关闭问题时，`$.ui.ask` 会拒绝，因此 `catch` 块把回答保持为 `Refuse`

把等待放在 `$.ui.ask` 内部，因为这段时间不计入钩子的[时间限制](https://code.claude.com/docs/en/plugins/mods/reference.md#limits)。等待你自己的 promise 所花的时间则计入。

Claude Code 会跳过一个超时的钩子，因此被暂缓的命令会运行。要改为拒绝它，请在 `on` 返回的注册对象上链式添加[一个 `.catch` 处理器](#handle-a-hook-that-fails)。该处理器与钩子内部的 `catch` 块是分开的。

#### 在询问用户前批准或拒绝工具调用

要决定一个工具调用是否可以运行，请处理 `tool.check`，这是 Claude Code 做出该决定的事件。

对于固定的命令或路径，请使用[权限规则](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)，例如 `Bash(npm test)`，它不需要代码。当决定取决于当时为真的情况（例如当前 Git 分支或另一个钩子记录的值）时，再处理 `tool.check`。

* **返回什么**：要自己决定调用，请返回你自己的对象，例如 `{ decision: 'allow' }` 或 `{ decision: 'deny', reason }`。要保留原决定，请返回 `await next(e)` 给你的内容。
* **`await next(e)` 给你什么**：Claude Code 自身的决定，形式为一个对象，其 `decision` 为 `allow`、`ask` 或 `deny`。`next(e)` 运行期间不会出现权限提示。
* **参数**：`e.input` 存放工具的各个参数，例如 Bash 的 `command`
* **`tool.check` 何时触发**：在 [`PreToolUse` 钩子](https://code.claude.com/docs/en/hooks#pretooluse)运行之后，在权限提示、[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)的分类器或 [`PermissionRequest`](https://code.claude.com/docs/en/hooks#permissionrequest) 钩子之前

这个钩子在当前分支为 `main` 时拒绝 `git push`：

```javascript
on('tool.check', { tool: 'Bash' }, async ($, e, next) => {
  // Claude Code's own decision
  const decided = await next(e)
  if (!e.input.command.includes('git push')) return decided
  const branch = await $.process.run(['git', 'branch', '--show-current'])
  if (branch.stdout.trim() !== 'main') return decided
  return { decision: 'deny', reason: 'Push from a branch other than main' }
})
```

该钩子在 `main` 上拒绝 `git push`，其他所有调用则原样通过：

* **在 `main` 上**：即使某条规则允许 `git push`，钩子也返回 `deny`
* **在其他分支上，以及其他命令**：调用得到没有该 mod 时会得到的决定
* **钩子抛出异常或超时**：调用同样得到没有该 mod 时会得到的决定。要改为拒绝调用，请[添加一个 `.catch` 处理器](#handle-a-hook-that-fails)，返回 `{ decision: 'deny', reason: 'the reason' }`。

该钩子匹配命令文本，因此请把它当作给 Claude 的提醒。要为所有人阻止推送到 `main`，请在 Git 托管平台上保护该分支。

> [!NOTE]
>
> `tool.check` 钩子也可以返回 `allow` 或 `ask`。在[计划模式](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-plan-mode)下，对于非只读的调用（例如文件编辑），你的钩子可以收紧 `next(e)` 返回的决定，但不能放宽它。关于你的钩子的 `allow` 无法替换的权限规则和 `PreToolUse` 钩子决定，见[用钩子扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

#### 检查工具调用是否为只读

在 [`tool.check`](#approve-or-refuse-a-tool-call-before-the-user-is-asked) 钩子中，当工具把该调用报告为只读时，`e.isReadOnly` 为 `true`。否则该字段不存在，而不是 `false`。`e.isReadOnly` 需要 Claude Code v2.1.304 或更高版本。

有些工具（例如 Read、Grep、Glob 和 WebSearch）把每次调用都报告为只读。Bash 和 MCP 工具在以下情况下把调用报告为只读：

* **Bash**：命令通过 Claude Code 内置的[只读命令检查](https://code.claude.com/docs/en/permissions.md#read-only-commands)
* **MCP 工具**：服务器把该工具的 `readOnlyHint` 注解设为 `true`

这个值是工具自身的报告，因此不要仅凭该字段就批准调用。例如，WebFetch 和 Agent 调用会报告为只读，尽管 [WebFetch](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)会请求 URL，而 [Agent](https://code.claude.com/docs/en/tools-reference.md#agent-tool-behavior)会启动一个运行自有工具的子代理。

这个钩子对每个非只读且尚未被拒绝的 `mcp__github__` 调用返回 `ask`：

```javascript
on('tool.check', { tool: /^mcp__github__/ }, async ($, e, next) => {
  const decided = await next(e)
  // Read-only calls and denied calls pass through unchanged
  if (e.isReadOnly || decided.decision === 'deny') return decided
  return { decision: 'ask', reason: 'This tool can change the GitHub repository' }
})
```

#### 按调用是否只读过滤 `tool.check` 钩子

要按 [`e.isReadOnly`](#check-whether-a-tool-call-is-read-only) 限制钩子处理哪些调用，请用[匹配器](#filter-which-events-a-hook-handles)处理只读调用，用钩子主体处理其余调用：

* **只读调用**：在匹配器中加入 `isReadOnly: true`，例如 `on('tool.check', { tool: 'Bash', isReadOnly: true }, hook)`
* **非只读调用**：在钩子主体中测试 `e.isReadOnly`，就像 [`mcp__github__` 示例](#check-whether-a-tool-call-is-read-only)那样。如果你在匹配器中放入 `isReadOnly: false`，钩子永远不会运行。

### 改写或补充提示词

要改写提示词或向提示词追加内容，请处理 `prompt.submit`，从 `e.text` 读取提示词，并返回下表中的值：

| 要做什么 | 返回什么 |
| :- | :- |
| 改写按纯文本输入的提示词。对话记录和你的[提示词历史](https://code.claude.com/docs/en/interactive-mode.md#command-history)显示新文本。 | `next({ ...e, text: newText })` |
| 在提示词后添加只有 Claude 能读到的文本 | `next({ ...e, context: [...(e.context ?? []), extraText] })` |
| 停止发送提示词 | `{ drop: 'the reason' }` |

这个钩子在提示词提到拉取请求时，为 Claude 添加当前分支名：

```javascript
on('prompt.submit', async ($, e, next) => {
  // Pass on a prompt that doesn't mention a pull request as it is
  if (!/\bPR\b|pull request/i.test(e.text)) return next(e)
  const git = await $.process.run(['git', 'branch', '--show-current'])
  // Outside a git repository the command fails, so there's no branch to add
  if (git.exitCode !== 0) return next(e)
  // Keep any context an earlier hook added, and add one more line for Claude
  return next({ ...e, context: [...(e.context ?? []), 'Current branch: ' + git.stdout.trim()] })
})
```

当你发送 `open a PR for this change` 这样的提示词时，你的消息在对话记录中看起来相同，而 Claude 还会在它后面读到类似 `Current branch: feature/auth` 的一行。不提及拉取请求的提示词原样通过，`git` 也不会运行。

#### 停止提示词

要停止提示词，请从 `prompt.submit` 钩子返回 `{ drop: 'the reason' }`，且不调用 `next`。用户会在提示词输入框中拿回这段文本，并看到 `Prompt dropped by a hook:`，后面跟着你的原因。

有些提示词仍会通过，例如：

* **延迟丢弃**：如果你在 `next(e)` 已经让提示词通过之后才返回 `drop`，钩子会[失败](#handle-a-hook-that-fails)，消息中包含 `a drop after its next() was answered`。请在调用 `next` 之前决定是否丢弃。
* **钩子失败**：如果你的钩子在调用 `next` 之前抛出异常或超时，Claude Code 会跳过该钩子。要改为停止提示词，请[添加 `.catch` 处理器](#handle-a-hook-that-fails)。
* **分叉技能**：对于带 `context: fork` 的[技能](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)的 `/command`，你的钩子不会运行。要停止该命令，请从 [`command.run`](https://code.claude.com/docs/en/plugins/mods/api#add-a-command) 钩子返回 `{ text: 'the reason' }`，且不调用 `next`。

#### 更改命令参数

要更改 `/command` 的参数，请从 [`command.run`](https://code.claude.com/docs/en/plugins/mods/api#add-a-command) 钩子返回 `next({ ...e, args: newArgs })`。

然后，在任何重写 `text` 的 `prompt.submit` 钩子中，当 `e.command` 已设置时，对命令跳过重写。`e.command` 需要 Claude Code v2.1.299 或更高版本。

#### 更改系统提示词、上下文或技能文本

[其他事件](https://code.claude.com/docs/en/plugins/mods/reference.md#prompts-and-what-claude-reads)涵盖 Claude 读取的其余内容：`prompt.section` 对应系统提示词的每一节，`prompt.context` 对应随第一条消息发送的上下文，`skill.prompt` 对应技能的文本。要在对话开始之后更改某一节，见[发送更改后的系统提示词小节或工具描述](https://code.claude.com/docs/en/plugins/mods/reference.md#break-prompt-cache)。

在 `skill.prompt` 钩子中，你还可以在 `e.pluginName` 和 `e.path` 中读取该技能来自哪个插件或哪个文件。这些字段需要 Claude Code v2.1.299 或更高版本。

### 跟踪回合

回合（turn）是 Claude 为回答一个提示词所做的全部事情。处理 `turn.start`、`turn.step` 和 `turn.complete` 可以跟踪一个回合：

| 事件 | 何时触发 | 钩子可以做什么 |
| :- | :- | :- |
| `turn.start` | 回合开始。子代理的回合触发它时会设置 `e.agentId`，这需要 Claude Code v2.1.299 或更高版本。 | 观察。`e.turnId` 在另外两个事件中标识该回合。 |
| `turn.step` | Claude Code 即将向模型发送一个请求。带工具调用的回合会有多个请求。子代理的请求会设置 `e.agentId`。 | 读取每个请求的 token 用量，用 `next({ ...e, model })` 把它发送给其他模型，或者不调用模型直接应答 |
| `turn.complete` | 回合结束，包括用户中断的回合，此时 `e.isAborted` 为 `true`。`e.reason` 为 `answer`、`aborted`、`refusal` 或 `error`。`e.answer` 是 Claude 的最终文本，`e.durationMs` 是耗时，`e.usage` 是该回合的 token 总计。子代理的回合触发它时会设置 `e.agentId`。 | 观察。在主对话中，返回带 `text` 字段的对象（例如 `{ text: 'Done in 12 seconds' }`），在回答下方显示一行。 |

把 `turn.step` 钩子写成异步生成器，因为事件是流式的。`yield* next(e)` 会在响应流式传来的同时转发它，并求值为完成后的结果。这个钩子记录每个请求中有多少由 Claude API 从[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md)提供：

```javascript
// function* makes the hook a generator, which can pass the response on piece by piece
on('turn.step', async function* ($, e, next) {
  // Send the request, forward each piece as it arrives, and keep the finished result
  const result = yield* next(e)
  // Skip a result that reports no token counts
  if (result.usage) {
    $.ui.log('cache read ' + result.usage.cache_read_input_tokens + ' · wrote ' + result.usage.cache_creation_input_tokens)
  }
  // Return the result unchanged, so the turn continues as usual
  return result
})
```

Claude 的响应像没有 mod 时一样流式显示在屏幕上。每个请求结束后，对话记录中的一行暗色文本会给出从缓存读取的 token 数和写入缓存的 token 数。带工具调用的回合会有多个请求，因此会添加多行。

`result.usage` 存放 Claude API 为某个请求报告的 token 计数，以及应答的 `model`：`input_tokens`、`output_tokens`、`cache_read_input_tokens` 和 `cache_creation_input_tokens`。钩子也会为子代理的请求运行，因此当你只想处理主对话时，请检查 `e.agentId`。

要查看 API 在请求期间自行运行的工具调用（例如对 [advisor 工具](https://code.claude.com/docs/en/advisor.md)的调用），请读取 `result.serverToolUses`。Claude Code 不运行这些调用，因此不会为它们触发 `tool.call` 或 `tool.check` 钩子。响应中没有这类调用时该字段不存在，并且它需要 Claude Code v2.1.290 或更高版本。

#### 把请求发送给其他模型

如果 `model` 是 `haiku` 这样的别名时 `turn.step` 请求因模型错误而失败，请升级到 Claude Code v2.1.309 或更高版本，或者使用完整模型 id。在 v2.1.309 之前，别名会按所写内容原样发出。

要把请求发送给其他模型，请把修改了 `model` 的事件传给 `next`，例如 `yield* next({ ...e, model: 'haiku' })`。

### 更改或拒绝读取设置

使用 `settings.read` 钩子更改或拒绝一次设置读取，无论是 mod 的还是 Claude Code 自身的：

* **mod 的读取**：mod 调用 [`$.settings.read`](https://code.claude.com/docs/en/plugins/mods/api#read-one-source-or-one-key)。
* **Claude Code 自身的读取**：你的钩子首次运行于 Claude Code 合并会话设置时，即在会话的 mod 加载完成后。当设置或已加载的插件变化时，你的钩子会再次运行。

检查哪些 mod 会收到此事件，以及你的 Claude Code 版本：

* **内置防护**：在[内置防护](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)加载的地方，它可以在你安装或用 `--plugin-dir` 加载的 mod 中跳过此钩子。要检查，请在[调试日志](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#read-the-debug-log)中搜索 `settings.read bypassed by cc-plugin-sec-default`。如果带有该文本的一行写明了你的 mod，请让你的组织管理员[把该 mod 安装为组织的 mod 之一](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods)。
* **版本**：在 Claude Code 自身读取时触发事件，以及 `e.layers` 字段，需要 Claude Code v2.1.304 或更高版本。

#### `settings.read` 钩子接收什么

| 字段 | 类型 | 内容 |
| :- | :- | :- |
| `e.layers` | 数组 | 每个正在使用且持有设置的来源对应一个 `{ source, settings }` 对象，按[优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)从低到高排列：`plugin`、`user`、`project`、`local`、`flag`、`policy`。在 `claude plugin test` 中为空。 |
| `e.source` | 字符串 | mod 请求的单个来源，例如 `$.settings.read({ source: 'policy' })`。此时 `e.layers` 只包含该层。在 Claude Code 自身读取时以及对合并设置的任何其他读取中不存在。 |

在 `e.layers` 中，`plugin` 存放已启用插件提供的设置，它只是层名，不是可以传给 `$.settings.read` 的 `source`。`flag` 存放通过 `--settings` 传入的设置，`policy` 存放托管设置。

#### 区分 Claude Code 自身的读取与 mod 的读取

检查 [`next.origin`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function)：

* **Claude Code 自身的读取**：`{ plugin: 'engine', tier: 'core' }`
* **mod 的读取**：`plugin` 是发起调用的 mod 的名称

#### `settings.read` 钩子可以返回什么

原样返回 [`next(e)`](#settings-read-next) 的结果以保持读取不变，或者返回以下之一：

| 返回 | 在 [Claude Code 自身的读取](#settings-read-hook)时 | 在 mod 的读取时 |
| :- | :- | :- |
| `{ value }` | 对每个更改的键，如果值[符合该键的 schema](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#settings-read-key-refused)，你会在会话的合并设置中替换它的整个值 | 该 mod 的调用解析为你的 `value`，或解析为从中取出的它请求的 `key`，因此请返回完整对象而不是数组 |
| `{ deny: reason }` | 会话保持任何钩子应答之前合并的设置，[调试日志会记录你的 `reason`](https://code.claude.com/docs/en/plugins/mods/troubleshoot#settings-read-refused) | 该 mod 的调用以 `<calling mod>: $.settings.read: <reason>` 拒绝 |

在 Claude Code 自身的读取中，请基于 [`next(e)` 的 `value`](#settings-read-next) 构建你的 `{ value }`，因为未包含的键会被取消设置。在 Claude Code 分别从每个来源读取某个键（例如 `env`）的地方，在 `value` 中更改它[没有效果](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#settings-read-key-no-effect)。

#### `next(e)` 给 `settings.read` 钩子返回什么

`next(e)` 解析为 `{ value }` 或 `{ deny }`：

* **`{ value }`**：`value` 是合并后的设置，或者在设置了 [`e.source`](#settings-read-receives) 时是单个来源的设置。如果[在你的钩子之后运行](#the-order-mods-run-in)的钩子返回了它自己的 `{ value }`，你得到的会是那个钩子的 `value`。
* **`{ deny }`**：在你的钩子之后运行的钩子拒绝了该读取。原样返回那个 `{ deny }`。

#### 从 `settings.read` 钩子更改一项设置

首先检查[哪些 mod 会收到此事件，以及从哪个版本开始](#settings-read-hook)。

要更改一个键，请展开 [`next(e)`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function) 的 `value` 并设置该键，就像这个钩子对 [`spinnerTipsEnabled`](https://code.claude.com/docs/en/settings-reference#spinnertipsenabled) 所做的那样。该钩子不检查 [`next.origin`](#settings-read-origin)，因此它既会在 [Claude Code 自身的读取](#settings-read-hook)时更改该键，也会在 mod 的合并读取时更改该键：

```javascript
on('settings.read', async ($, e, next) => {
  const read = await next(e)
  // Pass through a read of one source, so that only the merged settings change.
  // Pass through a { deny } from a later hook too: it has no value.
  if (e.source || !read.value) return read
  // Keep every other key and change this one
  return { value: { ...read.value, spinnerTipsEnabled: false } }
})
```

在 Claude Code 自身的读取中，如果你的钩子返回超出该键 schema 的值，例如字符串，那么只有该键保持任何钩子应答之前合并的值。调试日志随后会显示 [`the answer for <key> is no value the key can hold`](https://code.claude.com/docs/en/plugins/mods/troubleshoot#settings-read-key-refused)。如果你的值符合要求但该键仍不改变，见[为什么某个键不生效](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#settings-read-key-no-effect)。

### 处理设置钩子事件

要处理[设置钩子事件](https://code.claude.com/docs/en/hooks.md#hook-events)，请在其名称前加上 `classic.` 前缀，例如 `classic.Stop`。在[内置防护](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)加载的地方，你安装的 mod 中[针对这些事件的钩子不会运行](https://code.claude.com/docs/en/plugins/mods/admin.md#hooks-the-guard-passes-over)。

在 `classic.PreToolUse` 上，`e` 只描述工具调用：`e.tool` 中是工具名，内置工具的参数作为字段，例如 Bash 的 `e.command`。在其他事件上，`e` 具有其设置钩子从 stdin 读取的字段。

这个钩子使用 `Stop`（在 Claude 完成响应时触发）记录会话对话记录的保存位置：

```javascript
on('classic.Stop', async ($, e, next) => {
  // e has the same fields a Stop hook in a settings file reads from stdin
  $.ui.log('Transcript saved at ' + e.transcript_path)
  // Pass the event on, so Stop hooks in your settings files still run
  return next(e)
})
```

每次 Claude 完成响应时，对话记录中的一行暗色文本会给出对话记录文件的路径。该钩子返回 `next(e)`，因此它只是观察事件，不会改变回合结束的方式。

## 与其他 mod 一起运行

多个 mod 可以处理同一事件，其中任何一个都可能失败。如果你的 mod 会阻止工具调用，请检查它在链中的位置，以及它的钩子失败时会发生什么。

### mod 的运行顺序

同一事件上的钩子组成一条中间件链。每个 mod 的 `next` 调用下一个 mod 的钩子，最后一个 `next` 到达 Claude Code 自身的行为。第一个 mod 在最外层：它先于其他 mod 看到事件，并在它们之后看到结果，而且由它决定其他 mod 是否运行。较晚的 mod 无法阻止较早的 mod 看到事件。

Claude Code 按每个 mod 的来源排列链条：

1. 内置防护 `sec-default@builtin`（[若加载](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)）、你的组织在 [`prependPlugins`](https://code.claude.com/docs/en/plugins/mods/admin#install-your-organizations-mods) 设置中列出的 mod，然后是不在 `appendPlugins` 设置中的任何其他算作你组织的 mod
2. 你安装的 mod
3. 你的组织在 `appendPlugins` 中列出的 mod
4. Claude Code 内置的其他 mod

在你安装的 mod 中，一个 mod 会在它自己的清单中 `dependencies` 下列出的 mod 之前运行。在同一个模块内，钩子按 `register` 调用 `on` 的顺序运行。

#### 设置钩子在顺序中的位置

设置文件中配置的 `PreToolUse` 钩子也会在工具调用期间运行，位置在 mod 链中的固定节点：

* **来自托管设置的 `PreToolUse` 钩子**：在第一个 mod 的 `tool.call` 钩子之前运行。当托管钩子阻止调用时，没有任何 mod 的 `tool.call` 钩子会为该调用运行。
* **来自其他设置文件和插件 `hooks/hooks.json` 的 `PreToolUse` 钩子**：在最后一个 mod 调用 `next` 之后运行，作为 Claude Code 自身行为的一部分。不调用 `next` 就应答 `tool.call` 的 mod 会阻止它们运行；调用 `next` 的 mod 会在它返回的结果中看到它们的决定。

[`tool.check`](#approve-or-refuse-a-tool-call-before-the-user-is-asked) 在 `PreToolUse` 钩子运行之后触发。关于 `tool.check` 钩子的 `allow` 无法替换的权限规则和 `PreToolUse` 钩子决定，见[用钩子扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

### 处理失败的钩子

失败的钩子不会中断会话，而且你可以决定改为发生什么。当没有 `.catch` 处理器的钩子抛出异常、超时或返回形状错误的结果时，接下来会发生什么取决于它是否已经调用了 `next`：

* **在调用 `next` 之前失败**：Claude Code 跳过它，由下一个处理器代替它运行
* **在 `next` 解析之后失败**：该结果保持不变，不会重新运行任何东西

会有一行指明 mod、事件和原因，例如 `my-mod: tool.call hook skipped: threw Error: boom`。在哪里读到它取决于会话，见[查明 mod 为什么什么都不做](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#find-out-why-a-mod-does-nothing)中的列表。其[树未通过校验](https://code.claude.com/docs/en/plugins/mods/interface.md#build-a-tree-from-elements)的 `ui.render` 钩子也算作返回了错误形状的钩子。

要让阻止调用的钩子在失败时默认拒绝（fail closed），请添加一个 `.catch` 错误处理器代为应答。这里 `guard` 是你的钩子函数，处理器测试 [`next.called`](https://code.claude.com/docs/en/plugins/mods/reference#the-hook-function) 来判断 `guard` 失败时是否已经调用过 `next`：

```javascript
// on returns a registration, and .catch attaches a handler to that one hook
on('tool.call', { tool: 'Bash' }, guard).catch(async ($, e, next) => {
  // guard had already called next, so return what came back
  if (next.called) return next(e)
  // next.error.kind says why the handler was asked, such as 'throw' or 'timeout'
  return { deny: 'The command guard failed, so this command was not run: ' + next.error.kind }
})
```

当 `guard` 在 Bash 调用上抛出异常或超时时，Claude Code 会用同一事件调用该处理器：

* **`guard` 在调用 `next` 之前失败**：命令不运行，Claude 读到末尾带 kind 的 `deny` 文本
* **`guard` 在调用 `next` 之后失败**：处理器的 `next(e)` 解析为 `guard` 的调用产生的那个结果，且不会再次运行命令，Claude 读到该结果

处理器有自己更短的[时间限制](https://code.claude.com/docs/en/plugins/mods/reference.md#limits)。如果处理器本身抛出异常或超时，Claude Code 会像它没有处理器一样跳过该钩子。当 `guard` 没有调用 `next` 时，命令随后就像没有该 mod 一样继续。

相同的处理器形状适用于 `prompt.submit` 或 `config.set` 上的防护。当 `next.called` 为 false 时，返回该事件的拒绝：`prompt.submit` 返回 `{ drop: 'the reason' }`，`config.set` 返回 `{ deny: 'the reason' }`。

在 `tool.check` 和 `plugin.register` 上，在 `next` 解析之后返回的拒绝仍然有效，因此不需要测试 `next.called` 直接返回即可：

* **`tool.check`**：返回 `{ decision: 'deny', reason: 'the reason' }`
* **`plugin.register`**：返回 `{ refuse: 'the reason' }`。在 v2.1.326 或更高版本上，另一个 mod 的整个插件随后会被排除在外。要只停止该 mod，见[当你的检查失败时拒绝 mod](https://code.claude.com/docs/en/plugins/mods/admin.md#refuse-mods-when-your-check-fails)。

在 `tool.call` 上，在 `next` 解析之后返回的 `deny` 会[对 Claude 扣留结果](#guard-or-change-a-tool-call)。

## 后续步骤

* [使用 mods API](https://code.claude.com/docs/en/plugins/mods/api.md)：添加命令和工具、调用模型，并定时运行工作
* [在界面中绘制](https://code.claude.com/docs/en/plugins/mods/interface.md)：在面板或提示词上方展示钩子收集的内容
* [测试 mod](https://code.claude.com/docs/en/plugins/mods/test.md)：在测试中触发这些事件中的任意一个
* [Mods 参考](https://code.claude.com/docs/en/plugins/mods/reference.md)：在哪里查找事件，以及限制
