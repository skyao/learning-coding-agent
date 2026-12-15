---
title: "无头模式与脚本"
linkTitle: "无头与脚本"
date: 2026-12-15
originalTitle: "Headless & scripting"
sourceUrl: "https://docs.grok.com/build/cli/headless-scripting"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：无头模式用 `grok -p "..."` 面向脚本、bot 等自动化任务，支持 `-m`、`-s`、`-r`、`-c`、`--cwd`、`--output-format`、`--always-approve`、`--no-alt-screen` 等参数，运行会保存为会话；自动化环境中可传 `--no-auto-update` 或在 `[cli]` 下设 `auto_update = false` 跳过更新检查。输出格式有 `plain`、`json`（结束时一个 JSON 对象）和 `streaming-json`（按行 JSON 事件流）。ACP 模式通过 `grok agent stdio` 以 JSON-RPC 在 stdin/stdout 上运行，示例展示 Node.js 客户端流程：`initialize`、按 `XAI_API_KEY` 或 `cached_token` 选择认证方式并 `authenticate`、`session/new`、`session/prompt`，assistant 文本以 `session/update` 的 `agent_message_chunk` 分块返回。

**保留理由**：补充无头模式完整参数、三种输出格式以及可直接参考的 ACP JSON-RPC 客户端交互与认证流程。

---

无头模式与脚本

## 无头模式

将无头模式（headless mode）用于脚本、机器人或其他面向机器的任务。

```bash
grok -p "Your prompt here"
```

常用参数：

| 参数                    | 作用                                                      |
| ----------------------- | --------------------------------------------------------- |
| `-p, --single <PROMPT>` | 发送一条提示词                                           |
| `-m, --model <MODEL>`   | 选择模型                                                  |
| `-s, --session-id <ID>` | 使用该 UUID 启动新会话                                    |
| `-r, --resume <ID>`     | 恢复已有会话                                              |
| `-c, --continue`        | 继续当前目录下最近的会话                                  |
| `--cwd <PATH>`          | 设置工作目录                                              |
| `--output-format <FMT>` | 选择 `plain`、`json` 或 `streaming-json`                  |
| `--always-approve`      | 自动批准工具执行                                          |
| `--no-alt-screen`       | 内联运行（不接管备用屏幕／全屏 TUI）                      |

**会话：**无头运行会保存为会话；参见[会话（Sessions）](https://docs.grok.com/build/features/sessions)。

**在 xai-grok-shell 中抑制更新：** 在脚本、CI 或其他自动化环境中使用无头模式（`-p`）或 ACP（`grok agent stdio`）时，传入 `--no-auto-update`（例如 `grok --no-auto-update -p "..."`）以跳过后台更新检查。你也可以在 `~/.grok/config.toml` 的 `[cli]` 节下设置 `auto_update = false` 来持久禁用这些检查。

## 输出格式

* `plain`：人类可读文本
* `json`：结束时一个 JSON 对象
* `streaming-json`：按行分隔的 JSON 事件

```bash
grok -p "List TODO comments" --output-format json
grok -p "Explain the architecture" --output-format streaming-json
```

流式 JSON 会在事件到达时增量发出。

## ACP

当你需要 IDE 或工具集成而不是终端会话时，使用 ACP。

```bash
grok agent stdio
```

这会在 stdin/stdout 上通过 JSON-RPC 将 Grok 作为 ACP 智能体运行。下面的示例假设 `grok` 已在本地完成身份验证，或已设置 `XAI_API_KEY`。`session/prompt` 返回完成元数据；助手文本本身以 `session/update` 分块（chunk）的形式到达。

```javascript
import { spawn } from "node:child_process";
import readline from "node:readline";
import process from "node:process";

const proc = spawn("grok", ["agent", "stdio"], { stdio: ["pipe", "pipe", "pipe"] });
const rl = readline.createInterface({ input: proc.stdout });
const pending = new Map();
let nextId = 1;
let text = "";

proc.stderr.on("data", chunk => process.stderr.write(chunk));

rl.on("line", line => {
  const message = JSON.parse(line);

  if (message.method === "session/update") {
    const update = message.params?.update;
    if (update?.sessionUpdate === "agent_message_chunk" && update.content?.text) {
      text += update.content.text;
    }
    return;
  }

  const pendingRequest = pending.get(message.id);
  if (!pendingRequest) return;

  pending.delete(message.id);
  if (message.error) {
    pendingRequest.reject(new Error(message.error.message ?? JSON.stringify(message.error)));
  } else {
    pendingRequest.resolve(message.result ?? {});
  }
});

function request(method, params, timeoutMs = 30000) {
  const id = nextId++;

  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      pending.delete(id);
      reject(new Error(`${method} timed out`));
    }, timeoutMs);

    pending.set(id, {
      resolve(result) {
        clearTimeout(timer);
        resolve(result);
      },
      reject(error) {
        clearTimeout(timer);
        reject(error);
      },
    });

    proc.stdin.write(JSON.stringify({ jsonrpc: "2.0", id, method, params }) + "\n");
  });
}

const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

try {
  const init = await request("initialize", {
    protocolVersion: 1,
    clientCapabilities: {
      fs: { readTextFile: true, writeTextFile: true },
      terminal: true,
    },
  });

  const authMethods = new Set((init.authMethods ?? []).map(method => method.id));
  const methodId =
    process.env.XAI_API_KEY && authMethods.has("xai.api_key")
      ? "xai.api_key"
      : authMethods.has("cached_token")
        ? "cached_token"
        : null;

  if (!methodId) {
    throw new Error("Run `grok login` first, or set XAI_API_KEY.");
  }

  await request("authenticate", { methodId, _meta: { headless: true } });

  const { sessionId } = await request("session/new", {
    cwd: process.cwd(),
    mcpServers: [],
  });

  const prompt = await request("session/prompt", {
    sessionId,
    prompt: [{ type: "text", text: "Say hello in one short sentence." }],
  });

  let lastLength = -1;
  let stableChecks = 0;
  while (stableChecks < 2) {
    await sleep(150);
    if (text.length === lastLength) {
      stableChecks += 1;
    } else {
      lastLength = text.length;
      stableChecks = 0;
    }
  }

  console.log(text.trim() || `No text returned (stopReason=${prompt.stopReason})`);
} finally {
  rl.close();
  proc.kill();
}
```
