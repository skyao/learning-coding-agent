---
title: "Google Antigravity SDK"
linkTitle: "Antigravity SDK"
date: 2026-05-19
originalTitle: "Google Antigravity SDK"
sourceUrl: "https://antigravity.google/blog/introducing-google-antigravity-sdk/"
altUrls: []
author: "The AI Platform Team, The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Google Antigravity SDK 以 preview 形式发布，是提供 Antigravity coding agent 编程访问的 Python 库，基于 Antigravity Agent Runtime。SDK 提供内置工具、声明式安全策略引擎、生命周期钩子和持久多轮会话，可用不到 15 行代码构建 agent。工具分为内置工具、自定义 Python 函数、MCP servers 和 agent skills 四类，共享同一执行管线与策略；LocalAgentConfig 默认应用 confirm_run_command()，shell 访问默认被拒。SDK 采用 Apache 2.0 许可，默认模型为 Gemini 3.5 Flash；路线图包括远程 harness、TypeScript 和 Go、Gemma 集成、Plugins 等。

**保留理由**：首篇 SDK 详细介绍，列出工具集类型、默认安全策略（confirm_run_command、deny/allow/ask_user）、九类 hook 点、思考档位和路线图。

---

Google Antigravity SDK

今天我们推出预览（preview）版的 Google Antigravity SDK——这是一个 Python 库，让你以编程方式访问 Google 顶尖的 Antigravity 编码智能体。借助 Antigravity SDK，你可以原型设计、构建和迭代复杂的智能体应用。以最少的代码在 Antigravity Agent Runtime 之上构建，并使用最前沿的原语探索和原型设计新颖的智能体模式。[GitHub 仓库](https://github.com/google-antigravity/antigravity-sdk-python)

### 由 Antigravity 运行时驱动

SDK 为你提供与驱动 [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2) 和 [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli) 相同的智能体运行时。你的智能体继承了一个能力强大的执行环境——丰富的内置工具集、声明式安全策略引擎、用于观察和引导每次工具调用的生命周期钩子，以及跨交互持久化的有状态多轮会话。借助 Antigravity SDK，你可以在 Google 内部研究所用的同一运行框架（harness）之上扩展自己的逻辑。随着 Antigravity 运行时不断改进——更快的工具执行、更聪明的规划、更好的上下文管理——这些改进会自动流向你的 SDK 智能体。

大多数开发者只需要 `Agent`——一个异步 `with` 块，用不到 20 行地道的 Python 即可管理完整的生命周期。下面是一个不到 15 行代码就能工作的智能体：

```
pip install google-antigravity
```

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main():
    config = LocalAgentConfig()
    async with Agent(config) as agent:
        response = await agent.chat("What files are in the current directory?")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

你的智能体逻辑与运行位置解耦：很快你将能够把本地智能体循环换成远程托管的循环，同一个智能体就能部署到云端——无需重写。你专注于智能体做什么，SDK 负责它如何运行以及在哪里运行。

每个智能体在启动时就带着完整的内置工具集——文件 I/O、代码编辑、shell 执行、目录搜索、图像生成和子智能体委派。在此基础上，你可以叠加系统指令来设定身份、添加领域特定指导，或者完全替换默认值。

### 为 AI 原生开发而构建

SDK 在设计上对智能体友好——既针对你用它构建的应用，也针对你构建它们的方式。如果你使用 Antigravity，你可以直接在自己的开发会话中让智能体编写、测试并迭代你的 SDK 代码。API 表面使用干净的 Python 类型（Pydantic V2 模型、原生 Python 集合）、结构化输出和清晰的命名约定——所有这些选择都是为了让 AI 智能体能够像人类开发者一样流畅地阅读、编写和维护 SDK 代码。SDK 本身就是 Antigravity 的 API：构建你代码的智能体对这个框架了如指掌。

## 受管控的可扩展性

用你自己的 Python 函数自定义智能体，使用结构化输出模式将其输出绑定到你的数据类型，并控制工具何时以及如何被调用。

### 工具与集成

SDK 支持四类工具集，它们共享一条执行管线、一套流式基础设施和一组安全策略：

1. **内置工具**：文件 I/O、代码编辑、shell 执行、目录搜索、图像生成、子智能体委派等。
2. **自定义 Python 函数**：将任何 Python 可调用对象注册为智能体可以调用的工具。
3. **MCP 服务器**：连接任何[模型上下文协议](https://modelcontextprotocol.io/)服务器（`stdio`、SSE 或 Streamable HTTP），并将其工具暴露给智能体。
4. **智能体技能**：在智能体配置中使用 `skills_paths`，提供可复用的技能包路径，其中包含指令、工具和上下文。

只需定义一次策略或钩子，它就会管束每一个工具——无论工具来自哪里。

### 安全策略

开箱即用时，`LocalAgentConfig` 启用所有内置工具，但会应用一个 `confirm_run_command()` 策略——大多数工具可以无障碍使用，但 shell 访问默认被拒绝。要启用完全自主的执行，请传入 `policies=[policy.allow_all()]`。当你准备好进行更多控制时，策略系统让你以声明式方式锁定一切：

```
from google.antigravity.hooks.policy import deny, allow, ask_user

policies = [
    deny("*"),                          		# Block everything by default
    allow("view_file"),                 		# Except reading files
    ask_user("run_command", handler=my_handler),	# Human approval for shell
]
```

### 生命周期钩子

除了策略之外，钩子系统还为你提供生命周期级别的控制。钩子分为三类：

- **检查（Inspect）**：只读、非阻塞。观察事件以用于日志、指标或审计追踪。
- **决策（Decide）**：只读、阻塞。批准或拒绝操作（策略就建立在这一类之上）。
- **变换（Transform）**：可修改、阻塞。重塑传输中的数据以进行净化或错误恢复。

SDK 提供九个具体的钩子点——从会话开始/结束，到轮次前/后，再到工具调用前/后、工具错误恢复、用户交互处理和上下文压缩——每个都配有装饰器快捷方式以便快速接入：

```
from google.antigravity.hooks import post_tool_call
from google.antigravity.types import ToolResult

@post_tool_call
async def audit_log(result: ToolResult):
    print(f"Tool {result.name} completed")
```

## 能力

### 输入/输出与执行

SDK 为输入、输出和任务执行提供灵活的选择：

- **流式输出**：在输出之外访问实时的模型推理。使用 `async for chunk in response` 迭代获取内容。
- **多模态输入**：在文本提示词之外传入图像、PDF、音频和视频。使用 `from_file()` 从文件路径自动检测，或从原始字节构造。
- **子智能体**：启动具有独立工具、指令和上下文的子智能体——这是智能体团队背后的构建块。
- **思考档位**：使用 `GenerationConfig` 按请求控制推理深度——`MINIMAL`、`LOW`、`MEDIUM` 或 `HIGH`。
- **触发器**：运行响应外部事件并将消息推入智能体的后台任务。

### 状态

你可以在各轮次之间管理对话状态和结构化响应：

- **会话持久化**：将 `conversation_id` 传回智能体配置，从已保存的会话 ID 恢复对话。
- **结构化输出**：定义响应模式（JSON schema、字典或 Pydantic 模型），智能体会使用 `response.structured_output()` 返回经过校验、带类型的数据。
- **人在回路**：智能体在任务中途暂停，使用预定义选项询问结构化问题，并根据回答进行分支。

### 可观测性

内置的可观测性功能帮助你监控模型行为和资源消耗：

- **token 用量**：每轮及累计用量——提示词、候选、缓存和思考 token——可通过 `usage_metadata` 获取。
- **推理追踪**：在输出之外访问思考追踪，观察模型实时的推理过程。

SDK 智能体以 [Gemini 3.5 Flash](https://antigravity.google/blog/gemini-3-5-flash-in-google-antigravity) 为默认模型，获得驱动平台其余部分的性能。钩子、子智能体和安全策略在 SDK、[CLI](https://antigravity.google/blog/introducing-google-antigravity-cli) 和 [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2) 之间保持一致——只是在这里通过代码而不是 UI 进行配置。

## 未来展望

我们正与开发者、研究人员和平台工程师一起构建这一产品，他们不断把智能体推向我们尚未预见的新领域。作为研究预览（Research Preview），SDK 是一个不断演进的平台，我们期待收到反馈来塑造它的未来。

以下是路线图上的内容：

- **远程运行框架**：将 SDK 智能体部署到 Google Cloud——持久、可扩展，可通过 Interactions API 访问。本地构建，远程部署。
- **TypeScript 和 Go**：相同的运行时，更多语言支持。
- **Gemma 集成**：我们正在推进 Gemma 支持——把完整的智能体运行时带到你可以自行运行和微调的开源模型上。
- **插件**：可复用的指令、工具和上下文包，可以通过编程方式组合进智能体，或从社区加载。
- **更深入的可观测性**：后台步骤追踪、触发器执行日志，以及更丰富的遥测，用于大规模调试和优化智能体行为。

## 开始使用

SDK 采用 Apache 2.0 许可证。它附带两个层级的示例：`getting_started/` 用于单功能演练，`deep_dives/` 用于更复杂的模式。完整 API 文档现已可用：

```
pip install google-antigravity
```
