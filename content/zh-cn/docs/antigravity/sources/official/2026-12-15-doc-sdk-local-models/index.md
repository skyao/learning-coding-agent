---
title: "SDK 本地模型：LiteRT 与 OpenAI 兼容服务器"
linkTitle: "SDK 本地模型"
date: 2026-12-15
originalTitle: "Local models"
sourceUrl: "https://antigravity.google/docs/sdk/local-models/"
altUrls: ["https://antigravity.google/docs/sdk/local-models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 模型, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：介绍 Antigravity Python SDK 的两种本地模型配置：`LiteRTAgentConfig` 通过 LiteRT-LM 在设备上运行 `.litertlm` 检查点，默认使用 GPU 后端并支持 NPU/CPU，自动应用 `.lightweight()` 预设、40,960 token 压缩阈值和多轮 KV 前缀缓存；运行 Gemma 4 26B A4B 并带 64k KV 缓存建议至少 24 GB 显存或统一内存，导入约下载 16.8 GB 权重。`LocalOpenAIAgentConfig` 连接 Ollama、LM Studio 或 vLLM 等外部 OpenAI 兼容服务器，不会自动应用 `.lightweight()`。NVIDIA TensorRT-RTX 以预览形式提供，要求 Linux x86_64 或 Windows 11 x64、NVIDIA RTX 30 系列及以上且至少 16 GB 显存，解码约快 3 倍，启用 MTP 推测解码再提速 1.2 到 1.45 倍。设备端视觉需要 google-antigravity >= 0.1.24 和 litert-lm >= 0.19.1。

**保留理由**：提供 SDK 接入本地模型的配置分工、硬件门槛与性能数据，以及自动压缩、KV 缓存、视觉后端和 OpenAI 兼容服务器的错误处理等细节，是理解 SDK 离线运行机制的官方资料。

---

本地模型

使用本地模型在你自己的硬件上运行 Antigravity 智能体，无需云 API 密钥或互联网连接。根据你托管权重的方式，在两种配置类之间选择：

*   **[`LiteRTAgentConfig`](#on-device-execution-with-litert-litertagentconfig)**：使用 Google AI Edge 的 [LiteRT-LM](https://developers.google.com/edge/litert-lm/overview) 运行时直接在设备上运行 `.litertlm` 模型检查点（例如 [Gemma 4 26B A4B](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)），支持硬件加速（`LiteRTBackend.GPU`、`LiteRTBackend.NPU` 或 `LiteRTBackend.CPU`）、设备端视觉、思考流式输出以及自动 KV 前缀缓存。
*   **[`LocalOpenAIAgentConfig`](#external-openai-compatible-servers-localopenaiagentconfig)**：连接到提供 OpenAI 兼容 API 的外部本地服务器，例如 [Ollama](https://ollama.com)、[LM Studio](https://lmstudio.ai) 或 [vLLM](https://docs.vllm.ai)。

## 使用 LiteRT 进行设备端执行（`LiteRTAgentConfig`）

`LiteRTAgentConfig` 把你的 `.litertlm` 检查点加载到进程内的 `litert_lm.Engine` 中，并在 `Agent` 会话期间绑定一个受管理的本地回环服务器（`127.0.0.1`）。默认情况下，推理在 `LiteRTBackend.GPU` 上运行（Apple Silicon 上为 Metal，Linux 和 Windows 上为 CUDA）。你可以通过 `backend` 切换到 `LiteRTBackend.NPU`（在 Linux 和 Windows RTX GPU 上包括 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview)）或 `LiteRTBackend.CPU`。

如果你在未检测到 Metal 或 CUDA 加速的主机上以默认 GPU 后端启动 `LiteRTAgentConfig`，SDK 会记录一条启动警告，因为在 CPU 上运行量化本地推理可能很慢。在有意识地用 CPU 运行时，传入 `backend=LiteRTBackend.CPU`（或 `"cpu"`），或导出 `ANTIGRAVITY_ALLOW_CPU=1` 来抑制该警告。

### 设置 LiteRT 和 Gemma 4 26B A4B

推荐的硬件

使用至少拥有 24 GB 显存或统一内存的机器来运行带 64k KV 缓存的 Gemma 4 26B A4B 检查点。导入检查点会下载约 16.8 GB 的权重。**新功能（预览）**：在装有 NVIDIA RTX 30 系列或更新 GPU（最低 16 GB 显存）的 Linux（`x86_64`）和 Windows 11（`x64`）机器上，你还可以使用 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview) 来获得更快的解码速度和可选的多 token 预测（Multi-Token Prediction，MTP）推测解码。

1.  创建并激活 Python 3.10+ 虚拟环境：
    
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
    
2.  安装 SDK 和 `litert-lm` 包（要支持设备端视觉，请使用 `litert-lm >= 0.19.1`）：
    
    ```bash
    pip install google-antigravity litert-lm
    ```
    
3.  使用 `litert-lm` CLI 导入 Gemma 4 26B A4B 检查点：
    
    ```bash
    litert-lm import \
      --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
      gemma-4-26B-A4B-it-gpu.litertlm \
      gemma4-26b
    ```
    
    该命令把检查点注册到 `~/.litert-lm/models/gemma4-26b/model.litertlm`。在标准 GPU 和视觉工作流中使用来自 [LiteRT-LM Hugging Face 仓库](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm)的 `gemma-4-26B-A4B-it-gpu.litertlm` 检查点，或参阅 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview)了解统一的 `gemma-4-26B-A4B-it.litertlm` 检查点。
    
    macOS SSL 证书错误
    
    如果 `litert-lm import` 在 macOS 上因 SSL 证书验证错误而失败，请安装 `certifi` 并在重试前导出 `SSL_CERT_FILE`：
    
    ```bash
    pip install certifi
    export SSL_CERT_FILE=$(python3 -c "import certifi; print(certifi.where())")
    ```
    

### 运行本地 LiteRT 智能体

在 `LiteRTAgentConfig` 中传入你的 `.litertlm` 文件路径。你还可以从 `response.thoughts` 流式获取模型推理增量（`v0.1.24+`，分配 8,192 token 的默认思考预算），同时流式获取响应文本 token：

展开 `model_path` 中的 `~`

`LiteRTAgentConfig` 不会自动展开波浪号（`~`），如果 `model_path` 不存在会抛出 `AntigravityValidationError`。始终传入完整路径，或用 `os.path.expanduser()` 包装路径。

```python
import asyncio
import os
import sys

from google.antigravity import Agent, LiteRTAgentConfig, LiteRTBackend

MODEL_PATH = os.path.expanduser(
    "~/.litert-lm/models/gemma4-26b/model.litertlm"
)


async def main() -> None:
    # .lightweight() presets and 40,960-token compaction are applied automatically
    config = LiteRTAgentConfig(
        model_path=MODEL_PATH,
        backend=LiteRTBackend.GPU,
    )

    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")

        async def stream_thoughts() -> None:
            header_printed = False
            async for thought in response.thoughts:
                if not header_printed:
                    print("[thought] ", end="", file=sys.stderr, flush=True)
                    header_printed = True
                print(thought, end="", file=sys.stderr, flush=True)
            if header_printed:
                print(file=sys.stderr, flush=True)

        async def stream_text() -> None:
            async for token in response:
                print(token, end="", flush=True)

        await asyncio.gather(stream_thoughts(), stream_text())
        print()


if __name__ == "__main__":
    asyncio.run(main())
```

默认情况下，`LiteRTAgentConfig` 允许工作区文件操作，并通过 `policy.confirm_run_command()` 拒绝 `run_command`。要让本地智能体在专用项目文件夹内创建文件并运行 shell 命令，请设置 `workspaces` 并附加工具策略（把 `policy.allow_all()` 与 `policy.workspace_only()` 搭配，以将文件工具限制在该文件夹内；见[策略与沙箱](https://antigravity.google/docs/sdk/policies)）：

```python
import asyncio
import os

from google.antigravity import Agent, LiteRTAgentConfig, policy


async def main() -> None:
    workspace = os.path.expanduser("~/my-local-project")
    os.makedirs(workspace, exist_ok=True)

    config = LiteRTAgentConfig(
        model_path=os.path.expanduser(
            "~/.litert-lm/models/gemma4-26b/model.litertlm"
        ),
        workspaces=[workspace],
        policies=[policy.allow_all(), *policy.workspace_only([workspace])],
    )

    async with Agent(config) as agent:
        response = await agent.chat(
            "Create a static webpage index.html with a dark-mode toggle."
        )
        async for token in response:
            print(token, end="", flush=True)
        print()


if __name__ == "__main__":
    asyncio.run(main())
```

### NVIDIA TensorRT-RTX（预览）

新功能（预览）

NVIDIA TensorRT-RTX 支持是一个新的早期预览版，通过 LiteRT-LM 每夜构建（nightly builds）分发。包名、模型检查点和设置步骤在正式可用之前可能会变化。

在装有 NVIDIA RTX 30 系列或更新 GPU（最低 16 GB 显存）的 Linux（`x86_64`）和 Windows 11（`x64`）机器上，设置 `backend=LiteRTBackend.NPU`（或 `backend="npu"`）会通过 LiteRT 的 NVIDIA TensorRT-RTX 集成运行推理。与标准 GPU 后端相比，TensorRT-RTX 提供约 3 倍更快的解码速度（例如在 RTX 5080 上），并且在启用多 token 预测（MTP）推测解码时再获得 1.2 倍到 1.45 倍的提速。完整基准测试见 [Hugging Face 模型卡](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm)。

TensorRT-RTX 和 MTP 使用统一的 [`gemma-4-26B-A4B-it.litertlm`](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm/blob/main/gemma-4-26B-A4B-it.litertlm) 检查点（支持文本、视觉和 MTP），并要求在 Python 3.11 或更高版本上使用 LiteRT-LM 每夜构建。

使用干净的 Python 3.11+ 环境

`litert-lm-nightly` 与稳定版 `litert-lm` 共享模块路径。请使用全新的 Python 3.11+ 虚拟环境，或在安装每夜包之前卸载 `litert-lm`、`litert-lm-api` 和 `litert-lm-builder`，以避免包冲突。

1.  在全新的 Python 3.11+ 虚拟环境中安装 SDK 以及 LiteRT-LM 和 NVIDIA 每夜包：
    
    ```bash
    pip install --pre google-antigravity litert-lm-nightly ai-edge-litert-sdk-nvidia-nightly
    ```
    
2.  导入统一的 `gemma-4-26B-A4B-it.litertlm` 检查点：
    
    ```bash
    litert-lm import \
      --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
      gemma-4-26B-A4B-it.litertlm \
      gemma4-26b
    ```
    
    如果你之前已在 `gemma4-26b` 别名下导入过 `gemma-4-26B-A4B-it-gpu.litertlm`，请如上所示显式传入 `gemma-4-26B-A4B-it.litertlm`（或选择另一个本地别名），以免复用仅支持 GPU 的检查点。
    
3.  使用 `backend="npu"`（或 `LiteRTBackend.NPU`）配置 `LiteRTAgentConfig`，并可通过 `enable_speculative_decoding=True` 选择启用 MTP 推测解码：
    
    ```python
    import os
    
    from google.antigravity import LiteRTAgentConfig
    
    config = LiteRTAgentConfig(
        model_path=os.path.expanduser(
            "~/.litert-lm/models/gemma4-26b/model.litertlm"
        ),
        backend="npu",  # NVIDIA TensorRT-RTX
        enable_speculative_decoding=True,  # Optional: enable MTP speculative decoding
    )
    ```
    

首次加载时，LiteRT-LM 会为你的 GPU 编译 TensorRT-RTX 引擎，并将其缓存在 `model_path` 旁边（`litert_nvidia_tensorrt_aot_cache` 和 `litert_nvidia_dispatch_runtime_cache`）。系统要求和故障排查见[使用 LiteRT-LM 的 NVIDIA TensorRT-RTX](https://developers.google.com/edge/litert/next/nvidia)。

### 设备端视觉支持

使用 `LiteRTAgentConfig` 配合支持视觉的 `.litertlm` 检查点（例如 Gemma 4 26B A4B）在本地分析图像。这样就能离线进行 UI 验证、截图调试和图表检查，无需通过网络发送图像。

启动时，`LiteRTAgentConfig` 使用 `litert_lm.ModelInfo` 检查你的检查点，判断是否支持视觉输入，并选择检查点报告的第一个受支持的 `'gpu'` 或 `'cpu'` 视觉后端（如果未报告则回退到 `LiteRTBackend.CPU`）。你可以用 `vision_backend` 覆盖该选择（类似地，用 `audio_backend` 覆盖音频硬件路由）。在 `agent.chat()` 中使用 `from_file()` 或 `Image` 将图像与文本一起传入（见[流式与多模态](https://antigravity.google/docs/sdk/streaming)）：

```python
import asyncio
import os

from google.antigravity import Agent, LiteRTAgentConfig, from_file

MODEL_PATH = os.path.expanduser(
    "~/.litert-lm/models/gemma4-26b/model.litertlm"
)


async def main() -> None:
    config = LiteRTAgentConfig(
        model_path=MODEL_PATH,
        # Optional: override the auto-detected vision backend ("gpu", "cpu", or "npu")
        # vision_backend="gpu",
    )

    async with Agent(config) as agent:
        response = await agent.chat([
            "Inspect this UI screenshot and list any layout issues:",
            from_file("screenshot.png"),
        ])
        async for token in response:
            print(token, end="", flush=True)
        print()


if __name__ == "__main__":
    asyncio.run(main())
```

视觉要求

设备端视觉需要 `google-antigravity >= 0.1.24`、`litert-lm >= 0.19.1`（`pip install -U google-antigravity litert-lm`，或使用 `litert-lm-nightly` 来配合 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview)），以及来自 [LiteRT-LM Hugging Face 仓库](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm)的支持视觉的 `.litertlm` 检查点。如果你在加入视觉支持之前导入过 `gemma4-26b`，请用 `gemma-4-26B-A4B-it-gpu.litertlm`（标准 GPU）或 `gemma-4-26B-A4B-it.litertlm`（TensorRT-RTX 的统一检查点）运行 `litert-lm import` 以下载更新后的权重。

### 多轮 KV 前缀缓存

`LiteRTAgentConfig` 自动在连续轮次之间缓存活动的 LiteRT-LM 对话。当消息前缀、工具模式和服务器设置与上一轮匹配时，受管理的回环服务器会复用其内存中的 KV 缓存，而不重新计算静态系统指令、工具声明和较早的历史，只对新追加的提示词和工具输出做预填充。

另外，LiteRT-LM 在首次启动时编译模型图（在后续运行复用缓存产物之前增加一次性的预热延迟），并默认把这些编译后的图产物存储在 `model_path` 旁边的磁盘上。要把编译产物重定向到其他目录，请先创建该目录，并在 `cache_dir` 中传入其展开后的路径（波浪号 `~` 不会自动展开，且 `litert_lm.Engine` 要求目录已存在）：

```python
cache_dir = os.path.expanduser("~/.litert-lm/cache")
os.makedirs(cache_dir, exist_ok=True)

config = LiteRTAgentConfig(
    model_path=MODEL_PATH,
    cache_dir=cache_dir,
)
```

### 自动轻量预设与压缩

`LiteRTAgentConfig` 在初始化期间自动应用 [`.lightweight()` 预设](https://antigravity.google/docs/sdk/models#fluent-configuration-presets)，因此你无需自己调用 `.lightweight()`：

*   将内置工具限制为 `BuiltinTools.minimal()`（`run_command`、`view_file`、`create_file` 和 `edit_file`）。
*   设置 `agent_behavior=AgentBehavior.MINIMAL` 和 `enable_subagents=False`，以最小化提示词 token 开销。
*   从默认的 `65,536` KV 缓存分配中减去每轮 `16,384` 的最大输出限制和 `8,192` token 的安全缓冲，推导出 `CompactionConfig(token_threshold=40960)`（防止多轮会话期间 KV 缓存溢出）。

你传给 `LiteRTAgentConfig` 的任何显式 `capabilities` 或 `compaction_config` 都会覆盖这些默认值，同时保留其余轻量设置不变。

### `LiteRTAgentConfig` 选项

除了标准的 [`LocalAgentConfig` 运行时字段](https://antigravity.google/docs/sdk/models#localagentconfig-fields-reference)（`tools`、`policies`、`hooks`、`triggers`、`capabilities`、`mcp_servers`、`subagents`、`workspaces`、`env`、`skills_paths`、`inline_skills`、`response_schema`、`save_dir`、`conversation_id`、`session_continuation_mode`、`app_data_dir`、`system_instructions`、`budget_config`、`retry_config` 和 `debug_config`）之外，[`LiteRTAgentConfig`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/connections/local/litert_connection_config.py) 还支持以下选项：

| 键 | 类型 | 默认值 | 允许值 | 描述 |
| --- | --- | --- | --- | --- |
| **`model_path`** | `str` | _必填_ | 展开后的 `.litertlm` 文件路径 | 本地 `.litertlm` 模型检查点文件的路径。波浪号（`~`）不会自动展开；请使用 `os.path.expanduser()`。 |
| **`backend`** | `LiteRTBackend` 或 `str` | `LiteRTBackend.GPU` | `'gpu'`、`'cpu'`、`'npu'` | 主模型推理使用的硬件后端（以字符串传入时不区分大小写）。使用 `'npu'` 可在受支持的 Linux 和 Windows RTX GPU 上运行 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview)。 |
| **`vision_backend`** | `LiteRTBackend`、`str` 或 `None` | `None`（自动检测） | `'gpu'`、`'cpu'`、`'npu'`、`None` | 视觉处理的硬件后端覆盖。为 `None` 时，检查 `litert_lm.ModelInfo`，如果检查点支持视觉则选择 `'gpu'` 或 `'cpu'`。 |
| **`audio_backend`** | `LiteRTBackend`、`str` 或 `None` | `None` | `'gpu'`、`'cpu'`、`'npu'`、`None` | 音频处理的硬件后端覆盖。 |
| **`enable_speculative_decoding`** | `bool` | `False` | `True`、`False` | 在受支持的检查点上启用多 token 预测（MTP）推测解码以加快 token 生成（例如配合 [NVIDIA TensorRT-RTX（预览）](#nvidia-tensorrt-rtx-preview)使用 `gemma-4-26B-A4B-it.litertlm`）。 |
| **`cache_dir`** | `str` 或 `None` | `None` | 已存在的展开目录路径或 `None` | 覆盖磁盘上的编译缓存目录（默认与 `model_path` 相邻）。必须是指向已存在且可写目录的展开路径。不会重定向 NVIDIA TensorRT-RTX 引擎缓存，它们存储在 `model_path` 旁边。 |
| **`port`** | `int` | `0` | `0` 或 TCP 端口 | 受管理 LiteRT 服务器的本地回环（`127.0.0.1`）端口（`0` 自动选择一个可用端口）。 |
| **`download_if_missing`** | `bool` | `False` | `True`、`False` | 用于自动下载权重的保留标志（目前在 `v0.1.24` 中无效；缺少 `model_path` 总是抛出 `AntigravityValidationError`，因此请提前用 `litert-lm import` 导入检查点）。 |
| **`compaction_config`** | `CompactionConfig` 或 `None` | `token_threshold=40960` | `CompactionConfig` 或 `None` | 覆盖自动推导的压缩上限（`65,536` KV 缓存减去 `16,384` 最大输出减去 `8,192` 缓冲）。 |

## 外部 OpenAI 兼容服务器（`LocalOpenAIAgentConfig`）

要连接到暴露 OpenAI 兼容 Chat Completions API（`/chat/completions`，例如 Ollama、LM Studio 或 vLLM）的本地服务器，请使用 `LocalOpenAIAgentConfig`。与 `LiteRTAgentConfig` 不同，`LocalOpenAIAgentConfig` 不会自动应用 `.lightweight()`；显式链式调用 `.lightweight()` 可以精简系统指令、将内置工具限制为 `BuiltinTools.minimal()`、禁用子智能体，并为上下文较小的本地模型设置 `65,536` token 的压缩阈值。

不要把 `LocalOpenAIAgentConfig` 指向 `litert-lm serve`

请使用 `LiteRTAgentConfig`，而不是把 `LocalOpenAIAgentConfig` 连接到 `litert-lm serve`。`LiteRTAgentConfig` 直接管理 LiteRT-LM 引擎生命周期、视觉转换、思考流式输出和多轮 KV 前缀缓存。

例如，把一个智能体连接到运行 Gemma 4 的本地 Ollama 服务器：

```python
import asyncio
from google.antigravity import Agent, LocalOpenAIAgentConfig


async def main() -> None:
    config = LocalOpenAIAgentConfig(
        model="gemma4:26b",
        base_url="http://localhost:11434/v1",
    ).lightweight()

    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        async for token in response:
            print(token, end="", flush=True)
        print()

        if response.usage_metadata:
            print(f"Total tokens: {response.usage_metadata.total_token_count}")


if __name__ == "__main__":
    asyncio.run(main())
```

### `LocalOpenAIAgentConfig` 选项

[`LocalOpenAIAgentConfig`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/connections/local/local_openai_connection_config.py) 支持所有标准的 [`LocalAgentConfig` 运行时字段](https://antigravity.google/docs/sdk/models#localagentconfig-fields-reference)，以及以下连接参数：

*   **`base_url`**（`str` 或 `None`，会话启动时必填）：本地服务器 OpenAI 兼容端点的 Base URL，例如 Ollama 的 `"http://localhost:11434/v1"`、LM Studio 的 `"http://localhost:1234/v1"` 或 vLLM 的 `"http://localhost:8000/v1"`。如果省略 `base_url`（且未在 `model.endpoint.base_url` 中提供），启动会话会抛出 `types.AntigravityValidationError`。
*   **`model`**（`str`、`ModelTarget` 或 `None`，会话启动时必填）：在你的本地服务器上注册的模型标识符，例如 `"gemma4:26b"` 或 `"gemma-4-26B-A4B-it"`。配置对象上默认为 `None`，但启动会话前必须设置非空的模型名（省略它会导致对话初始化以 `RuntimeError` 失败）。传入 `ModelTarget` 时，`LocalOpenAIAgentConfig` 只转发模型的 `name` 和 `endpoint.base_url`（`model.endpoint` 上的任何 `api_key`、`http_headers` 或 `options` 都会被忽略）。

### Token 用量、重试与错误处理

与 OpenAI 兼容服务器通信时（`v0.1.24+`），本地运行时会：

*   从流式 Chat Completions SSE 块中填充轮次和会话的 `UsageMetadata`，可通过 `response.usage_metadata` 和 `agent.conversation.total_usage` 访问。
*   自动重试短暂性的 HTTP `429` 和 `5xx` 响应（遵循服务器的 `Retry-After` 头和你的 `retry_config` 配置）。
*   对不可重试的 HTTP `400`、`401` 和 `403` 响应抛出 `types.AntigravityConnectionError`，对其他终结性 HTTP 失败（例如 `404` 或 `429`/`5xx` 重试耗尽）抛出 `types.AntigravityExecutionError`（见[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)）。

## 示例代码与后续步骤

*   **[`local_models.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/local_models.py)**：可直接运行的入门脚本，涵盖 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`，带 `--dry_run` 配置检查标志。
*   **[`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py)**：使用 `from_file()` 和 `Image.from_file()` 附加本地图像和其他媒体。
*   **[Antigravity Hybrid Gauntlet](https://goo.gle/47cKYyV)**：把云端 Gemini 规划器与本地 Gemma 4 26B 智能体配对使用的混合工作流，用于设备端代码审计和修补。
*   **[模型与配置](https://antigravity.google/docs/sdk/models)**：调整 `.lightweight()`、`retry_config` 以及核心智能体配置字段。
*   **[会话与上下文](https://antigravity.google/docs/sdk/sessions)**：监控压缩事件、持久化本地轨迹并执行 token 预算。
