---
title: "Pi 文档：RPC 模式"
linkTitle: "RPC 模式"
date: 2026-11-04
originalTitle: "RPC Mode"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc.md"
altUrls: ["https://docs.pi.dev/latest/rpc"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [产品形态]
products: [pi]
updatedAt: "提交 b2cb629237（2026-11-04）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/rpc.md；文档站 docs.pi.dev/latest/rpc 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：RPC 模式让 Pi 作为长驻子进程运行，通过 stdin/stdout 上的 JSON 记录（JSONL）控制，用于跨语言集成、进程隔离、IDE 和自定义界面，启动方式为 `pi --mode rpc --no-session`。协议有四类记录：stdin 命令、stdout 的 `response`、会话事件、双向的扩展 UI 记录；命令可带可选字符串 `id`，响应会重复该 `id`。帧格式要求每条记录一个完整 JSON 对象并以 LF 结尾，不能用会把 `U+2028`/`U+2029` 当分隔符的读行器（如 Node.js `readline`）；`prompt` 响应成功只表示提示被接受、排队或已处理，要等 `agent_settled` 才表示 Pi 不会再自动继续。文档还说明了错误响应、关闭流程（关闭 stdin 或 SIGTERM/SIGHUP 触发有序关闭，第二个信号立即退出）、一个 Python 最小客户端，以及对进程内集成建议改用 SDK。

**保留理由**：给出 Pi 作为子进程被外部程序驱动的协议细节（帧、关联、生命周期、关闭），是理解 Pi 与 SDK 两条嵌入路径差异的一手依据。

---

RPC 模式

RPC 模式把 Pi 作为长驻子进程运行，通过 stdin 和 stdout 上的 JSON 记录进行控制。它适用于语言无关的集成、进程隔离、IDE 和自定义用户界面。

对于进程内的 Node.js 或 Bun 集成，优先使用 [SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)。对于基于子进程的 TypeScript 集成，优先使用导出的 `RpcClient`，它会启动 Pi、关联响应、提供带类型的命令方法，并把事件投递给监听器。

| 接口 | 进程边界 | 控制模型 | 最适合 |
|---|---|---|---|
| [SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md) | 进程内 | 直接的 TypeScript 方法与事件 | 需要完整 API 访问的 Node.js 或 Bun 宿主 |
| RPC | 子进程 | JSONL 命令、响应与事件 | 其他语言、隔离进程、IDE 或自定义客户端 |

## 启动 RPC 模式

```bash
pi --mode rpc --no-session
```

常规 CLI 选项仍可选择工作目录、模型、工具、资源和会话行为。常见选择包括 `--provider`、`--model`、`--name`、`--no-session` 和 `--session-dir`。完整且与版本相关的接口见 [命令行](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md)；对已安装版本而言，`pi --help` 才是权威。

RPC 模式不接受 `@file` 形式的提示参数。请改用 [`prompt`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md#prompt) 命令发送提示。

## 协议记录

协议有四类记录：

| 方向 | 记录 | 用途 |
|---|---|---|
| stdin | 命令 | 要求 Pi 发送提示、检查状态、修改配置或管理会话 |
| stdout | `response` | 报告某条命令是否成功，并返回该命令的数据 |
| stdout | 会话事件 | 流式传输运行、消息、工具、队列、压缩和重试活动 |
| 双向 | 扩展 UI 记录 | 在 Pi 与客户端之间转发受支持的扩展交互 |

规范的记录定义见 [RPC 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md)、[JSON 事件流](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/json.md) 和 [RPC 扩展 UI](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-extension-ui.md)。

### 关联命令与响应

每条命令都接受一个可选字符串 `id`。对应的响应会重复该 `id`：

```json
{"id":"req-1","type":"get_state"}
{"id":"req-1","type":"response","command":"get_state","success":true,"data":{"...":"..."}}
```

当可能有多条命令同时处于未完成状态时，请使用唯一的 ID。命令处理是异步的，因此客户端应按 ID 而不是响应顺序来关联。

会话事件通常没有命令 ID，因为它们描述的是会话活动。`bash_execution_update` 是例外：当发起它的 [`bash`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md#bash) 命令带有 ID 时，它的输出事件会重复该 ID。

`extension_ui_response` 使用其 `extension_ui_request` 提供的 ID。它不会产生常规的命令响应。

## 分帧

RPC 使用严格的 JSONL 分帧。每条记录写一个完整的 JSON 对象，并以 LF（`\n`）结束。以字节流或 UTF-8 流读取 stdout，并且只在 LF 处切分记录。为接受 CRLF 输入，可去掉前面可选的回车符。

不要使用会把 Unicode 行分隔符或段落分隔符当作记录边界的通用读行器。特别是 Node.js 的 `readline` 还会在 `U+2028` 和 `U+2029` 处切分，而这两个字符在 JSON 字符串内部是合法的。

持续读取 stdout。Pi 会遵守 stdout 背压，但停止读取的客户端可能让进程停滞。写入命令时遵守 stdin 背压。stdout 保留给协议记录；诊断信息和应用程序日志写入 stderr。

## 运行生命周期

`prompt` 响应成功只表示提示已被接受、排队或处理，并不表示模型工作已经完成：

```json
{"id":"req-2","type":"prompt","message":"Review this repository"}
{"id":"req-2","type":"response","command":"prompt","success":true,"data":{"disposition":"started"}}
```

`data.disposition` 报告该提示发生了什么。如果它是 `"handled"`，则这条提示没有启动运行，因此不要等待 `agent_settled`。所有取值见 [RPC 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md#prompt)。

在该响应之后继续消费[事件](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/json.md)。`agent_end` 标记一次底层 agent 运行的结束，但之后仍可能接着发生重试、溢出恢复、压缩、steer 或 follow-up 工作。当客户端需要知道 Pi 不会自动继续时，请等待 `agent_settled`。

在发送提示之前订阅，以免错过很快完成的运行。`RpcClient.promptAndWait()` 会在内部这样做。如果使用分散的 `RpcClient` 调用，请在 `prompt()` 之前安装事件监听器，并且只在运行处于活动状态时调用 `waitForIdle()`。

## 错误

失败的命令返回一个 `success: false` 的响应：

```json
{"id":"req-3","type":"response","command":"set_model","success":false,"error":"Model not found: invalid/model"}
```

格式错误的 JSON 会产生一个不带请求 ID 的 parse 响应：

```json
{"type":"response","command":"parse","success":false,"error":"Failed to parse command: Unexpected token..."}
```

成功响应只覆盖命令处理。提示被接受之后的提供方失败和中止会出现在消息与事件流中。

客户端还必须处理子进程启动失败、意外退出、stderr 诊断、取消以及自身的超时。不要把 stderr 当作协议数据解析。

## 关闭

关闭子进程的 stdin 以请求有序关闭。Pi 会释放活动运行时，并等待待完成的工作结束后再退出，因此在杀掉它之前要留出退出的时间。客户端仍应处理进程信号和意外退出。

SIGTERM 和 SIGHUP 也会启动有序关闭。一旦关闭开始——无论是通过 stdin EOF 还是信号——stdin EOF 或单个信号都不会中断它；第二个信号会立即退出。同时关闭 stdin 并发送 SIGTERM 是安全的。

扩展也可以用 `ctx.shutdown()` 请求关闭。如果会话空闲且没有正在处理的命令，Pi 会立即关闭。否则，它会在当前命令结束（对于 `prompt`，是提示落定）或活动运行发出 `agent_settled` 后关闭。（在扩展发起的压缩运行期间发出的请求，会等到下一条命令或下一次运行结束。）

## 最小客户端

这个 Python 示例使用二进制管道读取器，它只在 LF 处切分，不把 Unicode 分隔符当作协议边界：

```python
import json
import subprocess

process = subprocess.Popen(
    ["pi", "--mode", "rpc", "--no-session"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
)

assert process.stdin is not None
assert process.stdout is not None

command = {"id": "prompt-1", "type": "prompt", "message": "Hello"}
process.stdin.write(json.dumps(command).encode("utf-8") + b"\n")
process.stdin.flush()

while line := process.stdout.readline():
    record = json.loads(line)
    if record.get("type") == "message_update":
        update = record["assistantMessageEvent"]
        if update["type"] == "text_delta":
            print(update["delta"], end="", flush=True)
    elif record.get("type") == "agent_settled":
        print()
        break

process.stdin.close()
process.wait()
```

对于持续维护的 TypeScript 客户端，请使用经过检查的 [RPC 客户端示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/rpc-client.ts)。它需要已构建的 Pi CLI，因为仓库中的示例指向 `dist/cli.js`。

## 参考

- [RPC 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md)：所有 stdin 命令与响应
- [JSON 事件流](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/json.md)：共享的 stdout 会话事件与流式重建
- [RPC 扩展 UI](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-extension-ui.md)：对话框、通知、响应和限制
- [消息类型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)：响应和事件使用的消息与内容块
- [会话文件格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)：会话命令返回的条目
- [`rpc-types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-types.ts)：导出的 TypeScript 协议定义
- [`RpcClient`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-client.ts)：子进程客户端实现

## 已移动的参考锚点

原先在本页的详细参考现已拆分为专门页面。这些锚点用于保留现有链接。

<a id="prompt"></a>
<a id="steer"></a>
<a id="follow_up"></a>
<a id="abort"></a>
<a id="clear_queue"></a>
<a id="new_session"></a>
<a id="get_state"></a>
<a id="get_messages"></a>
<a id="set_model"></a>
<a id="cycle_model"></a>
<a id="get_available_models"></a>
<a id="set_thinking_level"></a>
<a id="cycle_thinking_level"></a>
<a id="get_available_thinking_levels"></a>
<a id="set_steering_mode"></a>
<a id="set_follow_up_mode"></a>
<a id="compact"></a>
<a id="set_auto_compaction"></a>
<a id="set_auto_retry"></a>
<a id="abort_retry"></a>
<a id="bash"></a>
<a id="abort_bash"></a>
<a id="get_session_stats"></a>
<a id="export_html"></a>
<a id="switch_session"></a>
<a id="fork"></a>
<a id="clone"></a>
<a id="get_fork_messages"></a>
<a id="get_entries"></a>
<a id="get_tree"></a>
<a id="get_last_assistant_text"></a>
<a id="set_session_name"></a>
<a id="get_commands"></a>

命令详情已移到 [RPC 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-commands.md)。

<a id="message_update-streaming"></a>
<a id="bash_execution_update"></a>
<a id="compaction_start--compaction_end"></a>
<a id="summarization_retry_scheduled--summarization_retry_attempt_start--summarization_retry_finished"></a>

事件详情已移到 [JSON 事件流](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/json.md)。

<a id="extension-ui-protocol"></a>

扩展交互详情已移到 [RPC 扩展 UI](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc-extension-ui.md)。
