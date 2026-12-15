---
title: "文档：OpenTelemetry 可观测性"
linkTitle: "OpenTelemetry 观测"
date: 2026-12-15
originalTitle: "Observability with OpenTelemetry"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/observability"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Agent SDK 如何通过 OpenTelemetry 将 traces、metrics 和 log events 以 OTLP 导出到可观测性后端。SDK 本身不产生遥测，而是把环境变量配置传给其运行的 Claude Code CLI 子进程；默认子进程继承进程环境，也可在每次调用的 `env` 中设置（Python 与继承环境合并，TypeScript 则整体替换）。三类信号各自独立启用：`OTEL_METRICS_EXPORTER`、`OTEL_LOGS_EXPORTER` 和需要 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` 的 `OTEL_TRACES_EXPORTER`，且必须先设置 `CLAUDE_CODE_ENABLE_TELEMETRY=1`；默认 metrics 每 60 秒、traces 和 logs 每 5 秒导出。Span 包括 `claude_code.interaction`、`claude_code.llm_request`、`claude_code.tool` 和 `claude_code.hook`，SDK 自动传播 W3C 的 `TRACEPARENT`/`TRACESTATE`，并可用 `OTEL_SERVICE_NAME`、`OTEL_RESOURCE_ATTRIBUTES` 及 `enduser.id`、`tenant.id` 标记和归属到终端用户。默认不记录 prompt 文本和工具内容，需用 `OTEL_LOG_USER_PROMPTS=1`、`OTEL_LOG_TOOL_DETAILS=1`、`OTEL_LOG_TOOL_CONTENT=1`（默认截断 60 KB）和 `OTEL_LOG_RAW_API_BODIES` 等显式开启。

**保留理由**：说明 SDK 遥测通过 CLI 子进程导出的配置方式、三信号与 span 结构、追踪上下文传播，以及敏感内容开关和审计事件。

---

使用 OpenTelemetry 的可观测性

> 使用 OpenTelemetry 将 Agent SDK 的追踪（traces）、指标（metrics）和事件导出到你的可观测性后端。

当你在生产环境中运行 agent 时，你需要了解它们做了什么的可见性：

* 它们调用了哪些工具
* 每次模型请求花了多长时间
* 花费了多少 token
* 失败发生在哪里

Agent SDK 可以将这些数据作为 OpenTelemetry 追踪、指标和日志事件（log events）导出到任何接受 OpenTelemetry 协议（OTLP）的后端，无论是托管可观测性平台还是自托管收集器（collector）。

本指南解释 SDK 如何发出遥测、如何配置导出，以及数据到达后端后如何打标签和过滤。如果想直接从 SDK 响应流读取 token 用量和成本而不导出到后端，请参阅[跟踪成本与用量](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)。

> [!NOTE]
>
> 关于 Claude API 或 Managed Agents，请参阅 [Claude API 的 OpenTelemetry](https://platform.claude.com/docs/en/manage-claude/opentelemetry)。

## 遥测如何从 SDK 流出

Agent SDK 将 Claude Code CLI 作为子进程运行，并通过本地管道与其通信。CLI 内置 OpenTelemetry 插桩：它为每次模型请求和工具执行记录 span，为 token 和成本计数器发出指标，并为提示词和工具结果发出结构化日志事件。SDK 本身不产生遥测。相反，它将配置传递给 CLI 进程，由 CLI 直接导出到你的收集器。

配置以环境变量形式传递。默认情况下，子进程继承你的应用环境，因此你可以在以下两个位置之一配置遥测：

* **进程环境：** 在应用启动前在 shell、容器或编排器中设置变量。每次 `query()` 调用都会自动获取它们，无需更改代码。这是生产部署的推荐方式。
* **单次调用选项：** 在 `ClaudeAgentOptions.env`（Python）或 `options.env`（TypeScript）中设置变量。当同一进程中的不同 agent 需要不同遥测设置时使用。在 Python 中，`env` 会合并到继承环境之上。在 TypeScript 中，`env` 会完全替换继承环境，因此请在你传入的对象中包含 `...process.env`。

CLI 导出三种独立的 OpenTelemetry 信号。每种都有自己的启用开关和自己的导出器，因此你可以只打开所需的那些。

| 信号 | 包含内容 | 启用方式 |
| - | - | - |
| 指标（Metrics） | token、成本、会话、代码行数和工具决策的计数器 | `OTEL_METRICS_EXPORTER` |
| 日志事件（Log events） | 每个提示词、API 请求、API 错误和工具结果的结构化记录 | `OTEL_LOGS_EXPORTER` |
| 追踪（Traces） | 每次交互、模型请求、工具调用和 hook 的 span（beta） | `OTEL_TRACES_EXPORTER` 加上 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` |

完整的指标名称、事件名称和属性列表请参阅 Claude Code [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) 参考。Agent SDK 发出相同的数据，因为它运行相同的 CLI。Span 名称列在下面的[读取 agent 追踪](#read-agent-traces)中。

## 启用遥测导出

在你设置 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 并选择至少一个导出器之前，遥测是关闭的。最常见的配置通过 OTLP HTTP 将三种信号全部发送到收集器。

以下示例在一个字典中设置变量，并通过 `options.env` 传递它们。agent 运行一个任务，CLI 在循环消费响应流的同时将 span、指标和事件导出到 `collector.example.com` 的收集器：

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

OTEL_ENV = {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    # Required for traces, which are in beta. Metrics and log events do not need this.
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    # Choose an exporter per signal. Use otlp for the SDK; see the Note below.
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    # Standard OTLP transport configuration.
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://collector.example.com:4318",
    "OTEL_EXPORTER_OTLP_HEADERS": "Authorization=Bearer your-token",
}


async def main():
    options = ClaudeAgentOptions(env=OTEL_ENV)
    async for message in query(
        prompt="List the files in this directory", options=options
    ):
        print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const otelEnv = {
  CLAUDE_CODE_ENABLE_TELEMETRY: "1",
  // Required for traces, which are in beta. Metrics and log events do not need this.
  CLAUDE_CODE_ENHANCED_TELEMETRY_BETA: "1",
  // Choose an exporter per signal. Use otlp for the SDK; see the Note below.
  OTEL_TRACES_EXPORTER: "otlp",
  OTEL_METRICS_EXPORTER: "otlp",
  OTEL_LOGS_EXPORTER: "otlp",
  // Standard OTLP transport configuration.
  OTEL_EXPORTER_OTLP_PROTOCOL: "http/protobuf",
  OTEL_EXPORTER_OTLP_ENDPOINT: "https://collector.example.com:4318",
  OTEL_EXPORTER_OTLP_HEADERS: "Authorization=Bearer your-token",
};

for await (const message of query({
  prompt: "List the files in this directory",
  // env replaces the inherited environment in TypeScript, so spread
  // process.env first to keep PATH, ANTHROPIC_API_KEY, and other variables.
  options: { env: { ...process.env, ...otelEnv } },
})) {
  console.log(message);
}
```

因为子进程默认继承你的应用环境，你也可以在 Dockerfile、Kubernetes manifest 或 shell 配置中导出这些变量并完全省略 `options.env` 来达到相同结果。

要确认导出正常工作，请在任务完成后检查收集器的日志中是否有传入的 span、指标和日志事件。CLI 默认在导出错误时静默失败：如果端点不可达或拒绝数据，agent 仍会正常运行，CLI 会丢弃遥测而不会在你的应用中暴露错误。要暴露导出器错误，请与导出器变量一起设置 [`CLAUDE_CODE_OTEL_DIAG_STDERR=1`](https://code.claude.com/docs/en/env-vars)，并通过 SDK 的 `stderr` 回调（Python）或 `stderr` 选项（TypeScript）读取诊断信息。需要 Claude Code v2.1.179 或更高版本。

> [!NOTE]
>
> `console` 导出器将遥测写入标准输出，而 SDK 将标准输出用作消息通道。通过 SDK 运行时不要将 `console` 设为导出器值。若要在本地检查遥测，请将 `OTEL_EXPORTER_OTLP_ENDPOINT` 指向本地 OpenTelemetry Collector。

### 从短生命周期调用中刷新遥测

CLI 会批处理遥测并定期导出。在干净退出进程时，它会尝试刷新待处理数据，但刷新受限于较短的超时，因此如果收集器响应慢，span 仍可能被丢弃。如果你的进程在 CLI 关闭之前被杀死，仍在批处理缓冲区中的任何内容都会丢失。降低导出间隔可以缩短这两个窗口。

默认情况下，指标每 60 秒导出一次，追踪和日志每 5 秒导出一次。以下示例缩短了全部三个间隔，以便在短任务仍在运行时数据就能到达收集器：

```python Python
OTEL_ENV = {
    # ... exporter configuration from the previous example ...
    "OTEL_METRIC_EXPORT_INTERVAL": "1000",
    "OTEL_LOGS_EXPORT_INTERVAL": "1000",
    "OTEL_TRACES_EXPORT_INTERVAL": "1000",
}
```

```typescript TypeScript
const otelEnv = {
  // ... exporter configuration from the previous example ...
  OTEL_METRIC_EXPORT_INTERVAL: "1000",
  OTEL_LOGS_EXPORT_INTERVAL: "1000",
  OTEL_TRACES_EXPORT_INTERVAL: "1000",
};
```

## 读取 agent 追踪

追踪能让你最详细地查看 agent 运行情况。设置 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` 后，agent 循环的每一步都会成为一个可以在追踪后端中检查的 span：

* **`claude_code.interaction`：** 包装 agent 循环的单个回合，从接收提示词到产生响应。
* **`claude_code.llm_request`：** 包装每次对 Claude API 的调用，属性包含模型名称、延迟和 token 计数。
* **`claude_code.tool`：** 包装每次工具调用，包含权限等待（`claude_code.tool.blocked_on_user`）和执行本身（`claude_code.tool.execution`）的子 span。
* **`claude_code.hook`：** 包装每次 [hook](https://code.claude.com/docs/en/agent-sdk/hooks.md) 执行。需要详细的 beta 追踪（`ENABLE_BETA_TRACING_DETAILED=1` 和 `BETA_TRACING_ENDPOINT`），这一对变量还会[改变你的日志和追踪的去向](https://code.claude.com/docs/en/env-vars.md#variables)。

`llm_request`、`tool` 和 `hook` span 是外层 `claude_code.interaction` span 的子级。当 agent 通过 Agent 工具生成子 agent 时，子 agent 的 `llm_request` 和 `tool` span 会嵌套在父 agent 的 `claude_code.tool` span 下，因此完整的委派链会显示为一条追踪。

Span 默认带有 `session.id` 属性。当你对同一个[会话](https://code.claude.com/docs/en/agent-sdk/sessions.md)发起多次 `query()` 调用时，在后端按 `session.id` 过滤即可将它们视为一条时间线。如果你将 `OTEL_METRICS_INCLUDE_SESSION_ID` 设为假值，Claude Code 会省略该属性。

> [!NOTE]
>
> 追踪处于 beta 阶段。span 名称和属性可能在不同版本之间变化。关于追踪导出器配置变量，请参阅 Monitoring 参考中的[追踪（beta）](https://code.claude.com/docs/en/monitoring-usage.md#traces-beta)。

## 将追踪关联到你的应用

SDK 会自动将 W3C 追踪上下文传播到 CLI 子进程中。当你在应用中有一个活动的 OpenTelemetry span 时调用 `query()`，SDK 会将 `TRACEPARENT` 和 `TRACESTATE` 注入子进程环境，CLI 会读取它们，使其 `claude_code.interaction` span 成为你的 span 的子级。这样 agent 运行会出现在你应用的追踪内部，而不是作为断开的根 span。

运行期间发出的 OTLP 事件日志记录携带相同的追踪上下文：设置 `TRACEPARENT` 后，每条记录的 `trace_id` 和 `span_id` 与你的应用追踪匹配，因此你可以在后端将[事件](https://code.claude.com/docs/en/monitoring-usage.md#events)关联到 span。在 v2.1.212 之前，在活动 span 之外发出的事件记录不携带 `trace_id` 或 `span_id`。

启用追踪上下文传播后，CLI 还会将 `TRACEPARENT` 转发给它运行的每条 Bash 和 PowerShell 命令。如果通过 Bash 工具启动的命令发出自己的 OpenTelemetry span，这些 span 会嵌套在包装该命令的 `claude_code.tool.execution` span 下。

当你在 `options.env` 中显式设置 `TRACEPARENT` 时会跳过自动注入，因此如有需要你可以固定特定的父上下文。交互式 CLI 会话完全忽略入站的 `TRACEPARENT`；只有 Agent SDK 和 `claude -p` 运行会采用它。完整的 span 和属性参考请参阅 Monitoring 参考中的[追踪（beta）](https://code.claude.com/docs/en/monitoring-usage.md#traces-beta)。

## 为 agent 的遥测打标签

默认情况下，CLI 将 `service.name` 报告为 `claude-code`。如果你运行多个 agent，或者将 SDK 与其他导出到同一收集器的服务一起运行，请覆盖服务名称并添加资源属性，以便在后端按 agent 过滤。

以下示例重命名服务并附加部署元数据。这些值会作为 OpenTelemetry 资源属性应用于 agent 发出的每个 span、指标和事件：

```python Python
options = ClaudeAgentOptions(
    env={
        # ... exporter configuration from the Enable telemetry export example ...
        "OTEL_SERVICE_NAME": "support-triage-agent",
        "OTEL_RESOURCE_ATTRIBUTES": "service.version=1.4.0,deployment.environment=production",
    },
)
```

```typescript TypeScript
const options = {
  env: {
    ...process.env,
    // ... exporter configuration from the Enable telemetry export example ...
    OTEL_SERVICE_NAME: "support-triage-agent",
    OTEL_RESOURCE_ATTRIBUTES:
      "service.version=1.4.0,deployment.environment=production",
  },
};
```

## 将操作归属到你的终端用户

CLI 根据它调用 Anthropic 时所用的凭证，为每个事件附加[身份属性](https://code.claude.com/docs/en/monitoring-usage.md#standard-attributes)。当你构建一个从单个部署服务多个终端用户的应用时，这些属性标识的是你服务的凭证，而不是 agent 代表其行动的终端用户。

要让工具调用和 MCP 活动可归属到你应用的终端用户，请在每次 `query()` 调用中将终端用户身份作为资源属性注入。在插值前对值进行百分号编码，因为 `OTEL_RESOURCE_ATTRIBUTES` [保留逗号、空格和等号](https://code.claude.com/docs/en/monitoring-usage.md#multi-team-organization-support)。以下示例将请求用户和租户附加到来自单个请求的每个 span 和事件。它假设有一个来自你的 web 框架、携带用户和租户 ID 的 `request` 对象：

```python Python
from urllib.parse import quote

options = ClaudeAgentOptions(
    env={
        # ... exporter configuration from the Enable telemetry export example ...
        # request is the incoming request object from your web framework.
        "OTEL_RESOURCE_ATTRIBUTES": f"enduser.id={quote(request.user_id)},tenant.id={quote(request.tenant_id)}",
    },
)
```

```typescript TypeScript
const options = {
  env: {
    ...process.env,
    // ... exporter configuration from the Enable telemetry export example ...
    // request is the incoming request object from your web framework.
    OTEL_RESOURCE_ATTRIBUTES: `enduser.id=${encodeURIComponent(request.userId)},tenant.id=${encodeURIComponent(request.tenantId)}`,
  },
};
```

附加终端用户身份后，这些事件会成为你可以转发到安全信息与事件管理（Security Information and Event Management，SIEM）平台的按用户审计轨迹：

* `tool_decision` 和 `tool_result`：每次工具调用、它被允许还是拒绝，以及其结果
* `mcp_server_connection`：MCP 服务器连接和连接失败
* `permission_mode_changed`：权限模式更改

这些事件导出为以 `claude_code.` 为前缀的日志记录，例如 `claude_code.tool_decision`。安全相关事件的完整列表以及每个事件携带的属性，请参阅 Monitoring 参考中的[审计安全事件](https://code.claude.com/docs/en/monitoring-usage.md#audit-security-events)。

## 控制导出中的敏感数据

遥测默认是结构性的。持续时间、模型名称和工具名称会记录在每个 span 上；当底层 API 请求返回用量数据时记录 token 计数，因此失败或中止请求的 span 可能省略它们。你的 agent 读取和写入的内容默认不被记录。以下选择启用的变量会向导出数据中添加内容：

| 变量 | 增加的内容 |
| - | - |
| `OTEL_LOG_USER_PROMPTS=1` | `claude_code.user_prompt` 事件和 `claude_code.interaction` span 上的提示词文本 |
| `OTEL_LOG_TOOL_DETAILS=1` | `claude_code.tool_result` 事件上的工具输入参数，例如文件路径、shell 命令和搜索模式，以及[成本和 token 指标](https://code.claude.com/docs/en/monitoring-usage.md#cost-counter)中的真实 agent、skill、插件和 MCP 服务器名称。自动模式分类器在阻止调用时指出的策略或内置规则，作为 `claude_code.tool_decision` 事件上的 [`classifier_category`](https://code.claude.com/docs/en/monitoring-usage#tool-decision-event) |
| `OTEL_LOG_TOOL_CONTENT=1` | `claude_code.tool` 上的 [`tool.output` span 事件](https://code.claude.com/docs/en/monitoring-usage#tool-output-span-event)，包含文件内容、Bash 输出，以及 MCP 工具、WebFetch 和 WebSearch 返回的内容，默认截断到 60 KB，可通过 `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` 配置（后者需要 Claude Code v2.1.214 或更高版本）。来自 MCP 工具、WebFetch 和 WebSearch 的结果需要 Claude Code v2.1.283 或更高版本。需要启用[追踪](#read-agent-traces)。Span 属性在[各自的开关](https://code.claude.com/docs/en/monitoring-usage.md#new-context-gates)下携带工具内容 |
| `OTEL_LOG_RAW_API_BODIES` | 完整的 Anthropic Messages API 请求和响应 JSON，作为 `claude_code.api_request_body` 和 `claude_code.api_response_body` 日志事件。设为 `1` 表示内联正文，默认截断到[60 KB](https://code.claude.com/docs/en/monitoring-usage.md#common-configuration-variables)；设为 `file:<dir>` 表示将未截断的正文写入磁盘，并在事件中带有 `body_ref` 路径。正文可能包含整个对话历史，其中扩展思考内容会被隐去。启用它即意味着同意上述三个变量会揭示的一切内容 |

除非你的可观测性管道获批存储你的 agent 处理的数据，否则请保持这些变量未设置。完整属性列表和隐去行为请参阅 Monitoring 参考中的[安全与隐私](https://code.claude.com/docs/en/monitoring-usage.md#security-and-privacy)。

## 相关文档

这些指南涵盖监控和部署 agent 的相邻主题：

* [跟踪成本与用量](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)：无需外部后端，直接从消息流读取 token 和成本数据。
* [托管 Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting.md)：在可以在环境层面设置 OpenTelemetry 变量的容器中部署 agent。
* [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md)：CLI 发出的每个环境变量、指标和事件的完整参考。
