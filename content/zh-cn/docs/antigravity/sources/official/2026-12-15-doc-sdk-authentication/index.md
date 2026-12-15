---
title: "SDK 认证方式与凭证配置"
linkTitle: "认证与凭证"
date: 2026-12-15
originalTitle: "Authentication"
sourceUrl: "https://antigravity.google/docs/sdk/authentication/"
altUrls: ["https://antigravity.google/docs/sdk/authentication.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 支持四种认证路径：默认的 Gemini Developer API（使用 `GEMINI_API_KEY` 或 `api_key`）、Gemini Enterprise Agent Platform（原 Vertex AI）Express Mode（`vertex=True` 加 `api_key`）、Standard Mode（ADC 加 `project` 与 `location`）以及无需凭证的本地离线模型。云端模式下，显式 Python 关键字参数优先于环境变量。直接连接 Gemini Enterprise 且未设置自定义 `base_url` 时，`api_key` 与 `project`/`location` 互斥，同时传入会抛出 `AntigravityValidationError`。文档还列出 SDK 直接读取的全部 8 个环境变量及其优先级和用途。

**保留理由**：汇总四种认证路径的凭证要求、环境变量优先级与 Express/Standard 模式互斥规则，并列出 SDK 直接读取的 8 个环境变量，是接入云端与离线模型的配置总览。

---

认证

Google Antigravity SDK 支持四条认证路径：Gemini Developer API、Gemini Enterprise Agent Platform（原 Vertex AI）的快速模式（Express Mode）或标准模式（Standard Mode），以及无需凭证的离线本地模型推理。你可以通过环境变量、`LocalAgentConfig` 上的简写参数，或附加到 `ModelTarget` 上的显式 `GeminiAPIEndpoint` 与 `VertexEndpoint` 对象来配置凭证。

## 对比认证路径

| 路径 | 配置或端点 | 所需凭证 | 最适合 |
| --- | --- | --- | --- |
| **[Gemini Developer API](#gemini-developer-api)**（默认） | `LocalAgentConfig()` 或 `GeminiAPIEndpoint` | `GEMINI_API_KEY` 环境变量或 `api_key="..."` | 快速原型开发、个人项目以及 Google AI Studio 密钥。 |
| **[Gemini Enterprise Express Mode](#gemini-enterprise-express-mode)** | `LocalAgentConfig(vertex=True, api_key=...)` 或 `VertexEndpoint(api_key=...)` | Gemini Enterprise / Vertex AI API 密钥 | 无需 Google Cloud 项目、区域或 ADC 的快速 Gemini Enterprise 配置。 |
| **[Gemini Enterprise Standard Mode](#gemini-enterprise-standard-mode-adc)** | `LocalAgentConfig(vertex=True, project=..., location=...)` 或 `VertexEndpoint(project=..., location=...)` | 应用默认凭证（Application Default Credentials，ADC）、`project` 和 `location` | 生产环境的 Google Cloud 工作负载、IAM 治理以及区域端点。 |
| **[本地与离线模型](#local-and-offline-inference)** | `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig` | 无（本地 `.litertlm` 文件或本地 `base_url`） | 使用 Gemma 4、Ollama、LM Studio 或 vLLM 的设备端、隔离网络及零密钥推理。 |

在所有云端模式下，显式的 Python 关键字参数优先于环境变量。

* * *

## Gemini developer API

默认情况下，`LocalAgentConfig` 将请求路由到 Gemini Developer API。在 [Google AI Studio](https://aistudio.google.com/app/api-keys) 创建 API 密钥，并导出 `GEMINI_API_KEY`：

```bash
export GEMINI_API_KEY="your_gemini_api_key"
```

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    # Reads GEMINI_API_KEY from the environment automatically
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Hello from the Gemini Developer API.")
        print(await response.text())


asyncio.run(main())
```

如果要在代码中直接提供密钥（例如从密钥管理器获取之后），把 `api_key` 传给 `LocalAgentConfig`：

```python
config = LocalAgentConfig(api_key=secret_api_key)
```

如果 `api_key` 和 `GEMINI_API_KEY` 都未设置，启动 agent 会抛出 `AntigravityValidationError`（如果 `GeminiAPIEndpoint(base_url=...)` 绕过了客户端校验，则在运行时初始化期间抛出 `RuntimeError`）。

### 使用 `GeminiAPIEndpoint` 的高级端点选项

当你需要自定义代理 URL、自定义 HTTP 头、显式 API 密钥或 `GeminiModelOptions`（例如 `thinking_level`、`service_tier` 或 `max_output_tokens`）时，在 `ModelTarget` 内使用 `GeminiAPIEndpoint`：

```python
import os
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
)

secret_api_key = os.environ["MY_API_KEY"]

endpoint = GeminiAPIEndpoint(
    api_key=secret_api_key,  # Omit to fall back to GEMINI_API_KEY
    base_url="https://my-gemini-gateway.example.com",
    http_headers={"X-Client-Env": "staging"},
    options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
)

config = LocalAgentConfig(
    api_key=secret_api_key,
    model=ModelTarget(name="gemini-4-hydrogen", endpoint=endpoint),
)
```

你也可以使用 `GOOGLE_GEMINI_BASE_URL` 环境变量（在 `os.environ` 或 `config.env` 中）重定向为空的 `GeminiAPIEndpoint.base_url` 字段。优先级依次为：显式 `GeminiAPIEndpoint(base_url=...)` > `config.env["GOOGLE_GEMINI_BASE_URL"]` > `os.environ["GOOGLE_GEMINI_BASE_URL"]`。虽然 `GeminiAPIEndpoint` 上显式的 `base_url` 会跳过 Python 的预检密钥校验器（这与仅设置 `GOOGLE_GEMINI_BASE_URL` 不同），但 `localharness` 运行时在会话启动时仍要求非空的 `api_key` 或 `GEMINI_API_KEY`（如果你的代理通过 `http_headers` 进行认证，请传入你的网关密钥或占位符；对于不需要 API 密钥的网关，请使用 `VertexEndpoint(base_url=...)`）。`GOOGLE_GEMINI_BASE_URL` 不会影响 `VertexEndpoint`。

* * *

## Gemini Enterprise express mode

Gemini Enterprise Agent Platform（原 Vertex AI）通过 Express Mode 支持 API 密钥认证，因此无需配置 Google Cloud 项目、区域位置或应用默认凭证即可调用后端。

在 `LocalAgentConfig` 上设置 `vertex=True` 并传入 `api_key`（SDK 不会自动从 `os.environ` 读取 `VERTEX_API_KEY`，因此要把密钥显式传给 `api_key`）：

```python
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    config = LocalAgentConfig(
        vertex=True,
        api_key=os.environ["VERTEX_API_KEY"],
    )
    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())


asyncio.run(main())
```

如果还要附加 `GeminiModelOptions`，可以直接构造 `VertexEndpoint`（同时在 `LocalAgentConfig` 上传入 `vertex=True` 和 `api_key`，这样默认的 `ModelType.IMAGE` 目标也会使用有效的快速模式端点）：

```python
import os
from google.antigravity import (
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
    VertexEndpoint,
)

vertex_api_key = os.environ["VERTEX_API_KEY"]

config = LocalAgentConfig(
    vertex=True,
    api_key=vertex_api_key,
    model=ModelTarget(
        name="gemini-4-hydrogen",
        endpoint=VertexEndpoint(
            api_key=vertex_api_key,
            options=GeminiModelOptions(thinking_level=ThinkingLevel.MEDIUM),
        ),
    ),
)
```

`api_key` 与 `project`/`location` 互斥

在直接连接 Gemini Enterprise 时（即 `VertexEndpoint` 上未设置 `base_url`），不要同时传入 `api_key` 和 `project` 或 `location`；同时传入会在启动 agent 时抛出 `AntigravityValidationError`。当 `VertexEndpoint` 上设置了自定义 `base_url` 时，对于需要项目/位置路由的网关，允许将 `api_key` 与 `project`（以及 `location`）组合使用。当设置了 `api_key` 而未设置 `base_url` 时，`VertexEndpoint` 会忽略环境中的 `GOOGLE_CLOUD_PROJECT` 和 `GOOGLE_CLOUD_LOCATION` 环境变量，避免 shell 默认值干扰 Express Mode。

* * *

## Gemini Enterprise standard mode (ADC)

对于通过区域级 `aiplatform.googleapis.com` 端点路由并带有 IAM 访问控制的 Google Cloud 部署，使用应用默认凭证（ADC）进行认证，并提供你的 Google Cloud `project` 和 `location`。

### 使用 ADC 进行认证

在本地开发时，用 Google Cloud CLI 登录：

```bash
gcloud auth application-default login
```

在 Google Cloud 运行时（Cloud Run、GKE Workload Identity、Compute Engine）或配置了 Workload Identity Federation 的 CI 工作流中，ADC 会自动发现附加的服务账号凭证，无需运行 `gcloud`。

### 通过 Python 参数或环境变量进行配置

在 `LocalAgentConfig` 上传入 `vertex=True`、`project` 和 `location`：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig


async def main() -> None:
    config = LocalAgentConfig(
        vertex=True,
        project="your-gcp-project",
        location="us-central1",
    )
    async with Agent(config) as agent:
        response = await agent.chat("Hello from Gemini Enterprise.")
        print(await response.text())


asyncio.run(main())
```

或者，导出环境变量，并调用不带任何认证参数的 `LocalAgentConfig()`。设置 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 中的任意一个（值为 `True` 或 `1`，不区分大小写）即可启用 Gemini Enterprise 后端：

```bash
export GOOGLE_GENAI_USE_VERTEXAI=True  # Or: export GOOGLE_GENAI_USE_ENTERPRISE=True
export GOOGLE_CLOUD_PROJECT="your-gcp-project"
export GOOGLE_CLOUD_LOCATION="us-central1"
```

```python
config = LocalAgentConfig()  # Uses VertexEndpoint with project/location from env
```

除非设置了 `api_key` 或自定义 `base_url`，否则 `project` 和 `location` 都必须提供（来自参数或环境变量）。完整可运行的脚本见 [`vertex.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/vertex.py)，它同时覆盖 Express Mode 和 Standard Mode。

### 通过自定义网关或代理路由

要把 Gemini Enterprise 流量路由到企业 API 网关或代理，请在 `VertexEndpoint` 上传入 `base_url` 和可选的 `http_headers`：

```python
from google.antigravity import (
    LocalAgentConfig,
    ModelTarget,
    ModelType,
    VertexEndpoint,
)

gateway_endpoint = VertexEndpoint(
    base_url="https://ai-gateway.internal.example.com/vertex",
    http_headers={"Authorization": f"Bearer {gateway_token}"},
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-4-hydrogen",
            types=[ModelType.TEXT],
            endpoint=gateway_endpoint,
        ),
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            endpoint=gateway_endpoint,
        ),
    ],
)
```

在 `VertexEndpoint` 上指定 `base_url` 时，SDK 会跳过从你的 shell 环境自动填充 `GOOGLE_CLOUD_PROJECT` 和 `GOOGLE_CLOUD_LOCATION` 的步骤（防止意外的 `/projects/.../locations/...` 路径重写），并把认证检查留给网关。请在 `models` 中同时配置 `ModelType.TEXT` 和 `ModelType.IMAGE` 目标（或提供有效的顶层简写凭证）：如果只覆盖 `model`，`LocalAgentConfig` 在会话启动时仍会追加并校验默认的 `ModelType.IMAGE` 目标，即使已禁用 `BuiltinTools.GENERATE_IMAGE`（见[模型与配置](https://antigravity.google/docs/sdk/models)）。

* * *

## 本地与离线推理

若要在没有云端 API 密钥或 Google Cloud 凭证的情况下完全离线运行 agent，请使用以下本地配置类之一：

*   **`LiteRTAgentConfig`**：通过受管理的本地 LiteRT-LM 服务器，直接在 GPU、NPU 或 CPU 上运行 `.litertlm` 检查点（例如 Gemma 4 26B A4B）。
*   **`LocalOpenAIAgentConfig`**：连接到暴露 OpenAI 兼容 API 的外部本地服务器，例如 Ollama（`http://localhost:11434/v1`）、LM Studio（`http://localhost:1234/v1`）或 vLLM（`http://localhost:8000/v1`）。

```python
import os
from google.antigravity import LiteRTAgentConfig, LocalOpenAIAgentConfig

# Managed on-device LiteRT checkpoint (no API key)
litert_config = LiteRTAgentConfig(
    model_path=os.path.expanduser(
        "~/.litert-lm/models/gemma4-26b/model.litertlm"
    ),
)

# External local OpenAI-compatible server (no API key)
ollama_config = LocalOpenAIAgentConfig(
    model="gemma4:26b",
    base_url="http://localhost:11434/v1",
).lightweight()
```

安装、硬件要求、设备端视觉与配置选项见[本地模型](https://antigravity.google/docs/sdk/local-models)。

* * *

## 环境变量参考

下表列出 Python SDK 直接读取的全部 8 个环境变量（此外还有标准模式下的 `GOOGLE_APPLICATION_CREDENTIALS` 等标准 Google Cloud ADC 变量）。除 `GOOGLE_GEMINI_BASE_URL` 和 `ANTIGRAVITY_HARNESS_PATH` 外，这些变量都从 `os.environ` 而不是 `config.env` 校验（请传 `api_key=...`，而不是设置 `env={"GEMINI_API_KEY": ...}`）：

| 变量 | 接受的值 | 使用方 | 说明 |
| --- | --- | --- | --- |
| **`GEMINI_API_KEY`** | API 密钥字符串 | `GeminiAPIEndpoint`、`LocalAgentConfig` | 当代码中未传入 `api_key` 时，Gemini Developer API 的默认 API 密钥。 |
| **`GOOGLE_GEMINI_BASE_URL`** | URL 字符串（或在 `config.env` 中为 `""` 以清除） | `LocalConnectionStrategy`（`GeminiAPIEndpoint`） | 填充为空的 `GeminiAPIEndpoint.base_url` 字段。`config.env` 覆盖 `os.environ`，显式 `endpoint.base_url` 同时覆盖两者。不适用于 `VertexEndpoint`。 |
| **`GOOGLE_GENAI_USE_VERTEXAI`** | `"true"` 或 `"1"`（不区分大小写） | `LocalAgentConfig` | 当未显式传入 `vertex` 时设置 `vertex=True`，把默认端点切换为 `VertexEndpoint`。 |
| **`GOOGLE_GENAI_USE_ENTERPRISE`** | `"true"` 或 `"1"`（不区分大小写） | `LocalAgentConfig` | `GOOGLE_GENAI_USE_VERTEXAI` 的别名，在省略 `vertex` 时为 Gemini Enterprise Agent Platform 设置 `vertex=True`。 |
| **`GOOGLE_CLOUD_PROJECT`** | Google Cloud 项目 ID | `VertexEndpoint` | 在标准模式下，当 `project`、`api_key` 和 `base_url` 都未指定时，填充 `VertexEndpoint.project`。 |
| **`GOOGLE_CLOUD_LOCATION`** | 区域（例如 `"us-central1"` 或 `"global"`） | `VertexEndpoint` | 在标准模式下，当 `location`、`api_key` 和 `base_url` 都未指定时，填充 `VertexEndpoint.location`。 |
| **`ANTIGRAVITY_HARNESS_PATH`** | `localharness` 的文件路径 | `LocalConnectionStrategy` | 覆盖对 `localharness` 二进制文件的自动 wheel 发现。先检查 `config.env`，再检查 `os.environ`。 |
| **`ANTIGRAVITY_ALLOW_CPU`** | `"1"` | `LiteRTConnectionStrategy` | 在没有经过验证的 Metal 或 CUDA GPU 加速的主机上运行 `LiteRTAgentConfig` 时，抑制启动警告。 |

* * *

## 安全最佳实践

*   **将密钥排除在源代码之外**：从环境变量或密钥管理器读取 API 密钥和网关令牌，不要在提交到仓库的文件或 notebook 中硬编码 `api_key`。
*   **在生产环境和 CI 中优先使用 ADC**：使用由附加的服务账号或 Workload Identity Federation 支持的标准模式（带 `project` 和 `location` 的 `vertex=True`），而不是长期有效的 API 密钥。
*   **谨慎处理子进程环境**：`localharness` 子进程（以及任何被允许的 `run_command` 工具调用）会继承 `os.environ` 与 `config.env` 合并后的环境。启用 shell 执行时，通过 `api_key` 传递密钥，而不是导出环境中的 shell 变量，并用[策略与沙箱](https://antigravity.google/docs/sdk/policies)限制 `run_command`。
*   **避免意外混用端点**：如果你的代码即使在导出了 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 的 shell 中也必须指向 Gemini Developer API，请显式传入 `vertex=False`。

## 下一步

*   **[模型与配置](https://antigravity.google/docs/sdk/models)**：配置 `ModelTarget`、`GeminiModelOptions`、重试、预设以及 `LocalAgentConfig` 参数。
*   **[本地模型](https://antigravity.google/docs/sdk/local-models)**：使用 `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig`，在没有 API 密钥的情况下运行 agent。
*   **[策略与沙箱](https://antigravity.google/docs/sdk/policies)**：强制执行运行时工具审批、工作区隔离和操作系统命令沙箱。
