---
title: "Terminal UI Hooks"
linkTitle: "TUI Hooks"
date: 2026-12-15
originalTitle: "Terminal UI hooks"
sourceUrl: "https://docs.grok.com/build/features/hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：hook 是在生命周期事件发生时调用的 shell 命令或 HTTP 端点，配置文件位于 `~/.grok/hooks/*.json` 和 `<project>/.grok/hooks/*.json`，也会读取 Claude Code 的 `.claude/settings.json` 和桌面应用的 `.cursor/hooks.json`。`matcher` 为正则匹配工具名，`type` 为 `command` 或 `http`，`/hooks` 可查看和管理；默认超时按事件区分，`PostToolUse`/`Stop`/`SubagentStop` 为 600 秒、`UserPromptSubmit` 为 30 秒、`SessionEnd` 为 1.5 秒、其余含 `PreToolUse` 为 5 秒，`SessionEnd` 超过 60 秒会被截到 60。事件包括 `SessionStart`/`SessionEnd`、`UserPromptSubmit`、`PreToolUse`/`PostToolUse`、`PermissionDenied`、`Stop`、`Notification`、子 agent 事件和压缩事件；事件 JSON 经 stdin 传入并附带 `GROK_HOOK_*` 环境变量。`PreToolUse` 通过 stdout 的 `decision: deny` 或退出码 2 拦截，其余失败默认 fail-open，可设 `failClosed: true`（仅对 `PreToolUse` 和 `UserPromptSubmit` 生效）。

**保留理由**：提供 hook 的配置格式、兼容来源、按事件的默认超时、脚本输入输出约定及 fail-open/fail-closed 判定规则。

---

Terminal UI Hooks

本页介绍 Terminal UI。关于 Agents Window，见 [Agents Window 中的 Hooks](https://docs.grok.com/build/agents-window/hooks)。

hook（钩子）是 Grok 在生命周期事件发生时调用的 shell 命令或 HTTP 端点：在危险命令运行前阻止它、记录工具使用、在编辑后运行格式化工具，或在回合结束时发送通知。

## 配置

hook 是 JSON 文件。个人 hook 位于 `~/.grok/hooks/*.json`；项目 hook 位于 `<project>/.grok/hooks/*.json`。来自 Claude Code（`.claude/settings.json`）和 Grok Build 桌面应用（`.cursor/hooks.json`）的 hook 文件也会被读取，包括桌面应用的 camelCase 事件名。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "bin/safety-check.sh", "timeout": 10 }]
      }
    ]
  }
}
```

`matcher` 是针对工具名测试的正则表达式（Claude 工具名如 `Bash`、`Read` 和 `Edit` 会被自动映射为 Grok 的工具名）；省略则匹配所有内容。`type` 是 `"command"` 或 `"http"`（带一个用于 POST 事件的 `url`）。在扩展模态框的 `/hooks` 标签中管理和查看已加载的 hook。

`timeout` 的单位是秒，其默认值取决于事件，因为这些 hook 所做的工作相差一个数量级：`PostToolUse` 或 `Stop` 上的 hook 通常是构建、测试运行或 linter，而 `UserPromptSubmit` 上的 hook 在你发送的每条提示词之前运行，一个慢的 hook 会拖住整个会话。

| 事件 | 默认超时 |
| ----- | --------------- |
| `PostToolUse`、`Stop`、`SubagentStop` | 600 秒 |
| `UserPromptSubmit` | 30 秒 |
| `SessionEnd` | 1.5 秒 |
| 其他所有事件（包括 `PreToolUse`） | 5 秒 |

只要默认值不适合你的 hook，就自行设置 `timeout`；你给的值会按原样使用。`SessionEnd` 是例外，因为会话已经在关闭：超过 60 秒的值会被截为 60。

项目 hook 在运行前需要信任：第一次打开带 hook 的仓库时，用 `/hooks-trust` 授权，或用 `--trust` 启动。该决定保存在 `~/.grok/trusted_folders.toml` 中，同时也覆盖项目的 MCP 和 LSP 服务器。

## 事件

| 事件 | 触发时机 |
| ----- | ---------- |
| `SessionStart`、`SessionEnd` | 会话开始或结束 |
| `UserPromptSubmit` | 你提交一条提示词 |
| `PreToolUse` | 工具即将运行 |
| `PostToolUse`、`PostToolUseFailure` | 工具完成或失败 |
| `PermissionDenied` | 权限系统拒绝一次工具调用 |
| `Stop`、`StopFailure` | 回合结束，或因 API 错误结束 |
| `Notification` | 智能体发送通知 |
| `SubagentStart`、`SubagentStop` | 子 agent 开始或结束 |
| `PreCompact`、`PostCompact` | 对话压缩运行 |

## 脚本契约

事件以 JSON 形式通过 stdin 传入，内容包括 `hookEventName`、`sessionId`、`cwd`、`workspaceRoot`，对于工具事件还包括 `toolName` 和 `toolInput`。每个 hook 进程的环境中还会收到 `GROK_HOOK_EVENT`、`GROK_HOOK_NAME`、`GROK_SESSION_ID` 和 `GROK_WORKSPACE_ROOT`。

`PreToolUse` hook 通过向 stdout 写入 JSON 来决定：

```json
{ "decision": "deny", "reason": "Unsafe command detected" }
```

退出码 0 表示允许，退出码 2 表示拒绝。其他所有情况——超时、崩溃、输出格式错误——都是失败放行（fail-open）：失败会记录在会话中，但工具调用继续执行。只有显式的 `deny` 才会阻止。

如果要在失败时改为阻止，请在 hook 上设置 `"failClosed": true`，这样一次超时、崩溃或返回 Grok 无法读取的输出时，该操作会被拒绝。它适用于决定后续会发生什么的两个事件：`PreToolUse` 和 `UserPromptSubmit`；在其他事件上会被忽略并记录日志。Claude 设置文件把同一件事写成 `"onFailure": "block"`。从 `.cursor/hooks.json` 文件读取的 hook 也遵循这些规则，因此如果你希望响应格式错误时拒绝，也要在那里设置 `failClosed`。

`UserPromptSubmit` hook 把关的是提示词而不是工具调用，并在模型看到它之前将其截停。退出码 2 会阻止，stdout 上的 `{ "decision": "block", "reason": "..." }` 也会阻止；该 reason 会展示给你，而不会加入模型的上下文。对于被动事件，stdout 会被忽略；成功时退出码为 0。
