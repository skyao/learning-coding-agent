---
title: "Sidecars（后台进程）"
linkTitle: "Sidecars 后台进程"
date: 2026-12-16
originalTitle: "Sidecars"
sourceUrl: "https://antigravity.google/docs/sidecars/"
altUrls: ["https://antigravity.google/docs/sidecars.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Sidecars 是随 Antigravity 一起运行的后台进程，Antigravity 管理其生命周期，在崩溃或出错时自动重启，适用于常驻后台脚本、定时循环任务和响应事件。Antigravity 在 `~/.gemini/config/sidecars/` 和 `~/.gemini/config/plugins/<pluginName>/sidecars/` 中查找 `sidecar.json`，目录名作为 sidecar ID，插件中的 ID 为 `<pluginName>/<sidecarName>`。`sidecar.json` 支持 `command` 或 `builtin`（目前仅 `schedule`，二者互斥）、`args`、`restart_policy`（`always`、`on-failure`、`never`，默认 `always`）、`description`、`env` 和 `display_name`；sidecars 默认禁用，需在 `~/.gemini/config/config.json` 中为各 sidecar 设置 `enabled`，可选 `projectId`。`schedule` 内建以五字段 cron 表达式（可加 `CRON_TZ=<IANA zone>` 前缀）运行循环命令，Automations 则是结合 `schedule`、`agentapi new-conversation` 以及可选 `arguments`、`agent_permissions` 的定时 sidecar。`agentapi` CLI 提供 `new-conversation` 和 `send-message` 两个子命令，运行时数据存入 `~/.gemini/antigravity/sidecar_data/<sidecarId>/`。

**保留理由**：给出 sidecar.json 的完整字段与互斥规则、全局与插件 sidecar 的发现路径、用户启用配置、schedule 内建与 Automations 的参数结构，以及 agentapi 子命令和运行时数据目录。

---

Sidecars（后台进程）

适用于：Antigravity App

Sidecars（后台进程）是随 Antigravity 一起运行的后台进程。Antigravity 管理 sidecar 的生命周期，自动启动它们，并在它们崩溃或出错时重新启动。
它们适用于常驻后台脚本、定时循环任务和响应事件。

## 配置

Antigravity 通过搜索两个位置中的 `sidecar.json` 配置文件来发现 sidecar：

*   **全局 sidecar**：位于 `~/.gemini/config/sidecars/`
*   **插件 sidecar**：位于 `~/.gemini/config/plugins/<pluginName>/sidecars/`

每个 sidecar 都有自己的目录，目录名用作该 sidecar 的 ID。从插件加载的 sidecar 的 ID 为 `<pluginName>/<sidecarName>`。

sidecar 的目录必须包含一个 `sidecar.json` 文件，也可以包含其他辅助文件，例如要运行的脚本。sidecar 的目录还作为 sidecar 命令的当前工作目录。

以下示例展示了目录结构：

```text
~/.gemini/config/sidecars/
├── sidecar1/
│   ├── sidecar.json
│   └── script.py
└── sidecar2/
    └── sidecar.json

~/.gemini/config/plugins/
└── my-plugin/
      └── sidecars/
            └── plugin-sidecar/
                  └── sidecar.json
```

### 配置模式（`sidecar.json`）

`sidecar.json` 文件支持以下配置字段：

*   **`command`**（字符串）：命令或可执行文件（例如 `python3` 或 `/bin/bash`）。与 `builtin` 互斥。
*   **`builtin`**（字符串）：要执行的内置命令。目前支持 `schedule`。与 `command` 互斥。
*   **`args`**（字符串数组）：可选。传递给命令或内置函数的参数。
*   **`restart_policy`**（字符串）：可选。重启行为。取值为 `always`、`on-failure` 或 `never` 之一。默认为 `always`。
*   **`description`**（字符串）：可选。关于该 sidecar 所做事情的易读描述。
*   **`env`**（对象）：可选。为 sidecar 进程设置的环境变量映射。
*   **`display_name`**（字符串）：可选。UI 中使用的显示名称。

必须设置 `command` 或 `builtin` 之一。

以下示例演示了 `sidecar.json` 配置：

```json
{
  "description": "Background worker",
  "command": "python3",
  "args": ["worker.py"],
  "restart_policy": "on-failure"
}
```

```json
{
  "description": "Hourly agent to triage review requests.",
  "builtin": "schedule",
  "args": [
    "0 * * * *",
    "agentapi",
    "new-conversation",
    "Give me a summary of incoming review requests."
  ]
}
```

### 用户配置（`config.json`）

除非你在全局配置文件 `~/.gemini/config/config.json` 中显式启用，否则 sidecar 处于禁用状态：

*   **`enabled`**（布尔值）：sidecar 是否启用。
*   **`projectId`**（字符串）：可选。`agentapi` 创建对话所在项目的 ID。

以下示例同时启用一个全局 sidecar 和一个插件 sidecar：

```json
{
  "sidecars": {
    "sidecar1": {
      "enabled": true
    },
    "my-plugin/plugin-sidecar": {
      "enabled": true,
      "projectId": "<projectId>"
    }
  }
}
```

### 运行时数据

sidecar 产生的运行时数据存储在 `~/.gemini/antigravity/sidecar_data/<sidecarId>/` 中。

该目录包含以下子目录：

*   **`data/`**：用于存放持久化数据的子目录。该路径可通过 `ANTIGRAVITY_EXECUTABLE_DATA_DIR` 环境变量获取。
*   **`logs/`**：来自 stdout 和 stderr 的自动生成带时间戳的日志。
*   **`events/`**：为 `agentapi` 调用记录的 JSON 文件。

### `schedule` 内置命令

`schedule` 是一个用于运行循环命令的内置调度器：

```json
{
  "builtin": "schedule",
  "args": [
    "* * * * *",
    "<command>",
    "<arg1>",
    "<arg2>"
  ]
}
```

第一个参数是标准的五字段 cron 表达式。其余参数是要按指定计划运行的命令及其参数。要将计划固定到某个时区，请在表达式前加上 `CRON_TZ=<IANA zone>`（例如 `CRON_TZ=America/Los_Angeles 0 9 * * 1`）。

对于 `"builtin": "schedule"`，请保持 `restart_policy` 为 `always`（默认值）。`on-failure` 和 `never` 仅适用于一次性 `command` sidecar。

### 自动化（Automations）

自动化（Automations）是按计划运行 agent 提示词的定时 sidecar，每次运行要么继续该自动化最近未归档的对话，要么启动一个新对话。[`/automation`](https://antigravity.google/docs/commands/automation) 命令会在 `~/.gemini/config/sidecars/<automation-id>/sidecar.json` 创建它们，它们列在 **Automations** 标签页中。

自动化将 `schedule` 内置命令与 `agentapi new-conversation` 结合，并添加两个可选字段：

*   **`arguments`**（对象数组）：可选。开启自动化时你提供的输入。每个条目有一个 `key`、一个 `description`，以及一个 `string_arg`（文本，带可选的 `default_value`）或一个 `workspace_arg`（工作区文件夹）。在提示词或 `workspace_uris` 中以 `${key}` 引用该值。
*   **`agent_permissions`**（对象）：可选。无人值守的 agent 可以无需询问执行的操作：
    *   **`workspace_uris`**（字符串数组）：agent 可以访问的工作区文件夹。
    *   **`access_grants`**（字符串数组）：限定范围的预批准权限，例如 `command(gh issue list)`、`read_file(/abs/path)`、`write_file(/abs/path)`、`mcp(<server>/<tool>)` 或 `read_url(github.com)`。

以下示例展示了一个自动化：在开启它时你选择的工作区中，每周一太平洋时间上午 9:00 检查打开的拉取请求：

```json
{
  "display_name": "Weekly PR check",
  "description": "Lists open pull requests with failing checks every Monday at 9:00 AM.",
  "builtin": "schedule",
  "args": [
    "CRON_TZ=America/Los_Angeles 0 9 * * 1",
    "agentapi",
    "new-conversation",
    "--",
    "In ${repo_dir}, list my open pull requests with failing checks and summarize what's failing."
  ],
  "arguments": [
    {
      "key": "repo_dir",
      "description": "Repository to check",
      "workspace_arg": {}
    }
  ],
  "agent_permissions": {
    "workspace_uris": ["${repo_dir}"],
    "access_grants": ["command(gh pr list)", "command(gh pr checks)"]
  }
}
```

### `agentapi`

sidecar 可以使用 `agentapi` CLI 以编程方式与 Antigravity 交互。该可执行文件会自动添加到 sidecar 的 path 中，并以 `agentapi` 提供以下子命令：

*   **`agentapi new-conversation <prompt>`**：创建新对话。创建对话的 sidecar 必须设置 `projectId`。
*   **`agentapi send-message <conversation_id> <prompt>`**：向现有对话发送消息。
