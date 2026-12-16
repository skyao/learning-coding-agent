---
title: "文档：以编程方式运行 Claude Code（无头模式）"
linkTitle: "无头模式与编程调用"
date: 2026-12-16
originalTitle: "Run Claude Code programmatically"
sourceUrl: "https://code.claude.com/docs/en/headless"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 可通过 Agent SDK 在 CLI（claude -p）、Python 或 TypeScript 中编程调用，复用与交互会话相同的工具、Agent 循环和上下文管理，并支持退出码和 text、json、stream-json 输出格式。--bare 模式跳过对 hooks、skills、自定义命令、子代理、MCP 服务器、自动记忆和 CLAUDE.md 的自动发现以加快启动，从 v2.1.286 起在无头会话中限制 MCP 连接、系统提醒和后台任务；官方推荐脚本和 SDK 调用使用该模式，未来它将成为 -p 的默认模式。claude -p 运行结束后最多等待后台工作 10 分钟（可用 CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS 调整），管道 stdin 上限为 10MB，收到 SIGTERM 时以退出码 143 结束，并可用 --permission-prompts none（需 v2.1.259 或之后）在无人值守时拒绝所有需要审批的操作。文档还给出 --allowedTools、--json-schema、--append-system-prompt、--continue/--resume 等示例，并说明 -p 模式下技能、命令和会话管理的行为。

**保留理由**：系统汇总了 claude -p 的 bare 模式边界、后台任务退出等待、SIGTERM 处理、结构化输出与权限控制等机制和版本门槛，是脚本与 CI 集成的官方参考。

---

> 使用 Agent SDK 通过 CLI、Python 或 TypeScript 以编程方式运行 Claude Code。

[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 为你提供驱动 Claude Code 的相同工具、智能体循环（agent loop）和上下文管理。它既可作为供脚本和 CI/CD 使用的 CLI，也可作为 [Python](https://code.claude.com/docs/en/agent-sdk/python.md) 和 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md) 软件包，以实现完全的编程控制。

要在非交互模式下运行 Claude Code，请传入 `-p` 及你的提示词，并附上所需的 [CLI 选项](https://code.claude.com/docs/en/cli-reference.md)：

```bash
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"
```

本页介绍通过 CLI（`claude -p`）使用 Agent SDK。关于带有结构化输出、工具审批回调（tool approval callbacks）和原生消息对象的 Python 与 TypeScript SDK 软件包，请参阅 [Agent SDK 完整文档](https://code.claude.com/docs/en/agent-sdk/overview.md)。

## 基本用法

在任何 `claude` 命令后添加 `-p`（或 `--print`）标志即可非交互式运行。并非每个 [CLI 选项](https://code.claude.com/docs/en/cli-reference.md) 都能与 `-p` 组合使用。Claude Code 会拒绝 `--bg`，也会拒绝带任务描述的 `--cloud`，并给出指明冲突的错误；而带会话 ID 的 `--cloud` 与 `-p` 一起使用时，则会[把一条消息排队到该云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#send-follow-ups-from-the-cli)并退出。经常与 `-p` 组合使用的选项包括：

* `--continue`：用于[继续对话](#continue-conversations)
* `--allowedTools`：用于[自动批准工具](#auto-approve-tools)
* `--output-format`：用于[结构化输出](#get-structured-output)

此示例向 Claude 询问关于你的代码库的问题并打印响应：

```bash
claude -p "What does the auth module do?"
```

Claude Code 成功时以退出码 0 退出，运行失败时以非零退出码退出，因此你的脚本可以根据退出状态分支处理。如果传入无效标志，Claude Code 会在运行开始前将错误报告到 stderr。如果在运行过程中发生失败，例如缺少身份验证，Claude Code 会把失败作为结果打印到 stdout。

### 使用裸模式（bare mode）加快启动

添加 `--bare` 可以跳过对钩子（hooks）、技能（skills）、自定义命令、[子智能体](https://code.claude.com/docs/en/sub-agents.md)、MCP 服务器、自动记忆和 CLAUDE.md 的自动发现，从而缩短启动时间。不加该标志时，`claude -p` 会像交互式会话一样发现并加载它们，包括工作目录或 `~/.claude` 中配置的任何内容。

在裸模式下，Claude Code 仍会读取设置文件及其[权限规则](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)，但 `~/.claude/settings.json` 中的钩子或项目 `.mcp.json` 中的 MCP 服务器不会运行。用 `--add-dir` 指定的目录是特殊情况：裸模式会从其中的 `.claude/skills/` 文件夹加载技能，但仍跳过其 `.claude/commands/` 和 `.claude/agents/` 文件夹。[附加目录中的技能](https://code.claude.com/docs/en/skills.md#skills-from-additional-directories)介绍了哪些内容会加载、哪些不会。

> [!WARNING]
>
> 如果省略 `--bare`，`claude -p` 会运行项目 `.claude/settings.json` 中的钩子并连接其 `.mcp.json` 中的 MCP 服务器，即使是在你从未信任过的文件夹中也是如此。你看不到工作区信任对话框，也没有针对单个服务器的批准提示。要限制某个仓库在 `-p` 会话中能运行什么，请参阅[在你信任文件夹之前会运行什么](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)。

此示例在裸模式下运行一次性的摘要任务，并预先批准 Read 工具，使调用无需权限提示即可完成。运行前请设置 `ANTHROPIC_API_KEY`，因为裸模式不使用你的订阅登录：

```bash
claude --bare -p "Summarize README.md" --allowedTools "Read"
```

要在裸模式下使用 Anthropic API，请在环境中设置 `ANTHROPIC_API_KEY`，密钥在 [Claude Console](https://platform.claude.com) 中创建，或者在 `--settings` JSON 中提供 `apiKeyHelper`。在此模式下，Claude Code 不使用你的 claude.ai 登录、Console 登录或 [`CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 变量。Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 照常读取它们自己的提供商凭据。

在裸模式下，Claude 可以使用 Bash、文件读取和文件编辑工具。用标志传入你需要的上下文：

| 要加载 | 使用 |
| - | - |
| 系统提示词补充内容 | `--append-system-prompt`、`--append-system-prompt-file` |
| 设置 | `--settings <file-or-json>` |
| MCP 服务器 | `--mcp-config <file-or-json>` |
| [自定义智能体](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope) | `--agents <file-or-json>` |
| 插件 | `--plugin-dir <path>`、`--plugin-url <url>` |

即使在 `--settings` 中传入钩子，或在你用标志加载的插件的 [`hooks/hooks.json`](https://code.claude.com/docs/en/plugins/components#hooks) 或 [`hooks` 清单键](https://code.claude.com/docs/en/plugins/manifest-reference#hooks) 中传入钩子，钩子在裸模式下仍不会运行。[Agent SDK 钩子回调](https://code.claude.com/docs/en/agent-sdk/hooks.md)也不会运行。需要这些钩子的运行不要使用裸模式。

裸模式还会限制会话运行期间发生的事情：

* **MCP 服务器**：只有命令行上提供的服务器才会连接，例如通过 `--mcp-config`。在交互式会话中，Claude Code 还会跳过自动 IDE 连接，除非你传入 `--ide`。
* **系统提醒**：Claude 收到你的提示词和工具结果，但不带 Claude Code 通常会一并附加的[系统提醒](https://code.claude.com/docs/en/glossary.md#system-reminder)。例如，Claude 不会被告知它先前编辑过的文件在磁盘上发生了变化，也不会收到可用技能列表，包括来自 `--add-dir` 文件夹的技能。
* **后台任务**：Claude 不能运行后台命令或后台子智能体，并且 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 会关闭的其他功能也会关闭。达到[超时](https://code.claude.com/docs/en/tools-reference.md#timeout-and-output-limits)的命令会停止，而不是[转到后台](https://code.claude.com/docs/en/tools-reference.md#background-commands)。

在 v2.1.286 之前，这些限制只部分生效：交互式 `--bare` 会话会连接普通会话本应连接的 MCP 服务器，每个 `--bare` 会话都会发送系统提醒，后台任务也仍然可用。

> [!NOTE]
>
> 对于不需要钩子的脚本化调用和 SDK 调用，`--bare` 是推荐模式，并且它将在未来版本中成为 `-p` 的默认模式。

### 退出时的后台任务

在 Claude 完成其轮次且 stdin 已关闭后，`claude -p` 运行可以保持打开，以等待 Claude 启动的后台工作。

除非主对话启动的后台命令仍在运行，否则 Claude Code 默认在连续空闲等待 10 分钟后停止仍在运行的任何工作，并丢弃其部分结果。要更改 10 分钟上限，请设置 [`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](https://code.claude.com/docs/en/env-vars)，或将其设为 `0` 以无限期等待。

该运行会等待后台工作，例如后台命令、子智能体和工作流、Monitor 监视以及待处理的 `/loop` 唤醒：

* **[后台命令](https://code.claude.com/docs/en/tools-reference.md#background-commands)**：对于主对话启动的命令，例如开发服务器或监视构建，运行会等到该命令退出或达到其[时间限制](https://code.claude.com/docs/en/tools-reference.md#time-limit-for-background-commands)。然后 Claude 会根据结果再进行一轮。命令运行期间，10 分钟上限不会结束等待。
* **后台[子智能体](https://code.claude.com/docs/en/sub-agents.md)和工作流**：运行会保持打开，直到每个子智能体或工作流完成，或 10 分钟上限结束等待。
* **[Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 监视**：运行会等待，直到监视超时或 10 分钟上限结束等待，以先到者为准。在等待期间，Claude 会持续响应监视报告的内容。默认情况下，监视在 Claude 启动它五分钟后超时。
* **待处理的唤醒**：在你通过文本而非 `--input-format stream-json` 传入提示词的运行中，当 Claude 已安排[自适应节奏的 `/loop` 唤醒](https://code.claude.com/docs/en/scheduled-tasks#let-claude-choose-the-interval)时，运行会等待每次唤醒触发并运行其迭代，直到[循环结束](https://code.claude.com/docs/en/scheduled-tasks.md#stop-a-loop)，即使超过 10 分钟上限也是如此。

当 stderr 是终端且运行已等待五秒时，Claude Code 会向 stderr 打印一行以 `Waiting for background work to finish` 开头并指出该工作的内容。使用 [`json` 或 `stream-json` 输出](#get-structured-output)时，只有当 stdout 不是终端时才会打印该行，因此你的脚本读取的 JSON 永远不会包含它。

后台工作可能在完成或超时之前停止，例如：

* **stdout 已关闭**：如果你的程序传入 `--input-format stream-json` 标志并同时关闭 stdin 和 stdout，后台命令和 Monitor 监视可能停止，stderr 上会出现 `Nothing reads the output any more`。要让它们完成，请持续读取 stdout 直到运行退出。
* **预算上限**：如果你设置了 [`--max-budget-usd`](https://code.claude.com/docs/en/cli-reference#cli-flags) 上限且运行达到了该上限，Claude Code 会停止剩余的后台工作，而不是继续等待。

当后台工作启动另一个轮次时，使用默认 `text` 输出时运行会打印每个轮次的结果，使用 `json` 输出时则打印最后一个轮次的结果。在 v2.1.295 之前，使用 `text` 输出时运行也只打印最后一个轮次的结果。

#### 给子智能体的长命令更多时间

当子智能体的长命令在超时时[转到后台](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)时，`claude -p` 运行可能在命令完成之前以退出码 0 退出。

要将默认超时提高到命令运行时间以上，请设置 [`BASH_DEFAULT_TIMEOUT_MS`](https://code.claude.com/docs/en/env-vars)，例如 `BASH_DEFAULT_TIMEOUT_MS=300000 claude -p "<prompt>"` 表示五分钟。对于后台子智能体超过 10 分钟的命令，还要提高[10 分钟上限](#background-tasks-at-exit)。

#### 非交互式运行结束时 MCP 工作的处理

`claude -p` 运行不会等待后台的 MCP 工作：

* **[MCP 任务](https://code.claude.com/docs/en/mcp.md#mcp-tasks-that-run-on-the-server)**：在远程服务器上，任务会继续进行。要再次跟进它，请[恢复该会话](https://code.claude.com/docs/en/mcp.md#exit-clear-or-resume-while-an-mcp-task-runs)，而不是作为一次性的 `claude -p "<prompt>"` 运行。
* **被[自动转入后台](https://code.claude.com/docs/en/mcp.md#automatic-backgrounding-of-long-tool-calls)移动的 MCP 调用**：调用的结果会丢失。

### 用 SIGTERM 停止运行

如果你用 SIGTERM 停止 `claude -p` 运行，例如使用 `kill` 或通过进程管理器，Claude Code 会以退出码 143 退出。Claude Code 会让正在进行的轮次保持未完成状态，并且不为它记录任何结果。要改为结束该轮次，请在停止进程之前发送 SIGINT 或调用 Agent SDK 的 `interrupt()`。

收到 SIGTERM 时，Claude Code 会终止仍在运行的任何 Bash 命令的进程树。然后 Claude Code 运行 [`SessionEnd` 钩子](https://code.claude.com/docs/en/hooks#sessionend)并退出。在退出期间，Claude Code 不启动新的工具调用，不发送新的模型请求，也不运行除 `SessionEnd` 之外的任何钩子。如果信号到达时运行正在执行命令或等待权限提示，Claude Code 会如下处理该步骤：

* **正在运行命令**：Claude Code 在会话中将该命令记录为已终止。
* **正在等待权限提示的回答**：如果你向进程发送 SIGTERM，Claude Code 会让该提示保持未回答。如果你的程序通过 Agent SDK 关闭会话，SDK 会在发送任何信号之前结束 Claude Code 的输入，而输入一结束，Claude Code 就会取消该提示。

当你[恢复会话](#continue-conversations)时，Claude Code 会让被中断的轮次保持原样，由你的下一个提示词驱动对话。要让 Claude Code 在恢复时继续被中断的轮次，请设置 [`CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`](https://code.claude.com/docs/en/env-vars)。

### 如果工作目录被删除

如果 `claude -p` 或 Agent SDK 会话的工作目录在会话中途被删除，会话会继续运行。当轮次在目录缺失时开始，Claude Code 会在 `stream-json` 输出中发出[警告消息](https://code.claude.com/docs/en/agent-sdk/typescript.md#sdkinformationalmessage)，并且 shell 命令会失败，直到该目录再次存在。

### 如果沙箱化命令找不到你的凭据

开启 [Bash 沙箱](https://code.claude.com/docs/en/sandboxing.md)时，`aws` 或经 SSH 签名的 `git commit` 等命令可能在 `claude -p` 运行中失败。在 Claude Code v2.1.341 或更高版本中，沙箱[默认隐藏常见的凭据位置](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)。如果[在沙箱之外重试命令](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)需要批准而无人可批准，该重试会被拒绝。

要授予该命令访问你的凭据的权限，请按照运行脚本的机器上的[命令提示你尚未登录](https://code.claude.com/docs/en/sandbox-troubleshooting.md#a-command-says-you-arent-logged-in)操作。

## 示例

这些示例重点介绍常见的 CLI 用法模式。如果命令指定了 `auth.py` 或 `build-error.txt` 之类的文件，请替换为你自己项目中的文件。在 CI 或其他脚本化环境中，请添加 [`--bare`](#start-faster-with-bare-mode)，使 Claude Code 启动时不加载你的钩子、自动记忆或 `CLAUDE.md`。

### 通过管道将数据传入 Claude

非交互模式会读取 stdin，因此你可以通过管道传入数据并将响应重定向输出。

此示例将构建日志通过管道传入 Claude，并把解释写入文件：

```bash
cat build-error.txt | claude -p 'concisely explain the root cause of this build error' > output.txt
```

使用 `--output-format json` 时，响应负载包含 `total_cost_usd` 以及按模型划分的成本明细，因此脚本化调用方无需查阅[用量仪表盘](https://code.claude.com/docs/en/costs.md)即可跟踪支出。当你使用 `--continue` 或 `--resume` 继续先前的对话时，运行会报告该对话的总计，[包括先前运行的支出](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md#accumulate-costs-across-multiple-calls)。两个数字都是[客户端估算值](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)，可能与你的实际账单不同。

> [!NOTE]
>
> 通过管道传入的 stdin 上限为 10MB。如果超过上限，Claude Code 会以明确的错误和非零状态退出。要处理更大的输入，请将内容写入文件，并在提示词中引用文件路径，而不是通过管道传入。

如果 Claude Code 无法读取 stdin，例如因为启动它的进程断开了其管道端，Claude Code 会向 stderr 打印警告，并继续使用命令行中的提示词。

### 将 Claude 添加到构建脚本

你可以把非交互式调用包装在脚本中，将 Claude 用作项目专用的 linter 或审查者。

这个 `package.json` 脚本将相对于 `main` 的 diff 通过管道传入 Claude，并要求它报告拼写错误。通过管道传入 diff 意味着 Claude 不需要 Bash 权限即可读取它，而转义的双引号使脚本可移植到 Windows：

```json
{
  "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line on one line and the issue on the next. return nothing else.\""
  }
}
```

用 `npm run lint:claude` 运行它。

### 获取结构化输出

使用 `--output-format` 控制响应的返回方式：

* `text`（默认）：纯文本输出
* `json`：包含结果、会话 ID 和元数据的结构化 JSON
* `stream-json`：用于实时流式传输的换行分隔 JSON

此示例以 JSON 返回项目摘要，包含会话元数据，文本结果位于 `result` 字段：

```bash
claude -p "Summarize this project" --output-format json
```

要获得符合特定模式（schema）的输出，请将 `--output-format json` 与 `--json-schema` 以及 [JSON Schema](https://json-schema.org/) 定义一起使用。响应包含有关请求的元数据（会话 ID、用量等），结构化输出位于 `structured_output` 字段。

此示例提取函数名并将它们作为字符串数组返回：

```bash
claude -p "Extract the main function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```

如果值不是有效的 JSON Schema，`claude` 会以 `Error: --json-schema is not a valid JSON Schema` 退出，后跟验证器的诊断信息。Claude Code 接受使用 `format` 关键字的模式，例如 `"format": "email"`，但将 `format` 视为注解，不会强制执行它。

如果运行在没有有效结构化输出的情况下结束，例如因为 Claude 拒绝了请求，响应中就没有 `structured_output` 字段。在你的脚本使用 `structured_output` 之前，请检查该字段是否存在。

> [!TIP]
>
> 使用 [jq](https://jqlang.org/) 之类的工具解析响应并提取特定字段：
>
> ```bash
> # Extract the text result
> claude -p "Summarize this project" --output-format json | jq -r '.result'
>
> # Extract structured output
> claude -p "Extract function names from auth.py" \
>   --output-format json \
>   --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
>   | jq '.structured_output'
> ```

### 流式传输响应

使用 `--output-format stream-json` 搭配 `--verbose` 和 `--include-partial-messages` 可在 token 生成时接收它们。每行是一个代表事件的 JSON 对象：

```bash
claude -p "Explain recursion" --output-format stream-json --verbose --include-partial-messages
```

根据 `type` 查找每个 [`result` 消息](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)，因为任务通知之类的消息可能跟在结果之后并启动另一个轮次。成功的 `result` 消息包含任何最终响应文本、运行中的成本总计以及会话元数据。

如果你的程序读取流的速度较慢，Claude Code 会在退出前最多等待 30 秒，让排队的输出排空。

以下示例使用 [jq](https://jqlang.org/) 过滤文本增量并仅显示流式文本。`-r` 标志输出原始字符串（不带引号），`-j` 连续拼接而不换行，因此 token 会连续流出：

```bash
claude -p "Write a poem" --output-format stream-json --verbose --include-partial-messages | \
  jq -rj 'select(.type == "stream_event" and .event.delta.type? == "text_delta") | .event.delta.text'
```

有关带回调与消息对象的编程式流式传输，请参阅 Agent SDK 文档中的[实时流式传输响应](https://code.claude.com/docs/en/agent-sdk/streaming-output.md)。

#### 跟踪子智能体消息

来自[子智能体](https://code.claude.com/docs/en/sub-agents.md)以及[在子智能体中运行的技能](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)的消息会以 `assistant` 和 `user` 消息的形式出现在流中。其 `parent_tool_use_id` 字段指明每条消息属于哪次运行。来自主对话的消息在该字段中的值为 `null`。

来自分叉技能（forked skill）或来自[前台](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)子智能体（[分叉](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)除外）的第一条消息，是带有子智能体提示词或技能内容的 `user` 消息。在这第一条消息之后，Claude Code 会发出：

* **默认情况下**：该运行的 `tool_use` 和 `tool_result` 块。
* **使用 [`--forward-subagent-text`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 [`CLAUDE_CODE_FORWARD_SUBAGENT_TEXT`](https://code.claude.com/docs/en/env-vars) 时**：还会发出该运行的文本和思考块，以便你重建每次运行的记录。

启用任一选项时，Claude Code 会转发[各嵌套深度的子智能体](https://code.claude.com/docs/en/sub-agents.md#let-subagents-spawn-their-own-subagents)的消息，无论每个子智能体是通过 Agent 工具启动的，还是作为分叉技能启动的。在 `parent_tool_use_id` 中，嵌套子智能体的消息携带启动它的 Agent 或 Skill 工具调用的 ID，因此你可以跟随这些 ID 重建完整的嵌套树。

Claude 通过工具调用启动的运行会携带该工具调用的 ID。你通过将 `/<skill-name>` 作为提示词传入而启动的分叉技能没有工具调用，因此其消息携带以 `forked-command-` 开头的值，并在其完成后到达。

下表列出运行的各种启动方式、对应的 `parent_tool_use_id` 值以及消息到达时间：

| 运行如何启动 | `parent_tool_use_id` | 消息何时到达 |
| :- | :- | :- |
| Claude 从主对话调用 Agent 工具 | 该 Agent `tool_use` 块的 ID | 子智能体工作期间 |
| Claude 从主对话为分叉技能调用 Skill 工具 | 该 Skill `tool_use` 块的 ID | 分叉技能工作期间 |
| 你将 `/<skill-name>` 作为提示词传入 | 以 `forked-command-` 开头的值 | 分叉技能完成之后一起按顺序到达 |

对于从提示词启动的分叉技能，请按 `forked-command-` 前缀匹配 `parent_tool_use_id`，因为其后的名称可能与你输入的名称不同。

如果流中缺少其中某些消息，请对照以下最低版本检查你的 Claude Code 版本：

* **Claude 从主对话通过 Skill 工具启动的分叉技能**：其 `tool_use` 和 `tool_result` 块需要 v2.1.86 或更高版本，其第一条 `user` 消息以及文本和思考块需要 v2.1.265 或更高版本
* **分叉技能生成的子智能体消息，以及在子智能体或其他分叉技能内启动的分叉技能的消息**：v2.1.275 或更高版本
* **通过将 `/<skill-name>` 作为提示词启动的分叉技能的消息**：v2.1.287 或更高版本

#### 处理 API 重试

当 API 请求因可重试错误而失败时，Claude Code 会在重试前发出 `system/api_retry` 事件。在 v2.1.246 或更高版本中，当 `401` 或 `403` 拒绝 [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) 凭据时，Claude Code 会静默进行前两次重试且不发出事件，然后从第三次连续重试起照常发出事件。静默重试仍计入 `attempt`。你可以使用该事件在自己的界面中显示重试进度。

| 字段 | 类型 | 描述 |
| - | - | - |
| `type` | `"system"` | 消息类型 |
| `subtype` | `"api_retry"` | 标识这是一个重试事件 |
| `attempt` | 整数 | 当前尝试次数，从 1 开始 |
| `max_retries` | 整数 | 此失败原因允许的重试总次数 |
| `retry_delay_ms` | 整数 | 距下一次尝试的毫秒数 |
| `error_status` | 整数或 null | 失败尝试的 HTTP 状态码；如果该次尝试未收到 API 的 HTTP 响应，则为 `null` |
| `no_response` | 对象，可选 | 仅在失败尝试[未及时收到响应头](https://code.claude.com/docs/en/errors.md#no-response-from-api)时出现。`waited_ms` 是该次尝试等待了多久，`retry_wait_ms` 是重试将等待多久。需要 Claude Code v2.1.261 或更高版本 |
| `usage_limit` | 对象，可选 | 仅在设置了 [`CLAUDE_CODE_RETRY_WATCHDOG`](https://code.claude.com/docs/en/errors#tune-retry-behavior) 且重试正在等待[用量上限](https://code.claude.com/docs/en/errors.md#youve-hit-your-session-limit)重置时出现。`resets_at` 是重置时间，以 Unix 秒表示。可选的 `rate_limit_type` 指出上限名称，例如 `seven_day`。需要 Claude Code v2.1.348 或更高版本 |
| `error` | 字符串 | 错误类别：`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`rate_limit`、`overloaded`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error` 或 `unknown` |
| `uuid` | 字符串 | 唯一事件标识符 |
| `session_id` | 字符串 | 事件所属的会话 |

#### 读取会话元数据

`system/init` 事件报告会话元数据，包括模型、工具、MCP 服务器和已加载的插件。除非启动事件先于它出现，否则它是流中的第一个事件：

* 当设置了 [`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](https://code.claude.com/docs/en/env-vars) 时的 `plugin_install` 事件。
* 在已配置的 [`SessionStart`](https://code.claude.com/docs/en/hooks#sessionstart) 或 [`Setup`](https://code.claude.com/docs/en/hooks#setup) 钩子运行时的 [`hook_started`、`hook_progress` 和 `hook_response` 事件](https://code.claude.com/docs/en/agent-sdk/typescript#sdkhookstartedmessage)。这些事件随钩子产生而流式发出。

该事件还携带一个可选的 `capabilities` 字符串数组，列出此 Claude Code 版本实现的协议行为，例如 `interrupt_receipt_v1` 或 `interrupt_cancel_queued_v1`。检查它以进行功能探测，而不是比较版本字符串，并忽略你无法识别的值。能力列表见 [`SDKSystemMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdksystemmessage)。

#### 插件或 MCP 服务器未加载时让 CI 失败

使用 `system/init` 事件中的插件字段来捕获未加载的插件：

| 字段 | 类型 | 描述 |
| - | - | - |
| `plugins` | 数组 | 成功加载的插件，每个包含 `name` 和 `path` |
| `plugin_errors` | 数组 | 插件加载时错误，每个包含 `plugin`、`type` 和 `message`。包括未满足的依赖版本以及 `--plugin-dir` 加载失败，例如路径缺失或归档无效。没有错误时会省略该键 |

当 `--plugin-dir` 目录或归档本身加载失败时，其 `plugin_errors` 条目会把解析后的绝对路径包含在 `path` 中。可以用它判断多个 `--plugin-dir` 值中哪一个失败。`path` 字段需要 Claude Code v2.1.283 或更高版本。

以同样方式使用 MCP 服务器字段。当你用 `-p` 传入 [`--mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags) 时，Claude Code 会在运行第一个轮次之前等待仍处于 pending 状态的服务器，最多等待 [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 启动超时时间，默认为 30 秒。带有[缓存工具列表](https://code.claude.com/docs/en/agent-sdk/mcp.md#connection-timing)的远程服务器会跳过等待，在 `system/init` 中显示 `pending`，并在首次工具调用时连接。在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#connection-timing)中，会应用更短的等待时间。该等待需要 Claude Code v2.1.221 或更高版本。

Claude Code 在启动时验证每个 `--mcp-config` 条目并跳过验证失败的条目，例如没有 `type` 的 `url` 条目。运行会继续并正常退出，因此请检查这些字段来捕获从未加载的服务器：

| 字段 | 类型 | 描述 |
| - | - | - |
| `mcp_servers` | 数组 | 会话中的 MCP 服务器，每个包含 `name` 和 `status` |
| `mcp_server_errors` | 数组 | 被配置验证跳过的 `--mcp-config` 条目，每个包含 `name`、`type` 和 `message`。`type` 是跳过类别，例如 `unknown_type`、`url_missing_type`、`invalid_config` 或 `reserved_name`；将你无法识别的值视为一般性跳过。受影响的服务器不会出现在 `mcp_servers` 中。没有错误时会省略该键，因此 CI 门禁可以在数组非空时失败 |

当你在终端中自行运行该命令时，Claude Code 还会向 stderr 打印启动警告，例如 `Warning: 1 MCP server skipped due to invalid config:`，后跟每个被跳过条目的原因。

当你重定向 stderr，或由 CI 运行器或 SDK 宿主之类的程序捕获 stderr 时，Claude Code 不会打印警告。它只在 `mcp_server_errors` 字段中报告被跳过的条目。

#### 跟踪插件安装

当设置 [`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](https://code.claude.com/docs/en/env-vars) 时，Claude Code 会在第一个轮次之前、市场插件安装期间发出 `system/plugin_install` 事件。使用这些事件在你自己的 UI 中显示安装进度。

| 字段 | 类型 | 描述 |
| - | - | - |
| `type` | `"system"` | 消息类型 |
| `subtype` | `"plugin_install"` | 标识这是一个插件安装事件 |
| `status` | `"started"`、`"installed"`、`"failed"` 或 `"completed"` | `started` 和 `completed` 界定整个安装过程；`installed` 和 `failed` 报告各个市场 |
| `name` | 字符串，可选 | 市场名称，出现在 `installed` 和 `failed` 上 |
| `error` | 字符串，可选 | 失败消息，出现在 `failed` 上 |
| `uuid` | 字符串 | 唯一事件标识符 |
| `session_id` | 字符串 | 事件所属的会话 |

### 自动批准工具

使用 `--allowedTools` 让 Claude 无需提示即可使用某些工具。列出 `Read` 和 `Edit` 允许 Claude 读取和编辑文件而无需请求权限，但从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取除外。列出 `Bash` 对 shell 命令的作用相同，但以[自动模式](https://code.claude.com/docs/en/permission-modes.md#how-auto-mode-evaluates-actions)启动的运行除外；在该模式下，Claude Code 会丢弃裸 `Bash` 条目作为宽泛的允许规则，而由自动模式逐一评估每条命令。此示例列出这三个工具来运行测试套件并修复失败：

```bash
claude -p "Run the test suite and fix any failures" \
  --allowedTools "Bash,Read,Edit"
```

调用你未列出的工具时，如果它们不需要批准就会运行。在[手动模式（Manual mode）](https://code.claude.com/docs/en/permission-modes.md#available-modes)的 `claude -p` 运行中，需要批准的调用会被拒绝，除非有东西批准它，例如 [`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)或 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags)。在 Claude Code v2.1.302 或更高版本中，当[没有任何设置指定权限模式](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-non-interactive-run-starts-in)时，`claude -p` 运行以手动模式启动。

要为整个会话设置基线而不是逐个列出工具，请用 `--permission-mode` 传入[权限模式](https://code.claude.com/docs/en/permission-modes.md)，例如 `auto`、`dontAsk` 或 `acceptEdits`：

* **`auto`**：传入 `--permission-mode auto`，让分类器审查大多数操作，而不是由你审查
* **`dontAsk`**：Claude Code 拒绝每个本来会弹出提示的调用，这对于受限的 CI 运行很有用，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)仍然可以批准其中一些调用。要检查 mod 可以批准哪些调用，请参阅[用钩子扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

  在手动模式下不需要批准的操作仍会运行，例如在工作目录中读取文件以及[只读命令集](https://code.claude.com/docs/en/permissions.md#read-only-commands)。由你的 `--allowedTools` 条目或 `permissions.allow` 规则覆盖的操作也会运行。`AskUserQuestion`、[你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)的连接器工具、标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool)的 MCP 工具，以及[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)即使有允许规则匹配也会被拒绝
* **`acceptEdits`**：Claude 写入文件而无需提示，并且 Claude Code 会自动批准常见的文件系统命令，例如 `mkdir`、`touch`、`mv` 和 `cp`。[任何模式都不会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)仍然适用。除只读命令集之外，其他 shell 命令和网络请求仍需要 `--allowedTools` 条目或 `permissions.allow` 规则。完整列表见 [`acceptEdits` 会自动批准什么](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode)

此示例以 `acceptEdits` 为基线应用 lint 修复：

```bash
claude -p "Apply the lint fixes" --permission-mode acceptEdits
```

### 在无人值守运行中关闭权限提示

当无人可回答权限提示时，例如在计划任务中，传入 `--permission-prompts none`。当你的运行有权限宿主（permission host）时，该标志最为重要：一个带有 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input) 的 Agent SDK 应用，或者你用 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 传入的 MCP 工具。没有该标志或 [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) 设置时，你的运行会等待该宿主回答每个权限请求。

使用该标志后，你的运行不会咨询宿主或等待它。任何会弹出提示的操作都会被拒绝，除非 `PermissionRequest` 钩子允许它；Claude 会被告知无人能批准该请求且不要重试，然后运行继续。权限规则、[`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)和你设置的权限模式仍会先决定每次调用；Claude Code 只拒绝没有其他任何机制解决的请求。

> [!NOTE]
>
> `--permission-prompts none` 标志仅对单次运行有效。要在后续运行中也拒绝会等待权限提示的调用，请在用户或托管设置中将 [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) 设为 `true`。

此示例在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下运行无人值守任务。分类器照常审查每个操作，Claude Code 拒绝任何本来会回退到提示的操作：

```bash
claude -p "Update the dependency pins and run the tests" --permission-mode auto --permission-prompts none
```

使用 `--permission-prompts none` 时，Claude Code 会移除需要真人回答的工具，例如 [`AskUserQuestion`](https://code.claude.com/docs/en/tools-reference#askuserquestion-tool-behavior)，因此 Claude 无法调用它们。任何没有 [`Elicitation` 钩子](https://code.claude.com/docs/en/hooks#elicitation)回答的 [MCP 引出请求（elicitation request）](https://code.claude.com/docs/en/mcp.md#respond-to-mcp-elicitation-requests)都会被取消。

使用 `--output-format stream-json` 时，拒绝会显示为 `permission_denied` 系统消息，最终结果消息会在 `permission_denials` 中列出它们。

> [!NOTE]
>
> `--permission-prompts` 标志需要 Claude Code v2.1.259 或更高版本。更早的版本会以未知选项错误拒绝它。

### 创建提交

此示例仅用 `--allowedTools` 标志中的 `git commit` 规则提交你的暂存更改，因为 Claude 可以无需规则就运行[只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands) `git diff --staged`：

```bash
claude -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git commit *)"
```

`--allowedTools` 标志使用[权限规则语法](https://code.claude.com/docs/en/settings-reference.md#permission-rule-syntax)。带尾随 ` *` 时，`Bash(git commit *)` 匹配带参数或不带参数的 `git commit`。`*` 前的空格很重要：没有它，`Bash(git commit*)` 也会匹配 `git commit-tree`。

> [!NOTE]
>
> 在 `-p` 模式下命令支持有所不同：
>
> * 用户调用的[技能](https://code.claude.com/docs/en/skills.md)和自定义命令可用。要运行其中一个，请以 `/skill-name` 开始提示词。
> * [MCP 服务器提供的技能](https://code.claude.com/docs/en/mcp.md#requirements-for-skills-from-mcp-servers)不受支持。
> * 仅在终端界面中运行的内置命令（例如 `/login`）不可用。
> * `/model`、`/effort`、`/fast`、`/color` 和 `/rename` 将值作为参数接受，例如 `/model sonnet`，而不带参数的 `/mcp` 会打印服务器状态的文本摘要。这些形式遵循各命令的[可用性说明](https://code.claude.com/docs/en/commands.md#all-commands)。
> * 要更改设置，请将 `key=value` 传给 `/config`，例如 `/config verbose=true`。
> * `/output-style <style>` 切换[输出样式](https://code.claude.com/docs/en/output-styles.md)，单独的 `/output-style` 列出它们。需要 Claude Code v2.1.269 或更高版本。

### 自定义系统提示词

使用 `--append-system-prompt` 可在保留 Claude Code 默认行为的同时添加指令。此示例将 PR diff 通过管道传入 Claude，并指示它审查安全漏洞。将其保存为 shell 脚本，例如 `review.sh`：

```bash
gh pr diff "$1" | claude -p \
  --append-system-prompt "You are a security engineer. Review for vulnerabilities." \
  --output-format json
```

在脚本中，`"$1"` 代表你在命令行上传入的第一个参数。运行 `bash review.sh 123` 后，shell 会把 `"$1"` 替换为 `123`，因此脚本获取 PR 123 的 diff。Claude Code 将审查结果以 JSON 打印，文本位于 `result` 字段。

更多选项见[系统提示词标志](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags)，包括用于完全替换默认提示词的 `--system-prompt`。如果你替换它，运行开始时也不会带有 [git 状态快照](https://code.claude.com/docs/en/settings-reference.md#includegitinstructions)。

### 继续对话

使用 `--continue` 继续最近的对话，或使用带会话 ID 的 `--resume` 继续特定对话。在 Claude Code v2.1.257 或更高版本中，当你传入 `--continue` 时，Claude Code 会打开一个已完成的[后台会话](https://code.claude.com/docs/en/sessions.md#where-the-session-picker-looks)，但不会打开仍在运行的会话。此示例运行一次审查，然后发送后续提示词：

```bash
# First request
claude -p "Review this codebase for performance issues"

# Continue the most recent conversation
claude -p "Now focus on the database queries" --continue
claude -p "Generate a summary of all issues found" --continue
```

如果你正在运行多个对话，请捕获会话 ID 以恢复特定对话：

```bash
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"
```

你可以从不同目录运行这两条命令：Claude Code 会[按 ID 查找会话](https://code.claude.com/docs/en/sessions.md#where-the-session-picker-looks)，范围是本机上的任何项目。

代替会话 ID，你也可以向 `--resume` 传入某个会话的 `.jsonl` [转录文件](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)的绝对路径，Claude Code 会继续该文件中存储的对话。

### 更改会话压缩的时机

如果你尚未设置自动压缩窗口，`claude -p` 和 Agent SDK 会话使用 `auto`，即 Anthropic 针对每个模型调整的大小。当前模型的大小见[在 1M 模型上接近 400K 时压缩](https://code.claude.com/docs/en/model-config.md#compaction-near-400k-on-a-1m-model)。要退出 `auto`，请在设置中[设置自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)。

## 后续步骤

* [Agent SDK 快速入门](https://code.claude.com/docs/en/agent-sdk/quickstart.md)：用 Python 或 TypeScript 构建你的第一个智能体
* [CLI 参考](https://code.claude.com/docs/en/cli-reference.md)：所有 CLI 标志和选项
* [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)：在 GitHub 工作流中使用 Agent SDK
* [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md)：在 GitLab 流水线中使用 Agent SDK
