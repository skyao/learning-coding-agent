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
collectedAt: 2026-12-01
tags: [产品形态, 扩展机制]
products: [pi]
updatedAt: "提交 c0b022eb17（2026-11-30）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/sdk.md；文档站 docs.pi.dev/latest/sdk 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：`@earendil-works/pi-coding-agent` 可把 Pi 嵌入 Node.js 或 Bun 进程，用 `createAgentSession()` 创建 `AgentSession`，`session.prompt()` 在运行结束（含自动重试）后返回。会话默认持久化，`SessionManager` 持有条目树并追踪活动叶子，可用 `SessionManager.inMemory()` 避免写文件；`AgentSessionRuntime` 提供 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。会话流式时发送提示必须指明是 steer 还是 follow-up，否则 `prompt()` 会被拒绝；事件可通过 `session.subscribe()` 订阅，`agent_end` 之后仍可能有后续工作，需要用 `agent_settled` 判断 Pi 不再自动继续。可通过 `modelRuntime`、`settingsManager`、`sessionManager`、`resourceLoader`、`tools` 等配置会话；CLI 内置的 `codemode`、`tool_search` 和 MCP 扩展在 SDK 会话中需手动加入，文档并列出 14 个示例。

**保留理由**：与 RPC 文档对照，给出 Pi 进程内嵌入的 API 形态和会话/事件语义，说明 SDK 与 CLI 默认行为的差别。

---

SDK

`@earendil-works/pi-coding-agent` 把 Pi 嵌入一个 Node.js 或 Bun 进程。它提供对命令行应用所使用的智能体、会话、工具、模型和资源的直接 TypeScript 访问。

需要进程内 TypeScript 集成时使用 SDK。需要与语言无关的隔离子进程时，参见 [CLI 集成](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli-integration.md)。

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

这会使用工作目录、发现的资源、存储的设置和配置好的凭据。`prompt()` 在运行结束时解析完成。

[完整的最小示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/01-minimal.ts)还会流式输出文本事件。所有 [SDK 示例](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/sdk)都随仓库一起做类型检查。

<a id="session-management"></a>

## 会话生命周期

`createAgentSession()` 创建一个 `AgentSession`。该会话拥有一个对话、它的模型和工具、排队中的消息、压缩状态以及扩展运行时。

通过 `session.messages`、`session.model`、`session.thinkingLevel`、`session.systemPrompt` 和 `session.getActiveToolNames()` 读取当前状态。

`session.systemPrompt` 是只读的，返回当前生效的系统提示词，包括尚未发送给模型的改动。工具改动会在下一个请求之前向模型声明。

<a id="sessionmanager-api"></a>

### 会话存储

会话默认是持久化的。`SessionManager` 拥有持久化或内存中的条目树，并跟踪它的活动叶子。分支会改变那个叶子，而不删除被放弃的分支。当 Pi 重建模型上下文时，管理器选择活动分支并应用压缩。

`SessionManager` 对最终确定的模型上下文具有权威性。恢复外部历史的方式是：用包含这些条目的管理器来构造会话。给 `session.agent.state.messages` 赋值不会替换持久化的上下文。

当宿主不想要会话文件时，使用内存中的管理器：

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
});
```

关于创建、打开、继续、列出和 fork 会话，参见经过检查的[会话示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/11-sessions.ts)。[会话文件格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)定义了持久化的 JSONL 契约，[消息类型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)定义了 transcript 的取值。精确的方法和签名请使用导出的 TypeScript 声明或 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)。

`cwd` 选择用于项目资源发现、上下文文件、会话分组和内置工具路径的工作区。当目标与 `process.cwd()` 不同时，显式传入它。

`session.dispose()` 中止活动工作、使扩展上下文失效、与智能体断开连接，并移除事件监听器。在不再需要会话时调用它。

`AgentSessionRuntime` 增加 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。每个操作都会替换活动的 `AgentSession`，并为目标工作目录重新创建服务。

运行时替换之后，订阅属于旧的 `AgentSession`，必须重新绑定。参见[会话运行时示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/13-session-runtime.ts)。

## 发送提示词

`prompt()` 在普通用户消息进入智能体之前处理扩展命令并展开基于文件的提示词模板。对于被接受的智能体运行，它在运行结束后解析，包括自动重试。

在会话已经在流式输出时发送的提示词，必须指明它应当引导（steer）当前运行还是跟随（follow）它。不带这个选择调用 `prompt()` 会被拒绝，而不是猜测。这也适用于会话空闲时发送的提示词：如果另一个提示词在它执行 `input` 处理器或认证检查时启动了一次运行，例如同一个 tick 里的两个 `prompt()` 调用，它会被排入那次运行或以同样的方式被拒绝。

引导消息在当前 assistant 回合及其工具调用之后进入。跟进消息在当前运行完成其待处理工作之后进入。`steer()` 和 `followUp()` 直接暴露这些行为，如果输入被排队（包括在扩展转换它之后）则返回 `"queued"`，如果某个扩展消费了它则返回 `"handled"`。

`abort()` 停止活动操作并等待会话变为空闲。`waitForIdle()` 在不中止它的情况下等待。

## 订阅事件

宿主需要流式输出时，在发送提示词之前订阅：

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

会话事件报告消息更新、工具执行、队列、压缩、重试和运行生命周期变化。

`message_end` 包含权威的已完成消息。`agent_end` 标记一次底层智能体运行的结束，但自动恢复或排队的工作仍可能紧随其后。

当宿主需要知道 Pi 不会自动继续时，使用 `agent_settled`。

## 配置会话

没有覆盖时，工厂创建一个 `ModelRuntime`、基于文件的 `SettingsManager`、持久化的 `SessionManager`、`DefaultResourceLoader` 以及配置好的默认工具。

每个边界都可以显式提供：

- `modelRuntime`、`model`、`thinkingLevel` 和 `scopedModels` 控制模型访问与选择。
- `settingsManager` 提供合并后的设置或内存中的配置。
- `sessionManager` 提供持久化或内存中的对话历史。
- `resourceLoader` 提供扩展、skills、提示词模板、主题和上下文文件。
- `tools`、`noTools`、`excludeTools` 和 `customTools` 控制活动工具集。

当你想要标准发现并带选定覆盖时，使用 `DefaultResourceLoader`。当宿主完全拥有资源存储和发现时，提供自定义的 `ResourceLoader`。

<a id="inlineextension"></a>

内联扩展工厂可以通过 `DefaultResourceLoader` 提供。只有在诊断和启动输出中需要稳定名字时，才给一个工厂 `InlineExtension` 名字。一个带 `replaceable: true` 的具名内联扩展，如果另一个扩展注册了一个与本扩展在加载期间注册的名字相同的工具、命令或 flag，它就会被略过，而不是两者都加载并冲突。CLI 内置的 codemode、tool search 和 MCP 扩展是可替换的。带 `builtin: true` 的具名条目不是内联扩展：它提供 `builtin:<name>` 扩展的代码，该扩展像配置的扩展文件一样加载。它默认加载，列在 `pi config` 中，并可通过 `extensions` 设置里的 `-builtin:<name>` 或 `noExtensions` 禁用；`additionalExtensionPaths: ["builtin:<name>"]` 会显式加载它。它在项目信任确定之后加载，所以它无法处理 `project_trust`。CLI 的内置扩展使用了它。

<a id="codemode-mcp"></a>

CLI 把 `codemode`、`tool_search` 和 MCP 作为内置扩展加载。SDK 会话不会；把 `createCodemodeExtension()`、`createToolSearchExtension()` 和 `createMcpExtension()` 加入 `DefaultResourceLoader` 的 `extensionFactories`。`codemode` 和 `tool_search` 被注册为非活动状态：通过 `defaultTools` 设置启用它们（`["+codemode", "+tool_search"]` 会保留其他默认工具），或者让 MCP 扩展激活它们：对具有 `codemode` 暴露的服务器启用 `codemode`，对具有 `deferred` 暴露的服务器启用 `tool_search`。MCP 扩展在 `session_start` 时连接它的服务器，所以要调用 `session.bindExtensions()`。参见 [Codemode 与 MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/14-codemode-mcp.ts)。

关于模型、工具、扩展和完全控制的专门示例，参见 [models](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/02-custom-model.ts)、[tools](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/05-tools.ts)、[extensions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/06-extensions.ts) 和 [full control](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/12-full-control.ts)。

## 示例

| 示例 | 用途 |
|---|---|
| [Minimal](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/01-minimal.ts) | 创建、提示、观察并释放一个会话 |
| [Custom model](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/02-custom-model.ts) | 选择模型和思考档位 |
| [System prompt](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/03-custom-prompt.ts) | 替换系统提示词或向其追加内容 |
| [Skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/04-skills.ts) | 发现、筛选和添加 skills |
| [Tools](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/05-tools.ts) | 选择内置工具及其工作目录 |
| [Extensions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/06-extensions.ts) | 加载基于文件的扩展和内联扩展 |
| [Context files](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/07-context-files.ts) | 添加或替换项目指令 |
| [Prompt templates](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/08-prompt-templates.ts) | 添加文件式提示词模板 |
| [Credentials](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/09-api-keys-and-oauth.ts) | 配置凭据和模型存储 |
| [Settings](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/10-settings.ts) | 提供基于文件或内存中的设置 |
| [Sessions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/11-sessions.ts) | 控制会话持久化和恢复 |
| [Full control](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/12-full-control.ts) | 替换默认的发现和状态服务 |
| [Session runtime](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/13-session-runtime.ts) | 安全地替换活动会话 |
| [Codemode and MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/sdk/14-codemode-mcp.ts) | 添加 `codemode`、`tool_search` 和 MCP 扩展 |

<a id="exports"></a>

## 资源

- [选择模型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md)涵盖模型选择和兼容端点；[Providers](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md)涵盖凭据和 provider 特定的设置。
- [配置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md)解释正常的发现与设置；[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md)列出每一项设置。
- [会话与上下文](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md)解释会话行为；[会话格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)定义持久化条目；[消息类型](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)定义共享的 transcript 取值。
- [扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)、[Skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)和[提示词模板](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md)记录通过 `ResourceLoader` 提供的资源。
- [CLI 集成](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli-integration.md)涵盖进程内 SDK 集成的 print、JSON 和 RPC 替代方案。
