---
title: "文档：用 Code Mode 从代码运行工具调用"
linkTitle: "Code Mode"
date: 2026-12-15
originalTitle: "Run tool calls from code with Code Mode"
sourceUrl: "https://code.claude.com/docs/en/code-mode"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 功能更新, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Code Mode 是 Claude Code 的实验性功能，默认关闭，Claude 改为编写一段 JavaScript 在一次代码中发起多个工具调用，由 Claude Code 在会话中运行该代码。它适合重复修改多文件、需要过滤搜索结果以及并行执行多个独立命令等任务，代码在对话中以折叠的 Code 行出现，可按 Ctrl+O 查看。启用需设置环境变量 CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1，要求 Claude Code v2.1.323 或更高版本、原生构建和受支持的模型（Claude Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 5.2），使用云提供商需 v2.1.331 或更高版本。限制包括不支持 VS Code 面板、Desktop app 和云会话，且无法使用 Remote Control、Claude in Chrome 或 computer use，恢复会话时也必须保持 Code Mode 开启。

**保留理由**：给出 Code Mode 的工作原理、适用任务、版本与提供商/模型要求、启用步骤，以及权限检查、长时运行与后台执行、hook 脱敏和故障排查等操作细节。

---

用 Code Mode 从代码运行工具调用

> 试试 Code Mode（代码模式）：这是一项实验性功能，Claude 编写 JavaScript，在一步中发起多个工具调用。

Code Mode 改变了 Claude 使用其[工具](https://code.claude.com/docs/en/tools-reference.md)的方式。没有 Code Mode 时，Claude 直接请求 Bash、Read 或 Edit 等工具调用，并读取每个结果后再决定下一步做什么。使用 Code Mode 时，Claude 编写一段 JavaScript 来发起这些工具调用，Claude Code 在你的会话中运行该代码。

> [!NOTE]
>
> Code Mode 是实验性的，默认关闭。它可能在任何版本中更改或被移除。要分享反馈，请运行 `/feedback`。

## Code Mode 如何工作

在 Code Mode 会话中，你仍然用提示词描述任务，Claude 编写 JavaScript 来执行。一段代码可以并行运行命令、在下一个调用中使用上一个结果，并返回 Claude 需要读取的那部分输出。

例如，如果你让 Claude 提高重试上限，Claude 可能会编写以下代码来查找文件、编辑它并运行测试。最后一行把文件的路径和测试输出返回给 Claude：

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
const target = files.trim().split("\n")[0];
await edit(target, "maxAttempts: 3", "maxAttempts: 5");
({ edited: target, tests: $`npm test -- retryPolicy`.nothrow() });
```

在对话中，你看到的是工具调用（例如编辑的差异），而不是代码。要阅读代码，按 `Ctrl+O` 打开[转写记录查看器（transcript viewer）](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer)。每段代码在那里显示为折叠的 **Code** 行，并附有如何展开的提示。

### 什么时候使用 Code Mode

在需要大量相关工具调用的任务上试试 Code Mode，例如：

* 在多个文件中重复进行的修改
* 搜索结果需要先过滤再交给 Claude 读取的搜索
* 可以同时运行的几个独立命令

### Code Mode 的限制

在开启 Code Mode 之前，确认你能接受这些限制：

* **恢复会话**：只有在 Code Mode 开启时才能恢复 Code Mode 会话。Code Mode 会话使用 Claude 订阅或 Console 账户运行过之后，不能在 Amazon Bedrock 等云提供商上恢复
* **自动模式（auto mode）**：自动模式的分类器[审查代码，而不是逐个工具调用](#permission-checks)
* **长时间运行的代码**：除非[代码可以在后台运行](#long-running-code)，否则你需要等它结束，且它会在十分钟后停止
* **连接器**：不能使用[文件传输](https://code.claude.com/docs/en/mcp.md#send-files-to-a-connector)发送文件
* **钩子（hooks）**：默认情况下，`PreToolUse` 钩子未完成时会得到一个[被拒绝的工具调用](#tool-call-refused-by-a-hook)，钩子以其他方式失败时会得到一个[仍可能运行的调用](#tool-call-ran-after-a-hook-failed)
* **不可用的功能**：不能使用[Remote Control](https://code.claude.com/docs/en/remote-control.md)、[Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 或[computer use](https://code.claude.com/docs/en/computer-use.md)
* **移动会话**：不能把会话移到 Desktop app 或变成[后台会话](https://code.claude.com/docs/en/agent-view.md)，`/fork` 也不能启动后台副本

## 要求

* **版本**：Claude Code v2.1.323 或更高版本，位于任一[发布渠道](https://code.claude.com/docs/en/setup.md#configure-release-channel)。较旧的版本启动时不带 Code Mode，无论是否显示原因 `it isn't open to your account yet`
* **账户或提供商**：Claude 订阅、Console 账户，或[云提供商](https://code.claude.com/docs/en/feature-availability.md#availability-by-model-provider)，例如 Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry。使用云提供商时，需要 v2.1.331 或更高版本。不能通过[网关（gateway）](https://code.claude.com/docs/en/gateways.md)或 Claude for Government 使用 Code Mode。如果你通过 [Enterprise Admin Console 登录](https://code.claude.com/docs/en/authentication.md#log-in-to-claude-code)访问云提供商，则需要 Agent Platform，或使用不带 [Mantle endpoint](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) 的 Amazon Bedrock
* **组织**：你的组织未使用 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)或[零数据保留（zero data retention）](https://code.claude.com/docs/en/zero-data-retention.md)
* **模型**：Claude Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 5.2。如果你按部署名称或应用推理配置文件选择模型，向管理该名称的人确认它是否指向这些模型之一
* **界面**：终端中的交互式 `claude` 会话。Code Mode 不适用于 VS Code 面板、Desktop app 或云会话
* **agent 团队（agent teams）**：要在开启 [agent 团队](https://code.claude.com/docs/en/agent-teams.md)时使用 Code Mode，需要 v2.1.326 或更高版本。队友在默认的[进程内显示模式](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)下以 Code Mode 运行；在分屏窗格中启动时不带 Code Mode
* **mod（模组）**：要在使用挂钩工具调用的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 时使用 Code Mode，需要 v2.1.327 或更高版本。如果你在 `stable` 渠道且更新还没有到达该版本，[切换到 `latest`](https://code.claude.com/docs/en/setup#configure-release-channel)
* **遥测设置**：要在关闭[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)或开启 [OpenTelemetry](https://code.claude.com/docs/en/monitoring-usage.md) 事件和指标时使用 Code Mode，需要 v2.1.329 或更高版本。开启[追踪（tracing）](https://code.claude.com/docs/en/monitoring-usage.md#traces-beta)时，需要 v2.1.333 或更高版本
* **安装**：Claude Code 的[原生构建](https://code.claude.com/docs/en/setup.md)
* **Windows**：已安装 [Git for Windows](https://git-scm.com/downloads/win)

某些设置开启时你也无法启动 Code Mode，例如直连 Anthropic 时使用 API key helper。各项设置对应的修复方法见 [Code Mode 无法启动](#code-mode-doesnt-start)。

## 试用 Code Mode

开启 Code Mode，给 Claude 一个任务，然后查看 Claude 编写的代码。

**1. 检查你的版本**

运行 `claude --version`。如果版本低于[你的环境所需](#requirements)的版本，运行 `claude update`。如果你在 `stable` 渠道且更新还没有到达该版本，等 `stable` 跟上或[切换到 `latest`](https://code.claude.com/docs/en/setup#configure-release-channel)。

**2. 在开启 Code Mode 的情况下启动 Claude Code**

将 [`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE`](https://code.claude.com/docs/en/env-vars#variables) 环境变量设为 `1`。要试用 Code Mode，在你的 shell 中设置它。要为每个新会话开启 Code Mode，在你的用户设置中设置它。

> [tab] macOS、Linux、WSL
>
> ```bash
> CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
> ```

> [tab] Windows PowerShell
>
> ```powershell
> $env:CLAUDE_CODE_EXPERIMENTAL_CODE_MODE = "1"
> claude
> ```

> [tab] settings.json
>
> 将以下 `env` 块保存在 `~/.claude/settings.json` 中，然后启动 `claude`：
>
> ```json
> {
>   "env": {
>     "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1"
>   }
> }
> ```
>
> Claude Code [会忽略项目设置文件中的该变量](https://code.claude.com/docs/en/settings-reference.md#variables-claude-code-ignores-in-env)，因此你克隆的仓库无法替你开启 Code Mode。

**3. 确认你要使用 Code Mode**

在你的第一个 Code Mode 会话之前，Claude Code 会要求你确认。选择 **Yes, turn on Code Mode**。

会话顶部附近的这一行表示 Code Mode 已开启：

```text
Code Mode (experimental) is on · this session can be resumed only with Code Mode on
```

如果你看到的是这一行，说明本会话中 Code Mode 未开启：

```text
Code Mode (experimental) will be on after you quit and start Claude Code again the same way. This session uses the ordinary tools.
```

要开启 Code Mode，退出 Claude Code，并按上一步中的方式重新启动。然后查找 `is on` 这一行。

如果你看到的是其他行或什么都没有，见 [Code Mode 无法启动](#code-mode-doesnt-start)。

**4. 给 Claude 一个包含大量工具调用的任务**

在一个你熟悉的项目中，发送类似这样的提示词：

```text
Read every Markdown file in this project and list the links that point to local files that don't exist.
```

**5. 查看 Claude 编写的代码**

按 `Ctrl+O` 并展开 **Code** 行，查看工具调用背后的 JavaScript。再按一次 `Ctrl+O` 返回对话。

> [!WARNING]
>
> 之后要恢复 Code Mode 会话，在运行 `claude --continue` 或 `claude --resume` 时保持 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` 设为 `1`。Code Mode 关闭时，Claude Code 拒绝恢复该会话。未使用 Code Mode 启动的会话，即使设置了该变量，也会在不带 Code Mode 的情况下恢复。

### 在子代理（subagent）中使用 Code Mode

如果你的[子代理](https://code.claude.com/docs/en/sub-agents.md)有一个 `tools` 列表，把 [`REPL`](https://code.claude.com/docs/en/tools-reference) 加入该列表，子代理就会使用 Code Mode：

```yaml
tools: Read, Bash, REPL
```

### 关闭 Code Mode

从你的 shell、`~/.claude/settings.json` 以及任何 `--settings` 文件中移除 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE`，然后启动新会话。你也可以保留该变量，并在其中任一位置把它的值改为 `0`。只要有一个位置为 `0`，即使你在另一个位置设为 `1`，Code Mode 也保持关闭。

### 为你的组织屏蔽 Code Mode

把值为 `0` 的 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` 加入你的[托管设置（managed settings）](https://code.claude.com/docs/en/managed-settings.md)，这样组织中的任何人都无法使用 Code Mode：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "0"
  }
}
```

> [!WARNING]
>
> 如果你已经通过 MDM 或托管设置文件部署了策略，把该变量加入它的 `env` 块，也加入任何已经下发策略的[服务器托管设置（server-managed settings）](https://code.claude.com/docs/en/server-managed-settings.md)。如果你把该变量放进一个新的[更高优先级来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)（例如服务器托管设置），Claude Code 会[默认](https://code.claude.com/docs/en/managed-settings.md#compose-every-managed-source)忽略你现有策略的权限规则及其大部分其他设置。
>
> 如果你的 MDM 策略或文件设置了[策略辅助程序（policy helper）](https://code.claude.com/docs/en/managed-settings.md#compute-the-policy-with-a-helper-program)，还要把该变量加入该辅助程序已经输出的每个 [`managedSettings` 对象](https://code.claude.com/docs/en/settings-reference#write-the-helper-output)的 `env` 块。

如果你的用户可以通过云提供商连接，请通过 [MDM 或托管设置文件](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)部署该变量。在 shell 或用户设置中设置了 `CLAUDE_CODE_USE_BEDROCK` 等提供商变量的用户，即使没有收到[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability)，也能启动 Code Mode。

处于 Code Mode 会话中的用户会留在其中，直到他们退出或重启 Claude Code。之后，你的用户在未开启 Code Mode 的情况下启动，并且在 `0` 生效期间无法恢复他们的 Code Mode 会话。你不能从托管设置为你的用户开启 Code Mode。

### 用 OpenTelemetry 监控 Code Mode

如果你收集 [OpenTelemetry 事件](https://code.claude.com/docs/en/monitoring-usage.md#events)，你的后端会收到 Claude 编写代码中工具调用的 `tool_decision` 和 `tool_result` 事件，使用各工具通常的名称（例如 `Bash`）。请针对这些调用更新你的查询和设置：

* **找出代码发起的调用**：筛选以 `repl_` 或 `toolu_cc_` 开头的 `tool_use_id` 值。运行代码的 `REPL` 工具有自己的事件，不带这两种前缀
* **读取分类器裁决**：在自动模式下，被分类器[对代码的审查](#permission-checks)覆盖的调用没有 `classifier_verdict`。请到带有该调用 `request_id` 的 `REPL` 工具的 `tool_decision` 事件中查找裁决。如果你找到多于一个，这些事件不会显示是哪个代码片段发起的调用
* **让机密不进入你的后端**：代码可以读取一个值（例如文件中的令牌），并将其传递给另一个调用。如果你的后端不应接收这些值，请不要设置 `OTEL_LOG_TOOL_DETAILS`

#### 追踪来自代码的调用

在 v2.1.333 或更高版本中，请在运行该代码的 `REPL` 调用的 `claude_code.tool.execution` span 下查找来自代码的调用。这些调用与 Claude 直接发起的调用具有相同的 [span 类型](https://code.claude.com/docs/en/monitoring-usage.md#span-hierarchy)。在你的用户开启 Code Mode 之前，请决定你导出什么、审计什么：

* **让工具输出不进入你的后端**：代码可以读取的内容远多于它展示给 Claude 的内容。如果你的后端不应接收来自代码的调用所返回的内容，请不要设置 `OTEL_LOG_TOOL_CONTENT`。在这种情况下，也不要设置 `OTEL_LOG_TOOL_DETAILS`、`OTEL_LOG_RAW_API_BODIES`、`OTEL_LOG_ASSISTANT_RESPONSES` 和 `OTEL_LOG_USER_PROMPTS`，因为每一项都可能发送该输出的一部分
* **从事件中审计**：代码发起大量调用后，如果 Claude Code 立即退出或你的收集器落后，你可能会丢失 span。也导出[事件](https://code.claude.com/docs/en/monitoring-usage.md#events)并从中审计。为了避免事件也丢失，请运行响应快且接受大请求的收集器

## 权限与长时间运行的代码

你的权限模式决定如何检查 Claude 编写的代码，以及代码运行时你是否可以与 Claude 对话。

### 权限检查

在自动模式和 `bypassPermissions` 模式下，代码可以从头到尾运行而不弹出权限提示。某些调用仍会提示你，例如[任何模式都不会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)。

要控制代码中的工具调用，请在工具通常的名称下（例如 `Bash` 或 [MCP 工具的名称](https://code.claude.com/docs/en/permissions.md#mcp)）编写 `deny` 和 `ask` [权限规则](https://code.claude.com/docs/en/permissions.md)以及 [`PreToolUse` 钩子](https://code.claude.com/docs/en/hooks#pretooluse)。除了规则和钩子，自动模式下还有分类器审查代码，而在会询问你的模式中由你回答提示：

* **[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)**：分类器在每段代码运行前审查它，而不是审查每个工具调用。它看不到运行时计算出的值，例如取自搜索输出的路径，因此对于必须控制的调用，保留规则或钩子。你仍可能[被提示某些调用](#permission-prompt-with-a-countdown)，例如你本人经过反复的分类器阻止后批准的代码中的调用
* **其他[权限模式](https://code.claude.com/docs/en/permission-modes.md)**：在该模式下会提示你的每个工具调用都会提示你

如果你有允许或阻止 shell 命令的 `PreToolUse` 钩子，让它像 [Bash 规则那样](https://code.claude.com/docs/en/permissions.md#compound-commands)检查命令的每个部分。在 Code Mode 中，名为 `app` 的文件夹里的 `git push` 可能以 `cd 'app' && git push` 的形式到达你的钩子。

要检查代码本身，编写一个匹配 `REPL`（运行代码的工具）的 `PreToolUse` 钩子，并从 `tool_input.code` 读取 JavaScript。要检查代码返回什么，见[用钩子检查代码输出](#check-code-output-with-a-hook)。

> [!WARNING]
>
> Bash 规则匹配命令文本，因此 Claude 可以[用规则匹配不到的形式](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)运行被拒绝的命令，无论是否使用 Code Mode。不依赖命令文本的限制见[沙箱](https://code.claude.com/docs/en/sandboxing.md)。

#### 检查来自代码的文件搜索

如果你用 `Bash` 规则或钩子检查文件搜索，也要覆盖 [`Grep` 和 `Glob` 工具](https://code.claude.com/docs/en/tools-reference#glob-tool-behavior)，因为默认情况下代码可以不经运行 `Bash` 命令就用它们搜索。添加与用于 `Bash` 同类的检查：

* **钩子**：使用匹配器 `Grep|Glob`，并读取[这些工具的输入](https://code.claude.com/docs/en/hooks.md#pretooluse-input)，例如 `pattern` 和可选的 `path`
* **针对整个工具的规则**：把 `Grep` 和 `Glob` 加入你的 `ask` 规则以要求批准，或加入你的 `deny` 规则以移除这两个工具
* **针对路径的规则**：代替 [`Grep` 或 `Glob` 路径规则](https://code.claude.com/docs/en/permissions#path-rules-that-never-match)，编写一条 `Read` 拒绝规则，例如 `Read(./secrets/**)`，并查看 [`Read` 规则覆盖什么](https://code.claude.com/docs/en/permissions#what-read-and-edit-rules-cover)

#### 要求批准某个命令

要在自动或 `bypassPermissions` 模式下对特定命令看到提示，为它添加一条 `ask` 规则。你会被提示该规则[匹配的命令形式](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)。要对以 `git push` 开头的命令收到提示，把这条规则保存在 `~/.claude/settings.json`：

```json
{
  "permissions": {
    "ask": ["Bash(git push *)"]
  }
}
```

要测试该规则，在一个没有远程仓库的仓库中以自动模式启动新会话，并让 Claude 运行 `git push origin main`。你会看到针对该命令的提示。

#### 先批准每段代码

要在代码开始前阅读并批准代码，为运行代码的工具 `REPL` 添加一条 `ask` 规则。把这条规则保存在 `~/.claude/settings.json`：

```json
{
  "permissions": {
    "ask": ["REPL"]
  }
}
```

要测试该规则，启动新会话并给 Claude 一个任务。你会看到不包含代码的提示。要在回答前阅读代码，按 `Ctrl+O`，展开 **Code** 行，再按 `Ctrl+O` 返回。在主对话中，该视图看不到[子代理](https://code.claude.com/docs/en/sub-agents.md)的代码。

如果你在自动模式下批准，即使分类器本来会阻止该代码，它也会启动，并且它的项目编辑和只读命令无需提示即可运行。如果 Claude 报告该代码无法启动子代理，请移除该规则。

#### 在代码运行时回答权限提示

要在某个工具调用的提示处停止代码，回答 **No** 且不写评论。以下结果适用于未标记为来自子代理的提示：

* **No 或 `Esc`**：代码停止，已经完成的调用所做的更改保留在原处
* **No 并附带[评论](https://code.claude.com/docs/en/permissions.md#add-a-comment-when-you-answer-a-permission-prompt)**：该调用被拒绝，代码可以继续其他调用

### 用沙箱限制 shell 命令

你的[沙箱](https://code.claude.com/docs/en/sandboxing.md)设置适用于代码运行的 shell 命令。JavaScript 本身及其文件、Web 和 MCP 工具调用在[沙箱之外](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox)运行。要同时隔离 JavaScript 和这些调用，请在[容器或虚拟机](https://code.claude.com/docs/en/sandbox-environments.md)中运行 Claude Code。

要在代码请求非沙箱运行时仍把命令留在沙箱中，请开启[严格沙箱模式](https://code.claude.com/docs/en/sandbox-setup.md#turn-off-the-retry-with-strict-sandbox-mode)。在自动模式下，分类器审查发起请求的代码，命令没有单独的审查。

### 长时间运行的代码

当代码运行长时间的构建或测试时，Claude 要么等待它，要么让它在后台继续：

* **等待**：Claude 在代码完成后回答，代码在十分钟后停止。在 Manual 和 `acceptEdits` [模式](https://code.claude.com/docs/en/permission-modes.md#available-modes)下，你花在工具权限提示上的时间不计入这十分钟。在 v2.1.328 之前，那段时间是计入的。
* **后台**：你可以继续和 Claude 对话，代码最多可运行两小时

对于后台代码，请以自动或 `bypassPermissions` 模式启动会话。如果 Claude 仍然等待，请检查当前模式以及会话是如何启动的：

* **你的版本早于 v2.1.328，且从 `claude --resume` 列表中选择会话**：退出，[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)，然后在 Code Mode 开启的情况下运行相同的 `claude --resume` 命令。要留在当前版本，把 `--resume` 换成 `--continue`。如果更新后 Claude 仍然等待，请以自动模式启动新会话
* **你向 `--tools` 传了工具名称**：在 Code Mode 开启且不带该标志的情况下，以自动模式启动新会话
* **会话最初以自动或 `bypassPermissions` 模式启动**：按 `Shift+Tab` 直到回到该模式。如果不起作用，退出，然后在 Code Mode 开启时运行 `claude --continue --permission-mode auto`
* **会话最初以另一种模式启动**：如果[自动模式对你可用](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)，退出，然后在 Code Mode 开启时运行 `claude --permission-mode auto` 以启动新会话。在 v2.1.331 或更高版本中，如果你改为恢复旧会话，Claude 可以继续等待

### 停止进行中的代码

要在 Claude 响应或等待代码时停止代码，按 `Esc`。要在 Claude 完成响应后停止后台代码，在会话中运行 [`/tasks`](https://code.claude.com/docs/en/commands)，选择正在运行的任务，然后按 `x`。

停止代码后，查看 `/tasks` 中由该代码启动且仍在运行的[子代理](https://code.claude.com/docs/en/sub-agents.md)、[shell 命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands)和 [MCP 调用](https://code.claude.com/docs/en/mcp.md#automatic-backgrounding-of-long-tool-calls)。要停止其中一个，选择它并按 `x`。

### 用钩子检查代码输出

要检查或脱敏代码返回的内容，编写一个匹配 `REPL`（运行代码的工具）的 [`PostToolUse` 钩子](https://code.claude.com/docs/en/hooks#posttooluse)。当[后台代码](#long-running-code)完成以及代码抛出错误时，同一个钩子也会运行。

#### 在钩子中读取代码输出

在你的 `PostToolUse` 钩子中，从 `tool_response` 读取输出，它包含如下字段：

```json
{
  "code": "(await $`cat notes.txt`.text())",
  "result": "deploy token: abc123",
  "stdout": "",
  "stderr": "",
  "toolsUsed": ["Bash"]
}
```

#### 脱敏代码输出

要隐藏部分输出，返回 `tool_response` 的修改副本作为 [`updatedToolOutput`](https://code.claude.com/docs/en/hooks#posttooluse-decision-control)，并这样构建副本：

* **更改文本**：脱敏 `result`、`stdout`、`stderr` 和 `error`。处理缺失或为 `null` 的 `result`，并预期 `error` 只在代码失败或被停止时出现
* **保持结构**：把 `code`、`stdout` 和 `stderr` 字段作为字符串返回，把 `error` 字段作为字符串返回或省略它。如果你破坏这个结构，Claude 可能得到未脱敏的输出
* **移除图片、PDF 和页面错误**：要隐藏 `images`、`documents` 或 `imagePagesFailed`，把该字段设为 `[]`，并在每次钩子运行时返回该副本。`imagePagesFailed` 字段列出每个无法显示的 PDF 页面的文件路径和错误
* **移除长输出的路径**：在 v2.1.331 或更高版本中，从副本中省略 `uncutOutputNote`。该字段给 Claude 提供未截断文本的路径

要隐藏 `notes.txt` 结果中的部署令牌，打印以下 JSON：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "updatedToolOutput": {
      "code": "(await $`cat notes.txt`.text())",
      "result": "deploy token: REDACTED",
      "stdout": "",
      "stderr": "",
      "toolsUsed": ["Bash"]
    }
  }
}
```

要测试该钩子，创建一个包含钩子会脱敏的值的文件。然后启动 Code Mode 会话，让 Claude 读取并引用该文件。输入路径时不要加 `@`，并检查 Claude 的回复是否显示你的替换文本。

> [!WARNING]
>
> 不要依赖这个钩子来隐藏被拒绝工具调用的输入中的值，例如 Bash 命令。`refusedCalls` 字段可能重复该输入，而 Claude 会原样读取它。

#### 当钩子阻止或出错时脱敏

即使你的钩子阻止或出错，也返回 `tool_response` 的修改副本作为 `updatedToolOutput`：

* **你的钩子阻止**：在与 [`"decision": "block"`](https://code.claude.com/docs/en/hooks#posttooluse-decision-control) 相同的 JSON 中打印[脱敏副本](#redact-code-output)。没有这个副本，Claude 仍会读取原始输出
* **你的钩子出错**：捕获该错误，并在你脱敏的字段中打印带占位文本的副本。如果钩子崩溃、超时或打印无效 JSON，Claude 会得到原始输出

#### 把检查从 `UserPromptSubmit` 钩子移过来

如果你在 [`UserPromptSubmit` 钩子](https://code.claude.com/docs/en/hooks#userpromptsubmit)中检查代码输出，把该检查移到你的 `PostToolUse` 钩子。在 v2.1.328 或更高版本中，即使管理员在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置了 `UserPromptSubmit` 钩子，它们也不会接收代码输出。

## 故障排查

### Code Mode 无法启动

会话顶部附近的 `Code Mode (experimental) isn't available` 表示 Claude Code 启动时未开启 Code Mode。原因紧跟在同一行，`/status` 也会显示它。在下表中查找原因，做出更改，然后启动新会话。对于未列出的原因，请检查[要求](#requirements)。

| 原因包含 | 处理方式 |
| :- | :- |
| `it isn't open to your account in this version` 或 `it isn't open to your account yet` | 如果你的版本早于 v2.1.323，请[更新](#try-code-mode)。否则检查网络连接并重新启动。如果原因仍然存在，请改天再试 |
| `Anthropic has turned it off for now` | [更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)，或稍后重新启动 |
| `it only works directly with the Anthropic API` 或 `it only works with the Anthropic API` | 如果你使用不带网关的云提供商，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 到 v2.1.331 或更高版本。如果你使用网关，请按下一行处理 |
| `it isn't offered yet through a gateway or proxy` | 如果你的管理员设置了[网关](https://code.claude.com/docs/en/gateways.md)，你确实需要它，或者你使用 Claude for Government，[关闭 Code Mode](#turn-off-code-mode) 即可不再看到该行。否则移除[网关设置](https://code.claude.com/docs/en/llm-gateway-connect.md)和密钥，改为直接连接。你可以保留 `HTTPS_PROXY`。如果你登录的是 Claude apps 网关，还要[从用户设置中移除其条目](https://code.claude.com/docs/en/claude-apps-gateway#set-the-gateway-url-in-user-settings)并运行 `/logout`，这也会移除保存的 MCP 服务器登录信息和插件机密 |
| `it isn't offered yet through a gateway or proxy`，且使用 [Enterprise Admin Console 登录](https://code.claude.com/docs/en/authentication.md#log-in-to-claude-code) | 运行 `/status`。如果 `API provider` 显示[要求](#requirements)排除的提供商，例如 `Microsoft Foundry` 或 `Amazon Bedrock (Mantle)`，[关闭 Code Mode](#turn-off-code-mode)即可不再看到该行。否则按上一行处理 |
| `it doesn't work with an API key helper` | 移除 `apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN` 以及 `ANTHROPIC_CUSTOM_HEADERS` 中的任何 `Authorization` 或 `X-Api-Key` 请求头。然后登录或设置 `ANTHROPIC_API_KEY` |
| `it only works with Opus 5.5, Sonnet 5.5 and later models` | 传入你的账户可以使用的[受支持模型](#requirements)的完整名称，例如 `--model claude-opus-5-5`，或在 Microsoft Foundry 上传入你对某个部署的名称。避免使用 `sonnet` 这类别名，它们在[某些提供商上会选择较旧的模型](https://code.claude.com/docs/en/model-config.md#model-aliases) |
| `it doesn't work in background jobs` | 在前台启动，不要带 `--remote-control`。如果原因出现在队友的分屏窗格中，请使用[进程内显示模式](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)让队友以 Code Mode 运行 |
| `it needs settings that Claude Code downloads from Anthropic` | [更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 以满足[遥测设置要求](#requirements)。要留在当前版本，取消设置[关闭功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的变量，例如 `DISABLE_TELEMETRY` |
| `OpenTelemetry tracing is on` | 要保留[追踪（traces）](https://code.claude.com/docs/en/monitoring-usage.md#traces-beta)，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 以满足[遥测设置要求](#requirements)。要留在当前版本，如果你可以在没有追踪的情况下工作，取消设置 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`、`ENABLE_ENHANCED_TELEMETRY_BETA` 和 `ENABLE_BETA_TRACING_DETAILED` |
| `OpenTelemetry is on` | 要保留事件和指标，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 并满足[遥测设置要求](#requirements)。要留在当前版本，如果你可以在没有 [OpenTelemetry 导出](https://code.claude.com/docs/en/monitoring-usage.md)的情况下工作，取消设置 `CLAUDE_CODE_ENABLE_TELEMETRY` 和 `ENABLE_BETA_TRACING_DETAILED` |
| `it doesn't yet work with the plugin` | [更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 以满足 [mod 要求](#requirements)。要留在当前版本，运行 `/plugin` 并禁用原因中提到的每个插件。如果你的组织开启了一个，请让管理员关闭它 |
| `it doesn't yet work with an installed mod` | [更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 以满足 [mod 要求](#requirements)。要留在当前版本，运行 `/plugin` 并禁用你安装的每个 mod |
| `it can't be used together with agent teams yet` | 要保留 agent 团队，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 到 v2.1.326 或更高版本。要留在当前版本，取消设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` |
| `this launch's tool options` | 启动时不要带 `--restricted`，把 `REPL` 加入 `--tools`，并从 `--disallowedTools` 和你的 `deny` 规则中移除 `REPL` |
| `couldn't read your organization's settings or policy` | 重新启动。如果你的 Enterprise Admin Console 登录已结束，运行 `claude auth login` 并选择你的组织。如果原因仍然存在且你的网络阻止了 `api.anthropic.com`，请让管理员允许该主机。如果你使用云提供商而不是该登录方式，也可以改为取消设置 `ANTHROPIC_API_KEY` 并运行 `claude auth logout`，这也会移除保存的 MCP 服务器登录信息和插件机密 |
| `couldn't save your answer` | 让 `~/.claude.json` 可写 |
| `your organization's settings don't allow it` | 向管理员询问[托管设置](#block-code-mode-for-your-organization) |

如果你看不到关于 Code Mode 的任何行，运行 `claude --version`。如果你的版本早于 v2.1.323，请更新。然后检查 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` 在你的 shell 或用户设置中是否为 `1`，并从这些位置以及任何 `--settings` 文件中移除任何 `0`。

### 带倒计时的权限提示

在自动模式下，如果你在[反复的分类器阻止](https://code.claude.com/docs/en/permission-modes.md#when-auto-mode-falls-back)后自己批准了代码，你可能会被询问该代码以及仍在运行的较早代码中的工具调用。当你因为 [`ask` 规则](#approve-each-piece-of-code-first)或 `REPL` 上的 `PreToolUse` 钩子而批准代码时，在自动模式下也可能被询问这些调用。

没有连接 IDE 时，提示可能显示倒计时：

```text
Claude Code will automatically block this request in 1:59, to avoid holding up an unattended session
```

在倒计时结束前回答。否则该调用会被拒绝，之后本应显示倒计时的调用会被直接拒绝而不弹出提示。要再次看到提示，给 Claude 发送一条消息。

在 v2.1.327 之前，即使分类器允许新代码，Claude 开始新代码后你也可能被询问正在运行的代码中的剩余调用。要减少这类提示，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 到 v2.1.327 或更高版本。

### 工具调用被钩子拒绝

如果 Claude 报告某个调用被拒绝，向它询问错误文本。以下错误表示你的 [`PreToolUse` 钩子](https://code.claude.com/docs/en/hooks#pretooluse)没有给出决定：

* **`the hook did not finish`**：你的钩子超时，或你的 agent 钩子结束时没有给出决定。提高钩子的 [`timeout`](https://code.claude.com/docs/en/hooks#common-fields)，或在 `command` 或 `http` 钩子上设置 [`"onFailure": "continue"`](#tool-call-ran-after-a-hook-failed)。如果 agent 钩子仍然给出此错误，把检查移到 `command` 钩子。Claude 运行代码后，你也可能在代码之外的调用上看到此错误
* **`the hook failed`**：你的钩子在来自代码的调用上失败，例如因为无法启动。在[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)中查找失败原因并修复。你在 v2.1.329 之前的版本上会看到此错误。在较新的版本上，如果你在会话期间关闭了[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，也可能看到它

### 钩子失败后工具调用仍运行了

要在来自代码的调用的 `PreToolUse` 钩子失败时停止该调用，请使用 `command` 或 `http` 钩子并设置 [`"onFailure": "block"`](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)。如果多个设置文件都有该钩子，请在每个文件中给它相同的 `onFailure` 值。

在 v2.1.329 或更高版本中，使用 `command` 和 `http` 钩子时调用会有以下结果：

| `onFailure` | 钩子超时 | 钩子以其他方式失败（例如脚本缺失） |
| :- | :- | :- |
| 未设置 | 被拒绝 | 进入权限检查，[有极少数例外](#tool-call-refused-by-a-hook) |
| `"block"` | 被拒绝 | 被拒绝 |
| `"continue"` | 进入权限检查 | 进入权限检查 |

### 代码输出被钩子扣留

如果你预期代码有输出，却在 Claude 的回复中看到 `UserPromptSubmit operation blocked by hook`，说明你的 [`UserPromptSubmit`](https://code.claude.com/docs/en/hooks#userpromptsubmit) 钩子把输出当作提示词收到了并阻止了它。如果 Claude 只报告钩子的原因，请它引用它收到的消息。

在 v2.1.328 或更高版本中，`UserPromptSubmit` 钩子不会收到代码输出。要在较早版本上让输出通过，请更新 Claude Code 或更改钩子：

* **更新**：如果你依赖该钩子检查代码输出，先[把检查移到 `PostToolUse` 钩子](#check-code-output-with-a-hook)。然后[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 到 v2.1.328 或更高版本
* **留在当前版本**：更改钩子，使其在其输入中的 `source` 为 `poll_event` 时不阻止

## 相关资源

* [权限模式](https://code.claude.com/docs/en/permission-modes.md)：比较自动模式与会提示你的模式
* [钩子参考](https://code.claude.com/docs/en/hooks.md)：编写 `PreToolUse` 和 `PostToolUse` 钩子
* [托管设置](https://code.claude.com/docs/en/managed-settings.md)：在整个组织内应用一份配置
