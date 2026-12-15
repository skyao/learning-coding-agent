---
title: "文档：托管 Agent SDK"
linkTitle: "托管 Agent SDK"
date: 2026-12-15
originalTitle: "Hosting the Agent SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/hosting"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：文档介绍在自有基础设施上托管 Agent SDK：调用 `query()` 时 SDK 启动并管理一个 `claude` CLI 子进程，拥有 shell、工作目录和本地会话文件，默认一个会话对应一个子进程，N 个并发会话需要 N 个子进程。会话转录、`CLAUDE.md` 记忆文件和工作目录产物默认存放在本地磁盘，重启或扩缩容会丢失，跨主机持久化需配置 `SessionStore` 适配器。文档给出临时会话、长时会话、混合会话和多代理容器四种会话模式，以及容器沙箱、运行时依赖（Python 3.10+ 或 Node.js 18.14+）、资源起点（每智能体 1 GiB RAM、5 GiB 磁盘、1 CPU）和网络要求。生产事项涵盖 `SessionStore` 只镜像转录、OpenTelemetry 环境变量、认证与密钥、按 `agents per host = (host RAM - overhead) / (per-session RAM ceiling)` 估算并发并用 `sessionId` 一致性哈希路由，以及多租户隔离选项如 `settingSources: []`、`CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` 和按租户的 `CLAUDE_CONFIG_DIR`。另列出无顶层会话超时（用 `maxTurns`/`max_turns` 限制）、长会话内存增长等已知限制。

**保留理由**：系统说明自托管 Agent SDK 的子进程模型、四种会话模式、容器资源与网络配置、扩缩容和多租户隔离的具体选项。

---

托管 Agent SDK

> 在生产环境中部署 Agent SDK：子进程架构、会话持久化、扩缩容、可观测性，以及面向 Docker、Kubernetes 和沙箱提供商的多租户隔离。

Agent SDK 会启动并监督一个 `claude` CLI 子进程，该子进程拥有一个 shell、一个工作目录以及磁盘上的会话文件。托管它并不像托管无状态 API 包装器。每个运行中的代理都是一个与本地状态绑定的长生命周期进程，这决定了你如何分配资源、持久化会话以及在租户之间扩展。

本页介绍在你自己的基础设施上自托管。关于可部署的 Dockerfile 和 Kubernetes 清单，参见 [托管 cookbook](https://github.com/anthropics/claude-cookbooks/tree/main/claude_agent_sdk/hosting)。

如果你不需要在自己的基础设施上运行代理循环本身，可以考虑改用 [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)。Anthropic 托管代理循环，你的应用通过客户端 SDK 或 REST API 发送事件并接收流式结果。工具执行在 Anthropic 管理的云沙箱中运行，或在你自己基础设施上的[自托管沙箱](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes)中运行。

## 子进程模型

本页的每个托管决策都源于 SDK 运行代理的方式。当你的代码调用 `query()` 时，SDK 会启动单独的 `claude` CLI 进程并通过 stdio 与之通信。该子进程拥有 shell、工作目录以及本地磁盘上的 JSONL 会话转录。

![请求流程：客户端到你的应用，应用在容器内通过 stdio 启动 claude CLI 子进程；子进程写入本地磁盘并通过 HTTPS 调用 api.anthropic.com](images/img-01-00a92c.svg)

一个代理会话对应一个子进程。运行 N 个并发会话需要 N 个子进程，每个都有自己的进程树和转录文件。默认情况下它们都继承你的应用的工作目录。当会话需要独立的工作目录时，在每个会话的 `query()` 调用的选项中传入不同的 `cwd`：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Summarize the files in this directory",
  options: { cwd: "/work/session-a" },
})) {
  console.log(message);
}
```

```python Python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, query


async def main():
    async for message in query(
        prompt="Summarize the files in this directory",
        options=ClaudeAgentOptions(cwd="/work/session-a"),
    ):
        print(message)


asyncio.run(main())
```

本页的 TypeScript 示例使用顶层 `await`，因此请把它们保存为 `.mts` 文件，或在 `package.json` 中设置 `"type": "module"`。

### 存放在本地磁盘上的状态

有三类代理状态默认存放在容器的文件系统中。它们都无法在容器重启、缩容或迁移到其他节点后保留。

| 状态 | 默认位置 |
| - | - |
| 会话转录 | `~/.claude/projects/`，若设置了 `CLAUDE_CONFIG_DIR` 则为其下的 `projects/` 目录 |
| `CLAUDE.md` 记忆文件 | 用户层为 `~/.claude/CLAUDE.md`，项目层为会话的工作目录 |
| 工作目录产物 | 会话的工作目录 |

要跨主机持久化转录，请配置 [`SessionStore` 适配器](https://code.claude.com/docs/en/agent-sdk/session-storage)。记忆文件和其他工作目录产物需要自己的存储策略，例如挂载卷或对象存储同步。

关于会话、恢复和分支在 API 层面的工作方式，参见[会话](https://code.claude.com/docs/en/agent-sdk/sessions.md)。

## 选择会话模式

这四种模式涵盖会话生命周期：容器存活时长相对于它所服务的会话的关系。关于容器运行的位置，[托管 cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/claude_agent_sdk/07_Hosting_the_agent.ipynb)提供了面向本地 Docker、Modal 和 Kubernetes 的[可部署代码](https://github.com/anthropics/claude-cookbooks/tree/main/claude_agent_sdk/hosting)。在这里选择会话模式，再从 cookbook 中选择部署目标。

### 临时会话（Ephemeral sessions）

为每个用户任务创建一个容器，并在任务完成时销毁它。最适合一次性任务。用户可能仍会在任务完成过程中与 AI 交互，但一旦完成，容器就会被销毁。

示例工作负载包括缺陷调查与修复、发票和收据提取、文档翻译以及媒体转换。

该容器运行一次性入口点，从 `TASK_PROMPT` 环境变量读取任务，调用 SDK，然后退出。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const prompt = process.env.TASK_PROMPT!;
for await (const message of query({ prompt, options: { maxTurns: 20 } })) {
  console.log(message);
}
```

```python Python
import asyncio
import os

from claude_agent_sdk import ClaudeAgentOptions, query


async def main():
    async for message in query(
        prompt=os.environ["TASK_PROMPT"],
        options=ClaudeAgentOptions(max_turns=20),
    ):
        print(message)


asyncio.run(main())
```

该脚本在每条消息到达时打印它，包括任务在轮次限制内完成时 `subtype` 为 `success` 的结果消息。如果任务反而触及 20 轮限制，结果消息的 `subtype` 为 `error_max_turns`，并且 `query()` 调用在产出该消息后抛出错误，因此如果容器需要干净地退出，请把循环包在 try 块中。错误子类型参见[处理结果](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#handle-the-result)。

### 长时会话（Long-running sessions）

运行持久化的容器实例（通常每个容器托管多个 SDK 进程）来服务持续进行的工作。最适合会自主行动、提供内容或处理高吞吐消息流的代理。

示例工作负载包括分拣并回复来信的邮件代理、通过容器端口托管每位用户可编辑站点的站点构建器，以及处理来自 Slack 这类平台持续流量的聊天机器人。

容器暴露 HTTP 或 WebSocket 端点，并将每个活动会话映射到一个长期存活的查询及其背后的子进程。让会话保持打开和温暖的调用在两种 SDK 中有所不同：

* **TypeScript**：使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md#send-more-than-one-message-to-a-session)向活动会话添加轮次。调用 [`startup()`](https://code.claude.com/docs/en/agent-sdk/typescript#startup)在传入流量到达之前预热子进程。如果你直到首个请求到达才知道会话的工作目录，请改用 [`prewarm()`](https://code.claude.com/docs/en/agent-sdk/typescript#prewarm)预热。
* **Python**：使用 [`ClaudeSDKClient`](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)让会话跨轮次保持打开。

调整容器大小，使其能在内存中容纳最大数量的并发会话。

### 混合会话（Hybrid sessions）

临时容器在启动时从 [`SessionStore`](https://code.claude.com/docs/en/agent-sdk/session-storage) 恢复数据，并把更新持久化回去。最适合跨多次交互但在其间空闲的会话。容器在空闲期间关停，在用户返回时重新启动。

示例工作负载包括间歇性汇报进度的个人项目管理器、在数小时内暂停和恢复的深度研究，以及跨交互加载工单历史的客户支持代理。

根据你预计用户返回的频率调整提供商的空闲超时。在没有配置 `SessionStore` 的情况下关闭容器会连带丢失转录，因此对于此模式，存储是必需的，不是可选的。

该模式的关键在于通过 ID 恢复会话并附带共享存储：

```typescript TypeScript
import { query, type SessionStore } from "@anthropic-ai/claude-agent-sdk";

declare const userInput: string;
declare const sessionId: string;          // looked up from your database by user
declare const sessionStore: SessionStore; // an object store, key-value store, database, or your own adapter

for await (const message of query({
  prompt: userInput,
  options: { resume: sessionId, sessionStore },
})) {
  // ...
}
```

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions, SessionStore
import asyncio

user_input: str = ...
session_id: str = ...              # looked up from your database by user
session_store: SessionStore = ...  # an object store, key-value store, database, or your own adapter


async def main():
    async for message in query(
        prompt=user_input,
        options=ClaudeAgentOptions(
            resume=session_id,
            session_store=session_store,
        ),
    ):
        ...


asyncio.run(main())
```

### 多代理容器

在一个容器内运行多个 SDK 子进程。最适合必须紧密协作的代理，例如代理在共享环境中彼此交互的多代理模拟。

给每个代理自己的工作目录，以免它们覆盖彼此的文件，并隔离设置加载，以免每个代理的 `CLAUDE.md` 文件在代理之间泄漏。具体选项参见[多租户隔离](#multi-tenant-isolation)。

## 准备容器

### 基于容器的沙箱化

在沙箱化容器中运行 SDK，以获得进程隔离、资源限制、网络控制和临时文件系统。

选择提供商时要回答的问题：

* **谁运行沙箱**：沙箱即服务提供商为你运营基础设施，而自托管选项提供由你自己运行的软件。
* **冷启动延迟**：从“创建沙箱”到“准备好接受第一个请求”需要多久。临时模式需要亚秒级启动。长时模式可以容忍更长的时间。
* **持久化存储**：提供商是提供持久卷还是只有临时磁盘。混合模式需要在某处有持久化存储，无论是在沙箱内还是沙箱旁。
* **定价模式**：按秒、按请求还是固定按小时计费。按秒计费适合突发的临时工作负载。按小时计费适合长时会话。
* **网络**：是否支持自定义出口规则、出站代理以及面向受监管环境的私有 VPC 对等连接。

关于 Docker、gVisor 和 Firecracker 等自托管选项以及详细的隔离配置，参见[隔离技术](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md#isolation-technologies)。

### 运行时依赖

容器需要你的 SDK 所用语言的运行时：

* Python SDK 需要 Python 3.10+，TypeScript SDK 需要 Node.js 18.14+
* 在大多数安装中，TypeScript 和 Python SDK 都捆绑了原生 Claude Code 二进制文件，启动的 CLI 不需要单独安装 Node.js。关于需要单独安装原生 Claude Code 的安装方式，参见[快速入门的安装说明](https://code.claude.com/docs/en/agent-sdk/quickstart.md)。

捆绑的二进制文件锁定到 SDK 包版本，因此更新 SDK 就是更新 CLI 的方式。SDK 遵循 semver：持续采用补丁版本，在采用次版本之前审阅 [TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md) 或 [Python](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md) 变更日志。

### 资源

对于新启动的实例，每个代理 1 GiB RAM、5 GiB 磁盘和 1 个 CPU 是合理的起点。内存使用量随会话长度和工具活动而增长，因此请针对你实际需要的会话长度和并发量来规划容量，而不是按空闲基线。关于如何计算每台主机可运行多少代理，参见[扩缩容与并发](#scaling-and-concurrency)。

### 网络

SDK 需要到 `api.anthropic.com` 的出站 HTTPS，或在 Amazon Bedrock 或 Google Cloud 的 Agent Platform 上运行时到提供商区域端点的出站 HTTPS。如果你的代理使用 [MCP 服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md)或外部工具，它们还需要到那些端点的出站访问。在生产环境中，让出站流量经由强制实施域名允许列表、注入凭据并记录请求的出口代理。完整模式参见[安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md)。

对于入站流量，在容器上暴露 HTTP 或 WebSocket 端口。你的应用在该端口上处理客户端请求并在内部调用 SDK；子进程本身不监听网络。

## 处理生产环境事项

在发布自托管代理之前，先梳理好这些决策。

### 会话与状态持久化

默认的本地磁盘在重启、缩容或迁移到其他节点时会丢失。对于任何用户期望恢复的会话，请用 [`SessionStore` 适配器](https://code.claude.com/docs/en/agent-sdk/session-storage)将转录镜像到持久化存储。关于对象存储、键值存储和数据库的示例适配器以及面向你自己的实现的一致性测试套件，参见[参考实现](https://code.claude.com/docs/en/agent-sdk/session-storage.md#reference-implementations)。

关于 `SessionStore` 行为的三个须知：

* **仅转录**：`SessionStore` 镜像转录，而不是 `CLAUDE.md` 记忆文件或其他工作目录产物。请挂载共享卷或单独同步这些内容。
* **镜像而非替代**：子进程先写入本地磁盘，SDK 再把每批内容的副本转发到存储。新会话的本地转录在运行结束后仍然存在；从存储恢复的运行会在结束时删除其本地副本，因此存储持有唯一的持久化副本。参见[双写架构](https://code.claude.com/docs/en/agent-sdk/session-storage.md#dual-write-architecture)。
* **`mirror_error` 消息**：当 SDK 无法把一批内容投递到存储时，它会丢弃该批内容，发出 `{ type: "system", subtype: "mirror_error" }` 消息，并继续查询。如果存储持久性很重要，请对这些消息告警。重试和超时行为参见[镜像写入尽力而为](https://code.claude.com/docs/en/agent-sdk/session-storage.md#mirror-writes-are-best-effort)。

### 可观测性

Agent SDK 代理是长生命周期进程，会在许多 API 往返中发起工具调用。没有遥测，你无法看到运行了哪些工具、花了多长时间或会话卡在哪里。

SDK 从环境中继承 OpenTelemetry 配置。在容器或编排器层面设置 OTEL 环境变量，以便每次 `query()` 调用把 span、指标和日志事件导出到你的收集器。下面的示例为三种信号都启用 OTLP 导出。`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA` 仅在追踪（trace）时需要；如果只导出指标和日志，请省略它。

```bash title=".env"
CLAUDE_CODE_ENABLE_TELEMETRY=1
CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_ENDPOINT=http://collector.example.com:4318
```

默认情况下，导出中不包含提示词文本和工具输入。关于需主动开启（opt-in）的标志，参见[控制导出中的敏感数据](https://code.claude.com/docs/en/agent-sdk/observability.md#control-sensitive-data-in-exports)；完整信号目录参见[可观测性](https://code.claude.com/docs/en/agent-sdk/observability.md)。

### 认证与密钥

托管时有三项认证事项很重要：

* **Anthropic API**：子进程从其环境读取 `ANTHROPIC_API_KEY`。从你的密钥管理器提供它，或设置 `ANTHROPIC_BASE_URL` 把模型调用路由到在容器外部注入密钥的代理。代理模式参见[凭据管理](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md#credential-management)，支持的认证方法参见 [SDK 快速入门中的设置](https://code.claude.com/docs/en/agent-sdk/quickstart.md#setup)。
* **入站**：把认证放在代理容器前的网关处。代理应接收已预认证的请求，不应该是验证用户 token 的组件。
* **出站工具**：把工具凭据留在代理环境之外。让出站调用经由在请求离开容器后注入 API 密钥的代理。代理发起调用；代理服务器（proxy）添加凭据。

### 扩缩容与并发

每个会话在自己的子进程中运行，因此一台主机上的并发量受其内存能容纳多少子进程的限制。

用此公式规划每台主机的大小：

```text
agents per host = (host RAM - overhead) / (per-session RAM ceiling)
```

通过在你的预期工具负载下运行一个代表性会话到目标长度并记录峰值 RSS，来衡量每会话上限。[资源](#resources)中的 1 GiB 起点是下限而不是上限。

水平扩缩容的路由取决于你的模式。对于容器承载许多会话的长时会话，在负载均衡器后运行一个容器池，并使用 `sessionId` 的一致性哈希把每个会话固定到一个容器。被固定的会话会持续命中同一个容器，因此命中同一个正在运行的子进程，直到被驱逐或容器重启。

### 成本

Anthropic 的 token 成本通常比容器基础设施成本高出一个数量级或更多。最低配置的容器运行成本约为每小时 \$0.05，而单个长时间代理会话可能花费数美元的 token。每会话 token 核算参见[成本跟踪](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)。

### 多租户隔离

SDK 的默认行为从文件系统读取设置和 `CLAUDE.md` 记忆文件。在服务多个租户的共享容器中，这些文件可能把一个租户的上下文泄漏到另一个租户的会话中。

要在共享容器内隔离租户，请执行以下操作：

* 在 TypeScript 中传入 `settingSources: []`，或在 Python 中传入 `setting_sources=[]`，以跳过用户、项目和本地设置。
* 在 `env` 中设置 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。位于 `~/.claude/projects/<project>/memory/` 的[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)会加载到系统提示词中，与 `settingSources` 无关。关于其他无条件加载的输入，参见[settingSources 不控制的内容](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#what-settingsources-does-not-control)。
* 将 `CLAUDE_CONFIG_DIR` 指向每个租户独立的目录，以免租户共享 `~/.claude.json` 全局配置。当每个配置目录服务一个工作目录且你不传入 [`SessionStore`](https://code.claude.com/docs/en/agent-sdk/session-storage)时，你还可以在 `env` 中设置 [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/en/sessions#name-the-project-directory-yourself)，以保持其下的转录路径简短。需要 TypeScript Agent SDK v0.3.234 或更高版本，或 Python Agent SDK v0.2.140 或更高版本。
* 使用每个租户独立的工作目录。在每次 `query()` 调用中显式传入 `cwd`。
* 如果传入 `SessionStore`，给每个租户自己的存储位置，例如适配器中独立的键前缀。
* 在你的代理服务器上应用按租户的出口规则，例如不同的出站 IP、凭据或域名允许列表，使被攻陷的租户无法通过另一个租户的出站策略外泄数据。

下面的示例将设置、自动记忆、配置目录和工作目录选项一起应用。构造 `tenantDir` 和 `configDir`，使每个租户获得其他租户无法读取的路径。在 TypeScript 中，`env` 替换子进程环境，因此展开 `...process.env` 以保留继承的变量（如 `PATH` 和 `ANTHROPIC_API_KEY`）。在 Python 中，`env` 合并到继承环境之上。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

declare const prompt: string;
declare const tenantDir: string;
declare const configDir: string;

for await (const message of query({
  prompt,
  options: {
    cwd: tenantDir,
    settingSources: [],
    env: {
      ...process.env,
      CLAUDE_CONFIG_DIR: configDir,
      CLAUDE_CODE_DISABLE_AUTO_MEMORY: "1",
    },
  },
})) {
  // ...
}
```

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions
import asyncio

prompt: str = ...
tenant_dir: str = ...
config_dir: str = ...


async def main():
    async for message in query(
        prompt=prompt,
        options=ClaudeAgentOptions(
            cwd=tenant_dir,
            setting_sources=[],
            env={
                "CLAUDE_CONFIG_DIR": config_dir,
                "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1",
            },
        ),
    ):
        ...


asyncio.run(main())
```

## 已知限制

在部署设计中为这些限制做好规划。

| 限制 | 应对方式 |
| - | - |
| 无顶层会话超时 | 会话不会自行超时。在 TypeScript 中设置 `maxTurns` 或在 Python 中设置 `max_turns`，限制代理在停止前执行的[轮次](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#turns-and-messages)数。 |
| 长会话中的内存增长 | 限制会话长度，或定期回收子进程。参见[扩缩容与并发](#scaling-and-concurrency)。 |
| 大型并行子代理扇出可能触及速率限制 | 把工作拆成更小的批次，而不是发出一次大规模派发。 |
| 无按子代理的实际耗时截止时间 | 在子代理的 `AgentDefinition` 中用 `maxTurns` 限制每个[子代理](https://code.claude.com/docs/en/agent-sdk/subagents.md)。`CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` 设置一个停滞看门狗，在子代理停止产生输出时触发；它不是总运行时间截止时间。 |

## 排查部署失败

当在本机正常工作的代理在已部署的服务中失败时，使用本节。下面每一项指出一种失败，并链接到涵盖它的条目：

* **服务启动时找不到 CLI**：在 Python 中，容器或服务管理器运行你的应用时使用的 `PATH` 与你的 shell 不同，因此本地可用的安装对该进程不可见。在 TypeScript 中，镜像构建跳过了 SDK 的可选依赖，或 `pathToClaudeCodeExecutable` 指向镜像中不存在的文件。参见 [找不到 Claude Code](https://code.claude.com/docs/en/agent-sdk/troubleshooting.md#clinotfounderror-claude-code-not-found)。
* **镜像中存在 CLI 但无法启动**：Claude Code 无法从与容器架构或 libc 不匹配的二进制文件启动，或从在镜像构建中丢失执行权限的文件启动。参见[启动 Claude Code 失败](https://code.claude.com/docs/en/agent-sdk/troubleshooting.md#cliconnectionerror-failed-to-start-claude-code)。
* **Claude Code 进程在运行中途退出**：你的应用收到的错误取决于 SDK 语言以及 CLI 是否先报告了错误结果。[CLI 进程退出](https://code.claude.com/docs/en/agent-sdk/troubleshooting.md#cli-process-exit)下的条目涵盖每条消息。

## 后续步骤

* [托管 cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/claude_agent_sdk/07_Hosting_the_agent.ipynb)：带面向 Docker、Modal 和 Kubernetes 的[可部署代码](https://github.com/anthropics/claude-cookbooks/tree/main/claude_agent_sdk/hosting)的 notebook 演练。
* [会话存储](https://code.claude.com/docs/en/agent-sdk/session-storage.md)：用 `SessionStore` 适配器跨主机持久化转录。
* [可观测性](https://code.claude.com/docs/en/agent-sdk/observability.md)：把 OTEL 追踪、指标和日志导出到你的收集器。
* [安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md)：网络控制、凭据管理和隔离加固。
* [成本跟踪](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)：每会话 token 与成本核算。
