---
title: "快速开始"
linkTitle: "快速开始"
date: 2026-12-16
originalTitle: "Quickstart"
sourceUrl: "https://antigravity.google/docs/sdk/quickstart/"
altUrls: ["https://antigravity.google/docs/sdk/quickstart.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档介绍 Python SDK google-antigravity 的安装与基本用法：要求 Python 3.10 或更高（PyPI 发布 3.10 到 3.13 的分类器），模型后端可选 Gemini API key、Gemini Enterprise Agent Platform 的 API key 或 ADC，以及 LiteRT 或本地 OpenAI 兼容服务器；需从 PyPI 安装，因为平台 wheel 内含预编译 Go 运行时 localharness，覆盖 macOS arm64/x86_64（macOS 11.0+）、Linux x86_64/aarch64 和 Windows x86_64/arm64 共 6 个平台目标，单独克隆 GitHub 仓库无法运行 agent。配置 GEMINI_API_KEY 后，示例 hello_agent.py 在 async with Agent(config) 中启动 localharness 并默认使用模型 gemini-4-hydrogen；同一会话内多次 agent.chat() 共享状态保存多轮对话，ChatResponse 可分别迭代文本 token 与 response.thoughts 流式输出。文档还说明 LocalAgentConfig 的默认行为：workspaces 默认为当前目录，启用内置工具并把路径操作限制在配置的工作区（外加 app_data_dir、skills_paths 和系统临时目录），并应用 policy.confirm_run_command()——无确认处理器时允许工作区文件操作但拒绝 shell 执行 run_command；最后给出用 run_interactive_loop() 启动交互式终端的示例，以及 [otel]、litert-lm、watchfiles 三个可选扩展包的安装条件。

**保留理由**：给出 SDK 安装的平台 wheel 覆盖范围与运行时 localharness 说明、多轮与流式代码示例、LocalAgentConfig 默认工作区与命令确认策略，以及交互终端辅助函数的用法。

---

快速开始

安装 `google-antigravity`，几分钟内构建一个可用的 Python 智能体（agent）。读完本指南，你将能运行单轮与多轮对话、流式输出 token 与模型思考（thoughts）、将智能体限定在项目工作区范围内，以及启动交互式终端会话。

## 前提条件

*   **Python 3.10 或更高版本**（PyPI 上发布了 3.10 到 3.13 的分类器）。请使用专用的虚拟环境。
*   **一个模型后端**：
    *   来自 Google AI Studio 的 [Gemini API 密钥](https://aistudio.google.com/app/api-keys)（下文步骤使用此项）。
    *   使用 API 密钥或应用默认凭证（Application Default Credentials）的 Gemini Enterprise Agent Platform（原 Vertex AI）。参见[身份验证](https://antigravity.google/docs/sdk/authentication)。
    *   使用 LiteRT 的本地模型检查点，或本地 OpenAI 兼容服务器（无需 API 密钥）。参见[本地模型](https://antigravity.google/docs/sdk/local-models)。

## 安装 SDK

使用你偏好的 Python 包管理器从 [PyPI](https://pypi.org/project/google-antigravity/) 安装 `google-antigravity` 包：

### pip

```bash
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install google-antigravity
```

### uv

```bash
uv add google-antigravity
```

### poetry

```bash
poetry add google-antigravity
```

从 PyPI 安装以获取捆绑的运行时二进制文件

PyPI 上的平台 wheel 包含预编译的 Go 运行时二进制文件（`google/antigravity/bin/localharness`，Windows 上为 `localharness.exe`）。仅克隆 [GitHub 仓库](https://github.com/google-antigravity/antigravity-sdk-python) 不足以运行智能体。预构建的 wheel 已发布到 6 个平台目标：

*   **macOS**：`arm64`（Apple Silicon）与 `x86_64`（macOS 11.0+）
*   **Linux**：`x86_64` 与 `aarch64`（`manylinux_2_17` glibc 与 `musllinux_1_1` musl）
*   **Windows**：`x86_64`（`win_amd64`）与 `arm64`（`win_arm64`）

### 可选包

仅在使用对应功能时安装额外的包：

| 包 | 安装命令 | 何时需要 |
| --- | --- | --- |
| `google-antigravity[otel]` | `pip install "google-antigravity[otel]"` | 使用 `google.antigravity.utils.otel.get_otel_hooks()` 导出 OpenTelemetry span（`opentelemetry-api` 与 `opentelemetry-sdk`）。参见[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)。 |
| `litert-lm` | `pip install litert-lm` | 在设备上使用 `LiteRTAgentConfig` 运行 `.litertlm` 检查点（设备端视觉需使用 `litert-lm >= 0.19.1`）。参见[本地模型](https://antigravity.google/docs/sdk/local-models)。 |
| `watchfiles` | `pip install watchfiles` | 使用 `triggers.on_file_change()` 监视文件系统路径。参见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)。 |

## 配置身份验证

导出你的 Gemini API 密钥，以便 `LocalAgentConfig` 自动读取：

```bash
export GEMINI_API_KEY="your_api_key_here"
```

在 Windows PowerShell 上，运行 `$env:GEMINI_API_KEY = "your_api_key_here"`。对于 Gemini Enterprise Agent Platform（Express Mode 与使用 ADC 的 Standard Mode）、自定义端点，或离线执行，参见[身份验证](https://antigravity.google/docs/sdk/authentication)。

## 运行你的第一个智能体

将以下脚本保存为 `hello_agent.py`，并用 `python hello_agent.py` 运行。`Agent` 充当异步上下文管理器，负责启动 `localharness`、使用默认模型（`gemini-4-hydrogen`）执行你的这一轮对话，并在退出时干净地关闭会话：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    config = LocalAgentConfig(
        system_instructions="You are a concise codebase assistant.",
    )
    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())


if __name__ == "__main__":
    asyncio.run(main())
```

标准入门脚本参见 SDK 仓库中的 [`hello_world.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hello_world.py)。

## 进行多轮对话

在同一个 `async with Agent(config)` 代码块内的每次 `agent.chat()` 调用共享一个有状态的 `Conversation`，跨轮保留先前的提示词、工具输出和模型响应：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        first = await agent.chat("Read hello_agent.py and explain how it works.")
        print("Turn 1:", await first.text())

        second = await agent.chat("Suggest one error-handling improvement for it.")
        print("Turn 2:", await second.text())

        print(f"Completed {agent.conversation.turn_count} turns.")


if __name__ == "__main__":
    asyncio.run(main())
```

要将会话保存到磁盘并在之后的进程中用 `save_dir` 和 `conversation_id` 恢复，参见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。

## 流式输出 token 与思考

`await agent.chat(...)` 会立即返回一个惰性的 `ChatResponse`，而无需等待生成完成。迭代 `response` 可在文本 token 到达时流式读取，迭代 `response.thoughts` 可检视模型推理的增量。每个游标独立缓冲，因此你可以用 `asyncio.gather()` 顺序或并发地消费它们：

```python
import asyncio
import sys
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat(
            "Compare asyncio.TaskGroup and asyncio.gather in three bullets."
        )

        async def print_thoughts() -> None:
            header_printed = False
            async for thought in response.thoughts:
                if not header_printed:
                    print("[thought] ", end="", file=sys.stderr, flush=True)
                    header_printed = True
                print(thought, end="", file=sys.stderr, flush=True)
            if header_printed:
                print(file=sys.stderr, flush=True)

        async def print_text() -> None:
            async for token in response:
                print(token, end="", flush=True)

        await asyncio.gather(print_thoughts(), print_text())
        print()


if __name__ == "__main__":
    asyncio.run(main())
```

若要同时流式读取 `response.tool_calls`、底层 `response.chunks` 或多模态附件，参见[流式输出与多模态](https://antigravity.google/docs/sdk/streaming)。

## 配置工作区、环境与默认安全策略

默认情况下，`LocalAgentConfig` 将 `workspaces` 设为 `[os.getcwd()]`，启用标准内置工具，将工作区路径操作（文件与目录工具、`run_command` 的工作目录以及工作流脚本）限制在配置的工作区目录内（连同 `app_data_dir`、配置的 `skills_paths` 与操作系统临时目录），并应用 `policy.confirm_run_command()`。在没有确认处理器时，`policy.confirm_run_command()` 允许工作区文件操作和其他内置工具，但拒绝 shell 执行（`run_command`）。

传入显式 `workspaces`（相对路径和 `~` 会自动解析）以及可选的 `env` 覆盖项（合并到 `os.environ` 上，供 `localharness` 与 `run_command` 使用），以限定智能体运行的位置与方式：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy


async def main() -> None:
    config = LocalAgentConfig(
        workspaces=["~/projects/my-service"],
        env={"APP_ENV": "development"},
        # Explicit equivalent of the LocalAgentConfig default:
        policies=policy.confirm_run_command(),
    )
    async with Agent(config) as agent:
        response = await agent.chat(
            "Inspect pyproject.toml and summarize the runtime dependencies."
        )
        print(await response.text())


if __name__ == "__main__":
    asyncio.run(main())
```

安全地批准 shell 命令

传入确认回调（如 `policy.confirm_run_command(handler=...)`）以实现人在回路的 shell 执行，或在自动化环境中将 `policy.allow_all()` 与 `policy.workspace_only(workspaces)` 及操作系统命令沙箱搭配使用。单独传入 `policy.allow_all()` 会批准对 `workspaces` 之外文件的访问。完整的优先级模型参见[策略与沙箱](https://antigravity.google/docs/sdk/policies)。

## 运行交互式终端会话

SDK 不安装独立的 CLI 二进制文件，但为本地开发与调试在 `google.antigravity.utils.interactive` 中提供了 `run_interactive_loop()`。该辅助函数设置 `AgentBehavior.INTERACTIVE`、注册 `AskQuestionHook`，并自动把无条件的 `run_command` 拒绝规则（包括默认的 `policy.confirm_run_command()`）以及不带处理器的 `policy.auto()` 规则升级为在你的终端中提示 `y/n` 确认：

```python
import asyncio
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils.interactive import run_interactive_loop


async def main() -> None:
    config = LocalAgentConfig(
        workspaces=["."],
        capabilities=CapabilitiesConfig(
            agent_behavior=AgentBehavior.INTERACTIVE,
            # Opt into ask_question so the agent can ask clarifying questions
            enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
        ),
    )
    await run_interactive_loop(config)


if __name__ == "__main__":
    asyncio.run(main())
```

输入 `exit` 或 `quit`（或按 Ctrl + C）结束会话。

## 后续步骤

*   **[身份验证](https://antigravity.google/docs/sdk/authentication)**：配置 Gemini API 密钥、Gemini Enterprise Agent Platform（Express Mode 与 Standard ADC）、自定义网关，以及 SDK 环境变量。
*   **[模型与配置](https://antigravity.google/docs/sdk/models)**：用 `ModelTarget` 选择模型、调整 `ThinkingLevel` 与 `ServiceTier`、应用 `.lightweight()` 或 `.eval()`，并审阅每个 `LocalAgentConfig` 字段。
*   **[本地模型](https://antigravity.google/docs/sdk/local-models)**：在 LiteRT 上或本地 OpenAI 兼容服务器上使用 Gemma 4 运行离线智能体。
*   **[工具与技能](https://antigravity.google/docs/sdk/tools)**：注册自定义 Python 函数，并加载 `SKILL.md` 或内联技能。
*   **[策略与沙箱](https://antigravity.google/docs/sdk/policies)**：定义声明式工具策略、条件谓词和操作系统命令沙箱。
*   **[API 参考](https://antigravity.google/docs/sdk/reference)**：浏览所有导出的类、装饰器、枚举和错误类型。
