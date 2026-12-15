---
title: "文档：配置你的智能体（Agent SDK）"
linkTitle: "配置你的智能体"
date: 2026-12-15
originalTitle: "Configure your agent"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/configuration"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 模型]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 会话从设置文件、环境变量和启动时传入的 `options` 对象（TypeScript 的 `Options`、Python 的 `ClaudeAgentOptions`）读取配置，每个字段都可选。`model` 可设别名或完整模型名，`fallbackModel`/`fallback_model` 可设备用模型或逗号分隔列表；Messages API 的 `temperature`、`top_p`、`max_tokens` 在 options 对象上没有对应字段。`env` 选项为会话进程设置环境变量，TypeScript 中会替换子进程环境，Python 中合并并覆盖继承值；`cwd` 决定项目设置、技能发现和会话存储所属项目。`maxTurns`/`max_turns` 与 `maxBudgetUsd`/`max_budget_usd` 限制轮数和花费，达到上限时结果消息的 subtype 分别为 `error_max_turns` 和 `error_max_budget_usd`。流式输入会话可在运行中通过 `setModel()`/`set_model()` 和 `setPermissionMode()`/`set_permission_mode()` 切换模型和权限模式；TypeScript 还提供 `applyFlagSettings()` 和 `updateSettings()`。

**保留理由**：汇总 SDK 会话 options 的组成、模型与环境变量设置、轮数与预算上限及会话中修改配置的语言差异，并给出各功能对应的选项表。

---

配置你的代理

> 配置 Agent SDK 会话：组合 options 对象，设置模型、环境和限制，并找到每项功能选项所在的页面。

Agent SDK 会话从设置文件、环境变量以及你在启动时传入的 `options` 对象读取配置。本页展示如何组合 `options` 对象，以及设置文件和环境变量控制什么。

关于每个选项的类型和默认值，参见 [`Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)（TypeScript）和 [`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)（Python）参考。

## 向会话传递选项

每次 `query()` 调用接受一个 options 对象：TypeScript 中为 `Options`，Python 中为 `ClaudeAgentOptions`。每个字段都是可选的，不传选项启动的会话以 SDK 的默认值运行。下面的示例配置一个对项目未完成 TODO 进行总结的会话。成对出现的内容按 TypeScript / Python 阅读：

* **`model`**：选择模型
* **`allowedTools` / `allowed_tools`**：预先批准一个只读工具列表
* **`maxTurns` / `max_turns`**：限制轮次数
* **`cwd`**：设置工作目录

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Summarize the open TODOs in this repo",
  options: {
    model: "claude-sonnet-5",
    allowedTools: ["Read", "Glob", "Grep"],
    maxTurns: 8,
    cwd: "/path/to/repo",
  },
})) {
  if (message.type === "result" && message.subtype === "success" && !message.is_error) {
    console.log(message.result);
  }
}
```

```python Python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query

async def main():
    options = ClaudeAgentOptions(
        model="claude-sonnet-5",
        allowed_tools=["Read", "Glob", "Grep"],
        max_turns=8,
        cwd="/path/to/repo",
    )

    async for message in query(
        prompt="Summarize the open TODOs in this repo",
        options=options,
    ):
        if isinstance(message, ResultMessage) and not message.is_error:
            print(message.result)

asyncio.run(main())
```

把 `cwd` 指向你自己的某个项目并运行该示例。结果消息到达时会打印该项目未完成 TODO 的摘要。

`allowedTools`（TypeScript）或 `allowed_tools`（Python）预先批准列出的工具，因此对它们的调用无需停下来等待批准就能运行。列表之外的工具有仍可用。当 Claude 调用未列出的工具时，权限模式决定该调用是否运行。更多信息参见[允许与拒绝规则](https://code.claude.com/docs/en/agent-sdk/permissions.md#allow-and-deny-rules)。

## 加载设置文件

设置文件提供 options 对象之外的配置。有两个选项控制它们的加载方式：

* **`settingSources` / `setting_sources`**：控制加载哪些文件系统来源：用户、项目和本地。设置文件和 CLAUDE.md 文件通过这些来源到达。
* **`settings`**：在两种语言中都加载一个设置文件路径或内联 JSON 字符串，TypeScript 还接受设置对象。你传入的权限规则和大多数其他列表会[添加](https://code.claude.com/docs/en/settings.md#lists-merge-instead-of-overriding)到用户、项目和本地设置文件中的相应项。对于大多数单值设置，Claude Code 采用你传入的值而不是那些文件中的值；只有托管策略设置的优先级更高。完整顺序参见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#settings-precedence) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#settings-precedence)。

传入 `[]` 可禁用用户、项目和本地设置。更多信息参见[在 SDK 中使用 Claude Code 功能](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md)。

## 选择模型

除非 `model` 选项、你的设置或你的环境选择了模型，否则新会话以 [Claude Code 的默认模型](https://code.claude.com/docs/en/model-config.md#default-model-setting)启动。关于这些来源的顺序，参见[设置你的模型](https://code.claude.com/docs/en/model-config.md#setting-your-model)。设置 `model` 以固定某个模型，或选择更小的模型以获得更快、更便宜的代理。该值接受模型别名或完整模型名称；别名及其解析到的版本列在[模型别名](https://code.claude.com/docs/en/model-config.md#model-aliases)下。

设置 `fallbackModel`（TypeScript）或 `fallback_model`（Python）以指定备用模型。当主模型过载或不可用时，会话切换到备用模型。主模型会在每个用户轮次开始时重试，因此一旦故障过去，会话就会回到主模型。

在两种语言中，该选项都接受单个模型或逗号分隔的备用模型列表。关于顺序和链式上限，参见[备用模型链](https://code.claude.com/docs/en/model-config.md#fallback-model-chains)。在 TypeScript 中，等于 `model` 的备用模型会在启动时抛出错误。

下面的示例展示了 TypeScript 中的备用模型列表和 Python 中的单个备用模型：

```typescript TypeScript
const options = {
  model: "claude-fable-5",
  fallbackModel: "claude-opus-5,claude-sonnet-5",
};
```

```python Python
options = ClaudeAgentOptions(
    model="claude-fable-5",
    fallback_model="claude-opus-5",
)
```

> [!NOTE]
>
> [Messages API](https://platform.claude.com/docs/en/api/messages) 请求参数 `temperature`、`top_p` 和 `max_tokens` 在两种语言的 options 对象上都没有字段。请改为设置[努力等级](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#effort-level)或[花费上限](#limit-turns-and-spend)，或在你需要直接使用这些参数时调用 Messages API。

## 设置环境变量

`env` 选项为运行你的会话的 Claude Code 进程设置环境变量。你的值会替换继承的环境还是合并到其上，因语言而异：

* **TypeScript**：`env` 替换子进程环境
* **Python**：SDK 把你的值合并到继承环境之上，你的值覆盖继承的值

在 TypeScript 中，把 `process.env` 展开到 `env` 中，以保留 `PATH`、`HOME` 和 `ANTHROPIC_API_KEY` 等继承变量。当你让 `env` 保持未设置时，在两种语言中子进程都会继承你的环境。

该示例通过设置 `ANTHROPIC_BASE_URL` 把 API 流量路由到网关。

```typescript TypeScript
const options = {
  env: { ...process.env, ANTHROPIC_BASE_URL: "https://gateway.example.com" },
};
```

```python Python
options = ClaudeAgentOptions(
    env={"ANTHROPIC_BASE_URL": "https://gateway.example.com"},
)
```

你传入的变量也可以配置 Claude Code 本身。关于 Claude Code 进程读取的变量，参见[环境变量](https://code.claude.com/docs/en/env-vars.md)。要以这种方式调整 API 超时和停滞检测，请遵循 [TypeScript 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#handle-slow-or-stalled-api-responses)或 [Python 参考](https://code.claude.com/docs/en/agent-sdk/python.md#handle-slow-or-stalled-api-responses)中的「处理缓慢或停滞的 API 响应」一节。

## 设置工作目录

设置 `cwd` 以在特定目录中运行会话。当你让 `cwd` 保持未设置时，会话在你的进程的工作目录中运行。两种 SDK 都没有 `cwd` 的 setter。要在不同目录中运行，请用该 `cwd` 启动另一个会话。

Claude Code 读取工作目录以确定：

* **项目设置和钩子**：加载哪个项目的[设置和钩子](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md)
* **技能**：在哪里[发现会话技能](https://code.claude.com/docs/en/agent-sdk/skills.md)
* **会话存储**：[存储的会话属于哪个项目](https://code.claude.com/docs/en/agent-sdk/session-storage.md)

要让工具访问工作目录之外的文件，请用 `additionalDirectories`（TypeScript）或 `add_dirs`（Python）添加路径。关于该授权的范围，参见[额外目录授予文件访问权限，而非配置](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。

## 限制轮数与花费

用 `maxTurns` / `max_turns` 和 `maxBudgetUsd` / `max_budget_usd` 限制轮数和花费。两者在未设置时都关闭。当轮次达到上限时，运行以一条结果消息结束。轮次上限对应的结果子类型为 `error_max_turns`，花费上限对应的为 `error_max_budget_usd`。单次（single-shot）输入和流式输入对上限结果的处理不同：

* **单次 `query()`**：SDK 产出上限结果后抛出错误，因此把循环包在 try 块中以在错误之后继续
* **流式输入**：会话在上限结果之后仍然存活，最大轮次数会重新开始。预算总额跨消息累积，一旦花费达到上限，同一对话中的后续消息都会以相同的预算结果结束。[`/clear`](https://code.claude.com/docs/en/agent-sdk/cost-tracking)会重新开始预算。
* **TypeScript 中的流式输入**：当最后一个响应以错误结果（如 `error_max_turns`）结束时循环会抛出异常。把循环包在 try 块中以继续执行。

两种上限对 `0` 的处理不同：

* **`maxTurns` / `max_turns`**：`0` 表示会话运行时没有轮次限制，与不设置该选项相同
* **`maxBudgetUsd` / `max_budget_usd`**：CLI 在启动时把 `0` 视为无效金额而拒绝，会话不会运行

关于两种上限的更多信息，包括子代理花费，参见[轮次与预算](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#turns-and-budget)。

## 在会话中途更改配置

当你使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)启动会话时，可以在会话运行期间切换其模型和权限模式。setter 的调用位置因语言而异：

* **TypeScript**：调用 `query()` 返回对象上的方法
* **Python**：调用 [`ClaudeSDKClient`](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)上的方法，因为 `query()` 返回的是没有控制方法的普通迭代器

两种语言有相同的 setter：

* **`setModel()` / `set_model()`**：切换模型。无参数调用会切换到 [Claude Code 的默认模型](https://code.claude.com/docs/en/model-config.md#default-model-setting)，而不是你在 options 中传入的 `model`。如果会话处于 auto 模式且你切换到一个 auto 模式不支持的模型，会话会变为 `default` 模式。要返回 auto 模式，参见 [Auto 模式（`auto`）](https://code.claude.com/docs/en/agent-sdk/permissions#auto-mode-auto)。
* **`setPermissionMode()` / `set_permission_mode()`**：切换权限模式

TypeScript 还有 `applyFlagSettings()` 和 `updateSettings()`：

* **`applyFlagSettings()`**：在运行时应用设置，例如 `await session.applyFlagSettings({ effortLevel: "high" })`。该方法接受设置文件键而不是 options 字段，因此查看 [`applyFlagSettings()` 参考](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)以了解模式以及哪些键在会话中途生效。
* **`updateSettings()`**：将一个列入允许列表的键写入设置文件。[`updateSettings()` 参考](https://code.claude.com/docs/en/agent-sdk/typescript#updatesettings)列出了每种来源接受的键和最低版本。
  * 传入 `"localSettings"` 写入项目的本地设置文件，例如 `await session.updateSettings("localSettings", { outputStyle: "Explanatory" })`。写入的键在会话的下一次请求时生效，并为之后加载 `local` 设置的会话持久保留。
  * 传入 `"userSettings"` 写入 `effortLevel`，这是该来源唯一接受的键。Claude Code 把它保存为会话当前模型的默认努力等级，正在运行的会话的努力等级不会改变。

下面的示例运行一个两轮会话，在轮次之间更改配置，并打印每一轮应答的模型。在 TypeScript 中，提示流会保持第二条消息直到 setter 运行完毕，第二轮以新模型运行。

```typescript TypeScript
import { query, type SDKUserMessage } from "@anthropic-ai/claude-agent-sdk";

function userMessage(text: string): SDKUserMessage {
  return { type: "user", message: { role: "user", content: text }, parent_tool_use_id: null };
}

// Hold the second prompt until the setters have run.
let startSecondTurn!: () => void;
const secondTurnReady = new Promise<void>((resolve) => {
  startSecondTurn = resolve;
});

async function* turnPrompts(): AsyncGenerator<SDKUserMessage, void> {
  yield userMessage("Reply with exactly: ready");
  await secondTurnReady;
  yield userMessage("Reply with exactly: done");
}

const session = query({
  prompt: turnPrompts(),
  options: {
    model: "claude-sonnet-5",
  },
});

let turnModel = "";
let completedTurns = 0;

for await (const message of session) {
  if (message.type === "assistant") {
    turnModel = message.message.model;
  } else if (message.type === "result") {
    completedTurns += 1;
    if (completedTurns === 1) {
      console.log(`First turn model: ${turnModel}`);
      await session.setModel("claude-opus-5");
      await session.setPermissionMode("acceptEdits");
      startSecondTurn();
    } else {
      console.log(`Second turn model: ${turnModel}`);
      break;
    }
  }
}
```

```python Python
import asyncio

from claude_agent_sdk import AssistantMessage, ClaudeAgentOptions, ClaudeSDKClient

async def main():
    options = ClaudeAgentOptions(model="claude-sonnet-5")

    async with ClaudeSDKClient(options=options) as client:
        await client.query("Reply with exactly: ready")
        first_model = ""
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                first_model = message.model

        await client.set_model("claude-opus-5")
        await client.set_permission_mode("acceptEdits")

        await client.query("Reply with exactly: done")
        second_model = ""
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                second_model = message.model

    print(f"First turn model: {first_model}")
    print(f"Second turn model: {second_model}")

asyncio.run(main())
```

在 Claude API 上，程序会打印 `First turn model: claude-sonnet-5`，然后在切换后打印 `Second turn model: claude-opus-5`。

> [!NOTE]
>
> 每个模型有自己的提示缓存，因此在会话中途切换后，下一次请求会按新模型的费率重新计算完整对话且不使用缓存。更多信息参见[切换模型](https://code.claude.com/docs/en/prompt-caching.md#switching-models)。

## 配置特定功能

下表把每个选项映射到它所配置的功能。对于本页未涵盖的选项，参见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#options) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#claudeagentoptions) 参考。如果你知道目标但不知道哪个选项能满足它，请从[选择合适的功能](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#choose-the-right-feature)开始。

| TypeScript | Python | 控制内容 | 详见 |
| - | - | - | - |
| `permissionMode` | `permission_mode` | 代理无需批准可以做什么 | [配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md) |
| `allowedTools` | `allowed_tools` | 哪些工具调用被预先批准 | [配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md) |
| `canUseTool` | `can_use_tool` | 你对工具调用的批准回调 | [处理工具批准请求](https://code.claude.com/docs/en/agent-sdk/user-input.md#handle-tool-approval-requests) |
| `systemPrompt` | `system_prompt` | 代理的指令 | [修改系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md) |
| `settingSources` | `setting_sources` | 加载哪些文件系统设置 | [在 SDK 中使用 Claude Code 功能](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md) |
| `mcpServers` | `mcp_servers` | 外部工具服务器 | [通过 MCP 连接外部工具](https://code.claude.com/docs/en/agent-sdk/mcp.md) |
| `agents` | `agents` | 子代理定义 | [子代理](https://code.claude.com/docs/en/agent-sdk/subagents.md) |
| `hooks` | `hooks` | 生命周期点的回调 | [钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md) |
| `skills` | `skills` | 加载哪些技能 | [用技能扩展代理](https://code.claude.com/docs/en/agent-sdk/skills.md) |
| `plugins` | `plugins` | 加载哪些插件 | [插件](https://code.claude.com/docs/en/agent-sdk/plugins.md) |
| `outputFormat` | `output_format` | 结构化输出模式 | [结构化输出](https://code.claude.com/docs/en/agent-sdk/structured-outputs.md) |
| `resume` | `resume` | 继续一个已存储的会话 | [会话](https://code.claude.com/docs/en/agent-sdk/sessions.md) |
| `forkSession` | `fork_session` | 分支一个会话 | [会话](https://code.claude.com/docs/en/agent-sdk/sessions.md) |
| `sessionStore` | `session_store` | 外部会话持久化 | [会话存储](https://code.claude.com/docs/en/agent-sdk/session-storage.md) |
| `enableFileCheckpointing` | `enable_file_checkpointing` | 可回退的文件编辑 | [文件检查点](https://code.claude.com/docs/en/agent-sdk/file-checkpointing.md) |
| `effort` | `effort` | Claude 在响应中投入多少工作 | [努力等级](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#effort-level) |
| `sandbox` | `sandbox` | 工具执行的沙箱行为 | [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#sandbox-configuration) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#sandbox-configuration) 参考，部署背景见[安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md) |

## 后续步骤

要查看配置组合成可工作的代理：

* **[快速入门](https://code.claude.com/docs/en/agent-sdk/quickstart.md)**：端到端构建并运行第一个代理
* **[示例](https://code.claude.com/docs/en/agent-sdk/examples.md)**：找到与你想构建内容匹配的完整可运行项目或带引导的 Claude Cookbook 教程
* **[多租户隔离](https://code.claude.com/docs/en/agent-sdk/hosting.md#multi-tenant-isolation)**：用 `settingSources` / `setting_sources`、`env` 和 `cwd` 隔离每个租户的设置和记忆
