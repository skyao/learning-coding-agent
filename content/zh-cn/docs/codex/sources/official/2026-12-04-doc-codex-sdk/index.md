---
title: "Codex 文档：Codex SDK"
linkTitle: "Codex SDK"
date: 2026-12-04
originalTitle: "Codex SDK"
sourceUrl: "https://learn.chatgpt.com/docs/codex-sdk"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [扩展机制, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex SDK 用于以编程方式控制 Codex，场景包括接入 CI/CD、构建与 Codex 协作的自有 agent、嵌入内部工具和应用。TypeScript 库用 `npm install @openai/codex-sdk` 安装，需 Node.js 18 或更高版本，可启动、继续和恢复本地 Codex 线程；Python SDK 通过 JSON-RPC 控制本地 app-server，需 Python 3.10 或更高版本，用 `pip install openai-codex` 安装，为稳定版本。页面说明配置覆盖、`ExternalMessage`（作为低于用户和开发者指令优先级的工具输出）以及 `Sandbox.read_only`、`Sandbox.workspace_write`、`Sandbox.full_access` 三个预设。`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制已移除，现有集成应改用 app server。

**保留理由**：官方对 SDK 两种语言库的安装、用法与限制的说明，并明确 SDK 与 app-server、已移除的 MCP server 之间的分工。

---

Codex SDK

如果你通过 Codex CLI、IDE 扩展或 Codex cloud 使用 Codex，你也可以用编程方式控制它。

在以下情况使用 SDK：

- 把 Codex 作为 CI/CD 流水线的一部分来控制
- 创建你自己的智能体，让它与 Codex 协作完成复杂的工程任务
- 把 Codex 构建进你自己的内部工具和工作流
- 在你自己的应用中集成 Codex

用 Codex SDK 自动化编程任务，包括 CI 中的作业。用 [Codex app server](https://learn.chatgpt.com/docs/app-server)构建处理认证、对话历史、审批和流式智能体事件的自定义客户端。

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制已被移除。现有集成请改用 [Codex app server](https://learn.chatgpt.com/docs/app-server)。

如果你有 beta 访问权限，并且需要带结构化安全问题与覆盖率的仓库或变更扫描，请使用 [Codex Security TypeScript
SDK](https://learn.chatgpt.com/docs/security/sdk)。

## TypeScript 库

TypeScript 库让你的应用启动、继续和恢复本地 Codex 线程。

请在服务端使用这个库；它需要 Node.js 18 或更高版本。

### 安装

开始使用前，用 `npm` 安装 Codex SDK：

```bash
npm install @openai/codex-sdk
```

### 用法

用 Codex 启动一个线程，并用你的提示词运行它。

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);

console.log(result.finalResponse);
```

```python
import subprocess
import tempfile
from pathlib import Path
from openai_codex import Codex, CodexConfig, Sandbox

def run_example(directory):
    with Codex(CodexConfig(cwd=directory)) as codex:
        thread = codex.thread_start(cwd=directory, sandbox=Sandbox.read_only)
        result = thread.run("Make a plan to diagnose and fix the CI failures")
        print(result.final_response)

# Use an owned example repository. Point the SDK at your project in your app.
with tempfile.TemporaryDirectory(prefix="codex-docs-example-") as directory:
    Path(directory, "README.md").write_text(
        "A small example repository. Add a greeting function and a test.\n"
    )
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

再次调用 `run()` 可以在同一个线程上继续，或者提供一个线程 ID 来恢复过去的线程。

```typescript
// running the same thread
const result = await thread.run("Implement the plan");

console.log(result.finalResponse);

// resuming past thread

const threadId = thread.id!;
const thread2 = codex.resumeThread(threadId, {
  sandboxMode: "workspace-write",
});
const result2 = await thread2.run("Pick up where you left off");

console.log(result2.finalResponse);
```

```python
import subprocess
import tempfile
from pathlib import Path
from openai_codex import Codex, CodexConfig, Sandbox

def run_example(directory):
    with Codex(CodexConfig(cwd=directory)) as codex:
        thread = codex.thread_start(cwd=directory, sandbox=Sandbox.workspace_write)
        plan = thread.run("Make a plan to create a hello-world program.")
        # Continue the same thread.
        result = thread.run("Implement the plan")
        print(result.final_response)

        # Resume a saved thread by its ID.
        thread2 = codex.thread_resume(thread.id, sandbox=Sandbox.workspace_write)
        result2 = thread2.run("Pick up where you left off")
        print(result2.final_response)

with tempfile.TemporaryDirectory(prefix="codex-docs-example-") as directory:
    Path(directory, "README.md").write_text(
        "A small example repository. Add a greeting function and a test.\n"
    )
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

要识别你的集成创建的线程，在创建线程时设置 `threadSource`。
例如，`codex.startThread({ threadSource: "ci" })` 会把该线程标记为 `ci`。
恢复线程时会保留它最初的来源。

在创建线程时设置模型和沙箱：

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread({
  model: "gpt-6.1-sol",
  modelReasoningEffort: "low",
  sandboxMode: "workspace-write",
});
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);
console.log(result.finalResponse);
```

```python
from openai_codex import Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(
        model="gpt-6.1-sol",
        sandbox=Sandbox.workspace_write,
    )
    result = thread.run("Make a plan to diagnose and fix the CI failures")
    print(result.final_response)
```

TypeScript SDK 是异步的。在你的应用的 async 函数中等待结果：

```typescript
import { Codex } from "@openai/codex-sdk";

async function main(): Promise<void> {
  const codex = new Codex();
  const thread = codex.startThread();
  const result = await thread.run("Implement the plan");
  console.log(result.finalResponse);
}
await main();
```

```python
import asyncio
from openai_codex import AsyncCodex

async def main() -> None:
    async with AsyncCodex() as codex:
        thread = await codex.thread_start(model="gpt-6.1-sol")
        result = await thread.run("Implement the plan")
        print(result.final_response)

asyncio.run(main())
```

### 配置覆盖

传入 `config` 来设置结构化的 Codex 配置。对于无法用点分路径表达的键，用 `configOverrides` 把原始 TOML 字符串作为单独的 `--config` 参数传入：

```typescript
const codex = new Codex({
  config: { default_permissions: "audit" },
  configOverrides: [
    'permissions.audit.filesystem={":root"="read","/path/to/project/.env"="deny"}',
  ],
});
```

```python
import subprocess
import tempfile
from pathlib import Path
from openai_codex import Codex, CodexConfig

def run_example(directory):
    config = CodexConfig(
        cwd=directory,
        config_overrides=(
            'default_permissions="audit"',
            'permissions.audit.filesystem={":root"="read","/path/to/project/.env"="deny"}',
        ),
    )
    with Codex(config) as codex:
        thread = codex.thread_start(cwd=directory)
        result = thread.run("List the files in this example repository.")
        print(result.final_response)

with tempfile.TemporaryDirectory(prefix="codex-docs-example-") as directory:
    Path(directory, "README.md").write_text(
        "A small example repository. Add a greeting function and a test.\n"
    )
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

原始覆盖优先于结构化的 `config`。SDK 随后会应用 `baseUrl` 和线程特定选项等受管设置，因此它们优先于两者。这些覆盖不会改变你的 Codex 配置文件。

更多细节见 [TypeScript 仓库](https://github.com/openai/codex/tree/main/sdk/typescript)。

## Python 库

Python SDK 通过 JSON-RPC 控制本地 Codex app-server。它需要 Python 3.10 或更高版本。已发布的 SDK 构建包含一个固定版本的 Codex CLI 运行时依赖。

### 安装

安装 SDK 请运行：

```bash
pip install openai-codex
```

已发布的 SDK 构建会自动使用其固定版本的运行时。只有当你刻意要针对某个特定的本地 Codex 可执行文件运行时，才传入 `CodexConfig(codex_bin=...)`。

Python SDK 以稳定版本提供。`pip install openai-codex`
安装最新的稳定版本。用 `pip install --pre openai-codex` 可以选择
使用更新的预发布构建。

### 用法

启动 Codex，创建一个线程，并运行一个提示词。示例使用 GPT-6.1 Sol，
它必须对你的已登录账户可用。否则省略 `model`，
改用你配置的默认值。见[按套餐划分的模型可用性](https://learn.chatgpt.com/docs/pricing#feature-availability)。

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread({
  model: "gpt-6.1-sol",
  modelReasoningEffort: "low",
  sandboxMode: "workspace-write",
});
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);
console.log(result.finalResponse);
```

```python
from openai_codex import Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(
        model="gpt-6.1-sol",
        sandbox=Sandbox.workspace_write,
    )
    result = thread.run("Make a plan to diagnose and fix the CI failures")
    print(result.final_response)
```

当你的应用已经是异步的时候，使用 `AsyncCodex`：

```typescript
import { Codex } from "@openai/codex-sdk";

async function main(): Promise<void> {
  const codex = new Codex();
  const thread = codex.startThread();
  const result = await thread.run("Implement the plan");
  console.log(result.finalResponse);
}
await main();
```

```python
import asyncio
from openai_codex import AsyncCodex

async def main() -> None:
    async with AsyncCodex() as codex:
        thread = await codex.thread_start(model="gpt-6.1-sol")
        result = await thread.run("Implement the plan")
        print(result.final_response)

asyncio.run(main())
```

### 从另一个系统传入内容

当一个工具、应用或另一个智能体提供内容时，把一个 `ExternalMessage` 作为 `thread.run()` 或 `thread.turn()` 的完整输入传入。
例如，`ExternalMessage(tool_name="issue_tracker", content=issue_body)` 标明提供问题描述的工具。Codex 把这段描述当作工具输出处理，优先级低于用户和开发者指令。这条消息可以开启一轮，也可以加入一个正在进行的常规轮次。

### 继续和恢复线程

下面的可运行示例会创建一个临时 Git 仓库。在你的应用中，把 `cwd` 设为你已有的项目。

再次调用 `thread.run()` 来继续一次对话。保存 `thread.id` 并把它传给 `codex.thread_resume()`，以便之后恢复那次对话：

```typescript
// running the same thread
const result = await thread.run("Implement the plan");

console.log(result.finalResponse);

// resuming past thread

const threadId = thread.id!;
const thread2 = codex.resumeThread(threadId, {
  sandboxMode: "workspace-write",
});
const result2 = await thread2.run("Pick up where you left off");

console.log(result2.finalResponse);
```

```python
import subprocess
import tempfile
from pathlib import Path
from openai_codex import Codex, CodexConfig, Sandbox

def run_example(directory):
    with Codex(CodexConfig(cwd=directory)) as codex:
        thread = codex.thread_start(cwd=directory, sandbox=Sandbox.workspace_write)
        plan = thread.run("Make a plan to create a hello-world program.")
        # Continue the same thread.
        result = thread.run("Implement the plan")
        print(result.final_response)

        # Resume a saved thread by its ID.
        thread2 = codex.thread_resume(thread.id, sandbox=Sandbox.workspace_write)
        result2 = thread2.run("Pick up where you left off")
        print(result2.final_response)

with tempfile.TemporaryDirectory(prefix="codex-docs-example-") as directory:
    Path(directory, "README.md").write_text(
        "A small example repository. Add a greeting function and a test.\n"
    )
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

### Python 配置覆盖

在 `CodexConfig.config_overrides` 中传入原始 TOML 字符串，为 SDK 进程设置配置。
这个示例选择一个具名权限配置档，并拒绝对某个特定文件的访问：

```typescript
const codex = new Codex({
  config: { default_permissions: "audit" },
  configOverrides: [
    'permissions.audit.filesystem={":root"="read","/path/to/project/.env"="deny"}',
  ],
});
```

```python
import subprocess
import tempfile
from pathlib import Path
from openai_codex import Codex, CodexConfig

def run_example(directory):
    config = CodexConfig(
        cwd=directory,
        config_overrides=(
            'default_permissions="audit"',
            'permissions.audit.filesystem={":root"="read","/path/to/project/.env"="deny"}',
        ),
    )
    with Codex(config) as codex:
        thread = codex.thread_start(cwd=directory)
        result = thread.run("List the files in this example repository.")
        print(result.final_response)

with tempfile.TemporaryDirectory(prefix="codex-docs-example-") as directory:
    Path(directory, "README.md").write_text(
        "A small example repository. Add a greeting function and a test.\n"
    )
    subprocess.run(["git", "init", "--quiet", directory], check=True)
    run_example(directory)
```

### 恢复线程但不加载其历史

给 `codex.thread_resume()` 或 `codex.thread_fork()` 传入 `include_turns=False`，
可以跳过把旧的轮次加载进响应。模型仍然拥有该线程的上下文。要事后取回历史，调用 `thread.read(include_turns=True)`。

在 Codex CLI 0.166.0 或更高版本中，用线程保存的模型提供方来恢复它。如果你切换了提供方，调用 `codex.thread_fork(thread_id)`，在新提供方上从同一段历史继续。

### 为单轮设置服务层级

要为单独一个新轮次选择服务层级，把 `turn_service_tier` 传给 `run()` 或 `turn()`。例如，`turn_service_tier="default"` 为该轮使用标准速度。要改变本轮及之后各轮的层级，传入 `service_tier`。加入一个正在进行的轮次时，它的层级保持不变。

如果你自己提供 Codex 可执行文件，`ExternalMessage`、恢复或 fork 时显式指定 `include_turns`，以及 `turn_service_tier` 都需要 Codex CLI 0.151.0 或更高版本。

### 沙箱预设

在创建线程或为后续某一轮改变其文件系统访问权限时，使用同一组 `Sandbox` 预设：

```python
from openai_codex import Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(sandbox=Sandbox.workspace_write)
    thread.run("Make the requested change.")
    review = thread.run("Review the diff only.", sandbox=Sandbox.read_only)
```

可用的预设：

- `Sandbox.read_only`：读取文件，不允许写入。
- `Sandbox.workspace_write`：读取文件，并可在工作区和已配置的可写根目录内写入。
- `Sandbox.full_access`：运行时不受文件系统访问限制。

当你省略 `sandbox=` 时，app-server 使用它配置的默认值。传给 `run(...)` 或 `turn(...)` 的沙箱会应用于该轮以及该线程之后的各轮。

更多细节见 [Python 仓库](https://github.com/openai/codex/tree/main/sdk/python)。
