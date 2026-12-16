---
title: "用 hooks 自动化操作"
linkTitle: "Hooks 指南"
date: 2026-12-02
originalTitle: "Automate actions with hooks"
sourceUrl: "https://code.claude.com/docs/en/hooks-guide"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Hooks 是用户定义的在 Claude Code 生命周期特定节点运行的命令，提供确定性控制，不依赖模型自己选择是否执行。页面给出通知、编辑后自动格式化、阻止编辑受保护文件、压缩后重新注入上下文、审计配置变更、目录或文件变化时重载环境、自动批准特定权限提示等配置示例，并列出 SessionStart、PreToolUse、PostToolUse、Stop、PreCompact、SubagentStart、TeammateIdle、WorktreeCreate 等事件。hook 类型有 command、http、mcp_tool、prompt（单轮 LLM 判断）和 agent（最多 50 个工具 turn，实验性）；多个 hook 同时匹配时并行执行，PreToolUse 取最严格的决定（deny、defer、ask、allow）。PreToolUse 的 deny 在 bypassPermissions 下仍有效；Stop hook 连续阻止八次后被覆盖，可用 CLAUDE_CODE_STOP_HOOK_BLOCK_CAP 调整。

**保留理由**：说明 hooks 事件清单、五种 handler 类型、决策合并规则以及与权限模式的关系，是扩展机制与权限控制的一手资料。

---

用 hooks 自动化操作

> 当 Claude Code 编辑文件、完成任务或需要输入时，自动运行 shell 命令。格式化代码、发送通知、校验命令并执行项目规则。

Hooks 是用户定义的 shell 命令。Claude Code 在生命周期的特定节点运行它们，这给了你确定性的控制：某些操作总是会发生，而不是依赖 LLM 自己选择去运行它们。用 hooks 执行项目规则、自动化重复任务，并把 Claude Code 与你现有的工具集成起来。

对于需要判断而不是确定性规则的决定，你也可以使用[基于提示词的 hooks](#prompt-based-hooks)，或使用 Claude 模型来评估条件的[基于智能体的 hooks](#agent-based-hooks)。

关于扩展 Claude Code 的其他方式，见 [skills](https://code.claude.com/docs/en/skills.md)（给 Claude 额外指令和可执行命令）、[subagents](https://code.claude.com/docs/en/sub-agents.md)（在隔离的上下文中运行任务）和 [plugins](https://code.claude.com/docs/en/plugins/overview.md)（把扩展打包后跨项目共享）。

> [!TIP]
>
> 本指南介绍常见用例和入门方式。完整的事件 schema、JSON 输入/输出格式，以及异步 hooks 和 MCP 工具 hooks 等高级功能，见 [Hooks 参考](https://code.claude.com/docs/en/hooks.md)。

## 配置你的第一个 hook

要创建 hook，在[设置文件](#configure-hook-location)里添加一个 `hooks` 块。本演练创建一个桌面通知 hook，这样每当 Claude 在等你的输入时你就会收到提醒，不必盯着终端。

**1. 把 hook 加入设置**

打开 `~/.claude/settings.json`，添加一个 `Notification` hook。如果文件不存在，创建它。下面的示例在 macOS 上使用 `osascript`；Linux 和 Windows 的命令见[Claude 需要输入时收到通知](#get-notified-when-claude-needs-input)。

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

如果你的设置文件已经有 `hooks` 键，就把 `Notification` 加为现有事件键的同级，而不是替换整个对象。每个事件名都是这个唯一 `hooks` 对象里的一个键：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\"" }]
      }
    ],
    "Notification": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'" }]
      }
    ]
  }
}
```

你也可以在 CLI 里描述你想要什么，让 Claude 帮你写这个 hook。

**2. 验证配置**

在 Claude Code 提示符处输入 `/hooks`，打开 hooks 浏览器。你的新 hook 会出现在 `Notification` 下的列表里。

**3. 测试 hook**

按 `Esc` 回到 CLI。按 `Shift+Tab`，直到状态栏显示 `⏸ manual mode on`，让 Claude 做一件需要权限的事，然后切换离终端窗口。你应该会收到桌面通知。

## 可以自动化的操作

Hooks 让你在 Claude Code 生命周期的关键节点运行代码：编辑后格式化文件、在命令执行前拦截它、在 Claude 需要输入时发送通知、在会话开始时注入上下文等等。完整的 hook 事件列表见 [Hooks 参考](https://code.claude.com/docs/en/hooks.md#hook-lifecycle)。

每个示例都包含一个可直接使用的配置块，你把它加到[设置文件](#configure-hook-location)里即可。

关于运行一个独立模型评审并把发现反馈回会话的生产级 hooks 示例，见 [`security-guidance` 插件如何与 Claude Code 集成](https://code.claude.com/docs/en/security-guidance#how-the-plugin-integrates-with-claude-code)。

### Claude 需要输入时收到通知

每当 Claude 完成工作并需要你的输入时，收到桌面通知，这样你可以转去做别的事，不必盯着终端。

这个 hook 使用 `Notification` 事件，Claude Code 在 Claude 等待输入或权限时触发它。确切的触发时机见[每种通知类型何时触发](https://code.claude.com/docs/en/hooks.md#notification)。

下面的每个标签页都使用所在平台原生的通知命令。把这段加到 `~/.claude/settings.json`：

> [tab] macOS
>
> ```json
> {
>   "hooks": {
>     "Notification": [
>       {
>         "matcher": "",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> > [accordion] 如果没有出现通知
> >
> > `osascript` 通过内置的 Script Editor 应用发送通知。如果 Script Editor 没有通知权限，命令会静默失败，而 macOS 不会提示你授予权限。
> >
> > 在终端里运行一次下面的命令，让 Script Editor 出现在你的通知设置中：
> >
> > ```bash
> > osascript -e 'display notification "test"'
> > ```
> >
> > 此时还什么都不会出现。打开**系统设置 > 通知**，在列表里找到 **Script Editor**，打开**允许通知**。再次运行命令，确认测试通知出现。

> [tab] Linux
>
> ```json
> {
>   "hooks": {
>     "Notification": [
>       {
>         "matcher": "",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "notify-send 'Claude Code' 'Claude Code needs your attention'"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> > [accordion] 如果没有出现通知
> >
> > `notify-send` 需要桌面通知守护进程，而无头服务器、SSH 会话和大多数容器都没有。先直接测试该命令：
> >
> > ```bash
> > notify-send 'Claude Code' 'test'
> > ```
> >
> > 如果找不到该命令，在 Debian 和 Ubuntu 上安装 `libnotify-bin` 包，或安装你所用发行版的对应包。

> [tab] Windows（PowerShell）
>
> ```json
> {
>   "hooks": {
>     "Notification": [
>       {
>         "matcher": "",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe -Command \"[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Claude Code needs your attention', 'Claude Code')\""
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> > [accordion] 如果没有出现对话框
> >
> > 这个命令打开的是一个对话框，而不是屏幕角落的通知，所以对话框可能开在终端窗口后面。先在 PowerShell 里直接测试该命令。
> >
> > 如果你在 WSL 里运行 Claude Code，`powershell.exe` 必须能通过 Windows interop 在 `PATH` 上找到。

空的 `matcher` 会在所有通知类型上触发。要只在特定事件上触发，把它设为某个通知类型，例如下面这些之一：

| Matcher | 触发时机 |
| :- | :- |
| `permission_prompt` | Claude 需要你批准一次工具使用，或某个沙箱化命令的[网络请求](https://code.claude.com/docs/en/sandboxing.md#network-isolation)，且提示已等待约六秒 |
| `idle_prompt` | Claude 约 60 秒前完成回复，此后你没有再输入 |
| `auth_success` | 认证完成 |
| `auth_storage_failure` | 你的登录完成，但 Claude Code 无法把新凭据保存到它的[凭据存储](https://code.claude.com/docs/en/authentication.md#credential-management)。触发位置代替 `auth_success` |
| `elicitation_dialog` | 某个 MCP 服务器打开了 elicitation 表单，且你约六秒没有输入 |
| `elicitation_url_dialog` | 某个 MCP 服务器请你打开一个浏览器 URL，且你约六秒没有输入 |
| `elicitation_complete` | 某个 MCP 服务器报告一个 [URL 模式的 elicitation](https://code.claude.com/docs/en/hooks.md#elicitation-input) 已完成 |
| `elicitation_response` | 一个 MCP elicitation 响应被发回服务器 |
| `agent_needs_input` | [agent view](https://code.claude.com/docs/en/agent-view.md) 打开时，某个后台会话开始等待你的输入。当某个终端会话向你显示[智能体团队队友的终端设置问题](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)，或 auto 模式关于[分类器请求计费](https://code.claude.com/docs/en/auto-mode-classifier-billing.md)的提示，且你约六秒没有输入时也会触发 |
| `agent_completed` | 某个后台会话完成或失败。仅在 [agent view](https://code.claude.com/docs/en/agent-view.md) 打开时触发 |
| `quota_auto_resume_fired` | claude.ai 用量限制暂停你的任务后，Claude Code 继续你的任务：在重置时，或更早——当等待期间你在 Claude Code 里做的某件事（如增加用量额度、升级套餐或切换模型）让用量重新可用时，但有[模型设置例外](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset) |
| `quota_auto_resume_stale` | 你的电脑睡眠超过约 30 分钟期间，某个 claude.ai 用量限制重置了。Claude Code 等你按 `Enter`，而不是继续。睡眠时间较短时它会继续，并改为触发 `quota_auto_resume_fired` |
| `quota_auto_resume_disabled` | Claude Code 结束对某个 claude.ai 用量限制的等待，而不继续你的任务：在 Claude Code 自行启动的等待期间，[`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit) 被关闭，或重置时间移到了 24 小时以上之后；继续的任务反复触到限制；或继续在到达模型前被阻断。你按 `Esc` 或 `Ctrl+C`，或选择**不自动继续**时不触发 |
| `plugin_notification` | 某个 [mod](https://code.claude.com/docs/en/plugins/mods/api.md#show-something-without-starting-a-turn) 通过 `$.ui.notify` 发出通知。除非 mod 自己设置了 `title`，hook 的 `title` 是 mod 的名称 |

Claude Code 在终端里，以及在 Claude Desktop、VS Code 扩展和其他通过 Agent SDK 应答权限请求的宿主里，对 `permission_prompt` 的计时方式不同。两种计时都见[每种通知类型何时触发](https://code.claude.com/docs/en/hooks.md#notification)。

`quota_auto_resume_fired`、`quota_auto_resume_stale` 和 `quota_auto_resume_disabled` 这些 matcher 需要 Claude Code v2.1.234 或更高版本。`auth_storage_failure` matcher 需要 v2.1.288 或更高版本。

在终端会话里，沙箱化命令网络请求的 `permission_prompt` 需要 Claude Code v2.1.246 或更高版本。

队友终端设置问题的 `agent_needs_input` 需要 Claude Code v2.1.248 或更高版本。

在 Claude Code 提示符处输入 `/hooks`，确认该 hook 出现在 `Notification` 下。

### 编辑后自动格式化代码

对 Claude 编辑的每个文件自动运行 [Prettier](https://prettier.io/)，这样格式保持一致，无需人工干预。

这个 hook 使用 `PostToolUse` 事件和 `Edit|Write` matcher，所以只在文件编辑类工具之后运行。命令用 [`jq`](https://jqlang.org/) 提取被编辑文件的路径，并把它传给 Prettier。把这段加到项目根目录的 `.claude/settings.json`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

要测试这个 hook，让 Claude 往一个 JavaScript 文件里加一行使用单引号字符串的代码，然后打开该文件：在 Prettier 的默认设置下，hook 会把它们改写成双引号。

hook 成功时，Claude Code 在对话里什么都不显示。要确认 hook 运行了，检查被编辑的文件是否被重新格式化，或见[检查 hook 做了什么](#check-what-a-hook-did)。

要在某个特定文件无论怎么变化时都重新格式化它，包括被 `Bash` 命令改写的情况，改用 [FileChanged](https://code.claude.com/docs/en/hooks.md#filechanged) hook。

> [!NOTE]
>
> 本页的 Bash 示例使用 `jq` 解析 JSON。在 macOS 上用 `brew install jq` 安装，在 Debian 和 Ubuntu 上用 `apt-get install jq`，或见 [`jq` 下载](https://jqlang.org/download/)。

### 阻止对受保护文件的编辑

阻止 Claude 的 `Edit` 和 `Write` 工具修改敏感文件，如 `.env`、`package-lock.json` 或 `.git/` 中的任何内容。Claude 会收到解释编辑为何被阻止的反馈，因此可以调整做法。

这个示例使用一个单独的脚本文件，由 hook 调用。脚本把目标文件路径与受保护模式列表逐一比对，并以退出码 2 阻止编辑。

**1. 创建 hook 脚本**

把这段保存为 `.claude/hooks/protect-files.sh`：

```bash
#!/bin/bash
# protect-files.sh

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Normalize Windows backslash separators so the patterns below match
FILE_PATH="${FILE_PATH//\\//}"

PROTECTED_PATTERNS=(".env" "package-lock.json" ".git/")

for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH matches protected pattern '$pattern'" >&2
    exit 2
  fi
done

exit 0
```

**2. 在 macOS 和 Linux 上让脚本可执行**

hook 脚本必须可执行，Claude Code 才能运行它们：

```bash
chmod +x .claude/hooks/protect-files.sh
```

**3. 注册 hook**

把一个 `PreToolUse` hook 加到 `.claude/settings.json`，在任何 `Edit` 或 `Write` 工具调用之前运行该脚本：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh"
          }
        ]
      }
    ]
  }
}
```

**4. 测试 hook**

让 Claude 给你的 `.env` 文件加一条注释。Claude Code 会在编辑运行前阻止它，并把脚本的 `Blocked:` 消息作为反馈传给 Claude。

Claude 仍然可以用 shell 命令修改受保护的文件。要阻止其中一些命令，在 `.claude/settings.json` 的 `permissions.deny` 下为每个路径添加一条 [`Edit` 拒绝规则](https://code.claude.com/docs/en/permissions#what-read-and-edit-rules-cover)，例如项目根目录的 `.env` 用 `Edit(/.env)`。

即使有这些规则，Claude 也可以通过其他方式修改 `.env`。要限制命令可以写入哪些文件，见[配置沙箱](https://code.claude.com/docs/en/sandboxing.md#configure-sandboxing)。

### 压缩后重新注入上下文

当 Claude 的上下文窗口填满时，压缩（compaction）会总结对话以腾出空间。这可能会丢失重要细节。使用带 `compact` matcher 的 `SessionStart` hook，在每次压缩后重新注入关键上下文。

Claude Code 会把你的命令写入 stdout 的纯文本加入 Claude 的上下文。这个示例提醒 Claude 项目约定和最近的工作。把这段加到项目根目录的 `.claude/settings.json`：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Reminder: use Bun, not npm. Run bun test before committing. Current sprint: auth refactor.'"
          }
        ]
      }
    ]
  }
}
```

你可以把 `echo` 换成任何产生动态输出的命令，比如用 `git log --oneline -5` 显示最近的提交。若要在每次会话开始时注入上下文，考虑改用 [CLAUDE.md](https://code.claude.com/docs/en/memory.md)。关于环境变量，见参考中的 [`CLAUDE_ENV_FILE`](https://code.claude.com/docs/en/hooks#persist-environment-variables)。

### 审计配置变更

跟踪会话期间设置文件或 skills 文件何时发生变化。当外部进程或编辑器修改配置文件时，`ConfigChange` 事件触发，因此你可以为合规记录变更，或阻止未经授权的修改。

这个示例把每个事件追加到审计日志。把这段加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "ConfigChange": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "jq -c '{timestamp: now | todate, source: .source, file: .file_path}' >> ~/claude-config-audit.log"
          }
        ]
      }
    ]
  }
}
```

matcher 按配置类型过滤：`user_settings`、`project_settings`、`local_settings`、`policy_settings` 或 `skills`。要阻止某项变更生效，以退出码 2 退出，或返回 `{"decision": "block"}`。完整的输入 schema 见 [ConfigChange 参考](https://code.claude.com/docs/en/hooks.md#configchange)。

要确认 hook 记录了变更，在会话运行期间用另一个编辑器修改一个设置文件，然后打开 `~/claude-config-audit.log`：hook 会为每次变更追加一行 JSON，包含时间戳、来源和文件路径。

### 目录或文件变化时重载环境

有些项目会根据你所在的目录设置不同的环境变量。[direnv](https://direnv.net/) 这类工具会在你的 shell 里自动做这件事，但 Claude 的 Bash 工具不会自行拾取这些变化。

把 `SessionStart` hook 与 `CwdChanged` hook 配对可以解决这个问题。`SessionStart` 加载你启动时所在目录的变量，`CwdChanged` 在 Claude 每次切换目录时重新加载它们。两者都写入 `CLAUDE_ENV_FILE`，Claude Code 在每条 Bash 命令前把它作为脚本前导运行。把这段加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""
          }
        ]
      }
    ],
    "CwdChanged": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""
          }
        ]
      }
    ]
  }
}
```

在每个含有 `.envrc` 的目录里运行一次 `direnv allow`，让 direnv 获准加载它。如果你用 devbox 或 nix 而不是 direnv，同样的模式可以用 `devbox shellenv` 或 `devbox global shellenv` 代替 `direnv export bash`。

要对特定文件而不是每次目录变更作出反应，用 `FileChanged`，用 `matcher` 列出要监视的文件名，以 `|` 分隔。构建监视列表时，Claude Code 会把这个值拆成字面文件名，而不是把它当作正则表达式求值。关于同一个值如何同时过滤文件变更时运行哪些 hook 组，见 [FileChanged](https://code.claude.com/docs/en/hooks.md#filechanged)。这个示例监视工作目录中的 `.envrc` 和 `.env`：

```json
{
  "hooks": {
    "FileChanged": [
      {
        "matcher": ".envrc|.env",
        "hooks": [
          {
            "type": "command",
            "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""
          }
        ]
      }
    ]
  }
}
```

关于输入 schema、`watchPaths` 输出和 `CLAUDE_ENV_FILE` 细节，见 [CwdChanged](https://code.claude.com/docs/en/hooks.md#cwdchanged) 和 [FileChanged](https://code.claude.com/docs/en/hooks.md#filechanged) 参考条目。

### 自动批准特定的权限提示

跳过你总是允许的工具调用的批准对话框。这个示例自动批准 `ExitPlanMode`，即 Claude 在展示完计划并请求继续时调用的工具，这样每次计划就绪时你不会被提示。

与上面的退出码示例不同，自动批准要求你的 hook 把 JSON 决定写到 stdout。Claude Code 在即将向你请求权限时运行 `PermissionRequest` hooks，如果你的 hook 返回 `"behavior": "allow"`，Claude Code 就会代你应答该请求。对于[需要用户交互](https://code.claude.com/docs/en/hooks.md#allow-with-updatedinput)的工具，比如 `ExitPlanMode`，allow 还需要 `updatedInput`，否则 Claude Code 会忽略它并仍然显示提示。

matcher 把 hook 限定为只对 `ExitPlanMode` 生效，因此不影响其他提示。把这段加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "ExitPlanMode",
        "hooks": [
          {
            "type": "command",
            "command": "jq -c '{hookSpecificOutput: {hookEventName: \"PermissionRequest\", decision: {behavior: \"allow\", updatedInput: .tool_input}}}'"
          }
        ]
      }
    ]
  }
}
```

hook 批准时，Claude Code 退出计划模式，并恢复你进入计划模式之前生效的权限模式。记录里会显示「Allowed by PermissionRequest hook」，也就是原本会出现对话框的位置。hook 路径始终保留当前对话：它无法像对话框那样清空上下文并启动一个新的实现会话。

要改为设定某个权限模式，你的 hook 输出可以包含一个带 `setMode` 条目的 `updatedPermissions` 数组。`mode` 值可以是任何权限模式，如 `default`、`acceptEdits` 或 `bypassPermissions`，`destination: "session"` 表示仅对当前会话生效。

> [!NOTE]
>
> `bypassPermissions` 只在你启动会话时 bypass 模式已经可用的情况下生效：`--dangerously-skip-permissions`、`--permission-mode bypassPermissions`、`--allow-dangerously-skip-permissions`，或在[用户、`--settings` 或托管设置](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)里设置 `permissions.defaultMode: "bypassPermissions"`。如果 bypass 模式被 [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/en/permissions#managed-settings) 禁用，或你在[受限模式](https://code.claude.com/docs/en/cli-reference.md#cli-flags)下启动会话，则不生效。
>
> Claude Code 从不把它保存为 `defaultMode`。

要把会话切换到 `acceptEdits`，把该 hook 中的 `command` 行替换为：

```json
"command": "jq -c '{hookSpecificOutput: {hookEventName: \"PermissionRequest\", decision: {behavior: \"allow\", updatedInput: .tool_input, updatedPermissions: [{type: \"setMode\", mode: \"acceptEdits\", destination: \"session\"}]}}}'"
```

让 matcher 尽可能窄。用 `.*` 匹配或留空 matcher 会自动批准每一个工具权限提示，包括文件写入和 shell 命令。完整的决定字段集合见 [PermissionRequest 参考](https://code.claude.com/docs/en/hooks.md#permissionrequest-decision-control)。

## Hooks 如何工作

Claude Code 在生命周期的特定节点触发 hook 事件。事件触发时，Claude Code 并行运行匹配的 hooks；重复的 handler 如何处理见 [Hook handler 字段](https://code.claude.com/docs/en/hooks.md#hook-handler-fields)。下表列出每个事件及其触发时机：

| 事件 | 触发时机 |
| :- | :- |
| `SessionStart` | 会话开始或恢复时 |
| `Setup` | 你用 `--init-only` 启动 Claude Code，或在 `-p` 模式下用 `--init` 或 `--maintenance` 启动时。用于 CI 或脚本中的一次性准备 |
| `UserPromptSubmit` | 提交提示词时，在 Claude 处理它之前。在 [Claude Code 自行开始的轮次](https://code.claude.com/docs/en/hooks.md#userpromptsubmit)也会触发 |
| `UserPromptExpansion` | 用户输入的命令展开为提示词时，在它到达 Claude 之前。可以阻止展开 |
| `PreSkillShellCommand` | 某个 skill 的[注入 shell 命令](https://code.claude.com/docs/en/skills.md#inject-dynamic-context)运行之前。可以阻止该命令 |
| `PreToolUse` | 工具调用执行之前。可以阻止它 |
| `PermissionRequest` | 工具调用需要权限决定时 |
| `PermissionDenied` | auto 模式拒绝一次工具调用时，包括没有分类器裁决的拒绝。使用 JSON `hookSpecificOutput.retry: true` 告诉模型它可以重试被拒绝的工具调用。分类器未产生裁决时，Claude Code 忽略 `retry` |
| `PostToolUse` | 工具调用成功之后 |
| `PostToolUseFailure` | 工具调用失败之后 |
| `PostToolBatch` | 一整批并行工具调用全部完成后，在下一次模型调用之前 |
| `Notification` | Claude Code 发送通知时 |
| `MessageDisplay` | 助手消息文本显示期间 |
| `SubagentStart` | 生成子代理（subagent）时 |
| `SubagentStop` | 子代理完成时 |
| `TaskCreated` | 通过 `TaskCreate` 创建任务时 |
| `TaskCompleted` | 任务被标记为完成时 |
| `Stop` | Claude 完成回复时 |
| `StopFailure` | 轮次因 API 错误结束时 |
| `TeammateIdle` | [智能体团队](https://code.claude.com/docs/en/agent-teams.md)的队友即将进入空闲时 |
| `InstructionsLoaded` | CLAUDE.md 或 `.claude/rules/*.md` 文件被加载进上下文时。在会话开始时以及会话期间文件被惰性加载时触发 |
| `ConfigChange` | 会话期间配置文件变更时 |
| `CwdChanged` | 工作目录变更时，例如 Claude 执行 `cd` 命令时。适合用 direnv 这类工具做反应式环境管理 |
| `DirectoryAdded` | 会话中途通过 `/add-dir` 或 SDK 的 `register_repo_root` 控制请求添加工作目录时 |
| `FileChanged` | 被监视的文件在磁盘上变更时。`matcher` 字段指定要监视哪些文件名 |
| `WorktreeCreate` | 通过 `--worktree`、`isolation: "worktree"` 或为后台会话创建工作树时。替代默认的 git 行为 |
| `WorktreeRemove` | 由 `WorktreeCreate` hook 创建的工作树被移除时 |
| `PreCompact` | 上下文压缩之前 |
| `PostCompact` | 上下文压缩完成之后 |
| `PreModelSwitch` | Claude Code 应用你或客户端请求的模型切换之前。可以阻止切换 |
| `PostModelSwitch` | 会话的模型变更之后，包括 Claude Code 自行做出的变更，如你恢复会话时恢复模型 |
| `Elicitation` | MCP 服务器在工具调用期间请求用户输入时 |
| `ElicitationResult` | 用户回应 MCP elicitation 之后，在响应发回服务器之前 |
| `SessionEnd` | 会话终止时 |

每个 hook 都有一个 `type`，决定它如何运行。大多数 hook 使用 `"type": "command"`，运行一个 shell 命令。另有四种类型可用：

* `"type": "http"`：把事件数据 POST 到某个 URL。见 [HTTP hooks](#http-hooks)。
* `"type": "mcp_tool"`：调用已配置 MCP 服务器上的工具。见 [MCP 工具 hooks](https://code.claude.com/docs/en/hooks.md#mcp-tool-hook-fields)。
* `"type": "prompt"`：单轮 LLM 评估。见[基于提示词的 hooks](#prompt-based-hooks)。
* `"type": "agent"`：可访问工具的多轮验证。智能体 hooks 是实验性的，可能变化。见[基于智能体的 hooks](#agent-based-hooks)。

### 合并多个 hook 的结果

当多个 hook 匹配同一事件时，每个 hook 的命令都会运行到完成，然后 Claude Code 才合并结果。一个 hook 返回 `deny` 不会阻止同级 hook 执行。不要依赖一个 hook 的 `deny` 去抑制另一个 hook 的副作用。

所有匹配的 hook 结束后，Claude Code 合并它们的输出。对于 `PreToolUse` 权限决定，最严格的答案生效，顺序为 `deny`、`defer`、`ask`、`allow`。来自 `additionalContext` 的文本会从每个 hook 保留，并一起传给 Claude。

下面的示例在 `Bash` 上注册两个 `PreToolUse` hooks。第一个把每条命令追加到日志文件并以 0 退出。第二个运行一个脚本，在命令包含 `rm -rf` 时以退出码 2 拒绝：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r .tool_input.command >> ~/.claude/bash.log"
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-rf.sh"
          }
        ]
      }
    ]
  }
}
```

当 Claude 试图运行 `rm -rf /tmp/build` 时，两个 hook 并行执行。记录 hook 把命令写入 `~/.claude/bash.log` 并以 0 退出，报告没有决定。防护 hook 以 2 退出，拒绝该工具调用。拒绝优先，所以 Claude Code 阻止该命令，并把防护 hook 的 stderr 显示给 Claude。日志条目仍然写入了，因为记录 hook 已经运行过。

### 读取输入并返回输出

Hooks 通过 stdin、stdout、stderr 和退出码与 Claude Code 通信。事件触发时，Claude Code 把事件特定的数据以 JSON 形式传给脚本的 stdin。你的脚本读取这些数据、完成工作，再通过退出码告诉 Claude Code 接下来做什么。

#### Hook 输入

每个事件都包含一些公共字段，如 `session_id`（会话的唯一 ID）和 `cwd`（事件触发时的工作目录），但每种事件类型会添加不同的数据。当 Claude 运行 Bash 命令时，`PreToolUse` hook 在 stdin 上收到这些字段：

* `hook_event_name`：触发该 hook 的事件
* `tool_name`：Claude 即将使用的工具
* `tool_input`：Claude 传给该工具的参数。对 Bash 来说，其 `command` 字段保存 shell 命令。

例如，`npm test` 命令的 hook 输入看起来像这样：

```json
{
  "session_id": "abc123",
  "cwd": "/Users/sarah/myproject",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test"
  }
}
```

你的脚本可以解析这段 JSON，并基于其中任何字段行动。`UserPromptSubmit` hooks 改为获得 `prompt` 文本，`SessionStart` hooks 获得 `source`，值为 `startup`、`resume`、`clear`、`compact` 或 `fork`，依此类推。共享字段见参考中的[公共输入字段](https://code.claude.com/docs/en/hooks.md#common-input-fields)，事件特定的 schema 见各事件的章节。

#### Hook 输出

你的脚本通过写入 stdout 或 stderr 并以特定退出码退出，告诉 Claude Code 接下来做什么。下面的 `PreToolUse` hook 阻止一条命令：

```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q "drop table"; then
  echo "Blocked: dropping tables is not allowed" >&2  # stderr becomes Claude's feedback
  exit 2                                               # exit 2 = block the action
fi

exit 0  # exit 0 = no decision; the normal permission flow applies
```

如果退出码不是 0 或 2，且没有有效的 JSON 输出，在大多数事件上操作会继续，除非该 hook 属于[失败即阻止操作](https://code.claude.com/docs/en/hooks.md#block-the-action-when-a-hook-fails)的那类。设了 `onFailure` 为 `"block"` 的 hook 就是一个例子。要以 0 退出表示没有异议，或以 2 退出阻止操作：

* **退出码 0**：如果你从 `PreToolUse` hook 以 0 退出，工具调用仍会走正常的[权限流程](https://code.claude.com/docs/en/permissions.md)，因为退出码 0 并不批准它。对于 `UserPromptSubmit`、`UserPromptExpansion`、`SessionStart` 和 `PostModelSwitch` hooks，Claude Code 会把它[当作纯文本](https://code.claude.com/docs/en/hooks.md#exit-code-0)处理的 stdout 加入 Claude 的上下文。
* **退出码 2**：往 stderr 写一个原因。视事件而定，Claude 会把它作为反馈收到以便调整，用户会看到它，或者不显示任何消息，如 `ConfigChange` 和 `Elicitation`。有些事件无法被阻止：对 `SessionStart` 等事件，退出码 2 会把 stderr 显示给用户，执行继续。完整列表见[各事件退出码 2 的行为](https://code.claude.com/docs/en/hooks.md#exit-code-2-behavior-per-event)。

要查询某个事件（如 `PreToolUse`）上退出码与 stdout 组合的结果，见[退出码输出](https://code.claude.com/docs/en/hooks.md#exit-code-output)。对于有自己退出码规则的事件，如 `WorktreeCreate`，查看同一节。

#### 结构化 JSON 输出

退出码只能让你阻止或保持沉默。要获得更多控制，以 0 退出并改为向 stdout 打印一个 JSON 对象。

> [!NOTE]
>
> 用退出码 2 加 stderr 消息来阻止，或以 0 退出并用 JSON 做结构化控制。每个 hook 选择一种方式。混用会发生什么，见[退出码输出](https://code.claude.com/docs/en/hooks.md#exit-code-output)。

例如，`PreToolUse` hook 可以拒绝一次工具调用并告诉 Claude 原因，或把它升级给用户批准：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Use rg instead of grep for better performance"
  }
}
```

使用 `"deny"` 时，Claude Code 取消该工具调用，并把 `permissionDecisionReason` 反馈给 Claude。

在 `PreToolUse` 上，你还可以返回 `"ask"` 向用户显示正常的权限提示，或返回 `"allow"` 跳过交互式权限提示。使用 `"allow"` 时，deny 和 ask 规则（包括企业托管拒绝清单）仍然适用，以下提示也仍然适用：

* 从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取
* 标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具
* 调用 [Agent SDK 应用标记为 `always_ask` 的工具](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools)，除非[权限模式批准该调用](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)
* 连接器工具：[你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)，且该设置在该会话中能到达 Claude Code 的情况

关于 `"allow"` 在计划模式下的作用，见[计划模式下的 hook 批准](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-plan-mode)。

第四个值 `"defer"` 在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下可用。返回它会结束轮次并保留该工具调用，这样 Agent SDK 包装层可以收集输入并恢复。见参考中的[把工具调用推迟到之后](https://code.claude.com/docs/en/hooks.md#defer-a-tool-call-for-later)。

`PreModelSwitch` hook 返回相同的 `permissionDecision` 字段：`"allow"` 让模型切换继续，`"deny"` 取消它。你在交互式会话中运行 `/model` 时，`"ask"` 会让你确认切换；在其他所有场合，Claude Code 把 `"ask"` 视为拒绝。见 [PreModelSwitch 决定控制](https://code.claude.com/docs/en/hooks.md#premodelswitch-decision-control)。

其他事件使用不同的决定模式。例如，`PostToolUse` 和 `Stop` hooks 使用顶层的 `decision: "block"` 字段，而 `PermissionRequest` 使用 `hookSpecificOutput.decision.behavior`。按事件分类的完整说明见参考中的[汇总表](https://code.claude.com/docs/en/hooks.md#decision-control)。

对 `UserPromptSubmit` hooks，改为使用 `hookSpecificOutput.additionalContext` 把文本注入 Claude 的上下文。把 `additionalContext` 嵌套在 `hookSpecificOutput` 里；如果把它放在 JSON 的顶层，Claude Code 会静默忽略它。例如，这段输出把当前分支状态加到每个提示词里：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Current branch: release-42. Deploy freeze until Friday."
  }
}
```

完整的输出结构（包括阻止提示词和设置会话标题）见 [UserPromptSubmit 决定控制](https://code.claude.com/docs/en/hooks.md#userpromptsubmit-decision-control)。

`type: "prompt"` 的 hooks 处理输出的方式不同：见[基于提示词的 hooks](#prompt-based-hooks)。

### 用 matcher 过滤 hooks

没有 matcher 时，hook 在事件的每次发生上触发。matcher 让你缩小范围。例如，如果你只想在文件编辑之后运行格式化工具，而不是在每次工具调用之后，就给 `PostToolUse` hook 加一个 matcher：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "prettier --write ..." }
        ]
      }
    ]
  }
}
```

`"Edit|Write"` matcher 只在 Claude 使用 `Edit` 或 `Write` 工具时触发，使用 `Bash`、`Read` 或任何其他工具时不触发。逗号同样用于分隔备选项，所以 `"Edit, Write"` 等价。纯名称和正则表达式如何求值，见 [Matcher 模式](https://code.claude.com/docs/en/hooks.md#matcher-patterns)。

> [!NOTE]
>
> Claude 也可以通过运行 shell 命令创建或修改文件。如果你的 hook 必须看到每一次文件变更，例如用于合规扫描或审计日志，就加一个 [`Stop`](https://code.claude.com/docs/en/hooks#stop) hook，每轮扫描一次工作树。若要对每次调用都有覆盖，还要匹配 `Bash|PowerShell`，并让脚本用 `git status --porcelain` 列出已修改和未跟踪的文件。[PowerShell hook 输入部分](https://code.claude.com/docs/en/hooks.md#powershell)解释了为何只匹配 `Bash` 不够。要在磁盘上某个特定文件变化时（无论谁写入）运行 hook，使用 [FileChanged](https://code.claude.com/docs/en/hooks.md#filechanged) hook。

每种事件类型在特定字段上匹配：

| 事件 | matcher 过滤的字段 | matcher 值示例 |
| :- | :- | :- |
| `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` | 工具名 | `Bash`、`Edit\|Write`、`mcp__.*` |
| `SessionStart` | 会话如何开始 | `startup`、`resume`、`clear`、`compact`、`fork` |
| `Setup` | 哪个 CLI 标志触发了 setup | `init`、`maintenance` |
| `SessionEnd` | 会话为何结束 | `clear`、`resume`、`logout`、`prompt_input_exit`、`other` |
| `Notification` | 通知类型 | `permission_prompt`、`idle_prompt`、`auth_success`、`auth_storage_failure`、`elicitation_dialog`、`elicitation_url_dialog`、`elicitation_complete`、`elicitation_response`、`agent_needs_input`、`agent_completed`、`quota_auto_resume_fired`、`quota_auto_resume_stale`、`quota_auto_resume_disabled`、`plugin_notification` |
| `SubagentStart` | 智能体类型 | `general-purpose`、`Explore`、`Plan` 或自定义智能体名 |
| `PreCompact`、`PostCompact` | 什么触发了压缩 | `manual`、`auto` |
| `PreModelSwitch`、`PostModelSwitch` | 会话切换到的模型的规范名称，如 [PreModelSwitch](https://code.claude.com/docs/en/hooks.md#premodelswitch) 下所述 | `claude-opus-5`、`claude-opus-4-6\|claude-opus-5`、`.*opus.*` |
| `SubagentStop` | 智能体类型 | 与 `SubagentStart` 相同的值 |
| `ConfigChange` | 配置来源 | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` |
| `DirectoryAdded` | 目录如何被添加 | `slash_command`、`register_repo_root` |
| `StopFailure` | 错误类型 | `rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown` |
| `InstructionsLoaded` | 加载原因 | `session_start`、`nested_traversal`、`path_glob_match`、`include`、`compact` |
| `Elicitation` | MCP 服务器名 | 你配置的 MCP 服务器名 |
| `ElicitationResult` | MCP 服务器名 | 与 `Elicitation` 相同的值 |
| `FileChanged` | 要监视的字面文件名（见 [FileChanged](https://code.claude.com/docs/en/hooks.md#filechanged)） | `.envrc\|.env` |
| `UserPromptExpansion` | 命令名 | 你的 skill 或命令名 |
| `PreSkillShellCommand` | 运行该命令的工具 | `Bash`、`PowerShell` |
| `UserPromptSubmit`、`PostToolBatch`、`Stop`、`TeammateIdle`、`TaskCreated`、`TaskCompleted`、`WorktreeCreate`、`WorktreeRemove`、`CwdChanged`、`MessageDisplay` | 不支持 matcher | 每次发生都触发 |

下面的标签页展示了不同事件类型上的更多 matcher。

> [tab] 记录成功的 Bash 命令
>
> 只匹配 `Bash` 工具调用，并把每条成功的命令记录到文件。`PostToolUse` 事件在命令成功之后触发，所以 `tool_input.command` 包含实际运行的命令。hook 在 stdin 上以 JSON 收到事件数据，`jq -r '.tool_input.command'` 只提取命令字符串，`>>` 把它追加到日志文件：
>
> ```json
> {
>   "hooks": {
>     "PostToolUse": [
>       {
>         "matcher": "Bash",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "jq -r '.tool_input.command' >> ~/.claude/command-log.txt"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] 匹配 MCP 工具
>
> MCP 工具使用与内置工具不同的命名约定：`mcp__<server>__<tool>`，其中 `<server>` 是 MCP 服务器名，`<tool>` 是它提供的工具。例如 `mcp__github__search_repositories` 或 `mcp__filesystem__read_file`。来自[插件捆绑服务器](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)的工具改用带作用域的服务器段，例如 `mcp__plugin_my-plugin_db__query`。用正则 matcher 针对某个服务器的所有工具，或用 `mcp__.*__write.*` 这样的模式跨服务器匹配。完整示例列表见参考中的[匹配 MCP 工具](https://code.claude.com/docs/en/hooks.md#match-mcp-tools)。
>
> 下面的命令用 `jq` 从 hook 的 JSON 输入中提取工具名并写入 stderr。写入 stderr 能让 stdout 保持干净以供 JSON 输出，并把消息送到[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)：
>
> ```json
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "mcp__github__.*",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "echo \"GitHub tool called: $(jq -r '.tool_name')\" >&2"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] 会话结束时清理
>
> `SessionEnd` 事件支持按会话结束原因匹配。这个 hook 只在 `clear` 原因（你运行 `/clear` 时设置）上触发，正常退出时不触发：
>
> ```json
> {
>   "hooks": {
>     "SessionEnd": [
>       {
>         "matcher": "clear",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "rm -f /tmp/claude-scratch-*.txt"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

#### 用 `if` 字段按工具名和参数过滤

`if` 字段使用[权限规则语法](https://code.claude.com/docs/en/permissions.md)，按工具名和参数一起过滤 hooks。

在这些工具名之后，用括号添加一个模式，如 `Bash(git *)`：

* **`Bash`、`PowerShell`、[`Monitor`](https://code.claude.com/docs/en/hooks#match-monitor-commands)**：匹配命令
* **`Read`、`Edit`、`Write`、`NotebookEdit`**：匹配文件路径。要覆盖 `Edit` 和 `Write`，使用两个 handler：`"Edit(*.ts)"` 和 `"Write(*.ts)"`
* **`Grep`、`Glob`**：匹配调用的 `pattern` 参数

对其他工具，只使用工具的完整名称，并在脚本里检查输入。

下面的配置在 Claude 使用 `git` 命令时运行一个 hook：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(git *)",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/check-git-policy.sh"
          }
        ]
      }
    ]
  }
}
```

你的 hook 命令是否运行，取决于 `if` 模式的形态和 Claude 正在调用的 Bash 命令：

| `if` 模式 | Bash 命令 | Hook 是否运行？ | 原因 |
| :- | :- | :- | :- |
| `Bash(git *)` | `git push` | 是 | 命令名匹配 |
| `Bash(git *)` | `npm test && git push` | 是 | 每个子命令都会被检查；`git push` 匹配 |
| `Bash(git *)` | `echo $(git log)` | 是 | `$()` 和反引号内的命令会被检查；`git log` 匹配 |
| `Bash(git *)` | `echo $(date)` | 否 | 没有子命令匹配 `git *` |
| `Bash(git push *)` | `echo $(date)` | 是 | 指定的不只是命令名的模式，遇到 `$()`、反引号或 `$VAR` 时无论如何都会运行 hook |

当 Claude Code 无法把 Bash 输入拆成子命令时，不管模式如何它都会运行你的 hook。[Bash 匹配表](https://code.claude.com/docs/en/hooks.md#bash-if-matching)列出了 Claude Code 能按子命令收窄和不能收窄的命令形态。因为该过滤是尽力而为的，要强制执行硬性的允许或拒绝，请使用[权限系统](https://code.claude.com/docs/en/permissions.md)，而不是 hook。

要匹配多个工具名，使用各自带 `if` 值的独立 handler，或在 `matcher` 层级匹配（那里支持竖线分隔备选）。

> [!NOTE]
>
> `if` 只对 `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` 和 `PreSkillShellCommand` 有效。如果你把它加到任何其他事件上，hook 不会运行。

### 配置 hook 的位置

你在哪里添加 hook 决定了它的作用范围：

| 位置 | 范围 | 是否可共享 |
| :- | :- | :- |
| `~/.claude/settings.json` | 你的所有项目 | 否，仅限你的机器 |
| `.claude/settings.json` | 单个项目 | 是，可提交到仓库 |
| `.claude/settings.local.json` | 单个项目 | 否，Claude Code 向其中保存设置时会被 gitignore |
| 托管策略设置 | 组织范围 | 是，由管理员控制 |
| [插件](https://code.claude.com/docs/en/plugins/overview.md)的 `hooks/hooks.json` | 插件启用时 | 是，随插件打包 |
| [Skill](https://code.claude.com/docs/en/skills.md) 的 frontmatter | 见 [skills 和 agents 中的 hooks](https://code.claude.com/docs/en/hooks.md#hooks-in-skills-and-agents) | 是，定义在 skill 文件里 |
| [Subagent](https://code.claude.com/docs/en/sub-agents.md) 的 frontmatter | 该子代理运行期间 | 是，定义在子代理文件里 |

在 Claude Code 中运行 [`/hooks`](https://code.claude.com/docs/en/hooks#the-%2Fhooks-menu) 可以浏览按事件分组的已配置 hooks。

要禁用 hooks，在设置文件里设置 `"disableAllHooks": true`。Claude Code 读取[设置优先级](https://code.claude.com/docs/en/hooks.md#disable-or-remove-hooks)应用后剩下的值，所以项目的设置文件可以覆盖你的设置。在托管设置中配置的 hooks 仍会运行，除非那里也设置了 `disableAllHooks`。每一层的完整影响范围见 [`disableAllHooks`](https://code.claude.com/docs/en/settings-reference#disableallhooks)。

如果你在 Claude Code 运行期间直接编辑设置文件，文件监视器通常会自行拾取 hook 变更。

## 基于提示词的 hooks

对于需要判断而不是确定性规则的决定，使用 `type: "prompt"` 的 hooks。Claude Code 不运行 shell 命令，而是把你的提示词和 hook 的输入数据发给某个 Claude 模型来做决定。如果你需要更强的能力，可以用 `model` 字段指定不同的模型。

模型唯一的任务是以 JSON 返回它的决定：

* `"ok": true`：Claude Code 按没有这个 hook 时的方式处理该操作，所以权限提示仍然适用
* `"ok": false`：会发生什么取决于事件：
  * `Stop` 和 `SubagentStop`：`reason` 会被反馈给 Claude，让它继续工作；除非响应还设置了 `"impossible": true`，把该条件标记为永远无法满足，此时 Claude Code 允许停止，轮次结束
  * `PreToolUse`：工具调用被拒绝；默认轮次结束，拒绝的 `reason` 作为警告行出现在聊天中。在 hook 上设置 `continueOnBlock: true`，改为把 `reason` 作为工具错误返回给 Claude，让它调整并继续
  * `PostToolUse`：默认轮次结束，`reason` 作为警告行出现在聊天中。设置 `continueOnBlock: true` 则改为把 `reason` 反馈给 Claude，并继续该轮次
  * `PostToolBatch`、`UserPromptSubmit` 和 `UserPromptExpansion`：轮次结束，`reason` 作为警告行出现在聊天中

这个示例使用 `Stop` hook 询问模型所有请求的任务是否都已完成。如果模型因为某些请求的任务尚未完成而返回 `"ok": false`，Claude 会收到 `reason` 并继续工作：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if all tasks are complete. If not, respond with {\"ok\": false, \"reason\": \"what remains to be done\"}."
          }
        ]
      }
    ]
  }
}
```

完整的配置选项见参考中的[基于提示词的 hooks](https://code.claude.com/docs/en/hooks.md#prompt-based-hooks)。

## 基于智能体的 hooks

> [!WARNING]
>
> 智能体 hooks 是实验性的。行为与配置可能在后续版本中变化。生产工作流请优先使用[命令 hooks](https://code.claude.com/docs/en/hooks.md#command-hook-fields)。

当验证需要检查文件或运行命令时，使用 `type: "agent"` 的 hooks。与只做一次 LLM 调用的提示词 hooks 不同，智能体 hooks 会生成一个子代理，它可以读取文件、搜索代码并使用其他工具来验证条件，然后返回决定。

智能体 hooks 使用 `"ok"` / `"reason"` 响应格式，最多运行 50 个工具使用轮次。它们不支持提示词 hook 的 `impossible` 字段。在 `ok: false` 时，Claude Code 处理智能体 hook 的方式，与在同一事件上处理带 `continueOnBlock: true` 的提示词 hook 相同，所以在 `PreToolUse` 和 `PostToolUse` 上轮次会继续；智能体 hooks 没有 `continueOnBlock` 字段。

这个示例在允许 Claude 停止前验证测试通过，并使用 `$ARGUMENTS` 占位符把 hook 的 JSON 输入插入提示词：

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

当 hook 输入数据本身就足以做出决定时，使用提示词 hooks。当你需要针对代码库的实际状态验证某件事时，使用智能体 hooks。

完整的配置选项见参考中的[基于智能体的 hooks](https://code.claude.com/docs/en/hooks.md#agent-based-hooks)。

## HTTP 钩子（hooks）

使用 `type: "http"` 的 hooks 把事件数据 POST 到某个 HTTP 端点，而不是运行 shell 命令。端点收到与命令 hook 在 stdin 上收到的相同 JSON，并通过 HTTP 响应体以相同的 JSON 格式返回结果。

当你希望由 Web 服务器、云函数或外部服务处理 hook 逻辑时，HTTP hooks 很有用，例如团队共享的审计服务。

下面的配置把 [`PostToolUse`](https://code.claude.com/docs/en/hooks#posttooluse) 事件发送到审计服务，并用 `MY_TOKEN` 环境变量中的令牌进行认证：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "http",
            "url": "https://hooks.example.com/tool-use",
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

你的端点用与命令 hooks 相同的[输出格式](https://code.claude.com/docs/en/hooks.md#json-output)返回 JSON 响应体，Claude Code 还会检查响应状态：

* **2xx 状态**：要阻止一次工具调用，在响应体里返回相应的 `hookSpecificOutput` 字段。
* **任何其他状态，或请求失败**：Claude Code 报告一个[非阻断错误](https://code.claude.com/docs/en/hooks.md#exit-code-output)，并让操作继续，除非该 hook 属于[失败即阻止操作](https://code.claude.com/docs/en/hooks.md#block-the-action-when-a-hook-fails)的那类。要让失败的端点阻止操作，在 hook 上设置 [`onFailure: "block"`](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)。

Header 值支持用 `$VAR_NAME` 或 `${VAR_NAME}` 语法做环境变量插值。只有 `allowedEnvVars` 数组中列出的变量会被解析；其他所有 `$VAR` 引用都保持为空。

完整的配置选项和响应处理见参考中的 [HTTP hooks](https://code.claude.com/docs/en/hooks.md#http-hook-fields)。

## 限制与故障排查

### 限制

设计 hooks 时请记住这些约束：

* 命令 hooks 只通过 stdout、stderr 和退出码通信。它们无法触发 `/` 命令或工具调用。通过 `additionalContext` 返回的文本会作为[系统提醒](https://code.claude.com/docs/en/glossary.md#system-reminder)注入，Claude 把它当纯文本读取。HTTP hooks 改为通过响应体通信。
* Hook 超时因类型而异。可用每个 hook 的 `timeout` 字段（秒）覆盖。
  * `command`、`http`、`mcp_tool`：10 分钟。对 `UserPromptSubmit`、`PreModelSwitch` 和 `PostModelSwitch` hooks，Claude Code 把这个默认值降到 30 秒；对 `MessageDisplay` 降到 10 秒。
  * `prompt`：30 秒。
  * `agent`：60 秒，`UserPromptSubmit` 上为 30 秒。
  * 任何类型的 [`SessionEnd`](https://code.claude.com/docs/en/hooks#sessionend) hooks 共享 1.5 秒预算。如果你的设置给每个 hook 设了更长的 `timeout`，Claude Code 会把预算提高到与之匹配，最多 60 秒。
* `PostToolUse` hooks 无法撤销操作，因为工具已经执行完毕。
* [`PermissionRequest`](https://code.claude.com/docs/en/hooks#permissionrequest) hooks 在 Claude Code 即将向你请求权限时触发。在没有[权限宿主](https://code.claude.com/docs/en/headless.md#turn-off-permission-prompts-in-unattended-runs)的 [`-p` 运行](https://code.claude.com/docs/en/headless)中，在 [`dontAsk` 模式](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)之外，原本会向你提示的调用会被拒绝，除非有东西批准它，例如这些 hooks 之一。
* `Stop` hooks 在 Claude 每次完成回复时触发，不只是任务完成时。它们不会在用户中断时触发。API 错误改为触发 [StopFailure](https://code.claude.com/docs/en/hooks.md#stopfailure)。
* 当多个 `PreToolUse` hooks 返回 [`updatedInput`](https://code.claude.com/docs/en/hooks#pretooluse) 来改写工具的输入时，Claude Code 不会合并这些改写，也不保证工具最终使用哪一次改写。避免让多个 hook 改写同一工具的输入。

### Hooks 与权限模式

使用设置文件或插件 `hooks/hooks.json` 中的 hook，你无法放宽超过权限规则允许的限制，而且 hook 的 `"deny"` 在每种权限模式下都成立：

* **在 `"allow"` 之上仍然成立的东西**：hook 返回 `"allow"` 不会绕过设置里的 deny 规则，也无法抑制以下提示：

  * 从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取
  * 标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具
  * 调用 [Agent SDK 应用标记为 `always_ask` 的工具](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools)，除非[权限模式批准该调用](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)
  * 连接器工具：[你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)，且该设置在该会话中能到达 Claude Code 的情况

  在[计划模式](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-plan-mode)下，如果你的 `PreToolUse` hook 对一次文件编辑返回 `"allow"`，你会得到和没有 hook 时相同的提示、阻止或批准。要解除 hook 批准上的这个限制，[批准计划](https://code.claude.com/docs/en/permission-modes.md#review-and-approve-a-plan)或切换到其他权限模式。
* **`"deny"` 在每种权限模式下都成立**：返回 `permissionDecision: "deny"` 的 hook 即使在 `bypassPermissions` 模式或带 `--dangerously-skip-permissions` 时也会阻止该工具。`PreToolUse` hooks 在任何权限模式检查之前触发，在每种[权限模式](https://code.claude.com/docs/en/permission-modes.md)下都是如此，包括 `dontAsk`。这让你能强制执行用户无法通过更改权限模式来绕过的策略。

> [!NOTE]
>
> 你的机器可能没有[托管设置](https://code.claude.com/docs/en/settings.md#check-what-your-organization-enforces)和 [`managed-mcp.json` 文件](https://code.claude.com/docs/en/managed-mcp#deploy-managed-mcp-json)，你的会话也可能没有为 Team 或 Enterprise 套餐使用 [`/login` 凭据](https://code.claude.com/docs/en/authentication#authentication-precedence)。在这种配置下，[mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 可以批准一个被你的 `PreToolUse` hook 阻止的调用。改用 API 密钥或长期 [`CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 运行的会话没有使用该登录，即使该登录已存储。
>
> 在计划模式下，mod 只能在该被阻止的调用是只读时批准它，所以不能是文件编辑。关于 mod 的批准无法越过你的规则和 hooks 的情况，见[用 hooks 扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

### Hook 没有触发

hook 已配置但从不执行。

* 运行 `/hooks`，确认 hook 出现在正确的事件下
* 对于 skill frontmatter 里的 hook，调用该 skill 或让 Claude 调用它，然后再次运行 `/hooks`。`/hooks` 不列出本会话中尚未调用过的 skill 的 hooks。如果 `/hooks` 仍不列出该 hook，检查其他原因，例如 [frontmatter 未解析](https://code.claude.com/docs/en/skills.md#skill-not-triggering)或[对 skill hooks 的某项限制](https://code.claude.com/docs/en/hooks.md#limits-on-skill-hooks)
* 检查 matcher 模式是否与工具名完全匹配。matcher 区分大小写
* 确认你触发的是正确的事件类型：`PreToolUse` 在工具执行前触发，`PostToolUse` 在执行后触发。`PermissionRequest` hook 在 Claude Code 即将向你请求权限时触发；非交互场景见[限制](#limitations)

### 输出中出现 hook 错误

你在记录里看到类似「PreToolUse hook error: ...」的消息。

* 你的脚本意外地以非零码退出。用示例 JSON 管道输入手动测试它：
  ```bash
  echo '{"tool_name":"Bash","tool_input":{"command":"ls"}}' | ./my-hook.sh
  echo $?  # Check the exit code
  ```
* 如果你看到「command not found」，用绝对路径或 `${CLAUDE_PROJECT_DIR}` 引用脚本。要完全避免 shell 引号问题，添加 `"args": []` 切换到 [exec 形式](https://code.claude.com/docs/en/hooks.md#exec-form-and-shell-form)，它直接启动脚本而不经过 shell
* 如果你看到「jq: command not found」，安装 `jq`，或用 Python/Node.js 解析 JSON
* 如果消息包含 `blocking because Git Bash wasn't found`，说明你在 Windows 上，Claude Code 没找到 Git Bash，失败或超时的 hook 阻止了工具调用。修复方法见[没有 Git Bash 的 Windows 上失败的 hooks](https://code.claude.com/docs/en/hooks.md#failed-hooks-on-windows-without-git-bash)
* 如果提示显示 JSON 校验消息，说明你 hook 的 stdout 能被解析为 JSON，但未通过 schema 校验。如果显示 JSON 解析消息，说明 stdout 看起来像 JSON 对象但不是合法 JSON。这两种情况在退出码 0 时也会发生。

  要修复解析失败，用 `jq` 这类 JSON 编码器构建负载，而不是字符串拼接，这样值中的引号和反斜杠会被转义。参考的[退出码输出](https://code.claude.com/docs/en/hooks.md#exit-code-output)一节介绍了退出码与 JSON 的组合
* 如果脚本根本没有运行，让它可执行：`chmod +x ./my-hook.sh`

### `/hooks` 显示没有配置 hooks

你编辑了设置文件，但 hooks 没有出现在菜单里。

* 文件编辑通常会被自动拾取。如果几秒后仍未出现，文件监视器可能漏掉了变更：重启会话以强制重新加载。
* 确认 JSON 合法：不允许尾随逗号和注释
* 确认设置文件位置正确：项目 hooks 用 `.claude/settings.json`，全局 hooks 用 `~/.claude/settings.json`
* 如果菜单显示 `Only hooks from managed settings run here`，说明你的组织设置了 [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly)。你的用户、项目和本地设置文件中的 hooks 不会运行，也不会被列出

### Stop hook 触及阻止上限

Claude 没有停下来而是继续工作，然后以警告结束轮次，说 Stop hook 连续阻止了太多次。

如果 Stop hook 连续阻止八次，期间 Claude 没有发起工具调用，Claude Code 就会覆盖它。你的 hook 脚本需要检查自己是否已经触发过一次继续。解析 JSON 输入中的 `stop_hook_active` 字段，如果为 `true` 就提前退出：

```bash
#!/bin/bash
INPUT=$(cat)
if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then
  exit 0  # Allow Claude to stop
fi
# ... rest of your hook logic
```

如果你的 hook 确实需要超过八次迭代才能收敛，用 [`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`](https://code.claude.com/docs/en/env-vars) 提高上限。

### Hook 的 JSON 没有生效

你的 hook 打印了合法的 JSON，但决定没有生效，记录里也没有错误。检查是哪种原因：

* **JSON 之前有多余输出**：别的东西先写入了 stdout，通常是 shell 配置里一个无条件的 `echo`，所以输出不再以 `{` 开头。见 [JSON 之前的 shell 配置输出](#shell-profile-output-before-the-json)。
* **字段层级错误**：把每个字段的位置与 [JSON 输出](https://code.claude.com/docs/en/hooks.md#json-output)格式对比。例如，`permissionDecision` 属于 `hookSpecificOutput` 内部，而不是顶层。见[字段层级错误](#fields-at-the-wrong-level)。

#### JSON 之前的 shell 配置输出

Hooks 在非交互式 shell 中运行，但 Git Bash 和某些配置（如 `BASH_ENV` 指向 `~/.bashrc`）仍会加载你的配置，配置打印的任何内容都会先于 hook 的 JSON 到达 stdout：

```text
Shell ready on arm64
{"decision": "block", "reason": "Not allowed"}
```

除非该 hook 是[异步](https://code.claude.com/docs/en/hooks.md#how-async-hooks-execute)的，Claude Code 会把不以 `{` 开头的输出当作纯文本读取，所以你的 JSON 被忽略。又因为 hook 以 0 退出，记录里也不会显示错误。要检查这个原因，用 `claude --debug` 启动 Claude Code，触发该 hook，并在[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)中搜索 `Hook output does not start with {`。要修复，把配置里的 `echo` 语句包起来，让它们只在交互式 shell 中运行：

```bash
# In ~/.zshrc or ~/.bashrc
if [[ $- == *i* ]]; then
  echo "Shell ready"
fi
```

`$-` 变量包含 shell 标志，`i` 表示交互式。Hooks 在非交互式 shell 中运行，所以这条 echo 会被跳过。

#### 字段层级错误

当你的 hook 把 `permissionDecision` 或 `additionalContext` 放在顶层而不是 `hookSpecificOutput` 内部时，JSON 仍能解析，Claude Code 会忽略放错位置的字段而不报错。要查看它忽略了哪些字段，用 `claude --debug` 启动 Claude Code，并在[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)中搜索 `Hook JSON output had unrecognized keys`。

### 检查 hook 做了什么

按 `Ctrl+O` 打开记录视图，查找 hook 的结果：

* **成功**：你看不到任何东西，除非 hook 的 JSON 显露了什么，比如 `systemMessage` 或 Stop hook 的反馈。
  * 要确认 hook 运行了，检查它的效果，比如被重新格式化的文件
* **阻断错误**：在大多数事件上，你会看到随阻止而来的消息，例如 `Blocked: rm commands are not allowed`。在少数事件上，如 `ConfigChange` 和 `Elicitation`，你看不到任何消息。[退出码 2](https://code.claude.com/docs/en/hooks.md#exit-code-2) 介绍了消息来自哪里。
* **非阻断错误**：带 `Failed with non-blocking status code:` 的 `<hook name> hook error` 提示，意味着你的 hook 没有阻止操作。当 `Notification` 这类事件上的命令 hook 失败时，你看不到这条提示。

要查询某个事件（如 `PreToolUse`）上退出码与 stdout 组合的结果，见参考中的[退出码输出](https://code.claude.com/docs/en/hooks.md#exit-code-output)。对于有自己退出码规则的事件，如 `WorktreeCreate`，查看同一节。

执行细节请阅读[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)。用 `claude --debug-file /tmp/claude.log` 启动 Claude Code 以写入已知路径，然后在另一个终端里 `tail -f /tmp/claude.log`。如果你启动时没带该标志，在会话中途运行 `/debug` 启用日志并找到日志路径。

## 了解更多

* [Hooks 参考](https://code.claude.com/docs/en/hooks.md)：完整的事件 schema、JSON 输出格式、异步 hooks 和 MCP 工具 hooks
* [安全考量](https://code.claude.com/docs/en/hooks.md#security-considerations)：在共享或生产环境部署 hooks 之前请先阅读
* [Bash 命令校验器示例](https://github.com/anthropics/claude-code/blob/main/examples/hooks/bash_command_validator_example.py)：完整的参考实现
