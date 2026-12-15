---
title: "无头模式"
linkTitle: "CLI 无头模式"
date: 2026-12-14
originalTitle: "Headless mode"
sourceUrl: "https://antigravity.google/docs/cli/headless/"
altUrls: ["https://antigravity.google/docs/cli/headless.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：无头模式（print mode）通过 `-p`（别名 `--print`、`--prompt`）向智能体发送单个提示，输出响应后退出，响应走 `stdout`、诊断信息走 `stderr`。`--output-format` 支持 `text`、`json`、`stream-json`（NDJSON 的 `init`、`step_update`、`result` 事件），并可用 `--json-schema` 约束结构化输出。它支持用 `--continue`/`--conversation` 恢复上下文，也可用 `--input-format stream-json`（须配 `--output-format stream-json`）在单个进程中持续从 `stdin` 接收多轮提示。默认无交互审批，无法获得的审批会被软拒绝并继续运行，可用 `permissions.allow` 规则或 `--dangerously-skip-permissions` 预先授权，未知 `--model` 会以退出码 1 失败而非回退。

**保留理由**：提供了完整的输出格式字段、流式事件协议、stdin 多轮输入的校验与退出码规则，以及 CI 场景的权限、超时和模型固定语义。

---

无头模式

适用平台：Antigravity CLI

以非交互方式运行 Antigravity CLI，以编写智能体任务脚本、集成到 CI 流水线并捕获机器可读的输出。

无头模式（也称为打印模式）向智能体发送单个提示，流式输出或返回响应，然后退出。每当你需要在程序中而不是终端 UI 中获取智能体输出时，就可以使用它。

## 运行单个提示

使用 `-p`（或其别名 `--print` 和 `--prompt`）传入提示，以运行一次并退出：

```bash
agy -p "In one sentence, what is a git rebase?"
```

```text
A git rebase rewrites the commit history by transplanting a sequence of commits onto a new base commit, imposing a strictly linear progression of changes that eliminates arbitrary merge artifacts.
```

响应输出到 `stdout`。诊断信息——错误、认证提示、进度和权限通知——输出到 `stderr`。这种分离使捕获的响应保持干净：

```bash
# Capture only the model response; diagnostics still print to the terminal.
answer=$(agy -p "Name three popular version control systems, comma-separated.")
```

> **注意：** 无头模式使用你缓存的凭据。请先通过交互式 `agy` 会话认证一次。在没有终端（例如 CI）的非交互环境中，尚未认证的运行会以 `authentication required` 错误退出，而不是挂起。

## 输出格式

`--output-format` 标志控制 `stdout` 的形态。它接受三个值：

| 格式 | `stdout` 形态 | 用途 |
| --- | --- | --- |
| `text` | 响应文本（默认） | 人类可读的输出、快速脚本 |
| `json` | 完成时打印一个 JSON 对象 | 捕获结果及其元数据 |
| `stream-json` | 换行分隔的 JSON（NDJSON）事件 | 监控进度、工具和 token 使用量 |

### 文本

这是默认格式。响应文本直接输出到 `stdout`，没有任何包装：

```bash
agy -p "In one sentence, what does the command git bisect do?"
```

```text
Git bisect executes a binary search algorithm across a project's commit history to rapidly isolate the precise commit responsible for introducing a defect.
```

### JSON

设置 `--output-format json`，在运行完成后获得单个 JSON 封装。CLI 会将其打印在一行中；可通过管道传给 `jq` 美化打印：

```bash
agy -p "In one sentence, what is a git rebase?" --output-format json | jq
```

```json
{
  "conversation_id": "055a398f-db14-4c5f-abbb-1bf03f8120a7",
  "status": "SUCCESS",
  "response": "A git rebase rewrites the commit history by transplanting a sequence of commits onto a new base commit, imposing a strictly linear progression of changes that eliminates arbitrary merge artifacts.\n",
  "duration_seconds": 7.16,
  "num_turns": 1,
  "usage": {
    "input_tokens": 10415,
    "output_tokens": 657,
    "thinking_tokens": 616,
    "cache_read_tokens": 8113,
    "total_tokens": 11072
  }
}
```

封装包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `conversation_id` | string | 对话 ID，用于稍后恢复 |
| `status` | string | 终止状态（参阅[状态值](#status-values)） |
| `response` | string | 智能体的自由文本响应 |
| `error` | string | 错误消息；仅在失败时出现 |
| `duration_seconds` | number | 运行的实际耗时 |
| `num_turns` | number | 对话中的用户轮次数 |
| `structured_output` | object | 解析后的模式输出；仅在使用 `--json-schema` 时出现 |
| `json_schema` | object | 强制执行模式；仅在使用 `--json-schema` 时出现 |
| `usage` | object | token 计数：`input_tokens`、`output_tokens`、`thinking_tokens`、`cache_read_tokens`、`total_tokens` |

#### 使用模式的结构化输出

传入 `--json-schema` 将答案约束到某个模式（schema）。解析后的对象出现在 `structured_output` 中，而 `response` 保存序列化为字符串的相同负载：

```bash
agy -p "Parse the semantic version string v2.14.3 into an object with integer fields major, minor, and patch." \
  --output-format json \
  --json-schema '{"type":"object","properties":{"major":{"type":"integer"},"minor":{"type":"integer"},"patch":{"type":"integer"}},"required":["major","minor","patch"]}' | jq
```

```json
{
  "conversation_id": "4e502687-290c-4030-b908-5ed6c68fa5dc",
  "status": "SUCCESS",
  "response": "{\"major\":2,\"minor\":14,\"patch\":3}\n",
  "duration_seconds": 4.45,
  "num_turns": 1,
  "structured_output": { "major": 2, "minor": 14, "patch": 3 },
  "json_schema": {
    "type": "object",
    "properties": {
      "major": { "type": "integer" },
      "minor": { "type": "integer" },
      "patch": { "type": "integer" }
    },
    "required": ["major", "minor", "patch"]
  },
  "usage": { "input_tokens": 10522, "output_tokens": 354, "thinking_tokens": 329, "cache_read_tokens": 8112, "total_tokens": 10876 }
}
```

该标志接受模式字符串、`.json` 模式文件的路径或原始类型名称（`string`、`number`、`integer`、`boolean`）。从 `structured_output` 读取解析后的值：

```bash
agy -p "Parse the semantic version string v2.14.3 into an object with integer fields major, minor, and patch." \
  --output-format json \
  --json-schema '{"type":"object","properties":{"major":{"type":"integer"},"minor":{"type":"integer"},"patch":{"type":"integer"}},"required":["major","minor","patch"]}' \
  | jq '.structured_output'
```

### 流式 JSON

设置 `--output-format stream-json`，在运行进展时每行发出一个 JSON 对象（NDJSON）。使用此格式实时观察工具调用和 token 使用量。

```bash
agy -p "In one sentence, what is a git rebase?" --output-format stream-json
```

流以一个 `init` 事件开始，后跟任意数量的 `step_update` 事件，并以一个 `result` 事件结束（以下示例中 `cwd` 和 `tools` 数组已缩写）：

```json
{"event":"init","conversation_id":"c3b66b04-872b-4fbe-a3a4-058a026ef20a","init":{"cwd":"/home/user/project","tools":["ask_permission","run_command","write_to_file","..."],"permission_mode":"request-review"}}
{"event":"step_update","step_update":{"conversation_id":"c3b66b04-872b-4fbe-a3a4-058a026ef20a","step_index":0,"state":"DONE","step_type":"user_input"}}
{"event":"step_update","step_update":{"conversation_id":"c3b66b04-872b-4fbe-a3a4-058a026ef20a","step_index":3,"state":"DONE","step_type":"agent_response","text_delta":"Git rebase destructively rewrites a branch's commit history by systematically detaching its unique commits and sequentially reapplying them onto a new base commit.\n","duration_seconds":6.28,"usage":{"input_tokens":10302,"output_tokens":582,"thinking_tokens":551,"cache_read_tokens":8113,"total_tokens":10884}}}
{"event":"step_update","step_update":{"conversation_id":"c3b66b04-872b-4fbe-a3a4-058a026ef20a","step_index":4,"state":"DONE","step_type":"checkpoint","duration_seconds":0.53,"usage":{"input_tokens":116,"output_tokens":7,"thinking_tokens":0,"cache_read_tokens":0,"total_tokens":123}}}
{"event":"result","result":{"conversation_id":"c3b66b04-872b-4fbe-a3a4-058a026ef20a","status":"SUCCESS","response":"Git rebase destructively rewrites a branch's commit history by systematically detaching its unique commits and sequentially reapplying them onto a new base commit.\n","duration_seconds":6.88,"num_turns":1,"usage":{"input_tokens":10418,"output_tokens":589,"thinking_tokens":551,"cache_read_tokens":8113,"total_tokens":11007}}}
```

当响应以分块方式流式输出时，`agent_response` 步骤会在最终的 `DONE` 之前发出一个或多个携带部分 `text_delta` 片段的 `ACTIVE` 事件；与此例类似的短响应会在单个 `DONE` 中到达。

每一行都是一个事件对象，其 `event` 字段指明类型：

| `event` | 负载键 | 发出时机 |
| --- | --- | --- |
| `init` | `init` | 在流开始时发出一次 |
| `step_update` | `step_update` | 每次步骤转换或文本增量时发出 |
| `result` | `result` | 在结束时发出一次（与 `json` 形态相同） |

`init` 负载记录运行配置。`model` 和 `agent` 仅在使用 `--model` 或 `--agent` 设置时出现；`permission_mode` 默认为 `request-review`（在 `--dangerously-skip-permissions` 下为 `always-proceed`）：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `cwd` | string | 工作目录 |
| `tools` | string\[\] | 所有可用工具的名称 |
| `permission_mode` | string | 生效的权限模式 |
| `model` | string | 使用的模型，仅在覆盖时出现 |
| `agent` | string | 活动智能体，仅在覆盖时出现 |
| `json_schema` | object | 强制执行的模式，在使用 `--json-schema` 设置时出现 |

每个 `step_update` 负载描述一个步骤。观察到的 `step_type` 值包括 `user_input`、`agent_response`、`tool` 和 `checkpoint`；`state` 在步骤运行时为 `ACTIVE`，在完成时为 `DONE`：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `conversation_id` | string | 对话 ID |
| `step_index` | number | 步骤的从零开始的索引 |
| `state` | string | `ACTIVE` 或 `DONE` |
| `step_type` | string | 步骤类别，例如 `agent_response` 或 `tool` |
| `tool_name` | string | 规范工具名称，出现在工具步骤中 |
| `text_delta` | string | 增量响应文本 |
| `duration_seconds` | number | 步骤时长（已知时） |
| `usage` | object | 每步 token 使用量（已知时） |
| `tool_info` | object | 工具调用详情 |
| `subagent_info` | object | 子智能体调用详情 |

#### 流中的工具调用

在工具步骤中，`tool_info` 携带调用及其结果。这是一个执行了 `echo hello_headless_demo` 的运行中的真实工具步骤：

```json
{"event":"step_update","step_update":{"conversation_id":"edb1c8c1-50ba-4f3f-87eb-412d0e9d47c3","step_index":4,"state":"DONE","step_type":"tool","tool_name":"run_command","duration_seconds":0.07,"tool_info":{"name":"run_command","parameters":{"CommandLine":"echo hello_headless_demo"},"output":"hello_headless_demo\r\n"}}}
```

`tool_info` 包含 `name`、`parameters`、`output`，以及——当工具失败时——一个包含 `type` 和 `message` 的 `error` 对象。产生子智能体的步骤则携带 `subagent_info`，在 `subagents` 下列出每个子智能体（包含 `type_name`、`role`、`conversation_id`、`log_uri` 和 `workspace_uris`）。

#### 流中的结构化输出

使用 `--json-schema` 时，模式应用于终止性的 `result` 事件，该事件携带与 `json` 封装相同的 `structured_output` 和 `json_schema` 字段。

## 使用 jq 解析输出

`stdout` 是机器可读的，因此可以用 `jq` 提取所需内容。

从 JSON 运行中获取响应文本：

```bash
agy -p "Name three popular version control systems, comma-separated." --output-format json | jq -r '.response'
```

```text
Git, Subversion, Mercurial.
```

在流式文本到达时拼接：

```bash
agy -p "Explain what a merge conflict is in two sentences." --output-format stream-json \
  | jq -j 'select(.event=="step_update") | .step_update.text_delta // empty'
```

从终止性的 `result` 事件读取 token 使用量：

```bash
agy -p "In one sentence, what is a git rebase?" --output-format stream-json \
  | jq 'select(.event=="result") | .result.usage'
```

> **提示：** 拼接 `text_delta` 片段时使用 `jq -j`（连接输出），这样 `jq` 就不会在片段之间插入换行。

## 继续对话

无头运行默认是无状态的。使用 `--continue`（`-c`）恢复最近一次对话，或使用 `--conversation` 加上先前运行的 `conversation_id` 恢复上下文：

```bash
# Continue the most recent conversation.
agy -p "Now explain your previous answer in more detail" --continue

# Resume a specific conversation by ID.
agy -p "Summarize what we discussed" --conversation 055a398f-db14-4c5f-abbb-1bf03f8120a7
```

这些操作各自都会启动一个新进程。要在单个进程内运行多轮，请参阅[从 stdin 流式输入提示](#stream-prompts-from-stdin)。

## 从 stdin 流式输入提示

使用 `--input-format stream-json` 维持单个持续的对话进程，通过标准输入（stdin）逐个喂入提示。每个提示执行完整的一轮，并发出自己的 `result` 事件。

这种方法非常适合根据先前答案动态确定下一个提示的应用程序。由于进程只启动一次，后续轮次会跳过启动开销并复用已预热的对话。这使得它比使用 `--continue` 反复运行命令显著更快。

> **注意：** `--input-format stream-json` 需要 `--output-format stream-json`。在流式会话中，CLI 每轮发出一个 `result` 事件。

### 发送提示

每行向 `stdin` 写入一个 JSON 对象。`event` 键指定消息类型（与输出流格式匹配）。提示表示为带有 `message` 的 `user` 事件：

```json
{ "event": "user", "message": { "content": "Reply with exactly the word: apple. Nothing else." } }
```

你可以将多个提示通过管道传入单个会话：

```bash
printf '%s\n' \
  '{"event":"user","message":{"content":"Reply with exactly the word: apple. Nothing else."}}' \
  '{"event":"user","message":{"content":"What word did I ask you to reply with in my previous message? Answer with just that word."}}' \
  | agy --input-format stream-json --output-format stream-json
```

`content` 字段接受标准字符串或文本块列表。以下两种格式等价：

```json
{ "event": "user", "message": { "content": "Reply with exactly: banana" } }
{ "event": "user", "message": { "content": [{ "type": "text", "text": "Reply with exactly: banana" }] } }
```

`text` 是唯一支持的块类型。提交任何其他块类型都会以错误消息结束会话，而不是静默丢弃该块。这确保智能体绝不会回答你没有明确发送的提示。

### 读取结果

输出流的工作方式如下：

1.  以单个 `init` 事件开始。
2.  为活动轮次发出一系列 `step_update` 事件。
3.  以最终的 `result` 事件结束该轮。

这个示例展示了上一节中双提示 Bash 命令的输出（`init` 负载已缩写）：

```json
{"event":"init","conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","init":{"cwd":"/home/user/project","tools":["ask_permission","run_command","write_to_file","..."],"permission_mode":"request-review"}}
{"event":"step_update","step_update":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","step_index":0,"state":"DONE","step_type":"user_input"}}
{"event":"step_update","step_update":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","step_index":2,"state":"ACTIVE","step_type":"agent_response","text_delta":"apple"}}
{"event":"step_update","step_update":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","step_index":2,"state":"DONE","step_type":"agent_response","text_delta":"\n","duration_seconds":1.169607627,"usage":{"input_tokens":30384,"output_tokens":4,"thinking_tokens":0,"cache_read_tokens":0,"total_tokens":30388}}}
{"event":"result","result":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","status":"SUCCESS","response":"apple\n","duration_seconds":1.427806958,"num_turns":1,"usage":{"input_tokens":30384,"output_tokens":4,"thinking_tokens":0,"cache_read_tokens":0,"total_tokens":30388}}}
{"event":"step_update","step_update":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","step_index":3,"state":"DONE","step_type":"user_input"}}
{"event":"step_update","step_update":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","step_index":4,"state":"DONE","step_type":"agent_response","text_delta":"apple\n","duration_seconds":0.895679386,"usage":{"input_tokens":278,"output_tokens":4,"thinking_tokens":0,"cache_read_tokens":30214,"total_tokens":282}}}
{"event":"result","result":{"conversation_id":"9ec58bfd-4d67-4f5e-83a5-9d907e9c6b1f","status":"SUCCESS","response":"apple\n","duration_seconds":2.548755756,"num_turns":2,"usage":{"input_tokens":30662,"output_tokens":8,"thinking_tokens":0,"cache_read_tokens":30214,"total_tokens":30670}}}
```

第二轮根据第一轮的上下文回答 `apple`。请注意，单个 `conversation_id` 跟踪整个会话，并且 `init` 只发送一次。

解析 result 对象时请记住，响应文本仅适用于当前轮次，而元数据计数器跟踪整个会话的累计值：

| 字段 | 范围 |
| --- | --- |
| `response` | 发出它的那一轮 |
| `num_turns` | 在整个会话中累计 |
| `usage` | 在整个会话中累计 |
| `duration_seconds` | 在整个会话中累计 |

要过滤并仅查看最终响应，可以将输出通过管道传给 `jq`：

```bash
printf '%s\n' \
  '{"event":"user","message":{"content":"Reply with exactly: one"}}' \
  '{"event":"user","message":{"content":"Reply with exactly: two"}}' \
  | agy --input-format stream-json --output-format stream-json \
  | jq -r 'select(.event=="result") | "\(.result.num_turns): \(.result.response)"'
```

```text
1: one

2: two
```

### 以编程方式驱动会话

你可以不在开始时就传入所有提示，而是在脚本中保持 `stdin` 管道打开。这样你的应用程序可以在提交下一个提示之前评估模型的答案。

> **提示：** 你可以逐行读取 `stdout`，并根据 `event` 字段分派逻辑。等到收到当前提示的 `result` 事件后，再写入下一个提示。

例如：

```python
import json
import subprocess

proc = subprocess.Popen(
    ["agy", "--input-format", "stream-json", "--output-format", "stream-json"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    text=True,
    bufsize=1,
)

def ask(prompt):
    """Send one prompt and return the response for that turn."""
    message = {"event": "user", "message": {"content": prompt}}
    proc.stdin.write(json.dumps(message) + "\n")
    proc.stdin.flush()
    for line in proc.stdout:
        event = json.loads(line)
        if event["event"] == "result":
            return event["result"]["response"]

first = ask("Name one popular version control system. Answer with one word.")
print(ask(f"Name a competitor to {first.strip()}. Answer with one word."))

proc.stdin.close()
proc.wait()
```

### 结束会话

要优雅地关闭会话，请关闭 `stdin`。输入管道关闭且当前轮次完成后，进程退出。如果应用程序写入最后一个提示后立即关闭管道，它仍然会在进程终止前收到最终的 `result`。

正常会话以 `0` 退出，这与标准无头模式行为一致。

### 不支持的消息

为防止不可预测的行为，CLI 会校验输入。如果遇到格式错误或不支持的消息，它会按下表所述响应：

| 输入 | 结果 | 退出 |
| --- | --- | --- |
| 无法识别的 `event` 名称 | 跳过：向 `stderr` 记录警告 | — |
| `control_request` 或 `control_response` 事件 | `ERROR` 结果，会话结束 | `2` |
| 由 CLI 处理的斜杠命令，如 `/model` | `ERROR` 结果，会话结束 | `2` |
| 缺少 `event` 字段的消息 | `ERROR` 结果，会话结束 | `1` |
| 无效的 JSON 行 | `ERROR` 结果，会话结束 | `1` |
| 除 `text` 以外的内容块类型 | `ERROR` 结果，会话结束 | `1` |

无法识别的 `event` 名称会被安全跳过并记录警告。这确保针对较新版本流协议构建的应用程序在较旧 CLI 版本上运行时不会崩溃：

```text
warning: ignoring unsupported stream input message event "future_thing"
```

对于所有其他错误，会话会立即终止。先前完成的轮次保留其 `result` 事件，但格式错误的输入行会中止会话的剩余部分。

CLI 可以直接响应的斜杠命令（例如 `/model` 和 `/usage`）会产生文本报告，而不是标准事件流。流式会话不能使用这些类型的斜杠命令。例如：

```json
{ "event": "result", "result": { "conversation_id": "4fae3a70-409d-42a4-86ea-9de206a49ff4", "status": "ERROR", "response": "", "error": "/model is answered by the CLI itself and is unavailable with --input-format stream-json; run it as its own --print /model invocation", "duration_seconds": 0, "num_turns": 0, "usage": { "input_tokens": 0, "output_tokens": 0, "thinking_tokens": 0, "cache_read_tokens": 0, "total_tokens": 0 } } }
```

### 常见错误

| 错误 | 失败原因 | 修复方式 |
| --- | --- | --- |
| **与 `--output-format json` 或 `text` 配对** | 这些格式只在进程退出时发出单个输出封装，导致除最后一轮外的每一轮都会丢失。 | 在此输入模式下始终使用 `--output-format stream-json`。 |
| **使用 `-p` 标志传入提示** | 流式模式只监听 `stdin` 上的提示。通过命令行标志传入的任何提示都会被丢弃。 | 改为将提示作为 `user` 消息发送到 `stdin`。 |
| **将 `/model` 或 `/usage` 发送到流中** | CLI 在事件流之外内部处理这些命令，从而破坏 JSON 流。 | 将 `agy -p /model` 作为完全独立、单独的命令运行。 |
| **将 `num_turns` 视为每轮计数** | 元数据计数器（如轮次数、时长和使用量）跟踪整个累计会话，而不仅是活动轮次。 | 使用 `response` 字段获取当前轮次的文本。 |
| **在读取 `stdout` 之前等待进程退出** | 会话会无限期保持打开，直到 `stdin` 关闭。如果你的脚本等待退出信号，它就会挂起。 | 在事件到达时逐行读取，并在完成后手动关闭 `stdin`。 |

## 选择模型、推理强度或智能体

列出可用的模型 slug，然后为本次运行固定一个：

```bash
agy models
```

```plaintext
gemini-4-neon-xhigh           Gemini 4 Neon (XHigh)
gemini-4-neon-high            Gemini 4 Neon (High)
gemini-4-neon-medium          Gemini 4 Neon (Medium)
gemini-4-neon-low             Gemini 4 Neon (Low)
gemini-4-carbon-high          Gemini 4 Carbon (High)
gemini-4-carbon-medium        Gemini 4 Carbon (Medium)
gemini-4-carbon-low           Gemini 4 Carbon (Low)
gemini-4-hydrogen-xhigh       Gemini 4 Hydrogen (XHigh)
gemini-4-hydrogen-high        Gemini 4 Hydrogen (High)
gemini-4-hydrogen-medium      Gemini 4 Hydrogen (Medium)
gemini-4-hydrogen-low         Gemini 4 Hydrogen (Low)
gemini-pro-orchestrator-neon  Orchestrator (Neon)
gemini-pro-orchestrator       Orchestrator (Carbon)
gemini-4-argon-high           Gemini 4 Argon (High)
gemini-4-argon-medium         Gemini 4 Argon (Medium)
gemini-3.8-flash-high         Gemini 3.8 Flash (High)
gemini-3.8-flash-medium       Gemini 3.8 Flash (Medium)
gemini-3.7-flash-high         Gemini 3.7 Flash (High)
gemini-3.7-flash-medium       Gemini 3.7 Flash (Medium)
gemini-3.6-flash-high         Gemini 3.6 Flash (High)
gemini-3.6-flash-medium       Gemini 3.6 Flash (Medium)
gemini-3.1-pro-high           Gemini 3.1 Pro (High)
...
```

```bash
# Pin a model by slug.
agy -p "Reverse the string antigravity." --model gemini-4-hydrogen-medium

# Set reasoning effort (low, medium, high, xhigh, or max, depending on the model).
agy -p "Outline a plan to add caching to this service." --effort high

# Select an agent (list them with `agy agents`).
agy -p "Review this function for edge cases." --agent <agent-name>
```

与交互式 UI 不同，当 `--model` 指定未知模型时，无头模式不会静默回退。它会以非零状态和 `ERROR` 状态退出，因此固定模型的流水线会明确失败，而不是运行错误的模型。

## 无头模式中的权限

无头模式中没有交互式提示，因此通常需要确认的工具由策略处理。

默认情况下，CLI 遵循你设置中的执行模式和权限模式。自 `v1.5.7` 起，如果未设置 `agentMode`，`agy -p` 在 `auto` 模式可用的地方以 `auto` 模式运行，否则以 `default` 模式运行；在 CI 流水线中传入 `--mode` 或设置 `agentMode` 可固定模式。在 `default` 模式下，shell 命令等操作默认设为 **Ask**（询问）；在 `auto` 模式下，工作区文件编辑、工作区外文件读取（`v1.5.14+`）以及沙箱内或安全、可逆的命令会自动运行，而工作区外文件写入和高风险或不可逆的操作仍然需要批准。任何需要批准但在无头模式下无法获得的工具操作都会被软拒绝（soft-denied）：运行继续、以 `0` 退出，并向 `stderr` 打印一条通知，说明工具名称以及如何允许它。

要提前授予工具权限，请在 `~/.gemini/antigravity-cli/settings.json` 的 `permissions.allow` 下添加 `action(target)` 规则：

```json
{
  "permissions": {
    "allow": [
      "command(git)",
      "command(regex:npm run (build|lint|test))",
      "write_file(/tmp/build-output)"
    ]
  }
}
```

要为一次运行自动批准所有工具，请传入 `--dangerously-skip-permissions`：

```bash
agy -p "Run the test suite and report failures" --dangerously-skip-permissions
```

> **警告：** `--dangerously-skip-permissions` 会批准所有工具调用，包括文件写入和命令执行。除非你完全信任提示和环境，否则优先使用作用域受限的 `permissions.allow` 规则。完整规则语法请参阅[权限](https://antigravity.google/docs/permissions?tab=cli)。

## 处理退出码和错误

成功的运行以 `0` 退出。未能产生响应的运行以非零状态退出，并将原因写入 `stderr`。在 `json` 和 `stream-json` 模式下，失败还会出现在 `status` 和 `error` 字段中。

例如，固定一个未知模型会以 `1` 退出并返回错误封装：

```bash
agy -p "hi" --model does-not-exist-model --output-format json; echo "exit=$?"
```

```json
{"conversation_id":"","status":"ERROR","response":"","error":"invalid model selection (--model \"does-not-exist-model\" --effort \"\"): model does-not-exist-model is not recognized as a known model or custom model in settings\nAvailable models:\n  Gemini 3.6 Flash (High)\n  ...","duration_seconds":0,"num_turns":0,"usage":{"input_tokens":0,"output_tokens":0,"thinking_tokens":0,"cache_read_tokens":0,"total_tokens":0}}
```

```text
exit=1
```

`status` 字段报告运行的终止状态：

| 状态 | 含义 |
| --- | --- |
| `SUCCESS` | 运行完成并产生了响应 |
| `ERROR` | 运行因错误结束 |
| `CANCELED` | 运行被取消 |
| `INTERRUPTED` | 运行被中断（例如 `SIGINT`） |
| `INVALID` | 运行进入无效状态 |
| `WAITING` | 运行在等待输入时结束 |
| `RUNNING` | 运行未达到终止状态 |

默认情况下，运行没有时间限制，会一直等待直到该轮完成。使用 `--print-timeout` 设置限制：

```bash
agy -p "Summarize the design tradeoffs of optimistic locking." --print-timeout 15m
```

## 标志参考

| 标志 | 默认值 | 描述 |
| --- | --- | --- |
| `-p`, `--print`, `--prompt` | — | 非交互地运行单个提示并打印响应 |
| `--output-format` | `text` | 输出格式：`text`、`json` 或 `stream-json` |
| `--input-format` | `text` | 输入格式：`text` 或 `stream-json`；从 stdin 读取提示 |
| `--json-schema` | — | 强制执行结构化输出的模式字符串或文件路径 |
| `--model` | — | 本次运行的模型 slug（参阅 `agy models`） |
| `--effort` | — | [推理强度](https://antigravity.google/docs/cli/commands/effort)：`low`、`medium`、`high`、`xhigh` 或 `max`（取决于模型） |
| `--agent` | — | 本次运行的智能体（参阅 `agy agents`） |
| `--continue`, `-c` | `false` | 继续最近一次对话 |
| `--conversation` | — | 按 ID 恢复对话 |
| `--dangerously-skip-permissions` | `false` | 自动批准所有工具权限请求 |
| `--print-timeout` | `0s` | 等待响应的最长时间（`0s` 表示无限制） |
| `--sandbox` | `false` | 在启用终端沙箱限制的情况下运行 |

## 示例：在 CI 中运行智能体

出错时让作业失败并保存响应：

```bash
#!/usr/bin/env bash
set -euo pipefail

result=$(agy -p "Name three popular version control systems, comma-separated." \
  --output-format json \
  --print-timeout 10m)

status=$(echo "$result" | jq -r '.status')
if [[ "$status" != "SUCCESS" ]]; then
  echo "Agent run failed: $(echo "$result" | jq -r '.error')" >&2
  exit 1
fi

echo "$result" | jq -r '.response' > result.txt
```

## 后续步骤

探索以下指南，进一步了解 CLI 能力：

*   **[提示与交互](https://antigravity.google/docs/cli/prompting)**：为智能体编写有效的提示。
*   **[权限](https://antigravity.google/docs/permissions?tab=cli)**：配置允许、拒绝和询问规则。
*   **[后台任务与子智能体](https://antigravity.google/docs/subagents?tab=cli)**：将工作委派给专门的智能体。
*   **[参考](https://antigravity.google/docs/cli/reference)**：完整的命令和标志参考。
