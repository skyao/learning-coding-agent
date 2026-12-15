---
title: "第三方 hooks（Claude Code）"
linkTitle: "第三方 hooks"
date: 2026-12-15
originalTitle: "Third party hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/third-party-hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 可加载并执行 Claude Code hooks，前提是 Grok Build Settings → Agents → Third-Party Imports 中的 Include Third-Party Plugins, Skills, and Other Configs 开启（默认开启）。Claude hooks 从 `.claude/settings.local.json`、`.claude/settings.json`、`~/.claude/settings.json` 加载，并与 Enterprise hooks、Team hooks、项目 `.cursor/hooks.json`、用户 `~/.cursor/hooks.json` 按优先级合并；所有匹配的 hook 都会执行，响应冲突时高优先级来源生效。兼容嵌套 `hookSpecificOutput` 与旧版平铺响应、命令型和 prompt 型 hook、正则 matcher、超时及退出码 0（使用 JSON 输出）、2（阻止动作）、其他（fail-open）。事件自动映射为 `PreToolUse`→`preToolUse`、`UserPromptSubmit`→`beforeSubmitPrompt` 等；`Notification`、`PermissionRequest` 和工具 `Glob` 不支持，`subagentStart`、`loop_limit` 及团队/企业 dashboard 分发仅原生格式支持。

**保留理由**：给出 Claude Code hooks 的配置路径与合并优先级、事件和工具名映射表、响应格式与退出码语义及不支持的项。

---

第三方 hooks

> [!NOTE]
> 在其他界面
>
> 本页介绍 Agents Window。Terminal UI 请参阅 [`config.toml` 的 `[compat.claude]` 小节](https://docs.grok.com/build/settings/reference#skills-plugins-and-compat)。

Grok Build 支持从第三方工具加载 hooks，从而兼容其他 AI 编程助手中已有的 hook 配置。

## Claude Code hooks

Grok Build 可以加载并执行为 Claude Code 配置的 hooks，让你在两个工具中使用相同的 hook 脚本。

### 要求

在 Grok Build Settings → Agents → Third-Party Imports 中启用 **Include Third-Party Plugins, Skills, and Other Configs** 时，Claude Code hooks 才会加载。该设置默认开启。

### 配置位置

Claude Code hooks 从以下位置加载（按优先级顺序）：

| 位置 | 路径 | 描述 |
|----------|------|-------------|
| **项目本地** | `.claude/settings.local.json` | 项目专属、被 git 忽略的覆盖配置 |
| **项目** | `.claude/settings.json` | 项目级 hooks，已提交到仓库 |
| **用户** | `~/.claude/settings.json` | 用户级 hooks，全局生效 |

### 优先级顺序

当 hooks 在多个位置配置时，按以下优先级顺序合并（从高到低）：

1. Enterprise hooks（托管部署）
2. Team hooks（通过仪表板配置）
3. 项目 hooks（`.cursor/hooks.json`）
4. 用户 hooks（`~/.cursor/hooks.json`）
5. Claude 项目本地（`.claude/settings.local.json`）
6. Claude 项目（`.claude/settings.json`）
7. Claude 用户（`~/.claude/settings.json`）

来自每个来源的所有匹配 hook 都会运行。当响应冲突时，合并期间高优先级来源优先。

Enterprise 托管 hooks 和仪表板分发需要 Enterprise 套餐。[联系销售](https://cursor.com/contact-sales?source=docs-third-party-hooks)了解更多。

### Claude Code hook 格式

Claude Code hooks 使用相似但略有不同的格式。Grok Build 会自动把 Claude hook 名称映射到对应的 Grok Build 名称。

**Claude Code settings.json 示例：**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Shell",
        "hooks": [
          {
            "type": "command",
            "command": "./hooks/validate-shell.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "./hooks/audit.sh"
          }
        ]
      }
    ]
  }
}
```

### 响应格式兼容性

Grok Build 同时支持 Claude Code 的嵌套 `hookSpecificOutput` 响应格式和较旧的扁平响应格式。为 Claude Code 编写的 hook 脚本无论使用哪种格式都能在 Grok Build 中工作。

#### `PreToolUse` 响应格式

**嵌套格式（Claude Code 风格）：**

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Blocked by policy",
    "updatedInput": { "command": "npm ci" }
  }
}
```

**扁平格式（Grok Build 原生风格）：**

```json
{
  "permission": "deny",
  "user_message": "Blocked by policy",
  "updated_input": { "command": "npm ci" }
}
```

两种格式等价。嵌套的 `permissionDecision` 映射到 `permission`，`permissionDecisionReason` 映射到 `user_message`，`updatedInput` 映射到 `updated_input`。

#### `Stop` / `SubagentStop` 响应格式

**嵌套格式（Claude Code 风格）：**

```json
{
  "hookSpecificOutput": {
    "decision": "block",
    "reason": "Tasks incomplete, continue working"
  }
}
```

**扁平格式（Claude Code 旧式风格）：**

```json
{
  "decision": "block",
  "reason": "Tasks incomplete, continue working"
}
```

**Grok Build 原生格式：**

```json
{
  "followup_message": "Tasks incomplete, continue working"
}
```

对于 `Stop` 和 `SubagentStop` hooks，`decision` 为 `"block"` 并带 `reason` 会被视为自动后续消息，等价于在 Grok Build 原生格式中提供 `followup_message`。

### Hook 步骤映射

Claude Code hook 名称会自动映射到 Grok Build hook 名称：

| Claude Code Hook | Grok Build Hook |
|------------------|-------------|
| `PreToolUse` | `preToolUse` |
| `PostToolUse` | `postToolUse` |
| `UserPromptSubmit` | `beforeSubmitPrompt` |
| `Stop` | `stop` |
| `SubagentStop` | `subagentStop` |
| `SessionStart` | `sessionStart` |
| `SessionEnd` | `sessionEnd` |
| `PreCompact` | `preCompact` |

### 退出码行为

Grok Build 和 Claude Code 的 hooks 都支持退出码 `2` 来阻止操作。这在工具之间共享 hook 时提供一致的行为：

```bash
#!/bin/bash
# Block dangerous commands
if [[ "$COMMAND" == *"rm -rf"* ]]; then
  echo '{"permission": "deny", "user_message": "Destructive command blocked"}'
  exit 2
fi
echo '{"permission": "allow"}'
exit 0
```

* **退出码 0**：hook 成功，使用其 JSON 输出
* **退出码 2**：阻止该操作（等价于 `permission: "deny"`）
* **其他退出码**：hook 失败，操作继续（fail-open，失败开放）

### 从 Claude Code 迁移

如果你有现成的 Claude Code hooks，可以：

1. **继续使用 Claude Code 配置文件**：保持 **Include Third-Party Plugins, Skills, and Other Configs** 启用，现有的 `.claude/settings.json` hooks 会自动工作
2. **迁移到 Grok Build 格式**：把 hooks 复制到 `.cursor/hooks.json` 并使用 Grok Build 格式，以获得完整功能支持

**等价的 Grok Build 格式：**

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "command": "./hooks/validate-shell.sh",
        "matcher": "Shell"
      }
    ],
    "postToolUse": [
      {
        "command": "./hooks/audit.sh"
      }
    ]
  }
}
```

## 支持的功能

在 Grok Build 中使用 Claude Code hooks 时，支持以下功能：

| Claude Code 事件 | Grok Build 映射 | 是否支持 |
|-------------------|----------------|-----------|
| `PreToolUse` | `preToolUse` | 是 |
| `PostToolUse` | `postToolUse` | 是 |
| `Stop` | `stop` | 是 |
| `SubagentStop` | `subagentStop` | 是 |
| `SessionStart` | `sessionStart` | 是 |
| `SessionEnd` | `sessionEnd` | 是 |
| `PreCompact` | `preCompact` | 是 |
| `UserPromptSubmit` | `beforeSubmitPrompt` | 是 |
| `Notification` | - | 否 |
| `PermissionRequest` | - | 否 |

**其他支持的功能：**

| 功能 | 是否支持 |
|---------|-----------|
| 基于命令的 hooks（`type: "command"`） | 是 |
| 基于提示词的 hooks（`type: "prompt"`） | 是 |
| 嵌套 `hookSpecificOutput` 响应 | 是 |
| 退出码 2 阻止 | 是 |
| 工具匹配器（正则表达式模式） | 是 |
| 超时配置 | 是 |

### 工具名称映射

Claude Code 工具名称映射到 Grok Build 工具名称：

| Claude Code 工具 | Grok Build 工具 | 是否支持 |
|------------------|-------------|-----------|
| `Bash` | `Shell` | 是 |
| `Read` | `Read` | 是 |
| `Write` | `Write` | 是 |
| `Edit` | `Write` | 是 |
| `Grep` | `Grep` | 是 |
| `Task` | `Task` | 是 |
| `WebFetch` | `WebFetch` | 是 |
| `WebSearch` | `WebSearch` | 是 |
| `Glob` | - | 否 |

### 限制

有些功能仅在使用 Grok Build 原生格式时可用：

* `subagentStart` hook（Claude Code 只有 `SubagentStop`）
* 循环上限配置（`loop_limit`）
* 通过仪表板分发 Team/Enterprise hooks

## 故障排查

**Claude Code hooks 未加载**

1. 验证 Grok Build Settings → Agents → Third-Party Imports 中的「Include Third-Party Plugins, Skills, and Other Configs」已启用
2. 检查你的 `.claude/settings.json` 文件是否为有效 JSON
3. Grok Build 会监视配置文件并自动重新加载。如果 hooks 仍未加载，请重启 Grok Build。

**Hooks 运行但没有阻止**

1. 确保你的 hook 脚本以退出码 `2` 退出以阻止操作
2. 检查 JSON 输出格式是否符合预期 schema
3. 在 Grok Build 中查看 Hooks 输出通道以获取错误详情

**Grok Build 与 Claude Code 行为不同**

由于执行环境不同，可能存在一些行为差异。请在两个工具中测试你的 hooks 以确保兼容性。
