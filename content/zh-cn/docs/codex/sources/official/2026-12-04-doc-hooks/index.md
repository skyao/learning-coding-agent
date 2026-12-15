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
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 安全]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：MCP 工具 hook 行改为「MCP tools called by the model」并说明包含 code mode 中的调用，新增「Direct calls from MCP Apps」不可 hook 一行；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Hooks 是 Codex 的扩展框架，可在 agent 循环中运行脚本或 MCP 工具，用于日志分析、拦截提示词中的 API key、自动总结记忆、对话回合结束时校验等。事件包括 `SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreModelRequest`、`PostModelRequest`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`Stop`、`Interrupt`。`hooks.json` 可放在系统、用户和受信任项目三个位置，也可在 `config.toml` 的 `[hooks]` 下内联声明；非托管 hook 须先审查并信任（按 hash 记录），`/hooks` 用于查看，`--dangerously-bypass-hook-trust` 可跳过。页面还说明 MCP 工具 hook、`requirements.toml` 托管 hook、插件自带 hook、matcher 模式、输入输出字段，以及 `async` 后台 hook（每会话最多同时运行八个）；模型调用的 MCP 工具（含 code mode 中的调用）可触发 hook，而 MCP Apps 小部件直接发起的 `tools/call` 不会触发。

**保留理由**：hook 事件、信任模型、托管与后台执行的完整官方参考，说明 Codex 在 agent 循环各节点开放的拦截点。

---

钩子（Hooks）

钩子是 Codex 的扩展性框架。它们让你可以在智能体循环（agentic loop）中运行脚本或 MCP 工具，从而支持以下功能：

- 将聊天发送到自定义日志/分析引擎
- 扫描你团队的提示词，阻止意外粘贴 API 密钥
- 总结聊天，自动创建持久记忆
- 在聊天回合停止时运行自定义校验检查，落实标准
- 在特定目录中自定义提示

钩子的运行方式：

- 来自多个文件的匹配钩子都会运行。
- 同一事件的多个匹配命令钩子会并发启动，因此一个钩子无法阻止另一个匹配钩子启动。
- 非托管钩子必须先经过审查并受信任，才能运行。

钩子在对话的不同时间点运行：

| 时间点                             | 钩子                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 回合执行期间                     | `PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`SubagentStop`、`Stop` |
| 每次模型请求尝试    | `PreModelRequest`、`PostModelRequest`                                                                                     |
| 你中断一个进行中的回合时 | `Interrupt`（不对子智能体运行）                                                                                   |
| 会话或子智能体启动时 | `SessionStart`、`SubagentStart`                                                                                           |
| 主线程结束时         | `SessionEnd`（不对子智能体运行）                                                                                  |

## Codex 在哪里查找钩子

本地 Codex 在以下位置查找 `hooks.json`。在每个目录中，也可以在 `config.toml` 的 `[hooks]` 下内联声明钩子。

| 范围                    | `hooks.json` 位置                   |
| ------------------------ | --------------------------------------- |
| 系统（macOS 和 Linux） | `/etc/codex/hooks.json`                 |
| 系统（Windows）         | `%ProgramData%\OpenAI\Codex\hooks.json` |
| 用户                     | `$CODEX_HOME/hooks.json`                |
| 受信任项目          | `.codex/hooks.json`                     |

如果未设置 `CODEX_HOME`，用户文件在 macOS 和 Linux 上为 `~/.codex/hooks.json`，在 Windows 上为 `%USERPROFILE%\.codex\hooks.json`。

Codex 会发现独立的 `hooks.json`，即使它旁边没有 `config.toml`，也没有在 `requirements.toml` 中被引用。如果你移动或删除系统文件，Codex 下次加载钩子时会跳过该来源。使用文件和目录权限来控制谁可以编辑或移动它。管理员也可以直接在 [`requirements.toml`](#managed-hooks-in-local-codex) 中声明钩子。

Codex 从项目根目录到工作目录逐级检查 `.codex` 目录，并且只从受信任项目层加载钩子。在链接的 Git 工作树（worktree）中，项目层可以从主检出的对应目录读取钩子。用户钩子和系统钩子仍可在不受信任的项目中加载。

启用的插件也可以通过其清单（manifest）或默认的插件根目录下的 `hooks/hooks.json` 提供[自带钩子](#plugin-bundled-hooks)。插件的打包规则见[构建插件](https://developers.openai.com/plugins/build/plugins#bundled-mcp-servers-and-lifecycle-hooks)。

Codex 会合并来自不同来源的匹配钩子。如果两个文件为同一事件注册了相同的命令，该事件发生时 Codex 可能会运行该命令两次。当同一层同时在 `hooks.json` 和 `config.toml` 中声明钩子时，Codex 会全部加载并在启动时发出警告。建议每层只用一种格式。

## 审查并信任钩子

Codex 在决定哪些钩子可以运行之前会先列出已配置的钩子。非托管钩子运行前，Codex 要求你审查并信任确切的钩子定义。Codex 按钩子当前的哈希记录信任状态，因此新增或变更的钩子会被标记为待审查，并在受信任之前跳过。

在 CLI 中使用 `/hooks` 检查钩子来源、审查新增或变更的钩子、信任钩子，或禁用单个非托管钩子。如果启动时有钩子需要审查，Codex 会打印一条警告，提示你打开 `/hooks`。

来自系统、MDM、云端或 `requirements.toml` 来源的托管钩子被标记为托管、按策略受信任，并且无法从用户钩子浏览器中禁用。

对于已经在 Codex 外部审核过钩子来源的一次性自动化，传入 `--dangerously-bypass-hook-trust`，即可在该次调用中运行已启用的钩子而无需持久化的钩子信任。

## 配置结构

钩子按三个层级组织：

- 钩子事件，例如 `PreToolUse`、`PostToolUse`、`PreCompact`、`SubagentStart` 或 `Stop`
- 匹配器组（matcher group），决定该事件何时匹配
- 一个或多个钩子处理程序（hook handler），在匹配器组匹配时运行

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

- `description` 是 `hooks.json` 文件可选的最顶层元数据。它不会改变运行哪些钩子。
- `timeout` 以秒为单位。
- 如果省略 `timeout`，Codex 对大多数钩子使用 `600` 秒。
  - `SessionEnd` 和 `Interrupt` 默认使用 `1` 秒，最多支持 `3` 秒。
- `statusMessage` 可选。
- `additionalContextLimit` 设置命令钩子在 Codex 将全文保存到磁盘并改为发送较短预览之前，可以发送给模型的 `additionalContext` 量。见[钩子输出过大](#large-hook-output)。
- `commandWindows` 是可选的 Windows 专用命令覆盖项。在 TOML 中，使用 `command_windows` 或 `commandWindows`。
- 将 `async` 设为 `true`，可在[后台运行命令钩子](#run-hooks-in-the-background)。
- 支持 `command` 和 `mcp_tool` 处理程序。`prompt` 和 `agent` 处理程序会被解析但跳过。
- 命令以会话的 `cwd` 作为工作目录运行。
- 对于仓库本地钩子，建议从 git 根目录解析路径，而不是使用 `.codex/hooks/...` 这样的相对路径。Codex 可能从子目录启动，基于 git 根目录的路径可以保持钩子位置稳定。

`config.toml` 中的等价内联 TOML：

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

MCP 工具钩子（MCP tool hook）让生命周期事件可以调用已连接 MCP 服务器上的工具。它直接将结构化参数发送给工具，并使用与命令钩子相同的信任审查和输出约定。

### 配置 MCP 工具钩子

此钩子要求 `scanner` MCP 服务器在 Codex 写入或编辑文件后扫描每个补丁：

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

| 字段           | 含义                                                          |
| --------------- | ---------------------------------------------------------------- |
| `type`          | 必须为 `mcp_tool`。                                              |
| `server`        | 必填，已连接 MCP 服务器的名称。                |
| `tool`          | 必填，该服务器公开的工具名称。                  |
| `input`         | 可选的参数模板 JSON 对象。默认为 `{}`。    |
| `timeout`       | 可选的活动执行超时（秒）。默认为 `600`。 |
| `statusMessage` | 钩子运行期间显示的可选消息。                      |

### 从钩子事件展开参数

使用 `${field.nested}` 从钩子事件读取点分字段。占位符若填充整个值，则保留其 JSON 类型。占位符位于较长字符串中时渲染为文本。Codex 会递归展开对象和数组。

对于包含 `{"tool_input":{"file_path":"src/main.rs","count":3}}` 的事件，以下参数模板：

```json
{
  "path": "${tool_input.file_path}",
  "count": "${tool_input.count}",
  "message": "Scanning ${tool_input.file_path}"
}
```

会变为：

```json
{
  "path": "src/main.rs",
  "count": 3,
  "message": "Scanning src/main.rs"
}
```

### 执行与生命周期

- 钩子使用现有的 MCP 连接。它们不会启动或重新连接服务器。
- 当工具返回阻止决定时，钩子可以阻止操作。错误、缺失的服务器和不可用的工具不会阻止操作。
- MCP 工具钩子同步运行。它们不会请求工具批准，也不会触发其他钩子。
- 适用较短的钩子或服务器超时。等待 MCP elicitation 响应所花的时间不计入超时。
- `SessionStart` 钩子可能在 MCP 服务器就绪之前运行。如果发生这种情况，它们不会阻止会话。
- `SessionEnd` 不支持 MCP 工具钩子。

## 关闭钩子

钩子默认启用。要在 `config.toml` 中关闭它们，设置：

```toml
[features]
hooks = false
```

使用 `hooks` 作为功能键。`codex_hooks` 仍可作为已弃用的别名使用。管理员可以在 `requirements.toml` 中用 `[features].hooks = false` 以同样方式强制关闭钩子。

## 来自 `requirements.toml` 的托管钩子

为协调任务的环境选择钩子。

### 使用云端编排的钩子

在启用了托管策略和远程钩子的工作区中，具有本地计算机访问权限的 Work Cloud 和 dots 可以在受支持的任务和工具事件上调用 MCP 服务。这些调用使用工作区管理员在 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security#hooks-in-local-computer-access-with-work-cloud) 中配置的 `mcp_tool` 处理程序。没有本地计算机访问权限的 Work Cloud 和个人账户不使用这些企业钩子。

云端编排仅支持全局 MCP 钩子，即使工具运行在已连接的计算机上也是如此。它不支持命令、prompt 或 agent 处理程序，不支持来自本地配置、插件或本地目录的钩子，不支持按环境限定的钩子，也不支持 `SessionEnd` MCP 钩子。当编排和执行都在本地时，仅本地的 Work 和 Codex 线程继续支持其现有钩子。

受支持的钩子可以通过返回明确的拒绝来阻止某个操作。`PreToolUse` 错误、超时或格式错误的响应可能让工具继续运行。MCP 钩子仅提供部分审计轨迹。关于推广检查和审计覆盖，见[检查钩子和网络兼容性](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#check-hooks-and-network-compatibility)。

### 本地 Codex 中的托管钩子

在 `requirements.toml` 的 `[hooks]` 下定义本地 Codex 钩子。即使对于在本地禁用了钩子的用户也要强制执行托管钩子，请在 `requirements.toml` 中与 `[hooks]` 一起固定 `[features].hooks = true`。要忽略用户、项目、会话和插件钩子，同时仍允许管理员托管钩子，设置 `allow_managed_hooks_only = true`。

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

托管钩子说明：

- `managed_dir`（macOS 和 Linux）和 `windows_managed_dir`（Windows）描述你安装 `requirements.toml` 中声明的钩子脚本的位置。设置任一目录不会添加 `hooks.json` 搜索位置。
- Codex 不分发 `managed_dir` 中的脚本；你的企业工具必须单独安装和更新它们。
- 托管钩子命令应使用配置的托管目录下的脚本绝对路径。
- `allow_managed_hooks_only = true` 跳过用户、项目、会话和插件来源的钩子，但仍会加载来自 `requirements.toml` 和其他托管配置层的托管钩子。

## 插件自带钩子

启用插件后，Codex 可以加载该插件的生命周期钩子，与用户、项目和托管钩子一并使用。

默认情况下，Codex 在插件根目录下查找 `hooks/hooks.json`。插件清单可以通过 `.codex-plugin/plugin.json` 中的 `hooks` 条目覆盖该默认设置。清单条目可以是带 `./` 前缀的路径、由带 `./` 前缀路径组成的数组、内联钩子对象，或内联钩子对象数组。

```json
{
  "name": "repo-policy",
  "hooks": "./hooks/hooks.json"
}
```

清单中的钩子路径相对于插件根目录解析，且必须位于该根目录内部。如果清单定义了 `hooks`，Codex 使用这些清单条目而不是默认的 `hooks/hooks.json`。

插件钩子命令接收以下环境变量：

- `PLUGIN_ROOT` 是 Codex 专用扩展，指向已安装的插件根目录。
- `PLUGIN_DATA` 是 Codex 专用扩展，指向插件的可写数据目录。
- Codex 还会设置 `CLAUDE_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_DATA`，以兼容现有插件钩子。

插件钩子使用与其他钩子相同的事件模式（schema）。运行前需审查并信任它们。在 CLI 中打开 `/hooks`。在桌面应用中，在输入框中选择 **审查钩子**，或打开 **Settings > Hooks**。如果插件更新改变了自带的脚本，即使钩子定义保持不变，Codex 也要求重新审查。

## 匹配器模式

`matcher` 字段是正则表达式字符串，用于过滤钩子何时触发。使用 `"*"`、`""` 或完全省略 `matcher` 可匹配受支持事件的每次发生。

当前只有部分 Codex 事件遵循 `matcher`：

| 事件                                 | `matcher` 过滤内容 | 说明                                                          |
| ------------------------------------- | ---------------------- | -------------------------------------------------------------- |
| `PermissionRequest`                   | 工具名称              | 支持包括 `Bash`、`apply_patch`\* 和 MCP 工具名称   |
| `PostToolUse`                         | 工具名称              | 见[工具覆盖范围](#tool-coverage)                            |
| `PostCompact`                         | 压缩触发方式     | 值为 `manual` 或 `auto`                                  |
| `PreModelRequest`、`PostModelRequest` | 不支持          | 两个事件在每次模型请求尝试时都会运行                 |
| `PreCompact`                          | 压缩触发方式     | 值为 `manual` 或 `auto`                                  |
| `PreToolUse`                          | 工具名称              | 见[工具覆盖范围](#tool-coverage)                            |
| `SessionEnd`                          | 结束原因             | 目前只有 `other`                                         |
| `SessionStart`                        | 启动来源           | 值为 `startup`、`resume`、`clear`、`compact` 和 `fork` |
| `SubagentStart`                       | 子智能体类型          | 值取决于启动的子智能体                      |
| `SubagentStop`                        | 子智能体类型          | 值取决于停止的子智能体                       |
| `UserPromptSubmit`                    | 不支持          | 此事件会忽略任何已配置的 `matcher`             |
| `Stop`                                | 不支持          | 此事件会忽略任何已配置的 `matcher`             |
| `Interrupt`                           | 不支持          | 此事件会忽略任何已配置的 `matcher`             |

\*对于 `apply_patch`，`matcher` 值也可以使用 `Edit` 或 `Write`。

示例：

- `Bash`
- `^apply_patch$`
- `Edit|Write`
- `mcp__filesystem__read_file`
- `mcp__filesystem__.*`
- `startup|resume|clear|compact|fork`
- `manual|auto`

### 工具覆盖范围

`PreToolUse` 和 `PostToolUse` 能观察的不只是 shell 和 MCP 调用。大多数本地函数工具使用相同的钩子路径，因此你可以匹配它们的工具名称、检查其 JSON 参数，并且对于 `PreToolUse`，还可以阻止或重写该调用。

| 工具路径                         | `PreToolUse` | `PostToolUse` | 说明                                                                                                                    |
| --------------------------------- | ------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Shell 命令                    | 是          | 是           | 匹配为 `Bash`。                                                                                                         |
| Unified exec（`exec_command`）     | 是          | 是           | 匹配为 `Bash`。后续的 `write_stdin` 轮询可以在该命令完成时传递原命令的 `PostToolUse`。 |
| `apply_patch`                     | 是          | 是           | 匹配为 `apply_patch`、`Edit` 或 `Write`。                                                                              |
| 模型调用的 MCP 工具     | 是          | 是           | 包括[来自 code mode 的调用](#tool-calls-from-code-mode)。匹配诸如 `mcp__filesystem__read_file` 的名称。           |
| 来自 MCP Apps 的直接调用        | 否          | 否            | 例如，小组件在你点击按钮时发送 `tools/call`。                                                        |
| 其他本地函数工具        | 是          | 是           | 匹配函数工具名称，例如 `update_plan`。`spawn_agent` 也匹配 `Agent`。                                 |
| 托管工具，例如 `WebSearch` | 否          | 否            | 这些不使用本地函数工具钩子路径。                                                                       |

`write_stdin` 是现有 unified-exec 会话的传输通道。当它发送输入或轮询已经通过 `PreToolUse` 的命令时，不会再次运行 `PreToolUse`。

某些专用工具路径可以选择退出默认钩子路径。请将工具钩子视为有用的护栏，而不是完整的执行边界。

## 公共输入字段

每个命令钩子都在 `stdin` 上接收一个 JSON 对象。

这些是你通常会使用的共享字段：

| 字段             | 类型             | 含义                                                             |
| ----------------- | ---------------- | ------------------------------------------------------------------- |
| `session_id`      | `string`         | 当前 Codex 会话 ID。子智能体钩子使用父会话 ID。 |
| `transcript_path` | `string \| null` | 会话记录文件的路径（若有）                         |
| `cwd`             | `string`         | 会话的工作目录                                   |
| `hook_event_name` | `string`         | 当前钩子事件名称                                             |
| `model`           | `string`         | Codex 专用扩展。当前活动模型 slug                         |

回合作用域的钩子在各自的事件专属表格中将 `turn_id` 列为 Codex 专用扩展。

`SessionStart`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`UserPromptSubmit`、`SubagentStart`、`SubagentStop`、`Stop` 和 `Interrupt` 还包含 `permission_mode`，用于描述当前权限模式，如 `default`、`acceptEdits`、`plan`、`dontAsk` 或 `bypassPermissions`。

`transcript_path` 指向聊天记录以方便使用，但记录格式不是钩子的稳定接口，可能会随时间变化。

如果需要完整的传输格式（wire format），见[模式（Schemas）](#schemas)。

## 公共输出字段

`SessionStart`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`SubagentStop` 和 `Stop` 支持这些共享 JSON 字段。`SubagentStart` 接受相同结构用于 `systemMessage` 和钩子特定上下文，但 `continue: false` 不会停止子智能体：

```json
{
  "continue": true,
  "stopReason": "optional",
  "systemMessage": "optional",
  "suppressOutput": false
}
```

| 字段            | 效果                                          |
| ---------------- | ----------------------------------------------- |
| `continue`       | 若为 `false`，将该次钩子运行标记为已停止      |
| `stopReason`     | 记录为停止原因             |
| `systemMessage`  | 作为警告显示在 UI 或事件流中 |
| `suppressOutput` | 目前会被解析但尚未实现            |

以退出码 `0` 退出且无输出被视为成功，Codex 继续。

`PreToolUse` 和 `PermissionRequest` 支持 `systemMessage`，但这两个事件目前不支持 `continue`、`stopReason` 和 `suppressOutput`。如果 `PreToolUse` 钩子返回上述不受支持的字段之一，Codex 会将那次钩子运行标记为失败，报告错误，并继续执行工具调用。

`PostToolUse` 支持 `systemMessage`、`continue: false` 和 `stopReason`。`suppressOutput` 会被解析，但该事件目前不支持。

### 钩子输出过大

默认情况下，Codex 将每条对模型可见的钩子输出消息限制在大约 2,500 个 token。如果钩子返回更多内容，Codex 将全文保存到 `<temp_dir>/hook_outputs/<session_id>/<uuid>.txt`，并向模型提供带有已保存文件路径的首尾预览。这种行为称为**转存（spilling）**：Codex 将过大输出存储到磁盘，并用更短、对模型可见的预览替换它。如果文件无法写入，模型仍会收到截断的预览。

保持钩子和插件上下文简洁。来自多个钩子和插件的上下文会累加，可能降低模型性能。提高 `additionalContextLimit` 会增加这一风险。避免将限制设为 `0`，除非钩子强制执行严格的输出上限；否则单个钩子可能耗尽整个上下文窗口。

对于任何返回 `additionalContext` 的命令钩子，在处理程序上设置 `additionalContextLimit` 来自定义近似 token 阈值：

```json
{
  "type": "command",
  "command": "python3 ~/.codex/hooks/session_start.py",
  "additionalContextLimit": 5000
}
```

省略 `additionalContextLimit` 将使用默认的 `2500` token 阈值。使用正整数选择不同阈值，或使用 `0` 将处理程序的完整附加上下文直接传递给模型。Codex 会独立评估每个匹配的处理程序。对于不能产生附加上下文的事件，Codex 忽略 `additionalContextLimit` 并报告配置警告。

该设置仅适用于 `additionalContext`。工具反馈和续接提示保持默认限制。

由于过大输出可能写入磁盘，避免在钩子输出中返回密钥或其他敏感数据。

## 在后台运行钩子

默认情况下，Codex 会等待命令钩子完成后才继续由它触发的操作。将 `async` 设为 `true`，即可让命令钩子在后台运行，而 Codex 继续执行。

### 配置后台钩子

在 `hooks.json` 的命令处理程序中添加 `"async": true`：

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

后台钩子使用与同步命令钩子相同的输入、匹配器、信任审查、超时和[大输出处理](#large-hook-output)。与其他命令钩子一样，`timeout` 以秒为单位，默认为 `600`。`Interrupt` 钩子使用一秒默认值和三秒最大值，包括在后台运行时。

### 后台钩子的运行方式

后台钩子完成时，Codex 会在对话中的下一个安全点交付受支持的信息性输出：

- 如果回合处于活动状态，Codex 会等待当前模型请求和工具调用完成，然后使该输出可用于该回合的下一次模型请求。
- 如果没有活动回合，Codex 会等到下一个用户回合。完成后台钩子不会启动新回合。

使用与同步钩子相同的事件特定 JSON 输出。Codex 将 `additionalContext` 添加到模型上下文，并将 `systemMessage` 作为警告显示。

后台钩子无法阻止、批准、重写或以其他方式控制触发它们的操作。工具策略、权限决定、提示词拒绝或回合续接请使用同步钩子。

### 限制

- Codex 每个会话最多并发运行八个后台钩子。额外的钩子会等待正在运行的钩子完成。
- 每次匹配调用独立运行，后台钩子完成的顺序可能与启动顺序不同。
- 会话结束时，Codex 取消未完成的后台钩子，并丢弃尚未交付的输出。
- `SessionEnd` 钩子始终同步运行。

## 钩子

### SessionStart

`matcher` 对此事件应用于 `source`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段    | 类型     | 含义                                                                     |
| -------- | -------- | --------------------------------------------------------------------------- |
| `source` | `string` | 会话如何启动：`startup`、`resume`、`clear`、`compact` 或 `fork` |

分叉的线程使用 `source: "fork"`。在提供历史记录的情况下恢复线程仍使用 `source: "resume"`。

`stdout` 上的纯文本会作为额外的开发者上下文添加。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)以及此钩子特定结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Load the workspace conventions before editing."
  }
}
```

该 `additionalContext` 文本会作为额外的开发者上下文添加。

Codex 压缩根会话后，匹配 `source: "compact"` 的 `SessionStart` 钩子会在下一次模型请求之前运行。当自动压缩发生在回合中间时同样适用：Codex 会将钩子的附加上下文交付给紧接的续接，而不是等后续用户回合。如果钩子返回 `continue: false`，Codex 结束该回合而不发送另一次模型请求。

### SessionEnd

`SessionEnd` 让你可以在会话结束时运行命令，例如保存最终笔记或清理文件。它会在你归档或删除仍打开的对话时、Codex 正常关闭时，或对话已空闲且在 30 分钟内未在任何连接的客户端中打开后，为主线程运行。它不会为子智能体运行。

从对话切换走或调用 `thread/unsubscribe` 不会立即结束会话，因此不会立即运行 `SessionEnd`。钩子运行时仍可读取会话记录。

`matcher` 对此事件过滤 `reason`。目前 `reason` 始终为 `other`。你可以省略 `matcher` 或使用 `other`，以在每次 `SessionEnd` 事件上运行。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段    | 类型     | 含义                        |
| -------- | -------- | ------------------------------ |
| `reason` | `string` | 会话结束的原因：`other` |

例如，`SessionEnd` 命令接收：

```json
{
  "session_id": "thr_123",
  "transcript_path": "/workspace/.codex/rollout.jsonl",
  "cwd": "/workspace",
  "hook_event_name": "SessionEnd",
  "reason": "other"
}
```

`SessionEnd` 钩子始终同步运行，即使 `async` 为 `true`。它们是建议性的，因此其输出不会引导 Codex 或保持线程打开。如果命令超时或退出时出错，Codex 会将其报告为钩子失败。

### SubagentStart

`matcher` 对此事件应用于 `agent_type`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段             | 类型     | 含义                                        |
| ----------------- | -------- | ---------------------------------------------- |
| `turn_id`         | `string` | Codex 专用扩展。当前活动 Codex 回合 ID |
| `agent_id`        | `string` | 子智能体标识符                    |
| `agent_type`      | `string` | 子智能体类型或配置档                       |
| `permission_mode` | `string` | 当前权限模式                        |

`stdout` 上的纯文本会作为子智能体的额外开发者上下文添加。

`stdout` 上的 JSON 支持 `systemMessage` 以及以下钩子特定结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SubagentStart",
    "additionalContext": "Review the repository test conventions first."
  }
}
```

该 `additionalContext` 文本会作为子智能体的额外开发者上下文添加。`continue: false` 会为了兼容性被解析，但不会阻止子智能体启动。

### PreToolUse

`PreToolUse` 可以拦截 Bash、通过 `apply_patch` 执行的文件编辑、MCP 工具调用和其他本地函数工具。支持路径和例外见[工具覆盖范围](#tool-coverage)。

`matcher` 应用于 `tool_name` 和匹配器别名。对于通过 `apply_patch` 的文件编辑，`matcher` 值可以使用 `apply_patch`、`Edit` 或 `Write`；钩子输入仍报告 `tool_name: "apply_patch"`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段         | 类型         | 含义                                                                                                                          |
| ------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `turn_id`     | `string`     | Codex 专用扩展。当前活动 Codex 回合 ID                                                                                   |
| `tool_name`   | `string`     | 规范钩子工具名称，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 之类的 MCP 名称                                     |
| `tool_use_id` | `string`     | 此调用的工具调用 ID                                                                                                 |
| `tool_input`  | `JSON value` | 工具特定输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`。MCP 和其他本地函数工具发送它们的参数。 |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 可以使用 `systemMessage`。要拒绝受支持的工具调用，返回此钩子特定结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook."
  }
}
```

Codex 也接受这种较旧的阻止结构：

```json
{
  "decision": "block",
  "reason": "Destructive command blocked by hook."
}
```

也可以使用退出码 `2` 并将阻止原因写入 `stderr`。

要在不阻止的情况下添加对模型可见的上下文，返回 `hookSpecificOutput.additionalContext`：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "The pending command touches generated files."
  }
}
```

要在不阻止的情况下重写受支持的工具调用，返回 `permissionDecision: "allow"` 并附带 `updatedInput`：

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

对于 Bash 命令和 `apply_patch`，`updatedInput` 必须包含字符串 `command` 字段。对于 MCP 和其他本地函数工具，`updatedInput` 是替换参数对象。仅在 `permissionDecision: "allow"` 时返回 `updatedInput`；其他 `updatedInput` 形状会被报告为错误。

`permissionDecision: "ask"`、旧版 `decision: "approve"`、`continue: false`、`stopReason` 和 `suppressOutput` 会被解析但尚不支持。Codex 将钩子运行标记为失败，报告错误，并继续工具调用。

### PermissionRequest

`PermissionRequest` 在 Codex 即将请求批准时运行，例如 shell 提权或托管网络批准。它可以允许请求、拒绝请求，或拒绝做出决定并让正常的批准提示继续。它不会为不需要批准的命令运行。

`matcher` 应用于 `tool_name` 和匹配器别名。当前规范值包括 `Bash`、`apply_patch` 以及 `mcp__server__tool` 之类的 MCP 工具名称；`apply_patch` 也匹配 `Edit` 和 `Write`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段                    | 类型             | 含义                                                                                                        |
| ------------------------ | ---------------- | -------------------------------------------------------------------------------------------------------------- |
| `turn_id`                | `string`         | Codex 专用扩展。当前活动 Codex 回合 ID                                                                 |
| `tool_name`              | `string`         | 规范钩子工具名称，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 之类的 MCP 名称                   |
| `tool_input`             | `JSON value`     | 工具特定输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`，而 MCP 工具发送所有参数。 |
| `tool_input.description` | `string \| null` | 人类可读的批准原因（若有）                                                             |

`stdout` 上的纯文本会被忽略。

部分工具输入可能包含人类可读描述，但不要为每个工具都依赖 `tool_input.description` 字段。

要批准请求，返回：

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

要拒绝请求，返回：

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

如果多个匹配钩子返回决定，任何 `deny` 都胜出。否则，`allow` 会让请求继续而不显示批准提示。如果没有匹配钩子做出决定，Codex 使用正常批准流程。

不要在 `PermissionRequest` 返回 `updatedInput`、`updatedPermissions` 或 `interrupt`；这些字段保留给未来行为，目前会按失败关闭（fail closed）处理。

### PostToolUse

`PostToolUse` 在受支持的工具产生输出后运行，包括 Bash、`apply_patch`、MCP 工具调用和其他本地函数工具。对于 Bash，它也会在命令以非零状态退出后运行。它无法撤销已经运行的工具产生的副作用。支持路径和例外见[工具覆盖范围](#tool-coverage)。

`matcher` 应用于 `tool_name` 和匹配器别名。对于通过 `apply_patch` 的文件编辑，`matcher` 值可以使用 `apply_patch`、`Edit` 或 `Write`；钩子输入仍报告 `tool_name: "apply_patch"`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段           | 类型         | 含义                                                                                                                          |
| --------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `turn_id`       | `string`     | Codex 专用扩展。当前活动 Codex 回合 ID                                                                                   |
| `tool_name`     | `string`     | 规范钩子工具名称，例如 `Bash`、`apply_patch`，或 `mcp__fs__read` 之类的 MCP 名称                                     |
| `tool_use_id`   | `string`     | 此调用的工具调用 ID                                                                                                 |
| `tool_input`    | `JSON value` | 工具特定输入。`Bash` 和 `apply_patch` 使用 `tool_input.command`。MCP 和其他本地函数工具发送它们的参数。 |
| `tool_response` | `JSON value` | 工具特定输出。MCP 工具发送 MCP 调用结果。其他本地函数工具通常发送面向模型的输出。    |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 可以使用 `systemMessage` 以及此钩子特定结构：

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

该 `additionalContext` 文本会作为额外的开发者上下文添加。

对于此事件，`decision: "block"` 不会撤销已完成的 Bash 命令。相反，Codex 记录该反馈，用该反馈替换工具结果，并从钩子提供的消息继续模型。

也可以使用退出码 `2` 并将反馈原因写入 `stderr`。

要在命令已经运行后停止对原始工具结果的正常处理，返回 `continue: false`。Codex 将用你的反馈或停止文本替换工具结果，并从那里继续。

`updatedMCPToolOutput` 和 `suppressOutput` 会被解析但尚不支持。Codex 将钩子运行标记为失败，报告错误，并继续对工具结果的正常处理。

#### 来自 code mode 的工具调用

当模型使用 code mode 从 JavaScript 调用工具时，钩子决定应用于该嵌套调用。`PreToolUse` 可以在工具运行前停止它或重写其输入。阻止性的 `PostToolUse` 不能撤销工具的副作用，但可以阻止原始结果到达正在运行的脚本。

| 钩子结果                                                      | code mode 看到的内容                                                                                    |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `PreToolUse` 阻止                                              | 工具 promise 在工具运行前拒绝。                                                         |
| `PreToolUse` 返回 `updatedInput`                              | 工具使用重写后的输入运行，promise 以该结果解析。                      |
| `PostToolUse` 返回 `decision: "block"` 或以代码 `2` 退出 | 工具运行，然后 promise 以钩子原因拒绝。                                          |
| `PostToolUse` 返回 `continue: false`                          | Codex 使用钩子反馈作为对模型可见的结果，但不拒绝嵌套工具 promise。 |

### PreModelRequest 和 PostModelRequest

使用这些钩子记录模型请求，包括同一回合内的重试。`PreModelRequest` 在每次尝试前运行。`PostModelRequest` 报告结果。两者都会接收 `model` 和 `turn_id`，以及在可用时的 `agent_id` 和 `agent_type`。钩子输出仅用于诊断。它不能更改模型的上下文或阻止请求。

`PostModelRequest` 包含三个额外字段：

| 字段         | 含义                                                        |
| ------------- | -------------------------------------------------------------- |
| `status`      | `completed`、`failed` 或 `cancelled`。                         |
| `error`       | 可用时的错误消息，否则为 `null`。                |
| `token_usage` | 可用时该次尝试的 token 计数，否则为 `null`。 |

### PreCompact

`PreCompact` 在 Codex 压缩聊天前运行。`matcher` 应用于 `trigger`，其值为 `manual` 和 `auto`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段     | 类型     | 含义                                        |
| --------- | -------- | ---------------------------------------------- |
| `turn_id` | `string` | Codex 专用扩展。当前活动 Codex 回合 ID |
| `trigger` | `string` | 触发压缩的原因：`manual` 或 `auto`  |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)。如果匹配的 `PreCompact` 钩子返回 `continue: false`，Codex 在压缩前停止。

### PostCompact

`PostCompact` 在 Codex 压缩聊天后运行。`matcher` 应用于 `trigger`，其值为 `manual` 和 `auto`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段     | 类型     | 含义                                        |
| --------- | -------- | ---------------------------------------------- |
| `turn_id` | `string` | Codex 专用扩展。当前活动 Codex 回合 ID |
| `trigger` | `string` | 触发压缩的原因：`manual` 或 `auto`  |

`stdout` 上的纯文本会被忽略。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)。如果匹配的 `PostCompact` 钩子返回 `continue: false`，Codex 在压缩后停止。

### UserPromptSubmit

此事件目前不使用 `matcher`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段     | 类型     | 含义                                        |
| --------- | -------- | ---------------------------------------------- |
| `turn_id` | `string` | Codex 专用扩展。当前活动 Codex 回合 ID |
| `prompt`  | `string` | 即将发送的用户提示词            |

`stdout` 上的纯文本会作为额外的开发者上下文添加。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)以及此钩子特定结构：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Ask for a clearer reproduction before editing files."
  }
}
```

该 `additionalContext` 文本会作为额外的开发者上下文添加。

要阻止提示词，返回：

```json
{
  "decision": "block",
  "reason": "Ask for confirmation before doing that."
}
```

也可以使用退出码 `2` 并将阻止原因写入 `stderr`。

### SubagentStop

`matcher` 对此事件应用于 `agent_type`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段                    | 类型             | 含义                                         |
| ------------------------ | ---------------- | ----------------------------------------------- |
| `turn_id`                | `string`         | Codex 专用扩展。当前活动 Codex 回合 ID  |
| `agent_id`               | `string`         | 子智能体标识符                     |
| `agent_type`             | `string`         | 子智能体类型或配置档                        |
| `agent_transcript_path`  | `string \| null` | 子智能体记录文件的路径（若有）    |
| `stop_hook_active`       | `boolean`        | 此子智能体是否已经续接过     |
| `last_assistant_message` | `string \| null` | 最新的子智能体助手消息（若有） |

`SubagentStop` 在退出码为 `0` 时要求在 `stdout` 上输出 JSON。纯文本输出对此事件无效。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)。要让 Codex 继续子智能体流程，返回：

```json
{
  "decision": "block",
  "reason": "Run one more focused pass inside the subagent."
}
```

也可以使用退出码 `2` 并将续接原因写入 `stderr`。

如果任何匹配的 `SubagentStop` 钩子返回 `continue: false`，其优先级高于其他匹配的 `SubagentStop` 钩子的续接决定。

### Stop

此事件目前不使用 `matcher`。

除[公共输入字段](#common-input-fields)之外的字段：

| 字段                    | 类型             | 含义                                           |
| ------------------------ | ---------------- | ------------------------------------------------- |
| `turn_id`                | `string`         | Codex 专用扩展。当前活动 Codex 回合 ID    |
| `stop_hook_active`       | `boolean`        | 此回合是否已由 `Stop` 续接 |
| `last_assistant_message` | `string \| null` | 最新助手消息文本（若有）       |

`Stop` 在退出码 `0` 时要求在 `stdout` 上输出 JSON。纯文本输出对此事件无效。

`stdout` 上的 JSON 支持[公共输出字段](#common-output-fields)。要让 Codex 继续，返回：

```json
{
  "decision": "block",
  "reason": "Run one more pass over the failing tests."
}
```

也可以使用退出码 `2` 并将续接原因写入 `stderr`。

对于此事件，`decision: "block"` 不会拒绝该回合。相反，它告诉 Codex 继续，并自动创建一个新的续接提示词，作为新的用户提示词，使用你的 `reason` 作为该提示词文本。

如果任何匹配的 `Stop` 钩子返回 `continue: false`，其优先级高于其他匹配的 `Stop` 钩子的续接决定。

### Interrupt

`Interrupt` 在你中断主线程上活动的回合时运行。用它记录中断或清理钩子启动的工作。它不会为空闲线程或子智能体运行，且任何已配置的 `matcher` 都会被忽略。

除了[公共输入字段](#common-input-fields)，该事件还包含 `turn_id`（被中断回合的 ID）和 `permission_mode`。

命令钩子默认超时为一秒。配置的超时限制在一到三秒。钩子输出不能阻止中断或重新启动回合。以无输出退出码 `0` 退出，或返回包含可选 `systemMessage` 的 JSON 以显示警告。纯文本输出对此事件无效。

```json
{ "systemMessage": "Saved the interrupted turn to the local audit log." }
```

## 模式

链接的 `main` 分支模式可能包含当前版本中没有的钩子字段。请将本页面作为发布行为的参考。

如果你需要当前确切的传输格式，见 [Codex GitHub 仓库](https://github.com/openai/codex/tree/main/codex-rs/hooks/schema/generated)中生成的模式。

### 纯文本别名

- string | null
