---
title: "Codex 文档：Hooks"
linkTitle: "Hooks"
date: 2026-12-04
originalTitle: "Hooks"
sourceUrl: "https://learn.chatgpt.com/docs/hooks"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [扩展机制, Agent 循环, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Hooks 是 Codex 的扩展框架，可在 agent 循环中运行脚本或 MCP 工具，用于日志分析、拦截提示词中的 API key、自动总结记忆、对话回合结束时校验等。事件包括 `SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreModelRequest`、`PostModelRequest`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`Stop`、`Interrupt`。`hooks.json` 可放在系统、用户和受信任项目三个位置，也可在 `config.toml` 的 `[hooks]` 下内联声明；非托管 hook 须先审查并信任（按 hash 记录），`/hooks` 用于查看，`--dangerously-bypass-hook-trust` 可跳过。页面还说明 MCP 工具 hook、`requirements.toml` 托管 hook、插件自带 hook、matcher 模式、输入输出字段，以及 `async` 后台 hook（每会话最多同时运行八个）。

**保留理由**：hook 事件、信任模型、托管与后台执行的完整官方参考，说明 Codex 在 agent 循环各节点开放的拦截点。

---

钩子（Hooks）

钩子是 Codex 的可扩展性框架。它们让你在 agent 循环中运行脚本或 MCP 工具，从而支持以下功能：

- 把对话发送到自定义的日志/分析引擎
- 扫描团队的提示词，阻止误粘贴 API key
- 总结对话，自动创建持久记忆
- 在对话回合停止时运行自定义校验检查，强制执行规范
- 在某个目录下自定义提示词

钩子的运行方式：

- 来自多个文件的匹配钩子都会运行。
- 同一事件的多个匹配命令钩子会并发启动，因此一个钩子无法阻止另一个匹配钩子启动。
- 非托管钩子必须先经过审查并信任，才会运行。

钩子在对话的不同时点运行：

| 时点 | 钩子 |
| --- | --- |
| 一个回合进行期间 | `PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`SubagentStop`、`Stop` |
| 每次模型请求尝试 | `PreModelRequest`、`PostModelRequest` |
| 你打断一个进行中的回合时 | `Interrupt`（对子智能体不运行） |
| 会话或子智能体启动时 | `SessionStart`、`SubagentStart` |
| 主线程结束时 | `SessionEnd`（对子智能体不运行） |

## Codex 从哪里查找钩子

本地 Codex 会在下列位置查找 `hooks.json`。在每个目录中，你也可以在 `config.toml` 的 `[hooks]` 下内联声明钩子。

| 范围 | `hooks.json` 位置 |
| --- | --- |
| 系统（macOS 和 Linux） | `/etc/codex/hooks.json` |
| 系统（Windows） | `%ProgramData%\OpenAI\Codex\hooks.json` |
| 用户 | `$CODEX_HOME/hooks.json` |
| 受信任项目 | `.codex/hooks.json` |

如果未设置 `CODEX_HOME`，用户级文件在 macOS 和 Linux 上是 `~/.codex/hooks.json`，在 Windows 上是 `%USERPROFILE%\.codex\hooks.json`。

即使没有同级的 `config.toml`，或 `requirements.toml` 中没有相应引用，Codex 也能发现独立的 `hooks.json`。如果你移动或删除系统级文件，Codex 下次加载钩子时会跳过该来源。用文件和目录权限控制谁可以编辑或移动它。管理员也可以直接在 `requirements.toml` 中声明钩子。

Codex 会从项目根目录到工作目录逐级检查 `.codex` 目录，并且只从受信任的项目层加载钩子。在链接的 Git worktree 中，项目层可以从主检出（main checkout）里的对应目录读取钩子。用户级和系统级钩子在不受信任的项目中仍可加载。

已启用的插件也可以通过其清单，或默认情况下插件根目录下的 `hooks/hooks.json`，提供[插件自带的钩子](#plugin-bundled-hooks)。插件打包规则见 [构建插件](https://developers.openai.com/plugins/build/plugins#bundled-mcp-servers-and-lifecycle-hooks)。

Codex 会合并来自各来源的匹配钩子。如果两个文件为同一事件注册了同一条命令，该事件发生时 Codex 可能会把它运行两次。当某一层同时在 `hooks.json` 和 `config.toml` 中声明钩子时，Codex 会同时加载两者，并在启动时给出警告。每一层最好只用一种格式。

## 审查并信任钩子

Codex 会先列出已配置的钩子，再决定哪些可以运行。非托管钩子运行之前，Codex 要求你审查并信任钩子的确切定义。Codex 按钩子当前的 hash 记录信任状态，因此新增或变更的钩子会被标记为待审查，在获得信任之前会被跳过。

在 CLI 中使用 `/hooks` 查看钩子来源、审查新增或变更的钩子、信任钩子，或禁用单个非托管钩子。如果启动时需要审查钩子，Codex 会打印警告，提示你打开 `/hooks`。

来自系统、MDM、云端或 `requirements.toml` 的托管钩子会被标记为托管、按策略视为可信，且无法从用户的钩子浏览器中禁用。

对于已在 Codex 之外审查过钩子来源的一次性自动化，可以传入 `--dangerously-bypass-hook-trust`，让该次调用在不需要已持久化的钩子信任的情况下运行已启用的钩子。

## 配置结构

钩子分三个层级组织：

- 一个钩子事件，例如 `PreToolUse`、`PostToolUse`、`PreCompact`、`SubagentStart` 或 `Stop`
- 一个匹配组（matcher group），决定该事件何时匹配
- 一个或多个钩子处理器（hook handler），在匹配组匹配时运行

```json
{
  "description": "Optional lifecycle hooks for this workspace.",
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.codex/hooks/session_start.py",
            "statusMessage": "Loading session notes",
            "additionalContextLimit": 5000
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.codex/hooks/session_end.py",
            "timeout": 3
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/usr/bin/python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.py\"",
            "statusMessage": "Checking Bash command"
          }
        ]
      }
    ],
    "PermissionRequest": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/usr/bin/python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/permission_request.py\"",
            "statusMessage": "Checking approval request"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/usr/bin/python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/post_tool_use_review.py\"",
            "statusMessage": "Reviewing Bash output"
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/usr/bin/python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/user_prompt_submit_data_flywheel.py\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/usr/bin/python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/stop_continue.py\"",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

说明：

- `description` 是 `hooks.json` 文件可选的顶层元数据，不影响哪些钩子运行。
- `timeout` 以秒为单位。
- 省略 `timeout` 时，大多数钩子使用 `600` 秒。
  - `SessionEnd` 和 `Interrupt` 默认使用 `1` 秒，最多支持 `3` 秒。
- `statusMessage` 是可选项。
- `additionalContextLimit` 设定命令钩子可向模型发送多少 `additionalContext`；超过后 Codex 会把完整文本保存到磁盘，改为发送较短的预览。见[钩子的超长输出](#large-hook-output)。
- `commandWindows` 是可选的、仅限 Windows 的命令覆盖。在 TOML 中可以使用 `command_windows` 或 `commandWindows`。
- 把 `async` 设为 `true` 可[在后台运行命令钩子](#run-hooks-in-the-background)。
- 支持 `command` 和 `mcp_tool` 处理器；`prompt` 和 `agent` 处理器会被解析但跳过。
- 命令以会话的 `cwd` 作为工作目录运行。
- 对于仓库内的钩子，最好从 git 根目录解析路径，而不是使用 `.codex/hooks/...` 这类相对路径。Codex 可能从子目录启动，基于 git 根的路径能让钩子位置保持稳定。

`config.toml` 中等价的内联 TOML：

```toml
[[hooks.SessionStart]]
matcher = "^compact$"

[[hooks.SessionStart.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/session_start.py"'
additionalContextLimit = 5000

[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.py"'
timeout = 30
statusMessage = "Checking Bash command"

[[hooks.PostToolUse]]
matcher = "^Bash$"

[[hooks.PostToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/post_tool_use_review.py"'
timeout = 30
statusMessage = "Reviewing Bash output"
```

## MCP 工具钩子

MCP 工具钩子让生命周期事件调用一个已连接 MCP 服务器上的工具。它把结构化参数直接发送给该工具，并使用与命令钩子相同的信任审查和输出约定。

### 配置 MCP 工具钩子

这个钩子要求 `scanner` MCP 服务器在 Codex 写入或编辑文件后扫描每个补丁：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "scanner",
            "tool": "scan_patch",
            "input": { "patch": "${tool_input.command}" },
            "timeout": 30,
            "statusMessage": "Scanning edited files"
          }
        ]
      }
    ]
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `type` | 必须是 `mcp_tool`。 |
| `server` | 必填，已连接 MCP 服务器的名称。 |
| `tool` | 必填，该服务器暴露的工具名称。 |
| `input` | 可选的 JSON 对象，包含参数模板。默认为 `{}`。 |
| `timeout` | 可选的活动执行超时，单位为秒。默认为 `600`。 |
| `statusMessage` | 可选，钩子运行期间显示的消息。 |

### 从钩子事件展开参数

用 `${field.nested}` 从钩子事件中读取点号分隔的字段。占满整个值的占位符会保留其 JSON 类型；位于更长字符串内部的占位符会渲染为文本。Codex 会递归展开对象和数组。

对于一个包含 `{"tool_input":{"file_path":"src/main.rs","count":3}}` 的事件，这个参数模板：

```json
{
  "path": "${tool_input.file_path}",
  "count": "${tool_input.count}",
  "message": "Scanning ${tool_input.file_path}"
}
```

会变成：

```json
{
  "path": "src/main.rs",
  "count": 3,
  "message": "Scanning src/main.rs"
}
```

### 执行与生命周期

- 钩子使用已有的 MCP 连接，不会启动或重连服务器。
- 当工具返回阻止决定时，钩子可以阻止该操作。错误、找不到服务器和工具不可用都不会阻止该操作。
- MCP 工具钩子同步运行，不请求工具审批，也不触发其他钩子。
- 以钩子和服务器中超时较短的一方为准。等待 MCP elicitation 响应所花的时间不计入超时。
- `SessionStart` 钩子可能在 MCP 服务器就绪之前运行。如果出现这种情况，它们不会阻塞会话。
- `SessionEnd` 不支持 MCP 工具钩子。

## 关闭钩子

钩子默认启用。要在 `config.toml` 中关闭它们，设置：

```toml
[features]
hooks = false
```

用 `hooks` 作为功能键。`codex_hooks` 仍可作为已弃用的别名使用。管理员可以用同样的方式在 `requirements.toml` 中通过 `[features].hooks = false` 强制关闭钩子。

## 来自 `requirements.toml` 的托管钩子

为协调任务的运行环境选择钩子。

### 云端编排下的钩子

在启用了托管策略和远程钩子的工作区中，带本地计算机访问权限的 Work Cloud 和 dots 可以在支持的任务和工具事件上调用 MCP 服务。这些调用使用工作区管理员在 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security#hooks-in-local-computer-access-with-work-cloud) 中配置的 `mcp_tool` 处理器。不带本地计算机访问权限的 Work Cloud 和个人账户不使用这些企业钩子。

即使工具运行在已连接的计算机上，云端编排也只支持 Global MCP 钩子。它不支持 command、prompt 或 agent 处理器，不支持来自本地配置、插件或本地目录的钩子，不支持按环境限定的钩子，也不支持 `SessionEnd` MCP 钩子。当编排和执行都在本地时，仅在本地的 Work 和 Codex 线程继续支持它们现有的钩子。

受支持的钩子可以通过返回明确的拒绝来决定阻止某个操作。`PreToolUse` 的错误、超时或格式错误的响应可能让工具继续运行。MCP 钩子只提供审计线索的一部分。关于上线检查和审计覆盖，见 [Check hooks and network compatibility](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#check-hooks-and-network-compatibility)。

### 本地 Codex 中的托管钩子

在 `requirements.toml` 的 `[hooks]` 下定义本地 Codex 钩子。即使对在本地关闭了钩子的用户也要强制执行托管钩子，可以在 `requirements.toml` 中与 `[hooks]` 一起固定 `[features].hooks = true`。要忽略用户、项目、会话和插件钩子，同时仍然允许管理员托管钩子，设置 `allow_managed_hooks_only = true`。

```toml
allow_managed_hooks_only = true

[features]
hooks = true

[hooks]
managed_dir = "/enterprise/hooks"
windows_managed_dir = 'C:\enterprise\hooks'

[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "python3 /enterprise/hooks/pre_tool_use_policy.py"
command_windows = 'py -3 C:\enterprise\hooks\pre_tool_use_policy.py'
timeout = 30
statusMessage = "Checking managed Bash command"
```

托管钩子的说明：

- `managed_dir`（macOS 和 Linux）和 `windows_managed_dir`（Windows）说明你把 `requirements.toml` 中声明的钩子所用脚本安装在何处。设置其中任一目录并不会新增 `hooks.json` 的搜索位置。
- Codex 不分发 `managed_dir` 中的脚本；你的企业工具需要单独安装和更新它们。
- 托管钩子的命令应使用配置的托管目录下的绝对脚本路径。
- `allow_managed_hooks_only = true` 会跳过来自用户、项目、会话和插件来源的钩子，但仍会从 `requirements.toml` 及其他托管配置层加载托管钩子。

## 插件自带的钩子

插件启用后，Codex 可以从该插件加载生命周期钩子，与用户、项目和托管钩子并存。

默认情况下，Codex 在插件根目录内查找 `hooks/hooks.json`。插件清单可以通过 `.codex-plugin/plugin.json` 中的 `hooks` 条目覆盖该默认值。清单条目可以是 `./` 前缀的路径、`./` 前缀路径的数组、内联钩子对象，或内联钩子对象的数组。

```json
{
  "name": "repo-policy",
  "hooks": "./hooks/hooks.json"
}
```

清单中的钩子路径相对于插件根目录解析，并且必须留在该根目录内。如果清单定义了 `hooks`，Codex 会使用这些清单条目而不是默认的 `hooks/hooks.json`。

插件钩子的命令会收到以下环境变量：

- `PLUGIN_ROOT` 是 Codex 特有的扩展，指向已安装插件的根目录。
- `PLUGIN_DATA` 是 Codex 特有的扩展，指向插件的可写数据目录。
- 为了兼容现有的插件钩子，Codex 也会设置 `CLAUDE_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_DATA`。

插件钩子使用与其他钩子相同的事件 schema。它们运行前需要经过审查并信任。在 CLI 中打开 `/hooks`；在桌面应用中，在输入框（composer）中选择 **审查钩子**，或打开 **设置 > 钩子**。如果插件更新改变了自带的脚本，即使钩子定义未变，Codex 也要求重新审查。

## matcher 模式

`matcher` 字段是一个正则表达式字符串，用于筛选钩子何时触发。使用 `"*"`、`""`，或完全省略 `matcher`，即可匹配某个受支持事件的每一次发生。

目前只有部分 Codex 事件会遵循 `matcher`：

| 事件 | `matcher` 筛选什么 | 说明 |
| --- | --- | --- |
| `PermissionRequest` | 工具名 | 支持包括 `Bash`、`apply_patch`\* 和 MCP 工具名 |
| `PostToolUse` | 工具名 | 见[工具覆盖范围](#tool-coverage) |
| `PostCompact` | 压缩触发方式 | 值为 `manual` 或 `auto` |
| `PreModelRequest`、`PostModelRequest` | 不支持 | 两个事件对每次模型请求尝试都会运行 |
| `PreCompact` | 压缩触发方式 | 值为 `manual` 或 `auto` |
| `PreToolUse` | 工具名 | 见[工具覆盖范围](#tool-coverage) |
| `SessionEnd` | 结束原因 | 目前只有 `other` |
| `SessionStart` | 启动来源 | 值为 `startup`、`resume`、`clear`、`compact` 和 `fork` |
| `SubagentStart` | 子智能体类型 | 值取决于启动的子智能体 |
| `SubagentStop` | 子智能体类型 | 值取决于停止的子智能体 |
| `UserPromptSubmit` | 不支持 | 该事件会忽略配置的任何 `matcher` |
| `Stop` | 不支持 | 该事件会忽略配置的任何 `matcher` |
| `Interrupt` | 不支持 | 该事件会忽略配置的任何 `matcher` |

\*对于 `apply_patch`，`matcher` 的值也可以使用 `Edit` 或 `Write`。

示例：

- `Bash`
- `^apply_patch$`
- `Edit|Write`
- `mcp__filesystem__read_file`
- `mcp__filesystem__.*`
- `startup|resume|clear|compact|fork`
- `manual|auto`

### 工具覆盖范围

`PreToolUse` 和 `PostToolUse` 能观察的不只是 shell 和 MCP 调用。大多数本地函数工具走同一条钩子路径，因此你可以匹配它们的工具名、检查其 JSON 参数，并且对 `PreToolUse` 还可以阻止或改写该调用。

| 工具路径 | `PreToolUse` | `PostToolUse` | 说明 |
| --- | --- | --- | --- |
| Shell 命令 | 是 | 是 | 以 `Bash` 匹配。 |
| 统一执行（`exec_command`） | 是 | 是 | 以 `Bash` 匹配。之后用 `write_stdin` 轮询时，如果原命令已完成，可以投递该命令的 `PostToolUse`。 |
| `apply_patch` | 是 | 是 | 以 `apply_patch`、`Edit` 或 `Write` 匹配。 |
| MCP 工具 | 是 | 是 | 匹配 MCP 工具名，例如 `mcp__filesystem__read_file`。 |
| 其他本地函数工具 | 是 | 是 | 匹配函数工具名，例如 `update_plan`。`spawn_agent` 也会匹配 `Agent`。 |
| 托管工具，例如 `WebSearch` | 否 | 否 | 这些工具不走本地函数工具的钩子路径。 |

`write_stdin` 是已有统一执行会话的传输通道。当它向一个已经通过 `PreToolUse` 的命令发送输入或轮询时，不会再次运行 `PreToolUse`。

某些专用工具路径可以选择退出默认钩子路径。把工具钩子当作有用的防护栏，而不是完整的强制边界。

## 通用输入字段

每个命令钩子都会在 `stdin` 上收到一个 JSON 对象。

以下是通常会用到的共享字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `session_id` | `string` | 当前 Codex 会话 ID。子智能体钩子使用父会话 ID。 |
| `transcript_path` | `string \| null` | 会话转录文件的路径（如果有） |
| `cwd` | `string` | 会话的工作目录 |
| `hook_event_name` | `string` | 当前钩子事件名 |
| `model` | `string` | Codex 特有的扩展。当前使用的模型 slug |

回合级钩子会在其事件专属表格中把 `turn_id` 列为 Codex 特有的扩展字段。

`SessionStart`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`UserPromptSubmit`、`SubagentStart`、`SubagentStop`、`Stop` 和 `Interrupt` 还会包含 `permission_mode`，它把当前的权限模式描述为 `default`、`acceptEdits`、`plan`、`dontAsk` 或 `bypassPermissions`。

`transcript_path` 指向对话转录，只是为了方便；转录格式并不是钩子的稳定接口，可能随时间变化。

如果你需要完整的线上格式，见 [Schema](#schemas)。

## 通用输出字段

`SessionStart`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`SubagentStop` 和 `Stop` 支持这些共享 JSON 字段。`SubagentStart` 对 `systemMessage` 和钩子特有的上下文接受同样的结构，但 `continue: false` 不会停止子智能体：

```json
{
  "continue": true,
  "stopReason": "optional",
  "systemMessage": "optional",
  "suppressOutput": false
}
```

| 字段 | 效果 |
| --- | --- |
| `continue` | 若为 `false`，把该次钩子运行标记为已停止 |
| `stopReason` | 记录为停止的原因 |
| `systemMessage` | 在 UI 或事件流中作为警告展示 |
| `suppressOutput` | 目前会解析，但尚未实现 |

退出码为 `0` 且没有输出，视为成功，Codex 继续执行。

`PreToolUse` 和 `PermissionRequest` 支持 `systemMessage`，但这两个事件目前不支持 `continue`、`stopReason` 和 `suppressOutput`。如果 `PreToolUse` 钩子返回了其中某个不受支持的字段，Codex 会把该次钩子运行标记为失败，报告错误，并继续执行工具调用。

`PostToolUse` 支持 `systemMessage`、`continue: false` 和 `stopReason`。`suppressOutput` 会被解析，但该事件目前不支持它。

### 钩子的超长输出

默认情况下，Codex 把每条模型可见的钩子输出消息限制在约 2,500 个 token。如果钩子返回的更多，Codex 会把完整文本保存到 `<temp_dir>/hook_outputs/<session_id>/<uuid>.txt`，并给模型一个带头尾的预览以及已保存文件的路径。这一机制称为 **spilling**：Codex 把超长输出存到磁盘，并用一段较短的、模型可见的预览替换它。如果文件写不进去，模型仍会收到截断的预览。

让钩子和插件的上下文保持简洁。来自多个钩子和插件的上下文会累加，可能降低模型表现；调高 `additionalContextLimit` 会增加这一风险。除非钩子强制执行严格的输出上限，否则避免把该限制设为 `0`；否则单个钩子就可能耗尽整个上下文窗口。

对于任何返回 `additionalContext` 的命令钩子，在处理器上设置 `additionalContextLimit` 以自定义近似的 token 阈值：

```json
{
  "type": "command",
  "command": "python3 ~/.codex/hooks/session_start.py",
  "additionalContextLimit": 5000
}
```

省略 `additionalContextLimit` 时使用默认的 `2500` token 阈值。使用正整数选择其他阈值，或用 `0` 把处理器的完整附加上下文直接传给模型。Codex 分别评估每个匹配的处理器。对于无法产生附加上下文的事件，Codex 会忽略 `additionalContextLimit` 并报告配置警告。

该设置只作用于 `additionalContext`。工具反馈和继续执行的提示词仍使用默认限制。

由于超长输出可能被写入磁盘，避免在钩子输出中返回密钥或其他敏感数据。

## 在后台运行钩子

默认情况下，Codex 会等待命令钩子完成，再继续触发它的操作。把 `async` 设为 `true`，命令钩子就会在后台运行，而 Codex 继续执行。

### 配置后台钩子

在 `hooks.json` 的命令处理器中添加 `"async": true`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.codex/hooks/post_tool_use.py",
            "async": true,
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

对于 `config.toml` 中的内联钩子，设置 `async = true`：

```toml
[[hooks.PostToolUse]]
matcher = "Bash"

[[hooks.PostToolUse.hooks]]
type = "command"
command = "python3 ~/.codex/hooks/post_tool_use.py"
async = true
timeout = 120
```

后台钩子使用与同步命令钩子相同的输入、匹配、信任审查、超时和[超长输出处理](#large-hook-output)。与其他命令钩子一样，`timeout` 以秒为单位，默认 `600`。`Interrupt` 钩子默认一秒、最长三秒，在后台运行时也是如此。

### 后台钩子如何运行

后台钩子完成后，Codex 会在对话中的下一个安全时点投递受支持的信息性输出：

- 如果回合正在进行，Codex 会等当前的模型请求和工具调用完成，然后让该输出对该回合的下一次模型请求可用。
- 如果没有进行中的回合，Codex 会等到下一个用户回合。后台钩子完成并不会启动新回合。

使用与同步钩子相同的事件专属 JSON 输出。Codex 会把 `additionalContext` 加入模型的上下文，并把 `systemMessage` 作为警告展示。

后台钩子无法阻止、批准、改写或以其他方式控制触发它的操作。工具策略、权限决定、提示词拒绝或回合继续，请使用同步钩子。

### 限制

- 每个会话中，Codex 最多并发运行八个后台钩子。额外的钩子会等运行中的钩子完成后才开始。
- 每次匹配的调用独立运行，后台钩子的完成顺序可能与启动顺序不同。
- 会话结束时，Codex 会取消未完成的后台钩子，并丢弃尚未投递的输出。
- `SessionEnd` 钩子始终同步运行。

## 钩子

### SessionStart

对于该事件，`matcher` 作用于 `source`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `source` | `string` | 会话如何启动：`startup`、`resume`、`clear`、`compact` 或 `fork` |

分叉的线程使用 `source: "fork"`。恢复一个提供了历史记录的线程仍使用 `source: "resume"`。

`stdout` 上的纯文本会作为额外的开发者上下文加入。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)和这个钩子特有的结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Load the workspace conventions before editing."
  }
}
```

该 `additionalContext` 文本会作为额外的开发者上下文加入。

Codex 压缩根会话之后，匹配 `source: "compact"` 的 `SessionStart` 钩子会在下一次模型请求之前运行。当自动压缩发生在回合中途时也是如此：Codex 会把钩子的附加上下文投递给紧接着的继续执行，而不是等到之后的用户回合。如果钩子返回 `continue: false`，Codex 会结束该回合，不再发送模型请求。

### SessionEnd

`SessionEnd` 让你在会话结束时运行命令，例如保存最终笔记或清理文件。当你归档或删除一个仍然打开的对话、Codex 正常关闭，或对话已空闲且在任何已连接客户端中 30 分钟未打开时，它会在主线程上运行。它不会对子智能体运行。

切换离开某个对话或调用 `thread/unsubscribe` 并不会立即结束会话，因此不会马上运行 `SessionEnd`。钩子运行时仍可读取会话转录。

对于该事件，`matcher` 筛选 `reason`。目前 `reason` 总是 `other`。你可以省略 `matcher`，或用 `other` 在每次 `SessionEnd` 事件上运行。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `reason` | `string` | 会话结束的原因：`other` |

例如，`SessionEnd` 命令会收到：

```json
{
  "session_id": "thr_123",
  "transcript_path": "/workspace/.codex/rollout.jsonl",
  "cwd": "/workspace",
  "hook_event_name": "SessionEnd",
  "reason": "other"
}
```

即使 `async` 为 `true`，`SessionEnd` 钩子也始终同步运行。它们只起提示作用，因此其输出不会影响 Codex，也不会让线程保持打开。如果命令超时或以错误退出，Codex 会把它报告为钩子失败。

### SubagentStart

对于该事件，`matcher` 作用于 `agent_type`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `agent_id` | `string` | 子智能体的标识符 |
| `agent_type` | `string` | 子智能体类型或配置档案 |
| `permission_mode` | `string` | 当前权限模式 |

`stdout` 上的纯文本会作为子智能体的额外开发者上下文加入。

`stdout` 上的 JSON 支持 `systemMessage` 和这个钩子特有的结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SubagentStart",
    "additionalContext": "Review the repository test conventions first."
  }
}
```

该 `additionalContext` 文本会作为子智能体的额外开发者上下文加入。`continue: false` 出于兼容性会被解析，但不会阻止子智能体启动。

### PreToolUse

`PreToolUse` 可以拦截 Bash、通过 `apply_patch` 执行的文件编辑、MCP 工具调用以及其他本地函数工具。受支持的路径和例外见[工具覆盖范围](#tool-coverage)。

`matcher` 作用于 `tool_name` 和匹配器别名。对于通过 `apply_patch` 进行的文件编辑，`matcher` 的值可以使用 `apply_patch`、`Edit` 或 `Write`；钩子输入仍然报告 `tool_name: "apply_patch"`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `tool_name` | `string` | 规范的钩子工具名，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 这样的 MCP 名称 |
| `tool_use_id` | `string` | 本次调用的工具调用 ID |
| `tool_input` | `JSON value` | 工具特有的输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`；MCP 和其他本地函数工具发送各自的参数。 |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 可以使用 `systemMessage`。要拒绝一个受支持的工具调用，返回这个钩子特有的结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook."
  }
}
```

Codex 也接受这种较早的阻止结构：

```json
{
  "decision": "block",
  "reason": "Destructive command blocked by hook."
}
```

你也可以使用退出码 `2`，并把阻止原因写入 `stderr`。

要在不阻止的情况下添加模型可见的上下文，返回 `hookSpecificOutput.additionalContext`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "The pending command touches generated files."
  }
}
```

要在不阻止的情况下改写受支持的工具调用，返回 `permissionDecision: "allow"` 并附上 `updatedInput`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "updatedInput": {
      "command": "echo rewritten"
    }
  }
}
```

对于 Bash 命令和 `apply_patch`，`updatedInput` 必须包含字符串类型的 `command` 字段。对于 MCP 和其他本地函数工具，`updatedInput` 是替换用的参数对象。只在与 `permissionDecision: "allow"` 一起时返回 `updatedInput`；其他形式的 `updatedInput` 会被报告为错误。

`permissionDecision: "ask"`、旧式的 `decision: "approve"`、`continue: false`、`stopReason` 和 `suppressOutput` 会被解析，但尚不支持。Codex 会把该次钩子运行标记为失败，报告错误，并继续执行工具调用。

### PermissionRequest

当 Codex 即将请求审批时，`PermissionRequest` 会运行，例如 shell 升级或托管网络审批。它可以允许该请求、拒绝该请求，或不做决定、让正常的审批提示继续。对于不需要审批的命令，它不会运行。

`matcher` 作用于 `tool_name` 和匹配器别名。当前的规范值包括 `Bash`、`apply_patch` 以及 `mcp__server__tool` 这样的 MCP 工具名；`apply_patch` 也会匹配 `Edit` 和 `Write`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `tool_name` | `string` | 规范的钩子工具名，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 这样的 MCP 名称 |
| `tool_input` | `JSON value` | 工具特有的输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`，MCP 工具则发送全部参数。 |
| `tool_input.description` | `string \| null` | 人类可读的审批原因（如果 Codex 有的话） |

`stdout` 上的纯文本会被忽略。

有些工具输入可能包含人类可读的描述，但不要指望每个工具都有 `tool_input.description` 字段。

要批准该请求，返回：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow"
    }
  }
}
```

要拒绝该请求，返回：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "deny",
      "message": "Blocked by repository policy."
    }
  }
}
```

如果多个匹配的钩子返回决定，任何 `deny` 都优先。否则，`allow` 会让请求继续，而不再显示审批提示。如果没有匹配的钩子做出决定，Codex 使用正常的审批流程。

不要为 `PermissionRequest` 返回 `updatedInput`、`updatedPermissions` 或 `interrupt`；这些字段保留给未来的行为，目前会按失败关闭处理。

### PostToolUse

`PostToolUse` 在受支持的工具产生输出后运行，包括 Bash、`apply_patch`、MCP 工具调用和其他本地函数工具。对于 Bash，它也会在命令以非零状态退出后运行。它无法撤销一个已经运行过的工具产生的副作用。受支持的路径和例外见[工具覆盖范围](#tool-coverage)。

`matcher` 作用于 `tool_name` 和匹配器别名。对于通过 `apply_patch` 进行的文件编辑，`matcher` 的值可以使用 `apply_patch`、`Edit` 或 `Write`；钩子输入仍然报告 `tool_name: "apply_patch"`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `tool_name` | `string` | 规范的钩子工具名，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 这样的 MCP 名称 |
| `tool_use_id` | `string` | 本次调用的工具调用 ID |
| `tool_input` | `JSON value` | 工具特有的输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`；MCP 和其他本地函数工具发送各自的参数。 |
| `tool_response` | `JSON value` | 工具特有的输出。MCP 工具发送 MCP 调用结果；其他本地函数工具通常发送面向模型的输出。 |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 可以使用 `systemMessage` 和这个钩子特有的结构：

```json
{
  "decision": "block",
  "reason": "The Bash output needs review before continuing.",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "The command updated generated files."
  }
}
```

该 `additionalContext` 文本会作为额外的开发者上下文加入。

对于该事件，`decision: "block"` 并不会撤销已完成的 Bash 命令。Codex 会记录该反馈，用反馈替换工具结果，并从钩子提供的消息继续模型的执行。

你也可以使用退出码 `2`，并把反馈原因写入 `stderr`。

要在命令已经运行之后停止对原始工具结果的正常处理，返回 `continue: false`。Codex 会用你的反馈或停止文本替换工具结果，并从那里继续。

`updatedMCPToolOutput` 和 `suppressOutput` 会被解析，但尚不支持。Codex 会把该次钩子运行标记为失败，报告错误，并继续对工具结果的正常处理。

#### 来自代码模式的工具调用

当模型使用代码模式（code mode）从 JavaScript 调用工具时，钩子的决定会作用于该嵌套调用。`PreToolUse` 可以在工具运行前阻止它或改写其输入。阻止性的 `PostToolUse` 无法撤销工具的副作用，但可以阻止原始结果送达正在运行的脚本。

| 钩子结果 | 代码模式看到什么 |
| --- | --- |
| `PreToolUse` 阻止 | 工具运行前，该工具的 promise 就被拒绝。 |
| `PreToolUse` 返回 `updatedInput` | 工具以改写后的输入运行，promise 以该结果解决。 |
| `PostToolUse` 返回 `decision: "block"` 或以退出码 `2` 退出 | 工具先运行，随后 promise 以钩子给出的原因被拒绝。 |
| `PostToolUse` 返回 `continue: false` | Codex 用钩子反馈作为模型可见的结果，但不会拒绝嵌套工具的 promise。 |

### PreModelRequest 与 PostModelRequest

用这些钩子记录模型请求，包括同一回合内的重试。`PreModelRequest` 在每次尝试之前运行；`PostModelRequest` 报告结果。两者都会收到模型和 `turn_id`，在可用时还会收到 `agent_id` 和 `agent_type`。钩子输出仅用于诊断，不能改变模型的上下文，也不能阻止请求。

`PostModelRequest` 包含三个额外字段：

| 字段 | 含义 |
| --- | --- |
| `status` | `completed`、`failed` 或 `cancelled`。 |
| `error` | 可用时的错误消息，否则为 `null`。 |
| `token_usage` | 可用时本次尝试的 token 计数，否则为 `null`。 |

### PreCompact

`PreCompact` 在 Codex 压缩对话之前运行。`matcher` 作用于 `trigger`，其值为 `manual` 和 `auto`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `trigger` | `string` | 触发压缩的方式：`manual` 或 `auto` |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)。如果匹配的 `PreCompact` 钩子返回 `continue: false`，Codex 会在压缩之前停止。

### PostCompact

`PostCompact` 在 Codex 压缩对话之后运行。`matcher` 作用于 `trigger`，其值为 `manual` 和 `auto`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `trigger` | `string` | 触发压缩的方式：`manual` 或 `auto` |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)。如果匹配的 `PostCompact` 钩子返回 `continue: false`，Codex 会在压缩之后停止。

### UserPromptSubmit

该事件目前不使用 `matcher`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `prompt` | `string` | 即将发送的用户提示词 |

`stdout` 上的纯文本会作为额外的开发者上下文加入。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)和这个钩子特有的结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Ask for a clearer reproduction before editing files."
  }
}
```

该 `additionalContext` 文本会作为额外的开发者上下文加入。

要阻止该提示词，返回：

```json
{
  "decision": "block",
  "reason": "Ask for confirmation before doing that."
}
```

你也可以使用退出码 `2`，并把阻止原因写入 `stderr`。

### SubagentStop

对于该事件，`matcher` 作用于 `agent_type`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `agent_id` | `string` | 子智能体的标识符 |
| `agent_type` | `string` | 子智能体类型或配置档案 |
| `agent_transcript_path` | `string \| null` | 子智能体转录文件的路径（如果有） |
| `stop_hook_active` | `boolean` | 该子智能体是否已经继续过 |
| `last_assistant_message` | `string \| null` | 子智能体最新的助手消息（如果有） |

`SubagentStop` 以 `0` 退出时预期 `stdout` 上是 JSON。纯文本输出对该事件无效。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)。要请求 Codex 继续子智能体流程，返回：

```json
{
  "decision": "block",
  "reason": "Run one more focused pass inside the subagent."
}
```

你也可以使用退出码 `2`，并把继续的原因写入 `stderr`。

如果任何匹配的 `SubagentStop` 钩子返回 `continue: false`，它的优先级高于其他匹配 `SubagentStop` 钩子给出的继续决定。

### Stop

该事件目前不使用 `matcher`。

除[通用输入字段](#common-input-fields)之外的字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `turn_id` | `string` | Codex 特有的扩展。当前 Codex 回合 ID |
| `stop_hook_active` | `boolean` | 该回合是否已经被 `Stop` 继续过 |
| `last_assistant_message` | `string \| null` | 最新的助手消息文本（如果有） |

`Stop` 以 `0` 退出时预期 `stdout` 上是 JSON。纯文本输出对该事件无效。

`stdout` 上的 JSON 支持[通用输出字段](#common-output-fields)。要让 Codex 继续，返回：

```json
{
  "decision": "block",
  "reason": "Run one more pass over the failing tests."
}
```

你也可以使用退出码 `2`，并把继续的原因写入 `stderr`。

对于该事件，`decision: "block"` 并不会拒绝该回合。它会告诉 Codex 继续，并自动创建一个新的继续执行提示词，该提示词充当新的用户提示词，使用你的 `reason` 作为其文本。

如果任何匹配的 `Stop` 钩子返回 `continue: false`，它的优先级高于其他匹配 `Stop` 钩子给出的继续决定。

### Interrupt

`Interrupt` 在你打断主线程上正在进行的回合时运行。用它记录中断，或清理钩子启动的工作。它不会对空闲线程或子智能体运行，配置的任何 `matcher` 都会被忽略。

除[通用输入字段](#common-input-fields)之外，该事件还包含 `turn_id`（被中断回合的 ID）和 `permission_mode`。

命令钩子默认超时为一秒。配置的超时被限制在一到三秒之间。钩子输出无法阻止中断，也无法重启该回合。以 `0` 退出且没有输出，或返回带可选 `systemMessage` 的 JSON 来展示警告。纯文本输出对该事件无效。

```json
{ "systemMessage": "Saved the interrupted turn to the local audit log." }
```

## Schema

链接的 `main` 分支 schema 可能包含当前发布版中没有的钩子字段。以本页作为发布版行为的参考。

如果你需要当前确切的线上格式，见 [Codex GitHub 仓库](https://github.com/openai/codex/tree/main/codex-rs/hooks/schema/generated)中生成的 schema。

### 纯文本别名

- string | null
