---
title: "钩子（Hooks）"
linkTitle: "钩子（Hooks）"
date: 2026-12-14
originalTitle: "Hooks"
sourceUrl: "https://antigravity.google/docs/hooks/"
altUrls: ["https://antigravity.google/docs/hooks.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：钩子在执行循环的特定节点运行自定义脚本或 shell 命令，配置在 `.agents/hooks.json`、`~/.gemini/config/hooks.json` 或插件的 `hooks.json` 中。支持 `SessionStart`、`PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation`、`Stop` 六类事件，处理器当前仅支持 `command` 类型，超时默认 30 秒。钩子通过 stdin 接收 camelCase JSON、向 stdout 返回 JSON，`PreToolUse` 可用 `decision` 控制放行、自动批准、拒绝、询问等，`PostToolUse` 可用 `overwriteResult` 替换输出。用户与工作区钩子执行失败时按 fail open 处理，企业管理员配置的 `PreToolUse` 保持 fail closed，安全门应自行以退出码 0 输出 `{"decision": "deny"}`。

**保留理由**：给出六类事件与 matcher 正则匹配规则、命令处理器超时与失败语义、权限决策取值，以及各事件完整的 stdin/stdout 字段契约和版本引入说明。

---

钩子（Hooks）

适用范围：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

钩子（Hooks）允许你在 Antigravity 执行循环的特定节点运行自定义脚本或 shell 命令，用以强制执行规则、运行 linter 或捕获诊断信息。

## Antigravity App

### 在 Antigravity App 中管理钩子

在 Antigravity App 中，钩子在位于自定义目录下的 `hooks.json` 文件中配置：

*   **工作区级别**：工作区根目录下的 `.agents/hooks.json`。
*   **全局级别**：`~/.gemini/config/hooks.json`。
*   **插件级别**：打包在已安装插件的 `hooks.json` 文件中（从 **Customizations** > **Installed** 管理）。

对于 Antigravity App，钩子载荷中的 `<app_data_dir>` 解析为 `~/.gemini/antigravity`。

## Antigravity CLI

### 在 Antigravity CLI 中管理钩子

钩子会在智能体动作执行前或紧接执行后对其进行拦截。它们适用于运行自动化的预检或生成后格式化程序（例如在写入文件后运行 `prettier`）。

你可以在以下任一位置定义钩子：

*   **工作区级别**：项目根目录下的 `.agents/hooks.json`。
*   **全局级别**：`~/.gemini/config/hooks.json`。`~/.gemini/antigravity-cli/settings.json` 中的钩子不会被加载。
*   **插件级别**：打包在已安装插件的 `hooks.json` 文件中。

你可以在 TUI 中以交互方式检查所有已加载且处于活动状态的钩子，只需输入：

```text
/hooks
```

对于 Antigravity CLI，钩子载荷中的 `<app_data_dir>` 解析为 `~/.gemini/antigravity-cli`。基于 ACP 的 IDE 集成（JetBrains IDE、Android Studio、Zed 以及自定义 `agy acp` 客户端）使用相同的钩子位置和执行模型；参见 [ACP 钩子（ACP hooks）](https://antigravity.google/docs/ide/extensions/acp#hooks)。

## Antigravity IDE

### 在 Antigravity IDE 中管理钩子

在独立的 Antigravity IDE 中，钩子在 `hooks.json` 文件中配置：

*   **工作区级别**：已打开项目中的 `.agents/hooks.json`。
*   **全局级别**：`~/.gemini/config/hooks.json`。

你可以从智能体侧面板的 **…** > **Customizations** > **Hooks** 菜单管理活动钩子。对于 Antigravity IDE，钩子载荷中的 `<app_data_dir>` 解析为 `~/.gemini/antigravity-ide`。

## 架构与文件格式

`hooks.json` 文件将钩子名称映射到其事件配置：

```json
{
  "my-linter-hook": {
    "PostToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/lint.sh",
            "timeout": 10
          }
        ]
      }
    ]
  },
  "safety-gate": {
    "enabled": false,
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "command": "./scripts/safety-check.sh"
          }
        ]
      }
    ]
  },
  "reminder": {
    "PreInvocation": [
      {
        "type": "command",
        "command": "./scripts/reminder.sh"
      }
    ]
  },
  "session-init": {
    "SessionStart": [
      {
        "type": "command",
        "command": "./scripts/init-env.sh"
      }
    ]
  }
}
```

### 钩子定义字段

每个钩子定义支持以下字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `enabled` | boolean | 可选。设为 `false` 可在不移除钩子的情况下禁用它。默认为 `true`。 |
| `SessionStart` | array | 在新对话会话启动时、首次模型调用之前运行一次的处理器。 |
| `PreToolUse` | array | 在工具执行之前运行的处理器。 |
| `PostToolUse` | array | 在工具完成后运行的处理器。 |
| `PreInvocation` | array | 在 Antigravity 调用模型之前运行的处理器。 |
| `PostInvocation` | array | 在每次模型调用完成后立即运行的处理器。 |
| `Stop` | array | 在执行循环终止时运行的处理器。 |

## 支持的事件

Antigravity 支持以下钩子事件：

| 事件 | 说明 | 匹配目标 |
| --- | --- | --- |
| `SessionStart` | 在新对话会话启动时、首次模型调用之前触发一次。 | 不适用（忽略 matcher） |
| `PreToolUse` | 在工具执行之前触发。 | 工具名（例如 `run_command`） |
| `PostToolUse` | 在工具完成后触发。 | 工具名 |
| `PreInvocation` | 在调用模型之前触发。 | 不适用（忽略 matcher） |
| `PostInvocation` | 在每次模型调用完成后立即触发。 | 不适用（忽略 matcher） |
| `Stop` | 在执行终止时触发。 | 不适用（忽略 matcher） |

### 匹配器（Matcher）

对于 `PreToolUse` 和 `PostToolUse`，你可以在 `matcher` 字段中使用正则表达式来指定哪些工具会触发钩子：

*   `""` 或 `"*"`：匹配所有工具。
*   `"run_command"`：精确匹配 `run_command`。
*   `"run_command|read_file"`：匹配任一工具。
*   `"call_mcp_tool|mcp_.*"`：同时匹配默认的延迟加载 MCP 工具调用（`call_mcp_tool`）和立即加载的 MCP 工具（`mcp_<server>_<tool>`）。
*   `"browser_.*"`：匹配任何以 `browser_` 开头的工具。

说明

**说明**：钩子匹配器会与当前工具名逐字比较（`read_file`、`write_file`、`edit_file`），不会改写已退役的旧名称（`view_file`、`write_to_file`、`replace_file_content`）。对于 `SessionStart`、`PreInvocation`、`PostInvocation` 和 `Stop`，结构更简单（事件键下直接是处理器列表），并且忽略 matcher。

## 支持的工具

对于 `PreToolUse` 和 `PostToolUse` 匹配器，你可以按类别匹配标准工具名。

### 文件与目录操作

以下工具读取、创建和编辑文件：

*   **`read_file`**：读取文件内容。
    *   **参数**：`Path`、`StartLine`（可选）、`EndLine`（可选）、`ByteOffset`（可选）
*   **`write_file`**：创建、覆盖或追加到文件。
    *   **参数**：`Path`、`Content`、`Overwrite`（可选）、`Append`（可选）、`ArtifactMetadata`（可选）
*   **`edit_file`**：替换现有文件中的文本。
    *   **参数**：`Path`、`Target`、`Replacement`、`ArtifactMetadata`（可选）

### 搜索与研究

以下工具搜索网络：

*   **`search_web`**：执行通用网页搜索。
    *   **参数**：`query`、`domain`（可选）

### 系统与执行

以下工具运行命令、管理任务并调用 MCP 服务器：

*   **`run_command`**：执行 shell 命令。
    *   **参数**：`CommandLine`、`WaitMsBeforeAsync`、`IsDaemon`（可选）、`BypassSandbox`（可选）、`NotificationTimeoutSeconds`（可选）、`toolSummary`
*   **`manage_task`**：与后台任务交互。
    *   **参数**：`Action`（`'list'`、`'kill'`、`'status'`、`'send_input'`）、`TaskId`（可选）、`Input`（可选）
*   **`schedule`**：设置定时器或周期性 cron 任务。
    *   **参数**：`DurationSeconds`（可选）、`CronExpression`（可选）、`MaxIterations`（可选）、`TimerCondition`（可选）、`Prompt`、`IsDaemon`（可选）、`ExactTiming`（可选）
*   **`call_mcp_tool`**：调用一个默认延迟加载的 MCP 工具（配置为 `"eager": true` 的 MCP 工具会直接调用 `mcp_<server>_<tool>`）。
    *   **参数**：`ServerName`、`ToolName`、`Arguments`
*   **`list_resources`**：列出 MCP 服务器上的可用资源。
    *   **参数**：`ServerName`
*   **`read_resource`**：读取 MCP 服务器上的资源。
    *   **参数**：`ServerName`、`Uri`

### 智能体协作

以下工具协调子智能体：

*   **`invoke_subagent`**：生成专门的子智能体。
    *   **参数**：`Subagents`（规格数组，包含 `Prompt`、`Role`、`TypeName`、`Workspace`（可选））
*   **`define_subagent`**：创建自定义子智能体。
    *   **参数**：`name`、`description`、`system_prompt`、`enable_mcp_tools`（可选）、`enable_write_tools`（可选）、`enable_subagent_tools`（可选）
*   **`send_message`**：与其他智能体通信。
    *   **参数**：`Recipient`、`Message`
*   **`manage_subagents`**：列出或终止活动的子智能体。
    *   **参数**：`Action`（`'list'`、`'kill'`、`'kill_all'`）、`ConversationIds`（可选）

### 交互与媒体

以下工具处理用户交互与媒体生成：

*   **`ask_question`**：提出多项选择题。
    *   **参数**：`questions`（问题数组，包含 `question`、`options`、`is_multi_select`）
*   **`generate_image`**：创建或编辑图像。
    *   **参数**：`Prompt`、`ImageName`、`ImagePaths`（可选）

## 钩子处理器配置

`hooks` 数组中的每一项支持以下字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `type` | string | 可选。当前仅支持 `"command"`。默认为 `"command"`。 |
| `command` | string | 必填。要执行的 shell 命令。 |
| `timeout` | integer | 可选。超时时间（秒）。默认为 `30`。 |

## 超时与失败行为

每个钩子处理器都受其 `timeout`（默认 `30` 秒）限制。Antigravity 对策略决策和执行失败的处理方式不同：

*   **策略决策（退出码 `0`）**：要在 `PreToolUse` 中阻止工具调用、在 `PreInvocation` 或 `PostInvocation` 中停止一轮对话，或在 `Stop` 中让循环继续运行，钩子必须以退出码 `0` 退出，并向 `stdout` 写入有效的 JSON 决策。
*   **执行失败（失败开放，fail open）**：对于所有事件类型（包括 `PreToolUse`）的用户和工作区 `hooks.json` 钩子，执行失败会被记录并忽略，使智能体像钩子没有产生输出一样继续运行。执行失败包括二进制文件缺失或不可执行、非零退出码、超时、无效 JSON 输出，或 `PreToolUse` 中出现无法识别的 `decision` 字符串。

注意

**安全门必须以退出码 `0` 输出 `{"decision": "deny"}`。** 由于用户和工作区 `PreToolUse` 钩子在执行错误时采用失败开放（fail open），崩溃或超时的脚本不会阻止工具调用。如果你的钩子用于强制执行安全门，请对其做包装，使内部错误或缺失依赖时仍然以退出码 `0` 退出并向 `stdout` 打印 `{"decision": "deny", "reason": "..."}`。由企业管理员配置的组织强制 `PreToolUse` 钩子仍保持失败关闭（fail closed）。

## 输入与输出契约

钩子通过 **stdin** 以 JSON 接收输入，并通过 **stdout** 以 JSON 返回输出。字段名使用 camelCase。

### 通用输入字段

所有钩子都会在 `stdin` 的输入载荷中收到以下系统元数据字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `conversationId` | string | 当前智能体对话的唯一 UUID。 |
| `workspacePaths` | array of strings | 表示已挂载工作区的绝对目录路径。 |
| `transcriptPath` | string | 持久化对话日志 `transcript.jsonl` 的绝对路径。  
**说明**：此文件位于 `<app_data_dir>/brain/<conversationId>/.system_generated/logs/transcript.jsonl`，其中 `<app_data_dir>` 为：
*   `~/.gemini/antigravity`（Antigravity App）
*   `~/.gemini/antigravity-cli`（Antigravity CLI）
*   `~/.gemini/antigravity-ide`（Antigravity IDE）

 |
| `artifactDirectoryPath` | string | 包含所有对话产物和截图的目录的绝对路径。 |
| `modelName` | string | 处理此次调用的模型名称或标识符（例如 `gemini-3.6-flash-medium`）。 |
| `lastUserInput` | string | 对话中最近一次用户提示词。 |
| `hookEventName` | string | 正在运行的钩子事件，按 `hooks.json` 中的写法（例如 `"PreToolUse"`）。 |
| `cwd` | string | 智能体执行命令的默认工作目录（不是钩子进程的工作目录）。当对话没有工作区时为空。 |
| `rootConversationId` | string | 顶层对话的 ID。在子智能体中，这是它所属顶层对话的 ID，因此你可以将一段对话及其所有子智能体视为一个单元。在顶层对话中等于 `conversationId`。由 Antigravity App `v2.38.0` 及更高版本和 Antigravity CLI `v1.5.22` 及更高版本发送。 |

* * *

### `SessionStart`

在新对话会话启动时、首次模型调用之前触发一次。

**输入字段（stdin）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| _(通用字段)_ |  | 包括 `conversationId`、`workspacePaths`、`transcriptPath`、`artifactDirectoryPath`、`modelName`、`lastUserInput`、`hookEventName`、`cwd` 和 `rootConversationId`（App `v2.38.0+`，CLI `v1.5.22+`）。 |

**输出字段（stdout）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `injectSteps` | array of objects | **可选。** 在会话开始时注入对话轨迹的步骤列表（与 `PreInvocation` 注入步骤的 schema 相同）。 |

**示例**：

*   **输入（stdin）**：

```json
{
  "hookEventName": "SessionStart",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

*   **输出（stdout）**：

```json
{
  "injectSteps": [
    {
      "systemMessage": {
        "systemMessage": "Environment initialized for workspace /workspace/project"
      }
    }
  ]
}
```

* * *

### `PreToolUse`

在工具执行之前触发。

**输入字段（stdin）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `toolCall` | object | 拟议工具调用的详细信息。 |
| `toolCall.id` | string | 工具调用 ID，与同一次调用发送给 `PostToolUse` 的 `id` 一致。 |
| `toolCall.name` | string | 正在执行的工具名称（例如 `run_command`）。 |
| `toolCall.args` | object | 传递给工具调用的参数。 |
| `stepIdx` | integer | 当前步骤在轨迹中的索引（从 0 开始）。 |
| _(通用字段)_ |  | 包括 `conversationId`、`workspacePaths`、`transcriptPath`、`artifactDirectoryPath`、`modelName`、`lastUserInput`、`hookEventName`、`cwd` 和 `rootConversationId`（App `v2.38.0+`，CLI `v1.5.22+`）。 |

**输出字段（stdout）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `decision` | string | **可选。** 省略时默认为 `"allow"`（例如 `{}`，或仅设置 `overwrite` 或 `reason` 的载荷）。控制如何对该工具调用设卡：  
\- `"allow"`：允许工具调用继续，交由其余钩子和常规权限检查处理。  
\- `"auto_approve"`：当默认策略本会提示确认时自动批准该工具调用，同时遵循用户显式配置的规则。  
\- `"deny"`：立即硬性阻止执行。  
\- `"ask"`：提示你批准，但遵循「始终允许」（Always Allow）设置。  
\- `"force_ask"`：始终提示你批准，忽略缓存的权限。  
\- `"deny_unless_prior_grant"`：除非该资源先前已在之前的授权中获批，否则拒绝执行。 |
| `reason` | string | **可选。** 向智能体或你展示的决策说明。 |
| `overwrite` | object | **可选。** 在执行前合并（浅层顶层合并）到 `toolCall.args` 的替换参数。当参数被修改时，工具结果前会附加一条列明已变更键的提示。 |
| `permissionOverrides` | array of strings | **可选。** 用于覆盖默认工具权限的资源字符串列表（例如 `["read_file(/path)", "command(args)"]`）。 |

**示例**：

*   **输入（stdin）**：

```json
{
  "toolCall": {
    "id": "toolu_01",
    "name": "run_command",
    "args": {
      "CommandLine": "npm test",
      "WaitMsBeforeAsync": 5000
    }
  },
  "stepIdx": 19,
  "hookEventName": "PreToolUse",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

*   **输出（stdout）**：

```json
{
  "decision": "ask",
  "reason": "Requires confirmation for test execution.",
  "permissionOverrides": ["command(npm test)"]
}
```

* * *

### `PostToolUse`

在工具完成后触发。

**输入字段（stdin）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `toolCall` | object | 已执行工具调用的详细信息（`id`、`name` 和 `args`）。 |
| `stepIdx` | integer | 已完成步骤的索引（从 0 开始）。 |
| `result` | string | 工具调用的文本输出；对不返回文本的工具为空。如果之前的 `PostToolUse` 钩子替换了输出，则为替换后的文本。由 Antigravity App `v2.38.0` 及更高版本和 Antigravity CLI `v1.5.22` 及更高版本发送。 |
| `error` | string | 可选。工具调用失败时的详细运行时错误消息。成功时为空。 |
| _(通用字段)_ |  | 包括 `conversationId`、`workspacePaths`、`transcriptPath`、`artifactDirectoryPath`、`modelName`、`lastUserInput`、`hookEventName`、`cwd` 和 `rootConversationId`（App `v2.38.0+`，CLI `v1.5.22+`）。 |

**输出字段（stdout）**：返回空 JSON 对象 `{}` 可保持工具输出不变。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `overwriteResult` | string | **可选。** 在智能体看到之前替换工具输出，例如用于脱敏密钥。设为 `""` 可完全移除输出。如果有多个 `PostToolUse` 钩子匹配同一次工具调用，每个钩子都会收到当前输出，且最后一个设置该字段的钩子生效。在 Antigravity App `v2.38.0` 及更高版本和 Antigravity CLI `v1.5.21` 及更高版本中受支持。 |

**示例**：

*   **输入（stdin）**：

```json
{
  "toolCall": {
    "id": "toolu_01",
    "name": "run_command",
    "args": {
      "CommandLine": "printenv API_TOKEN",
      "WaitMsBeforeAsync": 5000
    }
  },
  "stepIdx": 5,
  "result": "Command exited with code 0.\n\nCommand output:\nexample-token-123\n",
  "error": "",
  "hookEventName": "PostToolUse",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "rootConversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

*   **输出（stdout）**：用 `{}` 保持输出原样，或替换它：

```json
{
  "overwriteResult": "[API token redacted by hook]"
}
```

* * *

### `PreInvocation`

在调用模型之前触发。

**输入字段（stdin）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `invocationNum` | integer | 当前模型调用的序号（从 0 开始；首次调用为 0）。 |
| `initialNumSteps` | integer | 轨迹中当前的步骤数量。 |
| _(通用字段)_ |  | 包括 `conversationId`、`workspacePaths`、`transcriptPath`、`artifactDirectoryPath`、`modelName`、`lastUserInput`、`hookEventName`、`cwd` 和 `rootConversationId`（App `v2.38.0+`，CLI `v1.5.22+`）。 |

**输出字段（stdout）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `injectSteps` | array of objects | **可选。** 在调用模型之前注入对话轨迹的步骤列表。 |
| `terminationBehavior` | string | **可选。** 控制调用模型之前的执行流程：  
\- `"terminate"`：在调用模型之前立即停止执行（与注入的 `errorMessage` 搭配以显示阻止消息）。  
\- `""`（或省略）：继续调用模型（默认）。 |

`injectSteps` 数组中的每个对象可以包含以下字段之一：

*   **`systemMessage`**（object）：面向智能体的带外系统指令。值为一个对象，包含其自身的 `systemMessage` 字符串和可选的 `metadata`（例如 `{"systemMessage": {"systemMessage": "Remember to lint", "metadata": {"source": "policy"}}}`）。
*   **`userMessage`**（string）：来自你的消息。
*   **`ephemeralMessage`**（string）：**已弃用。** 请改用 `systemMessage`。
*   **`errorMessage`**（object）：显示错误消息但不发送给模型（例如 `{"userMessage": "Prompt blocked by policy."}`）。在非交互式 `-p` 模式下将该轮标记为出错并使用非零退出码，并且除非与 `"terminationBehavior": "terminate"` 搭配，否则本身不会停止执行。

说明

**注入的步骤会保留在对话中。** 注入的 `systemMessage` 和 `userMessage` 步骤会在后续轮次中保留在对话历史里。如果你的钩子在每次 `PreInvocation` 时都会运行，请仅在其内容发生变化时注入消息，而不要每轮重复相同文本。重复注入会不断累积，更快占满上下文窗口。

**示例**：

*   **输入（stdin）**：

```json
{
  "invocationNum": 3,
  "initialNumSteps": 10,
  "hookEventName": "PreInvocation",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium",
  "lastUserInput": "Fix the failing unit test"
}
```

*   **输出（stdout）**（向智能体注入一条提醒）：

```json
{
  "injectSteps": [
    {
      "systemMessage": {
        "systemMessage": "Remember to lint"
      }
    }
  ]
}
```

*   **输出（stdout）**（在调用模型之前阻止提示词）：

```json
{
  "injectSteps": [
    {
      "errorMessage": {
        "userMessage": "Prompt blocked by policy."
      }
    }
  ],
  "terminationBehavior": "terminate"
}
```

* * *

### `PostInvocation`

在每次模型调用完成后立即触发。

**输入字段（stdin）**：与 `PreInvocation` 相同（`invocationNum`、`initialNumSteps` 以及通用字段，其中 `"hookEventName": "PostInvocation"`）。

**输出字段（stdout）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `injectSteps` | array of objects | **可选。** 在调用完成后注入的步骤列表（与 `PreInvocation` 注入步骤的 schema 相同）。 |
| `terminationBehavior` | string | **可选。** 控制注入后的执行流程：  
\- `"force_continue"`：强制循环继续。  
\- `"terminate"`：强制循环终止。  
\- `""`（或省略）：默认行为。 |

**示例**：

*   **输入（stdin）**：与 `PreInvocation` 相同，只是 `"hookEventName": "PostInvocation"`。
*   **输出（stdout）**：

```json
{
  "injectSteps": [],
  "terminationBehavior": ""
}
```

* * *

### `Stop`

在执行循环终止时触发。

**输入字段（stdin）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `executionNum` | integer | 执行尝试的序号。 |
| `terminationReason` | string | 执行循环停止的原因：`"NO_TOOL_CALL"`、`"MAX_INVOCATIONS"`、`"MAX_FORCED_INVOCATIONS"`、`"MAX_TOKEN_BUDGET_EXCEEDED"`、`"ERROR"`、`"USER_CANCELED"`、`"TERMINAL_STEP_TYPE"`、`"TERMINAL_CUSTOM_HOOK"` 或 `"INJECTED_RESPONSE"`。 |
| `error` | string | 可选。终止由系统错误引起时的错误消息。 |
| `fullyIdle` | boolean | **必填。** 如果智能体已完全结束且所有后台命令或异步任务都已完成，则为 `true`；如果仍有活动后台任务在运行，则为 `false`。 |
| `continuationActive` | boolean | 当本轮已经是由先前 `Stop` 钩子触发的延续（`executionNum > 0`）时为 `true`。在返回 `{"decision": "continue"}` 之前检查此字段以避免无限循环。 |
| _(通用字段)_ |  | 包括 `conversationId`、`workspacePaths`、`transcriptPath`、`artifactDirectoryPath`、`modelName`、`lastUserInput`、`hookEventName`、`cwd` 和 `rootConversationId`（App `v2.38.0+`，CLI `v1.5.22+`）。 |

**输出字段（stdout）**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `decision` | string | **必填。** 设为 `"continue"` 可阻止智能体停止并重新进入执行循环。任何其他值都允许停止。 |
| `reason` | string | **可选。** 如果 `decision` 为 `"continue"`，此消息将作为系统消息注入对话。 |

**示例**：

*   **输入（stdin）**：

```json
{
  "executionNum": 0,
  "terminationReason": "NO_TOOL_CALL",
  "error": "",
  "fullyIdle": true,
  "continuationActive": false,
  "hookEventName": "Stop",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

*   **输出（stdout）**：

```json
{
  "decision": "continue",
  "reason": "Not done yet"
}
```
