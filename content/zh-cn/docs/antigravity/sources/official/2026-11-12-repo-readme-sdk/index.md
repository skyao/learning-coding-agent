---
title: "Google Antigravity SDK"
linkTitle: "Antigravity SDK"
date: 2026-11-12
originalTitle: "Google Antigravity SDK"
sourceUrl: "https://github.com/google-antigravity/antigravity-sdk-python/blob/main/README.md"
altUrls: []
author: "Google Antigravity 团队"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
updatedAt: "68c6be75cc"
dateNote: "date 取仓库 README.md 最后一次提交的日期；updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：经 GitHub raw 取仓库根目录 README.md；原文存为 original.md，已翻译。

**内容摘要**：Google Antigravity SDK 是用于构建由 Antigravity 和 Gemini 驱动的 AI 智能体的 Python SDK，提供有状态的基础设施层封装智能体循环。通过 pip install google-antigravity 安装，SDK 依赖随平台 wheel 发布的编译运行时二进制，仓库本身不包含二进制，必须在 PyPI 安装。它支持 Gemini Enterprise Agent Platform（原 Vertex AI）的 Express Mode（API key）与 Standard Mode（project、location、ADC），并提供 Agent、Conversation、hooks 与策略、触发器、MCP、自定义工具和多模态输入等能力。默认策略拒绝执行 shell 命令 run_command，可通过 policies 与 CapabilitiesConfig 分别控制权限和模型可见工具。SDK 支持 Gemma 4 和 LiteRT-LM 的本地离线工作流，推荐 gemma-4-26B-A4B-it-gpu.litertlm、至少 24GB 显存或共享内存和 64K 上下文，项目以 Apache 2.0 许可发布。

**保留理由**：提供 Python SDK 的安装约束、三层架构、默认策略和本地 Gemma 4 离线运行条件，是 SDK 公告之外的具体接口与运行细节。

---

Google Antigravity SDK

Google Antigravity SDK 是一个 Python SDK，用于构建由 Antigravity 和 Gemini 驱动的 AI 智能体。它提供安全、可扩展且有状态的基础设施层，将智能体循环（agentic loop）抽象出来，让你专注于智能体*做什么*，而不是它如何运行。

## 安装

```sh
pip install google-antigravity
```

> [!IMPORTANT]
> Google Antigravity SDK 依赖一个编译好的运行时二进制文件，它包含在发布到 [PyPI](https://pypi.org/project/google-antigravity/) 的平台专用 wheel 中。**仅克隆本仓库不足以运行 SDK。** 请始终通过 PyPI 使用 `pip install google-antigravity` 安装，以获取该二进制文件。

## 快速开始

从 [`examples/`](examples/) 中运行一个示例开始，例如使用以下命令运行 `hello_world` 示例：

```sh
export GEMINI_API_KEY="your_api_key_here"
python ./examples/getting_started/hello_world.py
```

## Gemini Enterprise Agent Platform（原 Vertex AI）

要将 SDK 与 Gemini Enterprise Agent Platform（原 Vertex AI）配合使用，SDK 支持两种认证模式：

### 1. Express Mode（API Key）

如需快速设置，且不要求 Google Cloud 项目、区域配置或应用默认凭据（ADC），请提供 API key 并设置 `vertex=True`：

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    api_key="your_api_key_here",
)

async with Agent(config) as agent:
    response = await agent.chat("Hello!")
    print(await response.text())
```

### 2. Standard Mode（Project & Location with ADC）

对于路由到区域端点的企业部署，使用 `vertex=True`、`project` 和 `location` 配置 `LocalAgentConfig`。默认情况下，此模式通过应用默认凭据（ADC）认证。

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    project="your-gcp-project",
    location="us-central1",
)

async with Agent(config) as agent:
    response = await agent.chat("Hello!")
    print(await response.text())
```

或者，你可以在 `LocalAgentConfig` 中不设置这些字段，改为导出环境变量：

```sh
# Either GOOGLE_GENAI_USE_VERTEXAI or GOOGLE_GENAI_USE_ENTERPRISE enable Vertex.
export GOOGLE_GENAI_USE_VERTEXAI=True
export GOOGLE_CLOUD_PROJECT="your-gcp-project"
export GOOGLE_CLOUD_LOCATION="us-central1"
```

显式关键字参数（kwargs）始终优先于环境变量。

在 Standard Mode 下运行智能体之前，请确保已在本地完成认证：

```sh
gcloud auth application-default login
```

完整示例见 [vertex.py](./examples/getting_started/vertex.py)。

## 概念

### 简单智能体

`Agent` 类是入门最简单的方式。它在一个异步上下文管理器背后管理完整生命周期——二进制文件发现、工具接线、钩子注册和策略默认值。

`system_instructions` 参数是可选的。

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main():
    config = LocalAgentConfig(
        system_instructions="You are an expert assistant for codebase navigation.",
        # api_key="your_api_key_here",
    )
    async with Agent(config) as agent:
        response = await agent.chat("What files are in the current directory?")
        print(await response.text())

async def run():
    await main()

if __name__ == "__main__":
    asyncio.run(run())
```

### 流式响应

要实时流式传输智能体输出（例如用于流畅的 UI 或控制台应用），只需使用 `async for` 循环遍历 `ChatResponse` 对象。流包装器会原生地逐步产出对话式 `str` 文本 token，没有网络开销：

```python
import asyncio
import sys
from google.antigravity import Agent, LocalAgentConfig

async def main():
    config = LocalAgentConfig()
    async with Agent(config) as agent:
        # Returns instantly — does not block
        response = await agent.chat("Write a short poem about space.")

        async for token in response:
            sys.stdout.write(token)
            sys.stdout.flush()
        print()

asyncio.run(main())
```

### 语法糖式的思考与工具调用流（高级）

对于更复杂的用例，你还可以使用专门的异步流属性，实时流式获取模型内部推理/思考过程，或拦截工具调用分派：

```python
# 1. Stream reasoning/thinking deltas
async for thought in response.thoughts:
    show_thinking_bubble(thought)

# 2. Stream strongly-typed ToolCall events
async for call in response.tool_calls:
    show_executing_spinner(call.name)
```

默认情况下，`Agent` 启用了大多数内置工具，但通过其安全策略 `policy.confirm_run_command()` 拒绝执行 shell 命令（`run_command`）的权限。要更改此限制，向智能体配置的 `policies=[...]` 参数传入自定义列表，例如 `LocalAgentConfig(policies=[...])`。关于如何在可运行脚本中实现这些权限范围的细节，见 [`examples/getting_started/policies.py`](examples/getting_started/policies.py)。

`CapabilitiesConfig` 使用 `enabled_tools` 和 `disabled_tools` 控制模型能看到哪些工具。它不控制是否允许智能体调用这些工具。要控制权限，请使用策略。

### 交互循环

```python
from google.antigravity import LocalAgentConfig
from google.antigravity.utils.interactive import run_interactive_loop

config = LocalAgentConfig(
    # api_key="your_api_key_here",
)
await run_interactive_loop(config)
```

### 配合 Conversation 的高级用法

要完全控制连接生命周期，请直接使用 `Conversation` 和 `ConnectionStrategy`。`Conversation` 是一个有状态会话，会累积步骤历史，提供 `chat()` 便捷方法，并暴露状态内省能力：

```python
import asyncio
from google.antigravity.connections.local import LocalConnectionStrategy
from google.antigravity.conversation.conversation import Conversation
from google.antigravity.tools.tool_runner import ToolRunner

async def main():
    tool_runner = ToolRunner()
    strategy = LocalConnectionStrategy(
        tool_runner=tool_runner,
    )

    async with Conversation.create(strategy) as conversation:
        # High-level: one-call send + collect
        response = await conversation.chat("What files are here?")
        print(await response.text())

        # Step history accumulates automatically
        print(f"Total steps: {len(conversation.history)}")
        print(f"Turns: {conversation.turn_count}")
        print(f"Last response: {conversation.last_response}")

        # Low-level: streaming steps
        await conversation.send("Tell me more.")
        async for step in conversation.receive_steps():
            if step.is_complete_response:
                print(step.content)

asyncio.run(main())
```

## 特性

### 多模态输入

将丰富的多媒体文件附件（图像、视频、音频和文档）与文本指令提示列表一起传给智能体。

你可以**直接使用内容类**附加资源（非常适合内存中的字节），也可以**方便地从文件系统路径**附加（会自动解析类型并猜测 MIME 格式）：

```python
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.types import Image, from_file

config = LocalAgentConfig(system_instructions="You are an expert software architect.")
async with Agent(config) as agent:
    # 1. Flat filesystem shortcut (automatically resolves as types.Document)
    pdf_spec = from_file("spec.pdf")

    # 2. Direct constructor instantiation (perfect for in-memory raw bytes)
    chart_image = Image(
        data=b"raw_png_bytes_here",
        mime_type="image/png",
        description="Architecture blueprint"
    )

    # Send a mixed list of text instructions and content classes
    prompt = [
        "Analyze this chart against the specification and list three security vulnerabilities:",
        chart_image,
        pdf_spec
    ]
    response = await agent.chat(prompt)
    print(await response.text())
```

### 自定义工具

将 Python 函数注册为智能体可调用的工具：

```python
def get_weather(city: str) -> str:
    """Returns the current weather for a city."""
    return f"It's sunny in {city}."

config = LocalAgentConfig(
    tools=[get_weather],
)
async with Agent(config) as agent:
    response = await agent.chat("What's the weather in Tokyo?")
```

### MCP 集成

连接到外部 [MCP](https://modelcontextprotocol.io/) 服务器，并将其工具暴露给智能体：

```python
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.types import McpStdioServer

config = LocalAgentConfig(
    mcp_servers=[McpStdioServer(name="my_server", command="npx", args=["my-mcp-server"])],
)
async with Agent(config) as agent:
    response = await agent.chat("Use the MCP tools to help me.")
```

### 钩子与策略

用声明式策略系统控制智能体行为：

```python
from google.antigravity import LocalAgentConfig
from google.antigravity.hooks.policy import deny, allow, ask_user, enforce
from google.antigravity.utils.interactive import run_interactive_loop

policies = [
    deny("*"),                          # Block all tools by default
    allow("view_file"),                 # Allow reading files
    ask_user("run_command", handler=my_handler),  # Ask before running commands
]

config = LocalAgentConfig(
    policies=policies,
)
await run_interactive_loop(config)
```

### 触发器

运行响应外部事件并将消息推送到智能体的后台任务：

```python
from google.antigravity import LocalAgentConfig
from google.antigravity.triggers import every
from google.antigravity.utils.interactive import run_interactive_loop

async def check_status(ctx):
    await ctx.send("Check the deployment status.")

config = LocalAgentConfig(
    triggers=[every(60, check_status)],
)
await run_interactive_loop(config)
```

### 本地 AI 模型

Antigravity SDK 支持由 Gemma 4 和 LiteRT-LM 驱动的本地离线智能体工作流。通过将 SDK 脚本与本地模型配对，你可以完全离线地运行由 LLM 驱动的任务。

> [!NOTE]
>
> * 目前，与 `gemma-4-26B-A4B-it-gpu.litertlm` 配合效果最好。其他 `.litertlm` 文件可能效果不佳，甚至完全无法运行。
> * 我们建议至少 24GB 的显存/共享内存。
> * 我们建议使用 64K 上下文大小。

#### 前置条件与安装

首先，建议创建并激活虚拟环境：

```bash
python3 -m venv .venv
source .venv/bin/activate
```

接下来，安装 Antigravity SDK 以及 LiteRT-LM：

```bash
pip install google-antigravity litert-lm
```

导入 Gemma 4 26B MoE 模型。注意记下导入的模型路径（例如在 MacOS 上，模型通常导入到 USER/.litert-lm/models）：

```bash
litert-lm import \
  --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
  gemma-4-26B-A4B-it-gpu.litertlm \
  gemma4-26b
```

本地模型快速开始：

```python
import asyncio
import os
from google.antigravity import Agent, LiteRTAgentConfig

# Point directly to the locally imported LiteRT-LM model path
MODEL_PATH = os.path.expanduser("~/.litert-lm/models/gemma4-26b/model.litertlm")

async def main():
    print(f"Using local LiteRT model: {MODEL_PATH}")
    config = LiteRTAgentConfig(
        model_path=MODEL_PATH,
    ).lightweight()

    async with Agent(config) as agent:
        response = await agent.chat("What files are in the current directory?")
        async for token in response:
            print(token, end="", flush=True)

if __name__ == "__main__":
    asyncio.run(main())
```

## 架构

SDK 遵循三层架构：

| 层 | 用途 | 关键类 |
|:------|:--------|:------------|
| **第 1 层** — 简化 | 高层、开箱即用的入口点 | `Agent` |
| **第 2 层** — 会话 | 带历史和便捷方法的有状态会话 | `Conversation`、`ChatResponse`、`Step`、`ToolCall`、`AgentConfig`、`HookRunner`、`ToolRunner`、`TriggerRunner` |
| **第 3 层** — 适配器 | 传输与后端抽象 | `Connection`、`ConnectionStrategy`、`LocalConnection` |

## 组件文档

有关特定组件的更详细文档，见：

-   [Agent](google/antigravity/agent.py) — 高层、开箱即用的入口点。
-   [Connections](google/antigravity/connections/README.md) — 传输与后端抽象。
-   [Conversation](google/antigravity/conversation/README.md) — 有状态会话管理。
-   [Hooks](google/antigravity/hooks/README.md) — 智能体生命周期拦截与策略。
-   [MCP](google/antigravity/mcp/README.md) — 模型上下文协议（Model Context Protocol）集成。
-   [Tools](google/antigravity/tools/README.md) — 进程内工具执行。
-   [Triggers](google/antigravity/triggers/README.md) — 后台任务与外部事件。

## 许可证

[Apache License 2.0](LICENSE)
