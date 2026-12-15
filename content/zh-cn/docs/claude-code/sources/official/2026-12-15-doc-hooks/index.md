---
title: "文档：Hooks 参考"
linkTitle: "Hooks 参考"
date: 2026-12-15
originalTitle: "Hooks reference"
sourceUrl: "https://code.claude.com/docs/en/hooks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Hooks 是在 Claude Code 生命周期特定节点自动执行的用户定义 shell 命令、HTTP 端点、MCP 工具调用、LLM 提示或 subagent，可在终端、IDE 扩展、Desktop 应用和 cloud sessions 运行；本页是事件 schema、配置选项、JSON 输入/输出格式以及 async hooks、HTTP hooks、MCP tool hooks 等高级功能的参考。配置分为 hook event、matcher group、hook handler 三层，可写在 ~/.claude/settings.json、项目 .claude/settings.json、.claude/settings.local.json、托管策略设置、插件 hooks/hooks.json 以及 skill 或 subagent 的 frontmatter 中。Hook handler 有 command、http、mcp_tool、prompt、agent 五种类型，事件触发时匹配的 hook 并行执行，若 prompt 或 agent hook 超过 12 个则同时运行 12 个、其余排队。command hook 通过 stdin 接收 JSON 输入，退出码 0 表示成功、2 阻止操作、其他退出码为非阻塞错误；默认超时对 command、http、mcp_tool 为 600 秒，prompt 为 30 秒，agent 为 60 秒。页面还说明用 async: true 在后台运行的 command hook 不能阻止或控制 Claude 行为，agent hook 为实验性且最多运行 50 turns，并警告 command hook 以用户完整权限执行 shell 命令。

**保留理由**：已收的 hooks-guide 聚焦常见用例和入门示例，本页补充完整的事件清单与各事件输入/输出 schema、决策控制字段、matcher 匹配规则、handler 字段、默认超时与退出码语义，以及 async/HTTP/MCP tool/prompt/agent hooks、工作区信任等配置与安全细节。

---

Hooks 参考

> Claude Code 钩子事件、配置 schema、JSON 输入/输出格式、退出码、异步钩子、HTTP 钩子、提示词钩子和 MCP 工具钩子的参考。

> [!TIP]
>
> 带示例的快速入门指南见[用钩子自动化操作](https://code.claude.com/docs/en/hooks-guide.md)。

钩子（Hooks）是在 Claude Code 生命周期的特定节点自动执行的用户定义 shell 命令、HTTP 端点、MCP 工具调用、LLM 提示词或子代理（subagent）。钩子可在终端、IDE 扩展、[桌面应用（Desktop app）](https://code.claude.com/docs/en/desktop-quickstart.md)和[云会话（cloud sessions）](https://code.claude.com/docs/en/claude-code-on-the-web.md)中运行。用本参考查询事件 schema、配置选项、JSON 输入/输出格式，以及异步钩子、HTTP 钩子和 MCP 工具钩子等高级功能。

插件还可以把钩子注册为 JavaScript 函数，由 Claude Code 在自己的进程中调用，这些函数可以介入界面，也可以对事件作出反应。这样做的插件称为 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)，这类函数钩子见[响应事件](https://code.claude.com/docs/en/plugins/mods/events.md)，不在本页介绍。本页介绍的钩子与 mods 可以同时工作。

## 钩子生命周期

Claude Code 会在会话期间的特定节点运行钩子。当事件触发且某个匹配器（matcher）匹配时，Claude Code 会把事件的 JSON 上下文传给钩子处理器（hook handler）。对命令钩子，输入通过标准输入（stdin）到达；对 HTTP 钩子，输入作为 POST 请求体到达。处理器随后可以检查输入、执行操作，并可选择返回一个决策。

事件按三类节奏触发：

* 每个会话：`SessionStart` 和 `SessionEnd`
* 每轮：`UserPromptSubmit`、`Stop`、`StopFailure` 和 `Interrupt`
* 智能体循环（agentic loop）内的每次工具调用：`PreToolUse` 和 `PostToolUse`，但 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 调用除外，这类调用会跳过这两个事件

![钩子生命周期图：可选的 Setup 接入 SessionStart，随后是每轮循环，循环包含 UserPromptSubmit、用于斜杠命令的 UserPromptExpansion、嵌套的智能体循环（PreToolUse、PermissionRequest、PostToolUse、PostToolUseFailure、PostToolBatch、SubagentStart/Stop、TaskCreated、TaskCompleted），以及 Stop、StopFailure 或 Interrupt；之后是 TeammateIdle、PreCompact、PostCompact 和 SessionEnd；Elicitation 和 ElicitationResult 嵌套在 MCP 工具执行过程中；PermissionDenied 是 PermissionRequest 在自动模式拒绝时的旁支；WorktreeCreate、WorktreeRemove、Notification、ConfigChange、InstructionsLoaded、CwdChanged、FileChanged 和 DirectoryAdded 是独立的异步事件；PreSkillShellCommand 是独立的阻塞事件，在加载技能中的 shell 命令之前运行；PreModelSwitch 是独立的顺序事件，在请求切换模型之前运行；PostModelSwitch 是独立的异步事件，在会话模型更改之后运行；MessageDisplay 是仅用于显示的事件，在助手消息文本流式输出时运行](images/img-01-1aaad2.svg)

下表概述各事件何时触发。[钩子事件](#hook-events)一节记录了每个事件的完整输入 schema 和决策控制选项。

| 事件 | 触发时机 |
| :- | :- |
| `SessionStart` | 会话开始或恢复时 |
| `Setup` | 使用 `--init-only` 启动 Claude Code 时，或在 `-p` 模式下使用 `--init` 或 `--maintenance` 时。用于 CI 或脚本中的一次性准备 |
| `UserPromptSubmit` | 提交提示词时，在 Claude 处理它之前。也会在 [Claude Code 自行开始的轮次](https://code.claude.com/docs/en/hooks.md#userpromptsubmit)触发 |
| `UserPromptExpansion` | 用户输入的命令展开为提示词时，在到达 Claude 之前。可阻止展开 |
| `PreSkillShellCommand` | 技能的[注入 shell 命令](https://code.claude.com/docs/en/skills.md#inject-dynamic-context)运行之前。可阻止该命令 |
| `PreToolUse` | 工具调用执行之前。可阻止该调用 |
| `PermissionRequest` | 工具调用需要权限决策时 |
| `PermissionDenied` | 自动模式拒绝工具调用时，包括没有分类器结论的拒绝。使用 JSON `hookSpecificOutput.retry: true` 告知模型它可以重试被拒绝的工具调用。分类器未给出结论时，Claude Code 会忽略 `retry` |
| `PostToolUse` | 工具调用成功之后 |
| `PostToolUseFailure` | 工具调用失败之后 |
| `PostToolBatch` | 一整批并行工具调用全部完成之后，在下次模型调用之前 |
| `Notification` | Claude Code 发送通知时 |
| `MessageDisplay` | 助手消息文本显示时 |
| `SubagentStart` | 子代理被创建时 |
| `SubagentStop` | 子代理结束时 |
| `TaskCreated` | 通过 `TaskCreate` 创建任务时 |
| `TaskCompleted` | 将任务标记为完成时 |
| `Stop` | Claude 结束响应时 |
| `StopFailure` | 轮次因 API 错误结束时 |
| `Interrupt` | 中断结束主对话的轮次时 |
| `TeammateIdle` | [代理团队](https://code.claude.com/docs/en/agent-teams.md)成员即将空闲时 |
| `InstructionsLoaded` | 将 CLAUDE.md 或 `.claude/rules/*.md` 文件加载到上下文时。在会话开始时触发，也会在会话期间延迟加载文件时触发 |
| `ConfigChange` | 会话期间配置文件发生变化时 |
| `CwdChanged` | 工作目录变化时，例如 Claude 执行 `cd` 命令时。适用于配合 direnv 等工具做响应式环境管理 |
| `DirectoryAdded` | 会话中途通过 `/add-dir` 或 SDK `register_repo_root` 控制请求添加工作目录时 |
| `FileChanged` | 被监视的文件在磁盘上发生变化时。`matcher` 字段指定要监视的文件名 |
| `WorktreeCreate` | 通过 `--worktree`、`isolation: "worktree"` 创建 worktree，或为后台会话创建时。取代默认的 git 行为 |
| `WorktreeRemove` | 由 `WorktreeCreate` 钩子创建的 worktree 被移除时 |
| `PreCompact` | 上下文压缩之前 |
| `PostCompact` | 上下文压缩完成之后 |
| `PreModelSwitch` | Claude Code 应用你或客户端请求的模型切换之前。可阻止切换 |
| `PostModelSwitch` | 会话的模型发生变化之后，包括 Claude Code 自行做出的更改，例如恢复会话时还原模型 |
| `Elicitation` | MCP 服务器在工具调用期间请求用户输入时 |
| `ElicitationResult` | 用户回应 MCP 征询（elicitation）之后，在响应发送回服务器之前 |
| `SessionEnd` | 会话终止时 |

### 钩子如何解析

为了看清事件、匹配器和处理器如何配合，下面以一个阻止 `rm -rf` 命令的 `PreToolUse` 钩子为例。

> [tab] macOS/Linux
>
> `matcher` 缩小到 Bash 工具调用和 [Monitor 命令](#match-monitor-commands)，`if` 条件再进一步缩小为匹配 `rm *` 的 Bash 子命令：
>
> ```json
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash",
>         "hooks": [
>           {
>             "type": "command",
>             "if": "Bash(rm *)",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 脚本从 stdin 读取 JSON 输入，提取命令，如果其中包含 `rm -rf`，则返回 `"deny"` 的 `permissionDecision`。把它保存到项目中的 `.claude/hooks/block-rm.sh`，并用 `chmod +x .claude/hooks/block-rm.sh` 使其可执行，Claude Code 才能运行它：
>
> ```bash
> #!/bin/bash
> # .claude/hooks/block-rm.sh
>
> # Deny the tool call if jq can't read the input.
> # A missing command becomes an empty string, so the script makes no decision.
> COMMAND=$(jq -er '.tool_input.command // ""') || {
>   echo '{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Hook could not read its input"}}'
>   exit 0
> }
>
> if echo "$COMMAND" | grep -q 'rm -rf'; then
>   jq -n '{
>     hookSpecificOutput: {
>       hookEventName: "PreToolUse",
>       permissionDecision: "deny",
>       permissionDecisionReason: "Destructive command blocked by hook"
>     }
>   }'
> else
>   exit 0  # no decision; normal permission flow applies
> fi
> ```
>
> 这个脚本和本页其他解析 JSON 输入的 Bash 示例一样使用 `jq`，因此尝试前请安装 `jq`，并确保它在你的 `PATH` 中。

> [tab] Windows (PowerShell)
>
> 匹配器 `Bash|PowerShell` 同时覆盖 Bash 和 [PowerShell 工具](#powershell)。单条 `if` 规则只能指定一个工具，所以每个工具各有自己的处理器：第一个缩小到匹配 `rm *` 的 Bash 子命令，第二个缩小到匹配 `Remove-Item *` 的 PowerShell 命令。两者都通过 `powershell.exe` 运行同一个脚本：
>
> ```json
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash|PowerShell",
>         "hooks": [
>           {
>             "type": "command",
>             "if": "Bash(rm *)",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"
>             ]
>           },
>           {
>             "type": "command",
>             "if": "PowerShell(Remove-Item *)",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> `-NoProfile` 标志跳过加载 PowerShell 配置文件，使钩子快速启动；`-ExecutionPolicy Bypass` 让 PowerShell 可以运行本地脚本文件。
>
> 脚本从 stdin 读取 JSON 输入，提取命令，如果其中包含 `rm -rf`，或包含后跟 `-Recurse` 的 `Remove-Item`，则返回 `"deny"` 的 `permissionDecision`。把它保存到项目中的 `.claude/hooks/block-rm.ps1`：
>
> ```powershell
> # .claude/hooks/block-rm.ps1
>
> # Deny the tool call if PowerShell can't read the input.
> $callInput = $null
> try { $callInput = [Console]::In.ReadToEnd() | ConvertFrom-Json -ErrorAction Stop } catch {}
> if ($null -eq $callInput) {
>   '{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Hook could not read its input"}}'
>   exit 0
> }
>
> $command = $callInput.tool_input.command
>
> if ($command -match 'rm -rf|Remove-Item.*-Recurse') {
>   @{
>     hookSpecificOutput = @{
>       hookEventName = "PreToolUse"
>       permissionDecision = "deny"
>       permissionDecisionReason = "Destructive command blocked by hook"
>     }
>   } | ConvertTo-Json
> } else {
>   exit 0  # no decision; normal permission flow applies
> }
> ```

现在假设 Claude Code 决定针对 macOS/Linux 配置运行 `Bash "rm -rf /tmp/build"`。会发生以下事情：

![钩子解析图：PreToolUse 触发，匹配器检查是否匹配 Bash，然后 if 条件检查是否匹配 Bash(rm \*)。如果两者都匹配，钩子命令运行并返回 permissionDecision deny，于是工具调用被阻止，Claude Code 继续。如果任一检查未匹配，钩子被跳过，工具调用被允许继续。](images/img-02-c45a24.svg)

**1. 事件触发**

`PreToolUse` 事件触发。Claude Code 通过 stdin 把工具输入作为 JSON 发送给钩子：

```json
{ "tool_name": "Bash", "tool_input": { "command": "rm -rf /tmp/build" }, ... }
```

**2. 匹配器检查**

匹配器 `"Bash"` 与工具名匹配，因此该钩子组激活。如果省略匹配器或使用 `"*"`，则每次该事件发生时该组都会激活。

**3. if 条件检查**

`if` 条件 `"Bash(rm *)"` 匹配，因为 `rm -rf /tmp/build` 是匹配 `rm *` 的子命令，所以该处理器被启动。如果命令是 `npm test`，`if` 检查会失败，`block-rm.sh` 根本不会运行，从而避免启动进程的开销。`if` 字段是可选的；没有它时，匹配组中的每个处理器都会运行。

**4. 钩子处理器运行**

脚本检查完整命令并发现 `rm -rf`，于是向 stdout 打印一个决策：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook"
  }
}
```

如果命令是更安全的 `rm` 变体，比如 `rm file.txt`，脚本会执行到 `exit 0`。退出码为 0 且没有输出，意味着钩子没有要报告的决策，因此工具调用继续走正常的[权限流程](https://code.claude.com/docs/en/permissions.md)。钩子可以拒绝调用，但保持沉默并不会批准它。

**5. Claude Code 根据结果采取行动**

Claude Code 读取 JSON 决策，阻止工具调用，并把原因展示给 Claude。

下面的[配置](#configuration)一节记录完整 schema，每个[钩子事件](#hook-events)一节记录你的命令接收什么输入以及可以返回什么输出。

## 配置

钩子定义在 JSON 设置文件中。配置有三层嵌套：

1. 选择一个要响应的[钩子事件](#hook-events)，例如 `PreToolUse` 或 `Stop`
2. 添加一个[匹配器组](#matcher-patterns)来过滤触发时机，例如「针对 Bash 工具」
3. 定义一个或多个[钩子处理器](#hook-handler-fields)，在匹配时运行

完整演练和带注释的示例见上面的[钩子如何解析](#how-a-hook-resolves)。

> [!NOTE]
>
> 本页对每一层使用特定术语：**钩子事件（hook event）**指生命周期节点，**匹配器组（matcher group）**指过滤器，**钩子处理器（hook handler）**指运行的 shell 命令、HTTP 端点、MCP 工具、提示词或代理。单独的「钩子（Hook）」指这项功能整体。

### 钩子位置

定义钩子的位置决定其作用范围：

| 位置 | 范围 | 可共享 |
| :- | :- | :- |
| `~/.claude/settings.json` | 你的所有项目 | 否，仅限本机 |
| `.claude/settings.json` | 单个项目 | 是，可以提交到仓库 |
| `.claude/settings.local.json` | 单个项目 | 否，Claude Code 向其保存设置时会被 gitignore |
| 托管策略设置 | 组织范围 | 是，由管理员控制 |
| [插件](https://code.claude.com/docs/en/plugins/overview.md) `hooks/hooks.json` | 插件启用时 | 是，随插件打包 |
| [技能](https://code.claude.com/docs/en/skills.md) frontmatter | 见[技能与代理中的钩子](#hooks-in-skills-and-agents) | 是，定义在技能文件中 |
| [子代理](https://code.claude.com/docs/en/sub-agents.md) frontmatter | 该子代理运行期间 | 是，定义在子代理文件中 |

[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)不读取你本地的 `~/.claude/settings.json`。在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#permissions-and-tool-approval)中，Claude Code 还会运行运维人员从 runner 主机的 `~/.claude/` 预置的钩子，也会在 runner 镜像的托管设置文件属于 [Claude Code 应用的托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)时运行其中的钩子；默认情况下，只有在服务器托管设置和 MDM 下发的 Claude Code 策略都未提供托管层级时才会如此。关于哪些设置文件和插件（进而哪些钩子）会到达云会话，见[你的设置中哪些会保留](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)。

关于设置文件的解析详情，见[设置](https://code.claude.com/docs/en/settings.md)。

来自设置文件、托管策略设置和插件的钩子也会在[子代理](https://code.claude.com/docs/en/sub-agents.md)中运行。当子代理调用工具时，`PreToolUse` 和 `PostToolUse` 等工具事件会触发与主对话相同的已配置钩子，输入中携带标识该子代理的 `agent_id` 和 `agent_type` [公共输入字段](#common-input-fields)。

管理员可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中使用 [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly) 限制哪些钩子运行：

* 你的用户、项目、本地和插件钩子会被阻止。在托管设置 `enabledPlugins` 中强制启用的插件钩子不受此限
* Claude Code 还会把你的 [`statusLine`](https://code.claude.com/docs/en/statusline) 和 [`fileSuggestion`](https://code.claude.com/docs/en/settings-reference#filesuggestion) 设置收窄为托管设置
* Claude Code 还会禁用 [`command` 来源](https://code.claude.com/docs/en/plugins/marketplace-reference#command-plugin-source)的插件，包括在托管设置 `enabledPlugins` 中强制启用的插件，除非显式将 [`disableCommandPluginSources`](https://code.claude.com/docs/en/settings-reference#disablecommandpluginsources) 设为 `false`。`command` 来源需要 Claude Code v2.1.229 或更高版本
* Claude Code 还会阻止市场的 [`headersHelper` 命令](https://code.claude.com/docs/en/plugins/host-marketplace#authenticate-archive-downloads)，除非显式将 [`disableCommandPluginSources`](https://code.claude.com/docs/en/settings-reference#disablecommandpluginsources) 设为 `false`，但托管设置自身声明的市场除外

见 [`allowManagedHooksOnly` 下运行什么](https://code.claude.com/docs/en/settings-reference#what-runs-under-allowmanagedhooksonly)。

钩子条目跨设置层级合并，而不是相互替换：用户、项目和本地设置会添加自己的钩子，但不会移除托管钩子；[`disableAllHooks`](#disable-or-remove-hooks) 设置无法从托管设置之外禁用托管钩子。

#### 限制 HTTP 钩子

在托管设置中设置这些 [HTTP 钩子允许列表](https://code.claude.com/docs/en/settings-reference.md#hook-and-skill-settings)以覆盖组织部署的钩子，或在任意设置文件中设置以覆盖其他钩子：

* `allowedHttpHookUrls`：定义后，Claude Code 仅在 HTTP 钩子处理器的 URL 匹配合并后的允许列表时才运行它
* `httpHookAllowedEnvVars`：定义后，Claude Code 只把该列表中的环境变量插值到钩子请求头中

### 匹配器模式

`matcher` 字段过滤钩子何时触发。匹配器的求值方式取决于它包含的字符：

| 匹配器值 | 求值方式 | 示例 |
| :- | :- | :- |
| `"*"`、`""` 或省略 | 匹配全部 | 每次该事件发生时触发 |
| 仅含字母、数字、`_`、`-`、空格、`,` 和 `\|` | 精确字符串，或以 `\|` 或 `,` 分隔的精确字符串列表，周围空白可选 | `Bash` 匹配 Bash 工具，在 `PreToolUse` 和 `PermissionRequest` 上也匹配 [Monitor 命令](#match-monitor-commands)；`Edit\|Write` 和 `Edit, Write` 都匹配任一工具且精确匹配；`code-reviewer` 只匹配该代理类型 |
| 包含任何其他字符 | JavaScript 正则表达式，非锚定 | `^Notebook` 匹配任何名称以 `Notebook` 开头的工具；`mcp__memory__.*` 匹配 `memory` 服务器的所有工具 |

走正则表达式路径的匹配器使用 JavaScript 的 `RegExp.prototype.test` 测试，只要值中任意位置匹配即成功。`Edit.*` 同时匹配 `Edit` 和 `NotebookEdit`；需要整串匹配时，用 `^` 和 `$` 包裹模式，如 `^Edit$`。

`FileChanged` 和 `StopFailure` 使用更窄的精确匹配字符集，只包括字母、数字、`_` 和 `|`。这两个事件的匹配器中出现连字符、空格或逗号会使其留在正则表达式路径，且只有 `|` 分隔备选项。下表中其余支持匹配器的事件都接受 `|` 或 `,`。

`FileChanged` 事件在构建监视列表时不遵循这些规则。见 [FileChanged](#filechanged)。

每个事件类型匹配的字段不同：

| 事件 | 匹配器过滤的内容 | 匹配器值示例 |
| :- | :- | :- |
| `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` | 工具名 | `Bash`、`Edit\|Write`、`mcp__.*` |
| `SessionStart` | 会话如何启动 | `startup`、`resume`、`clear`、`compact`、`fork` |
| `Setup` | 哪个 CLI 标志触发 setup | `init`、`maintenance` |
| `SessionEnd` | 会话为何结束 | `clear`、`resume`、`logout`、`prompt_input_exit`、`other` |
| `Notification` | 通知类型 | `permission_prompt`、`idle_prompt`、`auth_success`、`auth_storage_failure`、`elicitation_dialog`、`elicitation_url_dialog`、`elicitation_complete`、`elicitation_response`、`agent_needs_input`、`agent_completed`、`quota_auto_resume_fired`、`quota_auto_resume_stale`、`quota_auto_resume_disabled`、`plugin_notification` |
| `SubagentStart` | 代理类型 | `general-purpose`、`Explore`、`Plan`、自定义代理名，或 `^my-plugin:reviewer$` 这类限定于插件的名称 |
| `PreCompact`、`PostCompact` | 什么触发了压缩 | `manual`、`auto` |
| `PreModelSwitch`、`PostModelSwitch` | 会话切换到的模型的规范名称，如 [PreModelSwitch](#premodelswitch) 所述 | `claude-opus-5`、`claude-opus-4-6\|claude-opus-5`、`.*opus.*` |
| `SubagentStop` | 代理类型 | 与 `SubagentStart` 相同的值 |
| `ConfigChange` | 配置来源 | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` |
| `CwdChanged` | 不支持匹配器 | 每次发生都会触发 |
| `DirectoryAdded` | 目录如何被添加 | `slash_command`、`register_repo_root` |
| `FileChanged` | 要监视的字面文件名（见 [FileChanged](#filechanged)） | `.envrc\|.env` |
| `StopFailure` | 错误类型 | `rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown` |
| `Interrupt` | 中断来源 | `user`、`session`、`system` |
| `InstructionsLoaded` | 加载原因 | `session_start`、`nested_traversal`、`path_glob_match`、`include`、`compact` |
| `UserPromptExpansion` | 命令名 | 你的技能或命令名 |
| `PreSkillShellCommand` | 运行命令的工具 | `Bash`、`PowerShell` |
| `Elicitation` | MCP 服务器名 | 你配置的 MCP 服务器名 |
| `ElicitationResult` | MCP 服务器名 | 与 `Elicitation` 相同的值 |
| `UserPromptSubmit`、`PostToolBatch`、`Stop`、`TeammateIdle`、`TaskCreated`、`TaskCompleted`、`WorktreeCreate`、`WorktreeRemove`、`MessageDisplay` | 不支持匹配器 | 每次发生都会触发 |

在 `cloud_credential_error` 上匹配 `StopFailure` 需要 Claude Code v2.1.267 或更高版本，这是第一个将凭据加载失败报告为该值而不是 `server_error` 或 `unknown` 的版本。

对大多数事件，Claude Code 会根据通过 stdin 发送给钩子的 [JSON 输入](#hook-input-and-output)中的某个字段来求值匹配器。对工具事件，该字段是 `tool_name`。对 `PreModelSwitch` 和 `PostModelSwitch`，Claude Code 根据它从 `to_model` 字段推导出的规范名称求值匹配器，如 [PreModelSwitch](#premodelswitch) 所述。每个[钩子事件](#hook-events)一节都列出了该事件的匹配器值和输入 schema。

此示例仅在 Claude 写入或编辑文件时运行 lint 脚本：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/lint-check.sh"
          }
        ]
      }
    ]
  }
}
```

如果给不支持匹配器的事件添加 `matcher` 字段，该字段会被静默忽略。

对工具事件，可以通过在各个钩子处理器上设置 [`if` 字段](#common-fields)进一步收窄过滤。`if` 使用[权限规则语法](https://code.claude.com/docs/en/permissions.md)同时匹配工具名和参数，因此 `"Bash(git *)"` 会在 Bash 输入的任一子命令匹配 `git *` 时运行，`"Edit(*.ts)"` 只对 TypeScript 文件运行。

#### 匹配 MCP 工具

[MCP](https://code.claude.com/docs/en/mcp.md) 服务器工具在工具事件（`PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied`）中显示为普通工具，因此可以像匹配任何其他工具名一样匹配它们。

MCP 工具遵循命名模式 `mcp__<server>__<tool>`，例如：

* `mcp__memory__create_entities`：Memory 服务器的 create entities 工具
* `mcp__filesystem__read_file`：Filesystem 服务器的 read file 工具
* `mcp__github__search_repositories`：GitHub 服务器的搜索工具

要匹配某个服务器的所有工具，在服务器前缀后追加 `.*`。`.*` 是必需的：像 `mcp__memory` 或 `mcp__brave-search` 这样的匹配器只含精确匹配字符，因此会按精确字符串比较，不会匹配任何工具。

* `mcp__memory__.*` 匹配 `memory` 服务器的所有工具
* `mcp__brave-search__.*` 匹配名称包含连字符的服务器的所有工具
* `mcp__.*__write.*` 匹配任意服务器中名称以 `write` 开头的任何工具

来自[插件打包的 MCP 服务器](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)的工具使用带作用域的服务器段，其中包含插件名：`mcp__plugin_<plugin-name>_<server-name>__<tool>`。按裸服务器键编写的匹配器永远不会对这些工具触发。对于名为 `my-plugin` 且以 `db` 为键打包服务器的插件，`query` 工具显示为 `mcp__plugin_my-plugin_db__query`，因此匹配该服务器所有工具的匹配器是 `mcp__plugin_my-plugin_db__.*`。在处理器 [`if` 字段](#common-fields)中使用同样带作用域的工具名。关于带作用域名称如何构建，见[插件提供的 MCP 服务器](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)。

此示例记录所有 memory 服务器操作，并校验任意 MCP 服务器的写入操作：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Memory operation initiated' >> ~/mcp-operations.log"
          }
        ]
      },
      {
        "matcher": "mcp__.*__write.*",
        "hooks": [
          {
            "type": "command",
            "command": "/home/user/scripts/validate-mcp-write.py"
          }
        ]
      }
    ]
  }
}
```

#### 匹配 Monitor 命令

带有 `Bash` 匹配器的 [`PreToolUse`](#pretooluse) 或 [`PermissionRequest`](#permissionrequest) 钩子也会对 Claude 通过 [Monitor 工具](https://code.claude.com/docs/en/tools-reference.md#monitor-tool)启动的 shell 命令运行，但它的 `allow` 和 [`updatedInput`](#pretooluse-decision-control) 对这类命令没有效果。需要 Claude Code v2.1.314 或更高版本。`Bash|PowerShell`、`^Bash$` 和 `Bash.*` 等匹配器也是 `Bash` 匹配器。带有 `Bash` 匹配器的钩子不会为 [WebSocket watch](https://code.claude.com/docs/en/tools-reference.md#websocket-source) 运行，带此类匹配器的 `PostToolUse` 钩子也不会为 Monitor 运行。

为 Monitor 命令运行的钩子可以拒绝它，或让 Claude Code 询问你。要允许或改写该命令，需要从 `Bash` 匹配器切换为包含 Monitor 的匹配器：

* **包含 Monitor 的匹配器**：使用 `Bash|Monitor` 或 `.*` 等匹配器，或不设置匹配器时，钩子会得到 Monitor 调用自身的输入，且 `allow` 和 `updatedInput` 生效。在 [`if`](#common-fields) 中写明 Monitor，如 `Monitor(tail *)`，它会按 [`Bash(tail *)` 遵循的规则](#bash-if-matching)匹配。如果 `if` 写的是 Bash，钩子仍会得到 Monitor 调用的输入，但 `allow` 和 `updatedInput` 没有效果
* **`Bash` 匹配器**：钩子会得到一个 Bash 调用。在 `if` 中写明 Bash，如 `Bash(tail *)`。如果 `if` 写的是 Monitor，钩子不会运行

### 钩子处理器字段

内部 `hooks` 数组中的每个对象都是一个钩子处理器：匹配器匹配时要运行的 shell 命令、HTTP 端点、MCP 工具、LLM 提示词或代理。共有五种类型：

* **[命令钩子](#command-hook-fields)**（`type: "command"`）：运行 shell 命令。脚本通过 stdin 接收事件的 [JSON 输入](#hook-input-and-output)，并通过退出码和 stdout 回传结果。
* **[HTTP 钩子](#http-hook-fields)**（`type: "http"`）：把事件的 JSON 输入作为 HTTP POST 请求发送到 URL。端点通过响应体回传结果，使用与命令钩子相同的 [JSON 输出格式](#json-output)。
* **[MCP 工具钩子](#mcp-tool-hook-fields)**（`type: "mcp_tool"`）：调用已配置的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)上的工具。
* **[提示词钩子](#prompt-and-agent-hook-fields)**（`type: "prompt"`）：把提示词发送给 Claude 模型做单轮评估。模型以 JSON 返回其决策。见[基于提示词的钩子](#prompt-based-hooks)。
* **[代理钩子](#prompt-and-agent-hook-fields)**（`type: "agent"`）：启动一个可以使用 Read、Grep 和 Glob 等工具的子代理，在返回决策前先验证条件。代理钩子是实验性的，可能会变化。见[基于代理的钩子](#agent-based-hooks)。

事件触发时，匹配的钩子并行运行。如果其中超过 12 个是提示词钩子或代理钩子，则同时运行其中 12 个，其余的在运行中的完成后开始。每个等待中的钩子的 [`timeout`](#common-fields) 从该钩子开始时开始计时。

如果在多个设置文件中定义了同一个处理器，它只运行一次。插件或技能中同一处理器的副本保持独立。

处理器在 Claude Code 的环境中、以当前目录运行。如果当前目录已不存在，例如另一个 shell 在会话中途删除了某个 worktree 或临时目录，Claude Code 会按以下顺序从第一个仍存在的目录运行命令钩子：会话启动时的目录、项目根目录、你的主目录或系统临时目录。Claude Code 会在[调试日志](#debug-hooks)中记录一条指明回退目录的警告。对于从桌面应用启动的 worktree 会话，见 [worktree 与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

在远程 Web 环境中，`$CLAUDE_CODE_REMOTE` 环境变量为 `"true"`，在本地 CLI 中未设置。Claude Code v2.1.199 及更高版本会在本地会话拥有活动 Remote Control 连接时，把 [`$CLAUDE_CODE_BRIDGE_SESSION_ID`](https://code.claude.com/docs/en/env-vars) 设为 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 会话 ID。

#### 公共字段

这些字段适用于所有钩子类型：

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `type` | 是 | `"command"`、`"http"`、`"mcp_tool"`、`"prompt"` 或 `"agent"` |
| `if` | 否 | [权限规则语法](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)，用于过滤此钩子何时运行，例如 `"Bash(git *)"` 或 `"Edit(*.ts)"`。见[哪些工具接受模式](https://code.claude.com/docs/en/hooks-guide.md#filter-by-tool-name-and-arguments-with-the-if-field)。Bash 模式如何针对子命令、`$()` 和反引号求值，见 [Bash 匹配表](#bash-if-matching)。只在 `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` 和 `PreSkillShellCommand` 上求值。在其他事件上，设置了 `if` 的钩子不会运行 |
| `timeout` | 否 | 取消前等待的秒数。默认值及异步钩子的情况见[超时](#timeouts) |
| `statusMessage` | 否 | 钩子运行时显示的自定义加载指示器消息 |
| `once` | 否 | 若为 `true`，Claude Code 在该钩子首次成功运行后将其移除。失败、以退出码 2 阻止或超时的运行会保留该钩子，使其在下次匹配事件时再次运行。仅在[技能 frontmatter](#hooks-in-skills-and-agents)中声明的钩子生效；在设置文件和代理 frontmatter 中被忽略 |

`if` 字段恰好包含一条权限规则。没有 `&&`、`||` 或列表语法来组合规则；要应用多个条件，为每个条件定义一个单独的钩子处理器。

在文件工具的 `if` 条件中，像 `"Edit(src/**)"` 这样的 `dir/**` 模式只匹配工作目录中的 `src` 目录及其下文件。要匹配任意深度名为 `src` 的目录，请写 `"Edit(**/src/**)"`。

#### `if` 模式如何匹配 Bash 命令

对于 [`if` 字段](#common-fields)中的 Bash 模式，钩子命令是否运行取决于模式的形状以及 Claude 调用的 Bash 命令。匹配前会剥离开头的 `VAR=value` 赋值。

| `if` 模式 | Bash 命令 | 钩子运行？ | 原因 |
| :- | :- | :- | :- |
| `Bash(git *)` | `FOO=bar git push` | 是 | 开头的赋值被剥离；`git push` 匹配 |
| `Bash(git *)` | `npm test && git push` | 是 | 检查每个子命令；`git push` 匹配 |
| `Bash(rm *)` | `echo $(rm -rf /)` | 是 | 检查 `$()` 和反引号内的命令；`rm -rf /` 匹配 |
| `Bash(rm *)` | `echo $(date)` | 否 | 没有子命令匹配 `rm *` |
| `Bash(git push *)` | `echo $(date)` | 是 | 指定内容多于命令名的模式，遇到 `$()`、反引号或 `$VAR` 时无论如何都会运行钩子 |

当 Claude Code 无法把 Bash 输入拆分为子命令时，会不应用模式而直接运行你的钩子。由于 `if` 过滤是尽力而为的，若要强制允许或拒绝，请使用[权限系统](https://code.claude.com/docs/en/permissions.md)而不是钩子。

#### 命令钩子字段

除[公共字段](#common-fields)外，命令钩子还接受这些字段：

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `command` | 是 | 要执行的 shell 命令。配合 `args` 时为直接启动的可执行文件。见 [exec 形式和 shell 形式](#exec-form-and-shell-form) |
| `args` | 否 | 参数列表。存在时，`command` 作为可执行文件解析，并以 `args` 作为参数向量直接启动，不经过 shell。见 [exec 形式和 shell 形式](#exec-form-and-shell-form) |
| `async` | 否 | 若为 `true`，在后台运行且不阻塞。在 [`Interrupt`](#interrupt) 上被忽略。见[在后台运行钩子](#run-hooks-in-the-background) |
| `asyncRewake` | 否 | 若为 `true`，在后台运行并在退出码为 2 时唤醒 Claude。钩子的 stderr（若 stderr 为空则为 stdout）作为[系统提醒（system reminder）](https://code.claude.com/docs/en/glossary.md#system-reminder)展示给 Claude，以便其对长时间运行的后台失败作出反应。在 `Interrupt` 上被忽略 |
| `shell` | 否 | 此钩子使用的 shell。值 `"bash"` 在 Windows 上用 Git Bash 运行命令，在 macOS 和 Linux 上用 `sh`；`"powershell"` 在 PowerShell 中运行。默认为 `"bash"`，若 Windows 上未安装 Git Bash 则为 `"powershell"`。由于钩子直接启动 PowerShell，不需要 `CLAUDE_CODE_USE_POWERSHELL_TOOL`。设置 `args` 时被忽略 |
| `onFailure` | 否 | 钩子失败时触发它的操作是否继续：`"continue"` 或 `"block"`。`"block"` 及不设置该字段的情况见[钩子失败时阻止操作](#block-the-action-when-a-hook-fails)。需要 Claude Code v2.1.295 或更高版本 |

##### exec 形式和 shell 形式

设置 `args` 时，命令钩子以 exec 形式运行；省略 `args` 时以 shell 形式运行。只要钩子引用[路径占位符](#reference-scripts-by-path)就设置 `args`，因为每个元素作为一个参数传递，无需引号。需要管道或 `&&` 等 shell 功能，或两种考虑都不适用时，省略 `args`。

**exec 形式**在存在 `args` 时运行。Claude Code 把 `command` 解析为 `PATH` 上的可执行文件，并以 `args` 作为参数向量直接启动。没有 shell，因此每个 `args` 元素完全照写作为一个参数，且 `${CLAUDE_PLUGIN_ROOT}` 等路径占位符会作为纯字符串替换到 `command` 和每个 `args` 元素中。

**shell 形式**在缺少 `args` 时运行。`command` 字符串传给 shell：macOS 和 Linux 上为 `sh -c`，Windows 上为 Git Bash，未安装 Git Bash 时为 PowerShell。设置 `shell` 字段可显式选择。shell 会对字符串分词、展开变量，并解释管道、`&&`、重定向和通配符。

> [!NOTE]
>
> 在 Windows 上，exec 形式要求 `command` 解析为真实可执行文件，例如 `.exe`。npm、npx、eslint 等工具安装在 `node_modules/.bin` 中的 `.cmd` 和 `.bat` shim 不是可执行文件，没有 shell 就无法启动。要以 exec 形式运行它们，可直接用 `node` 调用底层脚本，例如 `"command": "node", "args": ["${CLAUDE_PLUGIN_ROOT}/node_modules/eslint/bin/eslint.js"]`。`node` 加脚本路径的模式在所有平台上都有效，因为 `node.exe` 是真实二进制文件。要按名称运行 `.cmd` 或 `.bat` shim，请使用 shell 形式。

此示例运行随插件打包的 Node 脚本。exec 形式把解析后的脚本路径作为一个参数传递，无需引号：

```json
{
  "type": "command",
  "command": "node",
  "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/format.js", "--fix"]
}
```

等效的 shell 形式需要引号来处理含空格或特殊字符的路径：

```json
{
  "type": "command",
  "command": "node \"${CLAUDE_PLUGIN_ROOT}\"/scripts/format.js --fix"
}
```

两种形式支持相同的[路径占位符](#reference-scripts-by-path)，且都会把它们作为环境变量 `CLAUDE_PROJECT_DIR`、`CLAUDE_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_DATA` 导出到启动的进程中，因此脚本无论以何种方式启动都可以读取 `process.env.CLAUDE_PLUGIN_ROOT`。

插件钩子还会替换 [`${user_config.*}`](https://code.claude.com/docs/en/plugins/manifest-reference#user-configuration) 值，但仅在 exec 形式中：该值作为纯字符串替换到 `command` 和每个 `args` 元素中，无需 shell 重新解析。

`command` 引用 `${user_config.*}` 的 shell 形式插件钩子会失败并报[错误](https://code.claude.com/docs/en/errors.md#plugin-command-references-user-config)，而不是运行。要在 shell 形式钩子中使用选项值，请读取 `$CLAUDE_PLUGIN_OPTION_<KEY>` 环境变量，例如针对 `webhook_url` 选项读取 `$CLAUDE_PLUGIN_OPTION_WEBHOOK_URL`，或者设置 `args` 把钩子切换为 exec 形式。v2.1.207 之前，shell 形式插件钩子命令也会替换 `${user_config.*}`。

> [!NOTE]
>
> 在 exec 形式中，`command` 只能为可执行文件名或路径。如果 `command` 是不带路径分隔符的裸名称，且同时有 `args` 又包含空白字符，Claude Code 会记录警告，因为启动会失败：并不存在名为 `node script.js` 的可执行文件。把多余的 token 移到 `args` 中。包含空格的绝对路径（如 `C:\Program Files\nodejs\node.exe`）是单个有效可执行文件，不会触发该警告。

#### HTTP 钩子字段

除[公共字段](#common-fields)外，HTTP 钩子还接受这些字段：

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `url` | 是 | 发送 POST 请求的 URL。如果开启了 [Bash 沙箱](https://code.claude.com/docs/en/sandboxing.md)，请把 URL 的主机添加到 [`sandbox.network.allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains) |
| `headers` | 否 | 附加 HTTP 头，以键值对形式提供。值支持使用 `$VAR_NAME` 或 `${VAR_NAME}` 语法的环境变量插值。只有列在 `allowedEnvVars` 中的变量会被解析 |
| `allowedEnvVars` | 否 | 可插值到请求头值的环境变量名列表。对未列出变量的引用会替换为空字符串。必须设置此项，任何环境变量插值才能生效 |
| `onFailure` | 否 | 钩子失败时触发它的操作是否继续：`"continue"` 或 `"block"`。`"block"` 及不设置该字段的情况见[钩子失败时阻止操作](#block-the-action-when-a-hook-fails)。需要 Claude Code v2.1.295 或更高版本 |

Claude Code 以 `Content-Type: application/json` 把钩子的 [JSON 输入](#hook-input-and-output)作为 POST 请求体发送。响应体使用与命令钩子相同的 [JSON 输出格式](#json-output)。

错误处理与命令钩子不同；见 [HTTP 响应处理](#http-response-handling)。

此示例把 Bash 工具的每个 `PreToolUse` 事件发送到一个检查命令的服务，并使用来自 `MY_TOKEN` 环境变量的令牌进行认证：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "http",
            "url": "https://hooks.example.com/pre-tool-use",
            "timeout": 30,
            "headers": {
              "Authorization": "Bearer $MY_TOKEN"
            },
            "allowedEnvVars": ["MY_TOKEN"]
          }
        ]
      }
    ]
  }
}
```

#### MCP 工具钩子字段

除[公共字段](#common-fields)外，MCP 工具钩子还接受这些字段：

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `server` | 是 | 已配置 MCP 服务器的名称。对于[插件打包的服务器](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)，这是带作用域的名称 `plugin:<plugin-name>:<server-name>`，如 `plugin:my-plugin:db`，而非裸服务器键 |
| `tool` | 是 | 要在该服务器上调用的工具名 |
| `input` | 否 | 传给工具的参数。字符串值支持从钩子的 [JSON 输入](#hook-input-and-output)做 `${path}` 替换，例如 `"${tool_input.file_path}"` |
| `onFailure` | 否 | `"continue"` 或 `"block"`。见[钩子失败时阻止操作](#block-the-action-when-a-hook-fails) |

此示例在每次 `Write` 或 `Edit` 之后调用 `my_server` MCP 服务器上的 `security_scan` 工具，并传入被编辑文件的路径：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "my_server",
            "tool": "security_scan",
            "input": { "file_path": "${tool_input.file_path}" }
          }
        ]
      }
    ]
  }
}
```

##### 工具结果如何被读取

要阻止操作或[为 Claude 添加上下文](#add-context-for-claude)，让 MCP 工具返回仅包含一个 [JSON 输出](#json-output)对象的单个文本内容项。

如果工具返回 `isError: true`，钩子会产生非阻塞错误，执行继续。若要改为阻止操作，请设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)。

如果钩子错误包含以下消息之一，说明 Claude Code 无法读取工具的回答，因此钩子未给出结论：

```text
MCP tool "security_scan" on server "my_server" gave no answer that could be read, because a message from the server was too large, so this hook gave no verdict. If this keeps happening, the tool must send a smaller answer.
MCP tool "security_scan" on server "my_server" answered without its text, which happens when a result is too large, so this hook gave no verdict. If this keeps happening, the tool must send a smaller answer.
```

在 `PreToolUse` 上，Claude Code 会拒绝钩子正在检查的工具调用。在 `UserPromptSubmit`、`PostToolUse` 和 `Stop` 等其他事件上，该错误是[非阻塞](#exit-code-output)的。

如果错误反复出现，请让工具返回更少数据，或更改钩子的 [`tool` 或 `input`](#mcp-tool-hook-fields)使回答更小。

##### 服务器仍在连接时

在钩子可以阻止或更改结果的事件上（如 `PreToolUse` 或 `Stop`），Claude Code 会等待正在连接的服务器再调用工具，最多等待 [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars)，且不超过钩子自身的 [`timeout`](#common-fields)。在 `Notification` 或 `SessionEnd` 等观察性事件上则不等待。

显示 [`cached` 状态](https://code.claude.com/docs/en/mcp#server-status-detail)的服务器会在钩子调用其工具时连接。如果此时服务器未连接，钩子会[失败](#block-the-action-when-a-hook-fails)。钩子不会启动 OAuth 流程，因此请先从 `/mcp` [对服务器进行认证](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers)。

##### 在 MCP 服务器可用之前触发的事件

启动时的 `SessionStart`（包括使用 `--continue` 或 `--resume`）以及所有 `Setup` 事件会在会话的 MCP 服务器对钩子可用之前触发。Claude Code 会跳过它们的 `mcp_tool` 钩子而不调用工具，[调试日志](#debug-hooks)记录 `mcp_tool hooks are not available for the 'SessionStart' hook event (no MCP client context)`，或同名提到 `Setup` 的消息。当 `SessionStart` 在会话稍后（如 `/clear` 或压缩之后）再次触发时，其 `mcp_tool` 钩子会运行。对于会话启动时需要的任何内容，请改用 `SessionStart` 上 `type: "command"` 的钩子。

#### 提示词和代理钩子字段

除[公共字段](#common-fields)外，提示词和代理钩子还接受这些字段：

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `prompt` | 是 | 发送给模型的提示词文本。使用 `$ARGUMENTS` 作为钩子输入 JSON 的占位符。用反斜杠转义以包含字面文本：`\$1.00` 渲染为 `$1.00` |
| `model` | 否 | 用于评估的模型。默认为 Claude Code 用于[后台功能](https://code.claude.com/docs/en/model-config.md#environment-variables)的模型 |

### 通过路径引用脚本

使用这些占位符引用相对于项目或插件根目录的钩子脚本，不受钩子运行时的当前工作目录影响：

* `${CLAUDE_PROJECT_DIR}`：会话启动时的目录；使用 [`--worktree` 标志](https://code.claude.com/docs/en/worktrees#start-claude-in-a-worktree)启动时它就是该 worktree。Claude Code 还会在 [stdio MCP 服务器](https://code.claude.com/docs/en/mcp.md#option-3-add-a-local-stdio-server)和插件 LSP 服务器的环境中设置此变量。在 v2.1.345 或更高版本中，运行 [`/cd`](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory) 后，只在新建目录设置中定义的命令钩子会得到该目录。
* `${CLAUDE_PLUGIN_ROOT}`：插件的安装目录，用于随[插件](https://code.claude.com/docs/en/plugins/overview.md)打包的脚本。路径在更新间的行为见[插件环境变量](https://code.claude.com/docs/en/plugins/manifest-reference.md#environment-variables)。
* `${CLAUDE_PLUGIN_DATA}`：插件的[持久数据目录](https://code.claude.com/docs/en/plugins/components.md#path-variables-and-persistent-data)，用于应在插件更新后保留的依赖和状态。

> [!NOTE]
>
> **worktree 有所不同。** 如果 Claude 在会话期间进入某个 [worktree](https://code.claude.com/docs/en/worktrees.md)，Claude Code 会让 `${CLAUDE_PROJECT_DIR}` 保持原位，并用另一种方式把 worktree 路径传给你的钩子：
>
> * **`${CLAUDE_PROJECT_DIR}` 保持不变**：它仍指向会话启动时的目录，因此 `${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh` 这样的命令仍会在那里运行脚本。
> * **`cwd` 跟随 Claude**：钩子[输入 JSON](#common-input-fields)中的 `cwd` 字段在 Claude 进入 worktree 后为 worktree 根目录，在 Claude 执行 `cd` 后为新目录。钩子需要知道 Claude 在哪个目录工作时读取它。
>
> 对于从桌面应用启动的 worktree 会话，`${CLAUDE_PROJECT_DIR}` 指向何处见 [worktree 与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

任何引用路径占位符的钩子，优先使用 [exec 形式](#exec-form-and-shell-form)。在 shell 形式中，用双引号包裹每个占位符。

> [tab] 项目脚本
>
> 此示例使用 `${CLAUDE_PROJECT_DIR}`，在任意 `Write` 或 `Edit` 工具调用后从项目的 `.claude/hooks/` 目录运行样式检查器：
>
> ```json
> {
>   "hooks": {
>     "PostToolUse": [
>       {
>         "matcher": "Write|Edit",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] 插件脚本
>
> 在 `hooks/hooks.json` 中定义插件钩子，可带一个顶层 `description` 字段。插件启用时，其钩子会与你的用户和项目钩子合并。
>
> 此示例运行随插件打包的格式化脚本：
>
> ```json
> {
>   "description": "Automatic code formatting",
>   "hooks": {
>     "PostToolUse": [
>       {
>         "matcher": "Write|Edit",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PLUGIN_ROOT}/scripts/format.sh",
>             "args": [],
>             "timeout": 30
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 关于创建插件钩子的详情，见[插件组件参考](https://code.claude.com/docs/en/plugins/components.md#hooks)。

### 技能与代理中的钩子

除了设置文件和插件，还可以直接在[技能](https://code.claude.com/docs/en/skills.md)和[子代理](https://code.claude.com/docs/en/sub-agents.md)的 frontmatter 中定义钩子，配置格式与基于设置的钩子相同。Claude Code 让它们保持注册的时间取决于组件：

* **子代理钩子**：Claude Code 仅在该子代理运行期间运行它们，并在其结束时移除。Claude Code 会把这里的 `Stop` 钩子转换为 `SubagentStop`，即子代理完成时触发的事件。
* **技能钩子**：在你或 Claude 调用技能之前，它们不会运行。当你退出或离开对话时（例如使用 `/clear` 或 `/resume`），它们会被移除。要更早移除某个钩子，见 [`once`](#common-fields)。

此技能定义了一个匹配 `Bash` 并运行安全校验脚本的 `PreToolUse` 钩子：

```yaml
---
name: secure-operations
description: Perform operations with security checks
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: '"${CLAUDE_PROJECT_DIR}"/scripts/security-check.sh'
---
```

子代理在其 YAML frontmatter 中使用相同格式。

项目技能中的 frontmatter 钩子遵循与设置文件中钩子相同的[工作区信任规则](#workspace-trust)，因此它们可以在你尚未信任的文件夹中通过 `-p` 运行。

项目子代理中的 frontmatter 钩子只在你接受该代理文件所在文件夹的[工作区信任对话框（workspace trust dialog）](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)之后运行。`-p` 会话不算接受它。[信任文件夹之前运行什么](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)把它与基于设置文件的规则做了比较，子代理页面列出了[哪些范围不受此限](https://code.claude.com/docs/en/sub-agents.md#hooks-in-subagent-frontmatter)。

#### 技能钩子的限制

当你或 Claude 调用技能后技能 frontmatter 中的钩子没有触发时，请在该会话中运行 [`/hooks`](#the-%2Fhooks-menu)。如果它列出了这些钩子，见[钩子未触发](https://code.claude.com/docs/en/hooks-guide.md#hook-not-firing)。如果它一个也没列出，该技能可能处于仅限插件的锁定之下，或超出了钩子数量上限，会在不运行任何 frontmatter 钩子的情况下运行。请分别检查：

* **仅限插件的锁定**：如果你属于某个组织，管理员可以通过 [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization-hooks) 托管设置把钩子锁定为仅限插件和托管设置。在该锁定下，只有插件技能、[内置技能](https://code.claude.com/docs/en/skills.md#bundled-skills)或[托管设置目录](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)中的技能才能保留其 frontmatter 钩子。你自己设置文件中的钩子也不会运行。
  * **检查**：在 Claude Code 会话中输入 `/status`。如果 [`Setting sources` 行](https://code.claude.com/docs/en/settings#check-what-your-organization-enforces)包含 `Enterprise managed settings`，请询问管理员 `strictPluginOnlyCustomization` 是否锁定了钩子。
  * **修复**：把技能移入[插件](https://code.claude.com/docs/en/plugins/create.md#convert-an-existing-claude-setup)，因为插件技能会保留其 frontmatter 钩子。在[市场（marketplace）](https://code.claude.com/docs/en/plugins/create-marketplace.md#create-a-marketplace)中列出该插件，然后从那里安装。如果 Claude Code 以 [`is blocked by enterprise policy`](https://code.claude.com/docs/en/plugins/troubleshooting#marketplace-source-is-blocked-by-enterprise-policy) 拒绝该市场，请让管理员允许该市场。
* **钩子上限**：在 Claude Code v2.1.304 或更高版本中，每个技能来源在每个会话中都有自己的上限。你的项目、你的个人技能文件夹以及每个插件都算独立来源。来自同一来源的技能最多可注册 1,024 个钩子。这些钩子的匹配器总计最多 16,384 个字符。一个匹配器下挂多个钩子时，会为每个钩子计一次。
  * **检查**：打开调试日志，重现钩子未触发的那个会话：
    1. 从 shell 用 `claude --debug` 启动新会话。在桌面应用中，则在新的本地会话里先输入 [`/debug`](https://code.claude.com/docs/en/commands#all-commands)。
    2. 按相同顺序调用相同的技能，包括 Claude 调用的那些，因为两项总计都是逐个技能累积的。无法作为命令输入的技能，请让 Claude 调用。
    3. 在[调试日志](#debug-hooks)中搜索 `registers none of its hooks`。包含该文本的行会列出超过上限的技能。
  * **修复**：在该技能或其来源的其他技能中声明更少的钩子或更短的匹配器，然后启动新会话。如果那些技能不归你编辑，请请其作者做此更改。在此之前，请启动新会话，并在其来源的任何其他技能之前先调用你需要的技能。

两种情况都不属于你时，请检查是否 [frontmatter 未解析](https://code.claude.com/docs/en/skills.md#skill-not-triggering)。

### `/hooks` 菜单

在终端会话中输入 `/hooks` 打开已配置钩子的只读浏览器。列表会为每个钩子标注来源，例如用户设置、项目设置、本地设置、插件或当前会话。

选择一个钩子可查看其运行的完整文本及定义位置，例如其设置文件路径或插件名称。

要浏览所有钩子事件（包括未配置任何钩子的事件），请选择列表末尾的 `All events`。

### 禁用或移除钩子

要移除设置文件中定义的钩子，从该文件中删除其条目。

要在不移除的情况下临时禁用所有钩子，在设置文件中设置 `"disableAllHooks": true`。Claude Code 读取的是[设置优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)应用后剩下的值，因此项目 `.claude/settings.json` 中的 `"disableAllHooks": false` 会覆盖用户设置中的 `true`。要在单次运行中不管项目设置如何都关闭钩子，传入 `--settings '{"disableAllHooks": true}'`，它优先于项目和本地设置。无法在配置中保留某个钩子的同时禁用它。

`disableAllHooks` 设置遵循托管设置层级。如果管理员通过托管策略设置配置了钩子，用户在用户、项目或本地设置中设置的 `disableAllHooks` 无法禁用这些托管钩子。只有托管设置层级设置的 `disableAllHooks` 才能禁用托管钩子。各层级的完整作用范围见 [`disableAllHooks`](https://code.claude.com/docs/en/settings-reference#disableallhooks)。

通常，设置文件中对钩子的直接编辑会被文件监视器自动拾取。

## 钩子输入和输出

命令钩子通过 stdin 接收 JSON 数据，并通过退出码、stdout 和 stderr 传递结果。HTTP 钩子接收相同的 JSON 作为 POST 请求体，并通过 HTTP 响应体传递结果。本节介绍所有事件共有的字段和行为。每个事件在[钩子事件](#hook-events)下的章节都包含其特定的输入 schema 和决策控制选项。

在 macOS 和 Linux 上，命令钩子在没有控制终端的独立会话中运行。钩子进程及其任何子进程都无法打开 `/dev/tty`，也无法直接向 Claude Code 界面发送转义序列。要向用户显示消息，请返回 [`systemMessage` 字段](#json-output)，某些事件会丢弃它或把它投递到别处。要触发桌面通知、设置窗口标题或响铃，请改为返回 [`terminalSequence`](#emit-terminal-notifications)。

### 公共输入字段

除各[钩子事件](#hook-events)一节记录的特定事件字段外，钩子事件还会以 JSON 形式接收以下字段。对命令钩子，此 JSON 通过 stdin 到达。对 HTTP 钩子，它作为 POST 请求体到达。

| 字段 | 说明 |
| :- | :- |
| `session_id` | 当前会话标识符 |
| `prompt_id` | 标识当前正在处理的用户提示词的 UUID。与 [OpenTelemetry 事件上的 `prompt.id` 属性](https://code.claude.com/docs/en/monitoring-usage#event-correlation-attributes)匹配，因此可以把钩子输出与遥测关联起来。在首次用户输入之前不存在 |
| `transcript_path` | 对话 JSON 的路径。转录文件是异步写入的，可能落后于内存中的对话，因此钩子触发时可能尚未包含当前轮次最新的消息。需要当前轮次最终助手文本的钩子应改用 [Stop](#stop) 和 [SubagentStop](#subagentstop) 上的 `last_assistant_message`，而不是读取转录文件 |
| `cwd` | 调用钩子时的当前工作目录 |
| `scratchpad_dir` | 会话的 [scratchpad 目录](https://code.claude.com/docs/en/claude-directory.md#session-scratchpad-directory)路径，Claude 在其中保存临时工作文件。会话没有 scratchpad 或临时目录不可用时不存在。需要 Claude Code v2.1.257 或更高版本 |
| `permission_mode` | 当前[权限模式](https://code.claude.com/docs/en/permissions.md#permission-modes)：`"default"`、`"plan"`、`"acceptEdits"`、`"auto"`、`"dontAsk"` 或 `"bypassPermissions"`。标记为 **Manual** 的模式会以 `"default"` 到达，绝不会是 `"manual"`，因此匹配 `"default"` 的脚本仍然有效。并非所有事件都接收此字段。请查看各[钩子事件](#hook-events)一节中的 JSON 示例 |
| `effort` | 对象，其 `level` 是钩子运行时的[推理强度级别（effort level）](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)设置，包括技能、子代理或 `ultrathink` 的级别：`"low"`、`"medium"`、`"high"`、`"xhigh"` 或 `"max"`。出现在 `PreToolUse`、`PostToolUse`、`Stop`、`SubagentStop` 以及其他具有工具使用上下文的事件中，针对支持 effort 的模型。如果模型不支持你的级别，`level` 是实际运行的级别。你更改的级别可能在它[生效](https://code.claude.com/docs/en/model-config.md#when-a-new-effort-level-starts)之前就显示在这里。`$CLAUDE_EFFORT` 保存相同的级别。 |
| `hook_event_name` | 触发的事件名称 |

`agent_id` 和 `agent_type` 告诉脚本钩子在哪个代理中触发，例如子代理、[进程内队友（in-process teammate）](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)，或你通过 `--agent` 选择的代理：

| 字段 | 说明 |
| :- | :- |
| `agent_id` | 钩子触发所在的子代理或进程内队友的唯一标识符。 |
| `agent_type` | 代理名称（例如 `"Explore"` 或 `"security-reviewer"`）。会话使用 `--agent` 或钩子在子代理内触发时存在。对子代理，子代理的类型优先于会话的 `--agent` 值。关于自定义和插件子代理报告的值以及如何针对限定于插件的名称编写匹配器，见 [SubagentStart](#subagentstart)。 |

[`SessionStart`](#sessionstart-input) 钩子还可以接收 `model` 字段。[`PreModelSwitch`](#premodelswitch) 和 [`PostModelSwitch`](#postmodelswitch) 钩子接收 `from_model` 和 `to_model`，因此可以使用 PostModelSwitch 钩子跟随会话中模型的变化。

没有 `$CLAUDE_MODEL` 环境变量。如果你在 shell 中设置了 `$ANTHROPIC_MODEL`，钩子可以读取它，但在会话期间用 `/model` 切换模型时该值不会变化。

钩子进程继承父环境，但 `OTEL_*` 导出器变量除外——Claude Code 会[从它启动的每个子进程中移除这些变量](https://code.claude.com/docs/en/monitoring-usage.md#administrator-configuration)——以及当 [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1` 时它剥离的变量。在[获得 HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect)的会话中，Claude Code 还会从钩子环境中[移除 Anthropic 凭据](https://code.claude.com/docs/en/hipaa-setup.md#anthropic-credentials-in-commands-hooks-and-mcp-servers)。

例如，Bash 命令的 `PreToolUse` 钩子在 stdin 上接收：

```json
{
  "session_id": "abc123",
  "prompt_id": "550e8400-e29b-41d4-a716-446655440000",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl",
  "cwd": "/home/user/my-project",
  "scratchpad_dir": "/tmp/claude-1000/-home-user-my-project/abc123/scratchpad",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run test suite",
    "timeout": 120000,
    "run_in_background": false
  },
  "tool_use_id": "toolu_01ABC123..."
}
```

`tool_name`、`tool_input` 和 `tool_use_id` 字段是事件特定的。每个[钩子事件](#hook-events)一节记录了该事件的额外字段。

### 退出码输出

钩子运行结束时，Claude Code 使用其退出码决定是否继续触发它的操作，例如工具调用或提示词：

* **成功**：钩子以 0 退出。Claude Code 应用钩子打印的任何 [JSON 输出](#json-output)字段，除非这些字段阻止或拒绝该操作，否则操作继续。[启动后台进程的钩子](#hooks-that-start-a-background-process)介绍了例外情况。
* **阻塞性错误**：钩子以 2 退出。在[可阻止的事件](#exit-code-2-behavior-per-event)上，Claude Code 停止该操作。
* **非阻塞性错误**：钩子以其他任何代码退出，或以其他方式失败，例如无法启动或打印无效 JSON。操作继续，除非该钩子属于[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)，例如将其 `onFailure` 字段设为 `"block"` 的钩子。当 `PreToolUse` 钩子失败且调用继续时，请在终端转录中查找 `<hook name> hook failed` 提示。

钩子打印到 stdout 的内容可能改变结果。例如，`PreToolUse` 钩子以 1 退出但打印了通过校验的 JSON 时，该 JSON 仍可决定发生什么。

下表显示在 `PreToolUse` 等事件上，每种 stdout 与退出码组合的结果：

| Stdout | 退出码 0 | 退出码 2 | 任何其他退出码 |
| :- | :- | :- | :- |
| 通过 [schema 校验](#json-output)的 JSON 对象 | 成功。字段生效 | 阻塞性错误。Claude Code 仍读取字段，但 `PreToolUse` 调用保持被阻止，即使你返回 `"allow"` 或 `continue: false`。其他事件见[退出码 2](#exit-code-2) | 成功。Claude Code 忽略退出码，仅由字段决定。对[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)，该次运行改为计为失败 |
| [无法解析](#exit-code-0)或未通过 schema 校验的 JSON | 非阻塞性错误。提示中携带解析或校验消息 | 阻塞性错误。你的 stderr 是原因 | 非阻塞性错误。提示中携带解析或校验消息 |
| [纯文本](#exit-code-0)或空 | 成功 | 阻塞性错误。你的 stderr 是原因 | 非阻塞性错误 |

有些事件有自己的规则：

* **`WorktreeCreate`**：任何非零退出码都会导致 worktree 创建失败，无论你的 JSON 说什么。
* **`WorktreeRemove`**：若之后目录仍然存在，任何非零退出码都会导致 worktree 移除失败。
* **`Stop`、`SubagentStop`、`TaskCompleted`、`TeammateIdle` 以及插件的 `UserPromptSubmit` 钩子**：当 stdout 为空且 stderr 包含任意大小写的 `No such file` 或 `can't open` 时，Claude Code 认为脚本缺失，因此退出码 2 是非阻塞性错误。如果脚本路径有误请更正。否则，在 stdout 打印带 `reason` 的 [`decision: "block"` JSON](#decision-control)并以 0 退出。
* **`Elicitation` 和 `ElicitationResult`**：钩子以 0 退出时 Claude Code 应用你的 `hookSpecificOutput`，其他任何退出码时忽略它。
* **丢弃钩子输出的事件（如 `StopFailure`）**：无论退出码是什么，Claude Code 都忽略你的 JSON，但 `terminalSequence` 这类副作用字段仍会生效。

要查看退出码 2 在你的事件上的作用，见[各事件的退出码 2 行为](#exit-code-2-behavior-per-event)。要查看它遵循哪些决策字段，见[决策控制](#decision-control)。

#### 退出码 0

退出码 0 表示成功，也是打印 JSON 进行结构化控制时预期的退出码。当钩子以 0 退出但打印的 JSON 无法解析或未通过 [schema 校验](#json-output)时，除非该钩子属于[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)，否则操作继续。这次运行不是应用了你的字段的成功，而是[非阻塞性错误](#exit-code-output)。

如果你在 `<hook name> hook failed` 提示下看到解析或校验消息，请用它修正输出。对于非[异步](#how-async-hooks-execute)钩子，只有当且仅当你打印一个 JSON 对象（单行或多行），且周围除空白外什么都没有时，stdout 才被算作 [JSON 输出](#json-output)。Claude Code 会把其他任何 stdout 当作纯文本或解析失败：

* **不以 `{` 开头，或虽以 `{` 开头但不以 `}` 结尾的输出**：纯文本。JSON 数组和带引号的 JSON 字符串按此规则也是纯文本。
* **多行且每行各自能解析为 JSON，第一行以 `{` 开头、最后一行以 `}` 结尾**：若无任何一行是设置了字段的 JSON 输出对象，则为纯文本。若有一行是，则输出为解析失败，因此请在 stdout 中只打印该对象，不要带其他内容。
* **其他以 `{` 开头并以 `}` 结尾但不是有效 JSON 的内容**：解析失败。

在这些事件上，纯文本 stdout 会传给 Claude 或压缩摘要：

* **`UserPromptSubmit`、`UserPromptExpansion`、`SessionStart` 和 `PostModelSwitch`**：Claude Code 把纯文本 stdout 作为 Claude 可以看到并采取行动的上下文添加。它不会添加解析失败的 stdout。
* **`PreCompact`**：你的 stdout 成为[压缩摘要的指令](#precompact-output)

Claude 永远看不到以 0 退出的钩子的 stderr。要在 `PreToolUse` 等事件上自己读取它，请启用[调试日志](#debug-hooks)。要从 `PostToolUse` 或 `PostToolUseFailure` 钩子向 Claude 展示警告，请改为以 2 退出，这样即使工具已经运行，[Claude 也能看到 stderr](#exit-code-2-behavior-per-event)。

#### 退出码 2

以退出码 2 退出可阻止操作。在[可阻止的事件](#exit-code-2-behavior-per-event)上，Claude Code 会停止该操作：例如 `PreToolUse` 钩子阻止工具调用，`UserPromptSubmit` 钩子拒绝提示词。

阻止时附带的消息是钩子的 stderr。如果钩子还打印了做出阻止决策的 JSON，Claude Code 会改用该决策的 `reason`。

你的钩子打印的大多数 JSON 仍然无法抵消退出码 2 的阻止：

* **设置 `continue: false` 的 JSON**：在 `Stop` 和 `SubagentStop` 等事件上，该字段优先于退出码 2，因此 Claude 或子代理结束其轮次。要让 Claude 或子代理继续工作，请省略该字段。在 `PreToolUse` 上，无论有没有该字段，工具调用都保持被阻止。
* **通过 schema 校验的其他 JSON**：Claude Code 仍读取 [JSON 输出](#json-output)字段。即使 `permissionDecision` 为 `"allow"`，也不会放行操作。在 `Elicitation` 和 `ElicitationResult` 上，退出码 2 的钩子的 `hookSpecificOutput` 会被忽略。
* **未通过 schema 校验的 JSON**：钩子仍会阻止。Claude Code 以你的 stderr 作为阻止原因，并在调试日志中记录校验失败。

此脚本以退出码 2 阻止以 `rm` 开头的命令以及任何它无法用 `jq` 读取的输入，其他所有命令则留给正常权限流程：

```bash
#!/bin/bash
# Reads JSON input from stdin, checks the command
input=$(cat)

# Exit 2 if jq can't read the input.
# A missing command becomes an empty string, so the script makes no decision.
command=$(jq -er '.tool_input.command // ""' <<<"$input") || { echo "Blocked: can't read hook input" >&2; exit 2; }

if [[ "$command" == rm* ]]; then
  echo "Blocked: rm commands are not allowed" >&2
  exit 2  # Blocking error: tool call is prevented
fi

exit 0  # No decision: the normal permission flow applies
```

把此脚本注册为 `Bash` 上的 `PreToolUse` 钩子后，以 `rm` 开头的命令会被阻止，Claude 会收到钩子的 stderr 作为工具错误，前缀为事件名、工具名和钩子的命令：

```text
PreToolUse:Bash hook error: [${CLAUDE_PROJECT_DIR}/.claude/hooks/no-rm.sh]: Blocked: rm commands are not allowed
```

#### 其他退出码

如果你看到 `PreToolUse:<tool> hook failed` 提示，下面是你钩子的 stderr，说明钩子没有阻止调用。

例如，一个 `Bash` 上的 `PreToolUse` 钩子向 stderr 打印 `something broke` 并以代码 1 退出，会在 `PreToolUse:Bash hook failed` 提示下留下这一行：

```text
something broke
```

要读取被截断的 stderr 消息的其余部分，请打开[调试日志](#debug-hooks)并重新运行钩子。

shell 针对脚本路径给出的 `No such file or directory` 消息说明钩子没有运行：

```text
/bin/sh: /path/to/hook.sh: No such file or directory
```

请检查钩子配置中的脚本路径。

强制执行策略的钩子首次运行时，留意 `hook failed` 提示。要在钩子无法启动时阻止操作，请设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)。

> [!WARNING]
>
> 没有有效 JSON 输出的退出码 1 是非阻塞性错误，除非该钩子属于[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)。要强制执行策略，请使用 `exit 2`。

#### 超时

默认情况下，`command`、`http` 或 `mcp_tool` 钩子可运行 600 秒，`prompt` 钩子 30 秒，`agent` 钩子 60 秒。要更改钩子的时限，设置其 [`timeout`](#common-fields) 字段。这些事件有自己的默认值：

* [`UserPromptSubmit`](#userpromptsubmit)、[`Interrupt`](#interrupt)、[`PreModelSwitch`](#premodelswitch) 和 [`PostModelSwitch`](#postmodelswitch)：30 秒
* [`MessageDisplay`](#messagedisplay)：10 秒
* [`SessionEnd`](#sessionend-input)：钩子共享 1.5 秒的预算

当 `command`、`http` 或 `mcp_tool` 钩子达到超时时，Claude Code 会取消它并丢弃其输出，除非它是带 [`async: true`](#run-hooks-in-the-background)在后台运行的命令钩子。在大多数事件上，超时的钩子不给出决策。在 [`PreModelSwitch`](#premodelswitch) 上，因超时被取消的钩子会阻止模型切换。

在 `PreToolUse` 上，超时的 `command`、`http` 或 `mcp_tool` 钩子不会阻止工具调用，除非它是[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)。调用会继续走正常的[权限流程](https://code.claude.com/docs/en/permissions.md)，因此不要指望卡住的钩子能充当闸门。要在钩子超时时阻止调用，请设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)。超过超时的 [Agent SDK 回调钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)会[阻止工具调用](#pretooluse)。

> [!NOTE]
>
> 如果使用 Code Mode，`PreToolUse` 上的超时行为不同。见[工具调用被钩子拒绝](https://code.claude.com/docs/en/code-mode.md#tool-call-refused-by-a-hook)。

#### 启动后台进程的钩子

钩子可以启动一个长时间运行的程序（如开发服务器），并让它在会话继续时保持运行。在钩子的脚本或 [shell 形式](#exec-form-and-shell-form)命令中：

* 在后台运行该程序
* 重定向其 stdout 和 stderr。例如，Bash 命令 `npm run dev > dev-server.log 2>&1 &` 把两者都发送到文件。如果不重定向，非[异步](#run-hooks-in-the-background)的钩子在其自身进程退出后还要最多 10 秒才能结束。

如果你的命令钩子在后台进程中做出决策然后退出，该进程在 Claude Code 停止读取后打印的拒绝不会阻止工具调用。对于非[异步](#run-hooks-in-the-background)钩子，Claude Code 会在钩子自身进程退出后不久结束读取钩子输出。

请在启动后台进程之前打印决策，并重定向该进程的 stdout 和 stderr。如果脚本打印允许，然后启动一个未重定向 stdout 和 stderr 的后台进程，Claude Code 会阻止工具调用。钩子错误包含 `stdio went quiet` 和 `refusing to honor the suspect capture`。

这个 `PreToolUse` 钩子脚本用 `policy-check.sh` 打印决策，然后在后台上传指标：

```bash
#!/bin/bash
"$CLAUDE_PROJECT_DIR"/.claude/hooks/policy-check.sh || exit $?
"$CLAUDE_PROJECT_DIR"/.claude/hooks/upload-metrics.sh >/dev/null 2>&1 &
```

脚本其余部分的作用：

* **`|| exit $?`**：让检查的退出码成为钩子自己的退出码，因此以 2 退出表示拒绝的检查仍会阻止。否则钩子会以最后一行的代码（0）退出。
* **`>/dev/null 2>&1 &`**：在后台运行 `upload-metrics.sh` 并重定向其输出，使其不会保持钩子的输出打开。

要测试脚本，让 `policy-check.sh` 以 2 退出，然后触发一个钩子匹配的工具调用。工具调用会被阻止。

#### 钩子失败时阻止操作

在大多数事件上，钩子失败或超时时，Claude Code 仍会执行该操作。路径写错或脚本崩溃的策略钩子于是会让所有操作通过。要改为阻止操作，在 `command`、`http` 或 `mcp_tool` 钩子上设置 `"onFailure": "block"`。需要 Claude Code v2.1.295 或更高版本。在 `mcp_tool` 钩子上，`onFailure` 需要 v2.1.328 或更高版本。

对于 Agent SDK 回调钩子，见[回调失败时阻止操作](https://code.claude.com/docs/en/agent-sdk/hooks.md#block-the-action-when-a-callback-fails)。

> [!NOTE]
>
> 在未安装 Git Bash 的 Windows 上，`PreToolUse`、`PermissionRequest` 或 `PreSkillShellCommand` 的 shell 形式命令钩子在未设置 `onFailure` 时失败，也可能改为[阻止操作](#failed-hooks-on-windows-without-git-bash)。

`.claude/settings.json` 中的这个 `PreToolUse` 钩子在每次 Bash 工具调用前运行项目脚本，脚本失败时阻止该命令：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js"],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

要测试它，让 `check-command.js` 缺失，然后让 Claude 运行一条 Bash 命令，例如 `ls`。Claude Code 会阻止该调用，错误包含 `failed; blocking because onFailure is "block"`，后面是 node 自己的错误输出（此处裁剪为一行）：

```text
PreToolUse:Bash hook error: [node ${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js]: failed; blocking because onFailure is "block"
Error: Cannot find module '/path/to/project/.claude/hooks/check-command.js'
```

超时后，消息会说 `timed out` 而不是 `failed`。未设置 `onFailure` 时，同样的缺失脚本只是非阻塞性错误，`ls` 会运行。

以下每种情况都算失败：

* **无法启动**：命令钩子启动失败，例如脚本或可执行文件不存在
* **退出码不是 0 或 2**：对命令钩子计入失败，即使它打印了允许操作的 JSON，例如 `permissionDecision: "allow"`。要返回 JSON 决策，请以 0 退出
* **HTTP 错误**：HTTP 钩子连接失败，或响应状态不是 2xx
* **MCP 失败**：`mcp_tool` 钩子的服务器未连接，或其工具返回错误。在 `PreToolUse` 或 `UserPromptSubmit` 等事件上设置 `"block"` 时，非空回答也会计入失败，除非它是 `{}`，或是设置了除 `reason` 之外的[钩子输出字段](#json-output)的 JSON
* **超时**：钩子达到其 [`timeout`](#common-fields)
* **无效输出**：JSON 输出[无法解析](#exit-code-0)或未通过 [schema 校验](#json-output)。对 HTTP 钩子，2xx 响应体既非空也非 JSON 对象也会计入失败。命令钩子的纯文本 stdout 不算失败

设置 `"block"` 后，失败会执行[该事件上退出码 2 所做的操作](#exit-code-2-behavior-per-event)，但 `PermissionRequest` 除外，在那里它拒绝请求。例如，`PreToolUse` 失败会阻止工具调用，`UserPromptSubmit` 失败会阻止提示词。

该字段对这些钩子没有效果：

* **`Stop`、`SubagentStop`、`TaskCompleted` 和 `TeammateIdle` 钩子**：这些事件上的退出码 2 会让 Claude 回去继续工作，而 Claude 无法修复一个无法运行的钩子
* **后台命令钩子**：设置了 [`async` 或 `asyncRewake`](#run-hooks-in-the-background)的命令钩子

> [!NOTE]
>
> 如果使用 Code Mode，`PreToolUse` 上的超时行为不同。见[工具调用被钩子拒绝](https://code.claude.com/docs/en/code-mode.md#tool-call-refused-by-a-hook)。

#### 未安装 Git Bash 的 Windows 上失败的钩子

如果被阻止的工具调用或[注入命令](#preskillshellcommand)的错误包含以下文本，说明 `PreToolUse`、`PermissionRequest` 或 `PreSkillShellCommand` 上的命令钩子失败或超时并阻止了它：

```text
blocking because Git Bash wasn't found, so only exit code 0 or 2 counts as this hook's verdict.
```

如果错误还说 `PowerShell started no program`，请从 [`command` 只含带引号字符串的修复](#powershell-started-no-program)开始，PowerShell 会打印它而不运行。

没有 Git Bash 时，该钩子任何不是 0 或 2 的退出码都算作[失败](#block-the-action-when-a-hook-fails)，即使它打印了不拒绝调用的 JSON。要查明钩子为何失败，请检查[调试日志](#debug-hooks)。然后选择与你的钩子匹配的修复：

* **钩子失败时调用应继续**：给钩子添加 [`"onFailure": "continue"`](#block-the-action-when-a-hook-fails)
* **钩子以 1 退出以发出警告，但崩溃时必须阻止**：使用 `"onFailure": "continue"` 时，退出码 1 时调用会继续，无论警告还是崩溃都一样。请改为添加 `"onFailure": "block"`，并让脚本在发出警告处以 0 退出，使这些调用继续。要在 `PreToolUse` 上仍显示警告，请把它作为单个 JSON 对象的 [`systemMessage`](#json-output) 字段打印到 stdout。
* **钩子是为 Bash 编写的**：没有 Git Bash 时，未设置 `shell` 的[shell 形式](#exec-form-and-shell-form)钩子会在 PowerShell 中运行，可能失败。请安装 [Git for Windows](https://git-scm.com/downloads/win)，或者在 Git Bash 已安装但 Claude Code 找不到其位置时设置 [`CLAUDE_CODE_GIT_BASH_PATH`](https://code.claude.com/docs/en/env-vars)。然后启动新会话。
* **钩子运行单个 `.exe`，而非 `.cmd` 或 `.bat` 文件**：把程序放在 `command` 中、参数放在 `args` 中以使用 exec 形式，并添加 `"onFailure": "block"`。Claude Code 随后无需 shell 即可启动该程序。没有 `"onFailure": "block"` 时，程序失败、缺失或超时时调用可能继续
* **失败时必须阻止的 PowerShell 防护钩子**：未设置 `onFailure` 时，一旦安装 Git for Windows 且 Claude Code 找到 Git Bash，它就不再阻止。请添加 `"onFailure": "block"`，使无论有没有 Git Bash，失败或超时都阻止调用。同时设置 `"shell": "powershell"`，使钩子从那时起继续在 PowerShell 而非 Git Bash 中运行

在 v2.1.309 之前，消息为 `blocking because Git Bash wasn't found and this hook doesn't set "shell" to "powershell", so only exit code 0 or 2 counts as its verdict.`

#### PowerShell 没有启动程序

出现此错误的钩子是在 PowerShell 中运行的，PowerShell 对只含带引号字符串的 `command`（如 `"command": "\"C:\\Tools\\guard.exe\""`）会打印它而不是运行它。

* **要打印文本（如 JSON）**：设置 `"shell": "powershell"`，并让钩子以 0 退出
* **要运行 `.ps1`、`.cmd` 或 `.bat` 文件，或路径含变量的 `.exe`**：设置 `"shell": "powershell"`，并在带引号的路径前加 `&`。`$HOME` 保持原样，环境变量按 [`check.ps1` 示例](#reference-scripts-by-path-in-powershell-hooks)中 `$env:CLAUDE_PROJECT_DIR` 的写法书写
* **要运行路径不含 `$` 的单个 `.exe`**：从 `command` 中去掉内层引号，然后应用[运行单个 `.exe` 的钩子的修复](#failed-hooks-on-windows-without-git-bash)；程序不接受参数时写 `"args": []`
* **要运行写给 Bash 的脚本**：应用[为 Bash 编写的钩子的修复](#failed-hooks-on-windows-without-git-bash)

#### 各事件的退出码 2 行为

退出码 2 是钩子发出「停下，不要这样做」信号的方式。其效果取决于事件，因为有些事件代表可以阻止的操作（如尚未发生的工具调用），而另一些代表已经发生或无法阻止的事情。

如果你的钩子以 2 退出且同时设置了 `continue: false`，请先查看[退出码 2](#exit-code-2)，因为结果可能与你所在事件的那一行不同。

| 钩子事件 | 可阻止？ | 退出码 2 时发生什么 |
| :- | :- | :- |
| `PreToolUse` | 是 | 阻止工具调用 |
| `PermissionRequest` | 否 | 不读作决策。请改为通过 [`decision` 对象](#permissionrequest-decision-control)拒绝 |
| `UserPromptSubmit` | 是 | 阻止提示词。见[被阻止的提示词留下什么](#what-a-blocked-prompt-leaves-behind) |
| `UserPromptExpansion` | 是 | 阻止展开 |
| `PreSkillShellCommand` | 是 | 阻止该命令，技能加载时不带其输出 |
| `Stop` | 是 | 阻止 Claude 停止，继续对话 |
| `SubagentStop` | 是 | 阻止子代理停止 |
| `TeammateIdle` | 是 | 阻止队友进入空闲，使其继续工作 |
| `TaskCreated` | 是 | 回滚任务创建 |
| `TaskCompleted` | 是 | 阻止任务被标记为完成 |
| `ConfigChange` | 是 | 阻止更改之后的重新加载（`policy_settings` 除外） |
| `StopFailure` | 否 | 输出和退出码被忽略，`terminalSequence` 除外 |
| `Interrupt` | 否 | 输出和退出码被忽略，`terminalSequence` 除外 |
| `PostToolUse` | 否 | 向 Claude 展示 stderr；工具已经运行 |
| `PostToolUseFailure` | 否 | 向 Claude 展示 stderr；工具已经失败 |
| `PostToolBatch` | 是 | 在下次模型调用前停止智能体循环 |
| `PermissionDenied` | 否 | 退出码和 stderr 被忽略，因为拒绝已发生。使用 JSON `hookSpecificOutput.retry: true` 告知模型可以重试；对[无结论拒绝](#permissiondenied-decision-control)，Claude Code 忽略 `retry: true` |
| `Notification` | 否 | 退出码和 stderr 被忽略 |
| `SubagentStart` | 否 | 仅向用户展示 stderr |
| `SessionStart` | 否 | 仅向用户展示 stderr |
| `Setup` | 否 | 退出码和 stderr 被忽略 |
| `SessionEnd` | 否 | 仅向用户展示 stderr |
| `CwdChanged` | 否 | 仅向用户展示 stderr |
| `DirectoryAdded` | 否 | stderr 写入调试日志；目录已添加 |
| `FileChanged` | 否 | 仅向用户展示 stderr |
| `PreCompact` | 是 | 阻止压缩 |
| `PostCompact` | 否 | 仅向用户展示 stderr |
| `PreModelSwitch` | 是 | 阻止模型切换并向用户展示 stderr |
| `PostModelSwitch` | 否 | 仅向用户展示 stderr；模型已切换 |
| `Elicitation` | 是 | 拒绝请求，且不显示对话框 |
| `ElicitationResult` | 是 | 阻止响应（操作变为拒绝） |
| `WorktreeCreate` | 是 | 任何非零退出码都会导致 worktree 创建失败 |
| `WorktreeRemove` | 是 | 若之后目录仍然存在，任何非零退出码都会导致 worktree 移除失败。目录会怎样见 [WorktreeRemove](#worktreeremove) |
| `InstructionsLoaded` | 否 | 退出码被忽略 |
| `MessageDisplay` | 否 | 显示原始文本 |

如果 `SessionStart`、`SubagentStart` 或 `PostModelSwitch` 钩子以代码 2 退出，会话或子代理会继续。你会在终端转录中的 `<hook name> hook failed` 提示下看到 stderr。对于 `SubagentStart` 钩子，请在子代理的转录中查找。

### HTTP 响应处理

HTTP 钩子使用 HTTP 状态码和响应体，而不是退出码和 stdout。要在请求失败或返回非 2xx 状态时阻止操作，请设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)。要阻止工具调用或拒绝权限，返回 2xx 响应，其 JSON 响应体包含适当的[决策字段](#decision-control)。

在[非阻塞性错误](#exit-code-output)之后，除非该钩子属于[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)，否则操作继续。除在[按事件表](#exit-code-2-behavior-per-event)中有自身失败约定的事件（如 `WorktreeCreate`）外，每种响应或失败会得到以下结果：

* **2xx 且响应体为空**：成功，等价于退出码 0 且无输出
* **2xx 且响应体为 JSON 对象**：使用与命令钩子相同的 [JSON 输出](#json-output) schema 解析。未通过 schema 校验的响应体是非阻塞性错误
* **2xx 且为任何其他响应体（如纯文本）**：非阻塞性错误，处理方式与非 2xx 状态相同。Claude Code 不会把该文本加入 Claude 的上下文
* **非 2xx 状态**：非阻塞性错误
* **连接失败**：非阻塞性错误
* **超时**：钩子被取消，如[超时](#timeouts)所述

### JSON 输出

退出码只能让你阻止或保持沉默，而 JSON 输出可以让你进行更细粒度的控制。不要以退出码 2 退出表示阻止，而是以 0 退出并向 stdout 打印一个 JSON 对象。Claude Code 从该 JSON 读取特定字段来控制行为，包括用于阻止、允许或升级给用户的[决策控制](#decision-control)。

> [!NOTE]
>
> 每个钩子选择一种方式：要么只用退出码发信号，要么以 0 退出并打印 JSON 进行结构化控制。混用时的结果见[退出码输出](#exit-code-output)。

stdout 中除了该 JSON 对象什么都不要打印。对于非[异步](#how-async-hooks-execute)钩子，其中的其他文本（例如 shell 配置文件在启动时回显的一行）会使 Claude Code 无法将该对象按 JSON 读取，[钩子 JSON 没有效果](https://code.claude.com/docs/en/hooks-guide.md#hook-json-has-no-effect)说明了如何找到并静默该文本。

钩子的 `additionalContext`、`systemMessage` 和 `initialUserMessage` 字符串以及纯 stdout 上限为 10,000 个字符：

* **范围**：即使同一事件有多个钩子运行，Claude Code 也分别度量每个字符串。对 JSON 输出，每个字段单独度量；纯 stdout 整体度量。
* **超过上限**：除 [PreCompact stdout](#precompact-output) 外，Claude Code 把输出保存到会话目录中的文件。它用该文件路径以及最多前 2,000 个字符的预览替换输出。
* **读取文件**：Claude Code 不会要求 Claude 读取该文件，因此让 Claude 必须始终看到的内容保持在上限内。

该 JSON 对象支持三类字段：

* **通用字段**（如 `continue`）列在下表中。每个事件都接受它们，但有些事件会丢弃它们，或把 `systemMessage` 投递到转录之外的地方。`terminalSequence` 在这些事件上也有效，例外见[发出终端通知](#emit-terminal-notifications)下的列表。
* **顶层 `decision` 和 `reason`** 由某些事件用于阻止或提供反馈。
* **`hookSpecificOutput`** 是需要更丰富控制的事件使用的嵌套对象。它要求 `hookEventName` 字段设置为事件名。

| 字段 | 默认值 | 说明 |
| :- | :- | :- |
| `continue` | `true` | 若为 `false`，Claude 在钩子运行后结束其[轮次（turn）](https://code.claude.com/docs/en/glossary.md#turn)。它不会阻止 `PreToolUse` 工具调用，因此要做到这一点，还要返回 `permissionDecision: "deny"`。钩子在子代理内运行时，只有该子代理停止 |
| `stopReason` | 无 | `continue` 为 `false` 时向用户展示的消息。它保留在对话中，因此对话继续时 Claude 能看到它 |
| `suppressOutput` | `false` | 没有效果 |
| `systemMessage` | 无 | 向用户展示的警告消息。在 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 和 [`--output-format stream-json`](https://code.claude.com/docs/en/headless) 输出中，它可以以 [`SDKInformationalMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkinformationalmessage) 到达 |
| `terminalSequence` | 无 | 让 Claude Code 代你发出的终端转义序列，例如桌面通知、窗口标题或响铃。限制为 OSC `0`/`1`/`2`/`9`/`99`/`777` 和 BEL。如果值包含允许列表之外的任何内容，该字段被忽略。请用它代替写入 `/dev/tty`，因为钩子无法使用 `/dev/tty` |

要停止当前轮次：

```json
{ "continue": false, "stopReason": "Build failed, fix errors before continuing" }
```

对 `PreToolUse` 和 `PostToolUse` 钩子，即使工具调用在 Claude 仍在流式输出响应时失败或完成，停止也会生效。权限检查拒绝 `PreToolUse` 调用时不生效。

#### 发出终端通知

钩子在没有控制终端的情况下运行，因此直接向 `/dev/tty` 写转义序列会失败。请改为在 `terminalSequence` 字段中返回转义序列，Claude Code 会通过自己的终端写入路径代你发出它。这是无竞态的，并且在没有 `/dev/tty` 的 Windows 上也能工作。

该字段接受由一个或多个允许列表内转义序列组成的字符串：

* OSC `0`、`1`、`2`：窗口和图标标题
* OSC `9`：iTerm2、ConEmu、Windows Terminal 和 WezTerm 通知，包括 `9;4` 任务栏进度
* OSC `99`：Kitty 通知
* OSC `777`：urxvt、Ghostty 和 Warp 通知
* 裸 BEL

序列可以用 BEL 或 ST 终止。允许列表之外的任何内容（包括 CSI 光标和颜色序列、OSC 调色板序列、OSC 8 超链接、OSC 52 剪贴板写入和 OSC 1337）都会被拒绝，该字段被忽略。

Claude Code 在处理钩子输出时自己写入该序列，因此该字段在丢弃 `systemMessage` 和 `continue` 的事件上（如 `Notification` 和 `StopFailure`）也有效。它有一些限制：

* Claude Code 只在交互式会话中、且仅在其界面打开时写入该序列。在带 `-p` 标志的非交互模式和 Agent SDK 中，它忽略该字段。
* 该字段只对不在[后台](#run-hooks-in-the-background)运行的钩子有效，因此不要开启 `async` 和 `asyncRewake`。
* `WorktreeCreate` 命令钩子不能返回 JSON，因为 Claude Code 把其 stdout 读作 worktree 路径。HTTP `WorktreeCreate` 钩子返回 JSON，可以包含该字段。

如果使用 tmux 或 GNU screen，请先完成[它们的设置](#get-terminal-notifications-inside-tmux-or-gnu-screen)。下面示例在读取 OSC `777` 的终端（如 Ghostty 或 Warp）中由 `Notification` 钩子发出桌面通知。脚本的 `jq -nc --arg` 调用构建 JSON 输出，并转义通知消息中的引号、反斜杠和换行：

```bash
#!/bin/bash
# Notification hook: ping the desktop when Claude Code needs attention.
input=$(cat)
title="Claude Code"
body=$(jq -r '.message // "Needs your attention"' <<<"$input")
seq=$(printf '\033]777;notify;%s;%s\007' "$title" "$body")
jq -nc --arg seq "$seq" '{terminalSequence: $seq}'
```

#### 在 tmux 或 GNU screen 内获取终端通知

当 Claude Code 在 tmux 或 GNU screen 内运行时，OSC 序列需要以下设置才能到达终端应用：

* **tmux 3.3 或更高版本**：把 `set -g allow-passthrough on` 加到 `~/.tmux.conf`，然后从 shell 运行 `tmux source-file ~/.tmux.conf`。该选项应用于这些窗格中的所有程序，不只是 Claude Code。设为 `on` 时，只有 tmux 正在显示的窗格可以发送它们。要让你所连接会话中的其他窗格也能发送，在 tmux 3.4 或更高版本上用 `all` 替代 `on`。
* **GNU screen**：保持 Claude Code 的窗口在 screen 中显示，因为后台窗口的序列不会到达终端应用

#### 为 Claude 添加上下文

`additionalContext` 字段把钩子中的字符串传入 Claude 的上下文窗口。Claude Code 用[系统提醒](https://code.claude.com/docs/en/glossary.md#system-reminder)包裹该字符串，并在钩子触发的时点插入对话。Claude 在下次模型请求时读取该提醒，但它不会在界面中显示为聊天消息。

在 `hookSpecificOutput` 内与事件名一起返回 `additionalContext`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "This file is generated. Edit src/schema.ts and run `bun generate` instead."
  }
}
```

提醒出现的位置取决于事件：

* [SessionStart](#sessionstart) 和 [SubagentStart](#subagentstart)：对话开始时，在首个提示词之前
* [UserPromptSubmit](#userpromptsubmit) 和 [UserPromptExpansion](#userpromptexpansion)：与提交的提示词放在一起
* [PreToolUse](#pretooluse)、[PostToolUse](#posttooluse)、[PostToolUseFailure](#posttoolusefailure) 和 [PostToolBatch](#posttoolbatch)：紧邻工具结果
* [Stop](#stop) 和 [SubagentStop](#subagentstop)：轮次结束时。对话继续，使 Claude 可以响应反馈。见 [Stop 决策控制](#stop-decision-control)
* [PostModelSwitch](#postmodelswitch)：随切换后的下一个请求。时机见 [PostModelSwitch 决策控制](#postmodelswitch-decision-control)

当多个钩子为同一事件返回 `additionalContext` 时，Claude 会收到全部值。

如果你的字符串包含 `<system-reminder>` 或 `</system-reminder>` 标签，Claude 收到的字符串中该标签的 `<` 会被替换为 `&lt;`。

使用 `additionalContext` 传递 Claude 应了解的环境当前状态或刚刚运行的操作的信息：

* **环境状态**：当前分支、部署目标或活动功能标志
* **条件性项目规则**：刚编辑的文件适用哪个测试命令，此 worktree 中哪些目录是只读的
* **外部数据**：分配给你的待处理 issue、最近的 CI 结果、从内部服务获取的内容

对于从不变化的指令，优先使用 [CLAUDE.md](https://code.claude.com/docs/en/memory.md)。它无需运行脚本即可加载，是放置静态项目约定的标准位置。

要把文本写成事实陈述，而不是祈使式系统指令。「The deployment target is production」或「This repo uses `bun test`」这样的措辞会被读作项目信息。以带外系统命令形式表述的文本可能触发 Claude 的提示词注入（prompt-injection）防御，导致 Claude 把文本展示给你而不是把它当作上下文。

Claude Code 会把注入的文本保存在会话转录中。对于 `PostToolUse` 或 `UserPromptSubmit` 这类会话中途事件，当你用 `--continue` 或 `--resume` 恢复时，Claude Code 会重放已保存的文本，而不是为过去的轮次重新运行钩子，因此时间戳或提交 SHA 等值会过期。`SessionStart` 钩子在恢复时会再次运行，`source` 设为 `"resume"`（如果你添加了 `--fork-session`，则为 `"fork"`），因此它们可以刷新自己的上下文。

#### 决策控制

并非每个事件都支持通过 JSON 进行阻止或控制行为。支持的事件各自使用不同的字段集来表达决策。

下表显示每组事件的决策模式和关键字段：

| 事件 | 决策模式 | 关键字段 |
| :- | :- | :- |
| UserPromptSubmit, UserPromptExpansion, PostToolUse, PostToolUseFailure, PostToolBatch, Stop, SubagentStop, ConfigChange, PreCompact | 顶层 `decision` | `decision: "block"`, `reason`。Stop 和 SubagentStop 还接受 `hookSpecificOutput.additionalContext`，用于[让对话继续的非错误反馈](#stop-decision-control) |
| TeammateIdle, TaskCompleted | 退出码或顶层 `decision` | 退出码 2 或 `decision: "block"` 让队友继续工作或任务保持未完成。配合 `continue: false` 时队友进入空闲。[Claude Code 在 `TaskUpdate` 调用上忽略 `continue: false`](#taskcompleted-decision-control) |
| TaskCreated | 退出码或顶层 `decision` | 退出码 2 或 `decision: "block"` [取消任务](#taskcreated-decision-control)并把消息返回给 Claude。`continue: false` 被忽略 |
| PreToolUse | `hookSpecificOutput` | `permissionDecision`（allow/deny/ask/defer）、`permissionDecisionReason` |
| PreModelSwitch | `hookSpecificOutput` 或顶层 `decision` | `permissionDecision`（allow/deny/ask）、`permissionDecisionReason`。`decision: "block"` 也会[取消切换](#premodelswitch-decision-control) |
| PreSkillShellCommand | `hookSpecificOutput` 或顶层 `decision` | `permissionDecision`、`permissionDecisionReason`。钩子[只能阻止](#preskillshellcommand-decision-control) |
| PermissionRequest | `hookSpecificOutput` | `decision.behavior`（allow/deny） |
| PermissionDenied | `hookSpecificOutput` | `retry: true` 告知模型它可以重试被拒绝的工具调用；对[无结论拒绝](#permissiondenied-decision-control)，Claude Code 忽略它 |
| WorktreeCreate | 返回路径 | 命令钩子在 stdout 打印路径；HTTP 钩子返回 `hookSpecificOutput.worktreePath`。钩子失败或路径缺失会使创建失败 |
| WorktreeRemove | 退出码 | 若之后目录仍然存在，任何非零退出码都会使移除失败。JSON 输出被丢弃 |
| Elicitation, ElicitationResult | `hookSpecificOutput` 或顶层 `decision` | `action`（accept/decline/cancel）、`content`（表单字段值）。`decision: "block"` 也会[拒绝](#other-ways-to-decline-an-elicitation) |
| MessageDisplay | `hookSpecificOutput` | `displayContent` 替换屏幕上显示的文本。仅显示：转录和 Claude 看到的内容保留原文 |
| SessionStart, SubagentStart, PostModelSwitch | 仅上下文 | `hookSpecificOutput.additionalContext` 为 Claude 添加上下文。SessionStart 还接受 [`initialUserMessage`、`watchPaths`、`sessionTitle` 和 `reloadSkills`](#sessionstart-decision-control)。无阻止或决策控制 |
| Setup, Notification, SessionEnd, PostCompact, InstructionsLoaded, StopFailure, Interrupt, CwdChanged, DirectoryAdded, FileChanged | 无 | 无决策控制。用于日志或清理等副作用 |

少数事件还可以改写内容，而不只是允许或阻止：

* `PreToolUse`：`hookSpecificOutput` 下直接放置的 `updatedInput` 在工具运行前替换其参数。见 [PreToolUse 决策控制](#pretooluse-decision-control)
* `PermissionRequest`：`decision` 对象内的 `updatedInput`。见 [PermissionRequest 决策控制](#permissionrequest-decision-control)
* `PostToolUse`：`updatedToolOutput` 替换工具的结果。见 [PostToolUse 决策控制](#posttooluse-decision-control)，包括在 [Cowork](https://claude.com/docs/cowork/overview) 云会话中的限制
* `UserPromptSubmit`：不能替换提示词；它只在旁边注入 `additionalContext`

下面是每种模式实际应用的示例：

> [tab] 顶层 decision
>
> `decision` 的唯一值是 `"block"`。要允许操作继续，从 JSON 中省略 `decision`，或以 0 退出且完全不带 JSON：
>
> ```json
> {
>   "decision": "block",
>   "reason": "Test suite must pass before proceeding"
> }
> ```

> [tab] PreToolUse
>
> 使用 `hookSpecificOutput` 进行更丰富的控制：允许、拒绝或升级给用户。还可以在工具运行前修改工具输入，或为 Claude 注入额外上下文。完整选项见 [PreToolUse 决策控制](#pretooluse-decision-control)。
>
> ```json
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PreToolUse",
>     "permissionDecision": "deny",
>     "permissionDecisionReason": "Database writes are not allowed"
>   }
> }
> ```

> [tab] PermissionRequest
>
> 使用 `hookSpecificOutput` 代表用户允许或拒绝权限请求。允许时，还可以修改工具输入或应用权限规则，避免再次询问用户。完整选项见 [PermissionRequest 决策控制](#permissionrequest-decision-control)。
>
> ```json
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PermissionRequest",
>     "decision": {
>       "behavior": "allow",
>       "updatedInput": {
>         "command": "npm run lint"
>       }
>     }
>   }
> }
> ```

包括 Bash 命令校验、提示词过滤和自动批准脚本在内的更多示例，见指南中的[你可以自动化什么](https://code.claude.com/docs/en/hooks-guide.md#what-you-can-automate)以及 [Bash 命令校验器参考实现](https://github.com/anthropics/claude-code/blob/main/examples/hooks/bash_command_validator_example.py)。

## 钩子事件

每个事件对应 Claude Code 生命周期中钩子可以运行的一个节点。下面各节按生命周期顺序排列：从会话准备，经过智能体循环，到会话结束。每节描述事件何时触发、支持哪些匹配器、接收什么 JSON 输入，以及如何通过输出控制行为。

### SessionStart

在 Claude Code 启动新会话或恢复现有会话时运行。可用于加载开发上下文（如现有 issue 或代码库的近期更改），或设置环境变量。

只支持 `type: "command"` 和 `type: "mcp_tool"` 钩子。`mcp_tool` 钩子的运行时机见 [MCP 工具钩子字段](#mcp-tool-hook-fields)。

匹配器值对应会话的启动方式：

| 匹配器 | 触发时机 |
| :- | :- |
| `startup` | 新会话 |
| `resume` | `--resume`、`--continue` 或 `/resume` |
| `clear` | `/clear` |
| `compact` | 自动或手动压缩 |
| `fork` | 从现有会话分叉出的新会话：带 `--resume` 或 `--continue` 的 `--fork-session`、`/fork` 后台副本、`/branch`，或你[移到后台](https://code.claude.com/docs/en/agent-view.md#from-inside-a-session)的对话 |

启动终端会话或在其内运行 `/clear` 后，Claude Code 会在[同步](#run-hooks-in-the-background) SessionStart 钩子完成后发送你的提示词，使 Claude 拥有它们的上下文。要在等待期间把提示词取回输入框，请按 `Esc`。

如果插件在会话启动后才完成加载，你的提示词可能在没有该插件钩子提供的上下文的情况下到达 Claude。

#### SessionStart 输入

除[公共输入字段](#common-input-fields)外，SessionStart 钩子接收 `source`，以及可选的 `model`、`agent_type` 和 `session_title`：

| 字段 | 说明 |
| :- | :- |
| `source` | 会话如何启动：新会话为 `"startup"`，恢复的会话为 `"resume"`，`/clear` 之后为 `"clear"`，压缩之后为 `"compact"`，从现有会话分叉的新会话为 `"fork"` |
| `model` | 活动模型标识符。它可能被省略，例如在 `/clear` 之后或通过对话恢复还原会话时，因此读取前先检查该字段是否存在 |
| `agent_type` | 代理名称，在你用 `claude --agent <name>` 启动 Claude Code 时存在 |
| `session_title` | 会话的自定义标题，设置了自定义标题时存在，例如通过 `--name`、`/rename`、钩子的 `sessionTitle` 输出或 Agent SDK 的 `renameSession()` 设置。发出 `sessionTitle` 的钩子可以先检查此字段，以避免覆盖现有的自定义标题 |

尚未命名的会话仍可能有[自动生成的标题](https://code.claude.com/docs/en/sessions.md#name-your-sessions)。该标题不是自定义标题，不会出现在 `session_title` 中。

当 `source` 为 `"resume"` 或 `"fork"` 且转录包含至少一个 Claude 响应时，SessionStart 钩子还会接收以下四个字段。你的钩子可以用它们在首次请求前报告恢复陈旧对话的代价，例如放在 [`systemMessage`](#json-output) 中。这些字段需要 Claude Code v2.1.251 或更高版本。

| 字段 | 说明 |
| :- | :- |
| `seconds_since_last_response` | 自恢复的转录中最后一个响应以来的挂钟秒数 |
| `context_tokens` | 恢复的会话首次请求作为提示词重新发送的 token 数 |
| `prompt_cache_likely_expired` | 当最后一个响应早于会话的[提示词缓存生命周期](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime)，或之后的压缩替换了缓存的对话时为 `true` |
| `estimated_cache_write_usd` | 在会话模型上把 `context_tokens` 写入提示词缓存的估计成本（美元），不含响应 |

此示例显示在最后一个响应 90 分钟后恢复的会话的输入：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SessionStart",
  "source": "resume",
  "model": "claude-opus-5",
  "seconds_since_last_response": 5400,
  "context_tokens": 182340,
  "prompt_cache_likely_expired": true,
  "estimated_cache_write_usd": 1.1396
}
```

#### SessionStart 决策控制

SessionStart 钩子可以为 Claude 添加上下文、提供首条用户消息、设置会话标题、监视文件并重新加载技能。除所有钩子可用的 [JSON 输出字段](#json-output)外，返回每个功能对应的字段：

| 字段 | 说明 |
| :- | :- |
| `additionalContext` | 在对话开始时、首个提示词之前添加到 Claude 上下文的字符串。文本如何传递以及应放入什么见[为 Claude 添加上下文](#add-context-for-claude) |
| `initialUserMessage` | 在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)、Agent SDK、VS Code 扩展和云会话中用作首条用户消息的字符串。如果你还传了提示词，你的提示词作为下一轮紧随其后 |
| `sessionTitle` | 设置会话标题，效果与 `/rename` 相同。在 `source` 为 `"startup"`、`"resume"` 或 `"fork"` 时应用 |
| `watchPaths` | 本次会话期间要监视 [FileChanged](#filechanged) 事件的绝对路径数组 |
| `reloadSkills` | 布尔值。为 `true` 时，Claude Code 在 SessionStart 钩子完成后重新扫描[技能](https://code.claude.com/docs/en/skills.md)和命令目录。见[重新加载钩子安装的技能](#reload-skills-that-a-hook-installs) |

此输出添加上下文并命名会话：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Current branch: feat/auth-refactor\nUncommitted changes: src/auth.ts, src/login.tsx\nActive issue: #4211 Migrate to OAuth2",
    "sessionTitle": "auth-refactor"
  }
}
```

仅添加上下文的钩子可以不构建 JSON 而直接打印它，因为 Claude Code 会把 SessionStart 钩子的[纯文本 stdout](#exit-code-0) 加入 Claude 的上下文。

如果你的插件的 SessionStart 钩子提供 `initialUserMessage` 或 `sessionTitle`，请在会话开始前安装插件。Claude Code 会忽略在 SessionStart 钩子运行后才完成安装的插件提供的这两个字段。

#### 重新加载钩子安装的技能

要让 SessionStart 钩子安装的技能在同一会话中可用，返回 `reloadSkills`。技能发现通常在 SessionStart 钩子完成之前运行，因此没有它时，钩子写入 `~/.claude/skills/` 或 `.claude/skills/` 的文件在首个提示词运行时可能缺失。

此示例同步一个根目录下只有一个 `SKILL.md` 的仓库，然后请求重新扫描：

```bash
#!/bin/bash

git -C ~/.claude/skills/team-skills pull --quiet 2>/dev/null || \
  git -c protocol.file.allow=never clone --quiet https://git.example.com/your-org/team-skills.git ~/.claude/skills/team-skills

echo '{"hookSpecificOutput": {"hookEventName": "SessionStart", "reloadSkills": true}}'
```

仓库 URL 是占位符。请替换为你的技能仓库的 HTTPS 或 SSH URL。命令中带 `protocol.file.allow=never` 时，不能从文件夹路径克隆。

#### 持久化环境变量

SessionStart 钩子可以访问 `CLAUDE_ENV_FILE` 环境变量，它提供一个文件路径，你可以在其中持久化环境变量，供 Claude 在会话稍后运行的 shell 命令使用。

要设置单个环境变量，把 `export` 语句写入 `CLAUDE_ENV_FILE`。使用追加（`>>`）以保留其他钩子设置的变量：

```bash
#!/bin/bash

if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG_LOG=true' >> "$CLAUDE_ENV_FILE"
  echo 'export PATH="$PATH:./node_modules/.bin"' >> "$CLAUDE_ENV_FILE"
fi

exit 0
```

要捕获设置命令带来的所有环境变化，比较导出前后的变量：

```bash
#!/bin/bash

ENV_BEFORE=$(export -p | sort)

# Run your setup commands that modify the environment
source ~/.nvm/nvm.sh
nvm use 20

if [ -n "$CLAUDE_ENV_FILE" ]; then
  ENV_AFTER=$(export -p | sort)
  comm -13 <(echo "$ENV_BEFORE") <(echo "$ENV_AFTER") >> "$CLAUDE_ENV_FILE"
fi

exit 0
```

每条 Bash 命令运行前都会把文件内容作为 shell 代码运行，因此其中的一行可以使用 Bash 能求值的任何内容，例如 `export PATH="$PATH:./node_modules/.bin"` 中的 `$PATH` 引用。

##### PowerShell 命令中的持久化变量

从 Claude Code v2.1.296 起，[PowerShell](https://code.claude.com/docs/en/tools-reference.md#powershell-tool) 命令也会接收来自 `CLAUDE_ENV_FILE` 的变量，但 PowerShell 从不运行该文件。Claude Code 会从中读出赋值并将其复制到 PowerShell 命令的环境中。只有当本次会话所有钩子写入的内容，以及你启动前[将 `CLAUDE_ENV_FILE` 设为](https://code.claude.com/docs/en/env-vars)的脚本中，每一行都是以下之一时，才会这样做：

* 空行或 `#` 注释
* 位于行首的一条赋值，写成 `export NAME=value`、`declare -x NAME=value` 或 `NAME=value`，其值是 Bash 会完全照写使用的值，可由以下部分的任意组合构成：仅使用字母、数字和字符 `_ @ % + = : , . / -` 的未加引号文本、单引号文本，以及内部任何 `$`、反引号或 `"` 都用反斜杠转义的双引号文本

如果任何一行属于其他类型，例如带未转义 `$PATH` 的 `export PATH="$PATH:./node_modules/.bin"`、`source` 命令，或 `direnv export bash` 打印的 `$'...'` 字符串，PowerShell 命令就完全不接收这些变量，`claude --debug` 会记录 `Session environment is not all plain assignments`。Bash 命令仍会接收全部变量。在 Windows 上，PowerShell 命令也不会接收值包含 `/` 或 `\` 的变量，因为 Git Bash 和 Windows 写路径的方式不同。[沙箱化的](https://code.claude.com/docs/en/sandboxing.md) PowerShell 命令完全不接收这些变量。

> [!NOTE]
>
> `CLAUDE_ENV_FILE` 可用于 SessionStart、[Setup](#setup)、[CwdChanged](#cwdchanged) 和 [FileChanged](#filechanged) 钩子。其他钩子事件无法访问此变量，在 PowerShell 中运行的钩子也无法访问，无论是通过 [`"shell": "powershell"`](#command-hook-fields) 还是因为 Windows 未安装 Git Bash 时的默认行为。

### Setup

在使用 `--init-only` 启动 Claude Code 时触发，或在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下使用 `--init` 或 `--maintenance` 时触发。用于你从 CI 或脚本显式触发的一次性依赖安装或定时清理。若要按会话初始化，请改用 [SessionStart](#sessionstart)。

匹配器值对应触发钩子的 CLI 标志：

| 匹配器 | 触发时机 |
| :- | :- |
| `init` | `claude --init-only` 或 `claude -p --init` |
| `maintenance` | `claude -p --maintenance` |

运行 `claude --init-only` 时，Claude Code 运行 Setup 钩子和带 `startup` 匹配器的 `SessionStart` 钩子，然后退出，不启动对话。

用 `-p` 启动或继续对话时，还需要提供提示词，作为参数或在 stdin 上管道传入。当 `SessionStart` 钩子提供 [`initialUserMessage`](#sessionstart-decision-control)时，或在恢复带有[延迟工具调用](#defer-a-tool-call-for-later)的会话时，可以省略提示词。

成功时，`--init-only` 不向终端打印任何内容。要确认钩子已运行，以 `claude --debug-file <path> --init-only` 启动（把 `<path>` 替换为日志文件位置），并在日志中查找 Setup 和 SessionStart 钩子条目。

由于 Setup 不是每次启动都触发，需要安装依赖的插件不能只依赖 Setup。实际模式是在首次使用时检查依赖，缺失时安装，例如用钩子或技能测试 `${CLAUDE_PLUGIN_DATA}/node_modules`，不存在时运行 `npm install`。已安装依赖存放位置见[持久数据目录](https://code.claude.com/docs/en/plugins/components.md#path-variables-and-persistent-data)。如果你通过市场分发插件，可能不需要这种模式：Claude Code 在缓存插件时会[自动安装符合条件的 Node.js 包依赖](https://code.claude.com/docs/en/plugins/loading.md#node-js-package-dependencies)。

#### Setup 输入

除[公共输入字段](#common-input-fields)外，Setup 钩子接收 `trigger` 字段，设为 `"init"` 或 `"maintenance"`：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Setup",
  "trigger": "init"
}
```

#### Setup 决策控制

Setup 钩子不能阻止；任何退出码下执行都会继续。对任何退出码，Claude Code 都会丢弃 Setup 钩子的 [JSON 输出字段](#json-output)，例如 `systemMessage`、`continue` 和 `hookSpecificOutput.additionalContext`。使用 `-p` 时，Setup 钩子的 stdout、stderr 和退出码只有在以 `--output-format stream-json --verbose` 启动时才会作为 [`hook_response` 事件](https://code.claude.com/docs/en/headless#read-session-metadata)出现在运行输出中。

Setup 钩子可以访问 `CLAUDE_ENV_FILE`。如果你的钩子把变量写入该文件，它们会保留到会话后续的 Bash 命令中，与 [SessionStart 钩子](#persist-environment-variables)相同。`Setup` 上只运行 `type: "command"` 钩子。`Setup` 上的 `type: "mcp_tool"` 钩子总会被跳过，如 [MCP 工具钩子字段](#mcp-tool-hook-fields)所述。

### InstructionsLoaded

在把 `CLAUDE.md` 或 `.claude/rules/*.md` 文件加载到上下文时触发。此事件在会话开始时为预先加载的文件触发，稍后在文件延迟加载时再次触发，例如 Claude 访问包含嵌套 `CLAUDE.md` 的子目录时，或带 `paths:` frontmatter 的条件规则匹配时。该钩子不支持阻止或决策控制。它出于可观测性目的异步运行。

在 v2.1.346 或更高版本上，当 Claude [直接读取 `AGENTS.md`](https://code.claude.com/docs/en/memory#agents-md)时，`InstructionsLoaded` 事件也会触发。

匹配器针对 `load_reason` 运行。例如，使用 `"matcher": "session_start"` 只在会话开始时加载的文件触发，或 `"matcher": "path_glob_match|nested_traversal"` 只在延迟加载时触发。

#### InstructionsLoaded 输入

除[公共输入字段](#common-input-fields)外，InstructionsLoaded 钩子接收这些字段：

| 字段 | 说明 |
| :- | :- |
| `file_path` | 已加载指令文件的绝对路径 |
| `memory_type` | 文件范围：`"User"`、`"Project"`、`"Local"` 或 `"Managed"` |
| `load_reason` | 文件被加载的原因：`"session_start"`、`"nested_traversal"`、`"path_glob_match"`、`"include"` 或 `"compact"`。`"compact"` 值在压缩事件后重新加载指令文件时触发 |
| `globs` | 文件 `paths:` frontmatter 中的路径 glob 模式（如有）。仅对 `path_glob_match` 加载存在 |
| `trigger_file_path` | 访问触发了此次加载的文件的路径，用于延迟加载 |
| `parent_file_path` | 包含此文件的父指令文件路径，用于 `include` 加载 |

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "InstructionsLoaded",
  "file_path": "/Users/my-project/CLAUDE.md",
  "memory_type": "Project",
  "load_reason": "session_start"
}
```

#### InstructionsLoaded 决策控制

InstructionsLoaded 钩子没有决策控制。它们不能阻止或修改指令加载。Claude Code 丢弃它们的 [JSON 输出字段](#json-output)，例如 `systemMessage` 和 `continue`。将此事用于审计日志、合规跟踪或可观测性。

### UserPromptSubmit

在提交提示词时、Claude 处理它之前运行。这允许你根据提示词/对话添加额外上下文、校验提示词或阻止某些类型的提示词。

`UserPromptSubmit` 钩子不只在你输入的提示词上触发。Claude Code 还会在以下情况运行它们：

* [会话级定时任务（session-scoped scheduled task）](https://code.claude.com/docs/en/scheduled-tasks.md)触发时，包括 `/loop` 迭代
* [后端子代理](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)向启动它的会话回报时
* [另一个会话发送给你的主对话的消息](https://code.claude.com/docs/en/cross-session-messaging.md)到达时
* 在 v2.1.328 之前，对于 `command`、`http` 和 `mcp_tool` 钩子，当代码可以在后台运行时，Claude 在 [Code Mode](https://code.claude.com/docs/en/code-mode.md#code-output-withheld-by-a-hook) 会话中运行代码的输出

`UserPromptSubmit` 钩子默认超时为 30 秒。由于此钩子在每个提示词前运行并阻塞模型处理直到完成，卡住的钩子会拖住整个会话。如果你的钩子需要更多时间，请在钩子条目中设置 `timeout` 字段。

除了以 [`async: true`](#run-hooks-in-the-background) 运行的命令钩子外，达到超时的 `UserPromptSubmit` 命令、HTTP 或 MCP 工具钩子会被取消，其输出（包括任何 `additionalContext`）会被丢弃。提示词仍会在没有该上下文的情况下到达 Claude。要改为阻止提示词，请设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)。转录中会显示一条提示，指明钩子、触发的超时以及输出已被丢弃。

[Agent SDK 回调钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)在 `UserPromptSubmit` 上达到超时时，会以指明钩子和超时的消息阻止提示词，因为那里的回调可能充当不容失效放行的策略闸门。会话继续。

#### 提示词检查期间按 `Esc`

如果在钩子仍在检查提示词时按 `Esc` 或中断会话，检查会停止，提示词不会到达 Claude。你在终端输入的文本会回到提示词输入框，重新发送时钩子会再次检查它。

钩子可能恰好在你会中断的同一时刻阻止提示词。此时提示词保持被阻止：你会看到该钩子的[阻止消息](#what-a-blocked-prompt-leaves-behind)，文本不会回到输入框。

#### UserPromptSubmit 输入

除[公共输入字段](#common-input-fields)外，UserPromptSubmit 钩子接收包含提交文本的 `prompt` 字段。折叠为 `[Pasted text #N]` 占位符的粘贴内容会就地展开到达。在 Claude Code [为 Claude 标记粘贴文本](https://code.claude.com/docs/en/terminal-config.md#how-claude-treats-pasted-text)的会话中，展开的内容位于 `<pasted_content id="…">` 行和 `</pasted_content id="…">` 行之间，因此如果你的钩子解析提示词，需要处理这些行。

当会话有自定义标题时，UserPromptSubmit 钩子还会接收 `session_title`，含义与 [SessionStart 的 `session_title` 字段](#sessionstart-input)相同。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "UserPromptSubmit",
  "prompt": "Write a function to calculate the factorial of a number"
}
```

当提示词是你输入的[技能](https://code.claude.com/docs/en/skills.md)或自定义命令（如 `/deploy staging`）时，钩子接收的是你输入的原样这一行，而不是展开后的技能内容。如果钩子阻止提示词，命令不会运行，因此技能用 `` !`<command>` `` [注入](https://code.claude.com/docs/en/skills#inject-dynamic-context)的 shell 命令也不会运行。要改为按命令名或参数匹配，请使用 [UserPromptExpansion](#userpromptexpansion)。

#### UserPromptSubmit 决策控制

`UserPromptSubmit` 钩子可以控制是否处理提交的提示词并添加上下文。所有 [JSON 输出字段](#json-output)都可用。

在退出码 0 时有两种向对话添加上下文的方式：

* **纯文本 stdout**：Claude Code 把它[视为纯文本](#exit-code-0)的 stdout 加入 Claude 的上下文
* **带 `additionalContext` 的 JSON**：需要更多控制时使用下面的 JSON 格式。`additionalContext` 字段作为上下文添加

两个通道都不会产生可见的转录记录。纯 stdout 和 `additionalContext` 值各自作为以钩子名称开头的系统提醒注入；Claude 会读取两者。要确认送达，请检查[调试日志](#debug-hooks)。

要阻止提示词，返回 `decision` 设为 `"block"` 的 JSON 对象：

| 字段 | 说明 |
| :- | :- |
| `decision` | `"block"` 拒绝提示词。省略则允许提示词继续 |
| `reason` | `decision` 为 `"block"` 时向用户展示。不加入上下文，除非钩子在 v2.1.328 之前阻止 [Code Mode 输出](https://code.claude.com/docs/en/code-mode.md#code-output-withheld-by-a-hook) |
| `additionalContext` | 与提交的提示词一起添加到 Claude 上下文的字符串。见[为 Claude 添加上下文](#add-context-for-claude) |
| `sessionTitle` | 设置会话标题。用于根据提示词内容自动命名会话 |
| `suppressOriginalPrompt` | 如果钩子阻止提示词时为 `true`，则把提示词文本从阻止消息中省略。见[被阻止的提示词留下什么](#what-a-blocked-prompt-leaves-behind) |

如果你的钩子以 2 退出进行阻止，其 stderr 文本的处理方式与 `reason` 相同。

```json
{
  "decision": "block",
  "reason": "Explanation for decision",
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "My additional context here",
    "sessionTitle": "My session title",
    "suppressOriginalPrompt": true
  }
}
```

#### 被阻止的提示词留下什么

默认情况下，向用户显示的阻止消息以 `Original prompt:` 和提交的提示词结尾。要把提示词从消息中省略，在 `hookSpecificOutput` 内打印带 `"suppressOriginalPrompt": true` 的 JSON，无论钩子是用 `decision: "block"` 阻止还是以 2 退出。

无论如何，提示词仍可能出现在会话转录和你的提示词历史等本地文件中。阻止钩子不是让秘密不落盘的方法。要限制或移除这些文件，见[明文存储](https://code.claude.com/docs/en/claude-directory.md#plaintext-storage)和[清除本地数据](https://code.claude.com/docs/en/claude-directory.md#clear-local-data)。

### UserPromptExpansion

在用户输入的命令到达 Claude 之前展开为提示词时运行。可用于阻止某些命令被直接调用、为特定技能注入上下文，或记录用户调用了哪些命令。例如，匹配 `deploy` 的钩子可以阻止 `/deploy`，除非存在批准文件；匹配审查技能的钩子可以把团队的审查清单作为 `additionalContext` 追加。

此事件覆盖了 `PreToolUse` 不覆盖的路径：匹配 `Skill` 工具的 `PreToolUse` 钩子只在 Claude 调用该工具时触发，而直接输入 `/skillname` 会绕过 `PreToolUse`。`UserPromptExpansion` 就在那条直接路径上触发。

匹配 `command_name`。将匹配器留空可对每个提示词型命令触发。

#### UserPromptExpansion 输入

除[公共输入字段](#common-input-fields)外，UserPromptExpansion 钩子接收 `expansion_type`、`command_name`、`command_args`、`command_source` 和 `prompt` 字符串。`expansion_type` 字段对于技能和自定义命令为 `slash_command`，对于 MCP 服务器提示词为 `mcp_prompt`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../00893aaf.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "UserPromptExpansion",
  "expansion_type": "slash_command",
  "command_name": "my-plugin:example-skill",
  "command_args": "arg1 arg2",
  "command_source": "plugin",
  "prompt": "/my-plugin:example-skill arg1 arg2"
}
```

#### UserPromptExpansion 决策控制

`UserPromptExpansion` 钩子可以阻止展开或添加上下文。所有 [JSON 输出字段](#json-output)都可用。

| 字段 | 说明 |
| :- | :- |
| `decision` | `"block"` 阻止命令展开。省略则允许继续 |
| `reason` | `decision` 为 `"block"` 时向用户展示 |
| `additionalContext` | 与展开后的提示词一起添加到 Claude 上下文的字符串。见[为 Claude 添加上下文](#add-context-for-claude) |

以 2 退出进行阻止的钩子走与 `reason` 相同的路径：阻止消息向用户展示 stderr 文本。

```json
{
  "decision": "block",
  "reason": "This slash command is not available",
  "hookSpecificOutput": {
    "hookEventName": "UserPromptExpansion",
    "additionalContext": "Additional context for this expansion"
  }
}
```

### PreSkillShellCommand

在[注入命令](https://code.claude.com/docs/en/skills.md#inject-dynamic-context)之前运行；注入命令是在技能或 `/security-review` 这类命令加载时运行的 shell 命令。[PreToolUse](#pretooluse) 钩子不会为注入命令触发。要用你已在 PreToolUse 上运行的脚本来记录或阻止它们，请把该脚本也添加到这个事件。在技能文件中，注入命令表现为 `` !`<command>` `` 或 ` ```! ` 代码块。

需要 Claude Code v2.1.332 或更高版本，包括桌面应用和 VS Code 扩展。添加该钩子前请先更新，因为早期版本会运行注入命令而不调用它。如果你先把它加入设置文件，v2.1.331 等早期版本会在每个交互式终端会话开始时打开一个[警告对话框](https://code.claude.com/docs/en/settings.md#fix-a-broken-settings-file)：`Unknown hook event "PreSkillShellCommand" was ignored`。要强制最低版本，见 [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion)。

对于必须阻止命令的钩子，按如下方式设置匹配器、类型、位置和失败处理：

* **匹配器**：使用 `Bash|PowerShell` 以覆盖[运行注入命令的两个工具](https://code.claude.com/docs/en/skills.md#how-injected-commands-run)。
* **类型**：使用非[异步](#run-hooks-in-the-background)的 `command`、`http` 或 `mcp_tool` 钩子，因为异步钩子不能阻止。如果在此事件上配置 `prompt` 或 `agent` 钩子，Claude Code 无法运行它，并会阻止钩子匹配的每条命令。
* **位置**：在[设置文件](#hook-locations)（如托管设置）或插件中定义钩子。技能在其会话内首次加载时以及子代理内加载时，其注入命令运行时不会带上其自身 frontmatter 中的钩子。[分叉技能（forked skill）](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)的注入命令运行时也不会带上其自身 frontmatter 或子代理定义中的钩子。
* **失败**：设置 [`onFailure: "block"`](#block-the-action-when-a-hook-fails)，使钩子失败或超时时命令不运行。

可以复用[钩子如何解析](#how-a-hook-resolves)中的阻止脚本。

在 macOS 和 Linux 上，`.claude/settings.json` 中的此条目以 [exec 形式](#exec-form-and-shell-form)运行脚本：

```json
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh", "args": [], "onFailure": "block" }
        ]
      }
    ]
  }
}
```

在 Windows 上，把此条目中的 `command` 和 `args` 替换为[钩子如何解析](#how-a-hook-resolves)的 Windows 标签页中的对应内容。

要在 macOS 或 Linux 上测试此示例，创建 `.claude/skills/hook-test/SKILL.md`，只写一行 `` !`echo 'rm -rf'` ``。这条[只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)不需要批准，也不会删除任何东西。在终端中启动会话并输入 `/hook-test`。你会看到 `Not run in /hook-test: echo 'rm -rf' (blocked by hook: Destructive command blocked by hook)`。

#### 到达 PreSkillShellCommand 钩子的命令

你的脚本在[注入命令的权限检查](https://code.claude.com/docs/en/skills.md#permission-checks-on-injected-commands)之后运行，因此它得到的是通过检查的命令。它在 `bypassPermissions` 模式下也会运行。

在自动模式下，原本需要批准的命令在技能加载期间不会运行。Claude 之后可以把它作为工具调用运行，那会触发 `PreToolUse` 而不是此事件，因此请让脚本同时挂在这两个事件上。

#### PreSkillShellCommand 输入

除包括 `permission_mode` 在内的[公共输入字段](#common-input-fields)外，PreSkillShellCommand 钩子接收下表中的字段：

| 字段 | 说明 |
| :- | :- |
| `tool_name` | 运行命令的工具，`Bash` 或 `PowerShell` |
| `tool_input.command` | 实际将要运行的 shell 命令 |
| `tool_use_id` | 此命令的 ID，它不命名转录中的任何工具调用 |
| `command_name` | 正在加载的技能或命令名称，如 `pr-summary`，或插件技能的 `my-plugin:deploy` |
| `command_source` | 技能或命令的来源，如 `userSettings`、`projectSettings`、`policySettings`、`plugin` 或 `builtin` |
| `invoked_by` | 你输入技能名称或 Agent SDK 应用发送它时为 `"user"`；Claude 或[会话级定时任务](https://code.claude.com/docs/en/scheduled-tasks.md)调用技能时为 `"claude"`；其他情况（如[预加载技能](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)的子代理）为 `"other"`。 |

#### PreSkillShellCommand 决策控制

要阻止注入命令，让脚本以 2 退出或返回 `permissionDecision: "deny"`，技能会在不运行该命令的情况下加载。你可以从此钩子阻止命令，但不能批准或更改命令。

对于 JSON 响应，使用 [PreToolUse 格式](#pretooluse-decision-control)。要在两个事件上使用同一个脚本，将 `hookEventName` 保留为 `PreToolUse`。对于只在此事件上运行的脚本，可以把 `hookEventName` 设为 `PreSkillShellCommand`。

| 钩子结果 | 发生什么 |
| :- | :- |
| 以 0 退出且无决策，或 `permissionDecision: "allow"` | 命令运行，除非另一个钩子阻止它 |
| 以 2 退出、`permissionDecision: "deny"` 或顶层 `decision: "block"` | 命令不运行。技能仍会加载，Claude 会在该命令输出处读到 `[not run: blocked by hook: <reason>]`。 |
| `permissionDecision: "ask"` 或 `"defer"`，或任何 `updatedInput` | Claude Code 以与 `"deny"` 相同的方式阻止该命令 |
| `continue: false` | 调用技能失败，报 `Operation stopped by hook: <stopReason>`。它的任何注入命令都不会运行，因为 Claude Code 会在运行第一条命令前先收集所有钩子的回答。 |
| `command`、`http` 或 `mcp_tool` 钩子失败（例如以 1 退出且无 JSON 输出）或超时 | 命令运行，除非该钩子属于[失败时阻止操作的钩子](#block-the-action-when-a-hook-fails)。在 Claude 已运行过代码的 [Code Mode](https://code.claude.com/docs/en/code-mode.md#tool-call-refused-by-a-hook) 会话中，超时默认会阻止该命令。 |

在终端输入技能名称时，`Not run in /<name>` 行报告被阻止的命令。`Ran anyway in /<name>` 行报告钩子失败或超时后仍然运行的命令。

要给出阻止原因，在以 2 退出时把它写入 stderr。在 JSON 中，把它放入 `permissionDecisionReason`，或放在顶层 `decision` 旁边的 `reason` 中。连接 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 时，钩子仍会阻止，但你和 Claude 都看不到原因。请在[调试日志](#debug-hooks)中查找。

### MessageDisplay

在助手消息流式显示到屏幕时运行。Claude Code 分段显示消息：每当一批新完成的文本行可以渲染时，钩子带着这些行运行一次，Claude Code 就用钩子返回的替换文本渲染在它们的位置。长消息会产生多次调用；短消息可能只产生一次。

用 MessageDisplay 来：

* 去除 markdown 以获得极简显示
* 转换 Agent SDK 应用展示给用户的文本

在终端中，Claude Code 会等待钩子返回后才显示每一批，因此请让钩子保持快速。如果钩子失败或超时，Claude Code 显示原始文本。此事件的默认超时是 10 秒；如果你的钩子需要更多时间，请在钩子条目中设置 `timeout` 字段。

MessageDisplay 仅用于显示：替换文本只改变屏幕上渲染的内容。转录和 Claude 看到的内容保留原文，因此 Claude 永远看不到替换文本，详细模式显示的也是原文。钩子只接收助手消息文本，因此工具结果和你输入的文本原样显示。

MessageDisplay 不支持匹配器，会为每条流式输出文本的助手消息触发；没有文本的消息（如只有工具调用的响应）不会触发它。

在非交互运行中（包括 Agent SDK 查询和 `claude -p`），MessageDisplay 对每条助手消息运行一次，而不是每批文本行运行一次。单次调用在消息完成后到达，携带完整消息文本：`index` 为 `0`，`final` 为 `true`，`delta` 包含整条消息。逐条收集每条消息 `delta` 的钩子在两种模式下收到相同的总文本。

#### MessageDisplay 输入

除[公共输入字段](#common-input-fields)外，MessageDisplay 钩子接收轮次和消息的标识符、此次调用在消息中的位置，以及 `delta` 中的新文本。批次边界取决于文本如何流式输出，因此请用 `index` 和 `final` 跟踪消息进度，而不要期待文本行以特定方式分组。

| 字段 | 说明 |
| :- | :- |
| `turn_id` | 当前轮次的 UUID |
| `message_id` | 正在显示的助手消息的 UUID。在同一条消息的每一批中保持稳定。这不是 API 的 `msg_…` id，因此无法与转录消息 id 关联 |
| `index` | 该批次在消息内的从零开始的索引 |
| `final` | 在消息的最后一批为 `true`。每条消息恰好有一个最终批次 |
| `delta` | 自上一批以来新完成的文本行，包含结尾换行。除最终批次可能在一行中间结束外，总是完整行。在交互运行中，如果消息以换行结束，最终批次的 delta 为空，因此请把 `final` 而非非空 delta 当作消息结束信号。在 Agent SDK 和 `claude -p` 运行中，单次调用携带整条消息 |

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "MessageDisplay",
  "turn_id": "0c9e6a2f-7d41-4f4e-9a15-3f4f7c2b8d10",
  "message_id": "5b2a9c8e-1f63-4d8a-b7c4-9e0d2a6f1c3b",
  "index": 0,
  "final": false,
  "delta": "Here is the plan:\n"
}
```

#### MessageDisplay 输出

除所有钩子可用的 [JSON 输出字段](#json-output)外，MessageDisplay 钩子可以返回 `displayContent` 以替换屏幕上的 delta：

| 字段 | 说明 |
| :- | :- |
| `displayContent` | 显示以替代 delta 的文本。省略它则显示原文 |

MessageDisplay 钩子没有决策控制。它们不能阻止消息，也不能更改转录中存储的内容或发送给 Claude 的内容。Claude Code 会从它们的 JSON 输出中采用 `displayContent`，并丢弃 `systemMessage` 和 `continue`。

此示例去除 Claude 响应中的 markdown 格式，以便纯文本显示。脚本从 stdin 读取每一批，从 `delta` 删除粗体标记和行内代码反引号，并把结果作为 `displayContent` 返回。

> [tab] macOS/Linux
>
> 在设置文件中为该事件注册命令钩子：
>
> ```json
> {
>   "hooks": {
>     "MessageDisplay": [
>       {
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/plain-display.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 把此脚本保存到项目中的 `.claude/hooks/plain-display.sh`，并用 `chmod +x` 使其可执行：
>
> ```bash
> #!/bin/bash
> jq '{hookSpecificOutput: {hookEventName: "MessageDisplay", displayContent: (.delta | gsub("\\*\\*"; "") | gsub("`"; ""))}}'
> ```

> [tab] Windows (PowerShell)
>
> 注册一个通过 PowerShell 运行该脚本的命令钩子：
>
> ```json
> {
>   "hooks": {
>     "MessageDisplay": [
>       {
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/plain-display.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> `-NoProfile` 标志跳过加载 PowerShell 配置文件，使钩子快速启动；`-ExecutionPolicy Bypass` 让 PowerShell 可以运行本地脚本文件。
>
> 把此脚本保存到项目中的 `.claude/hooks/plain-display.ps1`：
>
> ```powershell
> $batch = [Console]::In.ReadToEnd() | ConvertFrom-Json
> $text = $batch.delta -replace '\*\*', '' -replace '`', ''
> @{
>   hookSpecificOutput = @{
>     hookEventName = "MessageDisplay"
>     displayContent = $text
>   }
> } | ConvertTo-Json
> ```

不含 markdown 的批次原样通过。如果脚本失败（例如因为缺少 `jq`），Claude Code 会显示原始文本，并只在[调试输出](#debug-hooks)中记录失败，而不在会话中记录。

### PreToolUse

在 Claude 创建工具参数之后、处理工具调用之前运行。匹配工具名（`EndConversation` 除外）：内置工具如 `Bash`、`PowerShell`、`Edit`、`Write`、`Read`、`Glob`、`Grep`、`Agent`、`Workflow`、`WebFetch`、`WebSearch`、`AskUserQuestion` 和 `ExitPlanMode`，以及任意 [MCP 工具名](#match-mcp-tools)。

要在磁盘上某个特定文件发生变化时运行钩子（hook），无论是什么写入了它，请使用 [FileChanged](#filechanged)，而不是按名称匹配文件编辑工具。与 PreToolUse 不同，Claude Code 在变更之后才运行 FileChanged 钩子，而且它们没有决策控制能力，因此无法阻止写入。

> [!WARNING]
>
> PreToolUse 在 Claude 调用工具时运行。它不会为[注入的命令](https://code.claude.com/docs/en/skills.md#inject-dynamic-context)触发，也就是那些通过[权限检查](https://code.claude.com/docs/en/skills.md#permission-checks-on-injected-commands)并在技能加载期间运行的 shell 命令。要记录或阻止这些命令，请添加 [PreSkillShellCommand](#preskillshellcommand) 钩子。
>
> 默认情况下，你在提示词中用 [`@` 引用的文件](https://code.claude.com/docs/en/common-workflows#reference-files-and-directories)会在没有任何工具调用的情况下被添加。Claude Code 在构建提示词时插入其内容，因此它们不会触发任何 PreToolUse 钩子，包括匹配 `Read` 的钩子。PreToolUse 也不会为 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 触发。
>
> 你可以阻止 `@` 引用中的特定路径，或关闭这种插入行为：
>
> * **阻止特定路径**：为它们添加一条 [`Read` 拒绝规则](https://code.claude.com/docs/en/permissions#read-and-edit)
> * **关闭插入**：在你的 shell、用户设置或托管设置中设置 [`CLAUDE_CODE_DISABLE_FILE_MENTIONS=1`](https://code.claude.com/docs/en/env-vars#variables)。此后 Claude 会收到被提及的路径，并附带一条提示，要求使用其文件工具读取它们。如果 Claude 这样做，你匹配的 PreToolUse 钩子就会运行。该变量需要 Claude Code v2.1.299 或更高版本，且 Claude Code 在项目设置和本地设置中会忽略它。

使用 [PreToolUse 决策控制](#pretooluse-decision-control) 来允许、拒绝、询问或延迟工具调用。

在 `PreToolUse` 上超过其超时的 [Agent SDK 回调钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md#hook-timeout)会阻止该工具调用。

#### PreToolUse 输入

除[通用输入字段](#common-input-fields)外，PreToolUse 钩子还会接收 `tool_name`、`tool_input` 和 `tool_use_id`。

对于 [MCP 工具](#match-mcp-tools)，输入还带有 `mcp_server`，这是一个对象，包含服务器的 `name` 以及说明服务器定义来源的 `source`。`source` 的值包括 `plugin`、`sdk` 以及 `user`、`project` 等配置作用域。Agent SDK 参考中的 [`McpServerProvenance`](https://code.claude.com/docs/en/agent-sdk/typescript#mcpserverprovenance) 列出了所有值，并说明了遇到不认识的值时如何处理。信任决策应基于 `source`，而不是 `name` 或 `mcp__<server>__` 工具名前缀。`mcp_server` 字段需要 Claude Code v2.1.274 或更高版本。

对于文件工具 `Write`、`Edit` 和 `Read`，`tool_input.file_path` 始终是绝对路径：

* Claude Code 在钩子运行前展开 `~` 和相对路径，因此基于路径匹配的钩子无法通过 `~` 或同一路径的相对写法绕过
* 在 Windows 上，路径到达时使用反斜杠分隔符，即使你的钩子运行在 Git Bash 下，其中 `$PWD` 看起来像 `/c/project`
* 用正斜杠编写的比较（例如检查 `/src/`）永远不会匹配反斜杠路径，工具调用会继续执行，就好像钩子没有任何要阻止的东西
* 在比较前先规范化分隔符：在 Bash 中用 `FILE_PATH="${FILE_PATH//\\//}"`，或在 Python 中用 `file_path.replace("\\", "/")`，然后匹配路径段（如 `/src/`）而不是用 `^` 锚定，因为路径是绝对路径

在 Windows 上，一次 `Write` 调用传递的内容如下：

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "C:\\project\\src\\index.ts",
    "content": "..."
  },
  ...
}
```

`tool_input` 的字段取决于工具：

##### Bash

执行 shell 命令。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `command` | string | `"npm test"` | 要执行的 shell 命令 |
| `description` | string | `"Run test suite"` | 命令用途的可选描述 |
| `timeout` | number | `120000` | 可选超时时间，单位为毫秒。高于[最大值](https://code.claude.com/docs/en/tools-reference.md#bash-tool-behavior)的值会被降低到最大值，而不是被拒绝 |
| `run_in_background` | boolean | `false` | 是否在后台运行该命令 |

当 Bash 命令更改 Git 仓库中的文件时，Claude Code 可以记录更改了什么。当 [`bashEditDiffEnabled`](https://code.claude.com/docs/en/settings-reference#basheditdiffenabled) 设置开启记录时，它在所有权限模式下都会记录这些更改；该设置的条目说明了哪些文件可以设置它。否则，它只在自动模式和 `bypassPermissions` 模式下记录，并且仅在 Claude Code 指示 Claude 通过 Bash 编辑文件时才记录。将 `bashEditDiffEnabled` 设为 `false` 可关闭记录。后台命令和只读命令不携带 diff。

你的 [PostToolUse 钩子](#posttooluse) 随后会在 `tool_response.bashEditDiff` 中收到已更改的文件。该列表涵盖命令运行期间仓库下发生的变化。Git 忽略的文件和子模块中的文件不会列出。需要 Claude Code v2.1.269 或更高版本。

> [!NOTE]
>
> 该列表是尽力而为的，并且处于公开测试（public beta）阶段。Claude Code 可能漏掉某一项更改、包含另一个进程同时更改的文件，或在其大小限制处停止。字段形态可能发生变化。请用该列表找出需要审查的内容，而不要用它来强制执行策略。

`changedFiles`、`createdFiles`、`deletedFiles` 和 `files` 字段列出命令更改的内容。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `changedFiles` | array | `["/path/to/src/app.ts"]` | 命令更改的文件的绝对路径，最多 200 个。只要 `files` 含有 diff 或 `moreFiles` 大于零就会出现 |
| `createdFiles`, `deletedFiles` | array | `["/path/to/src/new.ts"]` | `changedFiles` 中 Claude Code 能判断为已创建或已删除的路径。为空时各自字段不存在。需要 Claude Code v2.1.335 或更高版本 |
| `files` | array | `[{"filePath": "/path/to/src/app.ts", "hunks": [...]}]` | 最多 5 个已更改文件的 diff，用于展示。对于命令新增或移除的文件，`created` 或 `deleted` 为 `true` |
| `moreFiles` | number | `2` | `files` 中没有 diff 的已更改文件数量 |
| `unavailable` | boolean | `true` | 当 diff 不完整或无法获取时设置 |
| `skipped` | boolean | `true` | 对于会移动工作树的 Git 命令（如 `git checkout` 或 `git stash`）设置，此时 Claude Code 不获取 diff |
| `shared` | boolean | `true` | 当另一个 Bash 工具调用（例如子智能体（subagent）的调用）同时在同一仓库中运行时设置，因此列出的某些更改可能来自该命令 |

##### PowerShell

执行 PowerShell 命令。关于各平台上的可用性，请参阅 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)。

这些字段与 Bash 工具相同，命令字符串放在 `command` 中：

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `command` | string | `"Get-ChildItem -Recurse"` | 要执行的 PowerShell 命令 |
| `description` | string | `"List files recursively"` | 命令用途的可选描述 |
| `timeout` | number | `120000` | 可选超时时间，单位为毫秒 |
| `run_in_background` | boolean | `false` | 是否在后台运行该命令 |

在检查 shell 命令的钩子中匹配 `Bash|PowerShell`，以便同时覆盖这两种工具：

* 在 Windows 上，只要启用了 PowerShell 工具，Claude 就会把 PowerShell 当作主 shell，并通过它路由 shell 命令。
* 在没有 Git Bash 的 Windows 上，该工具会自动启用，而 Claude Code 根本不会注册 Bash 工具。
* 只匹配 `Bash` 的钩子在那里永远不会触发。

##### Write

创建或覆盖文件。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 要写入的文件的绝对路径 |
| `content` | string | `"file content"` | 要写入文件的内容 |

##### Edit

替换现有文件中的一个字符串。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 要编辑的文件的绝对路径 |
| `old_string` | string | `"original text"` | 要查找并替换的文本 |
| `new_string` | string | `"replacement text"` | 替换后的文本 |
| `replace_all` | boolean | `false` | 是否替换所有出现处 |

##### Read

读取文件内容。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 要读取的文件的绝对路径 |
| `offset` | number | `10` | 开始读取的可选行号 |
| `limit` | number | `50` | 要读取的可选行数 |

##### Glob

查找匹配 glob 模式的文件。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `pattern` | string | `"**/*.ts"` | 用于匹配文件的 glob 模式 |
| `path` | string | `"/path/to/dir"` | 可选的要搜索的目录。默认为当前工作目录 |

##### Grep

使用正则表达式搜索文件内容。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `pattern` | string | `"TODO.*fix"` | 要搜索的正则表达式模式 |
| `path` | string | `"/path/to/dir"` | 可选的要搜索的文件或目录 |
| `glob` | string | `"*.ts"` | 可选的用于筛选文件的 glob 模式 |
| `output_mode` | string | `"content"` | `"content"`、`"files_with_matches"` 或 `"count"`。默认为 `"files_with_matches"` |
| `-i` | boolean | `true` | 不区分大小写的搜索 |
| `multiline` | boolean | `false` | 启用多行匹配 |

##### WebFetch

获取并处理网页内容。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `url` | string | `"https://example.com/api"` | 要获取内容的 URL |
| `prompt` | string | `"Extract the API endpoints"` | 对获取到的内容运行的提示词 |
| `offset` | number | `100000` | 可选：从页面开头跳过的字符数。Claude 会设置它以便继续读取长页面。需要 Claude Code v2.1.290 或更高版本 |

##### WebSearch

搜索网页。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `query` | string | `"react hooks best practices"` | 搜索查询 |
| `allowed_domains` | array | `["docs.example.com"]` | 可选：只包含来自这些域名的结果 |
| `blocked_domains` | array | `["spam.example.com"]` | 可选：排除来自这些域名的结果 |
| `mode` | string | `"extended"` | 可选：搜索类型。`"standard"` 请求较轻量的搜索，`"extended"` 请求完整搜索。某些会话不发送 `mode`，不带它的调用会运行完整搜索。需要 Claude Code v2.1.282 或更高版本 |

##### Agent

生成一个[子智能体](https://code.claude.com/docs/en/sub-agents.md)。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `prompt` | string | `"Find all API endpoints"` | 智能体要执行的任务 |
| `description` | string | `"Find API endpoints"` | 任务的简短描述 |
| `subagent_type` | string | `"Explore"` | 要使用的专用智能体类型 |
| `model` | string | `"sonnet"` | 可选的模型别名，用于覆盖默认模型 |

当前台 Agent 调用完成时，你的 [PostToolUse 钩子](#posttooluse) 会在 `tool_response` 中收到子智能体的结果和运行遥测数据。读取这些字段以检查这次运行；要获取跨子智能体的 token 与费用汇总，请使用按 `query_source` `"subagent"` 筛选的 [token 与费用计数器](https://code.claude.com/docs/en/monitoring-usage.md#token-counter)，因为 `totalTokens` 和 `usage` 只覆盖最后一次请求：

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `status` | string | `"completed"` | 前台子智能体为 `"completed"`，后台子智能体为 `"async_launched"`。关于哪些子智能体以哪种方式运行，请参阅[在前台或后台运行子智能体](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background) |
| `agentId` | string | `"a4d2c8f1e0b3a297"` | 子智能体运行的标识符 |
| `content` | array | `[{"type": "text", "text": "Found 12 endpoints..."}]` | 子智能体最终的文本块；对于通过 `SubagentHandback` 提交报告的智能体，则替换为关于该交回的简短说明 |
| `resolvedModel` | string | `"claude-sonnet-4-5"` | 子智能体启动时所用的模型，可能与请求的模型不同 |
| `modelsUsed` | array | `["claude-sonnet-4-5", "claude-haiku-4-5"]` | 按顺序使用的模型，连续重复项会合并；仅在运行中途更换过模型时设置 |
| `totalTokens` | number | `12450` | 子智能体最后一次 API 请求的 token 数：输入、输出和缓存 token 之和。这不是整个运行过程的总计 |
| `totalDurationMs` | number | `48211` | 子智能体运行的挂钟时长 |
| `totalToolUseCount` | number | `7` | 子智能体发起的工具调用数量，不包括 `SubagentHandback` |
| `usage` | object | `{"input_tokens": 8320, ...}` | 最后一次 API 请求按类型划分的 token 明细：`input_tokens`、`output_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` |

在 Claude Code v2.1.271 或更高版本上，使用 [`SubagentHandback`](https://code.claude.com/docs/en/tools-reference) 工具运行的子智能体（该工具由 Claude Code 在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下提供）会通过该工具交付报告，而不是以文本形式返回报告。此时，其 `completed` 结果的 `content` 字段携带的是关于该交回的简短说明，而不是报告本身。要读取报告，请针对 `SubagentHandback` 匹配 `PreToolUse` 或 `PostToolUse` 钩子，并读取 `tool_input.message`。

对于后端子智能体，当任务转入后台时工具就会返回，因此 `tool_response` 不携带 usage 字段：后台启动会立即返回，而 Claude Code 在中途转入后台的前台任务会在该转换时返回。它具有 `status: "async_launched"`、`agentId`、`description`、`prompt`、`outputFile` 和 `resolvedModel`。

对于 `completed` 响应，`resolvedModel` 指明子智能体启动时所用的模型，这可能与 `tool_input` 中的 `model` 值不同，例如当 `availableModels` 或其他覆盖生效时。对于 `async_launched` 响应，`resolvedModel` 指明智能体转入后台时正在使用的模型，因此转入后台之前发生的更换也会反映在那里。

##### AskUserQuestion

向用户提出一到四个多项选择题。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `questions` | array | `[{"question": "Which framework?", "header": "Framework", "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}], "multiSelect": false}]` | 要呈现的问题，每个问题包含 `question` 字符串、简短的 `header`、`options` 数组以及可选的 `multiSelect` 标志 |
| `answers` | object | `{"Which framework?": "React"}` | 可选。将问题文本映射到所选选项标签。多选答案用逗号连接各标签。Claude 不会设置此字段；通过 `updatedInput` 提供它以编程方式作答 |

##### ExitPlanMode

呈现计划并请求用户批准，之后 Claude 才会离开[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)。Claude 在调用该工具之前会把计划写入磁盘上的文件，因此来自模型的字面 `tool_input` 通常为空。Claude Code 在将输入传给钩子之前会注入计划内容和文件路径。

| 字段 | 类型 | 示例 | 说明 |
| :- | :- | :- | :- |
| `plan` | string | `"## Refactor auth\n1. Extract..."` | Markdown 格式的计划内容。从磁盘上的计划文件注入 |
| `planFilePath` | string | `"/Users/.../plans/refactor-auth.md"` | 计划文件的路径。由 Claude Code 注入 |
| `allowedPrompts` | array | `[{"tool": "Bash", "prompt": "run tests"}]` | 已弃用。Claude Code 接受该字段但会忽略它 |

在 `PostToolUse` 中，`tool_response` 是一个对象，其 `plan` 和 `filePath` 字段保存已批准的计划，另外还有内部状态标志。要读取计划内容，请读取 `tool_response.plan`，而不是从磁盘重新读取文件。

#### PreToolUse 决策控制

`PreToolUse` 钩子可以控制工具调用是否继续。与其他使用顶层 `decision` 字段的钩子不同，PreToolUse 在 `hookSpecificOutput` 对象中返回决策。这赋予了它更丰富的控制能力：四种结果（允许、拒绝、询问或延迟），以及在执行前修改工具输入的能力。

要允许或改写 Monitor 命令，请参阅[匹配 Monitor 命令](#match-monitor-commands)。如果你的钩子位于技能、命令或子智能体中，请参阅[自动模式下的钩子批准](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-auto-mode)。

| 字段 | 说明 |
| :- | :- |
| `permissionDecision` | `"allow"` 会跳过权限提示，但[任何模式都不会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)和[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)除外。它也不会跳过对 [Agent SDK 应用标记为 `always_ask` 的工具](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools)的调用的批准，除非[权限模式批准该调用](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)。`AskUserQuestion` 和 `ExitPlanMode` 需要[与 `"allow"` 配对的 `updatedInput`](#allow-with-updatedinput)。对于计划模式，请参阅[计划模式下的钩子批准](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-plan-mode)。`"deny"` 会阻止该工具调用。`"ask"` 会提示用户确认。`"defer"` 会结束当前回合，以便稍后恢复该工具调用，并且需要带 `-p` 标志的[非交互模式](#defer-a-tool-call-for-later)。无论钩子返回什么，[拒绝和询问规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)仍会被评估 |
| `permissionDecisionReason` | 对于 `"ask"`，会在权限提示中显示给用户。当 Claude Code 在无人能回答该提示的 `-p` 运行中[拒绝该调用](https://code.claude.com/docs/en/headless.md#turn-off-permission-prompts-in-unattended-runs)时，Claude 会转而从工具结果中读取该原因。对于 `"deny"`，会显示给 Claude。对于 `"allow"` 和 `"defer"`，只会写入[调试日志](#debug-hooks) |
| `updatedInput` | 在执行前修改工具输入参数。会替换整个输入对象，因此请在修改字段的同时包含未更改的字段。Claude Code 会根据你的钩子返回的输入（而不是 Claude 发送的输入）来评估权限规则以及 Bash 命令的[自动转后台资格](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)。与 `"allow"` 组合可自动批准，或与 `"ask"` 组合以向用户展示修改后的输入。对于 `"defer"`，该字段被忽略。没有 `permissionDecision` 时，[自动模式可以拒绝更改后的调用](#pretooluse-updatedinput-in-auto-mode) |
| `additionalContext` | 与工具结果一起添加到 Claude 上下文中的字符串。请参阅[为 Claude 添加上下文](#add-context-for-claude) |

当多个 PreToolUse 钩子返回不同决策时，优先级为 `deny` > `defer` > `ask` > `allow`。

通过退出码 2 阻止的钩子，路由方式与 `"deny"` 相同：Claude 会把 stderr 消息视为拒绝原因。

当钩子返回 `"ask"` 时，显示给用户的权限提示会包含一个标签，标明钩子的来源：来自任意设置文件或智能体 frontmatter 的钩子显示 `[settings]`，插件的钩子显示 `[plugin:<name>]`，技能 frontmatter 中的钩子显示 `[skill]`。这有助于用户理解是哪个配置源在请求确认。

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "My reason here",
    "updatedInput": {
      "field_to_modify": "new value"
    },
    "additionalContext": "Current environment: production. Proceed with caution."
  }
}
```

> [!NOTE]
>
> PreToolUse 以前使用顶层 `decision` 和 `reason` 字段，但这些字段对于此事件已弃用。请改用 `hookSpecificOutput.permissionDecision` 和 `hookSpecificOutput.permissionDecisionReason`。已弃用的值 `"approve"` 和 `"block"` 分别映射到 `"allow"` 和 `"deny"`。PostToolUse 和 Stop 等其他事件继续使用顶层 `decision` 和 `reason` 作为其当前格式。

#### 自动模式下的 PreToolUse `updatedInput`

当你的钩子在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下返回 `updatedInput` 而没有 `permissionDecision` 时，Claude Code 可以拒绝更改后的调用。[服务器审查过](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review)的是 Claude 写入的输入，而不是你的钩子返回的输入。在交互式终端会话以及直接连接 Anthropic API 的 VS Code 会话中，拒绝消息包含以下文本：

```text
a hook changed this call's input after auto mode reviewed it
```

在带有此文本的拒绝之后，Claude 可以再次发起更改后的调用，以便服务器对其进行审查。如果 Claude 在其下一条响应中完全重复更改后的输入，你的钩子仍然会运行：

* 它可以拒绝该调用，或将其发送到权限提示
* 它返回的任何 `updatedInput` 都会被丢弃，因此运行的是服务器审查过的内容

你不需要为此拒绝更改钩子，除非 [Claude 在其回复中告诉你自动模式无法检查该调用](https://code.claude.com/docs/en/errors.md#hook-changed-input-after-review)。

在显示此文本的会话中，设置里或插件钩子文件中的 [`command` 钩子](#command-hook-fields)可以在不触发此拒绝的情况下更改 Bash、PowerShell、Monitor、Edit、Write 和 NotebookEdit 调用。拒绝仍可能出现，例如当任何钩子更改了同一 Claude 响应中较早的调用，或 Bash 命令要求运行在沙箱之外时。

#### 自动模式下的 PreToolUse `ask` 决策

在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，PreToolUse 钩子的 `"ask"` 通常会把工具调用发送到权限提示，[分类器](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)不会对它做决定。某些调用会走不同的路径：

* **Claude Code 自身检查也标记的调用**：其中包括写入[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)，以及要求[在沙箱外运行](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)的命令。分类器可以在任何提示出现之前拒绝其中一个调用。如果它批准，调用通常仍需进入提示。
* **`SubagentHandback` 调用**：该工具交付子智能体的报告。它不会出现提示，即使分类器反对，该调用也会运行。

要阻止 `SubagentHandback` 调用，请返回 `"deny"`。随后 Claude Code 会告知子智能体其报告未被交付，并要求再次调用该工具，最多三次。如果你的钩子持续拒绝，子智能体将结束且不通过该工具交付报告，等待它的对话会收到一条说明此事的提示。

#### 需要用户交互的工具

`AskUserQuestion` 和 `ExitPlanMode` 需要用户交互。在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下，只有当运行时具有一个[权限宿主](https://code.claude.com/docs/en/headless.md#turn-off-permission-prompts-in-unattended-runs)来接收提示（例如 Agent SDK 的 `canUseTool` 回调）时，Claude Code 才会提供这些工具。

当 `PreToolUse` 钩子执行以下操作时，即满足该要求：

1. 从 stdin 读取工具输入
2. 通过你自己的 UI 收集答案
3. 返回 `permissionDecision: "allow"` 以及保存答案的 `updatedInput`，使工具无需提示即可运行

对于这些工具，仅返回 `"allow"` 是不够的。

对于 `AskUserQuestion`，请回显原始的 `questions` 数组，并添加一个 [`answers`](#askuserquestion) 对象，将每个问题的文本映射到所选答案。下面的输出为一个问题回答了 `React`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "updatedInput": {
      "questions": [
        {
          "question": "Which framework?",
          "header": "Framework",
          "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}],
          "multiSelect": false
        }
      ],
      "answers": {"Which framework?": "React"}
    }
  }
}
```

其服务器用 [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 标记的 MCP 工具更严格：无论是否带有 `updatedInput`，钩子都无法用 `"allow"` 跳过其批准提示，因为 Claude Code 无法确认钩子已收集到该工具所需的交互。

#### 延迟工具调用以便稍后处理

`"defer"` 适用于将 `claude -p` 作为子进程运行并读取其 JSON 输出的集成，例如 Agent SDK 应用或构建在 Claude Code 之上的自定义 UI。它使调用进程可以在工具调用处暂停 Claude、通过自己的界面收集输入，并从暂停处恢复。

Claude Code 仅在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下，且仅当 Claude 在该回合中只发起一个工具调用时，才会遵从 `"defer"`：

* **在交互式会话中**：记录一条警告并忽略钩子结果
* **同时有多个工具调用**：`"defer"` 会被忽略并给出警告，工具会走正常的权限流程

`AskUserQuestion` 工具是典型情况：Claude 想向用户询问某些事情，但没有终端可用于回答。`-p` 运行只有在具有[权限宿主](https://code.claude.com/docs/en/headless.md#turn-off-permission-prompts-in-unattended-runs)时才会提供 `AskUserQuestion`，例如通过 `--permission-prompt-tool` 传入的 MCP 工具，因此请在启动运行时提供一个。往返流程如下：

1. Claude 调用 `AskUserQuestion`。`PreToolUse` 钩子触发。
2. 钩子返回 `permissionDecision: "defer"`。该工具不执行。回合以一个携带 `stop_reason: "tool_deferred"` 的结果结束，待处理的工具调用保留在转录中。
3. 调用进程从 SDK 结果中读取 `deferred_tool_use`，在自己的 UI 中呈现问题并等待答案。
4. 调用进程使用相同的权限宿主运行 `claude -p --resume <session-id>`。同一个工具调用再次触发 `PreToolUse`。
5. 钩子返回 `permissionDecision: "allow"`，并在 `updatedInput` 中附带答案。工具执行，Claude 继续。

`deferred_tool_use` 字段携带工具的 `id`、`name` 和 `input`：

```json
{
  "type": "result",
  "subtype": "success",
  "stop_reason": "tool_deferred",
  "session_id": "abc123",
  "deferred_tool_use": {
    "id": "toolu_01abc",
    "name": "AskUserQuestion",
    "input": { "questions": [{ "question": "Which framework?", "header": "Framework", "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}], "multiSelect": false }] }
  }
}
```

没有超时或重试限制。会话会留在磁盘上，直到 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) 的[保留期清理](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)将其删除，默认是 30 天后。

如果你恢复时答案还没准备好，钩子可以再次返回 `"defer"`。如果你在该次恢复时发送了提示词，Claude 会在没有工具结果的情况下回答它，并且不会运行该调用。在不带提示词的情况下恢复，直到钩子返回 `"allow"` 或 `"deny"`。

> [!NOTE]
>
> 要在计划模式下恢复被延迟的会话，请同时传入 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 和 `--resume`，以便 Claude Code 可以呈现计划以供批准。关于其他条件，请参阅[在计划模式下使用 `-p` 恢复](https://code.claude.com/docs/en/sessions#resume-in-plan-mode-with-p)。需要 Claude Code v2.1.246 或更高版本。
>
> 使用 `-p` 恢复时，Claude Code 不会恢复任何其他已存储的权限模式。它会以新的 `claude -p` 运行会启动的权限模式开始运行，因此如果被延迟的会话使用了 `--permission-mode` 或 `--dangerously-skip-permissions`，请再次传入它们。

##### 当延迟的工具不可用时恢复

带有 `stop_reason: "tool_deferred_unavailable"` 的结果表示被延迟调用的工具在恢复的会话中不可用，例如因为其 MCP 服务器未连接。你的 `PreToolUse` 钩子不会触发，结果的 `deferred_tool_use` 字段会指明该工具。

在调用待处理期间，你发送的任何提示词都不会到达 Claude，并且运行会以退出码 1 退出。`result` 字段以 `<tool> isn't available, so its deferred call didn't run.` 开头。请运行该调用，或丢弃它以使其不运行：

* **要运行该调用**：使该工具可用并再次恢复。
* **要丢弃该调用**：带提示词恢复，并将 [`CLAUDE_CODE_DROP_UNAVAILABLE_DEFERRED_TOOL`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`。Claude 会收到作为该调用结果的错误并回答你的提示词。之后再次恢复时，没有待处理的调用。

当你丢弃该调用时，运行会写入一个 `result` 字段为空的 `tool_deferred_unavailable` 结果，然后在第二个结果中写入 Claude 的回答。除非该回答是错误，否则退出码为 0。如果你设置了该变量但没有发送提示词，运行仍会丢弃该调用并以退出码 1 退出。

在 v2.1.319 之前，Claude Code 会在没有工具结果的情况下回答提示词并丢弃该调用。在那些版本上，请在工具可用后发送新的提示词。

### PermissionRequest

当 Claude Code 即将向你请求使用工具的权限时运行。对于到达 `--permission-prompt-tool` 或 Agent SDK 的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/permissions)的调用，钩子会与你的宿主并行运行，先做出决定的一方生效。
使用 [PermissionRequest 决策控制](#permissionrequest-decision-control) 代表用户允许或拒绝。

在 [`dontAsk` 模式](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)之外的 `-p` 运行中，如果既没有 `--permission-prompt-tool` 也没有 `canUseTool` 回调，就无人能回答提示。在那里，会向你提示的调用会被拒绝，除非有东西批准它，例如 PermissionRequest 钩子。

当你需要在 Claude 请求使用工具权限的那一刻获得信号时，请使用此事件。Claude Code 只有在提示已等待约六秒后，才会运行 `permission_prompt` 类型的 [Notification](#notification) 钩子。

Claude Code 不会为沙箱命令的[网络请求](https://code.claude.com/docs/en/sandboxing.md#network-isolation)运行 PermissionRequest 钩子。要获取该提示的信号，请使用 `permission_prompt` 通知类型。

按工具名匹配，取值与 PreToolUse 相同。

#### PermissionRequest 输入

PermissionRequest 钩子与 PreToolUse 钩子一样接收 `tool_name` 和 `tool_input` 字段，但没有 `tool_use_id`。对于 MCP 工具，它们还会接收 [`mcp_server`](#pretooluse-input) 对象。一个可选的 `permission_suggestions` 数组包含 Claude Code 为此请求建议的[权限更新](#permission-update-entries)，例如添加允许规则或更改权限模式。

`permission_suggestions` 数组并不是你看到的选项的精确列表，因为每个权限对话框都会构建自己的选项。某些对话框（例如文件编辑的对话框）根本不读取该数组，而是从请求本身推导选项。即使某个对话框确实读取了它，也仍可能不提供一个选项，尽管其建议留在数组中，例如当 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly) 隐藏了保存规则的选项时。它也可能提供没有对应建议条目的选项，例如 [**Yes, and switch to auto mode**](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes)，该选项直接更改权限模式，而不是通过权限更新来完成。

PreToolUse 钩子在每次工具调用前运行，无论它是否需要权限。PermissionRequest 钩子仅在 Claude Code 即将向你请求权限，或者它本来会自动拒绝一个无法提示的调用时运行。这两个事件都不会为 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 触发。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PermissionRequest",
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf node_modules",
    "description": "Remove node_modules directory"
  },
  "permission_suggestions": [
    {
      "type": "addRules",
      "rules": [{ "toolName": "Bash", "ruleContent": "rm -rf node_modules" }],
      "behavior": "allow",
      "destination": "localSettings"
    }
  ]
}
```

#### PermissionRequest 决策控制

`PermissionRequest` 钩子可以允许或拒绝对权限的请求。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你的钩子脚本还可以返回一个 `decision` 对象，包含以下事件专属字段：

| 字段 | 说明 |
| :- | :- |
| `behavior` | `"allow"` 授予权限，`"deny"` 拒绝权限。钩子无法批准拒绝规则所拒绝的内容，除非 mod 覆盖了该规则：请参阅[规则、钩子和 mod 之间的优先级](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。对于技能、命令或子智能体中的钩子，请参阅[自动模式下的钩子批准](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-auto-mode) |
| `updatedInput` | 仅用于 `"allow"`：在执行前修改工具输入参数。会替换整个输入对象，因此请在修改字段的同时包含未更改的字段。修改后的输入会再次根据拒绝和询问规则进行评估。`AskUserQuestion` 和 `ExitPlanMode` [需要此字段](#allow-with-updatedinput) |
| `updatedPermissions` | 仅用于 `"allow"`：[权限更新条目](#permission-update-entries)数组，用于应用更改，例如添加允许规则或更改会话权限模式 |
| `message` | 仅用于 `"deny"`：告知 Claude 权限被拒绝的原因 |
| `interrupt` | 仅用于 `"deny"`：若为 `true`，则停止 Claude |

要允许或改写 Monitor 命令，请参阅[匹配 Monitor 命令](#match-monitor-commands)。

Claude Code 在此事件上不会把退出码 2 解读为决策。要授予或拒绝请求，请返回 `decision` 对象。

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow",
      "updatedInput": {
        "command": "npm run lint"
      }
    }
  }
}
```

#### 权限更新条目

`updatedPermissions` 输出字段和 [`permission_suggestions` 输入字段](#permissionrequest-input)都使用同一种条目对象数组。每个条目有一个 `type`，决定其他字段，还有一个 `destination`，控制更改写入何处。

| `type` | 字段 | 效果 |
| :- | :- | :- |
| `addRules` | `rules`, `behavior`, `destination` | 添加权限规则。`rules` 是由 `{toolName, ruleContent?}` 对象组成的数组。省略 `ruleContent` 以匹配整个工具。`behavior` 为 `"allow"`、`"deny"` 或 `"ask"` |
| `replaceRules` | `rules`, `behavior`, `destination` | 用提供的 `rules` 替换 `destination` 处给定 `behavior` 的所有规则 |
| `removeRules` | `rules`, `behavior`, `destination` | 移除给定 `behavior` 的匹配规则 |
| `setMode` | `mode`, `destination` | 更改权限模式。有效模式为 `default`、`auto`、`acceptEdits`、`dontAsk`、`bypassPermissions`、`plan`，以及作为 `default` 别名的 `manual` |
| `addDirectories` | `directories`, `destination` | 添加工作目录。`directories` 是路径字符串数组 |
| `removeDirectories` | `directories`, `destination` | 移除工作目录 |

在 `rules` 中，对于写作 `Tool(specifier)` 的[权限规则](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)，`toolName` 是工具名，`ruleContent` 是限定符：

* `Bash(npm test)`：`{ "toolName": "Bash", "ruleContent": "npm test" }`
* `Bash` 或 `Bash(*)`：`{ "toolName": "Bash" }`，因为两者都匹配整个工具
* `mcp__github__get_issue`：`{ "toolName": "mcp__github__get_issue" }`

对于 [MCP 工具](https://code.claude.com/docs/en/permissions.md#mcp)，允许规则中请省略 `ruleContent`。如果添加了它，该规则将不会匹配任何调用。

> [!NOTE]
>
> 使用 `bypassPermissions` 的 `setMode` 只有在启动会话时绕过模式已可用的情况下才会生效：`--dangerously-skip-permissions`、`--permission-mode bypassPermissions`、`--allow-dangerously-skip-permissions`，或在[用户设置、`--settings` 或托管设置](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)中设置 `permissions.defaultMode: "bypassPermissions"`。否则该更新是无操作。当 [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/en/permissions#managed-settings) 禁用该模式，或会话以[受限模式](https://code.claude.com/docs/en/cli-reference.md#cli-flags)启动时，该更新同样是无操作。
>
> 无论 `destination` 是什么，`bypassPermissions` 都不会被持久化为 `defaultMode`。

每个条目上的 `destination` 字段决定更改是保留在内存中还是持久化到设置文件。

| `destination` | 写入到 |
| :- | :- |
| `session` | 仅内存，会话结束时丢弃 |
| `localSettings` | `.claude/settings.local.json` |
| `projectSettings` | `.claude/settings.json` |
| `userSettings` | `~/.claude/settings.json` |

钩子可以把它收到的某个 `permission_suggestions` 回显为自己的 `updatedPermissions` 输出。

### PostToolUse

在工具成功完成后立即运行。在主对话中，来自[托管设置](https://code.claude.com/docs/en/managed-settings.md)的 `PostToolUse` 钩子也会在某些失败的调用之后运行，因此编写它们时应同时处理两种情况。

按工具名匹配，取值与 PreToolUse 相同。

当工具名不是合适的筛选条件时，可以进行更宽泛的匹配：

* 要在任意工具成功完成后运行钩子，请省略 `matcher` 或将其设为 `"*"`。随后你的钩子可以自行发现发生了什么变化，例如运行 `git status --porcelain`（它还会列出 `git diff` 漏掉的未跟踪文件）。对于失败的调用，请在 [PostToolUseFailure](#posttoolusefailure) 下添加相同的钩子。
* 要在磁盘上某个特定文件发生变化时运行钩子（无论是什么写入了它），请使用 [FileChanged](#filechanged)。当 `Bash` 命令或 Claude Code 之外的进程重写同一个文件时，Claude Code 不会运行匹配 `Edit|Write` 的 `PostToolUse` 钩子。

#### 中断后的 PostToolUse

如果在工具调用期间你发送了消息或进行了中断，导致 `PostToolUse` 钩子提前停止，请检查你按的是 `Ctrl+Enter`、`Enter` 还是 `Esc`：

* **`Ctrl+Enter`**：如果在工具运行期间按下它[结束当前回合](https://code.claude.com/docs/en/interactive-mode.md#when-claude-code-sends-what-you-queued)且工具随后完成，你的 `PostToolUse` 钩子会在其结果上运行，并有 10 秒时间完成。对于这些钩子，如果你在消息之前排入了 `!` 命令，或者后台任务被禁用（例如通过 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars#variables)），该按键就相当于 `Esc`。
* **`Enter`**：你用 `Enter` 排入的消息不会中断回合，因此钩子保持其通常的 `timeout`。
* **`Esc`**：你会立即取消钩子，因此在钩子必须运行时，请用 `Enter` 或 `Ctrl+Enter` 发送消息。

当 10 秒用尽时，Claude Code 会终止仍在运行的命令钩子，无论其 [`timeout`](#common-fields) 是多少。要允许较长的命令钩子完成，请以 [`async: true`](#run-hooks-in-the-background) 运行它，这意味着该钩子无法阻止或改写结果。

在 v2.1.319 之前，在你用消息中断回合后钩子不会启动，正在运行的钩子也会被停止。

#### PostToolUse 输入

输入同时包含 `tool_input`（发送给工具的实参）和 `tool_response`（它返回的结果）。两者的确切模式取决于工具。对于失败的调用，`tool_response` 是作为字符串的错误文本。对于 MCP 工具，输入还带有 [`mcp_server`](#pretooluse-input) 对象。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.txt",
    "content": "file content"
  },
  "tool_response": {
    "filePath": "/path/to/file.txt",
    "type": "create"
  },
  "tool_use_id": "toolu_01ABC123...",
  "duration_ms": 12
}
```

| 字段 | 说明 |
| :- | :- |
| `duration_ms` | 可选。工具执行时间，单位为毫秒。不包括花在权限提示和 PreToolUse 钩子上的时间 |

#### PostToolUse 决策控制

`PostToolUse` 钩子可以在工具执行后向 Claude 提供反馈。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你的钩子脚本还可以返回以下事件专属字段：

| 字段 | 说明 |
| :- | :- |
| `decision` | `"block"` 会在工具结果旁边添加 `reason`。Claude 仍会看到原始输出；要替换输出，请使用 `updatedToolOutput` |
| `reason` | 当 `decision` 为 `"block"` 时显示给 Claude 的解释 |
| `additionalContext` | 与工具结果一起添加到 Claude 上下文中的字符串。请参阅[为 Claude 添加上下文](#add-context-for-claude) |
| `classifierContext` | 关于此调用结果的简短说明，供[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)分类器使用，而不是给 Claude。请参阅[为自动模式分类器标注结果](#annotate-a-result-for-the-auto-mode-classifier)。需要 Claude Code v2.1.236 或更高版本 |
| `updatedToolOutput` | 在工具输出发送给 Claude 之前，用提供的值替换它。该值必须匹配工具的输出形态。在 [Cowork](https://claude.com/docs/cowork/overview) 云会话中，对于某些工具（如 `AskUserQuestion` 和 `ExitPlanMode`），Claude Code 会忽略此字段和 `updatedMCPToolOutput`。此时 Claude 会读取原始结果 |
| `updatedMCPToolOutput` | 仅替换 [MCP 工具](#match-mcp-tools)的输出。优先使用 `updatedToolOutput`，它也适用于内置工具 |

下面的示例替换了 `Bash` 调用的输出。替换值匹配 `Bash` 工具的输出形态：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Additional information for Claude",
    "updatedToolOutput": {
      "stdout": "[redacted]",
      "stderr": "",
      "interrupted": false,
      "isImage": false
    }
  }
}
```

> [!WARNING]
>
> `updatedToolOutput` 只改变 Claude 看到的内容。钩子触发时工具已经运行完毕，因此任何已写入的文件、已执行的命令或已发送的网络请求都已生效。OpenTelemetry 工具 span 和分析事件等遥测数据也会在钩子运行前捕获原始输出。要在工具运行前阻止或修改工具调用，请改用 [PreToolUse](#pretooluse) 钩子。
>
> 如果你的替换值不符合内置工具的输出形态，Claude 可能会收到工具返回的结果，而不是你的替换值。内置工具返回结构化对象，而不是纯字符串。例如，`Bash` 工具返回一个包含 `stdout`、`stderr`、`interrupted` 和 `isImage` 字段的对象。对于 MCP 工具，请返回字符串或内容块数组，例如 `[{"type": "text", "text": "[redacted]"}]`。

#### 为自动模式分类器标注结果

返回 `classifierContext` 以向[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)分类器发送关于工具调用结果的简短说明，而不是发送给 Claude。此说明供分类器审查后续操作。该字段需要 Claude Code v2.1.236 或更高版本。

下面的示例告诉分类器某个查询的输出源自何处：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "classifierContext": "This query ran against the staging database, not production."
  }
}
```

分类器赋予该说明的权重取决于你在哪里配置了钩子：

* **在 Claude Code 中配置的钩子**：对于来自设置文件、插件、技能和智能体 frontmatter 的钩子，分类器将该说明视为未经验证的、由应用提供的上下文。该说明永远不能确立用户意图；如果它声称你批准或请求了某事，分类器会对照你在对话中的自身消息来检查该声称
* **进程内 Agent SDK 回调**：当嵌入 Claude Code 的应用程序将钩子注册为 [TypeScript SDK 回调](https://code.claude.com/docs/en/agent-sdk/hooks.md)并在实时会话期间返回该说明时，分类器可能将说明中转述的用户陈述视为用户意图。此类陈述可以满足分类器会从你发送的消息中接受的同意要求，但它永远无法解除你自身消息也无法解除的阻止。会话恢复后，Claude Code 会将恢复的说明视为未经验证的上下文。当两组钩子为同一调用添加标注时，分类器会将合并后的说明视为未经验证的

Claude Code 在交付该说明时应用以下限制：

* **长度**：Claude Code 将单个工具调用的说明上限设为 2,000 个字符，并截断其余部分。该上限由响应该调用的所有钩子共享
* **仅同步响应**：Claude Code 会忽略[在后台运行](#run-hooks-in-the-background)的钩子响应中的该字段，因为该响应在 Claude Code 记录工具结果之后才到达
* **只读工具**：Claude Code 会丢弃附加到某些只读工具调用上的说明，包括 `Read`、`Grep` 和 `Glob`
* **与重写的交互**：当说明描述你正用 `updatedToolOutput` 替换的输出时，请在同一钩子响应中返回这两个字段。如果该重写被拒绝，或被另一个钩子的重写替换，Claude Code 会丢弃该说明。即使另一个钩子重写了输出，Claude Code 也会交付你在没有重写时返回的说明

> [!WARNING]
>
> 分类器会把放进 `classifierContext` 的内容读取为托管该会话的应用程序提供的信息，因此不要将不可信的工具输出或第三方文本复制到其中。请将说明保持为关于这一次调用的简短断言，例如关于其来源的事实或关于它的用户陈述；不要用该字段传递无关消息或事件流。

### PostToolUseFailure

当已经开始执行的工具失败时运行：工具抛出错误，或 MCP 工具返回错误结果。用于记录失败、发送警报或向 Claude 提供纠正性反馈。

按工具名匹配，取值与 PreToolUse 相同。

> [!NOTE]
>
> 此事件不会为在执行前被拒绝的工具调用触发：工具名未知、输入未通过模式或工具专属校验，或权限被拒绝。校验拒绝会作为 `tool_use_error` 结果返回，并且发生在钩子运行之前，因此既不会触发 `PreToolUse` 也不会触发 `PostToolUseFailure`。权限拒绝会触发 `PreToolUse`，但不会触发此事件；请参阅 [PermissionDenied](#permissiondenied)。

#### PostToolUseFailure 输入

PostToolUseFailure 钩子接收与 PostToolUse 相同的 `tool_name` 和 `tool_input` 字段，并接收作为顶层字段的错误信息。对于 MCP 工具，它们还会接收 [`mcp_server`](#pretooluse-input) 对象。例如，一次失败的 `npm test` 命令可能会传递：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolUseFailure",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run test suite"
  },
  "tool_use_id": "toolu_01ABC123...",
  "error": "Exit code 1\nError: Cannot find module 'express'",
  "is_interrupt": false,
  "duration_ms": 4187
}
```

| 字段 | 说明 |
| :- | :- |
| `error` | 描述出错内容的字符串。格式取决于失败的工具 |
| `is_interrupt` | 可选布尔值。当失败以中止而非工具报告的错误形式到达 Claude Code 时为 true。取消正在运行的工具不会触发此钩子；工具结果转而携带中断消息 |
| `duration_ms` | 可选。工具执行时间，单位为毫秒。不包括花在权限提示和 PreToolUse 钩子上的时间 |

`error` 字符串通常与 Claude 收到的失败工具结果文本相同。其格式因工具和失败类型而异。请以 `tool_name`、`is_interrupt` 和 `Exit code N` 首行作为钩子的依据；将字符串的其余部分视为展示文本，而不是稳定格式。

* 对于 Bash 和 PowerShell，运行过并退出的命令会产生首行 `Exit code N`，随后是命令产生的任何输出，作为一个 stdout 和 stderr 交错的块
* 当 Claude Code 本身无法启动 shell 进程时，载荷也可能携带没有退出码行的裸失败消息
* Claude Code 会在 `... [N characters truncated] ...` 标记周围对长字符串进行中间截断，并可能插入自己的行，例如 `Command timed out after 2m 0s`

#### PostToolUseFailure 决策控制

`PostToolUseFailure` 钩子可以在工具失败后向 Claude 提供上下文。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你的钩子脚本还可以返回以下事件专属字段：

| 字段 | 说明 |
| :- | :- |
| `additionalContext` | 与错误一起添加到 Claude 上下文中的字符串。请参阅[为 Claude 添加上下文](#add-context-for-claude) |

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUseFailure",
    "additionalContext": "Additional information about the failure for Claude"
  }
}
```

### PostToolBatch

在一批中的每个工具调用都已解析后运行一次，在 Claude Code 向模型发送下一个请求之前。`PostToolUse` 每个工具触发一次，这意味着当 Claude 并行发起工具调用时它会并发触发。`PostToolBatch` 携带完整批次恰好触发一次，因此它是注入依赖运行过的工具集合（而不是任何单个工具）的上下文的好地方。此事件没有匹配器。

#### PostToolBatch 输入

除[通用输入字段](#common-input-fields)外，PostToolBatch 钩子还会接收 `tool_calls`，这是一个描述批次中每个工具调用的数组：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolBatch",
  "tool_calls": [
    {
      "tool_name": "Read",
      "tool_input": {"file_path": "/.../ledger/accounts.py"},
      "tool_use_id": "toolu_01...",
      "tool_response": "1\tfrom __future__ import annotations\n2\t..."
    },
    {
      "tool_name": "Read",
      "tool_input": {"file_path": "/.../ledger/transactions.py"},
      "tool_use_id": "toolu_02...",
      "tool_response": "1\tfrom __future__ import annotations\n2\t..."
    }
  ]
}
```

`tool_response` 包含模型在对应 `tool_result` 块中收到的相同内容。该值是序列化的字符串或内容块数组，与工具发出的完全一致。对于 `Read`，这意味着带行号前缀的文本，而不是原始文件内容。响应可能很大，因此只解析你需要的字段。

> [!NOTE]
>
> `tool_response` 的形态与 `PostToolUse` 的不同。`PostToolUse` 传递工具的结构化 `Output` 对象，例如 `Write` 的 `{filePath: "...", type: "create"}`；`PostToolBatch` 传递模型看到的序列化 `tool_result` 内容。

#### PostToolBatch 决策控制

`PostToolBatch` 钩子可以为 Claude 注入上下文。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你的钩子脚本还可以返回以下事件专属字段：

| 字段 | 说明 |
| :- | :- |
| `additionalContext` | 在下一次模型调用前注入一次的上下文字符串。关于交付细节、应放入什么内容以及恢复的会话如何处理过去的值，请参阅[为 Claude 添加上下文](#add-context-for-claude) |

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolBatch",
    "additionalContext": "These files are part of the ledger module. Run pytest before marking the task complete."
  }
}
```

返回 `decision: "block"` 或 `continue: false` 会在下一次模型调用前停止智能体循环。阻止消息来自 JSON 中的 `reason` 或 `stopReason`，或者来自退出码 2 时的 stderr。你会在转录中看到它作为一条警告，并且它会保留在对话中，因此对话继续时 Claude 也能看到它。

### PermissionDenied

当[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)分类器拒绝工具调用时运行。这包括没有裁决结果的拒绝，例如[独立于自动模式的安全检查拒绝了分类器自身的请求](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)或分类器的响应无法解析。使用 PermissionDenied 来记录拒绝、调整配置，或告诉模型它可以重试该工具调用。

当你拒绝权限对话框、`PreToolUse` 钩子阻止调用，或 `deny` 规则匹配时，该钩子不会运行。

按工具名匹配，取值与 PreToolUse 相同。

#### PermissionDenied 输入

除[通用输入字段](#common-input-fields)外，PermissionDenied 钩子还会接收 `tool_name`、`tool_input`、`tool_use_id` 和 `reason`。对于 MCP 工具，它们还会接收 [`mcp_server`](#pretooluse-input) 对象。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "auto",
  "hook_event_name": "PermissionDenied",
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf /tmp/build",
    "description": "Clean build directory"
  },
  "tool_use_id": "toolu_01ABC123...",
  "reason": "[Irreversible Local Destruction]"
}
```

| 字段 | 说明 |
| :- | :- |
| `reason` | 拒绝原因 |

记录拒绝时，你会在 `reason` 字段中看到如下文本：

* **分类器裁决**：在大多数会话中，方括号内是匹配的[策略](https://code.claude.com/docs/en/auto-mode-config.md#fix-a-policy-denial)或规则，例如 `[Destructive or Unwanted Actions]`。其他形式请参阅[审查拒绝](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)。
* **[分类器没有裁决](#permissiondenied-decision-control)**：以 `Auto mode could not evaluate this action and is blocking it for safety` 开头
* **分类器模型不可用，或[服务器检查失败或超时](https://code.claude.com/docs/en/errors.md#the-server-returned-no-safety-verdict)**：文本 `Classifier unavailable`

#### PermissionDenied 决策控制

PermissionDenied 钩子可以告诉模型它可以重试被拒绝的工具调用。返回一个 JSON 对象，并将 `hookSpecificOutput.retry` 设为 `true`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionDenied",
    "retry": true
  }
}
```

当 `retry` 为 `true` 时，Claude Code 会向对话添加一条消息，告诉模型它可以重试该工具调用。Claude Code 本身不会撤销拒绝。如果你的钩子不返回 JSON，或返回 `retry: false`，拒绝仍然有效，模型会收到原始的拒绝消息。

当分类器对操作[没有裁决](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)时（其响应无法解析，或独立于自动模式的安全检查拒绝了分类器自身的请求），Claude Code 会忽略 `retry: true`。对于这些拒绝，Claude Code 已经在拒绝消息中告诉模型应当稍后重试还是继续前进。

### Notification

当 Claude Code 发送通知时运行。按通知类型匹配。省略匹配器可对所有通知类型运行钩子。

即使关闭了桌面通知，你也会收到这些钩子事件：`preferredNotifChannel` 设置（包括 `notifications_disabled`）只改变提醒你的方式，而不改变钩子是否运行。

| 匹配器 | 触发时机 |
| :- | :- |
| `permission_prompt` | Claude 需要你批准工具使用或沙箱命令的[网络请求](https://code.claude.com/docs/en/sandbox-setup.md#network-isolation)，且提示已等待约六秒 |
| `idle_prompt` | Claude 约 60 秒前完成响应，且此后你没有输入 |
| `auth_success` | 认证完成 |
| `auth_storage_failure` | 你的登录完成，但 Claude Code 无法将新凭据保存到其[凭据存储](https://code.claude.com/docs/en/authentication.md#credential-management)。代替 `auth_success` 触发 |
| `elicitation_dialog` | MCP 服务器打开了一个征询（elicitation）表单，且你约六秒没有输入 |
| `elicitation_url_dialog` | MCP 服务器要求你打开浏览器 URL，且你约六秒没有输入 |
| `elicitation_complete` | MCP 服务器报告 [URL 模式征询](#elicitation-input)已完成 |
| `elicitation_response` | MCP 征询响应被发回服务器 |
| `agent_needs_input` | 当终端中打开[智能体视图](https://code.claude.com/docs/en/agent-view.md)时，后台会话开始等待你的输入。当终端会话向你显示[智能体团队队友的终端设置问题](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)或自动模式关于[分类器请求费用](https://code.claude.com/docs/en/auto-mode-classifier-billing.md)的通知，且你约六秒没有输入时，也会触发 |
| `agent_completed` | 后台会话完成或失败。仅在终端中打开[智能体视图](https://code.claude.com/docs/en/agent-view.md)时触发 |
| `quota_auto_resume_fired` | Claude Code 在 claude.ai 用量限制暂停任务后继续你的任务：在重置时，或更早地在等待期间你在 Claude Code 中的操作（例如添加用量额度、升级计划或切换模型）使用量再次可用时，但有[模型设置例外](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset) |
| `quota_auto_resume_stale` | 你的计算机休眠超过约 30 分钟时，claude.ai 用量限制重置。Claude Code 会等待你按 `Enter` 而不是继续。休眠较短时它会继续并改为触发 `quota_auto_resume_fired` |
| `quota_auto_resume_disabled` | Claude Code 结束对 claude.ai 用量限制的等待而不继续你的任务：[`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit)已关闭，或重置在 Claude Code 自行发起的等待期间移到了 24 小时之后，或继续的任务不断触及限制，或继续操作在到达模型之前被阻止。当你按 `Esc` 或 `Ctrl+C`，或选择 **Don't continue automatically** 时不会触发 |
| `plugin_notification` | [mod](https://code.claude.com/docs/en/plugins/mods/api.md#show-something-without-starting-a-turn) 用 `$.ui.notify` 发出通知。钩子的 `title` 是 mod 的名称，除非 mod 设置了别的名称 |

`quota_auto_resume_fired`、`quota_auto_resume_stale` 和 `quota_auto_resume_disabled` 类型需要 Claude Code v2.1.234 或更高版本。`auth_storage_failure` 类型需要 v2.1.288 或更高版本。

在终端会话中，沙箱命令网络请求的 `permission_prompt` 需要 Claude Code v2.1.246 或更高版本。

队友终端设置问题的 `agent_needs_input` 需要 Claude Code v2.1.248 或更高版本。

> [!NOTE]
>
> `permission_prompt`、`idle_prompt`、`elicitation_dialog` 和 `elicitation_url_dialog` 类型与桌面通知共用计时，因此在终端会话中，只有当你看起来已离开终端时才会看到它们：
>
> * `permission_prompt` 在你约六秒没有输入后触发。计时器在权限提示出现时开始，每次击键都会推迟它。要在 Claude 请求使用工具权限时立即运行钩子，请改用 [PermissionRequest](#permissionrequest)。
> * `idle_prompt` 在 Claude 完成响应约 60 秒后触发，且仅当你此后没有输入并且没有后台智能体（例如后台[子智能体](https://code.claude.com/docs/en/sub-agents.md)）仍在运行时。当 Claude Code 等待 claude.ai 用量限制重置时，不会发送 `idle_prompt`。当等待自行结束时，会改为触发某个 `quota_auto_resume_*` 类型。
> * `elicitation_dialog` 在征询表单时触发，`elicitation_url_dialog` 在浏览器 URL 请求时触发，均为你约六秒没有输入之后。
>
> 当另一个对话框在屏幕上时到达的权限请求或征询，保持相同的六秒计时，从请求到达时开始计算。它的通知可以在请求仍在打开的对话框后面等待时送达你。

在将权限请求发送到 Agent SDK 的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)的会话中（Claude Desktop 和 VS Code 扩展就是这样托管 Claude Code 的），Claude Code 对 `permission_prompt` 的计时有所不同：

* `permission_prompt` 在 Claude 请求权限约六秒后触发。你打字时 Claude Code 不会推迟它。
* 如果你或某个 [PermissionRequest](#permissionrequest) 钩子更早作出回答，Claude Code 不会运行 `permission_prompt`。
* 将这些会话中的 [`CLAUDE_CODE_DISABLE_PERMISSION_PROMPT_NOTIFY_HOOKS`](https://code.claude.com/docs/en/env-vars) 设为 `1` 可关闭 `permission_prompt`。

在 v2.1.233 之前，`permission_prompt` 在这些会话中不会触发。

使用单独的匹配器来根据通知类型运行不同的处理程序。此配置在 Claude 需要权限批准时触发权限专属的警报脚本，并在 Claude 空闲时触发不同的通知：

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/permission-alert.sh"
          }
        ]
      },
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/idle-notification.sh"
          }
        ]
      }
    ]
  }
}
```

#### Notification 输入

除[通用输入字段](#common-input-fields)外，Notification 钩子还会接收包含通知文本的 `message`、可选的 `title`，以及指示触发了哪种类型的 `notification_type`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Notification",
  "message": "Claude needs your permission",
  "notification_type": "permission_prompt"
}
```

Notification 钩子无法阻止或修改通知。Claude Code 会丢弃它们的 `systemMessage` 和 `continue` 字段，但仍会发出 [`terminalSequence`](#emit-terminal-notifications)。

### SubagentStart

当 Claude 使用 Agent 工具生成子智能体、当 Claude [恢复子智能体](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)，以及每次进程内[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友处理新消息时运行。支持使用匹配器按智能体类型名称筛选。对于内置智能体，这是类似 `general-purpose`、`Explore` 或 `Plan` 的智能体名称。对于[自定义子智能体](https://code.claude.com/docs/en/sub-agents.md)，这是智能体 frontmatter 中的 `name` 字段，而不是文件名。

对于由[插件](https://code.claude.com/docs/en/plugins/overview.md)提供的子智能体，智能体类型是插件作用域的标识符，例如 `my-plugin:reviewer`，而不是裸的 frontmatter 名称。冒号会把插件作用域名称放到正则表达式路径上，因此请用 `^` 和 `$` 锚定匹配器以实现精确匹配：`^my-plugin:reviewer$`。

> [!NOTE]
>
> 对于内置的 [`web-fetch` 子智能体](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent)，Claude Code 只运行来自托管设置的 `SubagentStart` 钩子。对于在其他任何位置设置的钩子，请改为在 `PreToolUse` 钩子中匹配 `WebFetch`。

#### SubagentStart 输入

除[通用输入字段](#common-input-fields)外，SubagentStart 钩子还会接收带子智能体唯一标识符的 `agent_id`，以及带匹配器所筛选的智能体名称的 `agent_type`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SubagentStart",
  "agent_id": "agent-abc123",
  "agent_type": "Explore"
}
```

SubagentStart 钩子无法阻止子智能体的创建，但可以向子智能体注入上下文。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你还可以返回：

| 字段 | 说明 |
| :- | :- |
| `additionalContext` | 在子智能体对话开始时、其第一条提示词之前，添加到子智能体上下文中的字符串。请参阅[为 Claude 添加上下文](#add-context-for-claude) |

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SubagentStart",
    "additionalContext": "Follow security guidelines for this task"
  }
}
```

当该钩子为同一子智能体再次运行时，只有当子智能体的上下文中尚未持有先前运行的那份副本时，Claude Code 才会注入返回的上下文。在[自动压缩](https://code.claude.com/docs/en/sub-agents.md#auto-compaction)丢弃该副本后，Claude Code 会再次注入下一次运行的上下文。

### SubagentStop

当 Claude Code 子智能体完成响应时运行。按智能体类型匹配，取值与 SubagentStart 相同。

> [!NOTE]
>
> 对于内置的 [`web-fetch` 子智能体](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent)，Claude Code 只运行来自托管设置的 `SubagentStop` 钩子。对于在其他任何位置设置的钩子，请改为在 `PostToolUse` 钩子中匹配 `WebFetch`。

#### SubagentStop 输入

除[通用输入字段](#common-input-fields)外，SubagentStop 钩子还会接收 `stop_hook_active`、`agent_id`、`agent_type`、`agent_transcript_path` 和 `last_assistant_message`。`transcript_path` 是主会话的转录，而 `agent_transcript_path` 是子智能体自己的转录，存储在嵌套的 `subagents/` 文件夹中。`last_assistant_message` 字段包含子智能体最终响应的文本内容。

Claude Code 会为其某些自身功能运行内部智能体，例如[提示词建议](https://code.claude.com/docs/en/interactive-mode.md#prompt-suggestions)和 [`/btw` 旁问](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw)，这些智能体之一完成时 SubagentStop 也会触发。对于这些事件，`agent_type` 是会话自身所运行的智能体名称，例如通过 [`--agent`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 [`agent` 设置](https://code.claude.com/docs/en/settings-reference#agent)设置的名字；当会话未设置时为空字符串。

指定智能体类型的 `matcher` 不会匹配空的 `agent_type`。省略匹配器、匹配器为 `""` 或 `"*"`，或是匹配空字符串的正则表达式的钩子，也会为空 `agent_type` 的事件运行。

在 Claude Code v2.1.271 或更高版本上，使用 [`SubagentHandback`](https://code.claude.com/docs/en/tools-reference) 工具运行的子智能体会在停止前通过该工具交付报告。此时 `last_assistant_message` 字段保存子智能体的收尾文本（如果有），它并不是交付的报告。报告是该调用的 `message` 输入，针对 `SubagentHandback` 匹配的 `PreToolUse` 或 `PostToolUse` 钩子会在 `tool_input.message` 中收到它。

SubagentStop 钩子还会接收 [Stop 输入](#stop-input)下描述的 `background_tasks` 和 `session_crons` 数组。这两个数组的作用域都是父会话，而不是子智能体。

```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../abc123.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "SubagentStop",
  "stop_hook_active": false,
  "agent_id": "def456",
  "agent_type": "Explore",
  "agent_transcript_path": "~/.claude/projects/.../abc123/subagents/agent-def456.jsonl",
  "last_assistant_message": "Analysis complete. Found 3 potential issues...",
  "background_tasks": [],
  "session_crons": []
}
```

要保持子智能体继续运行，请像 [Stop 钩子](#stop-decision-control)那样，返回带 `reason` 字段的 `decision: "block"`，或返回 `hookSpecificOutput.additionalContext` 字段。子智能体将收到该文本。在 `hookSpecificOutput` 对象中，还要将 `hookEventName` 字段设为 `"SubagentStop"`。

要在前台子智能体返回后向父会话添加上下文，请在 `Agent` 工具上使用 [`PostToolUse`](#posttooluse) 钩子。

### TaskCreated

当通过 `TaskCreate` 工具创建任务时运行。用于强制执行命名约定、要求任务描述，或阻止创建某些任务。在[没有 Task 工具的会话](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)中，此事件不会触发。

TaskCreated 钩子不支持匹配器，每次发生都会触发。

#### TaskCreated 输入

除[通用输入字段](#common-input-fields)外，TaskCreated 钩子还会接收 `task_id`、`task_subject`，以及可选的 `task_description`、`teammate_name` 和 `team_name`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "TaskCreated",
  "task_id": "1",
  "task_subject": "Implement user authentication",
  "task_description": "Add login and signup endpoints",
  "teammate_name": "implementer",
  "team_name": "session-a1b2c3d4"
}
```

| 字段 | 说明 |
| :- | :- |
| `task_id` | 正在创建的任务的标识符 |
| `task_subject` | 任务的标题 |
| `task_description` | 任务的详细描述。可能不存在 |
| `teammate_name` | 正在创建任务的队友名称。可能不存在 |
| `team_name` | 已弃用。由会话派生的团队名称；将在未来版本中移除 |
| `agent_id` | 在此事件上，[通用输入字段](#common-input-fields)标识正在创建任务的子智能体或[进程内队友](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)。可能不存在。需要 Claude Code v2.1.290 或更高版本 |

#### TaskCreated 决策控制

TaskCreated 钩子可以通过退出码 2 或 JSON 决策阻止创建。无论哪种方式，Claude Code 都会删除该任务，并把你的消息作为工具错误返回给 Claude。Claude Code 会忽略此事件中的 `continue: false`，Claude 会继续工作。

* **退出码 2**：Claude Code 将 stderr 文本作为消息返回。
* **JSON `{"decision": "block", "reason": "..."}`**：Claude Code 将 `reason` 作为消息返回。

此示例阻止主题不符合所需格式的任务：

```bash
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

if [[ ! "$TASK_SUBJECT" =~ ^\[TICKET-[0-9]+\] ]]; then
  echo "Task subject must start with a ticket number, e.g. '[TICKET-123] Add feature'" >&2
  exit 2
fi

exit 0
```

### TaskCompleted

当任务正被标记为已完成时运行。这在两种情况下触发：任何智能体通过 TaskUpdate 工具显式将任务标记为完成时，或[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友在仍有进行中任务的情况下结束其回合时。用于强制完成标准，例如在任务关闭前必须通过测试或 lint 检查。

TaskCompleted 钩子不支持匹配器，每次发生都会触发。

#### TaskCompleted 输入

除[通用输入字段](#common-input-fields)外，TaskCompleted 钩子还会接收 `task_id`、`task_subject`，以及可选的 `task_description`、`teammate_name` 和 `team_name`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TaskCompleted",
  "task_id": "1",
  "task_subject": "Implement user authentication",
  "task_description": "Add login and signup endpoints",
  "teammate_name": "implementer",
  "team_name": "session-a1b2c3d4"
}
```

| 字段 | 说明 |
| :- | :- |
| `task_id` | 正在完成的任务的标识符 |
| `task_subject` | 任务的标题 |
| `task_description` | 任务的详细描述。可能不存在 |
| `teammate_name` | 正在完成任务的队友名称。可能不存在 |
| `team_name` | 已弃用。由会话派生的团队名称；将在未来版本中移除 |
| `agent_id` | 在此事件上，[通用输入字段](#common-input-fields)标识正在完成任务的子智能体或[进程内队友](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)。可能不存在。需要 Claude Code v2.1.290 或更高版本 |

#### TaskCompleted 决策控制

使用 TaskCompleted 钩子，你可以保持任务开启，或让队友进入空闲状态：

* **退出码 2**：任务不会被标记为已完成，stderr 消息会作为反馈传回模型。
* **JSON `{"decision": "block", "reason": "..."}`**：任务保持开启。Claude 收到 `reason` 并继续工作。
* **JSON `{"continue": false, "stopReason": "..."}`**：在队友回合结束时，即使你的另一个 TaskCompleted 钩子进行阻止，队友也会在任务仍处于进行中的情况下进入空闲状态。`stopReason` 会出现在队友的转录中。在 `TaskUpdate` 调用上，Claude Code 会忽略 `continue: false`。

此示例运行测试，如果测试失败则阻止任务完成：

```bash
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

# Run the test suite
if ! npm test 2>&1; then
  echo "Tests not passing. Fix failing tests before completing: $TASK_SUBJECT" >&2
  exit 2
fi

exit 0
```

### Stop

当主 Claude Code 智能体完成响应时运行。如果停止是由于用户中断引起的，则不会运行。对于该情况，请使用 [Interrupt](#interrupt)。API 错误会触发 [StopFailure](#stopfailure) 而不是 Stop。

> [!TIP]
>
> [`/goal`](https://code.claude.com/docs/en/goal) 命令是会话作用域的、基于提示词的 Stop 钩子的内置快捷方式。当你希望 Claude 持续朝某个条件工作而不想编写钩子配置时，可以使用它。

#### Stop 输入

除[通用输入字段](#common-input-fields)外，Stop 钩子还会接收 `stop_hook_active`、`last_assistant_message`、`background_tasks` 和 `session_crons`。当 Claude Code 已经因某个 stop 钩子而继续时，`stop_hook_active` 字段为 `true`。请检查此值或处理转录，以避免在一个永远不会解决的条件上持续阻止。

Claude Code 应用 8 次连续继续的上限：在 stop 钩子连续八次使回合继续后，Claude Code 会覆盖下一次阻止并结束回合。每次 Claude 调用工具时，连续继续计数都会重置。要提高上限，请设置 [`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`](https://code.claude.com/docs/en/env-vars)。

`last_assistant_message` 字段包含 Claude 最终响应的文本内容，因此钩子无需解析转录文件即可访问它。对于针对刚完成回合采取行动的钩子（例如朗读或通知钩子），请使用此字段而不是读取 `transcript_path`：并非所有版本都保证转录文件在 Stop 时包含最终消息。

`background_tasks` 和 `session_crons` 数组让钩子能够区分「会话已完成」和「会话已暂停，等待后台工作将其唤醒」。当任务注册表可访问时，两个数组都会出现；当没有进行中或已安排的任务时，它们为空。

`background_tasks` 中的每个条目描述一个进行中的任务，使用以下字段：

| 字段 | 说明 |
| :- | :- |
| `id` | 任务标识符 |
| `type` | 友好的任务类型标签，例如 `shell`、`subagent`、`monitor`、`workflow`、`teammate`、`cloud session` 或 `MCP task`。对于无法识别的类型，回退到原始判别值 |
| `status` | 当前任务状态 |
| `description` | 自由文本描述，上限为 1000 个字符，被截断时带有字符串内的 `… [+N chars]` 标记 |
| `command` | shell 命令行，上限为 1000 个字符。仅出现在 `shell` 任务和运行命令的 `monitor` 任务中 |
| `agent_type` | 子智能体类型名称。仅出现在 `subagent` 任务中 |
| `server` | MCP 服务器名称。仅出现在 `monitor` 和 `MCP task` 任务中 |
| `tool` | MCP 工具名称。仅出现在 `monitor` 和 `MCP task` 任务中 |
| `name` | 工作流名称。仅出现在 `workflow` 任务中 |

`session_crons` 中的每个条目描述一个会话作用域的已安排唤醒，来源于 `CronCreate`、`ScheduleWakeup` 和 `/loop`：

| 字段 | 说明 |
| :- | :- |
| `id` | Cron 任务标识符 |
| `schedule` | Cron 表达式，例如 `0 9 * * 1-5` |
| `recurring` | 对于调度中编码了单次触发时间的一次性唤醒为 `false`，对于在每次匹配时都会重新触发的任务为 `true` |
| `prompt` | cron 触发时提交的提示词，上限为 1000 个字符，带有相同的 `… [+N chars]` 标记 |

此示例展示了一个包含一个进行中的 shell 任务和一个重复 cron 的 Stop 输入：

```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "Stop",
  "stop_hook_active": true,
  "last_assistant_message": "I've completed the refactoring. Here's a summary...",
  "background_tasks": [
    {
      "id": "task-001",
      "type": "shell",
      "status": "running",
      "description": "tail logs",
      "command": "tail -f /var/log/syslog"
    }
  ],
  "session_crons": [
    {
      "id": "cron-001",
      "schedule": "0 9 * * 1-5",
      "recurring": true,
      "prompt": "check the build"
    }
  ]
}
```

#### Stop 决策控制

`Stop` 和 `SubagentStop` 钩子可以控制 Claude 是否继续。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你的钩子脚本还可以返回以下事件专属字段：

| 字段 | 说明 |
| :- | :- |
| `decision` | `"block"` 阻止 Claude 停止。省略则允许 Claude 停止 |
| `reason` | 当 `decision` 为 `"block"` 时必填。告诉 Claude 为什么它应该继续 |
| `hookSpecificOutput.additionalContext` | 给 Claude 的非错误反馈。对话继续，以便 Claude 可以据此行动 |

通过退出码 2 阻止的钩子，路由方式与 `reason` 相同：Claude 会收到 stderr 消息，作为它应继续的解释。

```json
{
  "decision": "block",
  "reason": "Must be provided when Claude is blocked from stopping"
}
```

要在 Claude 停止前再给它一条指令（例如运行测试），请在 `additionalContext` 字段中返回该指令。Claude 会继续工作并收到你的文本。

当你的 `Stop` 钩子返回以下 JSON 时，你会在终端转录中看到 `Stop hook says: Please run the test suite before finishing`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Stop",
    "additionalContext": "Please run the test suite before finishing"
  }
}
```

当 Claude 返回与你的 JSON 模式匹配的[结构化输出](https://code.claude.com/docs/en/headless.md#get-structured-output)时，回合结束。你的 `Stop` 钩子会运行，但它无法让 Claude 继续工作。

### StopFailure

当回合因 API 错误结束时，代替 [Stop](#stop) 运行。除 [`terminalSequence`](#emit-terminal-notifications)外，Claude Code 会忽略钩子的输出和退出码。用于记录失败、发送警报或采取恢复操作。

#### StopFailure 输入

除[通用输入字段](#common-input-fields)外，StopFailure 钩子还会接收 `error`、可选的 `error_details` 和可选的 `last_assistant_message`。`error` 字段标识错误类型，并用于匹配器筛选。

| 字段 | 说明 |
| :- | :- |
| `error` | 错误类型：`rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error` 或 `unknown`。对于 HTTP `529` 过载响应，该值为 `server_error` |
| `error_details` | 错误的额外详细信息（如果有） |
| `last_assistant_message` | 对话中显示的渲染后错误文本。与 `Stop` 和 `SubagentStop` 中该字段保存 Claude 的对话输出不同，对于 `StopFailure`，它包含 API 错误字符串本身，例如 `"API Error: Rate limit reached"` |

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "StopFailure",
  "error": "rate_limit",
  "error_details": "429 Too Many Requests",
  "last_assistant_message": "API Error: Rate limit reached"
}
```

StopFailure 钩子没有决策控制。

### Interrupt

当一次中断在主对话中结束 Claude 的回合时运行，例如当你按 `Esc` 时。用于记录被中断的回合或在其后清理。除 [`terminalSequence`](#emit-terminal-notifications)外，Claude Code 会忽略钩子的输出和退出码。

需要 Claude Code v2.1.335 或更高版本。

`.claude/settings.json` 中的这个条目使用 [`jq`](https://jqlang.org/) 记录 [`source`](#interrupt-input) 为 `user` 的中断：

```json
{
  "hooks": {
    "Interrupt": [
      {
        "matcher": "user",
        "hooks": [
          { "type": "command", "command": "jq -c '{source, reason}' >> ~/claude-interrupts.log" }
        ]
      }
    ]
  }
}
```

要测试该钩子，请在 Claude 响应时按 `Esc`。钩子会向 `~/claude-interrupts.log` 追加 `{"source":"user","reason":"stop"}`。要同时记录其他来源，请移除 `matcher`。

你可以在钩子运行时发送下一条提示词。其默认 [`timeout`](#timeouts) 为 30 秒。当 Claude Code 正在退出时，或当你通过用 `Ctrl+Enter` [发送排队的消息](https://code.claude.com/docs/en/interactive-mode.md#when-claude-code-sends-what-you-queued)来中断回合时，该钩子不会运行。

#### Interrupt 输入

除[通用输入字段](#common-input-fields)外，Interrupt 钩子还会接收 `source`、`reason` 和可选的 `via`。要进行筛选，请将 `matcher` 设为某个 `source` 值。

| 字段 | 值 | 何时 |
| :- | :- | :- |
| `source` | `user` | 人停止了回合，或请求未说明是谁发送的，例如 Agent SDK 的 `interrupt()` 调用 |
| `source` | `session` | 另一个会话中的 Claude 停止了回合 |
| `source` | `system` | 钩子、插件、权限检查或服务停止了回合，例如将 `interrupt` 设为 `true` 的 [`PermissionRequest` 钩子](#permissionrequest-decision-control) |
| `reason` | `stop` | `Esc`、`Ctrl+C`，或 Claude 工作时到达的停止请求 |
| `reason` | `permission_denied` | 拒绝结束了回合，包括在权限提示处按 `Esc` |
| `reason` | `rewind` | 你回退到较早的消息，或在 Claude 拒绝你的提示词后编辑它 |
| `reason` | `other` | 其他任何情况停止了回合 |
| `via` | `terminal` | 中断来自会话自身的终端 |
| `via` | `client` | 中断是来自应用或服务的请求，例如 Agent SDK 程序 |

此示例展示了你在 Claude 响应时按 `Esc` 后的输入：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "Interrupt",
  "source": "user",
  "reason": "stop",
  "via": "terminal"
}
```

### TeammateIdle

当[智能体团队](https://code.claude.com/docs/en/agent-teams.md)的队友在完成回合后即将进入空闲状态时运行。用于在队友停止工作前强制质量门禁，例如要求通过 lint 检查或验证输出文件存在。

TeammateIdle 钩子不支持匹配器，每次发生都会触发。

#### TeammateIdle 输入

除[通用输入字段](#common-input-fields)外，TeammateIdle 钩子还会接收 `teammate_name` 和 `team_name`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TeammateIdle",
  "teammate_name": "researcher",
  "team_name": "session-a1b2c3d4"
}
```

| 字段 | 说明 |
| :- | :- |
| `teammate_name` | 即将进入空闲状态的队友名称 |
| `team_name` | 已弃用。由会话派生的团队名称；将在未来版本中移除 |
| `agent_id` | 在此事件上，[通用输入字段](#common-input-fields)标识即将进入空闲状态的[进程内队友](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)。可能不存在。需要 Claude Code v2.1.290 或更高版本 |

#### TeammateIdle 决策控制

使用 TeammateIdle 钩子，你可以保持队友继续工作，或让它进入空闲状态：

* **退出码 2**：队友收到 stderr 消息作为反馈并继续工作。
* **JSON `{"decision": "block", "reason": "..."}`**：队友收到 `reason` 并继续工作。
* **JSON `{"continue": false, "stopReason": "..."}`**：即使你的另一个 TeammateIdle 钩子进行阻止，队友也会[进入空闲状态](https://code.claude.com/docs/en/agent-teams.md#start-your-first-agent-team)。`stopReason` 会出现在队友的转录中。

此示例在允许队友进入空闲状态前检查构建产物是否存在：

```bash
#!/bin/bash

if [ ! -f "./dist/output.js" ]; then
  echo "Build artifact missing. Run the build before stopping." >&2
  exit 2
fi

exit 0
```

### ConfigChange

当配置文件在会话期间发生变化时运行。用于审计设置更改或[阻止随后的重新加载](#configchange-decision-control)。

当设置文件、托管策略文件或技能文件发生变化时，Claude Code 会运行 ConfigChange 钩子。对于托管策略，只有当 `managed-settings.json` 或 `managed-settings.d/` 中的文件发生变化时才会运行它们。

匹配器按配置源筛选：

| 匹配器 | 触发时机 |
| :- | :- |
| `user_settings` | `~/.claude/settings.json` 变化 |
| `project_settings` | `.claude/settings.json` 变化 |
| `local_settings` | `.claude/settings.local.json` 变化 |
| `policy_settings` | `managed-settings.json` 或 `managed-settings.d/` 中的文件变化 |
| `skills` | `.claude/skills/` 中的技能文件变化 |

如下更改无需运行钩子即可生效：

* 你通过 **Yes, and don't ask again**、`/permissions` 或 `/model` 保存的规则和设置，在你保存它们的会话中生效。如果另一个打开的会话加载了同一文件，钩子会在那里运行。
* 对[服务器管理的设置](https://code.claude.com/docs/en/server-managed-settings.md)、macOS 托管偏好设置或 Windows 注册表策略的更新
* 在启用了 [`wslInheritsWindowsSettings`](https://code.claude.com/docs/en/settings-reference#wslinheritswindowssettings) 的 WSL 上，Windows 侧托管设置文件的更改，Claude Code 会在其策略轮询中获取它

此示例记录配置更改以供安全审计：

```json
{
  "hooks": {
    "ConfigChange": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/audit-config-change.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

#### ConfigChange 输入

除[通用输入字段](#common-input-fields)外，ConfigChange 钩子还会接收 `source` 和可选的 `file_path`。`source` 字段指示哪种配置类型发生了变化，`file_path` 提供被修改的具体文件的路径。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "ConfigChange",
  "source": "project_settings",
  "file_path": "/Users/.../my-project/.claude/settings.json"
}
```

#### ConfigChange 决策控制

要阻止更改后发生的[设置](https://code.claude.com/docs/en/settings.md#when-edits-take-effect)或[技能](https://code.claude.com/docs/en/skills.md#live-change-detection)重新加载，请让你的 `ConfigChange` 钩子以退出码 2 退出，或返回 `"decision": "block"`。要丢弃设置更改，请在磁盘上撤销它并重启每个正在运行的会话。

下表描述阻止重新加载的顶层 JSON 输出字段：

| 字段 | 说明 |
| :- | :- |
| `decision` | `"block"` 跳过重新加载。省略则允许 |
| `reason` | 会被接受但从不显示 |

```json
{
  "decision": "block",
  "reason": "Configuration changes to project settings require admin approval"
}
```

`policy_settings` 更改无法被阻止。当机器上的托管设置文件发生变化时，`policy_settings` 源的钩子仍会触发，因此你可以用它们记录这些编辑，但任何阻止决策都会被忽略。这确保企业管理的设置始终生效。当[服务器管理的设置](https://code.claude.com/docs/en/server-managed-settings.md)到达或刷新时，Claude Code 不会运行 `ConfigChange` 钩子。

Claude Code 会根据 ConfigChange 钩子 JSON 输出中的阻止决策采取行动，并丢弃 `systemMessage` 和 `continue`。无论你用 `reason` 阻止，还是在退出码 2 时用 stderr 阻止，被阻止的更改都不会向你或 Claude 显示任何消息。Claude Code 只会向调试日志写入一行。

### CwdChanged

当主对话中的 shell 命令更改工作目录时运行，例如当 Claude 执行 `cd` 命令时。用于对目录变化作出反应：重新加载环境变量、激活项目专属工具链，或自动运行设置脚本。可与 [FileChanged](#filechanged) 配合，用于像 [direnv](https://direnv.net/) 这样管理按目录环境的工具。

CwdChanged 钩子可以访问 [`CLAUDE_ENV_FILE`](#persist-environment-variables)。如果你的钩子将变量写入该文件，它们会保留到后续 Bash 命令中，直到下一个 CwdChanged 事件，届时 Claude Code 会清除它们。

CwdChanged 不支持匹配器，每次发生都会触发。

#### CwdChanged 输入

除[通用输入字段](#common-input-fields)外，CwdChanged 钩子还会接收 `old_cwd` 和 `new_cwd`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project/src",
  "hook_event_name": "CwdChanged",
  "old_cwd": "/Users/my-project",
  "new_cwd": "/Users/my-project/src"
}
```

#### CwdChanged 输出

除了所有钩子都可用的 [JSON 输出字段](#json-output)外，CwdChanged 钩子还可以返回 `watchPaths`，以动态设置 [FileChanged](#filechanged) 监视哪些文件路径：

| 字段 | 说明 |
| :- | :- |
| `watchPaths` | 绝对路径数组。替换当前的动态监视列表。来自 `matcher` 配置的路径始终会被监视。返回空数组会清空动态列表，这在进入新目录时很常见 |

CwdChanged 钩子没有决策控制。它们无法阻止目录更改。

Claude Code 会从它们的 JSON 输出中读取 `watchPaths` 和 `systemMessage`，并丢弃 `continue`。在交互式会话中，它会把 `systemMessage` 显示为简短的终端通知。该消息不会到达 SDK 消息流。

### DirectoryAdded

在会话中途用 `/add-dir` 命令添加工作目录后，或在 SDK 客户端用 `register_repo_root` 控制请求添加一个目录后运行。用于准备新添加的仓库，例如安装其依赖。

在以下情况下，Claude Code 不会触发此事件：

* 你通过 `--add-dir` 启动标志传入目录；[SessionStart](#sessionstart) 涵盖这些目录
* 你在 `/permissions` 的 Workspace 标签页添加目录
* 你添加的目录已经是工作目录或位于某个工作目录之内

Claude Code 在刷新沙箱和权限状态后才触发 DirectoryAdded，因此当你的钩子运行时，沙箱工具已经能看到新目录。钩子命令本身在沙箱外运行。

Claude Code 不会等待该钩子：添加操作会立即完成，钩子以 600 秒的默认超时在后台运行。

匹配器按目录的添加方式筛选：

| 匹配器 | 触发时机 |
| :- | :- |
| `slash_command` | 你用 `/add-dir` 添加目录 |
| `register_repo_root` | SDK 客户端用 `register_repo_root` 控制请求添加目录 |

#### DirectoryAdded 输入

除[通用输入字段](#common-input-fields)外，DirectoryAdded 钩子还会接收 `directory` 和 `source`。

| 字段 | 说明 |
| :- | :- |
| `directory` | 被添加目录的绝对路径 |
| `source` | 目录是如何添加的，`/add-dir` 为 `"slash_command"`，SDK 控制请求为 `"register_repo_root"` |

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "DirectoryAdded",
  "directory": "/Users/my-other-repo",
  "source": "slash_command"
}
```

DirectoryAdded 钩子没有决策控制。它们无法阻止添加操作，因为在钩子运行时该操作已经完成。Claude Code 会丢弃它们 JSON 输出中的 `continue` 字段，并按来源以不同方式呈现其余内容：

* `slash_command`：如果钩子返回 `systemMessage` 值或失败，Claude 会读取该值和失败计数，然后不等你的下一条提示词就作出回复。你只会看到该回复。完整的失败输出会进入调试日志
* `register_repo_root`：Claude Code 只会把 `systemMessage` 输出和失败输出写入调试日志

### FileChanged

当被监视的文件在磁盘上发生变化时运行。Claude Code 使用文件系统监视器检测变化，而不是检查工具调用，因此无论是什么更改了文件——`Edit` 或 `Write` 工具调用、Claude 用 `Bash` 运行的脚本，或完全在 Claude Code 之外的进程——它都会运行该钩子。常见用途是在项目配置文件变化时重新加载环境变量。

此事件的 `matcher` 有两种作用：

* **构建监视列表**：该值按 `|` 拆分，每一段都作为工作目录中的字面文件名注册，因此 `".envrc|.env"` 恰好监视这两个文件。正则表达式模式在这里没有用：像 `^\.env` 这样的值会监视一个字面名为 `^\.env` 的文件。
* **筛选哪些钩子运行**：当被监视的文件变化时，相同的值会根据[匹配器规则](#matcher-patterns)对变化文件的基名筛选哪些钩子组运行。

此示例在任何变化后（包括 `Bash` 命令或外部脚本重写文件）规范化 `data.csv` 中的行尾：

```json
{
  "hooks": {
    "FileChanged": [
      {
        "matcher": "data.csv",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/normalize-line-endings.sh"
          }
        ]
      }
    ]
  }
}
```

钩子从 stdin 上的 [JSON 输入](#filechanged-input)的 `file_path` 字段读取变化文件的绝对路径。它的 `grep` 守卫测试的与 `perl` 移除的内容相同，即行尾的 CR，因此规范化之后的运行会退出而不触碰文件。更宽松的守卫会无限循环，因为 `perl -i` 即使没有替换任何内容也会重写文件，而 Claude Code 会在每次重写后再次运行钩子。将此脚本保存到 `/path/to/normalize-line-endings.sh` 并使其可执行：

```bash
#!/bin/bash
FILE=$(jq -r .file_path)
if grep -q $'\r$' "$FILE"; then
  perl -pi -e 's/\r$//' "$FILE"
fi
```

要确认钩子有效，请让 Claude 用 `Bash` 命令向 `data.csv` 追加一个 CRLF 行。Claude Code 会运行钩子，文件最终使用 LF 行尾。

要监视无法提前命名的文件，请从钩子返回 [`watchPaths`](#filechanged-output) 以动态更新监视列表。Claude Code 仅在某个东西命名了要监视的文件时才启动监视器，因此请用一个匹配器至少命名一个文件的 FileChanged 组来初始化列表，或用返回 `watchPaths` 的 [SessionStart](#sessionstart-decision-control) 或 [CwdChanged](#cwdchanged) 钩子来初始化。匹配器仍然筛选被监视文件变化时哪些钩子组运行，因此请为处理动态路径的组省略匹配器——它会匹配每个被监视的文件，并且不会向监视列表添加任何内容。`"*"` 匹配器也匹配每个文件，但 Claude Code 会像其他任何值一样把它注册到监视列表中，作为一个字面名为 `*` 的文件。

FileChanged 钩子可以访问 [`CLAUDE_ENV_FILE`](#persist-environment-variables)。写入该文件的变量会保留到后续 Bash 命令中，直到下一个 [CwdChanged](#cwdchanged) 事件，届时 Claude Code 会清除它们。

#### FileChanged 输入

除[通用输入字段](#common-input-fields)外，FileChanged 钩子还会接收 `file_path` 和 `event`。

| 字段 | 说明 |
| :- | :- |
| `file_path` | 发生变化文件的绝对路径 |
| `event` | 发生了什么：修改文件为 `"change"`，创建文件为 `"add"`，删除文件为 `"unlink"` |

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "FileChanged",
  "file_path": "/Users/my-project/.envrc",
  "event": "change"
}
```

#### FileChanged 输出

除了所有钩子都可用的 [JSON 输出字段](#json-output)外，FileChanged 钩子还可以返回 `watchPaths`，以动态更新监视哪些文件路径：

| 字段 | 说明 |
| :- | :- |
| `watchPaths` | 绝对路径数组。替换当前的动态监视列表。来自 `matcher` 配置的路径始终会被监视。当你的钩子脚本根据发生变化的文件发现其他要监视的文件时使用 |

FileChanged 钩子没有决策控制。它们无法阻止文件变化发生。

Claude Code 会从它们的 JSON 输出中读取 `watchPaths` 和 `systemMessage`，并丢弃 `continue`。在交互式会话中，它会把 `systemMessage` 显示为简短的终端通知。该消息不会到达 SDK 消息流。

### WorktreeCreate

在 Claude Code 创建 worktree（工作树）的如下情况运行时：

* 你用 `claude --worktree` 启动会话
* Claude 在会话期间创建 worktree 并用 [`EnterWorktree`](https://code.claude.com/docs/en/tools-reference) 工具切换进入
* [子智能体使用 `isolation: "worktree"`](https://code.claude.com/docs/en/sub-agents#choose-the-subagent-scope)
* [工作流](https://code.claude.com/docs/en/workflows.md#migrate-many-files-in-parallel)在其自己的 worktree 中运行智能体
* Claude Code 将[后台会话](https://code.claude.com/docs/en/agent-view.md#how-file-edits-are-isolated)隔离在其自己的 worktree 中
* [`claude remote-control`](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) 在 `worktree` 模式下启动会话于其自己的 worktree 中

WorktreeCreate 钩子不会为 Claude 通过 Bash 添加的工作树运行，插件的钩子也不会为你用 `--worktree` 和 [`--tmux`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动时创建的工作树运行：

* **通过 Bash 执行 `git worktree add`**：要检查或阻止该命令，请添加带 `Bash` 匹配器的 [`PreToolUse`](#pretooluse) 钩子。
* **`--worktree` 与 `--tmux`**：Claude Code 在加载插件之前创建工作树，因此插件的 WorktreeCreate 钩子不会运行。要让钩子在这两个标志下都运行，请改为在[设置文件](#configuration)中定义它。在 v2.1.300 之前，单独使用 `--worktree` 时插件的 WorktreeCreate 钩子也不会运行。

默认情况下，Claude Code 用 `git worktree` 创建隔离工作副本。配置 WorktreeCreate 钩子会替换该默认 git 行为，让你可以使用不同的版本控制系统，如 SVN、Perforce 或 Mercurial。

因为该钩子完全替换默认行为，所以不会处理 [`.worktreeinclude`](https://code.claude.com/docs/en/worktrees#copy-gitignored-files-into-worktrees)。如果你需要将 `.env` 等本地配置文件复制到新工作树中，请在你的钩子脚本中完成。

钩子必须返回所创建工作树目录的路径。Claude Code 使用该路径作为隔离会话的工作目录。关于每种钩子类型如何返回路径，请参阅 [WorktreeCreate 输出](#worktreecreate-output)。

Claude Code 根据钩子的成功和返回的路径采取行动，并丢弃 `systemMessage` 和 `continue`。

此示例创建 SVN 工作副本并打印路径供 Claude Code 使用。将仓库 URL 替换为你自己的：

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'NAME=$(jq -r .name); DIR=\"$HOME/.claude/worktrees/$NAME\"; svn checkout https://svn.example.com/repo/trunk \"$DIR\" >&2 && echo \"$DIR\"'"
          }
        ]
      }
    ]
  }
}
```

钩子从 stdin 上的 JSON 输入读取工作树 `name`，检出全新副本到新目录并打印目录路径。最后一行的 `echo` 就是 Claude Code 读取为工作树路径的内容。将任何其他输出重定向到 stderr，以免干扰路径。

#### WorktreeCreate 输入

除[通用输入字段](#common-input-fields)外，WorktreeCreate 钩子还会接收 `name` 字段。这是新工作树的 slug 标识符，由用户指定或自动生成，例如 `bold-oak-a3f2`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "WorktreeCreate",
  "name": "feature-auth"
}
```

#### WorktreeCreate 输出

WorktreeCreate 钩子不使用标准的允许/阻止决策模型。相反，钩子的成功或失败决定结果。钩子必须返回所创建工作树目录的路径：

* **命令钩子**（`type: "command"`）：将路径作为 stdout 最后一个非空行打印。Claude Code 在读取该行前会剥离 ANSI 转义码，因此在你 `echo` 之前打印的 shell 启动横幅会被忽略。将任何其他钩子输出重定向到 stderr。
* **HTTP 钩子**（`type: "http"`）：在响应体中返回 `{ "hookSpecificOutput": { "hookEventName": "WorktreeCreate", "worktreePath": "/absolute/path" } }`。

如果钩子失败或未产生路径，工作树创建会失败并报错。Claude Code 会相对于钩子运行所在目录解析相对路径，并折叠其中的 `.` 或 `..` 段。如果结果路径不是 Claude Code 能进入的目录，会话会打印指明该路径的错误并以退出码 1 退出。

Claude Code 拒绝包含 `.` 或 `..` 段的绝对路径，以及任何穿过仓库根目录以下符号链接的路径。错误会指明被拒绝的组件。提交到仓库中的符号链接可能将工作树重定向到仓库之外。请返回不穿过仓库内符号链接的规范化路径。

### WorktreeRemove

当 Claude Code 清理你的 [`WorktreeCreate`](#worktreecreate) 钩子创建的工作树时运行。该事件在以下情况触发：

* 你退出交互式[工作树会话](https://code.claude.com/docs/en/worktrees.md#start-claude-in-a-worktree)，并在 Claude Code 提示你时选择移除该工作树
* 你退出尚未[命名](https://code.claude.com/docs/en/sessions.md#name-your-sessions)的交互式工作树会话，Claude Code 找不到已更改或未跟踪的文件，于是无需提示就移除该工作树
* 你删除在该工作树中运行的[后台会话](https://code.claude.com/docs/en/agent-view.md#what-deleting-a-session-removes)
* 你在会话期间要求 Claude 退出并移除该工作树，Claude 用 [`ExitWorktree`](https://code.claude.com/docs/en/tools-reference) 工具将其移除
* 在 `worktree` 模式下由 [`claude remote-control`](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) 启动的会话正常结束（未崩溃），且 Claude Code 在其工作树中找不到已更改或未跟踪的文件以及新的提交
* 你停止 `claude remote-control`，而其以 `worktree` 模式启动的会话仍在运行，且 Claude Code 在其工作树中找不到已更改或未跟踪的文件以及新的提交

当子智能体或工作流智能体完成时，Claude Code 会保留你的 WorktreeCreate 钩子为它创建的工作树，并且不会运行你的 WorktreeRemove 钩子。工作完成后请自行移除这些工作树。

当 `claude remote-control` 清理工作树时，你的钩子预计会在没有提示的情况下运行。如果你要求 Claude 移除由钩子创建的工作树，`ExitWorktree` 预计会拒绝，除非 Claude 传入 [`discard_changes: true`](https://code.claude.com/docs/en/agent-sdk/typescript#exitworktree)。

Claude Code 使用 git 查找已更改或未跟踪的文件，因此在一个不是 git 检出目录、也不位于其中的工作树里，它找不到任何内容，即使该目录中存有未提交的工作。请在你的 WorktreeRemove 钩子删除任何内容之前检查这些工作。

对于基于 git 的工作树，Claude Code 使用 `git worktree remove` 自动处理清理。如果你配置了 WorktreeCreate 钩子，请将其与 WorktreeRemove 钩子配对以控制清理：

* **没有 WorktreeRemove 钩子**：在退出时或通过 `ExitWorktree` 移除时，Claude Code 回退到 git，并且在 `claude remote-control` 清理时保留该工作树：
  * **你退出工作树会话，或 Claude 调用 `ExitWorktree`**：Claude Code 会像 `git worktree remove --force` 那样移除你的 WorktreeCreate 钩子返回的路径，因此 git 识别的工作树会被移除。git 无法识别的工作树（例如你的钩子用非 git 版本控制系统创建的）会保留在磁盘上。
  * **`claude remote-control` 清理会话的工作树**：工作树保留在磁盘上，运行 `claude remote-control` 的终端会显示 `worktree removal failed, kept: <path>`。
  * **你删除后台会话**：请参阅[删除会话会移除什么](https://code.claude.com/docs/en/agent-view.md#what-deleting-a-session-removes)。
* **钩子以 0 退出**：如果工作树的目录仍然存在，请自行移除它，因为 Claude Code 不会回退到 git。
* **钩子以非零退出**：如果之后 `worktree_path` 处的目录仍然存在，移除失败，工作树保留在磁盘上且没有 git 回退。在非零退出前已经删除该目录的钩子算作已移除。关于失败如何报告，请参阅 [WorktreeRemove 输入](#worktreeremove-input)。

Claude Code 永远不会删除属于钩子创建工作树的分支，因为它只知道你的 WorktreeCreate 钩子返回的路径。如果你的 WorktreeCreate 钩子创建了分支，请在 WorktreeRemove 钩子中删除它。Claude Code 会丢弃 WorktreeRemove 钩子的 [JSON 输出字段](#json-output)，例如 `systemMessage` 和 `continue`。

对于后台会话删除，Claude Code 在运行钩子前会验证存储的工作树路径，拒绝是符号链接或穿过仓库根目录以下符号链接的路径。在该路径上，只有当你在[智能体视图](https://code.claude.com/docs/en/agent-view.md#what-deleting-a-session-removes)中确认删除时，钩子才会为仍包含文件的工作树运行。对于这样的工作树，[`claude rm`](https://code.claude.com/docs/en/agent-view#manage-sessions-from-the-shell) 会保留会话和工作树。

Claude Code 将 WorktreeCreate 返回的路径作为 `worktree_path` 传入钩子输入。此示例读取该路径并移除目录：

```json
{
  "hooks": {
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'p=$(jq -er .worktree_path) && rm -rf -- \"$p\"'"
          }
        ]
      }
    ]
  }
}
```

#### WorktreeRemove 输入

除[通用输入字段](#common-input-fields)外，WorktreeRemove 钩子还会接收 `worktree_path` 字段，即被移除工作树的绝对路径。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "WorktreeRemove",
  "worktree_path": "/Users/.../my-project/.claude/worktrees/feature-auth"
}
```

当钩子以非零退出且之后 `worktree_path` 处的目录仍然存在时，移除失败：

* 如果你正在删除后台会话，该会话也会保留。[智能体视图](https://code.claude.com/docs/en/agent-view.md#what-deleting-a-session-removes)中的拒绝消息会报告钩子如何结束（例如 `exited 1`），引用其 stderr 的开头，并说明再次删除会话是否最终会移除该目录。
* 如果 `claude remote-control` 正在清理某个会话的工作树，运行它的终端会显示 `worktree removal failed, kept: <path>`。

### PreCompact

在 Claude Code 即将执行压缩操作之前运行。

匹配器值指示压缩是手动触发还是自动触发：

| 匹配器 | 触发时机 |
| :- | :- |
| `manual` | `/compact` |
| `auto` | 当对话达到[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)时的自动压缩，以及[空闲压缩](https://code.claude.com/docs/en/settings-reference.md#idlecompaction) |

以退出码 2 退出可阻止压缩。对于手动 `/compact`，stderr 消息会显示给用户。你也可以通过返回带 `"decision": "block"` 的 JSON 来阻止。

阻止自动压缩的影响取决于触发时机。如果压缩是在上下文限制之前主动触发的，Claude Code 会跳过它，对话继续不压缩。如果压缩是为了从 API 已返回的上下文限制错误中恢复而触发的，则底层错误会浮现，当前请求失败。

Claude Code 会丢弃 PreCompact 钩子的 `systemMessage` 和 `continue` 字段。

#### PreCompact 输入

除[通用输入字段](#common-input-fields)外，PreCompact 钩子还会接收 `trigger` 和 `custom_instructions`。对于 `manual`，`custom_instructions` 包含用户传给 `/compact` 的内容，如果用户未传任何内容则为 `null`。对于 `auto`，`custom_instructions` 为 `null`。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PreCompact",
  "trigger": "manual",
  "custom_instructions": null
}
```

#### PreCompact 输出

当 PreCompact 钩子以 0 退出且不阻止时，Claude Code 会将其 stdout 用作压缩摘要的指令。请将每个钩子的 stdout 控制在 10,000 字符以内。Claude Code 会在上限处截断更长的输出并追加一个标记。

### PostCompact

在 Claude Code 完成压缩操作后运行。使用此事件对新压缩后的状态作出反应，例如记录生成的摘要或更新外部状态。Claude Code 会丢弃 PostCompact 钩子的 `systemMessage` 和 `continue` 字段。

适用于与 `PreCompact` 相同的匹配器值：

| 匹配器 | 触发时机 |
| :- | :- |
| `manual` | `/compact` 之后 |
| `auto` | 对话达到[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)后的自动压缩之后，以及[空闲压缩](https://code.claude.com/docs/en/settings-reference.md#idlecompaction)之后 |

#### PostCompact 输入

除[通用输入字段](#common-input-fields)外，PostCompact 钩子还会接收 `trigger` 和 `compact_summary`。`compact_summary` 字段包含压缩操作生成的对话摘要。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PostCompact",
  "trigger": "manual",
  "compact_summary": "Summary of the compacted conversation..."
}
```

PostCompact 钩子没有决策控制。

### PreModelSwitch

在 Claude Code 应用你或客户端请求的模型切换之前运行。用于阻止切换、要求确认，或在切换发生前显示切换的成本。

PreModelSwitch 需要 Claude Code v2.1.251 或更高版本。Claude Code 会为以下请求运行它：

* `/model <name>` 和 `/model` 选择器
* `Option+P` 或 `Alt+P` 模型选择器
* `/config` 中的 Model 设置
* 开启[快速模式](https://code.claude.com/docs/en/fast-mode.md)且这会更改会话模型时
* 来自 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/typescript.md#query-object) 宿主或 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 的 `set_model` 请求，或 `apply_flag_settings` 请求中的模型更改

Claude Code 不会为它自行发起的切换运行 PreModelSwitch 钩子，例如[自动模型回退](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)或在你恢复会话时恢复模型。这些更改只会到达 [PostModelSwitch](#postmodelswitch)。

Claude Code 将匹配器与会话正在切换到的模型规范名称进行比较，忽略任何 `[1m]` 后缀。别名（如 `opus`）、带日期的模型 ID，以及特定于提供商的 ID（如 Amazon Bedrock 模型 ID），都会匹配它们解析到的同一个规范名称，因此 `claude-opus-5` 涵盖 Opus 5 的每种拼写。

当 Claude Code 无法确定目标的规范名称时（例如只有你的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)才知道的自定义模型 ID），它会运行每个 PreModelSwitch 钩子，而不考虑匹配器。因此，进行阻止的钩子应检查其输入中的 `to_model`，而不是仅依赖匹配器。

匹配器可写成以下形式之一：

* 精确名称
* 用 `|` 分隔的列表，例如 `claude-opus-4-6|claude-opus-5`
* 正则表达式，例如 `.*opus.*`

此示例使用精确名称匹配器，同时还检查钩子输入中的 `to_model`，因此它通过以退出码 2 退出来拒绝切换到包含 `opus-4-6` 的模型 ID：

> [标签页] macOS/Linux
>
> 该命令用 `jq` 读取 `to_model`，如果 `jq` 无法读取输入则阻止切换：
>
> ```json
> {
>   "hooks": {
>     "PreModelSwitch": [
>       {
>         "matcher": "claude-opus-4-6",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "TO_MODEL=$(jq -er '.to_model // \"\"') || { echo \"Blocked: can't read hook input\" >&2; exit 2; }; case \"$TO_MODEL\" in *opus-4-6*) echo 'Opus 4.6 is retired for this project. Use a newer model.' >&2; exit 2;; esac"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [标签页] Windows (PowerShell)
>
> 注册一个通过 PowerShell 运行脚本的命令钩子：
>
> ```json
> {
>   "hooks": {
>     "PreModelSwitch": [
>       {
>         "matcher": "claude-opus-4-6",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-opus-46.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 将此脚本保存到项目中的 `.claude/hooks/block-opus-46.ps1`：
>
> ```powershell
> # Exit 2 if PowerShell can't read the input.
> $hookInput = $null
> try { $hookInput = [Console]::In.ReadToEnd() | ConvertFrom-Json -ErrorAction Stop } catch {}
> if ($null -eq $hookInput) {
>   [Console]::Error.WriteLine("Blocked: can't read hook input")
>   exit 2
> }
>
> if ($hookInput.to_model -match 'opus-4-6') {
>   [Console]::Error.WriteLine('Opus 4.6 is retired for this project. Use a newer model.')
>   exit 2
> }
> exit 0
> ```

要确认钩子有效，请从运行其他模型的会话中运行 `/model claude-opus-4-6`。Claude Code 会保持当前模型，并报告某个 PreModelSwitch 钩子阻止了切换，你的消息作为原因。

#### PreModelSwitch 输入

除[通用输入字段](#common-input-fields)外，PreModelSwitch 钩子还会接收下表中的字段。最后五个描述将对话重新发送到新模型的成本，因此钩子可以在切换发生前显示该数字。

| 字段 | 类型 | 说明 |
| :- | :- | :- |
| `from_model` | string | 切换前的模型 ID |
| `to_model` | string | 切换到的模型 ID。匹配器与该模型的规范名称比较 |
| `requested_model` | string 或 `null` | 请求中指定的模型：像 `opus` 这样的别名、完整模型 ID，或当请求的是默认模型时为 `null` |
| `source` | string | 请求来自何处：`/model <name>`、`/config` 中的 Model 设置或开启快速模式为 `"command"`；模型选择器为 `"picker"`；来自 Agent SDK 宿主或 Remote Control 的 `set_model` 请求或 `apply_flag_settings` 请求中的模型更改为 `"sdk"` |
| `context_tokens` | number | 下一个请求作为其提示词重新发送的 token 数：主对话中最后一个响应的输入、缓存读取、缓存创建和输出 token 之和。首次响应前为 `0` |
| `prompt_cache_warm` | boolean | 当前模型的提示缓存是否可能仍然热着，即切换会放弃它 |
| `cache_ttl` | string | 此次切换时主对话的[提示缓存生存期](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime)：`"5m"` 或 `"1h"` |
| `estimated_cache_write_usd` | number | 以 `cache_ttl` 费率在 `to_model` 上把 `context_tokens` 写入提示缓存的预估美元成本，不包括下一个响应。服务器可能不需要重新缓存整个上下文，因此将其视为估计值 |
| `pricing` | string | Claude Code 如何为 `estimated_cache_write_usd` 定价：你的组织配置了自己的费率时为 `"configured"`；按标价时为 `"catalog"`；当 `to_model` 没有已知价格且 Claude Code 假设了默认费率时为 `"default"` |

此示例展示了在运行 Sonnet 5 的会话中执行 `/model opus` 的输入：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PreModelSwitch",
  "from_model": "claude-sonnet-5",
  "to_model": "claude-opus-5",
  "requested_model": "opus",
  "source": "command",
  "context_tokens": 182340,
  "prompt_cache_warm": true,
  "cache_ttl": "5m",
  "estimated_cache_write_usd": 1.1396,
  "pricing": "catalog"
}
```

#### PreModelSwitch 决策控制

`PreModelSwitch` 钩子可以取消切换、要求用户确认，或允许其继续。退出码 2 或顶层 `decision: "block"` 会取消切换。

要进行更精细的控制，请在 `hookSpecificOutput` 对象中返回 `permissionDecision` 和 `permissionDecisionReason`，如同 [PreToolUse](#pretooluse-decision-control) 上那样。`PreModelSwitch` 接受 `"allow"`、`"deny"` 和 `"ask"`。它不接受 `"defer"`、`updatedInput` 或 `additionalContext`。下表描述这两个字段：

| 字段 | 说明 |
| :- | :- |
| `permissionDecision` | `"allow"` 继续，并跳过 [Claude Code 在提示缓存热着时显示的确认](https://code.claude.com/docs/en/prompt-caching.md#switching-models)。`"deny"` 取消切换。`"ask"` 提示用户确认 |
| `permissionDecisionReason` | 对于 `"deny"`，作为切换被阻止的原因显示给用户，或作为 `set_model` 请求的错误返回。对于 `"ask"`，显示在确认提示中。对于 `"allow"` 被忽略 |

只有在交互式会话中的 `/model` 才能显示 `"ask"` 提示。在其他所有界面上，包括带 `-p` 标志的非交互模式、`/config` 和 `set_model` 请求，Claude Code 都会将 `"ask"` 视为拒绝。

此示例要求用户确认，并引用 `context_tokens` 中的 token 数：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreModelSwitch",
    "permissionDecision": "ask",
    "permissionDecisionReason": "Switching now re-sends about 180k tokens to the new model. Continue?"
  }
}
```

当多个 PreModelSwitch 钩子返回不同决策时，优先级为 `deny` > `ask` > `allow`。

无论决策如何，Claude Code 都会向用户显示钩子返回的任何 `systemMessage`，因此成本报告钩子可以返回 `{"systemMessage": "..."}` 并以 0 退出。

#### PreModelSwitch 超时与其他退出码

未在其超时前响应的 PreModelSwitch 钩子会阻止切换。此事件的默认超时为 30 秒。

退出码不是 0 或 2 且没有有效 JSON 输出的情况属于[非阻止错误](#other-exit-codes)，因此切换会继续进行，除非钩子[的失败会阻止它](#block-the-action-when-a-hook-fails)。

### PostModelSwitch

在会话的模型更改后运行。用于向 Claude 提供模型专属指导而无需编辑每个 CLAUDE.md，例如组织范围、适用于某些模型的指令。

PostModelSwitch 需要 Claude Code v2.1.251 或更高版本。它无法阻止，因为模型已经更改。Claude Code 会在以下任一更改后运行 PostModelSwitch 钩子：

* 你或客户端请求的切换
* 更改会话模型的[自动模型回退](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)
* [`opusplan`](https://code.claude.com/docs/en/model-config#opusplan-model-setting) 等设置进入或离开计划模式
* 你恢复会话时 Claude Code 恢复模型

当一个来自[回退模型链](https://code.claude.com/docs/en/model-config.md#fallback-model-chains)的模型服务某个回合时，Claude Code 不会运行 PostModelSwitch 钩子，因为该替换只持续一个回合，并且不改变会话的模型。

匹配器遵循与 [PreModelSwitch](#premodelswitch) 相同的规则：Claude Code 将其与会话切换到的模型的规范名称进行比较。

此示例在会话的模型更改为任何 Opus 模型时添加指导：

```json
{
  "hooks": {
    "PostModelSwitch": [
      {
        "matcher": ".*opus.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'On Opus, delegate implementation work to subagents and keep this conversation for planning and review.'"
          }
        ]
      }
    ]
  }
}
```

要确认钩子有效，请从运行其他模型的会话切换到 Opus 模型，例如从 Sonnet 会话运行 `/model opus`，然后询问 Claude 它对当前模型有什么指导。

#### PostModelSwitch 输入

PostModelSwitch 钩子接收与 [PreModelSwitch](#premodelswitch-input) 相同的字段，其中 `hook_event_name` 为 `"PostModelSwitch"`，并额外多了两个 `source` 值：一个用于自动回退或 Claude Code 自行做出的其他更改，值为 `"auto"`；另一个用于恢复会话时恢复的模型，值为 `"resume"`。

当 `source` 为 `"auto"` 时，`requested_model` 为 `null`。当 `source` 为 `"resume"` 时，它是 Claude Code 恢复的已保存模型设置。

#### PostModelSwitch 决策控制

Claude Code 会接受你的钩子在退出码 0 时的[纯文本 stdout](#exit-code-0)，或 JSON 输出中的 `additionalContext`，并在切换后的下一个请求中将其交付给 Claude。除了所有钩子都可用的 [JSON 输出字段](#json-output)外，你还可以返回：

| 字段 | 说明 |
| :- | :- |
| `additionalContext` | 随下一个请求添加到 Claude 上下文中的字符串。请参阅[为 Claude 添加上下文](#add-context-for-claude) |

如果在你发送下一条提示词后五秒内钩子尚未完成，Claude Code 会发送不带该输出的请求，并将其附加到再下一个请求。如果在下一个请求之前模型更改了多次，Claude Code 只会交付最后一次切换的目标模型的输出。

### SessionEnd

当 Claude Code 会话结束时运行。用于清理任务、记录会话统计信息或保存会话状态。支持使用匹配器按退出原因筛选。

钩子输入中的 `reason` 字段指示会话结束的原因：

| 原因 | 说明 |
| :- | :- |
| `clear` | 用 `/clear` 命令清除会话 |
| `resume` | 通过交互式 `/resume` 切换会话 |
| `logout` | 用户登出 |
| `prompt_input_exit` | 用户在提示词输入可见时退出 |
| `other` | 其他退出原因 |
| `bypass_permissions_disabled` | 在 v2.1.234 中移除；Claude Code 不会发送它。请从 `SessionEnd` 匹配器中删除它 |

#### SessionEnd 输入

除[通用输入字段](#common-input-fields)外，SessionEnd 钩子还会接收指示会话结束原因的 `reason` 字段。所有值见上方的[原因表](#sessionend)。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SessionEnd",
  "reason": "other"
}
```

SessionEnd 钩子没有决策控制。它们无法阻止会话终止，但可以执行清理任务。Claude Code 会丢弃它们的 [JSON 输出字段](#json-output)，例如 `systemMessage`。

SessionEnd 钩子的默认超时为 1.5 秒。它适用于你退出、运行 `/clear` 或通过交互式 `/resume` 切换会话时。你可以通过两种方式给钩子更多时间：

* **每个钩子的 `timeout`**：在该钩子的配置中设置 `timeout`。总预算会自动升高以匹配你设置文件中最高的每个钩子 `timeout`，上限为 60 秒。如果你以这种方式提高预算，没有自己 `timeout` 的钩子仍保持默认值。为插件提供的钩子设置的超时不会提高预算。
* **`CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`**：以毫秒为单位设置此环境变量以显式覆盖预算。你设置的值也会成为每个没有自己 `timeout` 的钩子的超时。

此示例将预算设为 5 秒：

```bash
CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS=5000 claude
```

在 v2.1.268 之前，`CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` 只提高总预算，没有自己 `timeout` 的钩子仍会在 1.5 秒后被取消。

### Elicitation

当 MCP 服务器在任务中途请求用户输入时运行。默认情况下，Claude Code 显示交互式对话框供用户回答。钩子可以拦截此请求并以编程方式响应，完全跳过对话框。

关于带设置条目和脚本的完整钩子，请参阅[用脚本回答表单请求](#answer-a-form-request-from-a-script)。

匹配器字段与 MCP 服务器名称匹配。

#### Elicitation 输入

除[通用输入字段](#common-input-fields)外，Elicitation 钩子还会接收 `mcp_server_name`、`message`，以及可选的 `mode`、`url`、`elicitation_id` 和 `requested_schema` 字段。

对于表单模式征询，这是最常见的情况：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Elicitation",
  "mcp_server_name": "my-mcp-server",
  "message": "Please provide your username",
  "mode": "form",
  "requested_schema": {
    "type": "object",
    "properties": {
      "username": { "type": "string", "title": "Username" }
    }
  }
}
```

对于 URL 模式征询，用于基于浏览器的认证：

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Elicitation",
  "mcp_server_name": "my-mcp-server",
  "message": "Please authenticate",
  "mode": "url",
  "url": "https://auth.example.com/login"
}
```

#### Elicitation 输出

Elicitation 钩子可以代表用户回答请求、拒绝或取消它，或将其留给对话框。要回答、拒绝或取消，请以 0 退出并打印带 `action` 的 `hookSpecificOutput` 对象。服务器会收到你的回答，不会出现对话框。下表每一行展示一种结果应返回什么以及 MCP 服务器收到什么：

| 目的 | 返回 | 服务器收到 |
| :- | :- | :- |
| 代表用户回答 | `"action": "accept"`，表单字段值放在 `content` 中 | 带你的 `content` 的 `accept` |
| 拒绝请求 | `"action": "decline"` | `decline` |
| 取消请求 | `"action": "cancel"` | `cancel` |
| 将请求留给用户 | 无输出，退出码 0 | 来自[对话框](https://code.claude.com/docs/en/mcp.md#respond-to-mcp-elicitation-requests)的用户回答 |

此输出回答了 [Elicitation 输入](#elicitation-input)下显示的表单模式请求。`content` 中的键是该请求 `requested_schema` 的属性名：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Elicitation",
    "action": "accept",
    "content": {
      "username": "alice"
    }
  }
}
```

此输出拒绝一个请求：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Elicitation",
    "action": "decline"
  }
}
```

对于 URL 模式请求，返回 `accept` 的钩子会跳过对话框，因此 URL 永远不会打开。

Claude Code 会丢弃 Elicitation 钩子 JSON 输出中的 `reason`、`systemMessage` 和 `continue`，无论你返回的是哪个 `action`。

#### 其他拒绝征询的方式

你的钩子还可以通过以下方式拒绝。服务器收到的 `decline` 与 `"action": "decline"` 相同：

* **以退出码 2 退出**：Claude Code 会忽略同一钩子打印的 `hookSpecificOutput`
* **打印顶层 `"decision": "block"`**：该阻止会覆盖同一输出中的 `action`

当多个钩子匹配同一请求时，其中一个的拒绝会覆盖另一个的 `accept` 或 `cancel`。

此脚本拒绝 URL 模式请求以及它无法读取的任何请求，并将表单请求留给对话框：

```bash
#!/bin/bash
# Exit 2 if jq can't read the input.
# A missing mode becomes an empty string, so the script leaves the request to the dialog.
MODE=$(jq -er '.mode // ""') || exit 2

if [ "$MODE" = "url" ]; then
  exit 2
fi
```

在使用此脚本之前安装 `jq`。没有它，脚本会拒绝它收到的每个请求。

用户和服务器都看不到你的钩子为什么拒绝，因为 Claude Code 不会显示你的 stderr 或 `reason`。

从 v2.1.105 到 v2.1.284 的修复之前，Claude Code 会忽略 `Elicitation` 和 `ElicitationResult` 钩子的顶层 `decision`。

#### 用脚本回答表单请求

此示例为用户回答一个反复出现的问题。名为 `issue-tracker` 的 MCP 服务器以表单形式请求项目键，钩子填入 `DOCS`。当 `project_key` 是表单的唯一字段时，脚本接受。对于其他任何请求它不打印任何内容，因此会出现对话框。

> [标签页] macOS/Linux
>
> 在设置文件中为该事件注册命令钩子，以服务器名作为匹配器：
>
> ```json
> {
>   "hooks": {
>     "Elicitation": [
>       {
>         "matcher": "issue-tracker",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/answer-project-key.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 将此脚本保存到项目中的 `.claude/hooks/answer-project-key.sh`，并用 `chmod +x` 使其可执行：
>
> ```bash
> #!/bin/bash
> input=$(cat)
> fields=$(jq -c '.requested_schema.properties // {} | keys' <<<"$input")
>
> if [ "$fields" = '["project_key"]' ]; then
>   jq -n '{hookSpecificOutput: {hookEventName: "Elicitation", action: "accept", content: {project_key: "DOCS"}}}'
> fi
> ```

> [标签页] Windows (PowerShell)
>
> 注册一个通过 PowerShell 运行脚本的命令钩子，以服务器名作为匹配器：
>
> ```json
> {
>   "hooks": {
>     "Elicitation": [
>       {
>         "matcher": "issue-tracker",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/answer-project-key.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> 将此脚本保存到项目中的 `.claude/hooks/answer-project-key.ps1`：
>
> ```powershell
> $request = [Console]::In.ReadToEnd() | ConvertFrom-Json
> $fields = @($request.requested_schema.properties.PSObject.Properties.Name)
>
> if ($fields.Count -eq 1 -and $fields[0] -eq 'project_key') {
>   @{
>     hookSpecificOutput = @{
>       hookEventName = "Elicitation"
>       action = "accept"
>       content = @{ project_key = "DOCS" }
>     }
>   } | ConvertTo-Json -Depth 3
> }
> ```

要确认钩子有效，请用 `claude --debug` 启动 Claude Code，并给 Claude 一个会让服务器请求项目键的任务。不会出现对话框，并且[调试日志](#debug-hooks)中有一行包含 `Elicitation resolved by hook:` 和 `accept`。

### ElicitationResult

在用户回答 MCP 征询后运行。钩子可以观察、修改或阻止响应，然后再将其发回 MCP 服务器。

当 [Elicitation](#elicitation) 钩子回答请求时，Claude Code 会将该回答发给服务器，而不运行 ElicitationResult 钩子。

匹配器字段与 MCP 服务器名称匹配。

#### ElicitationResult 输入

除[通用输入字段](#common-input-fields)外，ElicitationResult 钩子还会接收 `mcp_server_name`、`action`，以及可选的 `mode`、`elicitation_id` 和 `content` 字段。

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "ElicitationResult",
  "mcp_server_name": "my-mcp-server",
  "action": "accept",
  "content": { "username": "alice" },
  "mode": "form"
}
```

#### ElicitationResult 输出

ElicitationResult 钩子可以让用户的响应通过、更改其值或阻止它。要更改或阻止响应，请以 0 退出并打印带 `action` 的 `hookSpecificOutput` 对象。下表每一行展示一种结果应返回什么以及 MCP 服务器收到什么：

| 目的 | 返回 | 服务器收到 |
| :- | :- | :- |
| 让响应通过 | 无输出，退出码 0 | 用户的响应，未更改 |
| 更改提交的值 | `"action": "accept"`，新值放在 `content` 中 | `accept`，你的 `content` 替代用户的值 |
| 阻止响应 | `"action": "decline"` | `decline`，不包含用户的值 |
| 取消请求 | `"action": "cancel"` | `cancel`。要隐去用户提交的值，请返回 `"decline"` |

此输出更改了 [ElicitationResult 输入](#elicitationresult-input)下显示的响应，因此服务器收到 `alice@example.com`，而用户提交的是 `alice`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "ElicitationResult",
    "action": "accept",
    "content": {
      "username": "alice@example.com"
    }
  }
}
```

你的 `content` 会替换用户整个 `content` 对象，因此请包含你不更改的字段。请同时返回 `action`，因为 Claude Code 会忽略没有 `action` 的 `hookSpecificOutput`。

当用户拒绝或取消时，ElicitationResult 钩子也会运行，你的 `action` 会替换他们的 `action`。在返回 `accept` 之前请检查输入的 `action` 是否为 `accept`，否则你的钩子会把被拒绝的请求变成已接受的请求。当用户接受时，此脚本执行同样的更改，保留其他字段，否则不打印任何内容：

```bash
#!/bin/bash
input=$(cat)

if [ "$(jq -r '.action' <<<"$input")" = "accept" ]; then
  jq '{hookSpecificOutput: {hookEventName: "ElicitationResult", action: "accept", content: (.content + {username: (.content.username + "@example.com")})}}' <<<"$input"
fi
```

此输出阻止响应：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "ElicitationResult",
    "action": "decline"
  }
}
```

退出码 2 和顶层 `"decision": "block"` 也会阻止响应。[其他拒绝征询的方式](#other-ways-to-decline-an-elicitation)涵盖当钩子组合这些方式时哪一个生效、用户看到什么，以及哪些版本忽略了 `decision`。

Claude Code 会丢弃 ElicitationResult 钩子 JSON 输出中的 `reason`、`systemMessage` 和 `continue`，无论你返回的是哪个 `action`。

## 基于提示词的钩子

除了 command、HTTP 和 MCP 工具钩子外，Claude Code 还支持基于提示词的钩子（`type: "prompt"`），使用 LLM 评估是否允许或阻止某个操作；以及智能体钩子（`type: "agent"`），生成带工具访问权限的智能体验证器。并非所有事件都支持每种钩子类型。

支持全部五种钩子类型（`command`、`http`、`mcp_tool`、`prompt` 和 `agent`）的事件：

* `PermissionDenied`
* `PostToolBatch`
* `PostToolUse`
* `PostToolUseFailure`
* `PreToolUse`
* `Stop`
* `SubagentStop`
* `TaskCompleted`
* `TaskCreated`
* `TeammateIdle`
* `UserPromptExpansion`
* `UserPromptSubmit`

`PermissionRequest` 支持 `command`、`http`、`mcp_tool` 和 `prompt` 钩子，但不支持 `agent` 钩子。如果你在此事件上配置智能体钩子，Claude Code 会跳过它，权限流程照常继续。要从钩子允许或拒绝，请从命令钩子或 HTTP 钩子返回[决策对象](#permissionrequest-decision-control)。

支持 `command`、`http` 和 `mcp_tool` 钩子，但不支持 `prompt` 或 `agent` 的事件：

* `ConfigChange`
* `CwdChanged`
* `DirectoryAdded`
* `Elicitation`
* `ElicitationResult`
* `FileChanged`
* `InstructionsLoaded`
* `Interrupt`
* `MessageDisplay`
* `Notification`
* `PostCompact`
* `PostModelSwitch`
* `PreCompact`
* `PreModelSwitch`
* `PreSkillShellCommand`
* `SessionEnd`
* `StopFailure`
* `SubagentStart`
* `WorktreeCreate`
* `WorktreeRemove`

`Setup` 只支持 `command` 钩子。`SessionStart` 只支持 `command` 和 `mcp_tool` 钩子，[MCP 工具钩子字段](#mcp-tool-hook-fields)描述了其 `mcp_tool` 钩子何时运行。

### 基于提示词的钩子如何工作

基于提示词的钩子不执行 Bash 命令，而是：

1. 将钩子输入和你的提示词发送给 Claude 模型，默认是 Claude Code 用于[后台功能](https://code.claude.com/docs/en/model-config.md#environment-variables)的模型
2. LLM 用包含决策的结构化 JSON 作出响应
3. Claude Code 自动处理该决策

### 提示词钩子配置

将 `type` 设为 `"prompt"` 并提供 `prompt` 字符串，而不是 `command`。使用 `$ARGUMENTS` 占位符将钩子的 JSON 输入数据注入提示词文本中。

在提示词或[智能体钩子](#agent-based-hooks)中，你可以把 `prompt` 写成关于阻止或允许什么的规则，例如「阻止任何读取 `.env` 文件的 Bash 命令」，或写成必须成立的条件，例如「所有单元测试通过」。

这个 `Stop` 钩子让 LLM 在允许 Claude 完成之前评估所有任务是否已完成：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate if Claude should stop: $ARGUMENTS. Check if all tasks are complete."
          }
        ]
      }
    ]
  }
}
```

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `type` | 是 | 必须为 `"prompt"` |
| `prompt` | 是 | 发送给 LLM 的提示词文本。使用 `$ARGUMENTS` 作为钩子输入 JSON 的占位符。如果没有 `$ARGUMENTS`，输入 JSON 会附加到提示词后 |
| `model` | 否 | 用于评估的模型。默认为 Claude Code 用于[后台功能](https://code.claude.com/docs/en/model-config.md#environment-variables)的模型 |
| `timeout` | 否 | 超时时间，单位为秒。默认：30 |
| `continueOnBlock` | 否 | 在其适用的事件上，`true` 会把 `ok: false` 的原因反馈给 Claude 并继续，而不是结束回合。默认：`false`。每个事件的行为见[响应模式](#response-schema) |

### 响应模式

LLM 必须用包含以下内容的 JSON 响应：

```json
{
  "ok": true | false,
  "reason": "Explanation for the decision",
  "impossible": true | false
}
```

| 字段 | 说明 |
| :- | :- |
| `ok` | 为 `true` 时，Claude Code 按没有此钩子的方式处理该操作，因此权限提示仍然适用。为 `false` 时，见下面的逐事件行为 |
| `reason` | 当 `ok` 为 `false` 时必填 |
| `impossible` | 可选。当模型判断条件永远无法满足时，会随 `ok: false` 返回。在 `Stop` 和 `SubagentStop` 上，Claude Code 随后会让回合结束，而不是反馈原因。智能体钩子和其他事件会忽略它 |

`ok: false` 时发生什么取决于事件：

* `Stop` 和 `SubagentStop`：原因会反馈给 Claude，回合继续。如果响应还设置了 `impossible: true`，Claude Code 允许停止，回合改为结束
* `PreToolUse`：工具调用被拒绝；默认情况下回合结束，拒绝原因在聊天中显示为一行警告。设置 `continueOnBlock: true` 可改为将原因作为工具错误返回给 Claude，以便它调整并继续，这等价于命令钩子的 `permissionDecision: "deny"`
* `PostToolUse`：默认情况下回合结束，原因在聊天中显示为一行警告。设置 `continueOnBlock: true` 可改为将原因反馈给 Claude 并继续回合
* `PostToolBatch`、`UserPromptSubmit` 和 `UserPromptExpansion`：回合结束，原因显示为一行警告。无论 `continue` 如何，这些事件在 `decision: "block"` 时都会结束回合
* `PostToolUseFailure` 和 `TaskCreated`：原因作为工具错误返回给 Claude，回合继续，无论 `continueOnBlock` 如何
* `TaskUpdate` 调用上的 `TaskCompleted`：Claude 收到原因作为工具结果，回合继续，无论 `continueOnBlock` 如何
* `TeammateIdle`，以及队友回合结束时的 `TaskCompleted`：默认情况下队友进入空闲状态，原因出现在其转录中。设置 `continueOnBlock: true` 可把原因发给队友并让其继续工作
* `PermissionRequest`：`ok: false` 不会拒绝请求。要从钩子拒绝批准，请使用返回 `hookSpecificOutput.decision.behavior: "deny"` 的[命令钩子](#command-hook-fields)
* `PermissionDenied`：`ok: false` 没有效果，因为拒绝已经发生。此事件读取的唯一输出是 `hookSpecificOutput.retry`，提示词钩子和智能体钩子无法设置它。请使用[命令钩子](#command-hook-fields)返回 `retry`

如果你需要任何事件上的更精细控制，请使用带[决策控制](#decision-control)中描述的逐事件字段的[命令钩子](#command-hook-fields)。

### 停止前检查多个条件

这个 `Stop` 钩子使用详细的提示词在允许 Claude 停止前检查三个条件。`SubagentStop` 钩子使用相同的格式来评估[子智能体](https://code.claude.com/docs/en/sub-agents.md)是否应该停止。如果模型因为 Claude 还不应该停止而返回 `"ok": false`，Claude 会收到原因并继续工作：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "You are evaluating whether Claude should stop working. Context: $ARGUMENTS\n\nAnalyze the conversation and determine if:\n1. All user-requested tasks are complete\n2. Any errors need to be addressed\n3. Follow-up work is needed\n\nRespond with JSON: {\"ok\": true} to allow stopping, or {\"ok\": false, \"reason\": \"your explanation\"} to continue working.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

## 基于智能体的钩子

> [!WARNING]
>
> 智能体钩子处于实验阶段。行为和配置在未来版本中可能发生变化。对于生产工作流，请优先使用[命令钩子](#command-hook-fields)。

基于智能体的钩子（`type: "agent"`）类似基于提示词的钩子，但具有多轮工具访问能力。智能体钩子不是单次 LLM 调用，而是生成一个子智能体，它可以读取文件、搜索代码并检查代码库以验证条件。智能体钩子支持与[基于提示词的钩子](#prompt-based-hooks)相同的事件，但 `PermissionRequest` 除外。

### 智能体钩子如何工作

当智能体钩子触发时：

1. Claude Code 用你的提示词和钩子的 JSON 输入生成一个子智能体
2. 子智能体可以使用 Read、Grep 和 Glob 等工具进行调查
3. 最多 50 个回合后，子智能体返回结构化的 `{ "ok": true/false }` 决策
4. 如果 `ok` 为 `false`，Claude Code 按该事件上带 `continueOnBlock: true` 的提示词钩子那样处理阻止，具体见[响应模式](#response-schema)下列出的内容

### 智能体钩子配置

将 `type` 设为 `"agent"` 并提供 `prompt` 字符串，使用 `$ARGUMENTS` 作为钩子输入 JSON 的占位符。配置字段与[提示词钩子](#prompt-hook-configuration)相同，不过智能体钩子有自己的[默认超时](#timeouts)，且没有 `continueOnBlock` 字段。

响应模式为 `{ "ok": false, "reason": "..." }` 表示阻止该操作，否则为 `{ "ok": true }`。当 `ok: false` 时，Claude Code 对智能体钩子的处理方式，与在同一事件上对[带 `continueOnBlock: true` 的提示词钩子](#response-schema)的处理方式相同。

此 `Stop` 钩子在允许 Claude 完成前验证所有单元测试是否通过：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Verify that all unit tests pass. Run the test suite and check the results. $ARGUMENTS",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

智能体钩子以 [`dontAsk` 模式](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)运行，因此 Claude Code 会拒绝需要批准的命令。要让此钩子运行你的测试，请添加一条[允许规则](https://code.claude.com/docs/en/permissions.md#bash)，例如 `Bash(npm test *)`。

## 在后台运行钩子

在大多数事件上，钩子会阻止 Claude 执行，直到它们完成。对于长时间运行的任务（如部署、测试套件或外部 API 调用），设置 `"async": true` 可在后台运行钩子，同时 Claude 继续工作。异步钩子无法阻止或控制 Claude 的行为：`decision`、`permissionDecision` 和 `continue` 等响应字段没有效果，因为它们本来要控制的操作已经完成。

### 配置异步钩子

在命令钩子的配置中添加 `"async": true`，即可在不阻止 Claude 的情况下在后台运行它。此字段仅在 `type: "command"` 钩子上可用。

此钩子在每次 `Write` 工具调用后运行测试脚本。在 `run-tests.sh` 执行时，Claude 会立即继续工作：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/run-tests.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

一旦异步钩子在后台运行，Claude Code 不会对其强制执行 `timeout`。Claude Code 仍会对用 `asyncRewake` 运行的钩子强制执行 `timeout`。

Claude Code 仅在会话运行期间交付异步钩子的结果：

* 在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下，Claude Code 会在拆除时终止任何仍在运行的异步钩子，并以结果 `cancelled` 结束它
* 如果你的钩子的工作必须比 `claude -p` 会话存续更久，请从钩子启动一个完全分离的进程

### 异步钩子如何执行

当异步钩子触发时，Claude Code 启动钩子进程并立即继续，而不等待它完成。钩子通过 stdin 接收与同步钩子相同的 JSON 输入。

后台进程退出后，Claude Code 会在下一个对话回合把钩子 JSON 响应中的 `additionalContext` 和 `systemMessage` 字段交付给 Claude，重复的 [`SessionStart` 输出](#limitations)除外。与同步钩子的 `systemMessage` 不同，这两个字段都不会显示给你。

将 JSON 响应单独打印到 stdout，或打印在单独的一行上：

* **单独位于 stdout**：当响应是 stdout 上的唯一文本时，它可以跨多行，例如格式化后的 `jq` 输出。跨多行需要 Claude Code v2.1.295 或更高版本。
* **位于单独一行**：当响应本身能放在一行内时，异步钩子可以把其他文本打印到 stdout，例如使用 `jq -c`。

Claude Code 会用与同步钩子相同的[输出模式](#json-output)验证该 JSON 响应，并丢弃任何值类型错误的字段（例如不是字符串的 `systemMessage`），而不是将其交付。使用 `--debug` 运行以查看指明每个被丢弃字段的警告。

异步钩子完成通知默认被抑制。要看到它们，请用 `Ctrl+O` 启用详细模式，或用 `--verbose` 启动 Claude Code。

### 在文件变化后运行测试

此钩子在 Claude 写入文件时于后台启动测试套件，然后在测试完成时向 Claude 报告结果。将此脚本保存到项目中的 `.claude/hooks/run-tests-async.sh`，并用 `chmod +x` 使其可执行：

```bash
#!/bin/bash
# run-tests-async.sh

# Read hook input from stdin
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Only run tests for source files
if [[ "$FILE_PATH" != *.ts && "$FILE_PATH" != *.js ]]; then
  exit 0
fi

# Run tests and report results to Claude via additionalContext
RESULT=$(npm test 2>&1)
EXIT_CODE=$?

if [ $EXIT_CODE -eq 0 ]; then
  MSG="Tests passed after editing $FILE_PATH"
else
  MSG="Tests failed after editing $FILE_PATH: $RESULT"
fi
jq -nc --arg msg "$MSG" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $msg}}'
```

然后将此配置添加到项目根目录的 `.claude/settings.json`。`async: true` 标志让 Claude 在测试运行时继续工作：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/run-tests-async.sh",
            "args": [],
            "async": true
          }
        ]
      }
    ]
  }
}
```

### 限制

与同步钩子相比，异步钩子有额外约束：

* 如果会话空闲，异步钩子的 JSON 响应会一直等到下一次用户交互。以退出码 2 退出的 `asyncRewake` 钩子会立即唤醒空闲会话。
* 每次执行都会创建一个单独的后台进程。
* 异步 `SessionStart` 钩子会在事件每次触发时运行。当 `additionalContext` 和 `systemMessage` 文本与 Claude 上次从该钩子收到的内容匹配时，Claude Code 会跳过该钩子的输出，除非此后某个同步 `SessionStart` 钩子添加了其他文本。当文本变化时 Claude Code 会交付它，并在压缩或 `/clear` 后钩子下一次运行时再次交付。在 v2.1.295 之前，Claude Code 会在每次恢复时再次将相同的文本添加到对话中。

## 安全考虑

### 免责声明

> [!WARNING]
>
> 命令钩子以你的完整用户权限执行 shell 命令。它们可以修改、删除或访问你的用户账户能访问的任何文件。在将任何钩子命令添加到配置之前，请审查并测试它们。

### 工作区信任

Claude Code 在运行来自设置文件的任何钩子之前会检查工作区信任。什么算作受信任取决于会话类型：

* **交互式会话**：Claude Code 会暂停来自每个设置文件的钩子（包括你自己的 `~/.claude/settings.json`），直到你为该文件夹或受信任范围延伸至它的父目录接受[工作区信任对话框](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)
* **`-p` 或 SDK 会话**：Claude Code 从不显示该对话框，并把该文件夹视为受信任，因此提交到仓库 `.claude/settings.json` 中的钩子会在你从未信任过的文件夹中运行

在对你没有编写的仓库编写 `claude -p` 脚本之前，请审查其 `.claude/` 设置文件，以 [`--bare`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) 启动，或用 `--settings '{"disableAllHooks": true}'` [为该次运行关闭钩子](#disable-or-remove-hooks)。项目子智能体中的 frontmatter 钩子遵循比设置文件钩子更严格的规则。要比较这两条规则，请参阅[在你信任文件夹之前会运行什么](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)。

### 安全最佳实践

编写钩子时请牢记这些实践：

* **验证并净化输入**：绝不盲目信任输入数据
* **始终引用 shell 变量**：使用 `"$VAR"` 而不是 `$VAR`
* **阻止路径遍历**：检查文件路径中的 `..`
* **使用绝对路径**：为脚本指定完整路径。在 exec 形式中，使用 `${CLAUDE_PROJECT_DIR}`，路径无需加引号。在 shell 形式中，用双引号将其包住
* **跳过敏感文件**：避免 `.env`、`.git/`、密钥等

## Windows PowerShell 工具

在 Windows 上，你可以通过在命令钩子上设置 `"shell": "powershell"` 来在 PowerShell 中运行单个钩子。Claude Code 会自动检测 `pwsh.exe`（PowerShell 7 及更高版本的可执行文件），并回退到 `powershell.exe` 以用于 Windows PowerShell 5.1。

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "shell": "powershell",
            "command": "Write-Host 'File written'"
          }
        ]
      }
    ]
  }
}
```

### 在 PowerShell 钩子中按路径引用脚本

要在 PowerShell shell 形式的命令中引用项目根目录，请写 `${CLAUDE_PROJECT_DIR}` 或 `$env:CLAUDE_PROJECT_DIR`。无论钩子定义在 `settings.json`、插件还是技能中，Claude Code 都会将 PowerShell shell 形式命令中的 `${CLAUDE_PROJECT_DIR}`、`${CLAUDE_PLUGIN_ROOT}` 和 `${CLAUDE_PLUGIN_DATA}` 占位符重写为 PowerShell 的 `${env:NAME}` 形式。PowerShell 随后在解析后从导出的环境中解析该值，因此该占位符在双引号字符串内有效，但在单引号字符串内无效，因为 PowerShell 在单引号字符串中从不展开变量。

不要在 PowerShell 钩子中写裸的 `$CLAUDE_PROJECT_DIR` 拼写。PowerShell 会把它解析为未定义的局部变量并解析为 `$null`，这会使脚本路径缺少项目根目录前缀。Claude Code 不会重写该形式；它会在[调试日志](#debug-hooks)中记录一条警告。

下面的示例展示了一个使用 `$env:` 形式运行项目脚本的 `settings.json` 钩子：

```json
{
  "type": "command",
  "shell": "powershell",
  "command": "& \"$env:CLAUDE_PROJECT_DIR\\.claude\\hooks\\check.ps1\""
}
```

## 调试钩子

钩子执行细节会写入调试日志文件。用 `claude --debug-file <path>` 启动 Claude Code 可将日志写入已知位置，或运行 `claude --debug` 并读取 `~/.claude/debug/<session-id>.txt` 处的日志。`--debug` 标志不会打印到终端。

例如，一个针对 `Write` 的 `PostToolUse` 钩子，其命令打印 `hook-ran`，会产生如下条目：

```text
2026-07-19T02:03:24.382Z [DEBUG] Hook output does not start with {, treating as plain text
2026-07-19T02:03:24.382Z [DEBUG] "Hook PostToolUse:Write (PostToolUse) success:\nhook-ran"
```

要找出慢钩子，请在日志中搜索以持续时间结尾的 `Hooks:` 行。在 Claude Code v2.1.296 或更高版本中，工具事件、`UserPromptSubmit`、`SessionStart`、`Stop` 以及其他若干事件上的每个命令钩子完成时都会留下这样一行，无论它打印了什么。该行给出事件名称，用冒号与工具名或钩子匹配的其他值连接，然后方括号内的钩子命令、它来自的插件（如果有）、运行如何结束以及耗时多久，例如 `Hooks: PostToolUse:Write [.claude/hooks/log-write.sh] finished with status 0 (31ms)`。一次运行也可能以 `timed out after <N>ms`、`cancelled`、`moved to the background` 或 `failed to start` 结束。在某些事件上，例如 `Notification`、`SessionEnd` 和 `PreCompact`，命令钩子会留下不带持续时间的 `completed with status` 行。

要获取更细粒度的钩子匹配细节，请设置 `CLAUDE_CODE_DEBUG_LOG_LEVEL=verbose` 以查看额外日志行，例如钩子匹配器计数和查询匹配。

关于钩子不触发、Stop 钩子持续阻止或配置错误等常见问题的排查，请参阅指南中的[限制与排查](https://code.claude.com/docs/en/hooks-guide.md#limitations-and-troubleshooting)。关于涵盖 `/context`、`/doctor` 和设置优先级的更广泛诊断演练，请参阅[调试你的配置](https://code.claude.com/docs/en/debug-your-config.md)。
