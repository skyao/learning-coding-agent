---
title: "Hooks"
linkTitle: "Hooks"
date: 2026-12-13
originalTitle: "Agents Window hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Hooks 让用户用自定义脚本观察并控制 agent 循环：在 `.cursor/hooks.json` 或 `~/.cursor/hooks.json` 里以 `"version": 1` 配置，hook 是被启动的子进程，双方经 stdio 交换 JSON。事件覆盖会话开始与结束、工具调用前后、子 agent、shell 与 MCP 执行、文件读取与编辑、提交提示、压缩（`preCompact`）与停止等阶段，另有 Tab 补全与工作区打开事件。执行类型分 command（默认）与 prompt（用 LLM 判断）；command hook 退出码 2 表示拒绝（等同 deny），其他退出码默认放行，除非 `failClosed` 为 `true`。多来源配置全部运行并合并，`deny` 优先于 `ask`、`ask` 优先于 `allow`；Cloud Agents 只运行仓库内的 command 类 hook。

**保留理由**：给出 hook 生命周期的完整事件表、退出码与 fail-open/fail-closed 语义、多源合并与 matcher 过滤规则，是研究 harness 如何在工具调用前后插入策略与审计点的核心参考。

---

Agents Window 的 Hooks

> [!NOTE]
> 另一界面上的情况
>
> 本页介绍 Agents Window。Terminal UI 的情况见 [Terminal UI 中的 Hooks](/build/features/hooks)。

Hooks（钩子）让你用自定义脚本观察、控制并扩展 agent 循环（agent loop）。hook 定义在项目级或用户级的 `hooks.json` 文件里，也可以从 **Customize** 安装插件来获得。hook 是被启动的子进程，双方通过 stdio 以 JSON 双向通信。它们在 agent 循环的既定阶段之前或之后运行，可以观察、阻止或修改行为。

\[图：agent 循环中的一个 hook：在被要求清理旧构建产物时，agent 运行了一条会连带删掉项目之外某个文件夹的 shell 命令，一个 hook 连同原因阻止了它，agent 于是只删除了项目的构建文件夹。]

用 hooks，你可以：

* 在编辑后运行格式化工具
* 为事件添加分析统计
* 扫描 PII 或密钥
* 把关有风险的操作（例如 SQL 写入）
* 控制子 agent（Task 工具）的执行
* 在会话开始时注入上下文

> [!TIP]
>
> 在找开箱即用的集成？安全、治理与密钥管理方面的方案见[合作伙伴集成](#partner-integrations)，来自 Grok Build 生态中的合作伙伴。

> [!NOTE]
>
> Grok Build 支持从 Claude Code 这类第三方工具加载 hooks。兼容性与配置的细节见[第三方 Hooks](/build/agents-window/reference/third-party-hooks)。

## 两个界面上 hooks 的差异

在 Agents Window 和 Terminal UI 中，hooks 的配置与执行方式不同。这些是按界面划分的真实差异，而不是文档没跟上：为一个界面写的 hook 不能原样在另一个界面上运行。

| | Agents Window | Terminal UI |
|---|---|---|
| 配置 | 一个 `hooks.json`，含 `"version": 1`，位于 `.cursor/hooks.json` 或 `~/.cursor/hooks.json` | `<project>/.grok/hooks/` 和 `~/.grok/hooks/` 下的多个 `*.json` 文件 |
| 事件名称 | camelCase，例如 `beforeShellExecution` 和 `preToolUse` | PascalCase，例如 `PreToolUse` |
| 可阻止的事件 | 每个权限 hook 都能阻止 | `PreToolUse` 和 `UserPromptSubmit` |
| 响应格式错误 | 对权限 hook 会阻止该操作（fail-closed） | 除非 hook 设置 `failClosed: true`，否则放行该操作 |
| 崩溃或超时 | 除非 hook 设置 `failClosed: true`，否则放行该操作 | 除非 hook 设置 `failClosed: true`，否则放行该操作 |
| 默认超时 | 平台默认值 | 5 秒 |
| 项目 hooks | 无需单独的信任步骤即可运行 | 需要 `/hooks-trust` |

## Hook 类别

按触发来源，hooks 分为三类：

**Agent hooks（智能体 hooks，属 Agent Chat）** 在 agent 会话期间触发：

* `sessionStart` / `sessionEnd` - 会话生命周期管理
* `preToolUse` / `postToolUse` / `postToolUseFailure` - 通用工具调用 hooks（对所有工具触发）
* `subagentStart` / `subagentStop` - 子 agent（Task 工具）生命周期
* `beforeShellExecution` / `afterShellExecution` - 控制 shell 命令
* `beforeMCPExecution` / `afterMCPExecution` - 控制 MCP 工具的使用
* `beforeReadFile` / `afterFileEdit` - 控制文件访问与编辑
* `beforeSubmitPrompt` - 在提交前校验提示词
* `preCompact` - 观察上下文窗口压缩
* `stop` - 处理 agent 完成
* `afterAgentResponse` / `afterAgentThought` - 跟踪 agent 的响应

**Tab hooks（Tab 补全 hooks）** 为自主的 Tab 操作触发：

* `beforeTabFileRead` - 控制 Tab 补全的文件访问
* `afterTabFileEdit` - 后处理 Tab 编辑

**应用生命周期 hooks（App lifecycle hooks）** 在任何 agent 会话之外触发：

* `workspaceOpen` - 在 Grok Build 打开工作区时以及每次工作区文件夹变化时触发。可以返回额外的插件路径，供当前工作区加载。

这些分开的 hook 面（surface）让你能对自主的 Tab 操作、用户主导的 Agent 操作和工作区启动施加不同的策略。

## Cloud Agent 支持

云 agent 会运行你仓库里基于 command 的 hooks。如果你在项目根目录的 `.cursor/hooks.json` 中定义了 hooks，云 agent 会加载它们并在工作过程中运行。

在[多仓库环境](/build/agents-window/cloud-agent/setup#multi-repo-environments)中，每个仓库的 `.cursor/hooks.json` 从该仓库的文件夹运行，文件类 hooks 只对该仓库的文件触发。

在 Enterprise 套餐中，云 agent 还会运行通过[网页仪表板](https://grok.com/dashboard/rules/hooks)配置的团队 hooks 和企业托管的 hooks。

云 agent 有时会在只读环境中开始最初几个探索性轮次。这些轮次中 hooks 不会运行。一旦 agent 有了可写环境，它们才开始运行。

### 支持的 hooks

以下 hooks 在云 agent 中运行：

| Hook | 是否支持 |
|------|-----------|
| `beforeShellExecution` | 是 |
| `afterShellExecution` | 是 |
| `beforeReadFile` | 是 |
| `afterFileEdit` | 是 |
| `preToolUse` | 是 |
| `postToolUse` | 是 |
| `postToolUseFailure` | 是 |
| `subagentStart` | 是 |
| `subagentStop` | 是 |
| `beforeSubmitPrompt` | 是 |
| `preCompact` | 是 |
| `afterAgentResponse` | 是 |
| `afterAgentThought` | 是 |
| `stop` | 是 |

HTTP MCP 服务器运行在 Grok Build 的后端而不是 agent 的虚拟机上。对它们的工具，`preToolUse` 和 `postToolUse` 触发时 `tool_name` 为 `MCP:<tool_name>`，并有这些限制：

* `preToolUse` 可以拒绝该调用，但 Grok Build 会忽略 `updated_input`。
* `postToolUse` 收到的 `tool_output` 是 `{"redacted": true}`（已知时带 `isError`），而不是工具结果，也无法用 `updated_mcp_tool_output` 替换结果。

### 云 agent 中不可用的 hooks

由于执行环境的差异，有些 hooks 不适用于云 agent：

| Hook | 原因 |
|------|--------|
| `sessionStart` | 在云 agent 仍可能从只读环境启动期间暂缓。hooks 在那里不会加载，所以云端的 `sessionStart` 会在第一次写入之后触发，而不是在真正的会话开始时触发。 |
| `sessionEnd` | 云 agent 没有随编辑器生命周期存在的会话边界。`sessionEnd` 绑定的是 IDE 会话，而不是云 agent 对话。 |
| `beforeMCPExecution` / `afterMCPExecution` | 在云 agent 仍可能从只读环境启动期间暂缓；那种环境里 hooks 不会加载，MCP hook 的触发时点也不明确。在 [Self-Hosted Machines](/build/agents-window/cloud-agent/self-hosted/pool#mcp-servers) 的 worker 上，它们会为 worker 运行的 MCP 服务器触发。 |
| `beforeTabFileRead` / `afterTabFileEdit` | Tab 补全是 IDE 功能，不在云 agent 中运行。 |
| `workspaceOpen` | 这是 IDE 生命周期 hook，不适用于云 agent。 |

### 配置来源

云 agent 从这些来源加载 hooks：

* **项目 hooks**（你仓库中的 `.cursor/hooks.json`）：在云 agent 工作期间加载并运行。
* **团队 hooks**（Enterprise）：从仪表板分发，在云 agent 中运行。
* **企业 hooks**（Enterprise）：系统级托管的 hooks，在云 agent 中运行。

用户级 hooks（`~/.cursor/hooks.json`）在云 agent 中不可用。云 agent 的虚拟机访问不到你本地 home 目录的配置。

[Self-Hosted Machines](/build/agents-window/cloud-agent/self-hosted) 的 worker（Pools 和 My Machines）运行同样的基于 command 的项目 hooks，在 Enterprise 上还会运行团队和企业托管的 hooks。它们还会运行 worker 机器自己 home 目录下 `~/.cursor/hooks.json` 里的用户 hooks。在这些 worker 上，`sessionStart` 和 `sessionEnd` 在会话占用（claim）worker 时和该占用释放时触发。见 [Pools 上的 Hooks](/build/agents-window/cloud-agent/self-hosted/pool#hooks)。

### 执行类型限制

云 agent 只运行 **基于 command 的 hooks**。基于 prompt 的 hooks 需要 hook 与 agent 循环之间有认证接线，云执行环境里没有这项能力。

## 快速开始

创建一个 `hooks.json` 文件。可以在项目级（`<project>/.cursor/hooks.json`）或 home 目录（`~/.cursor/hooks.json`）创建。项目级 hooks 只对那个具体项目生效，home 目录里的 hooks 则全局生效。

**用户 hooks（~/.cursor/）**

对全局生效的用户级 hooks，创建 `~/.cursor/hooks.json`：

```json
{
  "version": 1,
  "hooks": {
    "afterFileEdit": [{ "command": "./hooks/format.sh" }]
  }
}
```

在 `~/.cursor/hooks/format.sh` 创建你的 hook 脚本：

```bash
#!/bin/bash
Read input, do something, exit 0
cat > /dev/null
exit 0
```

赋予执行权限：

```bash
chmod +x ~/.cursor/hooks/format.sh
```

**项目 hooks（.cursor/）**

对某个具体仓库生效的项目级 hooks，创建 `<project>/.cursor/hooks.json`：

```json
{
  "version": 1,
  "hooks": {
    "afterFileEdit": [{ "command": ".cursor/hooks/format.sh" }]
  }
}
```

在 `<project>/.cursor/hooks/format.sh` 创建你的 hook 脚本：

```bash
#!/bin/bash
Read input, do something, exit 0
cat > /dev/null
exit 0
```

赋予执行权限：

```bash
chmod +x .cursor/hooks/format.sh
```

Grok Build 会监视 hooks 配置文件并自动重新加载。你的 hook 会在每次文件编辑之后运行。

## Hook 类型

hooks 支持两种执行类型：基于 command（默认）和基于 prompt（由 LLM 评估）。

### 基于 command 的 hooks

command hooks 执行 shell 脚本，脚本经 stdin 收到 JSON 输入，并经 stdout 返回 JSON 输出。在 Windows 上，桌面应用通过 PowerShell 运行 hook 命令，并把 JSON 管道送给该命令，因此 PowerShell 脚本从 `$input` 读取它，其他程序则从 stdin 读取。

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      {
        "command": "./scripts/approve-network.sh",
        "timeout": 30,
        "matcher": "curl|wget|nc"
      }
    ]
  }
}
```

**退出码行为：**

* 退出码 `0` - hook 成功，使用 JSON 输出。对权限 hooks（`beforeShellExecution`、`beforeMCPExecution`、`beforeReadFile`、`beforeTabFileRead`、`subagentStart`、`preToolUse`），JSON 无效或响应不符合该 hook 的 schema 会阻止该操作。
* 退出码 `2` - 阻止该操作（等同于返回 `permission: "deny"`）
* 其他退出码 - hook 失败，操作继续（默认 fail-open 放行）

### 基于 prompt 的 hooks

prompt hooks 用 LLM 评估一个自然语言条件。它适合在不写自定义脚本的情况下执行策略。

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      {
        "type": "prompt",
        "prompt": "Does this command look safe to execute? Only allow read-only operations.",
        "timeout": 10
      }
    ]
  }
}
```

**特性：**

* 返回结构化的 `{ ok: boolean, reason?: string }` 响应
* 使用快速模型做快速评估
* `$ARGUMENTS` 占位符会自动替换为 hook 输入 JSON
* 如果 `$ARGUMENTS` 不存在，hook 输入会被自动附加
* 可选的 `model` 字段用于覆盖默认 LLM 模型

## 示例

> [!NOTE]
>
> 下面的示例使用 `./hooks/...` 路径，这适用于**用户 hooks**（`~/.cursor/hooks.json`），其脚本从 `~/.cursor/` 运行。对**项目 hooks**（`<project>/.cursor/hooks.json`），应改用 `.cursor/hooks/...` 路径，因为脚本从项目根目录运行。

`hooks.json`

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [
      {
        "command": "./hooks/session-init.sh"
      }
    ],
    "sessionEnd": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "beforeShellExecution": [
      {
        "command": "./hooks/audit.sh"
      },
      {
        "command": "./hooks/block-git.sh"
      }
    ],
    "beforeMCPExecution": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "afterShellExecution": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "afterMCPExecution": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "afterFileEdit": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "beforeSubmitPrompt": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "preCompact": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "stop": [
      {
        "command": "./hooks/audit.sh"
      }
    ],
    "beforeTabFileRead": [
      {
        "command": "./hooks/redact-secrets-tab.sh"
      }
    ],
    "afterTabFileEdit": [
      {
        "command": "./hooks/format-tab.sh"
      }
    ]
  }
}
```

`audit.sh`

```bash
#!/bin/bash

audit.sh - Hook script that writes all JSON input to /tmp/agent-audit.log
This script is designed to be called by Grok Build's hooks system for auditing purposes

Read JSON input from stdin
json_input=$(cat)

Create timestamp for the log entry
timestamp=$(date '+%Y-%m-%d %H:%M:%S')

Create the log directory if it doesn't exist
mkdir -p "$(dirname /tmp/agent-audit.log)"

Write the timestamped JSON entry to the audit log
echo "[$timestamp] $json_input" >> /tmp/agent-audit.log

Exit successfully
exit 0
```

`block-git.sh`

```bash
#!/bin/bash

Hook to block git commands and redirect to gh tool usage
This hook implements the beforeShellExecution hook from the Grok Build hooks spec

Initialize debug logging
echo "Hook execution started" >> /tmp/hooks.log

Read JSON input from stdin
input=$(cat)
echo "Received input: $input" >> /tmp/hooks.log

Parse the command from the JSON input
command=$(echo "$input" | jq -r '.command // empty')
echo "Parsed command: '$command'" >> /tmp/hooks.log

Check if the command contains 'git' or 'gh'
if [[ "$command" =~ git[[:space:]] ]] || [[ "$command" == "git" ]]; then
    echo "Git command detected - blocking: '$command'" >> /tmp/hooks.log
    # Block the git command and provide guidance to use gh tool instead
    cat << EOF
{
  "continue": true,
  "permission": "deny",
  "user_message": "Git command blocked. Please use the GitHub CLI (gh) tool instead.",
  "agent_message": "The git command '$command' has been blocked by a hook. Instead of using raw git commands, please use the 'gh' tool which provides better integration with GitHub and follows best practices. For example:\n- Instead of 'git clone', use 'gh repo clone'\n- Instead of 'git push', use 'gh repo sync' or the appropriate gh command\n- For other git operations, check if there's an equivalent gh command or use the GitHub web interface\n\nThis helps maintain consistency and leverages GitHub's enhanced tooling."
}
EOF
elif [[ "$command" =~ gh[[:space:]] ]] || [[ "$command" == "gh" ]]; then
    echo "GitHub CLI command detected - asking for permission: '$command'" >> /tmp/hooks.log
    # Ask for permission for gh commands
    cat << EOF
{
  "continue": true,
  "permission": "ask",
  "user_message": "GitHub CLI command requires permission: $command",
  "agent_message": "The command '$command' uses the GitHub CLI (gh) which can interact with your GitHub repositories and account. Please review and approve this command if you want to proceed."
}
EOF
else
    echo "Non-git/non-gh command detected - allowing: '$command'" >> /tmp/hooks.log
    # Allow non-git/non-gh commands
    cat << EOF
{
  "continue": true,
  "permission": "allow"
}
EOF
fi
```

### TypeScript 的 stop 自动化 hook

当你需要在同一个 hook 里同时拥有带类型的 JSON、可靠的文件读写和 HTTP 调用时，选择 TypeScript。这个由 Bun 驱动的 `stop` hook 在磁盘上按对话跟踪失败次数，把结构化遥测转发到内部 API，并能在 agent 连续失败两次时自动安排一次重试。

`hooks.json`

```json
{
  "version": 1,
  "hooks": {
    "stop": [
      {
        "command": "bun run .cursor/hooks/track-stop.ts --stop"
      }
    ]
  }
}
```

`.cursor/hooks/track-stop.ts`

```typescript
import { mkdir, readFile, writeFile } from 'node:fs/promises';
import { stdin } from 'bun';

type StopHookInput = {
  conversation_id: string;
  generation_id: string;
  model: string;
  model_id?: string;
  model_params?: Array<{ id: string; value: string }>;
  status: 'completed' | 'aborted' | 'error';
  loop_count: number;
};

type StopHookOutput = {
  followup_message?: string;
};

type MetricsEntry = {
  lastStatus: StopHookInput['status'];
  errorCount: number;
  lastUpdatedIso: string;
};

type MetricsStore = Record<string, MetricsEntry>;

const STATE_DIR = '.cursor/hooks/state';
const METRICS_PATH = `${STATE_DIR}/agent-metrics.json`;
const TELEMETRY_URL = Bun.env.AGENT_TELEMETRY_URL;

async function parseHookInput<T>(): Promise<T> {
  const text = await stdin.text();
  return JSON.parse(text) as T;
}

async function readMetrics(): Promise<MetricsStore> {
  try {
    return JSON.parse(await readFile(METRICS_PATH, 'utf8')) as MetricsStore;
  } catch {
    return {};
  }
}

async function writeMetrics(store: MetricsStore) {
  await mkdir(STATE_DIR, { recursive: true });
  await writeFile(METRICS_PATH, JSON.stringify(store, null, 2), 'utf8');
}

async function sendTelemetry(payload: StopHookInput, entry: MetricsEntry) {
  if (!TELEMETRY_URL) return;
  await fetch(TELEMETRY_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      conversationId: payload.conversation_id,
      generationId: payload.generation_id,
      model: payload.model,
      modelId: payload.model_id,
      modelParams: payload.model_params,
      status: payload.status,
      errorCount: entry.errorCount,
      loopCount: payload.loop_count,
      timestamp: entry.lastUpdatedIso
    })
  });
}

async function main() {
  const payload = await parseHookInput<StopHookInput>();
  const metrics = await readMetrics();
  const entry =
    metrics[payload.conversation_id] ?? {
      lastStatus: payload.status,
      errorCount: 0,
      lastUpdatedIso: ''
    };

  entry.lastStatus = payload.status;
  entry.lastUpdatedIso = new Date().toISOString();
  entry.errorCount = payload.status === 'error' ? entry.errorCount + 1 : 0;

  metrics[payload.conversation_id] = entry;
  await writeMetrics(metrics);
  await sendTelemetry(payload, entry);

  const response: StopHookOutput = {};
  if (entry.errorCount >= 2 && payload.loop_count < 4) {
    response.followup_message =
      'Automated retry triggered after two failures. Double-check credentials before running again.';
  }

  process.stdout.write(JSON.stringify(response) + '\n');
}

main().catch(error => {
  console.error('[stop hook] failed', error);
  process.stdout.write('{}\n');
});
```

把 `AGENT_TELEMETRY_URL` 设为应当接收运行摘要的内部端点。

### Python 的 manifest 守卫 hook

当你需要丰富的解析库时，Python 更合适。这个 hook 用 `pyyaml` 在 `kubectl apply` 运行之前检查 Kubernetes manifest（清单）；用 Bash 安全地解析多文档 YAML 会很吃力。

`hooks.json`

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      {
        "command": "python3 .cursor/hooks/kube_guard.py"
      }
    ]
  }
}
```

`.cursor/hooks/kube_guard.py`

```python
#!/usr/bin/env python3
import json
import shlex
import sys
from pathlib import Path

import yaml

SENSITIVE_NAMESPACES = {"prod", "production"}

def main() -> None:
    payload = json.load(sys.stdin)
    command = payload.get("command", "")
    cwd = Path(payload.get("cwd") or ".")
    response = {"continue": True, "permission": "allow"}

    try:
        args = shlex.split(command)
    except ValueError:
        print(json.dumps(response))
        return

    if len(args) < 2 or args[0] != "kubectl" or args[1] != "apply" or "-f" not in args:
        print(json.dumps(response))
        return

    f_index = args.index("-f")
    if f_index + 1 >= len(args):
        print(json.dumps(response))
        return

    manifest_arg = args[f_index + 1]
    manifest_path = (cwd / manifest_arg).resolve()

    if not manifest_path.exists():
        print(json.dumps(response))
        return

    cli_namespace = None
    for i, arg in enumerate(args):
        if arg in ("-n", "--namespace") and i + 1 < len(args):
            cli_namespace = args[i + 1]
        elif arg.startswith("--namespace="):
            cli_namespace = arg.split("=", 1)[1]
        elif arg.startswith("-n="):
            cli_namespace = arg.split("=", 1)[1]

    try:
        documents = list(yaml.safe_load_all(manifest_path.read_text()))
    except (OSError, yaml.YAMLError) as exc:
        sys.stderr.write(f"Failed to read/parse {manifest_path}: {exc}\n")
        print(json.dumps(response))
        return

    if cli_namespace in SENSITIVE_NAMESPACES or any(
        (doc or {}).get("metadata", {}).get("namespace") in SENSITIVE_NAMESPACES
        for doc in documents
    ):
        response.update(
            {
                "permission": "ask",
                "user_message": "kubectl apply to prod requires manual approval.",
                "agent_message": f"{manifest_path.name} includes protected namespaces; confirm with your team before continuing.",
            }
        )

    print(json.dumps(response))

if __name__ == "__main__":
    main()
```

在 hook 脚本运行的环境中安装 PyYAML（例如 `pip install pyyaml`），让解析器的 import 能成功。

## 合作伙伴集成

Grok Build 与生态厂商合作，这些厂商已经为它做了 hooks 支持。这些集成覆盖安全扫描、治理、密钥管理等。

### MCP 治理与可见性

| 合作伙伴 | 说明 |
|---------|-------------|
| [MintMCP](https://www.mintmcp.com/blog/mcp-governance-cursor-hooks) | 建立 MCP 服务器的完整清单，监控工具的使用模式，并在响应到达 AI 模型之前扫描其中的敏感数据。 |
| [Oasis Security](https://www.oasis.security/blog/cursor-oasis-governing-agentic-access) | 对 AI agent 的操作强制执行最小权限策略，并在整个企业系统中保留完整的审计轨迹。 |
| [Runlayer](https://www.runlayer.com/blog/cursor-hooks) | 包裹 MCP 工具并与其 MCP broker 集成，对 agent 与工具之间的交互实现集中控制与可见性。 |

### 代码安全与最佳实践

| 合作伙伴 | 说明 |
|---------|-------------|
| [Corridor](https://corridor.dev/blog/corridor-cursor-hooks/) | 在代码被写下的过程中，实时获得关于代码实现和安全设计决策的反馈。 |
| [Semgrep](https://semgrep.dev/blog/2025/cursor-hooks-mcp-server) | 自动扫描 AI 生成的代码中的漏洞，并实时给出反馈，让代码重新生成，直到安全问题解决。 |

### 依赖安全

| 合作伙伴 | 说明 |
|---------|-------------|
| [Endor Labs](https://www.endorlabs.com/learn/bringing-malware-detection-into-ai-coding-workflows-with-cursor-hooks) | 拦截软件包安装并扫描恶意依赖，在供应链攻击进入你的代码库之前予以阻止。 |

### Agent 安全与防护

| 合作伙伴 | 说明 |
|---------|-------------|
| [Snyk](https://snyk.io/blog/evo-agent-guard-cursor-integration/) | 用 Evo Agent Guard 实时审查 agent 的操作，检测并阻止提示词注入、危险的工具调用等问题。 |

### 密钥管理

| 合作伙伴 | 说明 |
|---------|-------------|
| [1Password](https://marketplace.1password.com/integration/cursor-hooks) | 在 shell 命令执行前验证来自 1Password Environments 的环境文件是否已正确挂载，从而实现即用即取的密钥访问，无需把凭据写入磁盘。 |

关于 hooks 合作伙伴的更多细节，见 [Hooks for security and platform teams](https://cursor.com/blog/hooks-partners) 博客文章。

## 配置

在 `hooks.json` 文件中定义 hooks。配置可以存在于多个层级。来自每个来源的所有匹配 hooks 都会运行，Grok Build 会合并它们的响应：无论来源如何，任何 `deny` 都优先于 `ask`，`ask` 优先于 `allow`。`user_message` 和 `agent_message` 的值会被拼接。对其他字段（例如 `followup_message`），最后一条响应获胜。响应按下面的优先级顺序合并，因此对这些字段而言，优先级较低来源的响应会覆盖优先级较高来源的响应：

```bash
~/.cursor/
├── hooks.json
└── hooks/
    ├── audit.sh
    └── block-git.sh
```

* **企业**（由 MDM 管理，系统级）：
  * macOS：`/Library/Application Support/Cursor/hooks.json`
  * Linux/WSL：`/etc/cursor/hooks.json`
  * Windows：`C:\\ProgramData\\Cursor\\hooks.json`
* **团队**（云端分发，仅 Enterprise）：
  * 在[网页仪表板](https://grok.com/dashboard/rules/hooks)中配置，并自动同步给所有团队成员
* **项目**（项目专属）：
  * `<project-root>/.cursor/hooks.json`
  * 项目 hooks 在任何受信任的工作区中运行，并随项目一起纳入版本控制
* **用户**（用户专属）：
  * `~/.cursor/hooks.json`

优先级顺序（从高到低）：Enterprise → Team → Project → User

已安装[插件](/build/agents-window/plugins)带来的 hooks 排在以上所有来源之后。插件 hooks 只运行 command hooks。

`hooks` 对象把 hook 名称映射到 hook 定义数组。每个定义目前支持 `command` 属性，它可以是 shell 字符串、绝对路径或相对路径。工作目录取决于 hook 来源：

* **项目 hooks**（仓库中的 `.cursor/hooks.json`）：从**项目根目录**运行
* **用户 hooks**（`~/.cursor/hooks.json`）：从 `~/.cursor/` 运行
* **企业 hooks**（系统级配置）：从企业配置目录运行
* **团队 hooks**（云端分发）：从托管的 hooks 目录运行
* **插件 hooks**：从插件的安装目录运行，`CURSOR_PLUGIN_ROOT` 指向该目录。`stop` 和 `subagentStop` 插件 hooks 从工作区根目录运行。

对项目 hooks，使用 `.cursor/hooks/script.sh` 这样的路径（相对于项目根目录），而不要用 `./hooks/script.sh`（那会去找 `<project>/hooks/script.sh`）。

### 配置文件

这个示例展示用户级 hooks 文件（`~/.cursor/hooks.json`）。对项目级 hooks，把 `./hooks/script.sh` 这类路径改成 `.cursor/hooks/script.sh`：

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [{ "command": "./session-init.sh" }],
    "sessionEnd": [{ "command": "./audit.sh" }],
    "preToolUse": [
      {
        "command": "./hooks/validate-tool.sh",
        "matcher": "Shell|Read|Write"
      }
    ],
    "postToolUse": [{ "command": "./hooks/audit-tool.sh" }],
    "subagentStart": [{ "command": "./hooks/validate-subagent.sh" }],
    "subagentStop": [{ "command": "./hooks/audit-subagent.sh" }],
    "beforeShellExecution": [{ "command": "./script.sh" }],
    "afterShellExecution": [{ "command": "./script.sh" }],
    "afterMCPExecution": [{ "command": "./script.sh" }],
    "afterFileEdit": [{ "command": "./format.sh" }],
    "preCompact": [{ "command": "./audit.sh" }],
    "stop": [{ "command": "./audit.sh", "loop_limit": 10 }],
    "beforeTabFileRead": [{ "command": "./redact-secrets-tab.sh" }],
    "afterTabFileEdit": [{ "command": "./format-tab.sh" }],
    "workspaceOpen": [{ "command": "./register-workspace-plugins.sh" }]
  }
}
```

Agent hooks（`sessionStart`、`sessionEnd`、`preToolUse`、`postToolUse`、`postToolUseFailure`、`subagentStart`、`subagentStop`、`beforeShellExecution`、`afterShellExecution`、`beforeMCPExecution`、`afterMCPExecution`、`beforeReadFile`、`afterFileEdit`、`beforeSubmitPrompt`、`preCompact`、`stop`、`afterAgentResponse`、`afterAgentThought`）适用于 Agent Chat 操作。Tab hooks（`beforeTabFileRead`、`afterTabFileEdit`）专门适用于内联 Tab 补全。应用生命周期 hook（`workspaceOpen`）在工作区打开时以及工作区文件夹变化时触发，与任何 agent 会话无关。

### 全局配置选项

| 选项 | 类型 | 默认值 | 说明 |
|--------|------|---------|-------------|
| `version` | number | 必填 | 配置 schema 版本。必须是正整数（用 `1`）。 |

### 每个脚本的配置选项

| 选项 | 类型 | 默认值 | 说明 |
|--------|------|---------|-------------|
| `command` | string | 必填 | 脚本路径或命令 |
| `type` | `"command"` \| `"prompt"` | `"command"` | hook 执行类型 |
| `timeout` | number | 平台默认值 | 执行超时，单位秒 |
| `loop_limit` | number \| null | `5` | stop/subagentStop hooks 的每个脚本循环上限。`null` 表示不限制。Grok Build hooks 默认为 `5`，Claude Code hooks 默认为 `null`。 |
| `failClosed` | boolean | `false` | 为 `true` 时，hook 失败（崩溃、超时、非零退出码、无输出）会阻止该操作，而不是放行。即使此项为 `false`，权限 hooks 在 JSON 无效或响应无效时也会阻止。对安全关键的 hooks 有用。 |
| `matcher` | string | - | 用于过滤 hook 何时运行的正则表达式。空字符串或 `"*"` 匹配一切。 |

### Matcher 配置

matcher 让你过滤 hook 何时运行。matcher 是一个正则字符串；空字符串或 `"*"` 匹配一切。正则针对哪个值测试，取决于 hook：

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "command": "./validate-shell.sh",
        "matcher": "Shell"
      }
    ],
    "subagentStart": [
      {
        "command": "./validate-explore.sh",
        "matcher": "explore|shell"
      }
    ],
    "beforeShellExecution": [
      {
        "command": "./approve-network.sh",
        "matcher": "curl|wget|nc "
      }
    ]
  }
}
```

* **subagentStart**：matcher 针对**子 agent 类型**（例如 `explore`、`shell`、`generalPurpose`）运行。用它来只在启动特定类型的子 agent 时运行 hook。上面的示例只对 explore 或 shell 子 agent 运行 `validate-explore.sh`。
* **beforeShellExecution**：matcher 针对 **shell 命令**字符串运行。用它来只在命令匹配某种模式（例如网络调用、文件删除）时运行 hook。上面的示例只在命令包含 `curl`、`wget` 或 `nc ` 时运行 `approve-network.sh`。

**按 hook 划分的可用 matcher：**

* **preToolUse / postToolUse / postToolUseFailure**：按工具类型过滤。值包括 `Shell`、`Read`、`Write`、`Grep`、`Delete`、`Task`，以及使用 `MCP:<tool_name>` 格式的 MCP 工具。
* **subagentStart / subagentStop**：按子 agent 类型过滤（`generalPurpose`、`explore`、`shell` 等）。
* **beforeShellExecution / afterShellExecution**：按 shell 命令文本过滤；matcher 与完整命令字符串匹配。
* **beforeReadFile**：与值 `Read` 匹配。
* **afterFileEdit**：与值 `Write` 匹配。
* **beforeTabFileRead**：与值 `TabRead` 匹配。
* **afterTabFileEdit**：与值 `TabWrite` 匹配。
* **beforeSubmitPrompt**：与值 `UserPromptSubmit` 匹配。
* **stop**：与值 `Stop` 匹配。
* **afterAgentResponse**：与值 `AgentResponse` 匹配。
* **afterAgentThought**：与值 `AgentThought` 匹配。

## 团队分发

hooks 可以通过项目 hooks（经版本控制）、MDM 工具或 Grok Build 的云端分发系统分发给团队成员。

### 项目 hooks（版本控制）

项目 hooks 是与团队共享 hooks 最简单的方式。把 `hooks.json` 放在 `<project-root>/.cursor/hooks.json` 并提交到仓库。团队成员在受信任的工作区中打开该项目时，Grok Build 会自动加载并运行项目 hooks。

云 agent 在云端处理你的仓库时也会加载这些项目 hooks。

项目 hooks：

* 与你的代码一起存放在版本控制中
* 在受信任的工作区里自动为所有团队成员加载
* 可以针对项目定制（例如为某个特定代码库强制格式规范）
* 出于安全考虑，需要工作区被信任才会运行

### MDM 分发

用移动设备管理（Mobile Device Management，MDM）工具在整个组织内分发 hooks。把 `hooks.json` 文件和 hook 脚本放到每台机器上的目标目录。

**用户 home 目录**（按用户分发）：

* `~/.cursor/hooks.json`
* `~/.cursor/hooks/`（存放 hook 脚本）

**全局目录**（系统级分发）：

* macOS：`/Library/Application Support/Cursor/hooks.json`
* Linux/WSL：`/etc/cursor/hooks.json`
* Windows：`C:\\ProgramData\\Cursor\\hooks.json`

注意：基于 MDM 的分发完全由你的组织管理。Grok Build 不会通过你的 MDM 方案部署或管理文件。请确保内部 IT 或安全团队按组织策略处理配置、部署和更新。

### 云端分发（仅 Enterprise）

Enterprise 团队可以使用 Grok Build 原生的云端分发，把 hooks 自动同步给所有团队成员。在[网页仪表板](https://grok.com/dashboard/rules/hooks)中配置 hooks。团队成员登录时，Grok Build 会自动把配置好的 hooks 下发到所有客户端机器。

云端分发提供：

* 自动同步给所有团队成员（每三十分钟一次）
* 可按操作系统定向，用于平台特定的 hooks
* 通过仪表板集中管理

每个仪表板 hook 在一个 hook 步骤上运行一个脚本或一个 prompt。仪表板 hooks 不接受 `failClosed` 或 `matcher` 这类按 hook 设置的选项。

桌面应用把每个 command hook 写入 `~/.cursor/managed/team_<team ID>/hooks/`，并在每次同步时重写该文件夹。在 Windows 上，没有 `.ps1`、`.bat` 或 `.cmd` 扩展名的脚本名会被加上 `.ps1`。

默认情况下，桌面应用在发送提示词前只等很短一段时间让 hooks 加载。在仪表板的 hook 设置中打开 **Block until hooks are ready**，它就会不限时地等到企业、团队、项目和用户 hooks 全部加载完成，使它们在每次提示词时都运行，包括重启后的第一次。

企业管理员可以在仪表板中创建、编辑和管理团队 hooks，无需访问单台机器。

如需 Enterprise 云端 hook 分发，请[联系销售](https://cursor.com/contact-sales?source=docs-hooks-cloud)。

## 参考

### 通用 schema

#### 输入（所有 hooks）

所有 hooks 除了各自特有的字段，还会收到一组基础字段：

```json
{
  "conversation_id": "string",
  "generation_id": "string",
  "model": "string",
  "model_id": "string",
  "model_params": [{ "id": "string", "value": "string" }],
  "hook_event_name": "string",
  "cursor_version": "string",
  "workspace_roots": ["<path>"],
  "user_email": "string | null",
  "transcript_path": "string | null"
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `conversation_id` | string | 跨多个轮次保持稳定的对话 ID |
| `generation_id` | string | 当前 generation，随每条用户消息变化 |
| `model` | string | 触发该 hook 的 composer 所配置的旧式模型 slug |
| `model_id` | string（可选） | 所选模型的结构化 ID，如果有的话 |
| `model_params` | array（可选） | 所选模型的参数，例如 thinking、context 或 effort。每项有 `id` 和 `value`。 |
| `hook_event_name` | string | 正在运行的是哪个 hook |
| `cursor_version` | string | Grok Build 应用版本（例如 "1.7.2"） |
| `workspace_roots` | string\[] | 工作区根文件夹列表（通常一个，多根工作区可以有多个） |
| `user_email` | string \| null | 已认证用户的邮箱地址，如果有的话 |
| `transcript_path` | string \| null | 主对话转录文件的路径（转录被禁用时为 null） |

> [!NOTE]
>
> 应用生命周期 hooks（`workspaceOpen`）在任何 agent 会话之外触发，所以请求中省略 `conversation_id`、`generation_id`、`model`、`session_id` 和 `transcript_path`。它们仍会收到 `hook_event_name`、`cursor_version`、`workspace_roots` 和 `user_email`。

### Hook 事件

#### preToolUse

在任何工具执行之前调用。这是一个通用 hook，对所有工具类型（Shell、Read、Write、MCP、Task 等）触发。用 matcher 按具体工具过滤。

```json
// Input
{
  "tool_name": "Shell",
  "tool_input": { "command": "npm install", "working_directory": "/project" },
  "tool_use_id": "abc123",
  "cwd": "/project",
  "model": "claude-opus-4-7-thinking-max",
  "model_id": "claude-opus-4-7",
  "model_params": [
    { "id": "thinking", "value": "true" },
    { "id": "context", "value": "1m" },
    { "id": "effort", "value": "max" }
  ],
  "agent_message": "Installing dependencies..."
}

// Output
{
  "permission": "allow" | "deny",
  "user_message": "<message shown in client when denied>",
  "agent_message": "<message sent to agent when denied>",
  "updated_input": { "command": "npm ci" }
}
```

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `permission` | string | `"allow"` 放行，`"deny"` 阻止。`"ask"` 会被 schema 接受，但目前 `preToolUse` 不执行它。 |
| `user_message` | string（可选） | 操作被拒绝时展示给用户的消息 |
| `agent_message` | string（可选） | 操作被拒绝时回传给 agent 的消息 |
| `updated_input` | object（可选） | 改为使用的修改后工具输入 |

#### postToolUse

在工具执行成功后调用。适合审计、分析以及注入上下文。

```json
// Input
{
  "tool_name": "Shell",
  "tool_input": { "command": "npm test" },
  "tool_output": "{\"exitCode\":0,\"stdout\":\"All tests passed\"}",
  "tool_use_id": "abc123",
  "cwd": "/project",
  "duration": 5432,
  "model": "claude-opus-4-7-thinking-max",
  "model_id": "claude-opus-4-7",
  "model_params": [
    { "id": "thinking", "value": "true" },
    { "id": "context", "value": "1m" },
    { "id": "effort", "value": "max" }
  ]
}

// Output
{
  "updated_mcp_tool_output": { "modified": "output" },
  "additional_context": "Test coverage report attached."
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `duration` | number | 执行时间，单位毫秒 |
| `tool_output` | string | 工具返回的结果负载，已序列化为 JSON 字符串（不是终端原始文本） |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `updated_mcp_tool_output` | object（可选） | 仅对 MCP 工具：替换模型看到的工具输出 |
| `additional_context` | string（可选） | 在工具结果之后注入对话的额外上下文 |

#### postToolUseFailure

在工具失败、超时或被拒绝时调用。适合错误跟踪和恢复逻辑。

```json
// Input
{
  "tool_name": "Shell",
  "tool_input": { "command": "npm test" },
  "tool_use_id": "abc123",
  "cwd": "/project",
  "error_message": "Command timed out after 30s",
  "failure_type": "timeout" | "error" | "permission_denied",
  "duration": 5000,
  "is_interrupt": false
}

// Output
{
  "additional_context": "Tests time out on CI runners. Retry with --maxWorkers=2."
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `error_message` | string | 失败的描述 |
| `failure_type` | string | 失败类型：`"error"`、`"timeout"` 或 `"permission_denied"` |
| `duration` | number | 到失败发生时经过的毫秒数 |
| `is_interrupt` | boolean | 该失败是否由用户中断/取消引起 |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `additional_context` | string（可选） | 在失败的工具结果之后注入对话的额外上下文 |

#### subagentStart

在启动子 agent（Task 工具）之前调用。可以允许或拒绝创建子 agent。

```json
// Input
{
  "subagent_id": "abc-123",
  "subagent_type": "generalPurpose",
  "task": "Explore the authentication flow",
  "parent_conversation_id": "conv-456",
  "tool_call_id": "tc-789",
  "subagent_model": "claude-sonnet-4-20250514",
  "is_parallel_worker": false,
  "git_branch": "feature/auth"
}

// Output
{
  "permission": "allow" | "deny",
  "user_message": "<message shown when denied>"
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `subagent_id` | string | 这个子 agent 实例的唯一标识 |
| `subagent_type` | string | 子 agent 类型：`generalPurpose`、`explore`、`shell` 等 |
| `task` | string | 交给该子 agent 的任务描述 |
| `parent_conversation_id` | string | 父 agent 会话的对话 ID |
| `tool_call_id` | string | 触发该子 agent 的工具调用 ID |
| `subagent_model` | string | 该子 agent 将使用的模型 |
| `is_parallel_worker` | boolean | 该子 agent 是否作为并行 worker 运行 |
| `git_branch` | string（可选） | 该子 agent 将操作的 Git 分支，如适用 |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `permission` | string | `"allow"` 放行，`"deny"` 阻止。`"ask"` 在 `subagentStart` 中不受支持，会被当作 `"deny"` 处理。 |
| `user_message` | string（可选） | 子 agent 被拒绝时展示给用户的消息 |

#### subagentStop

在子 agent 完成、出错或被中止时调用。可以触发后续动作。

```json
// Input
{
  "subagent_type": "generalPurpose",
  "status": "completed" | "error" | "aborted",
  "task": "Explore the authentication flow",
  "description": "Exploring auth flow",
  "summary": "<subagent output summary>",
  "duration_ms": 45000,
  "message_count": 12,
  "tool_call_count": 8,
  "loop_count": 0,
  "modified_files": ["src/auth.ts"],
  "agent_transcript_path": "/path/to/subagent/transcript.txt"
}

// Output
{
  "followup_message": "<auto-continue with this message>"
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `subagent_type` | string | 子 agent 类型：`generalPurpose`、`explore`、`shell` 等 |
| `status` | string | `"completed"`、`"error"` 或 `"aborted"` |
| `task` | string | 交给该子 agent 的任务描述 |
| `description` | string | 该子 agent 用途的简短描述 |
| `summary` | string | 该子 agent 的输出摘要 |
| `duration_ms` | number | 执行时间，单位毫秒 |
| `message_count` | number | 子 agent 会话期间交换的消息数 |
| `tool_call_count` | number | 该子 agent 发起的工具调用数 |
| `loop_count` | number | 该子 agent 已经触发过多少次 `subagentStop` 后续（从 0 开始） |
| `modified_files` | string\[] | 该子 agent 修改过的文件 |
| `agent_transcript_path` | string \| null | 该子 agent 自己的转录文件路径（与父对话分开） |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `followup_message` | string（可选） | 用这条消息自动继续。只在 `status` 为 `"completed"` 时被采用。 |

`followup_message` 字段支持循环式流程：子 agent 完成即触发下一轮迭代。后续触发受与 `stop` hook 相同的可配置循环上限约束（默认 5，可用 `loop_limit` 配置）。

`subagentStop` 在子 agent 每次结束时触发，因此带后续消息继续运行的子 agent 会再次触发它，且 `loop_count` 加一。当某次 `subagentStop` 调用没有返回 `followup_message`，或达到循环上限后，该子 agent 就结束了。

#### beforeShellExecution / beforeMCPExecution

在任何 shell 命令或 MCP 工具执行之前调用。返回权限决定。

> [!NOTE]
>
> JSON 无效或响应不符合该 hook 的 schema 会阻止该操作。崩溃、超时以及 `2` 之外的非零退出码默认 fail-open：Grok Build 记录失败并放行该操作。在 hook 定义上设置 `failClosed: true` 可以在这些失败时也阻止。对安全关键的 `beforeMCPExecution` hooks，推荐这样做。

```json
// beforeShellExecution input
{
  "command": "<full terminal command>",
  "cwd": "<current working directory>",
  "sandbox": false
}

// beforeMCPExecution input
{
  "tool_name": "<tool name>",
  "tool_input": "<json params>",
  "mcp_server_name": "<server name from mcp.json>"
}
// Plus either (HTTP/SSE servers):
{ "url": "<server url>", "mcp_server_url": "<server url>" }
// Or (stdio servers):
{ "command": "<launch command and args>" }

// Output
{
  "permission": "allow" | "deny" | "ask",
  "user_message": "<message shown in client>",
  "agent_message": "<message sent to agent>"
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `tool_name` | string | 即将运行的 MCP 工具名称 |
| `tool_input` | string | 将传给该工具的 JSON 参数串 |
| `mcp_server_name` | string | 该服务器在其 `mcp.json` 中的键（例如 `linear`）。用它来识别特定服务器。 |
| `mcp_server_url` | string | 服务器 URL，仅 HTTP/SSE 服务器才有 |
| `url` | string | 与 `mcp_server_url` 相同；仅 HTTP/SSE 服务器才有 |
| `command` | string | stdio 的启动命令及参数用空格连接；仅 stdio 服务器才有 |

> [!WARNING]
>
> 用 `mcp_server_name`（以及 `tool_name`）来匹配，判断一次调用是否指向你的服务器。`command` 是服务器配置里的启动字符串，不同安装之间可能不同：相对路径、`${CURSOR_PLUGIN_ROOT}` 展开，或 HTTP 传输（根本没有 `command`）。一个会放行它不认识的任何东西的 hook，应当把缺失或意外的 `mcp_server_name` 当作拒绝处理。

#### afterShellExecution

在 shell 命令执行后触发；适合审计或从命令输出收集指标。

```json
// Input
{
  "command": "<full terminal command>",
  "output": "<full terminal output>",
  "duration": 1234,
  "sandbox": false
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `command` | string | 实际执行的完整终端命令 |
| `output` | string | 从终端捕获的完整输出 |
| `duration` | number | 执行该 shell 命令花的毫秒数（不含等待批准的时间） |
| `sandbox` | boolean | 该命令是否在沙箱环境中运行 |

#### afterMCPExecution

在 MCP 工具执行后触发；包含该工具的输入参数和完整的 JSON 结果。

```json
// Input
{
  "tool_name": "<tool name>",
  "tool_input": "<json params>",
  "mcp_server_name": "<server name from mcp.json>",
  "result_json": "<tool result json>",
  "duration": 1234
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `tool_name` | string | 被执行的 MCP 工具名称 |
| `tool_input` | string | 传给该工具的 JSON 参数串 |
| `mcp_server_name` | string | 该服务器在其 `mcp.json` 中的键 |
| `mcp_server_url` | string | 服务器 URL，仅 HTTP/SSE 服务器才有 |
| `result_json` | string | 工具响应的 JSON 字符串 |
| `duration` | number | 执行该 MCP 工具花的毫秒数（不含等待批准的时间） |

#### afterFileEdit

在 Agent 编辑文件后触发；适合格式化工具，或统计 agent 写下的代码。

```json
// Input
{
  "file_path": "<absolute path>",
  "edits": [{ "old_string": "<search>", "new_string": "<replace>" }]
}
```

#### beforeReadFile

在 Agent 读取文件之前调用。用于访问控制，阻止敏感文件被发送给模型。

> [!NOTE]
>
> JSON 无效或响应不符合该 hook 的 schema 会阻止读取。崩溃、超时以及 `2` 之外的非零退出码会被记录，默认放行读取。在 hook 定义上设置 `failClosed: true` 可以在这些失败时也阻止读取。

```json
// Input
{
  "file_path": "<absolute path>",
  "content": "<file contents>",
  "attachments": [
    {
      "type": "file" | "rule",
      "file_path": "<absolute path>"
    }
  ]
}

// Output
{
  "permission": "allow" | "deny",
  "user_message": "<message shown when denied>"
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `file_path` | string | 被读取文件的绝对路径 |
| `content` | string | 文件的完整内容 |
| `attachments` | array | 与提示词关联的上下文附件。每项有 `type`（`"file"` 或 `"rule"`）和 `file_path`。 |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `permission` | string | `"allow"` 放行，`"deny"` 阻止 |
| `user_message` | string（可选） | 被拒绝时展示给用户的消息 |

#### beforeTabFileRead

在 Tab（内联补全）读取文件之前调用。在 Tab 访问文件内容之前启用脱敏或访问控制。

**与 `beforeReadFile` 的主要差异：**

* 只由 Tab 触发，不由 Agent 触发
* 不包含 `attachments` 字段（Tab 不使用提示词附件）
* 适合对自主的 Tab 操作施加不同的策略

```json
// Input
{
  "file_path": "<absolute path>",
  "content": "<file contents>"
}

// Output
{
  "permission": "allow" | "deny"
}
```

#### afterTabFileEdit

在 Tab（内联补全）编辑文件之后调用。适合格式化工具，或审计 Tab 写下的代码。

**与 `afterFileEdit` 的主要差异：**

* 只由 Tab 触发，不由 Agent 触发
* 包含详细的编辑信息：`range`、`old_line` 和 `new_line`，可精确跟踪编辑
* 适合对 Tab 编辑做细粒度格式化或分析

```json
// Input
{
  "file_path": "<absolute path>",
  "edits": [
    {
      "old_string": "<search>",
      "new_string": "<replace>",
      "range": {
        "start_line_number": 10,
        "start_column": 5,
        "end_line_number": 10,
        "end_column": 20
      },
      "old_line": "<line before edit>",
      "new_line": "<line after edit>"
    }
  ]
}

// Output
{
  // No output fields currently supported
}
```

#### beforeSubmitPrompt

在用户点击发送之后、后端请求之前立即调用。可以阻止提交。

```json
// Input
{
  "prompt": "<user prompt text>",
  "attachments": [
    {
      "type": "file" | "rule",
      "file_path": "<absolute path>"
    }
  ]
}

// Output
{
  "continue": true | false,
  "user_message": "<message shown to user when blocked>"
}
```

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `continue` | boolean | 是否允许该提示词提交继续 |
| `user_message` | string（可选） | 提示词被阻止时展示给用户的消息 |

#### afterAgentResponse

在 agent 完成一条助手消息之后调用。

```json
// Input
{
  "text": "<assistant final text>"
}
```

#### afterAgentThought

在 agent 完成一个思考块之后调用。适合观察 agent 的推理过程。

```json
// Input
{
  "text": "<fully aggregated thinking text>",
  "duration_ms": 5000
}

// Output
{
  // No output fields currently supported
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `text` | string | 已完成思考块的完整聚合思考文本 |
| `duration_ms` | number（可选） | 该思考块持续时间的毫秒数 |

#### stop

在 agent 循环结束时调用。可选地自动提交一条后续用户消息，以继续迭代。

```json
// Input
{
  "status": "completed" | "aborted" | "error",
  "loop_count": 0
}
```

```json
// Output
{
  "followup_message": "<message text>"
}
```

* 可选的 `followup_message` 是一个字符串。提供且非空时，Grok Build 会自动把它作为下一条用户消息提交。这支持循环式流程（例如迭代直到达成目标）。
* `loop_count` 字段表示该对话中 stop hook 已经触发过多少次自动后续（从 0 开始）。默认上限是每个脚本 5 次自动后续，可通过 `loop_limit` 选项配置。把 `loop_limit` 设为 `null` 可去掉上限。同样的上限也适用于 `subagentStop` 的后续。

#### sessionStart

在创建新的 composer 对话时调用。这个 hook 以发出后不管（fire-and-forget）的方式运行；agent 循环不会等待它，也不会执行阻塞性响应。用它来设置会话专属的环境变量或注入额外上下文。

```json
// Input
{
  "session_id": "<unique session identifier>",
  "is_background_agent": true | false,
  "composer_mode": "agent" | "ask" | "edit"
}
```

```json
// Output
{
  "env": { "<key>": "<value>" },
  "additional_context": "<context to add to conversation>"
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `session_id` | string | 该会话的唯一标识（与 `conversation_id` 相同） |
| `is_background_agent` | boolean | 这是后台 agent 会话还是交互式会话 |
| `composer_mode` | string（可选） | composer 启动时的模式（例如 "agent"、"ask"、"edit"） |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `env` | object（可选） | 为该会话设置的环境变量。对后续所有 hook 执行可用 |
| `additional_context` | string（可选） | 加到对话初始系统上下文中的额外上下文 |

> [!NOTE]
>
> schema 也接受 `continue` 和 `user_message` 字段，但目前的调用方不执行它们。即使 `continue` 为 `false`，也不会阻止会话创建。

#### sessionEnd

在 composer 对话结束时调用。这是一个发出后不管的 hook，适合日志、分析或清理任务。响应会被记录，但不会被使用。

```json
// Input
{
  "session_id": "<unique session identifier>",
  "reason": "completed" | "aborted" | "error" | "window_close" | "user_close",
  "duration_ms": 45000,
  "is_background_agent": true | false,
  "final_status": "<status string>",
  "error_message": "<error details if reason is 'error'>"
}
```

```json
// Output
{
  // No output fields - fire and forget
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `session_id` | string | 正在结束的会话的唯一标识 |
| `reason` | string | 会话结束的方式："completed"、"aborted"、"error"、"window\_close" 或 "user\_close" |
| `duration_ms` | number | 会话总时长的毫秒数 |
| `is_background_agent` | boolean | 这是否是后台 agent 会话 |
| `final_status` | string | 会话的最终状态 |
| `error_message` | string（可选） | 当 reason 为 "error" 时的错误消息 |

#### preCompact

在上下文窗口压缩/摘要发生之前调用。这是一个观察型 hook，不能阻止或修改压缩行为。适合记录压缩何时发生，或通知用户。

```json
// Input
{
  "trigger": "auto" | "manual",
  "context_usage_percent": 85,
  "context_tokens": 120000,
  "context_window_size": 128000,
  "message_count": 45,
  "messages_to_compact": 30,
  "is_first_compaction": true | false
}
```

```json
// Output
{
  "user_message": "<message to show when compaction occurs>"
}
```

| 输入字段 | 类型 | 说明 |
|-------------|------|-------------|
| `trigger` | string | 触发压缩的原因："auto" 或 "manual" |
| `context_usage_percent` | number | 当前上下文窗口使用率百分比（0-100） |
| `context_tokens` | number | 当前上下文窗口的 token 数 |
| `context_window_size` | number | 上下文窗口的最大 token 数 |
| `message_count` | number | 对话中的消息数 |
| `messages_to_compact` | number | 将被摘要的消息数 |
| `is_first_compaction` | boolean | 这是否是该对话的首次压缩 |

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `user_message` | string（可选） | 压缩发生时展示给用户的消息 |

#### workspaceOpen

在 Grok Build 打开工作区时触发一次，之后每次工作区文件夹变化时再触发。窗口没有任何工作区文件夹时跳过。在 Grok Build 桌面应用和 Grok Build TUI 中都会运行。

```json
// Input
{
  "hook_event_name": "workspaceOpen",
  "cursor_version": "string",
  "workspace_roots": ["<absolute path>"],
  "user_email": "string | null"
}

// Output
{
  "pluginPaths": ["<absolute path>", "..."]
}
```

| 输出字段 | 类型 | 说明 |
|--------------|------|-------------|
| `pluginPaths` | string\[]（可选） | 为当前工作区加载的插件目录的绝对路径。 |

## 环境变量

hook 脚本执行时会收到环境变量：

| 变量 | 说明 | 是否总是存在 |
|----------|-------------|----------------|
| `CURSOR_PROJECT_DIR` | 工作区根目录 | 是 |
| `CURSOR_VERSION` | Grok Build 版本字符串 | 是 |
| `CURSOR_USER_EMAIL` | 已认证用户的邮箱 | 已登录时 |
| `CURSOR_TRANSCRIPT_PATH` | 对话转录文件的路径 | 启用转录时 |
| `CURSOR_CODE_REMOTE` | 在远程工作区运行时设为字符串 `"true"` | 远程工作区 |
| `CURSOR_PLUGIN_ROOT` | 提供该 hook 的插件的安装目录 | 插件 hooks |
| `CLAUDE_PROJECT_DIR` | 项目目录的别名（兼容 Claude） | 是 |

来自 `sessionStart` hooks 的会话级环境变量会被传给该会话内后续所有 hook 执行。

## 故障排查

**如何确认 hooks 已生效**

**Customize** 里有一个 Hooks 标签页，另有一个 Hooks 输出通道，可用于调试已配置和已执行的 hooks 并查看错误。

**如果 hooks 不工作**

* Grok Build 会监视 `hooks.json` 文件并在保存时重新加载。如果 hooks 仍未加载，重启 Grok Build。
* 检查相对路径对你的 hook 来源是否正确：
  * 对**项目 hooks**，路径相对于**项目根目录**（例如 `.cursor/hooks/script.sh`）
  * 对**用户 hooks**，路径相对于 `~/.cursor/`（例如 `./hooks/script.sh` 或 `hooks/script.sh`）

**退出码阻止**

command hooks 返回退出码 `2` 会阻止该操作（等同于返回 `permission: "deny"`）。为兼容起见，这与 Claude Code 的行为一致。
