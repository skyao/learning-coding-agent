---
title: "Pi 文档：SDK"
linkTitle: "SDK"
date: 2026-11-30
originalTitle: "SDK"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md"
altUrls: ["https://docs.pi.dev/latest/sdk"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [pi]
updatedAt: "提交 7df308e0b2（2026-12-13）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 7df308e0b2）：`AgentSessionRuntime` 说明补充被替换的模型运行时会被释放，工厂必须每次返回新的或同一个运行时、不能返回之前的实例；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/sdk.md；文档站 docs.pi.dev/latest/sdk 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：`@earendil-works/pi-coding-agent` 可把 Pi 嵌入 Node.js 或 Bun 进程，用 `createAgentSession()` 创建 `AgentSession`，`session.prompt()` 在运行结束（含自动重试）后返回。会话默认持久化，`SessionManager` 持有条目树并追踪活动叶子，可用 `SessionManager.inMemory()` 避免写文件；`AgentSessionRuntime` 提供 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。会话流式时发送提示必须指明是 steer 还是 follow-up，否则 `prompt()` 会被拒绝；事件可通过 `session.subscribe()` 订阅，`agent_end` 之后仍可能有后续工作，需要用 `agent_settled` 判断 Pi 不再自动继续。可通过 `modelRuntime`、`settingsManager`、`sessionManager`、`resourceLoader`、`tools` 等配置会话；CLI 内置的 `codemode`、`tool_search` 和 MCP 扩展在 SDK 会话中需手动加入，文档并列出 14 个示例。新版补充 `AgentSessionRuntime` 替换会话时会释放被替换的模型运行时，因此模型运行时工厂必须每次返回新的或同一个实例。

**保留理由**：与 RPC 文档对照，给出 Pi 进程内嵌入的 API 形态和会话/事件语义，说明 SDK 与 CLI 默认行为的差别。

---

SDK

`@earendil-works/pi-coding-agent` 把 Pi 嵌入 Node.js 或 Bun 进程。它提供对命令行应用使用的 agent、会话、工具、模型和资源的直接 TypeScript 访问。

进程内 TypeScript 集成使用 SDK。对于语言无关或隔离的子进程，见 [CLI 集成](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli-integration.md)。

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();

try {
  await session.prompt("What files are in the current directory?");
  console.log(session.getLastAssistantText());
} finally {
  session.dispose();
}
```

这使用工作目录、发现的资源、存储的设置和配置的凭据。`prompt()` 在运行结束时 resolve。

[完整的最小示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/01-minimal.ts)也流式传输文本事件。所有 [SDK 示例](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/sdk)都与仓库一起进行类型检查。

<a id="session-management"></a>

## 会话生命周期

`createAgentSession()` 创建一个 `AgentSession`。会话拥有一个对话、其模型和工具、排队消息、压缩状态和扩展运行时。

通过 `session.messages`、`session.model`、`session.thinkingLevel`、`session.systemPrompt` 和 `session.getActiveToolNames()` 读取当前状态。

`session.systemPrompt` 是只读的，返回当前生效的系统提示，包括尚未发送给模型的更改。工具更改在下一个请求之前向模型声明。

<a id="sessionmanager-api"></a>

### 会话存储

会话默认持久化。`SessionManager` 拥有持久化或内存中的条目树，并追踪其活动叶子。分支会更改该叶子而不删除被放弃的分支。当 Pi 重建模型上下文时，管理器选择活动分支并应用压缩。

`SessionManager` 是最终模型上下文的权威来源。通过使用包含那些条目的管理器构造会话，来恢复外部历史。赋值 `session.agent.state.messages` 不会替换持久化上下文。

当宿主不想要会话文件时，使用内存管理器：

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
});
```

见经过检查的[会话示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/11-sessions.ts)了解创建、打开、继续、列出和 fork 会话。[会话文件格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)定义持久化的 JSONL 契约，[消息类型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)定义转录值。确切的方法和签名请使用导出的 TypeScript 声明或 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)。

`cwd` 选择用于项目资源发现、上下文文件、会话分组和内置工具路径的工作区。当目标与 `process.cwd()` 不同时，显式传入它。

`session.dispose()` 中止活动工作、使扩展上下文失效、从 agent 断开连接并移除事件监听器。在不再需要会话时调用它。

`AgentSessionRuntime` 添加 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。每个操作都会替换活动的 `AgentSession`，并为目标工作目录重新创建服务。被替换的模型运行时会释放，因此工厂必须每次返回新的运行时或同一个运行时，绝不能返回之前的运行时。

运行时替换之后，订阅属于旧的 `AgentSession`，必须重新绑定。见[会话运行时示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/13-session-runtime.ts)。

## 发送提示

`prompt()` 在普通用户消息进入 agent 之前处理扩展命令并展开基于文件的提示词模板。对于被接受的 agent 运行，它在运行结束后 resolve，包括自动重试。

在会话已经流式传输时发送的提示必须指明它应引导当前运行还是跟随当前运行。不带该选择调用 `prompt()` 会拒绝，而不是猜测。这也适用于会话空闲时发送的提示：如果另一个提示在这个提示运行其 `input` 处理器或认证检查时启动了一次运行（例如同一 tick 中的两个 `prompt()` 调用），它会被排入那次运行或以同样的方式被拒绝。

引导消息在当前助手回合及其工具调用之后进入。跟随消息在当前运行完成其待处理工作之后进入。`steer()` 和 `followUp()` 直接暴露这些行为，并且如果输入被排队（包括在扩展转换它之后）则返回 `"queued"`，如果扩展消费了它则返回 `"handled"`。

`abort()` 停止活动操作并等待会话变为空闲。`waitForIdle()` 等待而不中止它。

## 订阅事件

当宿主需要流式输出时，在发送提示之前订阅：

```typescript
const unsubscribe = session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

try {
  await session.prompt("Explain this repository");
} finally {
  unsubscribe();
}
```

会话事件报告消息更新、工具执行、队列、压缩、重试和运行生命周期更改。

`message_end` 包含权威的已完成消息。`agent_end` 标记一次底层 agent 运行的结束，但自动恢复或排队工作仍可能随后发生。

当宿主需要知道 Pi 不会自动继续时，使用 `agent_settled`。

## 配置会话

没有覆盖时，工厂创建 `ModelRuntime`、基于文件的 `SettingsManager`、持久化的 `SessionManager`、`DefaultResourceLoader` 和配置的默认工具。

每个边界都可以显式提供：

- `modelRuntime`、`model`、`thinkingLevel` 和 `scopedModels` 控制模型访问和选择。
- `settingsManager` 提供合并的设置或内存配置。
- `sessionManager` 提供持久化或内存中的对话历史。
- `resourceLoader` 提供扩展、技能、提示词模板、主题和上下文文件。
- `tools`、`noTools`、`excludeTools` 和 `customTools` 控制活动工具集。

当你想要带选定覆盖的标准发现时，使用 `DefaultResourceLoader`。当宿主完全拥有资源存储和发现时，提供自定义 `ResourceLoader`。

<a id="inlineextension"></a>

内联扩展工厂可以通过 `DefaultResourceLoader` 提供。只有当内联扩展需要在诊断和启动输出中有稳定名称时，才给它一个 `InlineExtension` 名称。具有 `replaceable: true` 的具名内联扩展，在另一个扩展于加载期间注册了与它注册的名称相同的工具、命令或标志时会被省略，而不是两者都加载并产生冲突。CLI 的内置 codemode、工具搜索和 MCP 扩展是可替换的。带 `builtin: true` 的具名条目不是内联扩展：它提供 `builtin:<name>` 扩展的代码，该扩展像已配置的扩展文件一样加载。它默认加载，在 `pi config` 中列出，并可通过 `extensions` 设置中的 `-builtin:<name>` 或 `noExtensions` 禁用；`additionalExtensionPaths: ["builtin:<name>"]` 显式加载它。它在项目信任解析之后加载，因此不能处理 `project_trust`。CLI 的内置扩展使用它。

<a id="codemode-mcp"></a>

CLI 将 `codemode`、`tool_search` 和 MCP 作为内置扩展加载。SDK 会话不会；把 `createCodemodeExtension()`、`createToolSearchExtension()` 和 `createMcpExtension()` 添加到 `DefaultResourceLoader` 的 `extensionFactories`。`codemode` 和 `tool_search` 以非活动状态注册：通过 `defaultTools` 设置启用它们（`["+codemode", "+tool_search"]` 保留其他默认工具），或让 MCP 扩展激活它们：对具有 `codemode` 暴露方式的服务器激活 `codemode`，对具有 `deferred` 暴露方式的服务器激活 `tool_search`。MCP 扩展在 `session_start` 时连接其服务器，因此调用 `session.bindExtensions()`。见 [Codemode 与 MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/14-codemode-mcp.ts)。

关于[模型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/02-custom-model.ts)、[工具](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/05-tools.ts)、[扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/06-extensions.ts)和[完全控制](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/12-full-control.ts)的专项示例见这些示例。

## 示例

| 示例 | 用途 |
|---|---|
| [最小](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/01-minimal.ts) | 创建、发送提示、观察和释放会话 |
| [自定义模型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/02-custom-model.ts) | 选择模型和思考级别 |
| [系统提示](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/03-custom-prompt.ts) | 替换系统提示或向其追加内容 |
| [技能](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/04-skills.ts) | 发现、过滤和添加技能 |
| [工具](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/05-tools.ts) | 选择内置工具及其工作目录 |
| [扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/06-extensions.ts) | 加载基于文件的扩展和内联扩展 |
| [上下文文件](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/07-context-files.ts) | 添加或替换项目指令 |
| [提示词模板](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/08-prompt-templates.ts) | 添加文件风格的提示词模板 |
| [凭据](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/09-api-keys-and-oauth.ts) | 配置凭据和模型存储 |
| [设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/10-settings.ts) | 提供基于文件或内存中的设置 |
| [会话](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/11-sessions.ts) | 控制会话持久化和恢复 |
| [完全控制](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/12-full-control.ts) | 替换默认发现和状态服务 |
| [会话运行时](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/13-session-runtime.ts) | 安全地替换活动会话 |
| [Codemode 与 MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/14-codemode-mcp.ts) | 添加 `codemode`、`tool_search` 和 MCP 扩展 |

<a id="exports"></a>

## 资源

- [选择模型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md)涵盖模型选择和兼容端点；[提供方](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md)涵盖凭据和提供方特定设置。
- [配置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md)解释常规发现和设置；[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md)列出每个设置。
- [会话与上下文](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md)解释会话行为；[会话格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)定义持久化条目；[消息类型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)定义共享的转录值。
- [扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)、[技能](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)和[提示词模板](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md)记录通过 `ResourceLoader` 提供的资源。
- [CLI 集成](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli-integration.md)涵盖进程内 SDK 集成的 print、JSON 和 RPC 替代方案。
