---
title: "Antigravity SDK 概览"
linkTitle: "SDK 概览"
date: 2026-12-14
originalTitle: "Antigravity SDK overview"
sourceUrl: "https://antigravity.google/docs/sdk/overview/"
altUrls: ["https://antigravity.google/docs/sdk/overview.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Google Antigravity SDK（`google-antigravity`）是开源 Python 库，用于在应用、开发工具和评估流水线中嵌入 Antigravity 智能体循环；PyPI 版本为 `v0.1.24`，支持 Python 3.10+，采用 Apache-2.0 许可，状态为 Alpha（`0.1.x`）。SDK 公共接口分三层：Layer 1 `Agent` 负责异步生命周期与安全默认值，Layer 2 `Conversation` 管理 `Step` 轨迹、用量与流式，Layer 3 `Connection` 通过本地 WebSocket 启动 Go 二进制 `localharness` 并连接 Gemini、LiteRT 或本地 OpenAI 兼容服务。`LocalAgentConfig`、`LiteRTAgentConfig`、`LocalOpenAIAgentConfig` 共用同一个 `Agent` 类，并在会话启动时自动选择匹配的 `ConnectionStrategy`。

**保留理由**：补充了 SDK 的包信息、三层架构及各层职责与关键类、`localharness` 传输方式，以及官方 `google-antigravity-sdk` 技能的安装命令。

---

Antigravity SDK 概览

Google Antigravity SDK（`google-antigravity`）是一个开源 Python 库，用于把 Antigravity 智能体循环直接嵌入你的应用、开发工具和评估流水线中。它把异步 Python API 与一个有状态的运行时框架（harness）配对，后者负责管理工具执行、工作区访问、上下文压缩、安全策略，以及跨 Gemini 和本地模型的多智能体委派。

| 软件包 | 运行时 | 许可证 | 发布状态 |
| --- | --- | --- | --- |
| [PyPI 上的 `google-antigravity`](https://pypi.org/project/google-antigravity/)（`v0.1.24`） | Python 3.10+（macOS、Linux、Windows wheel） | [Apache-2.0](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/LICENSE) | Alpha（`0.1.x`） |

在寻找托管的云端 API？

Python SDK 在应用可控的范围内，以本地进程方式运行 Antigravity 智能体框架。如果你需要的是托管的云端 REST 或 gRPC 端点，请参阅 [Gemini API Antigravity Agent 文档](https://ai.google.dev/gemini-api/docs/antigravity-agent)。

## 运行你的第一个智能体

从 PyPI 安装 wheel（它捆绑了编译好的 `localharness` 运行时），导出一个 Gemini API 密钥，然后启动一个 `Agent` 会话：

```bash
pip install google-antigravity
export GEMINI_API_KEY="your_api_key_here"
```

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

按照[快速开始](https://antigravity.google/docs/sdk/quickstart)设置流式输出、多轮对话、工作区权限和交互式终端循环，或者直接前往[身份认证](https://antigravity.google/docs/sdk/authentication)连接 Gemini Enterprise Agent Platform（原 Vertex AI）或[本地模型](https://antigravity.google/docs/sdk/local-models)。

* * *

## 三层架构

SDK 将公共接口组织为三层，因此你可以从单个上下文管理器开始，只在需要自定义会话或传输控制时才向下深入：

```text
Your Python app (tools, hooks, policies, triggers)
  |
  v
Layer 1: Agent               Async lifecycle, runner wiring, safety defaults
  |
  v
Layer 2: Conversation        ChatResponse streams, Step history, usage, runners
  |
  v
Layer 3: Connection          ConnectionStrategy <-> localharness (Go binary)
                             over local WebSocket (JSON-serialized protobuf)
```

| 层级 | 职责 | 关键类 |
| --- | --- | --- |
| **第 1 层：简化层** | 高层入口点，负责校验安全策略、装配自定义工具、钩子和触发器，并掌管异步会话生命周期。 | `Agent` |
| **第 2 层：会话层** | 有状态的对话接口，跟踪 `Step` 轨迹、token 用量、压缩事件和独立的流式游标。 | `Conversation`、`ChatResponse`、`Step`、`ToolCall`、`ToolResult`、`AgentConfig`、`HookRunner`、`ToolRunner`、`TriggerRunner` |
| **第 3 层：适配器层** | 传输与后端抽象，负责启动捆绑的 Go `localharness` 二进制文件，通过本地 WebSocket 交换 JSON 序列化的 protobuf 事件，并将模型推理路由到 Gemini、设备端 LiteRT 或本地 OpenAI 兼容服务器。 | `Connection`、`ConnectionStrategy`、`LocalConnection`、`LocalConnectionStrategy` |

所有配置子类（`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）都与同一个 `Agent` 类配合使用，并在会话启动时自动选择匹配的 `ConnectionStrategy`。

* * *

## 为编程智能体安装 SDK 技能

SDK 仓库自带一个官方的 `google-antigravity-sdk` 技能（参见 [`skills/README.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/skills/README.md)），其中包含 API 参考和可运行的范式，AI 编程智能体（包括 Antigravity App 和 Antigravity CLI）在帮你编写 SDK 代码时可以加载它：

```bash
# Install with the skills CLI
npx skills add Google-Antigravity/antigravity-sdk-python --skill google-antigravity-sdk --global

# Or install with the Context7 skills CLI
npx ctx7 skills install /Google-Antigravity/antigravity-sdk-python google-antigravity-sdk
```

* * *

## 探索 SDK 文档

### 从这里开始

安装 SDK、向云端或设备端后端认证，并配置模型、推理强度（reasoning effort）和预设。

- [设置：快速开始](https://antigravity.google/docs/sdk/quickstart/)：安装 google-antigravity，运行多轮与流式对话，配置工作区，并启动交互式 REPL。
- [认证：身份认证](https://antigravity.google/docs/sdk/authentication/)：使用 Gemini API 密钥、Gemini Enterprise Express 或 Standard ADC、自定义网关或离线本地模型进行认证。
- [配置：模型与配置](https://antigravity.google/docs/sdk/models/)：配置 ModelTarget 路由、ThinkingLevel、ServiceTier、重试、`.lightweight()` 与 `.eval()` 预设，以及 LocalAgentConfig。
- [设备端：本地模型](https://antigravity.google/docs/sdk/local-models/)：使用 Gemma 4 和 LiteRT（包括设备端视觉与 KV 前缀缓存）或 Ollama、LM Studio 和 vLLM 离线运行智能体。

### 与智能体协作

塑造智能体行为、流式输出实时输出与多模态内容、校验结构化响应，并持久化长时间运行的会话。

- [行为：人设与指令](https://antigravity.google/docs/sdk/personas/)：使用模板化或替换式提示词自定义系统指令，选择 AgentBehavior 模式，并调用斜杠命令。
- [I/O：流式与多模态](https://antigravity.google/docs/sdk/streaming/)：流式输出 token、思考、工具调用和分块，附加图像、文档、音频和视频，并取消进行中的轮次。
- [模式：结构化输出](https://antigravity.google/docs/sdk/structured-output/)：通过 response\_schema 使用 Pydantic 模型或 JSON Schema 约束最终响应，并获取经过校验的载荷。
- [状态：会话与上下文](https://antigravity.google/docs/sdk/sessions/)：检查 Conversation 轨迹、持久化与恢复会话、调整 CompactionConfig 阈值，并执行 BudgetConfig 限制。

### 扩展

连接内置和自定义 Python 工具、可复用的技能、MCP 服务器、专业化子智能体、多智能体工作流以及事件驱动的钩子。

- [工具：工具与技能](https://antigravity.google/docs/sdk/tools/)：选择 BuiltinTools 组，使用 ToolContext 注册同步或异步 Python 工具，并加载 SKILL.md 或 InlineSkill 定义。
- [协议：MCP](https://antigravity.google/docs/sdk/mcp/)：附加 stdio 和 Streamable HTTP 模型上下文协议（Model Context Protocol）服务器，支持工具过滤、即时或延迟加载以及作用域策略。
- [智能体：子智能体](https://antigravity.google/docs/sdk/subagents/)：通过动态自克隆或静态 SubagentConfig 定义，借助隔离的工具、模型和技能委派子任务。
- [Beta：工作流](https://antigravity.google/docs/sdk/workflows/)：使用 beta.workflows 编排确定性的多智能体流水线、并行扇出和程序化工具调用。
- [事件：生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle/)：拦截会话、轮次、工具、交互、压缩和停止事件，并从后台触发器推送主动消息。

### 安全与运维

执行确定性的运行时边界，使用 OpenTelemetry 追踪智能体执行，运行可复现的评估，并处理错误。

- [安全：策略与沙箱](https://antigravity.google/docs/sdk/policies/)：使用 allow、deny、ask\_user、workspace\_only 和 auto 策略以及操作系统级命令沙箱来控制工具执行。
- [运维：可观测性、评估与错误](https://antigravity.google/docs/sdk/observability/)：跟踪 UsageMetadata、导出 OpenTelemetry span、使用 `.eval()` 标准化基准测试，并处理 SDK 异常。

### 参考

查阅公共导出、签名以及可运行的端到端示例脚本。

- [参考：API 参考](https://antigravity.google/docs/sdk/reference/)：顶层与子模块导出、类、函数、枚举、异常和环境变量的汇总索引。
- [样例：示例](https://antigravity.google/docs/sdk/examples/)：官方 Python SDK 仓库中可运行的入门脚本和深入专题应用目录。

* * *

## 其他资源

*   **[GitHub 仓库](https://github.com/google-antigravity/antigravity-sdk-python)**：浏览 `google-antigravity` 源代码、可运行示例、智能体技能和 issue 跟踪器。
*   **[PyPI 软件包](https://pypi.org/project/google-antigravity/)**：查看已发布的版本、支持的平台 wheel 和依赖元数据。
*   **[变更日志](https://antigravity.google/docs/changelog)**：跟踪 Antigravity SDK 各版本的新功能、模型默认值和破坏性变更（也可查看 [`CHANGELOG.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/CHANGELOG.md)）。
*   **[Gemini API Antigravity Agent](https://ai.google.dev/gemini-api/docs/antigravity-agent)**：使用托管的云端 REST 和 gRPC Antigravity Agent API，而不是本地 Python SDK 运行时。
