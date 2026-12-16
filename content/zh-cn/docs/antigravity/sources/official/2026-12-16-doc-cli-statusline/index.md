---
title: "状态栏自定义"
linkTitle: "状态栏自定义"
date: 2026-12-16
originalTitle: "Status line customization"
sourceUrl: "https://antigravity.google/docs/cli/statusline/"
altUrls: ["https://antigravity.google/docs/cli/statusline.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：状态栏位于 Antigravity CLI 的 TUI 提示面板底部，显示当前 agent 周期、工作区环境、上下文 token 窗口用量和后台任务等信息。未配置自定义脚本时，可通过 `/config` 中的 Usage Indicators 开启内置指标，设置写入 `~/.gemini/antigravity-cli/settings.json` 的 `usageIndicators`，可选 `context`、`quota`、`reset`。自定义状态栏在 `statusLine` 配置块中指定命令，CLI 在每次状态变化时通过 `sh -c`（Windows 为 `cmd /c`）运行命令，把会话状态 JSON 从标准输入传入，并显示标准输出。CLI 最多每 300 ms 运行一次脚本、超过 5 秒的运行会被停止，连续 30 次失败后会在本会话停止运行脚本。文档还列出可用的 JSON 字段，以及 OSC 9;4 终端进度条在哪些终端自动启用和如何用 `AGY_CLI_OSC94` 覆盖。

**保留理由**：完整列出 `statusLine` 配置项、传给脚本的 JSON 字段类型与枚举值，以及脚本调用频率、超时、失败停用等运行限制和 OSC 9;4 终端支持列表。

---

状态栏自定义

适用于：Antigravity CLI

定义自定义脚本配置并格式化动态 JSON 状态载荷，以自定义你的 TUI 状态栏。

提示

要在 TUI 中开关状态栏或对其进行配置，请参阅**[状态栏命令](https://antigravity.google/docs/cli/commands/statusline)**。

## 概述

状态栏位于 TUI 提示面板底部。它提供当前 agent 周期、工作区环境、上下文 token 窗口用量和后台执行任务等一目了然的上下文信息。

## 内置用量指示器

无需编写自定义脚本，你可以使用 `/config` 中的**用量指示器（Usage Indicators）**设置在提示框周围启用实时用量指示器（存储在 `~/.gemini/antigravity-cli/settings.json` 的 `usageIndicators` 中，默认关闭）。

在 `/config` 中，选择**用量指示器（Usage Indicators）**，用空格键切换复选框以在提示框周围实时预览，按 Enter 保存（按 Esc 取消并清除预览，或取消勾选所有项 / 设置 `"usageIndicators": []` 将其关闭）：

| 选项 | `settings.json` 值 | 位置与示例 |
| --- | --- | --- |
| **上下文窗口（Context window）** | `context` | 位于底部提示分隔线右侧，以圆角百分比显示，与模型的自动压缩上限对齐（例如 `ctx 42%`）。即使配置了自定义 `statusLine` 命令也保持可见。 |
| **模型配额（Model quota）** | `quota` | 内置状态栏中活动模型之后（例如 `▇ 82%`）。 |
| **配额重置时间（Quota reset time）** | `reset` | 内置状态栏中活动模型之后（例如与配额并列显示 `▇ 82%(3h)`，或单独显示 `resets 3h`）。 |

```json
{
    "usageIndicators": ["context", "quota", "reset"]
}
```

`quota` 和 `reset` 在内置状态栏中渲染；当自定义 `statusLine` 命令替换内置状态栏时会被省略，除非设置 `"stack_with_default": true`。

![Antigravity CLI 显示已启用的用量指示器，底部提示分隔线上显示 ctx 25.4k/1M，状态栏中显示 78% 配额条和 6h 重置倒计时](images/img-01-96a9d7.png)

![Antigravity CLI 设置中的用量指示器多选菜单，显示已勾选上下文窗口、模型配额和配额重置时间](images/img-02-f0b9f0.png)

## 自定义状态栏脚本

对于高级终端布局或自定义状态栏显示，你可以将当前 agent 元数据路由到自定义脚本。

### 配置

在 `~/.gemini/antigravity-cli/settings.json` 文件中添加 `statusLine` 配置块：

```json
{
    "statusLine": {
        "type": "command",
        "command": "~/.gemini/antigravity-cli/statusline.sh"
    }
}
```

每当 agent 状态变化时，CLI 会用 `sh -c`（Windows 上为 `cmd /c`）运行你的命令，将会话状态以 JSON 通过管道传给命令的 `stdin`，并在状态栏显示命令打印到 `stdout` 的内容。支持多行输出和 ANSI 颜色代码，`command` 开头的 `~` 会展开为你的用户主目录。

`statusLine` 块接受以下属性：

*   **`command`**（string）：打印状态栏的 shell 命令。
*   **`type`**（string，默认 `"command"`）：可选。`"command"` 是唯一支持的类型。
*   **`padding`**（integer，默认 `0`）：状态栏上方的空行数。
*   **`enabled`**（boolean，默认 `true`）：设为 `false` 可停止运行 `command` 并改为显示内置状态栏。命令仍保留在 `settings.json` 中。
*   **`stack_with_default`**（boolean，默认 `false`）：为 `true` 时，在内置状态栏下方显示你的状态栏，而不是替换它。

将 `statusLine` 设为对象，而不是 `true` 或 `false`。CLI 会把布尔值当做一个没有 `command` 的对象读取，因此不会运行任何脚本。

提示

CLI 最多每 300 ms 运行一次脚本，并停止任何超过 5 秒的运行。连续 30 次运行失败后，它会在本会话剩余时间内停止运行脚本，并显示 `⚠ Statusline disabled after 30 consecutive failures.`。运行 `/statusline enable` 重试，或运行 `/statusline delete` 移除该命令。

### 可用 JSON 字段

通过管道传给脚本的 JSON 载荷包含以下顶层字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `cwd` | string | CLI 启动时所在的目录。 |
| `session_id` | string | 与 `conversation_id` 相同的值，为兼容性保留。 |
| `conversation_id` | string | 当前活动会话的 ID（第一个会话开始前为空）。 |
| `conversation_title` | string | 当前活动会话的标题（会话有标题前省略）。 |
| `transcript_path` | string | 会话记录写入的路径（文件可能尚未存在）。 |
| `model` | object | 包含 `id`、`display_name` 和 `effort`（`low` 到 `max`，仅适用于有多个 effort 等级的模型）。选择模型前为 `null`。 |
| `workspace` | object | 包含 `current_dir` 和 `project_dir` 路径。 |
| `version` | string | CLI 版本字符串。 |
| `context_window` | object | 包含 token 用量详情：`total_input_tokens`、`total_output_tokens`、`context_window_size`（未知时为 `0`）、`used_percentage`、`remaining_percentage` 和 `current_usage`（首次模型响应前为 `null`）。 |
| `exceeds_200k_tokens` | bool | 会话上下文是否已超过 200,000 tokens（首次模型响应前为 `null`）。 |
| `agent` | object | 包含当前活动 agent 的 `name`（默认 agent 省略）。 |
| `product` | string | 应用名称（`antigravity`）。 |
| `quota` | object | 将配额桶 ID 映射到其状态：`remaining_fraction` 或 `remaining_amount`、`reset_time`、`reset_in_seconds` 和 `disabled`（可选）。 |
| `agent_state` | string | 当前状态：`idle`、`working`、`tool_use`、`reviewing`、`authenticating`、`initializing` 或 `error`。 |
| `vcs` | object | 版本控制 `type`：`git`、`jj` 或 `hg`（不在仓库中时省略）。 |
| `cycle_mode` | string | 通过 Shift + Tab 选择的模式：`accept-edits`、`auto` 或 `plan`（默认模式下省略）。 |
| `sandbox` | object | 包含 `enabled`，终端沙箱开启时为 `true`。 |
| `subagents` | array | 正在运行和已完成的子 agent，各自包含 `name`、`role` 和 `status`（`running` 或 `completed`）。 |
| `artifact_count` | int | 会话中生成的 artifact 数量（为 0 时省略）。 |
| `plan_tier` | string | 已认证用户的订阅层级（可选）。 |
| `email` | string | 已登录账号的电子邮件地址。 |
| `pending_input_count` | int | 排队的用户消息数量（为 0 时省略）。 |
| `tool_confirmation_pending` | bool | 显示工具确认对话框时为 true（否则省略）。 |
| `task_count` | int | 正在运行的后台任务数量（为 0 时省略）。 |
| `terminal_width` | int | 交互式终端的实时宽度。 |
| `vim` | object | Vim 编辑状态：`mode` 为 `NORMAL`、`INSERT`、`VISUAL` 或 `VISUAL LINE`。仅在启用 [Vim 编辑器模式](https://antigravity.google/docs/cli/vim-editor-mode) 时存在。 |
| `cost` | object | 以美元计的估算支出：`total_usd`（含子 agent）、`subagent_usd` 和 `estimated`。这些是基于标价的估算值，不是实际账单金额（在报告费用前省略）。 |

### JSON 载荷示例

以下是通过管道传给状态栏脚本的一个经过脱敏的典型 JSON 载荷：

```json
{
    "cwd": "/home/user/my-project",
    "session_id": "12345678-abcd-ef01-2345-6789abcdef01",
    "conversation_id": "12345678-abcd-ef01-2345-6789abcdef01",
    "transcript_path": "/home/user/.gemini/antigravity/brain/12345678-abcd-ef01-2345-6789abcdef01/.system_generated/logs/transcript.jsonl",
    "conversation_title": "Explain the factorial function",
    "model": {
        "id": "Gemini 4 Argon (Medium)",
        "display_name": "Gemini 4 Argon (Medium)",
        "effort": "medium"
    },
    "workspace": {
        "current_dir": "/home/user/my-project",
        "project_dir": "/home/user/my-project"
    },
    "version": "1.4.5",
    "context_window": {
        "total_input_tokens": 88244,
        "total_output_tokens": 61074,
        "context_window_size": 1048576,
        "used_percentage": 14.24,
        "remaining_percentage": 85.76,
        "current_usage": {
            "input_tokens": 63382,
            "output_tokens": 346,
            "cache_creation_input_tokens": 0,
            "cache_read_input_tokens": 20857
        }
    },
    "exceeds_200k_tokens": false,
    "product": "antigravity",
    "quota": {
        "gemini-weekly": {
            "remaining_fraction": 0.9378,
            "reset_time": "2026-07-06T07:50:32Z",
            "reset_in_seconds": 560580
        }
    },
    "agent_state": "idle",
    "vcs": {
        "type": "git"
    },
    "cycle_mode": "plan",
    "sandbox": {
        "enabled": false
    },
    "artifact_count": 2,
    "plan_tier": "Pro",
    "email": "developer@example.com",
    "task_count": 1,
    "terminal_width": 111,
    "cost": {
        "total_usd": 0.4213,
        "subagent_usd": 0,
        "estimated": false
    }
}
```

### 示例脚本

你可以从官方 [GitHub 上的 statusline.sh 示例](https://github.com/google-antigravity/antigravity-cli/blob/main/examples/statusline/statusline.sh)下载完整、可自适应布局的脚本。该脚本显示 agent 状态、模型、上下文窗口用量条，以及 artifact、子 agent 和后台任务的数量。

将脚本保存到 `~/.gemini/antigravity-cli/statusline.sh` 并使其可执行：

```bash
chmod +x ~/.gemini/antigravity-cli/statusline.sh
```

配置好脚本后，你的状态栏会替换提示框下方的内置状态栏：

![提示框下方的自定义状态栏，显示 READY、Gemini 4 Argon (Medium)、1.0% 的上下文用量条、artifact、子 agent 和任务计数，以及沙箱状态](images/img-03-e3601c.png)

## 终端进度条（OSC 9;4）

Antigravity CLI 在支持的终端中发出 OSC 9;4 进度条转义序列，以便终端标签页或操作系统任务栏显示会话何时需要你的注意：

| 会话状态 | 进度条状态 | 出现时机 |
| --- | --- | --- |
| **需要输入（Needs input）** | 稳定警告（黄色） | 等待工具审批、澄清问题、登录、工作区信任或计划审查时。 |
| **错误** | 稳定错误（红色） | 未查看的轮次失败（下次按键时清除）、设置文件错误或登录失败（保持到解决为止）。 |
| **语音捕获** | 不确定（Indeterminate） | 语音听写或实时通话（`/voice`）进行中。 |
| **空闲或工作中** | 隐藏 | 新打开的空闲会话、进行中的轮次、已完成的轮次和已取消的轮次不显示进度条。 |

退出、挂起（Ctrl + Z）或打开外部编辑器（Ctrl + G）时，进度条会自动清除。

### 终端支持与覆盖

OSC 9;4 支持会自动启用，无需配置任何设置：

*   **本地会话**：**Ghostty**、**iTerm2 3.6.6+**、**Windows Terminal** 和 **ConEmu**。
*   **SSH 会话**：**Ghostty** 和 **iTerm2 3.6.6+**。
*   **默认跳过**：终端复用器（`tmux`、`screen`、Zellij、`shpool`）和未识别的终端。

要覆盖自动检测，设置 `AGY_CLI_OSC94` 环境变量：

```bash
# Force OSC 9;4 progress bar emission (for example, inside a multiplexer that forwards it)
export AGY_CLI_OSC94=on

# Disable OSC 9;4 progress bar emission
export AGY_CLI_OSC94=off
```

提示

默认情况下，Ghostty 和 iTerm2 会在约 15 秒后自动隐藏未变化的进度条。Windows Terminal 和 ConEmu 则一直显示进度条，直到 CLI 将其清除。

## 另请参阅

浏览以下指南以自定义其他 CLI 元素：

*   **[状态栏命令](https://antigravity.google/docs/cli/commands/statusline)**：交互式切换状态栏元素。
*   **[终端标题自定义](https://antigravity.google/docs/cli/title)**：配置动态窗口标题。
*   **[设置、渲染和键位绑定](https://antigravity.google/docs/settings?tab=cli)**：自定义键盘热键和缓冲区，并查看所有 `statusLine` 属性。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：斜杠命令、键位绑定和配置键的快速参考。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：管理安全的目录权限。
