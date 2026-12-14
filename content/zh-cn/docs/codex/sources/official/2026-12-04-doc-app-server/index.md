---
title: "Codex 文档：App Server"
linkTitle: "App Server"
date: 2026-12-04
originalTitle: "Codex App Server"
sourceUrl: "https://learn.chatgpt.com/docs/app-server"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 扩展机制, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex app-server 是 Codex 驱动富客户端（如 VS Code 扩展）的接口，用于在自有产品中深度集成认证、会话历史、审批和流式 agent 事件，实现开源；自动化任务和 CI 则应使用 Codex SDK。协议与 MCP 类似，采用双向 JSON-RPC 2.0，传输支持 `stdio`（默认）、WebSocket（实验性、不受支持）和 Unix socket，请求队列满时返回错误码 `-32001`。核心概念为 Thread、Turn、Item，生命周期是 `initialize`、`initialized`，再 `thread/start`、`turn/start`，之后读取通知直至 `turn/completed`。页面逐项列出 thread、turn、review、命令执行、文件系统、审批、skills、apps 等 API，以及远程 TUI（`codex --remote`）和远程 Code Mode host 的连接方式。

**保留理由**：官方对 Codex 客户端与 agent 核心之间协议的一手参考，包含线程、回合、条目模型和审批事件流，是理解 harness 对外接口的依据。

---

Codex App Server

Codex app-server 是 Codex 用来驱动富客户端（例如 Codex VS Code 扩展）的接口。当你想在自己的产品内部做深度集成时可以使用它：认证、会话历史、审批，以及流式 agent 事件。app-server 的实现在 Codex GitHub 仓库（[openai/codex/codex-rs/app-server](https://github.com/openai/codex/tree/main/codex-rs/app-server)）中开源。开源 Codex 组件的完整列表见[开源](https://learn.chatgpt.com/docs/open-source)页面。

如果你是在自动化任务或在 CI 中运行 Codex，请改用 [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk)。

## 连接 CLI 终端界面

远程终端界面（terminal UI）模式让你在一台机器上运行 app-server、从另一台机器连接 Codex CLI 终端界面。先启动一个 WebSocket 监听：
```bash
codex app-server --listen ws://127.0.0.1:4500
```

然后连接终端界面：
```bash
codex --remote ws://127.0.0.1:4500
```

对于非本地连接，配置 WebSocket 认证，并把连接置于 TLS 之后。把 bearer token 存进环境变量，传递其名称，而不是把 token 放在命令行上：
```bash
export CODEX_REMOTE_TOKEN="$(cat "$HOME/.codex/app-server-token")"
codex --remote wss://remote-host:4500 \
  --remote-auth-token-env CODEX_REMOTE_TOKEN
```

`--remote` 选项接受 `ws://`、`wss://`、`unix://` 和 `unix://PATH` 端点。纯 WebSocket 只用于 localhost 或 SSH 端口转发连接。

## 连接远程 Code Mode 主机

默认情况下，app-server 会启动一个本地 Code Mode 主机（Code Mode host）。要在同一个 app-server 进程中跨线程共享一个远程主机，把该远程主机的 HTTP/2 gRPC 端点传给 `--code-mode-host`。
```bash
codex app-server --code-mode-host https://code-mode.example.com
```

远程主机使用 HTTPS，以保护工具参数和结果。只在环回地址上或通过安全隧道使用 HTTP。URL 接受主机名和可选端口。不要包含凭据、路径、查询字符串和片段。用 `--listen` 配置从客户端到 app-server 的另一条连接。

## 协议

与 [MCP](https://modelcontextprotocol.io/) 一样，`codex app-server` 使用 JSON-RPC 2.0 消息支持双向通信（在传输线上省略 `"jsonrpc":"2.0"` 头）。

支持的传输方式：

- `stdio`（`--listen stdio://`，默认）：换行分隔的 JSON（JSONL）。
- `websocket`（`--listen ws://IP:PORT`，实验性且不受支持）：每个 WebSocket 文本帧一条 JSON-RPC 消息。
- Unix socket（`--listen unix://` 或 `--listen unix://PATH`：基于 Codex 默认的 app-server 控制 socket 或自定义 Unix socket 路径的 WebSocket 连接，使用标准的 HTTP Upgrade 握手。
- `off`（`--listen off`）：不暴露本地传输。

使用 `--listen ws://IP:PORT` 运行时，同一个监听器还提供基础的 HTTP 健康检查：

- 监听器一旦可以接受新连接，`GET /readyz` 就返回 `200 OK`。
- 当请求不含 `Origin` 头时，`GET /healthz` 返回 `200 OK`。
- 带 `Origin` 头的请求会被拒绝，返回 `403 Forbidden`。

WebSocket 传输是实验性的，不受支持。`ws://127.0.0.1:PORT` 这类本地监听适合 localhost 和 SSH 端口转发的工作流。在灰度发布期间，非环回的 WebSocket 监听目前默认允许未认证连接，因此远程暴露前请先配置 WebSocket 认证。

支持的 WebSocket 认证参数：

- `--ws-auth capability-token --ws-token-file /absolute/path`
- `--ws-auth capability-token --ws-token-sha256 HEX`
- `--ws-auth signed-bearer-token --ws-shared-secret-file /absolute/path`

对于签名 bearer token，还可以设置 `--ws-issuer`、`--ws-audience` 和 `--ws-max-clock-skew-seconds`。客户端在 WebSocket 握手期间以 `Authorization: Bearer <token>` 形式提交凭据，app-server 在 JSON-RPC `initialize` 之前执行认证。

优先使用 `--ws-token-file`，而不是在命令行上传原始 bearer token。只有当客户端把原始的高熵 token 保存在单独的本地密钥存储中时才使用 `--ws-token-sha256`；哈希只是一个校验器，客户端仍然需要原始 token。

在 WebSocket 模式下，app-server 使用有界队列。请求入口满时，服务器拒绝新请求，返回 JSON-RPC 错误码 `-32001` 和消息 `"Server overloaded; retry later."`。客户端应以指数增长的延迟加抖动重试。

## 消息结构

请求包含 `method`、`params` 和 `id`。

请求示例使用 [GPT-6.1 Sol](https://learn.chatgpt.com/docs/models#gpt-6.1-sol)，需要登录账号或工作区具备访问权限。如有需要，用 [`model/list`](#list-models-modellist) 选择一个可用的模型。
```json
{ "method": "thread/start", "id": 10, "params": { "model": "gpt-6.1-sol" } }
```

响应回显 `id`，并附 `result` 或 `error`：
```json
{ "id": 10, "result": { "thread": { "id": "thr_123" } } }
```
```json
{ "id": 10, "error": { "code": 123, "message": "Something went wrong" } }
```

通知省略 `id`，只使用 `method` 和 `params`：
```json
{ "method": "turn/started", "params": { "turn": { "id": "turn_456" } } }
```

可以从 CLI 生成 TypeScript schema 或 JSON Schema 包。每份输出都对应你运行的那个 Codex 版本，因此生成的产物与该版本完全一致：
```bash
codex app-server generate-ts --out ./schemas
codex app-server generate-json-schema --out ./schemas
```

## 入门

1. 用 `codex app-server`（默认 stdio 传输）、`codex app-server --listen ws://127.0.0.1:4500`（TCP WebSocket）或 `codex app-server --listen unix://`（默认 Unix socket）启动服务器。
2. 通过选定的传输方式连接客户端，然后发送 `initialize`，随后发送 `initialized` 通知。
3. 启动一个线程和一个回合，然后持续从活跃的传输流读取通知。

以下示例使用 `stdio` 传输：

启动一个 app-server 会话
```typescript
import { spawn } from "node:child_process";
import readline from "node:readline";
const proc = spawn("codex", ["app-server"], {
  stdio: ["pipe", "pipe", "inherit"],
});
const rl = readline.createInterface({ input: proc.stdout });
const send = (message: unknown) => {
  proc.stdin.write(`${JSON.stringify(message)}\n`);
};
let threadId: string | null = null;
rl.on("line", (line) => {
  const msg = JSON.parse(line) as any;
  console.log("server:", msg);
  if (msg.id === 0 && msg.result) {
    send({ method: "initialized", params: {} });
    send({
      method: "thread/start",
      id: 1,
      params: { model: "gpt-6.1-sol" },
    });
  }
  if (msg.method === "turn/completed") {
    if (msg.params?.turn?.status !== "completed") {
      console.error(msg.params?.turn?.error ?? "The turn did not complete.");
      process.exitCode = 1;
    }
    proc.stdin.end();
    rl.close();
  }
  if (msg.error) {
    console.error(msg.error);
    process.exitCode = 1;
    proc.stdin.end();
    rl.close();
  }
  if (msg.id === 1 && msg.result?.thread?.id && !threadId) {
    threadId = msg.result.thread.id;
    send({
      method: "turn/start",
      id: 2,
      params: {
        threadId,
        input: [{ type: "text", text: "Summarize this repo." }],
      },
    });
  }
});
send({
  method: "initialize",
  id: 0,
  params: {
    clientInfo: {
      name: "my_product",
      title: "My Product",
      version: "0.1.0",
    },
  },
});
proc.on("error", (error) => {
  console.error(error);
  process.exitCode = 1;
  rl.close();
});
proc.on("exit", (code) => {
  if (code !== 0) process.exitCode = code ?? 1;
});
```

```python
import json
import subprocess
import tempfile
from pathlib import Path

def run_example(directory):
    with subprocess.Popen(
        ["codex", "app-server"],
        cwd=directory,
        stdin=subprocess.PIPE,
        stdout=subprocess.PIPE,
        text=True,
    ) as process:

        def send_message(message):
            process.stdin.write(json.dumps(message) + "\n")
            process.stdin.flush()

        completed = False
        thread_id = None
        try:
            send_message(
                {
                    "method": "initialize",
                    "id": 0,
                    "params": {
                        "clientInfo": {
                            "name": "my_product",
                            "title": "My Product",
                            "version": "0.1.0",
                        }
                    },
                }
            )
            for line in process.stdout:
                message = json.loads(line)
                print(json.dumps(message))
                if message.get("error") or message.get("method") == "error":
                    raise RuntimeError("App-server returned an error")
                if message.get("id") == 0:
                    send_message({"method": "initialized", "params": {}})
                    send_message(
                        {
                            "method": "thread/start",
                            "id": 1,
                            "params": {"model": "gpt-6.1-sol"},
                        }
                    )
                elif message.get("id") == 1 and thread_id is None:
                    thread_id = message["result"]["thread"]["id"]
                    send_message(
                        {
                            "method": "turn/start",
                            "id": 2,
                            "params": {
                                "threadId": thread_id,
                                "input": [
                                    {"type": "text", "text": "Summarize this repo."}
                                ],
                            },
                        }
                    )
                elif message.get("method") == "turn/completed":
                    completed = message["params"]["turn"]["status"] == "completed"
                    break
        finally:
            process.stdin.close()
            try:
                process.wait(timeout=10)
            except subprocess.TimeoutExpired:
                process.kill()
                process.wait()
        if not completed or process.returncode != 0:
            raise RuntimeError("App-server turn did not complete")

with tempfile.TemporaryDirectory(prefix="codex-app-server-") as directory:
    Path(directory, "README.md").write_text(
        "A small Python project with a greeting program.\n"
    )
    Path(directory, "hello.py").write_text('print("Hello, world!")\n')
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

```go
package main

import (
	"bufio"
	"context"
	"encoding/json"
	"fmt"
	"log"
	"os"
	"os/exec"
	"path/filepath"
	"time"
)

func run() error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Minute)
	defer cancel()
	directory, err := os.MkdirTemp("", "codex-app-server-")
	if err != nil {
		return err
	}
	defer os.RemoveAll(directory)
	for name, content := range map[string]string{"README.md": "A small Go project with a greeting program.\n", "hello.go": "package main\nimport \"fmt\"\nfunc main(){fmt.Println(\"Hello, world!\")}\n"} {
		if err := os.WriteFile(filepath.Join(directory, name), []byte(content), 0600); err != nil {
			return err
		}
	}
	if output, err := exec.CommandContext(ctx, "git", "init", "--quiet", directory).CombinedOutput(); err != nil {
		return fmt.Errorf("git init: %w: %s", err, output)
	}
	command := exec.CommandContext(ctx, "codex", "app-server")
	command.Dir = directory
	command.Stderr = os.Stderr
	stdin, err := command.StdinPipe()
	if err != nil {
		return err
	}
	stdout, err := command.StdoutPipe()
	if err != nil {
		return err
	}
	if err := command.Start(); err != nil {
		return err
	}
	defer func() {
		stdin.Close()
		if command.ProcessState == nil {
			command.Process.Kill()
			command.Wait()
		}
	}()
	encoder := json.NewEncoder(stdin)
	send := func(message map[string]any) error { return encoder.Encode(message) }
	if err := send(map[string]any{"method": "initialize", "id": 0, "params": map[string]any{"clientInfo": map[string]string{"name": "my_product", "title": "My Product", "version": "0.1.0"}}}); err != nil {
		return err
	}
	scanner := bufio.NewScanner(stdout)
	scanner.Buffer(make([]byte, 4096), 8<<20)
	var threadID, turnID string
	completed := false
	for scanner.Scan() {
		line := scanner.Bytes()
		var message struct {
			ID     *int            `json:"id"`
			Method string          `json:"method"`
			Error  json.RawMessage `json:"error"`
			Result struct {
				Thread struct {
					ID string `json:"id"`
				} `json:"thread"`
				Turn struct {
					ID string `json:"id"`
				} `json:"turn"`
			} `json:"result"`
			Params struct {
				ThreadID string `json:"threadId"`
				Turn     struct {
					ID     string          `json:"id"`
					Status string          `json:"status"`
					Error  json.RawMessage `json:"error"`
				} `json:"turn"`
			} `json:"params"`
		}
		if err := json.Unmarshal(line, &message); err != nil {
			return err
		}
		fmt.Println(string(line))
		if len(message.Error) > 0 && string(message.Error) != "null" {
			return fmt.Errorf("app-server error: %s", message.Error)
		}
		switch {
		case message.Method != "" && message.ID != nil:
			return fmt.Errorf("this minimal client cannot handle server request %q", message.Method)
		case message.ID != nil && *message.ID == 0:
			if err := send(map[string]any{"method": "initialized", "params": map[string]any{}}); err != nil {
				return err
			}
			if err := send(map[string]any{"method": "thread/start", "id": 1, "params": map[string]any{"model": "gpt-6.1-sol"}}); err != nil {
				return err
			}
		case message.ID != nil && *message.ID == 1:
			threadID = message.Result.Thread.ID
			if threadID == "" {
				return fmt.Errorf("missing thread ID")
			}
			if err := send(map[string]any{"method": "turn/start", "id": 2, "params": map[string]any{"threadId": threadID, "effort": "low", "input": []map[string]string{{"type": "text", "text": "Summarize this repo."}}}}); err != nil {
				return err
			}
		case message.ID != nil && *message.ID == 2:
			turnID = message.Result.Turn.ID
			if turnID == "" {
				return fmt.Errorf("missing turn ID")
			}
		case message.Method == "turn/completed":
			if message.Params.ThreadID != threadID || turnID == "" || message.Params.Turn.ID != turnID {
				return fmt.Errorf("expected matching completed turn")
			}
			if message.Params.Turn.Status != "completed" {
				return fmt.Errorf("app-server turn %s: %s", message.Params.Turn.Status, message.Params.Turn.Error)
			}
			completed = true
		}
		if completed {
			break
		}
	}
	if err := scanner.Err(); err != nil {
		return err
	}
	if err := stdin.Close(); err != nil {
		return err
	}
	if err := command.Wait(); err != nil {
		return err
	}
	if !completed {
		return fmt.Errorf("app-server closed before the turn completed")
	}
	return nil
}
func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}
```

```java
// Requires Java 17+, the example project's OpenAI Java dependency, Git, and authenticated Codex.
import com.fasterxml.jackson.databind.JsonNode;
import com.openai.core.ObjectMappers;
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public final class CodexAppServerGettingStarted {
  private static void send(BufferedWriter input, Object message) throws Exception {
    input.write(ObjectMappers.jsonMapper().writeValueAsString(message));
    input.newLine();
    input.flush();
  }

  private static String requiredText(JsonNode value, String field) {
    JsonNode text = value.get(field);
    if (text == null || !text.isTextual() || text.asText().isEmpty()) {
      throw new IllegalStateException("Missing text field: " + field);
    }
    return text.asText();
  }

  private static void exchange(Process process) throws Exception {
    try (var input =
            new BufferedWriter(
                new OutputStreamWriter(process.getOutputStream(), StandardCharsets.UTF_8));
        var output =
            new BufferedReader(
                new InputStreamReader(process.getInputStream(), StandardCharsets.UTF_8))) {
      send(
          input,
          Map.of(
              "method",
              "initialize",
              "id",
              0,
              "params",
              Map.of(
                  "clientInfo",
                  Map.of("name", "my_product", "title", "My Product", "version", "0.1.0"))));
      int expectedId = 0;
      String threadId = "", turnId = "";
      var modelOutput = new StringBuilder();
      boolean completed = false;
      String line;
      while ((line = output.readLine()) != null) {
        JsonNode message = ObjectMappers.jsonMapper().readTree(line);
        if (message == null || !message.isObject()) {
          throw new IllegalStateException("Expected an app-server message object");
        }
        System.out.println(line);
        String method = message.path("method").asText();
        if (message.hasNonNull("error") || method.equals("error")) {
          throw new IllegalStateException("App-server error: " + line);
        }
        if (message.has("id")) {
          JsonNode id = message.get("id");
          if (message.has("method")
              || !id.isIntegralNumber()
              || !id.canConvertToInt()
              || id.asInt() != expectedId
              || !message.has("result")) {
            throw new IllegalStateException("Unexpected app-server response or request: " + line);
          }
          expectedId++;
          JsonNode result = message.get("result");
          switch (id.asInt()) {
            case 0 -> {
              send(input, Map.of("method", "initialized", "params", Map.of()));
              send(
                  input,
                  Map.of(
                      "method", "thread/start", "id", 1, "params", Map.of("model", "gpt-6.1-sol")));
            }
            case 1 -> {
              threadId = requiredText(result.path("thread"), "id");
              send(
                  input,
                  Map.of(
                      "method",
                      "turn/start",
                      "id",
                      2,
                      "params",
                      Map.of(
                          "threadId",
                          threadId,
                          "effort",
                          "low",
                          "input",
                          List.of(Map.of("type", "text", "text", "Summarize this repo.")))));
            }
            case 2 -> turnId = requiredText(result.path("turn"), "id");
            default -> throw new IllegalStateException("Unmatched app-server response");
          }
        } else if (method.equals("item/completed")) {
          JsonNode params = message.path("params");
          JsonNode item = params.path("item");
          if (item.path("type").asText().equals("agentMessage")) {
            if (completed
                || turnId.isEmpty()
                || !params.path("threadId").asText().equals(threadId)
                || !params.path("turnId").asText().equals(turnId)) {
              throw new IllegalStateException("Agent output belongs to an unexpected turn");
            }
            modelOutput.append(requiredText(item, "text"));
          }
        } else if (method.equals("turn/completed")) {
          JsonNode params = message.path("params");
          JsonNode turn = params.path("turn");
          if (completed
              || turnId.isEmpty()
              || !params.path("threadId").asText().equals(threadId)
              || !turn.path("id").asText().equals(turnId)
              || !turn.path("status").asText().equals("completed")
              || modelOutput.toString().isBlank()) {
            throw new IllegalStateException("Incomplete or mismatched turn: " + line);
          }
          completed = true;
          input.close();
        }
      }
      if (process.waitFor() != 0 || !completed) {
        throw new IllegalStateException("App-server exited without a successful model turn");
      }
    }
  }

  private static void terminate(Process process) throws InterruptedException {
    // Kill children before the parent so repository cleanup cannot race a running tool.
    var children = process.descendants().toList();
    for (var child : children) child.destroyForcibly();
    if (process.isAlive()) process.destroyForcibly();
    process.waitFor();
    for (var child : children) child.onExit().join();
  }

  public static void main(String[] args) throws Exception {
    Path repository = Files.createTempDirectory("codex-app-server-");
    ExecutorService reader = Executors.newSingleThreadExecutor();
    try {
      Files.writeString(
          repository.resolve("README.md"), "A small example repository containing a greeting.\n");
      Files.writeString(repository.resolve("hello.txt"), "Hello, world!\n");
      Process git =
          new ProcessBuilder("git", "init", "--quiet", repository.toString()).inheritIO().start();
      try {
        if (!git.waitFor(10, TimeUnit.SECONDS) || git.exitValue() != 0) {
          throw new IllegalStateException("Could not initialize the example repository");
        }
      } finally {
        terminate(git);
      }
      Process process =
          new ProcessBuilder("codex", "app-server")
              .directory(repository.toFile())
              .redirectError(ProcessBuilder.Redirect.INHERIT)
              .start();
      var conversation =
          reader.submit(
              () -> {
                exchange(process);
                return null;
              });
      try {
        conversation.get(5, TimeUnit.MINUTES);
      } finally {
        terminate(process);
        conversation.cancel(true);
      }
    } finally {
      reader.shutdownNow();
      if (!reader.awaitTermination(10, TimeUnit.SECONDS)) {
        throw new IllegalStateException("App-server reader did not stop; retaining " + repository);
      }
      try (var paths = Files.walk(repository)) {
        for (Path path : paths.sorted(Comparator.reverseOrder()).toList()) Files.delete(path);
      }
    }
  }
}
```

```csharp
using System;
using System.Diagnostics;
using System.IO;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;

static async Task SendAsync(Process process, object message, CancellationToken token)
{
    await process.StandardInput.WriteLineAsync(JsonSerializer.Serialize(message).AsMemory(), token);
    await process.StandardInput.FlushAsync(token);
}

static async Task ExchangeAsync(Process process, CancellationToken token)
{
    await SendAsync(process, new
    {
        method = "initialize",
        id = 0,
        @params = new { clientInfo = new { name = "my_product", title = "My Product", version = "0.1.0" } }
    }, token);
    int expectedId = 0;
    string threadId = "", turnId = "", modelOutput = "";
    bool completed = false;
    while (await process.StandardOutput.ReadLineAsync(token) is { } line)
    {
        using var document = JsonDocument.Parse(line);
        JsonElement message = document.RootElement;
        Console.WriteLine(line);
        string? method = message.TryGetProperty("method", out var methodValue) ? methodValue.GetString() : null;
        if ((message.TryGetProperty("error", out var error) && error.ValueKind != JsonValueKind.Null)
            || method == "error")
            throw new InvalidOperationException($"App-server error: {line}");
        if (message.TryGetProperty("id", out var id))
        {
            if (method is not null || !id.TryGetInt32(out int responseId) || responseId != expectedId)
                throw new InvalidOperationException($"Unexpected app-server response or request: {line}");
            JsonElement result = message.GetProperty("result");
            expectedId++;
            switch (responseId)
            {
                case 0:
                    await SendAsync(process, new { method = "initialized", @params = new { } }, token);
                    await SendAsync(process, new
                    {
                        method = "thread/start",
                        id = 1,
                        @params = new { model = "gpt-6.1-sol" }
                    }, token);
                    break;
                case 1:
                    threadId = result.GetProperty("thread").GetProperty("id").GetString()
                        ?? throw new InvalidOperationException("Missing thread ID");
                    if (threadId.Length == 0) throw new InvalidOperationException("Empty thread ID");
                    await SendAsync(process, new
                    {
                        method = "turn/start",
                        id = 2,
                        @params = new
                        {
                            threadId,
                            effort = "low",
                            input = new[] { new { type = "text", text = "Summarize this repo." } }
                        }
                    }, token);
                    break;
                case 2:
                    turnId = result.GetProperty("turn").GetProperty("id").GetString()
                        ?? throw new InvalidOperationException("Missing turn ID");
                    if (turnId.Length == 0) throw new InvalidOperationException("Empty turn ID");
                    break;
                default:
                    throw new InvalidOperationException("Unmatched app-server response");
            }
        }
        else if (method == "item/completed")
        {
            JsonElement parameters = message.GetProperty("params");
            JsonElement item = parameters.GetProperty("item");
            if (item.GetProperty("type").GetString() == "agentMessage")
            {
                if (completed || turnId.Length == 0
                    || parameters.GetProperty("threadId").GetString() != threadId
                    || parameters.GetProperty("turnId").GetString() != turnId)
                    throw new InvalidOperationException("Agent output belongs to an unexpected turn");
                modelOutput += item.GetProperty("text").GetString();
            }
        }
        else if (method == "turn/completed")
        {
            JsonElement parameters = message.GetProperty("params");
            JsonElement turn = parameters.GetProperty("turn");
            if (completed || turnId.Length == 0
                || parameters.GetProperty("threadId").GetString() != threadId
                || turn.GetProperty("id").GetString() != turnId
                || turn.GetProperty("status").GetString() != "completed"
                || string.IsNullOrWhiteSpace(modelOutput))
                throw new InvalidOperationException($"Incomplete or mismatched turn: {line}");
            completed = true;
            process.StandardInput.Close();
        }
    }
    await process.WaitForExitAsync(token);
    if (process.ExitCode != 0 || !completed)
        throw new InvalidOperationException($"App-server exited with status {process.ExitCode}; completed={completed}");
}

string directory = Directory.CreateTempSubdirectory("codex-app-server-").FullName;
using var timeout = new CancellationTokenSource(TimeSpan.FromMinutes(5));
try
{
    await File.WriteAllTextAsync(Path.Combine(directory, "README.md"),
        "A small example repository containing a greeting.\n", timeout.Token);
    await File.WriteAllTextAsync(Path.Combine(directory, "hello.txt"), "Hello, world!\n", timeout.Token);
    var gitInfo = new ProcessStartInfo("git") { UseShellExecute = false };
    foreach (string argument in new[] { "init", "--quiet", directory }) gitInfo.ArgumentList.Add(argument);
    using (var git = Process.Start(gitInfo) ?? throw new InvalidOperationException("Git did not start"))
    {
        try
        {
            await git.WaitForExitAsync(timeout.Token);
            if (git.ExitCode != 0) throw new InvalidOperationException("Could not initialize the example repository");
        }
        finally
        {
            if (!git.HasExited) { git.Kill(entireProcessTree: true); await git.WaitForExitAsync(); }
        }
    }
    var start = new ProcessStartInfo("codex")
    {
        WorkingDirectory = directory,
        UseShellExecute = false,
        RedirectStandardInput = true,
        RedirectStandardOutput = true
    };
    start.ArgumentList.Add("app-server");
    using var process = Process.Start(start) ?? throw new InvalidOperationException("Codex did not start");
    try
    {
        await ExchangeAsync(process, timeout.Token);
    }
    finally
    {
        if (!process.HasExited)
        {
            process.Kill(entireProcessTree: true);
            await process.StandardOutput.ReadToEndAsync();
            await process.WaitForExitAsync();
        }
    }
}
finally
{
    Directory.Delete(directory, recursive: true);
}
```

```ruby
require "json"
require "open3"
require "tmpdir"

# Use an owned repository for this runnable example.
Dir.mktmpdir("codex-app-server-") do |directory|
  File.write(File.join(directory, "README.md"), "A small Ruby project with a greeting program.\n")
  File.write(File.join(directory, "hello.rb"), 'puts "Hello, world!"' + "\n")
  system("git", "init", "--quiet", directory, exception: true)
  Dir.chdir(directory) do
    Open3.popen3("codex", "app-server") do |stdin, stdout, stderr, process|
      errors = Thread.new { IO.copy_stream(stderr, $stderr) }
      state = {}
      state[:failed] = false
      state[:completed] = false
      send_message = lambda do |message|
        stdin.puts(JSON.generate(message))
        stdin.flush
      end
      send_message.call(
        method: "initialize", id: 0,
        params: {
          clientInfo: {
            name: "my_product",
            title: "My Product",
            version: "0.1.0"
          }
        }
      )
      stdout.each_line do |line|
        message = JSON.parse(line)
        puts JSON.generate(message)
        if message["error"]
          warn JSON.generate(message["error"])
          state[:failed] = true
          break
        elsif message["id"] == 0
          send_message.call(method: "initialized", params: {})
          send_message.call(method: "thread/start", id: 1, params: { model: "gpt-6.1-sol" })
        elsif message["id"] == 1 && state[:thread_id].nil?
          state[:thread_id] = message.fetch("result").fetch("thread").fetch("id")
          send_message.call(
            method: "turn/start", id: 2,
            params: {
              threadId: state[:thread_id],
              input: [
                {
                  type: "text",
                  text: "Summarize this repo."
                }
              ]
            }
          )
        elsif message["method"] == "turn/completed"
          state[:completed] = message.fetch("params").fetch("turn").fetch("status") == "completed"
          state[:failed] = !state[:completed]
          break
        end
      end
      stdin.close
      errors.join
      status = process.value
      raise "App-server turn did not complete" if state[:failed] || !state[:completed] || !status.success?
    ensure
      stdin.close unless stdin.closed?
    end
  end
end
```

## 核心概念

- **线程（Thread）**：用户与 Codex agent 之间的一段对话。线程包含回合。
- **回合（Turn）**：一次用户请求及随后进行的 agent 工作。回合包含条目，并流式发送增量更新。
- **条目（Item）**：输入或输出的一个单元（用户消息、agent 消息、命令运行、文件变更、工具调用等）。

用线程 API 创建、列出或归档对话。用回合 API 驱动对话，并通过回合通知流式获取进度。

## 生命周期概览

- **每个连接初始化一次**：打开传输连接后立即发送携带客户端元数据的 `initialize` 请求，然后发出 `initialized`。在此握手之前，服务器会拒绝该连接上的任何请求。
- **启动（或恢复）线程**：新对话调用 `thread/start`，继续现有对话调用 `thread/resume`，把历史分支到新的线程 id 调用 `thread/fork`。
- **开始一个回合**：调用 `turn/start`，传入目标 `threadId` 和用户输入。可选字段可覆盖模型、工作目录和沙箱策略。
- **驾驭进行中的回合（steer）**：调用 `turn/steer` 把用户输入追加到当前进行中的回合，而不新建回合。
- **流式事件**：`turn/start` 之后持续读取 stdout 上的通知：`thread/archived`、`thread/unarchived`、`item/started`、`item/completed`、`item/agentMessage/delta`、工具进度以及其他更新。
- **结束回合**：模型完成或 `turn/interrupt` 取消后，服务器发出带最终状态的 `turn/completed`。

## 初始化

客户端必须在每条传输连接上、调用该连接上任何其他方法之前，先发送一次 `initialize` 请求，然后用 `initialized` 通知确认。初始化之前发送的请求会收到 `Not initialized` 错误，同一连接上重复调用 `initialize` 会返回 `Already initialized`。

服务器返回它将向上游服务呈现的 user agent 字符串，以及描述运行时目标的 `platformFamily` 和 `platformOs` 值。设置 `clientInfo` 以标识你的集成。

`initialize.params.capabilities` 还支持以下客户端能力：

- `optOutNotificationMethods` - 针对该连接要抑制的通知方法名，精确匹配。匹配是精确的（不支持通配符或前缀）；未知名称会被接受并忽略。
- `requestAttestation` - 选择接收服务器发起的 `attestation/generate` 请求。提供上游证明的桌面宿主会以不透明的 `{ "token": "..." }` 值响应。
- `mcpServerOpenaiFormElicitation` - 允许下游 MCP 服务器发送 `mcpServer/elicitation/request` 的 OpenAI 扩展表单变体。

**重要**：使用 `clientInfo.name` 为 OpenAI Compliance Logs Platform 标识你的客户端。如果你正在开发面向企业用途的新 Codex 集成，请联系 OpenAI，将其加入已知客户端列表。更多背景见 [Codex 日志参考](https://chatgpt.com/public/admin/api-reference#tag/Codex)。

示例（来自 Codex VS Code 扩展）：
```json
{
  "method": "initialize",
  "id": 0,
  "params": {
    "clientInfo": {
      "name": "codex_vscode",
      "title": "Codex VS Code Extension",
      "version": "0.1.0"
    }
  }
}
```

带通知退订的示例：
```json
{
  "method": "initialize",
  "id": 1,
  "params": {
    "clientInfo": {
      "name": "my_client",
      "title": "My Client",
      "version": "0.1.0"
    },
    "capabilities": {
      "experimentalApi": true,
      "optOutNotificationMethods": ["thread/started", "item/agentMessage/delta"]
    }
  }
}
```

## 实验性 API 选择加入

一些 app-server 方法和字段有意置于 `experimentalApi` 能力之后。

- 省略 `capabilities`（或把 `experimentalApi` 设为 `false`）即停留在稳定 API 表面，服务器会拒绝实验性方法/字段。
- 把 `capabilities.experimentalApi` 设为 `true` 即启用实验性方法和字段。
```json
{
  "method": "initialize",
  "id": 1,
  "params": {
    "clientInfo": {
      "name": "my_client",
      "title": "My Client",
      "version": "0.1.0"
    },
    "capabilities": {
      "experimentalApi": true
    }
  }
}
```

如果客户端未选择加入就发送实验性方法或字段，app-server 会以如下信息拒绝：

`<descriptor> requires experimentalApi capability`

## API 概览

- `thread/start` - 创建新线程；发出 `thread/started`，并自动为你订阅该线程的回合/条目事件。
- `thread/resume` - 按 id 重新打开既有线程，之后的 `turn/start` 调用会追加到其中。
- `thread/fork` - 通过复制已存储的历史，把线程分叉为新的线程 id。传 `lastTurnId` 可复制截至该回合的历史并忽略之后的回合，传 `ephemeral: true` 可创建内存中的分叉。为新线程发出 `thread/started`；可用时，返回的线程包含 `forkedFromId`。
- `thread/read` - 按 id 读取已存储的线程元数据，而不恢复它。用 `thread/turns/list` 和 `thread/items/list` 加载历史。返回的 `thread` 对象包含运行时 `status`。
- `thread/list` - 分页浏览已存储的线程及其运行时状态。见[分页与过滤](#list-threads-with-pagination--filters)。
- `thread/turns/list` - 分页浏览已存储线程的回合历史，而不恢复线程。`itemsView` 控制回合条目是省略、摘要还是完整加载。
- `thread/items/list` - 分页浏览已持久化的线程条目，可选限定到一个 `turnId`。活跃的线程存储必须支持条目分页。
- `thread/loaded/list` - 列出当前已加载到内存中的线程 id。
- `thread/name/set` - 为已加载线程或已持久化的 rollout 设置或更新线程的面向用户名称；发出 `thread/name/updated`。
- `thread/goal/set` - 设置线程的目标；发出 `thread/goal/updated`。
- `thread/goal/get` - 读取线程当前的目标。
- `thread/goal/clear` - 清除线程的目标；发出 `thread/goal/cleared`。
- `thread/metadata/update` - 更新为线程存储的 Git 元数据。
- `thread/archive` - 把线程的日志文件移入归档目录，并尝试归档已生成但尚未归档的后代线程日志；成功返回 `{}`，并为每个被归档的线程发出 `thread/archived`。
- `thread/delete` - 永久删除持久化的活跃或已归档线程及其生成的任何后代线程；成功返回 `{}`，并为每个被删除的线程发出 `thread/deleted`。
- `thread/unsubscribe` - 让该连接退订线程的回合/条目事件。如果这是最后一个订阅者，服务器在无订阅者不活跃宽限期后卸载线程并发出 `thread/closed`。
- `thread/unarchive` - 把已归档的线程 rollout 恢复到活跃会话目录；返回恢复的 `thread` 并发出 `thread/unarchived`。
- `thread/status/changed` - 已加载线程的运行时 `status` 变化时发出的通知。
- `thread/compact/start` - 触发线程的对话历史压缩；立即返回 `{}`，进度通过 `turn/*` 和 `item/*` 通知流式发送。
- `thread/shellCommand` - 针对线程运行用户发起的 shell 命令。该命令在沙箱之外运行，拥有完全访问权限，且不继承线程的沙箱策略。
- `thread/backgroundTerminals/clean` - 停止线程所有正在运行的后台终端（实验性；需要 `capabilities.experimentalApi`）。
- `thread/backgroundTerminals/list` - 列出已加载线程正在运行的后台终端（实验性；需要 `capabilities.experimentalApi`）。
- `thread/backgroundTerminals/terminate` - 按 app-server 的 `processId` 终止一个正在运行的后台终端（实验性；需要 `capabilities.experimentalApi`）。
- `thread/revert` - 从持久化的分页线程历史中删除指定回合及之后的所有回合；返回更新后的元数据和历史游标，然后发出 `thread/reverted`。
- `turn/start` - 把用户输入或独立的工具输出加入线程并开始 Codex 生成；以初始 `turn` 响应并流式发送事件。对于 `collaborationMode`，`settings.developer_instructions: null` 表示「使用所选模式的内置指令」。
- `thread/inject_items` - 把原始 Responses API 条目追加到已加载线程的模型可见历史中，而不启动用户回合。
- `turn/steer` - 把用户输入追加到线程当前进行中的回合；返回被接受的 `turnId`。
- `turn/interrupt` - 请求取消进行中的回合；成功为 `{}`，回合以 `status: "interrupted"` 结束。
- `review/start` - 为线程启动 Codex 审查者；发出 `enteredReviewMode` 和 `exitedReviewMode` 条目。
- `command/exec` - 在服务器沙箱下运行单条命令，不启动线程/回合。
- `command/exec/write` - 向正在运行的 `command/exec` 会话写入 `stdin` 字节或关闭 `stdin`。
- `command/exec/resize` - 调整正在运行、由 PTY 支撑的 `command/exec` 会话的大小。
- `command/exec/terminate` - 停止正在运行的 `command/exec` 会话。
- `command/exec/outputDelta`（通知）- 为流式 `command/exec` 会话的 base64 编码 stdout/stderr 块发出。
- `process/spawn` - 在 Codex 沙箱之外启动一个显式进程会话（实验性；需要 `capabilities.experimentalApi`）。
- `process/writeStdin` - 向正在运行的 `process/spawn` 会话写入 stdin 字节或关闭 stdin（实验性）。
- `process/resizePty` - 调整正在运行、由 PTY 支撑的进程会话的大小（实验性）。
- `process/kill` - 终止正在运行的进程会话（实验性）。
- `process/outputDelta` 和 `process/exited`（通知）- 为流式进程输出和进程退出状态发出（实验性）。
- `model/list` - 列出可用模型（设 `includeHidden: true` 可包含带 `hidden: true` 的条目），以及 effort 选项、可选的 `upgrade` 和 `inputModalities`。
- `modelProvider/capabilities/read` - 读取模型/提供商组合的提供商能力边界。
- `experimentalFeature/list` - 列出功能标志，带生命周期阶段元数据和游标分页。
- `experimentalFeature/enablement/set` - 为受支持的功能键（如 `apps` 和 `plugins`）修补内存中的运行时设置。
- `environment/info` - 实验性；连接已配置的执行环境，返回其 shell 及默认工作目录。
- `permissionProfile/list` - 列出 beta 权限配置及其是否被生效要求允许，带游标分页。
- `collaborationMode/list` - 列出协作模式预设（实验性，无分页）。
- `skills/list` - 列出一个或多个 `cwd` 值的 skill（支持 `forceReload` 和可选的 `perCwdExtraUserRoots`）。
- `skills/extraRoots/set` - 替换用于发现独立 skill 的进程级额外根目录，不持久化。
- `skills/changed`（通知）- 受监视的本地 skill 文件变化时发出。
- `hooks/list` - 列出一个或多个 `cwd` 值发现的生命周期 hook。
- `marketplace/add` - 添加远程插件市场并持久化到用户的插件市场配置中。
- `marketplace/remove` - 删除已配置的市场及其已安装的市场根目录（若存在）。
- `marketplace/upgrade` - 刷新已配置的 Git 市场；省略市场名时刷新所有已配置的 Git 市场。
- `plugin/list` - 开发中；列出发现的插件市场与插件状态，包括安装/认证策略元数据、市场加载错误、精选插件 id，以及本地、Git、包注册表或远程插件来源元数据。摘要可包含远程 `version`、本地 `localVersion`、结构化的浅色/深色图标，以及 `installPolicySource`，对当前远程行而言其值可以是 `null`、`WORKSPACE_SETTING` 或 `IMPLICIT_CANONICAL_APP`。暂时不要在生产客户端调用此方法。
- `plugin/read` - 开发中；按市场路径或远程市场名加插件名读取单个插件，包括捆绑的 skill、app、MCP 服务器名，以及远程目录提供时的远程插件 `shareUrl`。暂时不要在生产客户端调用此方法。
- `plugin/install` - 开发中；从市场路径或远程市场名安装插件。暂时不要在生产客户端调用此方法。
- `plugin/uninstall` - 开发中；卸载已安装的插件。暂时不要在生产客户端调用此方法。
- `plugin/skill/read` - 按远程市场、插件 id 和 skill 名按需读取远程插件的 skill Markdown。
- `app/installed` - 读取已安装 app 的运行时状态，包括每个 app 的有效启用状态与可调用状态。
- `app/list` - 分页列出可用 app（连接器），附带可访问性/启用元数据。
- `app/read` - 获取指定 app id 的元数据及可选的仅展示工具摘要。
- `skills/config/write` - 按路径启用或禁用 skill。
- `mcpServer/oauth/login` - 为已配置的 MCP 服务器启动 OAuth 登录。打开返回的 HTTP 或 HTTPS `authorizationUrl`，并把 `loginId` 与 `mcpServer/oauthLogin/completed` 通知匹配。
- `tool/requestUserInput` - 为一次工具调用向用户提 1-3 个简短问题（实验性）；问题可设 `isOther` 提供自由格式选项。
- `mcpServer/elicitation/request`（服务器请求）- 就 MCP 服务器请求的结构化表单输入或 URL 流程确认询问客户端。
- `item/permissions/requestApproval`（服务器请求）- 请求客户端授予内置 `request_permissions` 工具所请求的网络或文件系统权限子集。
- `config/mcpServer/reload` - 从磁盘重新加载 MCP 服务器配置，并为已加载线程排队一次刷新。
- `mcpServerStatus/list` - 列出 MCP 服务器、工具、资源及认证状态（游标 + limit 分页）。用 `detail: "full"` 取完整数据，或用 `detail: "toolsAndAuthOnly"` 省略资源。两种 detail 模式都包含服务器公布的 `serverCapabilities`，初始化成功前为 `null`。传 `serverName` 可只发现一个服务器。带 `threadId` 时，请求复用该线程的 MCP 连接。
- `mcpServer/resource/read` - 通过已初始化的 MCP 服务器读取单个 MCP 资源。
- `mcpServer/tool/call` - 调用线程已配置 MCP 服务器上的工具。
- `mcpServer/startupStatus/updated`（通知）- 已加载线程的已配置 MCP 服务器启动状态变化时发出。
- `windowsSandbox/readiness` - 检查 Windows 沙箱是否就绪。如果返回 `updateRequired`，调用 `windowsSandbox/setupStart` 并等待 `windowsSandbox/setupCompleted`。
- `feedback/upload` - 提交反馈报告（分类 + 可选原因/日志 + 对话 id，以及可选的 `extraLogFiles` 附件）。
- `config/read` - 解析配置分层后获取磁盘上的有效配置。
- `externalAgentConfig/detect` - 检测可用 `includeHome` 和可选 `cwds` 迁移的外部 agent 产物；每个检测到的项包含 `cwd`（home 为 `null`）。
- `externalAgentConfig/import` - 通过传入带 `cwd`（home 为 `null`）的显式 `migrationItems` 应用选定的外部 agent 迁移项。支持的项类型包括 config、skills、`AGENTS.md`、plugins、MCP 服务器配置、subagents、hooks、commands 和 sessions；非空导入在工作完成时发出 `externalAgentConfig/import/progress` 和 `externalAgentConfig/import/completed`。插件和会话导入可异步完成。
- `config/value/write` - 向磁盘上用户的 `config.toml` 写入单个配置键/值。
- `config/batchWrite` - 以原子方式把配置修改应用到磁盘上用户的 `config.toml`。
- `configRequirements/read` - 从 `requirements.toml` 和/或 MDM 获取要求，包括允许列表和固定的 `featureRequirements`。启用 `experimentalApi` 的客户端还可以读取受管网络要求。
- `fs/readFile`、`fs/writeFile`、`fs/createDirectory`、`fs/getMetadata`、`fs/readDirectory`、`fs/remove`、`fs/copy`、`fs/watch`、`fs/unwatch` 和 `fs/changed`（通知）- 通过 app-server v2 文件系统 API 操作绝对文件系统路径。

插件摘要包含一个 `source` 联合类型。本地插件返回
`{ "type": "local", "path": ... }`，Git 市场条目返回
`{ "type": "git", "url": ..., "path": ..., "refName": ..., "sha": ... }`，
包注册表条目返回
`{ "type": "npm", "package": ..., "version": ..., "registry": ... }`，远程目录条目返回 `{ "type": "remote" }`。对于仅远程的目录条目，`PluginMarketplaceEntry.path` 可以是 `null`；读取或安装这些插件时，传 `remoteMarketplaceName` 而不是 `marketplacePath`。

## 模型

### 列出模型（`model/list`）

调用 `model/list` 为模型选择器填入可用模型和推理 effort。
传 `modelProvider` 可列出特定已配置提供商的模型。省略则使用服务器启动时选择的默认提供商。

下面的响应只说明结构。可用模型、推理 effort 和默认值取决于客户端和账号；请使用返回的值，不要硬编码此示例。
```json
{ "method": "model/list", "id": 6, "params": { "limit": 20, "includeHidden": false } }
{ "id": 6, "result": {
  "data": [{
    "id": "gpt-6.1-sol",
    "model": "gpt-6.1-sol",
    "displayName": "GPT-6.1 Sol",
    "hidden": false,
    "defaultReasoningEffort": "medium",
    "supportedReasoningEfforts": [{
      "reasoningEffort": "medium",
      "description": "Balances speed and reasoning depth for everyday tasks"
    }],
    "inputModalities": ["text", "image"],
    "supportsPersonality": false,
    "isDefault": true
  }],
  "nextCursor": null
} }
```

每个模型条目可包含：

- `supportedReasoningEfforts` - 该模型支持的 effort 选项。
- `defaultReasoningEffort` - 建议客户端使用的默认 effort。
- `upgrade` - 可选的推荐升级模型 id，用于客户端中的迁移提示。
- `upgradeInfo` - 可选的升级元数据，用于客户端中的迁移提示。
- `hidden` - 该模型是否从默认选择器列表中隐藏。
- `inputModalities` - 该模型支持的输入类型（例如 `text`、`image`）。
- `supportsPersonality` - 已弃用的兼容字段；始终为 `false`。模型不再支持个性选择。
- `isDefault` - 该模型是否为推荐的默认模型。

未知的 `modelProvider` 返回 `-32600`，`data.type` 为
`modelProviderNotConfigured`。如果所选提供商不再满足受管要求，`model/list`
返回 `-32600` 并要求客户端重启 Codex。

默认情况下，`model/list` 只返回选择器可见的模型。如果需要完整列表并在客户端侧用 `hidden` 过滤，设 `includeHidden: true`。

当 `inputModalities` 缺失时（较旧的模型目录），为向后兼容应按 `["text", "image"]` 处理。

### 列出实验性功能（`experimentalFeature/list`）

用此端点发现带元数据和生命周期阶段的功能标志：
```json
{ "method": "experimentalFeature/list", "id": 7, "params": { "limit": 20 } }
{ "id": 7, "result": {
  "data": [{
    "name": "unified_exec",
    "stage": "beta",
    "displayName": "Unified exec",
    "description": "Use the unified PTY-backed execution tool.",
    "announcement": "Beta rollout for improved command execution reliability.",
    "enabled": false,
    "defaultEnabled": false
  }],
  "nextCursor": null
} }
```

`stage` 可以是 `beta`、`underDevelopment`、`stable`、`deprecated` 或 `removed`。对于非 beta 标志，`displayName`、`description` 和 `announcement` 可以为 `null`。

### 检视执行环境（实验性）

在开始工作前，用 `environment/info` 检视已配置的远程环境。该方法要求 `capabilities.experimentalApi = true`。
```json
{ "method": "environment/info", "id": 8, "params": { "environmentId": "devbox" } }
{ "id": 8, "result": {
  "shell": { "name": "zsh", "path": "/bin/zsh" },
  "cwd": "file:///workspace/project"
} }
```

`cwd` 可以为 `null`。存在时，它是一个规范化的 `file:` URI，使用环境的原生路径语法。未知环境 id 及连接或协议失败会返回请求错误。

## 线程

- `thread/read` 读取已存储的线程元数据，但不订阅该线程。
- `thread/turns/list` 分页浏览已存储线程的回合历史，而不恢复线程。用 `itemsView` 选择回合条目是省略、摘要还是完整加载。
- `thread/items/list` 分页浏览已持久化的线程条目，可选限定到一个回合。
- `thread/list` 分页浏览已存储的线程。用 `sectionId` 列出一个分节中的线程，或用 `excludedThreadIds` 忽略已显示在屏幕上的线程。
- `thread/loaded/list` 返回当前在内存中的线程 ID。
- `thread/archive` 把线程持久化的 JSONL 日志移入归档目录，并尝试归档已生成但尚未归档的后代线程日志。
- `thread/delete` 永久删除持久化的活跃或已归档线程及其生成的后代线程。
- `thread/metadata/update` 更新为线程存储的 `gitInfo`。
- `thread/unsubscribe` 让当前连接退订已加载线程，并可在不活跃宽限期后触发 `thread/closed`。
- `thread/unarchive` 把已归档的线程 rollout 恢复到活跃会话目录。
- `thread/compact/start` 触发压缩并立即返回 `{}`。
- `thread/revert` 从持久化的分页线程历史中删除指定回合及之后的所有回合。它不会改变本地文件。
- `thread/inject_items` 把原始 Responses API 条目追加到已加载线程的模型可见历史中，而不启动用户回合。

### 启动或恢复线程

需要新的 Codex 对话时，启动一个全新线程。
```json
{ "method": "thread/start", "id": 10, "params": {
  "model": "gpt-6.1-sol",
  "cwd": "/Users/me/project",
  "approvalPolicy": "never",
  "sandbox": "workspace-write",
  "serviceName": "my_app_server_client"
} }
{ "id": 10, "result": {
  "thread": {
    "id": "thr_123",
    "sessionId": "thr_123",
    "preview": "",
    "ephemeral": false,
    "modelProvider": "openai",
    "createdAt": 1730910000
  }
} }
{ "method": "thread/started", "params": { "thread": { "id": "thr_123" } } }
```

`serviceName` 是可选的。当你希望 app-server 用你的集成的服务名标记线程级指标时设置它。

`thread/start`、`thread/resume` 和 `thread/fork` 会返回
`instructionSources`，即已加载指令文件路径的数组。每个路径使用其来源环境的原生绝对路径语法，远程环境也是如此。

新的持久化本地线程默认使用分页历史。用 `thread/turns/list` 和 `thread/items/list` 加载历史。在 `thread/start` 上显式把
`historyMode` 设为 `"legacy"` 或 `"paginated"` 是实验性的，需要 `capabilities.experimentalApi = true`。

选择加入 `capabilities.experimentalApi` 的 beta 客户端可以在 `permissions` 中传具名权限配置 id，以代替旧版 `sandbox` 字段。不要同时发送 `permissions` 和 `sandbox`。用 `permissionProfile/list` 结合项目的 `cwd` 发现可用配置，以及受管要求是否允许每个配置。

`thread.sessionId` 标识当前活跃会话树的根。根线程以自己的线程 id 作为会话 id；分叉线程保留其来源根的会话 id。客户端应从 `thread.sessionId` 读取会话 id，而不是从线程 id 推导。

要继续已存储的会话，用之前记录的 `thread.id` 调用 `thread/resume`。传 `excludeTurns: true` 返回线程元数据和活跃会话状态，然后用分页方法加载历史：
```json
{ "method": "thread/resume", "id": 11, "params": {
  "threadId": "thr_123",
  "excludeTurns": true
} }
{ "id": 11, "result": { "thread": { "id": "thr_123", "name": "Bug bash notes", "ephemeral": false } } }
```

对于分页线程，`thread/resume` 和 `thread/fork` 返回的全历史响应已弃用，并会发出 `deprecationNotice`。两个方法都接受 `excludeTurns: true`，无需选择加入实验性 API。`thread/resume` 响应还可能返回 `turnsBackwardsCursor` 和 `itemsBackwardsCursor`。把每个游标分别传给对应的分页方法，并带 `sortDirection: "desc"`；第一页包含游标锚点。

恢复线程本身不会更新 `thread.updatedAt`（或 rollout 文件的修改时间）。时间戳会在你启动回合时更新。

如果你在配置中把一个已启用的 MCP 服务器标记为 `required`，而该服务器初始化失败，`thread/start` 和 `thread/resume` 会失败，而不是在缺少它的情况下继续。

`thread/start` 上的 `dynamicTools` 是实验性字段（需要 `capabilities.experimentalApi = true`）。Codex 会把这些动态工具持久化到线程 rollout 元数据中，并在 `thread/resume` 时、你未提供新动态工具的情况下恢复它们。

如果配置的模型提供商与线程保存的提供商不同，
`thread/resume` 和新输入会返回 `-32600`，`data.type` 为
`modelProviderMismatch`。要显示线程历史，用 `thread/turns/list`[分页浏览其回合](#list-thread-turns)。切回保存的提供商以继续线程，或调用 `thread/fork` 用当前提供商从其历史开始一个新线程。

如果你恢复时使用的模型与 rollout 中记录的不同，Codex 会发出警告，并在下一回合应用一次性的模型切换指令。

### 管理线程目标

用 `thread/goal/set`、`thread/goal/get` 和 `thread/goal/clear` 管理
TUI 中 `/goal` 所呈现的同一份持久化目标状态。
```json
{ "method": "thread/goal/set", "id": 13, "params": {
  "threadId": "thr_123",
  "objective": "Finish the migration and keep tests green",
  "status": "active",
  "tokenBudget": 40000
} }
{ "id": 13, "result": { "goal": {
  "threadId": "thr_123",
  "objective": "Finish the migration and keep tests green",
  "status": "active",
  "tokenBudget": 40000,
  "tokensUsed": 0,
  "timeUsedSeconds": 0
} } }
{ "method": "thread/goal/updated", "params": {
  "threadId": "thr_123",
  "goal": {
    "threadId": "thr_123",
    "objective": "Finish the migration and keep tests green",
    "status": "active",
    "tokenBudget": 40000,
    "tokensUsed": 0,
    "timeUsedSeconds": 0
  }
} }
```

目标描述必须非空，且最多 4,000 个字符。提供新的目标会替换目标并重置用量统计。提供当前的非终态目标，或省略 `objective`，则更新状态或 token 预算，同时保留用量历史。

要从已存储的会话分支，用 `thread.id` 调用 `thread/fork`。这会创建新的线程 id，并为其发出 `thread/started` 通知。传
`lastTurnId` 可复制截至该回合（含）的历史并忽略之后的回合：
```json
{ "method": "thread/fork", "id": 12, "params": { "threadId": "thr_123", "lastTurnId": "turn_456", "excludeTurns": true } }
{ "id": 12, "result": { "thread": { "id": "thr_456", "sessionId": "thr_123", "forkedFromId": "thr_123" } } }
{ "method": "thread/started", "params": { "thread": { "id": "thr_456" } } }
```

app-server 拒绝进行中的 `lastTurnId`。如果源线程处于回合中而你省略了该字段，分叉会记录一个中断标记，而不是保留一个未标记的不完整回合。

传 `ephemeral: true` 创建内存中的分叉，不把它加入已存储线程列表：
```json
{
  "method": "thread/fork",
  "id": 13,
  "params": {
    "threadId": "thr_123",
    "ephemeral": true,
    "excludeTurns": true
  }
}
{
  "id": 13,
  "result": {
    "thread": {
      "id": "thr_789",
      "sessionId": "thr_789",
      "forkedFromId": "thr_123",
      "ephemeral": true
    }
  }
}
```

分页线程的临时分叉要求 `excludeTurns: true`。

设置过面向用户的线程标题后，app-server 会在 `thread/list`、`thread/read`、`thread/resume` 和 `thread/unarchive` 的响应中填充 `thread.name`。在之后设置标题之前，`thread/start` 和 `thread/fork` 可能省略 `name`（或返回 `null`）。

### 读取已存储的线程（不恢复）

当你需要已存储的线程数据，但不想恢复线程或订阅其事件时，使用 `thread/read`。

- `includeTurns` - 为 `false` 或省略时，只返回线程摘要。设为 `true` 会加载完整历史，这对分页线程已弃用，并会发出 `deprecationNotice`。请改用分页方法。
- 返回的 `thread` 对象包含运行时 `status`（`notLoaded`、`idle`、`systemError`，或带 `activeFlags` 的 `active`）。
```json
{ "method": "thread/read", "id": 19, "params": { "threadId": "thr_123" } }
{ "id": 19, "result": { "thread": { "id": "thr_123", "name": "Bug bash notes", "ephemeral": false, "status": { "type": "notLoaded" }, "turns": [] } } }
```

与 `thread/resume` 不同，`thread/read` 不会把线程加载到内存，也不会发出 `thread/started`。

### 列出线程回合

用 `thread/turns/list` 分页浏览已存储线程的回合历史，而不恢复线程。结果默认最新在前，因此客户端可以用 `nextCursor` 获取较旧的回合。响应还包含 `backwardsCursor`；把它作为 `cursor` 并配合相反的 `sortDirection` 以反向翻页。这会再次包含锚点回合，便于你捕获它的更新。

`itemsView` 控制响应包含多少回合条目数据：

- `notLoaded` 省略条目。
- `summary` 返回摘要后的条目数据，省略时这是默认值。
- `full` 返回完整条目数据。
```json
{ "method": "thread/turns/list", "id": 20, "params": {
  "threadId": "thr_123",
  "limit": 50,
  "sortDirection": "desc",
  "itemsView": "summary"
} }
{ "id": 20, "result": {
  "data": [],
  "nextCursor": "older-turns-cursor-or-null",
  "backwardsCursor": "newer-turns-cursor-or-null"
} }
```

### 列出线程条目

`thread/items/list` 分页浏览已持久化的条目，而不恢复线程。传 `turnId` 把结果限定到一个回合，省略它则跨线程分页浏览条目。结果默认最旧在前
（`sortDirection: "asc"`）。活跃的线程存储必须支持条目分页；
否则服务器返回不支持方法的错误。

传上一次响应中的不透明 `nextCursor` 继续翻页。要从已知条目之后开始，传条目锚点和非空 `turnId`：
```json
{ "method": "thread/items/list", "id": 21, "params": {
  "threadId": "thr_123",
  "turnId": "turn_456",
  "cursor": { "type": "item", "itemId": "item_123" },
  "sortDirection": "asc",
  "limit": 50
} }
{ "id": 21, "result": {
  "data": [],
  "nextCursor": null,
  "backwardsCursor": null
} }
```

条目锚点不包含锚点本身：升序返回较新的条目，降序返回较旧的条目。该条目必须属于所请求回合的可见历史。缺失 `turnId`、空条目 ID，或未知或超出范围的条目会返回无效参数（`-32602`）。用返回的字符串 `nextCursor` 继续。每个结果条目包含 `turnId`、`item`，以及可选的已记录开始和完成时间戳。

### 列出线程（带分页与过滤）

`thread/list` 让你渲染历史界面。结果默认按 `createdAt` 最新在前。过滤在分页之前应用。可任意组合以下参数：

- `cursor` - 来自先前响应的不透明字符串；第一页省略。
- `limit` - 未设置时，服务器使用合理的默认页大小。
- `sortKey` - `created_at`（默认）、`updated_at`、`recency_at` 或 `section_position`。要使用 `section_position`，需提供非空的 `sectionId`。
- `sortDirection` - `asc` 或 `desc`。省略 `sortDirection` 时，`section_position` 按升序排序，基于时间的键按降序排序。
- `sectionId` - 传分节 ID 列出该分节的线程，传 `null` 列出未分配线程。省略该字段则包含所有分节的线程和未分配线程。
- `excludedThreadIds` - 忽略最多 100 个线程 ID。重复 ID 也计入 100 的上限。服务器在应用页大小限制前排除匹配的线程。每个游标都发送相同的排除项。
- `modelProviders` - 把结果限定到特定提供商。传 `[]` 包含所有提供商。省略该字段或传 `null` 时，服务器使用已配置的提供商，除非你按线程关系过滤，此时会包含所有提供商。
- `sourceKinds` - 把结果限定到特定线程来源。省略或为 `[]` 时，服务器默认只使用交互式来源：`cli` 和 `vscode`。
- `archived` - 为 `true` 时只列出已归档线程。为 `false` 或省略时列出未归档线程（默认）。
- `cwd` - 把结果限定到会话当前工作目录与此路径精确匹配的线程，或数组中的某个路径。相对路径从 app-server 进程的工作目录解析。
- `useStateDbOnly` - 为 `true` 时只返回状态数据库结果，不扫描 JSONL 线程日志来修复元数据。省略或传 `false` 则使用默认的扫描并修复行为。
- `searchTerm` - 把结果限定到提取标题包含此区分大小写文本片段的线程。
- `parentThreadId` - 把结果限定到给定父线程的直接子线程。此过滤器是实验性的，需要 `capabilities.experimentalApi = true`。
- `ancestorThreadId` - 把结果限定到给定线程任意深度的已生成后代。此过滤器是实验性的，需要 `capabilities.experimentalApi = true`；不要与 `parentThreadId` 同时使用。

`sourceKinds` 接受以下值：

- `cli`
- `vscode`
- `exec`
- `appServer`
- `subAgent`
- `subAgentReview`
- `subAgentCompact`
- `subAgentThreadSpawn`
- `subAgentOther`
- `unknown`

示例：
```json
{ "method": "thread/list", "id": 20, "params": {
  "cursor": null,
  "limit": 25,
  "sortKey": "created_at"
} }
{ "id": 20, "result": {
  "data": [
    { "id": "thr_a", "preview": "Create a TUI", "ephemeral": false, "section": { "id": "01984de2-8f74-7c91-a3b2-5c5e937cf318", "name": "Pinned", "appearance": null }, "modelProvider": "openai", "createdAt": 1730831111, "updatedAt": 1730831111, "name": "TUI prototype", "status": { "type": "notLoaded" } },
    { "id": "thr_b", "preview": "Fix tests", "ephemeral": false, "section": null, "modelProvider": "openai", "createdAt": 1730750000, "updatedAt": 1730750000, "status": { "type": "notLoaded" } }
  ],
  "nextCursor": "opaque-token-or-null"
} }
```

当 `nextCursor` 为 `null` 时，你已到达最后一页。

### 把线程组织到分节中

用 `threadSection/create` 创建具名分节，并在 `thread/section/move` 中使用返回的
`section.id`。传 `beforeThreadId` 把线程插入到该分节中另一线程之前，省略则追加。传
`sectionId: null` 把线程从其分节中移除。用 `threadSection/list`、
`threadSection/update` 和 `threadSection/delete` 分页浏览、重命名和删除自定义分节。要固定线程，把它移到 `threadSection/list` 返回的内置 Pinned 分节。

### 管理线程附件

用附件把拉取请求等资源与已存储线程关联。你可以在不恢复线程的情况下管理这些引用。

- `thread/attachment/add` 接受 `threadId`、`attachmentType`、`identityKey` 和 JSON `payload`。再次向同一线程添加相同类型和键会返回既有附件。
- `thread/attachment/list` 分页浏览线程的附件。要查找引用某资源的线程，用其 `attachmentType` 和 `identityKey` 调用 `thread/attachmentOwner/list`。
- `thread/attachment/remove` 接受 `threadId`、`attachmentType` 和 `identityKey`。底层资源仍然可用。
- `thread/attachment/updated` 在关联变化时报告 `created` 或 `deleted` 操作。

### 更新已存储的线程元数据

用 `thread/metadata/update` 修补已存储的线程元数据，而不恢复线程。在 `gitInfo` 中传你想更新的 Git 字段。省略某字段则保留其值，传 `null` 则清除它。
```json
{ "method": "thread/metadata/update", "id": 21, "params": {
  "threadId": "thr_123",
  "gitInfo": { "branch": "feature/sidebar-pr" }
} }
{ "id": 21, "result": {
  "thread": {
    "id": "thr_123",
    "gitInfo": { "sha": null, "branch": "feature/sidebar-pr", "originUrl": null }
  }
} }
```

### 跟踪线程状态变化

已加载线程的运行时状态变化时发出 `thread/status/changed`。负载包含 `threadId` 和新的 `status`。
```json
{
  "method": "thread/status/changed",
  "params": {
    "threadId": "thr_123",
    "status": { "type": "active", "activeFlags": ["waitingOnApproval"] }
  }
}
```

### 列出已加载线程

`thread/loaded/list` 返回当前已加载到内存中的线程 ID。
```json
{ "method": "thread/loaded/list", "id": 21 }
{ "id": 21, "result": { "data": ["thr_123", "thr_456"] } }
```

### 退订已加载线程

`thread/unsubscribe` 移除当前连接对线程的订阅。响应状态是以下之一：

- `unsubscribed`：连接原先已订阅，现在已被移除。
- `notSubscribed`：连接未订阅该线程。
- `notLoaded`：线程未加载。

最后一个订阅者离开后，app-server 默认在线程空闲 60 秒后卸载它。设置
[`thread_unload_delay_secs`](https://learn.chatgpt.com/docs/config-file/config-reference) 可改变该间隔。卸载线程时，app-server 发出状态为 `notLoaded` 的 `thread/status/changed`，以及 `thread/closed` 通知。
```json
{ "method": "thread/unsubscribe", "id": 22, "params": { "threadId": "thr_123" } }
{ "id": 22, "result": { "status": "unsubscribed" } }
```

如果该线程之后过期：
```json
{ "method": "thread/status/changed", "params": {
    "threadId": "thr_123",
    "status": { "type": "notLoaded" }
} }
{ "method": "thread/closed", "params": { "threadId": "thr_123" } }
```

### 归档线程

用 `thread/archive` 把持久化的线程日志（以 JSONL 文件形式存在磁盘上）移入已归档会话目录。归档线程时也会尝试归档尚未归档的已生成后代线程。
```json
{ "method": "thread/archive", "id": 22, "params": { "threadId": "thr_b" } }
{ "id": 22, "result": {} }
{ "method": "thread/archived", "params": { "threadId": "thr_b" } }
{ "method": "thread/archived", "params": { "threadId": "thr_child" } }
```

已归档线程不会出现在之后的 `thread/list` 调用中，除非传 `archived: true`。服务器为每个实际归档的线程发出一条 `thread/archived` 通知；如果某个已生成后代无法归档，请求仍可成功，只是该后代没有归档通知。

### 删除线程

用 `thread/delete` 永久删除持久化的活跃或已归档线程及其生成的后代线程。服务器在返回成功前删除现有 rollout 文件和关联元数据；缺失的 rollout 文件视为已删除。临时根线程不能删除。
```json
{ "method": "thread/delete", "id": 23, "params": { "threadId": "thr_b" } }
{ "id": 23, "result": {} }
{ "method": "thread/deleted", "params": { "threadId": "thr_b" } }
{ "method": "thread/deleted", "params": { "threadId": "thr_child" } }
```

### 取消归档线程

用 `thread/unarchive` 把已归档的线程 rollout 移回活跃会话目录。
```json
{ "method": "thread/unarchive", "id": 24, "params": { "threadId": "thr_b" } }
{ "id": 24, "result": { "thread": { "id": "thr_b", "name": "Bug bash notes" } } }
{ "method": "thread/unarchived", "params": { "threadId": "thr_b" } }
```

### 触发线程压缩

用 `thread/compact/start` 触发线程的手动历史压缩。请求立即返回 `{}`。

app-server 在同一 `threadId` 上以标准 `turn/*` 和 `item/*` 通知发出进度，包括一个 `contextCompaction` 条目生命周期（先 `item/started`，再 `item/completed`）。
```json
{ "method": "thread/compact/start", "id": 25, "params": { "threadId": "thr_b" } }
{ "id": 25, "result": {} }
```

### 运行线程 shell 命令

用 `thread/shellCommand` 运行属于某线程的用户发起 shell 命令。请求立即返回 `{}`，进度通过标准 `turn/*` 和 `item/*` 通知流式发送。

此 API 在沙箱之外运行，拥有完全访问权限，不继承线程的沙箱策略。客户端应仅在用户明确发起命令时暴露它。

如果线程已有活跃回合，命令作为该回合上的辅助操作运行，其格式化输出被注入回合的消息流。如果线程空闲，app-server 为 shell 命令启动一个独立回合。

设置 `timeoutMs` 以毫秒限制执行时间。省略或传
`null` 使用一小时默认值。`0` 请求立即超时；负值会被拒绝。超时不会延迟即时的 RPC 确认。
```json
{ "method": "thread/shellCommand", "id": 26, "params": { "threadId": "thr_b", "command": "git status --short", "timeoutMs": 10000 } }
{ "id": 26, "result": {} }
```

### 清理后台终端

用 `thread/backgroundTerminals/clean` 停止与线程关联的所有正在运行的后台终端。此方法是实验性的，需要 `capabilities.experimentalApi = true`。
```json
{ "method": "thread/backgroundTerminals/clean", "id": 27, "params": { "threadId": "thr_b" } }
{ "id": 27, "result": {} }
```

用 `thread/backgroundTerminals/list` 检视已加载线程正在运行的后台终端。请求支持标准的 `cursor` 和 `limit` 分页，返回的 `processId` 是 app-server 进程 id。此方法是实验性的，需要 `capabilities.experimentalApi = true`：
```json
{ "method": "thread/backgroundTerminals/list", "id": 28, "params": { "threadId": "thr_b" } }
{ "id": 28, "result": { "data": [
  {
    "itemId": "item_456",
    "processId": "42",
    "command": "python3 -m http.server",
    "cwd": "/workspace",
    "osPid": null,
    "cpuPercent": null,
    "rssKb": null
  }
], "nextCursor": null } }
```

用该 `processId` 调用 `thread/backgroundTerminals/terminate` 停止一个后台终端。此方法是实验性的，需要 `capabilities.experimentalApi = true`：
```json
{ "method": "thread/backgroundTerminals/terminate", "id": 29, "params": { "threadId": "thr_b", "processId": "42" } }
{ "id": 29, "result": { "terminated": true } }
```

### 还原线程历史

用 `thread/revert` 从持久化的分页线程对话历史中删除 `beforeTurnId` 及之后的所有回合。它不会还原本地文件变更。线程未加载时先恢复线程。不支持临时线程和带旧版历史的线程。
```json
{ "method": "thread/revert", "id": 30, "params": { "threadId": "thr_b", "beforeTurnId": "turn_456" } }
{ "id": 30, "result": {
  "thread": { "id": "thr_b", "ephemeral": false, "turns": [] },
  "turnsBackwardsCursor": "retained-turn-cursor-or-null",
  "itemsBackwardsCursor": "retained-item-cursor-or-null"
} }
{ "method": "thread/reverted", "params": { "threadId": "thr_b" } }
```

返回的 `thread.turns` 始终为空。用返回的游标配合
`thread/turns/list` 或 `thread/items/list` 及 `sortDirection: "desc"` 加载保留的历史，包括游标锚点。

`thread/rollback` 已移除，会返回未知方法错误。较旧的已保存线程中已有的回滚标记仍可读取。

## 回合

`input` 字段接受条目列表：

- `{ "type": "text", "text": "Explain this diff" }`
- `{ "type": "image", "url": "https://.../design.png" }`
- `{ "type": "localImage", "path": "/tmp/screenshot.png" }`

可以按回合覆盖配置设置（模型、effort、`cwd`、沙箱策略、摘要）。指定后，这些设置成为同一线程后续回合的默认值。`outputSchema` 只对当前回合生效。对于 `sandboxPolicy.type = "externalSandbox"`，把 `networkAccess` 设为 `restricted` 或 `enabled`；对于 `workspaceWrite`，`networkAccess` 仍是布尔值。

对于 `turn/start.collaborationMode`，`settings.developer_instructions: null` 表示「使用所选模式的内置指令」，而不是清除模式指令。

### 沙箱读取权限（`ReadOnlyAccess`）

`sandboxPolicy` 支持显式的读取权限控制：

- `readOnly`：可选的 `access`（默认为 `{ "type": "fullAccess" }`，或受限根目录）。
- `workspaceWrite`：可选的 `readOnlyAccess`（默认为 `{ "type": "fullAccess" }`，或受限根目录）。

受限读取权限的结构：
```json
{
  "type": "restricted",
  "includePlatformDefaults": true,
  "readableRoots": ["/Users/me/shared-read-only"]
}
```

在 macOS 上，`includePlatformDefaults: true` 会为受限读取会话追加一套精选的平台默认 Seatbelt 策略。这提高了工具兼容性，同时不会广泛允许访问整个 `/System`。

示例：
```json
{ "type": "readOnly", "access": { "type": "fullAccess" } }
```
```json
{
  "type": "workspaceWrite",
  "writableRoots": ["/Users/me/project"],
  "readOnlyAccess": {
    "type": "restricted",
    "includePlatformDefaults": true,
    "readableRoots": ["/Users/me/shared-read-only"]
  },
  "networkAccess": false
}
```

### 启动回合
```json
{ "method": "turn/start", "id": 30, "params": {
  "threadId": "thr_123",
  "input": [ { "type": "text", "text": "Run tests" } ],
  "cwd": "/Users/me/project",
  "approvalPolicy": "on-request",
  "sandboxPolicy": {
    "type": "workspaceWrite",
    "writableRoots": ["/Users/me/project"],
    "networkAccess": true
  },
  "model": "gpt-6.1-sol",
  "effort": "medium",
  "summary": "concise",
  "outputSchema": {
    "type": "object",
    "properties": { "answer": { "type": "string" } },
    "required": ["answer"],
    "additionalProperties": false
  }
} }
{ "id": 30, "result": { "turn": { "id": "turn_456", "status": "inProgress", "items": [], "error": null } } }
```

设置 `serviceTierForTurn` 可为一个新回合覆盖服务层级。标准速度用 `"default"`，或省略字段以继承线程的层级。要同时改变本回合和之后回合的层级，设置 `serviceTier`。

要带着你的客户端运行过的工具输出启动回合，传 `toolOutput`，包含非空的 `name`、可选的 `namespace`，以及字符串 `output` 或内容条目数组。把 `input` 设为空数组；不能把 `toolOutput` 与非空用户输入混用。
```json
{
  "method": "turn/start",
  "id": 31,
  "params": {
    "threadId": "thr_123",
    "input": [],
    "toolOutput": {
      "name": "run_tests",
      "namespace": null,
      "output": "All 42 tests passed."
    }
  }
}
```

该输出在对话中仍是工具输出，在通知和持久化历史中显示为
`functionCallOutput` 条目。如果常规回合已在进行中，Codex 会为该回合排队此输出。

### 向线程注入条目

用 `thread/inject_items` 把预构建的 Responses API 条目追加到已加载线程的提示历史中，而不启动用户回合。这些条目会持久化到 rollout，并包含在后续模型请求中。
```json
{ "method": "thread/inject_items", "id": 31, "params": {
  "threadId": "thr_123",
  "items": [
    {
      "type": "message",
      "role": "assistant",
      "content": [{ "type": "output_text", "text": "Previously computed context." }]
    }
  ]
} }
{ "id": 31, "result": {} }
```

### 驾驭进行中的回合

用 `turn/steer` 向当前进行中的回合追加更多用户输入。

- 包含 `expectedTurnId`；它必须与活跃回合 id 匹配。
- 如果线程上没有活跃回合，请求失败。
- `turn/steer` 不发出新的 `turn/started` 通知。
- `turn/steer` 不接受回合级覆盖（`model`、`cwd`、`sandboxPolicy` 或 `outputSchema`）。
```json
{ "method": "turn/steer", "id": 32, "params": {
  "threadId": "thr_123",
  "input": [ { "type": "text", "text": "Actually focus on failing tests first." } ],
  "expectedTurnId": "turn_456"
} }
{ "id": 32, "result": { "turnId": "turn_456" } }
```

### 启动回合（调用 skill）

在文本输入中包含 `$<skill-name>`，并同时添加 `skill` 输入条目，即可显式调用一个 skill。
```json
{ "method": "turn/start", "id": 33, "params": {
  "threadId": "thr_123",
  "input": [
    { "type": "text", "text": "$skill-creator Add a new skill for triaging flaky CI and include step-by-step usage." },
    { "type": "skill", "name": "skill-creator", "path": "/Users/me/.codex/skills/skill-creator/SKILL.md" }
  ]
} }
{ "id": 33, "result": { "turn": { "id": "turn_457", "status": "inProgress", "items": [], "error": null } } }
```

### 中断回合
```json
{ "method": "turn/interrupt", "id": 31, "params": { "threadId": "thr_123", "turnId": "turn_456" } }
{ "id": 31, "result": {} }
```

On success, the turn finishes with `status: "interrupted"`.

成功时，回合以 `status: "interrupted"` 结束。

## 审查

`review/start` 为线程运行 Codex 审查者并流式发送审查条目。目标包括：

- `uncommittedChanges`
- `baseBranch`（与某个分支做 diff）
- `commit`（审查特定提交）
- `custom`（自由格式指令）

`review/start` 在提供的线程上运行审查。省略 `delivery` 或传
`"inline"`。要运行独立审查，用 `thread/fork` 包含既有历史，或用 `thread/start` 开新线程。然后用新线程 ID 调用 `review/start`。

示例请求/响应：
```json
{ "method": "review/start", "id": 40, "params": {
  "threadId": "thr_123",
  "delivery": "inline",
  "target": { "type": "commit", "sha": "1234567deadbeef", "title": "Polish tui colors" }
} }
{ "id": 40, "result": {
  "turn": {
    "id": "turn_900",
    "status": "inProgress",
    "items": [
      { "type": "userMessage", "id": "turn_900", "content": [ { "type": "text", "text": "Review commit 1234567: Polish tui colors" } ] }
    ],
    "error": null
  },
  "reviewThreadId": "thr_123"
} }
```

Codex 流式发送通常的 `turn/started` 通知，随后是一个带 `enteredReviewMode` 条目的 `item/started`：
```json
{
  "method": "item/started",
  "params": {
    "item": {
      "type": "enteredReviewMode",
      "id": "turn_900",
      "review": "current changes"
    }
  }
}
```

审查者完成后，服务器发出 `item/started` 和 `item/completed`，其中包含带最终审查文本的 `exitedReviewMode` 条目：
```json
{
  "method": "item/completed",
  "params": {
    "item": {
      "type": "exitedReviewMode",
      "id": "turn_900",
      "review": "Looks solid overall..."
    }
  }
}
```

用此通知在客户端渲染审查者输出。

## 进程执行

`process/*` 是实验性的显式进程控制 API。它需要
`capabilities.experimentalApi = true`，并在 Codex 沙箱之外运行。仅当你的客户端有意在没有沙箱的情况下暴露本地进程控制时才使用它。

用 `process/spawn` 启动进程并提供 `processHandle`，然后在该句柄上发送 stdin、调整大小和终止请求。输出通过
`process/outputDelta` 通知流式发送，完成通过
`process/exited` 流式发送。
```json
{ "method": "process/spawn", "id": 48, "params": {
  "command": ["python3", "-m", "pytest", "-q"],
  "processHandle": "pytest-1",
  "cwd": "/Users/me/project",
  "tty": true
} }
{ "id": 48, "result": {} }
{ "method": "process/outputDelta", "params": {
  "processHandle": "pytest-1",
  "stream": "stdout",
  "deltaBase64": "Li4u"
} }
{ "method": "process/exited", "params": {
  "processHandle": "pytest-1",
  "exitCode": 0
} }
```

用 `process/writeStdin` 配合 `deltaBase64`、`closeStdin` 或两者发送输入。用 `process/resizePty` 处理 PTY 调整大小事件，用 `process/kill` 终止正在运行的进程。

## 命令执行

`command/exec` 在服务器沙箱下运行单条命令（`argv` 数组），不创建线程。
```json
{ "method": "command/exec", "id": 50, "params": {
  "command": ["ls", "-la"],
  "cwd": "/Users/me/project",
  "sandboxPolicy": { "type": "workspaceWrite" },
  "timeoutMs": 10000
} }
{ "id": 50, "result": { "exitCode": 0, "stdout": "...", "stderr": "" } }
```

如果你已为服务器进程加沙箱，并希望 Codex 跳过自己的沙箱强制执行，使用 `sandboxPolicy.type = "externalSandbox"`。对于外部沙箱模式，把 `networkAccess` 设为 `restricted`（默认）或 `enabled`。对于 `readOnly` 和 `workspaceWrite`，使用上面显示的相同可选 `access` / `readOnlyAccess` 结构。

说明：

- 服务器拒绝空的 `command` 数组。
- `sandboxPolicy` 接受与 `turn/start` 相同的结构（例如 `dangerFullAccess`、`readOnly`、`workspaceWrite`、`externalSandbox`）。
- 省略时，`timeoutMs` 回退到服务器默认值。
- 对由 PTY 支撑的会话设 `tty: true`，当你计划后续调用 `command/exec/write`、`command/exec/resize` 或 `command/exec/terminate` 时使用 `processId`。
- 设 `streamStdoutStderr: true` 以在命令运行时接收 `command/exec/outputDelta` 通知。

### 读取管理员要求（`configRequirements/read`）

用 `configRequirements/read` 检视从 `requirements.toml` 和/或 MDM 加载的生效管理员要求。
```json
{ "method": "configRequirements/read", "id": 52, "params": {} }
{ "id": 52, "result": {
  "requirements": {
    "allowedApprovalPolicies": ["on-request", "never"],
    "allowedSandboxModes": ["read-only", "workspace-write"],
    "featureRequirements": {
      "unified_exec": false
    }
  }
} }
```

未配置任何要求时，`result.requirements` 为 `null`。
`result.supportsIndependentSpeedModes` 为 `true` 时，`fast_mode` 和
`ultrafast_mode` 要求独立生效。较旧的服务器省略此字段，并对两者都使用 `fast_mode`。支持的键和值见
[`requirements.toml` 参考](https://learn.chatgpt.com/docs/config-file/config-reference#requirementstoml)。

### Windows 沙箱设置（`windowsSandbox/setupStart`）

在提示进行设置之前先调用 `windowsSandbox/readiness`。MXC 和已配置的旧版沙箱都可以返回 `ready`。如果旧版沙箱返回
`updateRequired`，调用 `windowsSandbox/setupStart` 以异步开始设置。如果 Windows 沙箱被禁用或宿主运行其他操作系统，就绪检查返回 `notConfigured`。
```json
{ "method": "windowsSandbox/setupStart", "id": 53, "params": { "mode": "elevated" } }
{ "id": 53, "result": { "started": true } }
```

app-server 在后台开始设置，稍后发出完成通知：
```json
{
  "method": "windowsSandbox/setupCompleted",
  "params": { "mode": "elevated", "success": true, "error": null }
}
```

模式：

- `elevated` - 运行提权的 Windows 沙箱设置路径。
- `unelevated` - 运行旧版设置/预检路径。

## 文件系统

v2 文件系统 API 操作绝对路径。客户端需要在文件或目录变化后使界面状态失效时，使用 `fs/watch`。
```json
{ "method": "fs/watch", "id": 54, "params": {
  "watchId": "0195ec6b-1d6f-7c2e-8c7a-56f2c4a8b9d1",
  "path": "/Users/me/project/.git/HEAD"
} }
{ "id": 54, "result": { "path": "/Users/me/project/.git/HEAD" } }
{ "method": "fs/changed", "params": {
  "watchId": "0195ec6b-1d6f-7c2e-8c7a-56f2c4a8b9d1",
  "changedPaths": ["/Users/me/project/.git/HEAD"]
} }
{ "method": "fs/unwatch", "id": 55, "params": {
  "watchId": "0195ec6b-1d6f-7c2e-8c7a-56f2c4a8b9d1"
} }
{ "id": 55, "result": {} }
```

监视文件会为该文件路径发出 `fs/changed`，包括通过替换或重命名操作带来的更新。

## 事件

事件通知是服务器发起的流，用于线程生命周期、回合生命周期及其中的条目。启动或恢复线程后，持续读取活跃传输流中的 `thread/started`、`thread/archived`、`thread/unarchived`、`thread/closed`、`thread/status/changed`、`turn/*`、`item/*` 和 `serverRequest/resolved` 通知。

### 通知退订

客户端可以通过在 `initialize.params.capabilities.optOutNotificationMethods` 中发送精确的方法名，按连接抑制特定通知。

- 仅精确匹配：`item/agentMessage/delta` 只抑制该方法。
- 未知方法名会被忽略。
- 适用于当前的 `thread/*`、`turn/*`、`item/*` 及相关 v2 通知。
- 不适用于请求、响应或错误。

### 模糊文件搜索事件（实验性）

模糊文件搜索会话 API 会按查询发出通知：

- `fuzzyFileSearch/sessionUpdated` - `{ sessionId, query, files }`，包含活动查询的当前匹配项。
- `fuzzyFileSearch/sessionCompleted` - `{ sessionId }`，在该查询的索引和匹配完成后发出。

### 警告事件

- `configWarning` - `{ summary, details?, path?, range? }`，用于可恢复的配置或初始化问题。
- `warning` - `{ threadId?, message }`，用于非致命的运行时警告。

### Windows 沙箱设置事件

- `windowsSandbox/setupCompleted` - `{ mode, success, error }`，在 `windowsSandbox/setupStart` 请求完成后发出。

### 回合事件

- `turn/started` - `{ turn }`，包含回合 id、空 `items` 和 `status: "inProgress"`。
- `turn/completed` - `{ turn }`，其中 `turn.status` 为 `completed`、`interrupted` 或 `failed`；失败携带 `{ error: { message, codexErrorInfo?, additionalDetails? } }`。
- `turn/diff/updated` - `{ threadId, turnId, diff }`，包含回合中每个文件变更的最新聚合统一 diff。
- `turn/plan/updated` - `{ turnId, explanation?, plan }`，在 agent 分享或更改计划时发出；每个 `plan` 条目为 `{ step, status }`，`status` 为 `pending`、`inProgress` 或 `completed`。
- `hook/started` 和 `hook/completed` - `{ threadId, turnId?, run }`，在同步生命周期 hook 开始及其最终运行摘要可用时发出。异步 hook 不发出这些通知。
- `model/safetyBuffering/updated` - `{ threadId, turnId, model, useCases, reasons, showBufferingUi, fasterModel }`，在响应进入临时安全缓冲时发出。
- `model/rerouted` - `{ threadId, turnId, fromModel, toModel, reason }`，在服务把请求路由到另一模型时发出。
- `model/verification` - `{ threadId, turnId, verifications }`，在服务要求额外账号验证时发出。
- `thread/tokenUsage/updated` - 活跃线程的用量更新。

`turn/diff/updated` 和 `turn/plan/updated` 目前即使条目事件在流式发送，也包含空 `items` 数组。请以 `item/*` 通知作为回合条目的权威来源。

### 条目

`ThreadItem` 是回合响应和 `item/*` 通知中携带的带标签联合类型。常见条目类型包括：

- `userMessage` - `{id, content}`，其中 `content` 是用户输入列表（`text`、`image` 或 `localImage`）。
- `functionCallOutput` - `{id, name, namespace, output}`，用于通过 `turn/start.toolOutput` 提供的独立工具输出。`namespace` 可以为 `null`。
- `agentMessage` - `{id, text, phase?}`，包含累积的 agent 回复。存在时，`phase` 使用 Responses API 线上值（`commentary`、`partial_answer`、`final_answer`）。`partial_answer` 是稳定的答案文本，之后可能还有更多输出或工具。
- `plan` - `{id, text}`，包含计划模式下的提议计划文本。把 `item/completed` 中最终的 `plan` 条目视为权威。
- `reasoning` - `{id, summary, content}`，其中 `summary` 保存流式推理摘要，`content` 保存原始推理块。
- `commandExecution` - `{id, command, cwd, status, commandActions, aggregatedOutput?, exitCode?, durationMs?}`。
- `fileChange` - `{id, changes, status}`，描述提议的编辑；`changes` 列出 `{path, kind, diff}`。
- `mcpToolCall` - 记录调用的 `id`、`server`、`tool`、`status` 和 `arguments`。
  调用还包含 `appContext`、`mcpAppUi`、`pluginId`、`readOnlyHint`、`result`、`error` 和 `durationMs`。这些字段都可以为 `null`。旧版 `mcpAppResourceUri` 字段是可选的。
  对于受信任的 MCP app，`appContext` 包含 `connectorId`。它的其他字段（`linkId`、`resourceUri`、`appName` 和 `actionName`）可以为 `null`。
  当工具描述符指定资源 URI 和显示模式（`inline` 或 `fullscreen`）时，`mcpAppUi` 包含 `resourceUri` 和 `preferredModelDisplayMode`。对于保存时没有此展示元数据的调用，app-server 对 `mcpAppUi` 返回 `null`。
- `dynamicToolCall` - `{id, tool, arguments, status, contentItems?, success?, durationMs?}`，用于客户端执行的动态工具调用。
- `collabToolCall` - `{id, tool, status, senderThreadId, receiverThreadId?, newThreadId?, prompt?, agentStatus?}`。
- `webSearch` - `{id, query, action?}`，用于 agent 发出的网络搜索请求。
- `imageView` - `{id, path}`，在 agent 调用图像查看器工具时发出。
- `enteredReviewMode` - `{id, review}`，在审查者开始时发送。
- `exitedReviewMode` - `{id, review}`，在审查者完成时发出。
- `contextCompaction` - `{id}`，在 Codex 压缩对话历史时发出。

对于 `webSearch.action`，动作 `type` 可以是 `search`（`query?`、`queries?`）、`openPage`（`url?`）或 `findInPage`（`url?`、`pattern?`）。

app server 弃用旧的 `thread/compacted` 通知；请改用 `contextCompaction` 条目。

所有条目都会发出两个共享的生命周期事件：

- `item/started` - 新工作单元开始时发出完整 `item`；`item.id` 与增量使用的 `itemId` 匹配。
- `item/completed` - 工作完成后发送最终 `item`；把它视为权威状态。

### 条目增量

- `item/agentMessage/delta` - 追加 agent 消息的流式文本。
- `item/plan/delta` - 流式发送提议的计划文本。最终的 `plan` 条目可能不完全等于拼接后的增量。
- `item/reasoning/summaryTextDelta` - 流式发送可读的推理摘要；新摘要节开始时 `summaryIndex` 递增。
- `item/reasoning/summaryPartAdded` - 标记推理摘要节之间的边界。
- `item/reasoning/textDelta` - 流式发送原始推理文本（模型支持时）。
- `item/commandExecution/outputDelta` - 流式发送命令的 stdout/stderr；按顺序追加增量。
- `item/fileChange/outputDelta` - 已弃用的兼容通知，用于旧版 `apply_patch` 文本输出。当前 app-server 版本不再发出它；请改用 `fileChange` 条目和 `turn/diff/updated`。

## 错误

app-server 在优雅关闭期间拒绝新工作时，返回代码为 `-32600`、`data.reason` 为 `serverShuttingDown` 的 JSON-RPC
错误。

`error` 通知包含带 `message` 和可选 `additionalDetails` 的嵌套 `error` 对象。其 `codexErrorInfo` 字段可以为 `null`。
如果 `willRetry` 为 `true`，服务器会重试，回合保持活跃。失败的回合以 `status: "failed"` 结束。常见的 `codexErrorInfo` 值包括
`contextWindowExceeded`、`usageLimitExceeded`、`badRequest`、`unauthorized`
和 `sandboxError`。对于上游请求失败，该值可以是
`{ "httpConnectionFailed": { "httpStatusCode": 503 } }` 之类的对象。

## 审批

取决于用户的 Codex 设置，命令执行和文件变更可能需要审批。app-server 向客户端发送服务器发起的 JSON-RPC 请求，客户端用决策负载响应。

- 命令执行决策：`accept`、`acceptForSession`、`decline`、`cancel`，或 `{ "acceptWithExecpolicyAmendment": { "execpolicy_amendment": ["cmd", "..."] } }`。
- 文件变更决策：`accept`、`acceptForSession`、`decline`、`cancel`。

- 请求包含 `threadId` 和 `turnId` - 用它们把界面状态限定到活跃对话。
- 服务器恢复或拒绝该工作，并以 `item/completed` 结束条目。

### 命令执行审批

消息顺序：

1. `item/started` 显示待处理的 `commandExecution` 条目，包含 `command`、`cwd` 及其他字段。
2. `item/commandExecution/requestApproval` 包含 `itemId`、`threadId`、`turnId`、可选 `reason`、可选 `command`、可选 `cwd`、可选 `commandActions`、可选 `proposedExecpolicyAmendment`、可选 `networkApprovalContext` 和可选 `availableDecisions`。当 `initialize.params.capabilities.experimentalApi = true` 时，负载还可包含实验性的 `additionalPermissions`，描述请求的按命令沙箱访问权限。`additionalPermissions` 内的任何文件系统路径在线上都是绝对路径。
3. 客户端用上述命令执行审批决策之一响应。
4. `serverRequest/resolved` 确认待处理请求已被应答或清除。
5. `item/completed` 返回最终的 `commandExecution` 条目，`status` 为 `completed | failed | declined`。

存在 `networkApprovalContext` 时，提示针对的是受管网络访问（不是通用的 shell 命令审批）。当前 v2 schema 暴露目标 `host` 和 `protocol`；客户端应渲染网络专用提示，不要依赖 `command` 是用户可理解的 shell 命令预览。

Codex 按目标（`host`、协议和端口）对并发的网络审批提示分组。因此 app-server 可能发送一个提示，解除对同一目标多个排队请求的阻塞，而同一主机的不同端口会被分别处理。

### 文件变更审批

消息顺序：

1. `item/started` 发出 `fileChange` 条目，包含提议的 `changes` 和 `status: "inProgress"`。
2. `item/fileChange/requestApproval` 包含 `itemId`、`threadId`、`turnId`、可选 `reason` 和可选 `grantRoot`。
3. 客户端用上述文件变更审批决策之一响应。
4. `serverRequest/resolved` 确认待处理请求已被应答或清除。
5. `item/completed` 返回最终的 `fileChange` 条目，`status` 为 `completed | failed | declined`。

### `tool/requestUserInput`

当客户端响应 `item/tool/requestUserInput` 时，app-server 发出带 `{ threadId, requestId }` 的 `serverRequest/resolved`。如果待处理请求在客户端应答之前因回合开始、回合完成或回合中断而被清除，服务器也会为该清理发出同一通知。

请求参数包含 `autoResolutionMs`，为整数毫秒超时或
`null`。存在时，宿主客户端可以在用户未应答的情况下于该间隔后自动解决提示。

### 权限请求

内置的 `request_permissions` 工具发送
`item/permissions/requestApproval`，包含 `threadId`、`turnId`、`itemId`、
`environmentId`、`cwd`、可选 `reason`，以及请求的网络或文件系统权限。用只包含已授予子集的 `permissions` 响应。
把 `scope` 设为 `"session"` 可把授权持久化到同一会话的后续回合；省略它或使用 `"turn"` 则为回合范围的授权。未请求的权限会被忽略。

### MCP 服务器征询请求

MCP 服务器可以用 `mcpServer/elicitation/request` 中断回合。请求包含 `threadId`、可选 `turnId`、`serverName`，以及以下请求形态之一：

- `mode: "form"` 或 `mode: "openai/form"`，带 `message` 和 `requestedSchema`。
- `mode: "url"`，带 `message`、`url` 和 `elicitationId`。

用 `action: "accept"` 和请求的 `content` 响应，或用
`action: "decline"` 或 `"cancel"` 及 `content: null` 响应。app-server 随后发出 `serverRequest/resolved`。要接收 `openai/form` 变体，用
`initialize.params.capabilities.mcpServerOpenaiFormElicitation` 选择加入。

### 动态工具调用（实验性）

`thread/start` 上的 `dynamicTools` 及相应的 `item/tool/call` 请求或响应流程都是实验性 API。

动态工具名和命名空间名必须遵循 Responses API 命名约束。避免使用内置 Codex 工具保留的命名空间名。

回合中调用动态工具时，app-server 发出：

1. `item/started`，`item.type = "dynamicToolCall"`、`status = "inProgress"`，并包含 `tool` 和 `arguments`。
2. `item/tool/call` 作为服务器请求发送给客户端。
3. 客户端响应负载，包含返回的内容条目。
4. `item/completed`，`item.type = "dynamicToolCall"`，包含最终 `status`，以及返回的任何 `contentItems` 或 `success` 值。

### MCP 工具调用审批（app）

App（连接器）工具调用也可能需要审批。当 app 工具调用有副作用时，服务器可能用 `tool/requestUserInput` 及 **接受**、**拒绝** 和 **取消** 等选项征询审批。破坏性工具注解始终触发审批，即使该工具同时公布了较低权限的提示。如果用户拒绝或取消，相关 `mcpToolCall` 条目以错误完成，而不是运行该工具。

## Skills

在用户文本输入中包含 `$<skill-name>` 即可调用 skill。添加 `skill` 输入条目（推荐），以便服务器注入完整 skill 指令，而不是依赖模型解析名称。
```json
{
  "method": "turn/start",
  "id": 101,
  "params": {
    "threadId": "thread-1",
    "input": [
      {
        "type": "text",
        "text": "$skill-creator Add a new skill for triaging flaky CI."
      },
      {
        "type": "skill",
        "name": "skill-creator",
        "path": "/Users/me/.codex/skills/skill-creator/SKILL.md"
      }
    ]
  }
}
```

如果省略 `skill` 条目，模型仍会解析 `$<skill-name>` 标记并尝试定位该 skill，这会增加延迟。

示例：
```text
$skill-creator Add a new skill for triaging flaky CI and include step-by-step usage.
```


用 `skills/list` 获取可用 skill（可选按 `cwds` 限定范围，并可带 `forceReload`）。还可以包含 `perCwdExtraUserRoots`，把额外绝对路径作为特定 `cwd` 值的 `user` 范围扫描。app-server 忽略 `cwd` 不在 `cwds` 中的条目。`skills/list` 可能按 `cwd` 复用缓存结果；设 `forceReload: true` 从磁盘刷新。存在时，服务器从 `SKILL.json` 读取 `interface` 和 `dependencies`。
```json
{ "method": "skills/list", "id": 25, "params": {
  "cwds": ["/Users/me/project", "/Users/me/other-project"],
  "forceReload": true,
  "perCwdExtraUserRoots": [
    {
      "cwd": "/Users/me/project",
      "extraUserRoots": ["/Users/me/shared-skills"]
    }
  ]
} }
{ "id": 25, "result": {
  "data": [{
    "cwd": "/Users/me/project",
    "skills": [
      {
        "name": "skill-creator",
        "description": "Create or update a Codex skill",
        "enabled": true,
        "interface": {
          "displayName": "Skill Creator",
          "shortDescription": "Create or update a Codex skill"
        },
        "dependencies": {
          "tools": [
            {
              "type": "env_var",
              "value": "GITHUB_TOKEN",
              "description": "GitHub API token"
            },
            {
              "type": "mcp",
              "value": "github",
              "transport": "streamable_http",
              "url": "https://example.com/mcp"
            }
          ]
        }
      }
    ],
    "errors": []
  }]
} }
```

受监视的本地 skill 文件变化时，服务器还会发出 `skills/changed` 通知。把它当作失效信号，在需要时用当前参数重新运行 `skills/list`。

按路径启用或禁用 skill：
```json
{
  "method": "skills/config/write",
  "id": 26,
  "params": {
    "path": "/Users/me/.codex/skills/skill-creator/SKILL.md",
    "enabled": false
  }
}
```

## App（连接器）

用 `app/installed` 读取最近一次提交的已安装 app 运行时快照。每个结果包含 app 的 `id`、`runtimeName`（或 `null`）、有效
`enabled` 状态和 `callable` 状态。只有当有效配置启用了 app，且至少一个模型可见工具符合 app 与工具策略时，app 才是可调用的。
```json
{
  "method": "app/installed",
  "id": 49,
  "params": {
    "threadId": "thread-1",
    "forceRefresh": false
  }
}
{
  "id": 49,
  "result": {
    "apps": [
      {
        "id": "demo-app",
        "runtimeName": "Demo App",
        "enabled": true,
        "callable": true
      }
    ]
  }
}
```

省略 `threadId` 则使用全局配置，而不是已加载线程的配置。设 `forceRefresh: true` 在读取前刷新连接器运行时快照。全局或工作区策略阻止 app 访问时，已观测到的 app 仍可能出现，但 `enabled` 和 `callable` 为 `false`。

用 `app/list` 获取可用 app。在 CLI/TUI 中，`/apps` 是面向用户的选择器；在自定义客户端中，直接调用 `app/list`。每个条目同时包含 `isAccessible`（用户可用）和 `isEnabled`（在 `config.toml` 中已启用），以便客户端区分安装/访问状态与本地启用状态。App 条目还可以包含可选的 `branding`、`appMetadata` 和 `labels` 字段。
```json
{ "method": "app/list", "id": 50, "params": {
  "cursor": null,
  "limit": 50,
  "threadId": "thread-1",
  "forceRefetch": false
} }
{ "id": 50, "result": {
  "data": [
    {
      "id": "demo-app",
      "name": "Demo App",
      "description": "Example connector for documentation.",
      "logoUrl": "https://example.com/demo-app.png",
      "logoUrlDark": null,
      "distributionChannel": null,
      "branding": null,
      "appMetadata": null,
      "labels": null,
      "installUrl": "https://chatgpt.com/apps/demo-app/demo-app",
      "isAccessible": true,
      "isEnabled": true
    }
  ],
  "nextCursor": null
} }
```

如果提供 `threadId`，app 功能门控（`features.apps`）使用该线程的配置快照。省略时，app-server 使用最新的全局配置。

`app/list` 在可访问 app 和目录 app 都加载完成后返回。设 `forceRefetch: true` 绕过 app 缓存并获取新数据。缓存条目只在刷新成功时替换。

两个来源（可访问 app 或目录 app）任一加载完成时，服务器还会发出 `app/list/updated` 通知。每条通知包含最新合并后的 app 列表。
```json
{
  "method": "app/list/updated",
  "params": {
    "data": [
      {
        "id": "demo-app",
        "name": "Demo App",
        "description": "Example connector for documentation.",
        "logoUrl": "https://example.com/demo-app.png",
        "logoUrlDark": null,
        "distributionChannel": null,
        "branding": null,
        "appMetadata": null,
        "labels": null,
        "installUrl": "https://chatgpt.com/apps/demo-app/demo-app",
        "isAccessible": true,
        "isEnabled": true
      }
    ]
  }
}
```

当你知道 app id，且需要 app 元数据而非已安装运行时状态时，使用 `app/read`。最多传 100 个 `appIds`。服务器对每个重复 id 只保留第一次出现，并在 `apps` 和 `missingAppIds` 中保持该顺序。未知或不可访问的 app 会在 `missingAppIds` 中返回，不会让整个请求失败。
```json
{
  "method": "app/read",
  "id": 52,
  "params": {
    "appIds": ["demo-app", "missing-app"],
    "includeTools": true
  }
}
{
  "id": 52,
  "result": {
    "apps": [
      {
        "id": "demo-app",
        "name": "Demo App",
        "description": "Example connector for documentation.",
        "iconUrl": null,
        "iconUrlDark": null,
        "distributionChannel": null,
        "installUrl": null,
        "pluginDisplayNames": [],
        "toolSummaries": [
          {
            "name": "search",
            "title": "Search",
            "description": "Search the app.",
            "isEnabled": true,
            "disabledReason": null,
            "isReadOnly": true
          }
        ]
      }
    ],
    "missingAppIds": ["missing-app"]
  }
}
```

设 `includeTools: true` 请求仅用于展示的公开工具摘要。元数据响应不包含已安装 app 的运行时状态，也不授权工具调用；用 `app/installed` 检查有效的 `enabled` 和 `callable` 状态。

在文本输入中插入 `$<app-slug>`，并添加带 `app://<id>` 路径的 `mention` 输入条目（推荐），即可调用 app。
```json
{
  "method": "turn/start",
  "id": 51,
  "params": {
    "threadId": "thread-1",
    "input": [
      {
        "type": "text",
        "text": "$demo-app Pull the latest updates from the team."
      },
      {
        "type": "mention",
        "name": "Demo App",
        "path": "app://demo-app"
      }
    ]
  }
}
```

### App 设置的 Config RPC 示例

用 `config/read`、`config/value/write` 和 `config/batchWrite` 检视或更新 `config.toml` 中的 app 控制项。

读取有效的 app 配置结构（包括 `_default` 和按工具覆盖项）：
```json
{ "method": "config/read", "id": 60, "params": { "includeLayers": false } }
{ "id": 60, "result": {
  "config": {
    "apps": {
      "_default": {
        "enabled": true,
        "destructive_enabled": true,
        "open_world_enabled": true,
        "approvals_reviewer": "user",
        "default_tools_approval_mode": "auto"
      },
      "google_drive": {
        "enabled": true,
        "destructive_enabled": false,
        "approvals_reviewer": "auto_review",
        "default_tools_approval_mode": "prompt",
        "tools": {
          "files/delete": { "enabled": false, "approval_mode": "approve" }
        }
      }
    }
  }
} }
```

`apps._default.approvals_reviewer` 设置所有 app 的审查者，除非按 app 的值覆盖它。两者都省略时，app 继承顶层 `approvals_reviewer` 值。用 `apps.<id>.tools.<tool>.approvals_reviewer` 为单个工具选择审查者。`apps._default.default_tools_approval_mode` 为没有按 app 或按工具覆盖的工具设置回退审批模式。受管审批模式要求会覆盖工具审批模式设置。

更新单个 app 设置：
```json
{
  "method": "config/value/write",
  "id": 61,
  "params": {
    "keyPath": "apps.google_drive.default_tools_approval_mode",
    "value": "prompt",
    "mergeStrategy": "replace"
  }
}
```

以原子方式应用多个 app 编辑：
```json
{
  "method": "config/batchWrite",
  "id": 62,
  "params": {
    "edits": [
      {
        "keyPath": "apps._default.destructive_enabled",
        "value": false,
        "mergeStrategy": "upsert"
      },
      {
        "keyPath": "apps.google_drive.tools.files/delete.approval_mode",
        "value": "approve",
        "mergeStrategy": "upsert"
      }
    ]
  }
}
```

### 检测并导入外部 agent 配置

用 `externalAgentConfig/detect` 发现可迁移的外部 agent 产物，然后把选定条目传给 `externalAgentConfig/import`。

检测示例：
```json
{ "method": "externalAgentConfig/detect", "id": 63, "params": {
  "includeHome": true,
  "cwds": ["/Users/me/project"]
} }
{ "id": 63, "result": {
  "items": [
    {
      "itemType": "AGENTS_MD",
      "description": "Import /Users/me/project/CLAUDE.md to /Users/me/project/AGENTS.md.",
      "cwd": "/Users/me/project"
    },
    {
      "itemType": "SKILLS",
      "description": "Copy skill folders from /Users/me/.claude/skills to /Users/me/.agents/skills.",
      "cwd": null
    }
  ]
} }
```

导入示例：
```json
{ "method": "externalAgentConfig/import", "id": 64, "params": {
  "migrationItems": [
    {
      "itemType": "AGENTS_MD",
      "description": "Import /Users/me/project/CLAUDE.md to /Users/me/project/AGENTS.md.",
      "cwd": "/Users/me/project"
    }
  ],
  "source": "claude-code"
} }
{ "id": 64, "result": { "importId": "8ae96ff3-3425-4f4c-8772-b6fd61502868" } }
```

可选的顶层 `source` 导入参数用于标注生成所选迁移条目的产品。

服务器在条目类型完成时发出 `externalAgentConfig/import/progress`，
并在所有同步和后台导入完成后发出 `externalAgentConfig/import/completed`。这些通知包含与响应相同的 `importId`，以及按类型列出 `successes` 和 `failures` 的 `itemTypeResults`。
完成通知可能在响应之后立即到达，也可能在后台远程导入完成后到达。
```json
{ "method": "externalAgentConfig/import/progress", "params": {
  "importId": "8ae96ff3-3425-4f4c-8772-b6fd61502868",
  "itemTypeResults": [
    {
      "itemType": "AGENTS_MD",
      "successes": [
        { "itemType": "AGENTS_MD", "cwd": "/Users/me/project", "source": null, "target": "/Users/me/project/AGENTS.md" }
      ],
      "failures": []
    }
  ]
} }
{ "method": "externalAgentConfig/import/completed", "params": {
  "importId": "8ae96ff3-3425-4f4c-8772-b6fd61502868",
  "itemTypeResults": [
    {
      "itemType": "AGENTS_MD",
      "successes": [
        { "itemType": "AGENTS_MD", "cwd": "/Users/me/project", "source": null, "target": "/Users/me/project/AGENTS.md" }
      ],
      "failures": []
    }
  ]
} }
```

读取之前已完成的导入：
```json
{ "method": "externalAgentConfig/import/readHistories", "id": 65 }
{ "id": 65, "result": { "data": [
  {
    "importId": "8ae96ff3-3425-4f4c-8772-b6fd61502868",
    "completedAtMs": 1781784000000,
    "successes": [
      { "itemType": "AGENTS_MD", "cwd": "/Users/me/project", "source": null, "target": "/Users/me/project/AGENTS.md" }
    ],
    "failures": []
  }
] } }
```

支持的 `itemType` 值有 `AGENTS_MD`、`CONFIG`、`SKILLS`、`PLUGINS`、
`MCP_SERVER_CONFIG`、`SUBAGENTS`、`HOOKS`、`COMMANDS` 和 `SESSIONS`。对于
`PLUGINS` 条目，`details.plugins` 列出每个 `marketplaceName` 及 Codex 可尝试迁移的
`pluginNames`。检测只返回仍有工作要做的条目。例如，`AGENTS.md` 已存在且非空时，Codex 跳过 AGENTS 迁移；skill 导入不会覆盖已有 skill 目录。

从 `.claude/settings.json` 检测插件时，Codex 从 `extraKnownMarketplaces` 读取已配置的市场来源。如果 `enabledPlugins` 包含来自 `claude-plugins-official` 的插件但市场来源缺失，
Codex 推断 `anthropics/claude-plugins-official` 为来源。

## 认证端点

如果你已使用 Codex app-server 认证构建了本地或开源应用，可以继续使用，但我们建议迁移到「使用 ChatGPT 登录」，以便用户对自己的用量有更强的控制和可见性。关于「使用 ChatGPT 登录」的开发者文档见[此处](https://developers.openai.com/siwc)，实现指南见[此处](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt)。App-server 认证从未被允许用于商业或托管服务。我们推出「使用 ChatGPT 登录」以支持这些用例，并期待看到你的作品。合作伙伴等候名单见[此处](https://openai.com/form/sign-in-with-chatgpt-interest/)。

JSON-RPC 认证/账号接口暴露请求/响应方法以及服务器发起的通知（无 `id`）。用它们确定认证状态、启动或取消登录、登出、检视 ChatGPT 速率限制，以及就额度耗尽或用量限制通知工作区所有者。

### 认证模式

Codex 支持以下认证模式。`account/updated.authMode` 显示活跃模式，并在可用时包含当前 ChatGPT 的 `planType`。`account/read` 也会报告账号和计划详情。

- **API key（`apikey`）** - 调用方提供 OpenAI API key，`type: "apiKey"`，Codex 存储它用于 API 请求。
- **ChatGPT 托管（`chatgpt`）** - Codex 拥有 ChatGPT OAuth 流程，持久化 token 并自动刷新。浏览器流程以 `type: "chatgpt"` 开始，设备码流程以 `type: "chatgptDeviceCode"` 开始。
- **ChatGPT 外部 token（`chatgptAuthTokens`）** - 实验性，面向已经拥有用户 ChatGPT 认证生命周期的宿主 app。宿主 app 直接提供 `accessToken`、`chatgptAccountId` 和可选的 `chatgptPlanType`，并且必须在被要求时刷新 token。
- **Amazon Bedrock** - `account/read` 把 Bedrock 账号报告为 `type: "amazonBedrock"`，并指出凭据来自 Codex 管理的 Bedrock API key（`credentialSource: "codexManaged"`）还是外部 AWS 凭据链（`credentialSource: "awsManaged"`）。`account/updated.authMode` 对 Codex 管理的 Bedrock API key 使用 `bedrockApiKey`。

### API 概览

- `account/read` - 获取当前账号信息；可选刷新 token。
- `account/login/start` - 以 `apiKey`、`chatgpt` 或 `chatgptDeviceCode` 开始登录。实验性登录类型包括 `chatgptAuthTokens`、`amazonBedrock` 和 `amazonBedrockAccessKeys`。
- `account/bedrock/setup`（实验性）- 用 AWS profile 或环境凭据配置 Amazon Bedrock。
- `account/login/completed`（通知）- 登录尝试结束（成功或错误）时发出。
- `account/login/cancel` - 按 `loginId` 取消待处理的托管 ChatGPT 登录。
- `account/logout` - 登出；触发 `account/updated`。
- `account/updated`（通知）- 认证模式变化时发出（`authMode`：`apikey`、`chatgpt`、`chatgptAuthTokens`、`agentIdentity`、`personalAccessToken`、`bedrockApiKey` 或 `null`），并在可用时包含 `planType`。
- `account/chatgptAuthTokens/refresh`（服务器请求）- 在授权错误后请求全新的外部托管 ChatGPT token。
- `account/rateLimits/read` - 获取 ChatGPT 速率限制。
- `account/rateLimits/updated`（通知）- 用户的 ChatGPT 速率限制变化时发出。
- `account/sendAddCreditsNudgeEmail` - 请求 ChatGPT 就额度耗尽或达到用量限制向工作区所有者发送邮件。
- `account/rateLimitResetCredit/consume` - 用调用方提供的 `idempotencyKey` 值消耗一次已赚取的速率限制重置。
- `account/usage/read` - 获取 ChatGPT 账号 token 活动摘要和每日分桶。
- `account/workspaceMessages/read` - 获取活跃工作区消息，包括可用时的通知标题。
- `mcpServer/oauthLogin/completed`（通知）- `mcpServer/oauth/login` 流程结束后发出；负载包含 `{ name, threadId, loginId?, success, error? }`。较旧的服务器省略 `loginId`。对于 app 范围或插件 OAuth 流程，`threadId` 可以为 `null`。
- `mcpServer/startupStatus/updated`（通知）- 已配置 MCP 服务器的启动状态变化时发出；负载包含 `{ threadId, name, status, error, failureReason }`。对于 app 范围的启动，`threadId` 为 `null`。启动失败时，`failureReason: "reauthenticationRequired"` 表示存储的 OAuth 凭据已过期且无法刷新，客户端应提供重新连接服务器的选项。

### 选择 Amazon Bedrock Runtime

初始化期间把 `capabilities.experimentalApi` 设为 `true`。把
`providerId: "amazon-bedrock-runtime"` 传给 `account/bedrock/setup`，或传给类型为 `amazonBedrock` 或 `amazonBedrockAccessKeys` 的
`account/login/start`。省略 `providerId` 或传 `null` 会选择 Bedrock Mantle（`amazon-bedrock`）。

### 登录已配置的网关

如果你的客户端处理网关登录，初始化期间把 `capabilities.explicitGatewayOauth` 设为
`true`。在每个连接上，先成功调用 `account/gatewayOAuth/read`，然后再发送已认证请求。传 `modelProvider` 以检查或登录特定网关。省略则使用当前提供商。

对于设备码登录，检查 `account/gatewayOAuth/read` 返回
`supportsDeviceAuth: true`。用相同的
`modelProvider` 和 `deviceAuth: true` 调用 `account/gatewayOAuth/login`。`null` 提示表示服务器复用了
或刷新了凭据。否则，显示 `prompt.verificationUrl` 和
`prompt.userCode`，然后等待带匹配 `loginId` 的 `account/gatewayOAuth/changed`，以获知登录是否成功。

### 1) 检查认证状态

请求：
```json
{ "method": "account/read", "id": 1, "params": { "refreshToken": false } }
```

响应示例：
```json
{ "id": 1, "result": { "account": null, "requiresOpenaiAuth": false } }
```
```json
{ "id": 1, "result": { "account": null, "requiresOpenaiAuth": true } }
```
```json
{
  "id": 1,
  "result": { "account": { "type": "apiKey" }, "requiresOpenaiAuth": true }
}
```
```json
{
  "id": 1,
  "result": {
    "account": {
      "type": "amazonBedrock",
      "credentialSource": "codexManaged"
    },
    "requiresOpenaiAuth": false
  }
}
```
```json
{
  "id": 1,
  "result": {
    "account": {
      "type": "amazonBedrock",
      "credentialSource": "awsManaged"
    },
    "requiresOpenaiAuth": false
  }
}
```
```json
{
  "id": 1,
  "result": {
    "account": {
      "type": "chatgpt",
      "email": "user@example.com",
      "planType": "pro"
    },
    "requiresOpenaiAuth": true
  }
}
```

字段说明：

- `refreshToken`（布尔值）：设为 `true` 可在托管 ChatGPT 模式下强制刷新 token。在外部 token 模式（`chatgptAuthTokens`）下，app-server 忽略此标志。
- ChatGPT 账号没有电子邮件地址时，`email` 为 `null`。
- `requiresOpenaiAuth` 反映当前活跃提供商；为 `false` 时，Codex 可以在没有 OpenAI 凭据的情况下运行。
- Amazon Bedrock 使用由 Codex 管理的 Bedrock API key 时报告 `credentialSource: "codexManaged"`。对外部 AWS 凭据路径报告 `credentialSource: "awsManaged"`。这只是标识选定的凭据来源；它不验证 AWS 凭据链能否解析凭据。

### 2) 用 API key 登录

1. 发送：
```json
   {
     "method": "account/login/start",
     "id": 2,
     "params": { "type": "apiKey", "apiKey": "sk-..." }
   }
```

2. 预期：
```json
   { "id": 2, "result": { "type": "apiKey" } }
```

3. 通知：
```json
   {
     "method": "account/login/completed",
     "params": { "loginId": null, "success": true, "error": null }
   }
```
```json
   {
     "method": "account/updated",
     "params": { "authMode": "apikey", "planType": null }
   }
```

### 3) 用 ChatGPT 登录（浏览器流程）

1. 开始：
```json
   {
     "method": "account/login/start",
     "id": 3,
     "params": {
       "type": "chatgpt",
       "useHostedLoginSuccessPage": true,
       "appBrand": "chatgpt"
     }
   }
```

   默认情况下，浏览器回调成功后会重定向到本地成功页面。设置 `useHostedLoginSuccessPage: true` 可改用托管成功页面（不需要组织设置时）。启用托管成功后，`appBrand`
   可以是 `"codex"` 或 `"chatgpt"`；省略或 `null` 值默认为
   `"codex"`。
```json
   {
     "id": 3,
     "result": {
       "type": "chatgpt",
       "loginId": "<uuid>",
       "authUrl": "https://chatgpt.com/...&redirect_uri=http%3A%2F%2Flocalhost%3A<port>%2Fauth%2Fcallback"
     }
   }
```


2. 在浏览器中打开 `authUrl`；app-server 托管本地回调。
3. 等待通知：
```json
   {
     "method": "account/login/completed",
     "params": { "loginId": "<uuid>", "success": true, "error": null }
   }
```
```json
   {
     "method": "account/updated",
     "params": { "authMode": "chatgpt", "planType": "plus" }
   }
```

### 3b) 用 ChatGPT 登录（设备码流程）

当你的客户端自己负责登录仪式，或浏览器回调不稳定时，使用此流程。

1. 开始：
```json
   {
     "method": "account/login/start",
     "id": 4,
     "params": { "type": "chatgptDeviceCode" }
   }
```

```json
   {
     "id": 4,
     "result": {
       "type": "chatgptDeviceCode",
       "loginId": "<uuid>",
       "verificationUrl": "https://auth.openai.com/codex/device",
       "userCode": "ABCD-1234"
     }
   }
```

2. 向用户显示 `verificationUrl` 和 `userCode`；前端拥有该用户体验。
3. 等待通知：
```json
   {
     "method": "account/login/completed",
     "params": { "loginId": "<uuid>", "success": true, "error": null }
   }
```
```json
   {
     "method": "account/updated",
     "params": { "authMode": "chatgpt", "planType": "plus" }
   }
```

### 3c) 用外部管理的 ChatGPT token 登录（`chatgptAuthTokens`）

仅当宿主应用拥有用户的 ChatGPT 认证生命周期并直接提供 token 时，才使用此实验性模式。客户端在使用此登录类型前必须在 `initialize` 期间设置 `capabilities.experimentalApi = true`。

1. 发送：
```json
   {
     "method": "account/login/start",
     "id": 7,
     "params": {
       "type": "chatgptAuthTokens",
       "accessToken": "<jwt>",
       "chatgptAccountId": "org-123",
       "chatgptPlanType": "business"
     }
   }
```

2. 预期：
```json
   { "id": 7, "result": { "type": "chatgptAuthTokens" } }
```

3. 通知：
```json
   {
     "method": "account/login/completed",
     "params": { "loginId": null, "success": true, "error": null }
   }
```
```json
   {
     "method": "account/updated",
     "params": { "authMode": "chatgptAuthTokens", "planType": "business" }
   }
```

当服务器收到 `401 Unauthorized` 时，它可能向宿主 app 请求刷新后的 token：
```json
{
  "method": "account/chatgptAuthTokens/refresh",
  "id": 8,
  "params": { "reason": "unauthorized", "previousAccountId": "org-123" }
}
{ "id": 8, "result": { "accessToken": "<jwt>", "chatgptAccountId": "org-123", "chatgptPlanType": "business" } }
```

服务器在成功刷新响应后重试原始请求。请求约 10 秒后超时。

### 4) 取消 ChatGPT 登录
```json
{ "method": "account/login/cancel", "id": 4, "params": { "loginId": "<uuid>" } }
{ "method": "account/login/completed", "params": { "loginId": "<uuid>", "success": false, "error": "..." } }
```

### 5) 登出
```json
{ "method": "account/logout", "id": 5 }
{ "id": 5, "result": {} }
{ "method": "account/updated", "params": { "authMode": null, "planType": null } }
```

### 6) 速率限制（ChatGPT）
```json
{ "method": "account/rateLimits/read", "id": 6 }
{ "id": 6, "result": {
  "rateLimits": {
    "limitId": "codex",
    "limitName": null,
    "primary": { "usedPercent": 25, "windowDurationMins": 15, "resetsAt": 1730947200 },
    "secondary": null,
    "rateLimitReachedType": null
  },
  "rateLimitsByLimitId": {
    "codex": {
      "limitId": "codex",
      "limitName": null,
      "primary": { "usedPercent": 25, "windowDurationMins": 15, "resetsAt": 1730947200 },
      "secondary": null,
      "rateLimitReachedType": null
    },
    "codex_other": {
      "limitId": "codex_other",
      "limitName": "codex_other",
      "primary": { "usedPercent": 42, "windowDurationMins": 60, "resetsAt": 1730950800 },
      "secondary": null,
      "rateLimitReachedType": null
    }
  },
  "rateLimitResetCredits": {
    "availableCount": 2,
    "credits": [{
      "id": "RateLimitResetCredit_1",
      "resetType": "codexRateLimits",
      "status": "available",
      "grantedAt": 1781654400,
      "expiresAt": 1784246400,
      "title": "Rate-limit reset",
      "description": "Reset an eligible Codex rate-limit window."
    }]
  }
} }
{ "method": "account/rateLimits/updated", "params": {
  "rateLimits": {
    "limitId": "codex",
    "primary": { "usedPercent": 31, "windowDurationMins": 15, "resetsAt": 1730948100 }
  }
} }
```

字段说明：

- `rateLimits` 是向后兼容的单桶视图。
- `rateLimitsByLimitId`（存在时）是按计量 `limit_id`（例如 `codex`）索引的多桶视图。
- `limitId` 是计量桶标识符。
- `limitName` 是该桶可选的面向用户标签。
- `usedPercent` 是配额窗口内的当前用量。
- `windowDurationMins` 是配额窗口长度。
- `resetsAt` 是下次重置的 Unix 时间戳（秒）。
- `planType` 在服务器返回与桶关联的 ChatGPT 计划时包含。
- `credits` 在服务器返回剩余工作区额度详情时包含。
- `rateLimitReachedType` 在已达到限制时标识服务器分类的限制状态。
- 服务提供时，`rateLimitResetCredits` 包含可用的已赚取重置次数；否则为 `null`。
- 只知道次数时，`rateLimitResetCredits.credits` 为 `null`。空数组表示服务已获取详情且没有可用重置。服务可能限制详情行数，因此 `availableCount` 是权威值。
- 每个详情行包含不透明的 `id`、`resetType`、`status`、`grantedAt`、`expiresAt`（可以为 `null`）、`title`（可以为 `null`）和 `description`（可以为 `null`）。
- 消耗重置后重新获取 `account/rateLimits/read`。

### 7) Token 用量（ChatGPT）

用 `account/usage/read` 获取 ChatGPT token 活动摘要字段和可选的每日分桶。
```json
{ "method": "account/usage/read", "id": 7 }
{ "id": 7, "result": {
  "summary": {
    "lifetimeTokens": 1234567,
    "peakDailyTokens": 45678,
    "longestRunningTurnSec": 540,
    "currentStreakDays": 8,
    "longestStreakDays": 14
  },
  "dailyUsageBuckets": [
    { "startDate": "2026-06-18", "tokens": 12345 }
  ]
} }
```

字段说明：

- 服务未返回某项指标时，`summary` 中的值可以为 `null`。
- `dailyUsageBuckets` 可以为 `null`；存在时，每个桶包含 `startDate` 和 `tokens`。
- 此端点要求由 Codex 服务支持的认证。ChatGPT、
  外部 ChatGPT token、agent identity 和个人访问 token 认证可用；
  仅 API key 和 Bedrock 认证不可用。

### 8) 已赚取的速率限制重置（ChatGPT）

用 `account/rateLimitResetCredit/consume` 消耗一次已赚取的重置。
```json
{ "method": "account/rateLimitResetCredit/consume", "id": 8, "params": { "idempotencyKey": "8ae96ff3-3425-4f4c-8772-b6fd61502868", "creditId": "RateLimitResetCredit_1" } }
{ "id": 8, "result": { "outcome": "reset" } }
```

字段说明：

- `idempotencyKey` 必须非空。每次逻辑兑换尝试使用一个 UUID，重试该尝试时复用同一个值。
- `creditId` 是可选的。提供时，必须是来自 `account/rateLimits/read` 的非空不透明 ID。省略时，服务选择下一个可用重置。
- `reset` 表示已消耗一次重置。
- `alreadyRedeemed` 表示同一兑换此前已完成。把它当作幂等成功并刷新账号限制。
- `nothingToReset` 表示没有符合条件的速率限制窗口可重置。
- `noCredit` 表示账号没有可用的已赚取重置。
- 消耗重置后重新获取 `account/rateLimits/read`，不要从此响应推断更新后的窗口。

### 9) 就限制通知工作区所有者

用 `account/sendAddCreditsNudgeEmail` 请求 ChatGPT 在额度耗尽或达到用量限制时向工作区所有者发送邮件。
```json
{ "method": "account/sendAddCreditsNudgeEmail", "id": 9, "params": { "creditType": "credits" } }
{ "id": 9, "result": { "status": "sent" } }
```

工作区额度耗尽时使用 `creditType: "credits"`，达到工作区用量限制时使用 `creditType: "usage_limit"`。如果所有者最近已被通知过，响应状态为 `cooldown_active`。

### 10) 工作区消息（ChatGPT）

用 `account/workspaceMessages/read` 获取当前工作区的活跃消息，包括可用时的通知标题。
```json
{ "method": "account/workspaceMessages/read", "id": 10 }
{ "id": 10, "result": { "featureEnabled": true, "messages": [
  { "messageId": "msg_123", "messageType": "headline", "messageBody": "Workspace maintenance starts at 5pm.", "createdAt": 1781395200, "archivedAt": null }
] } }
```
