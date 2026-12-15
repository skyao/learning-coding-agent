---
title: "文档：为 Claude 提供自定义工具"
linkTitle: "Agent SDK 自定义工具"
date: 2026-12-15
originalTitle: "Give Claude custom tools"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/custom-tools"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：自定义工具通过 Agent SDK 的进程内 MCP server 扩展智能体能力，让 Claude 在对话中调用开发者定义的函数，访问数据库、外部 API 或领域逻辑。工具由名称、描述、输入 schema 和 async handler 组成，TypeScript 用 Zod、Python 用类型字典或完整 JSON Schema，分别用 tool() 或 @tool 定义，并包装为 createSdkMcpServer 或 create_sdk_mcp_server，服务器运行在应用进程内。调用时通过 mcpServers 传入服务器，并在 allowedTools 中列出 mcp__{server_name}__{tool_name} 全名或 mcp__weather__* 通配符来预批准，tools、allowedTools、disallowedTools 分别控制工具在上下文中的可用性与调用权限。工具注解 readOnlyHint、destructiveHint、idempotentHint、openWorldHint 是可选元数据，readOnlyHint: true 可让 Claude 并行调用无副作用工具；TypeScript 可为工具设置 always_ask 或 always_deny 的 permission_policy，需 Agent SDK v0.3.301 或更高。handler 未捕获的异常不会停止 agent 循环，可用 isError: true 控制 Claude 看到的错误消息，content 支持 text、image、audio、resource、resource_link 块并可返回 structuredContent，但 Python 的 @tool 只转发 content 和 is_error，要返回 structuredContent 需改用独立 MCP 服务器。

**保留理由**：说明了用进程内 MCP server 定义、注册、授权和调试自定义工具的机制，包括注解、权限策略、错误处理与多种返回块类型的操作细节。

---

为 Claude 提供自定义工具

> 使用 Claude Agent SDK 的进程内 MCP 服务器（in-process MCP server）定义自定义工具，让 Claude 可以调用你的函数、访问你的 API，并执行特定领域的操作。

自定义工具通过允许你定义自己的函数来扩展 Agent SDK，Claude 可以在对话中调用这些函数。借助 SDK 的进程内 MCP 服务器（MCP server），你可以让 Claude 访问数据库、外部 API、特定领域的逻辑，或你的应用所需的任何其他能力。

## 快速参考

| 你想做的事 | 这样做 |
| :- | :- |
| 定义工具 | 使用带名称、描述、schema 和处理函数（handler）的 [`@tool`](https://code.claude.com/docs/en/agent-sdk/python#tool)（Python）或 [`tool()`](https://code.claude.com/docs/en/agent-sdk/typescript#tool)（TypeScript）。见[创建自定义工具](#create-a-custom-tool)。 |
| 让参数可选 | 在 schema 中将其声明为可选，并在处理函数中应用默认值。见[让参数可选](#make-a-parameter-optional)。 |
| 向 Claude 注册工具 | 包装在 `create_sdk_mcp_server` / `createSdkMcpServer` 中，并传给 `query()` 的 `mcpServers`。见[调用自定义工具](#call-a-custom-tool)。 |
| 预批准工具 | 添加到允许的工具中。见[配置允许的工具](#configure-allowed-tools)。 |
| 要求对工具的调用进行审批，或阻止该工具 | 在 TypeScript SDK 中，将工具的 `permission_policy` 添加到 `createSdkMcpServer()` 返回的配置对象中。见[要求特定工具需要审批](#require-approval-for-specific-tools)。 |
| 从 Claude 的上下文中移除内置工具 | 传入只列出所需内置工具的 `tools` 数组。见[配置允许的工具](#configure-allowed-tools)。 |
| 让 Claude 并行调用工具 | 对没有副作用的工具设置 `readOnlyHint: true`。见[添加工具注解](#add-tool-annotations)。 |
| 控制 Claude 读取的错误消息 | 返回 `isError: true` 来组织错误消息，而不是暴露原始异常。见[处理错误](#handle-errors)。 |
| 返回图片或文件 | 在 content 数组中使用 `image` 或 `resource` 块。见[返回图片和资源](#return-images-and-resources)。 |
| 返回机器可读的 JSON 结果 | 在结果上设置 `structuredContent`。见[返回结构化数据](#return-structured-data)。 |
| 扩展到大量工具 | 使用[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md)按需加载工具。 |

## 创建自定义工具

工具由四部分组成，作为参数传给 TypeScript 中的 [`tool()`](https://code.claude.com/docs/en/agent-sdk/typescript#tool) 辅助函数或 Python 中的 [`@tool`](https://code.claude.com/docs/en/agent-sdk/python#tool) 装饰器：

* **名称（Name）：** Claude 用来调用工具的唯一标识符。
* **描述（Description）：** 工具做什么。Claude 阅读它来决定何时调用。
* **输入 schema（Input schema）：** 工具接受的参数，按语言声明：
  * **TypeScript**：一个 [Zod schema](https://zod.dev/)。处理函数的 `args` 从它获得类型。在字段上调用 `.describe()` 为其提供 Claude 可见的描述。
  * **Python**：一个名称到类型的 dict 映射，如 `{"latitude": float}`，SDK 会为你转换成 JSON Schema。将类型包在 `Annotated` 中，如 `{"latitude": Annotated[float, "Latitude coordinate"]}`，以给字段提供 Claude 可见的描述。当需要枚举、范围、可选字段或嵌套对象时，装饰器也直接接受完整的 [JSON Schema](https://json-schema.org/understanding-json-schema/about) dict。
* **处理函数（Handler）：** 当 Claude 调用工具时运行的异步函数。它接收经过校验的参数，必须返回一个对象，包含：
  * `content`（必需）：结果块数组，每个块的 `type` 为 `"text"`、`"image"`、`"audio"`、`"resource"` 或 `"resource_link"`。非文本块见[返回图片和资源](#return-images-and-resources)。
  * `structuredContent`（可选）：一个 JSON 对象，以机器可读数据的形式保存结果，与 `content` 一起返回。见[返回结构化数据](#return-structured-data)。
  * `isError`（可选）：设为 `true` 表示工具失败，以便 Claude 对此作出反应。见[处理错误](#handle-errors)。

定义工具后，用 [`createSdkMcpServer`](https://code.claude.com/docs/en/agent-sdk/typescript#createsdkmcpserver)（TypeScript）或 [`create_sdk_mcp_server`](https://code.claude.com/docs/en/agent-sdk/python#create_sdk_mcp_server)（Python）将其包装在服务器中。该服务器在你的应用内进程内运行，而不是作为单独的进程运行。

本页中发出 HTTP 请求的 Python 示例使用 [httpx](https://www.python-httpx.org/)。用你的项目所用的包管理器添加它：

> [tab] Python (uv)
>
> ```bash
> uv add httpx
> ```

> [tab] Python (pip)
>
> ```bash
> pip install httpx
> ```

### 天气工具示例

此示例定义一个 `get_temperature` 工具并将其包装在 MCP 服务器中，但不把服务器传给 `query`。要运行该工具，见[调用自定义工具](#call-a-custom-tool)。

```python Python
from typing import Annotated, Any
import httpx
from claude_agent_sdk import tool, create_sdk_mcp_server


# Define a tool: name, description, input schema, handler
@tool(
    "get_temperature",
    "Get the current temperature at a location",
    {
        "latitude": Annotated[float, "Latitude coordinate"],
        "longitude": Annotated[float, "Longitude coordinate"],
    },
)
async def get_temperature(args: dict[str, Any]) -> dict[str, Any]:
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={
                "latitude": args["latitude"],
                "longitude": args["longitude"],
                "current": "temperature_2m",
                "temperature_unit": "fahrenheit",
            },
        )
        data = response.json()

    # Return a content array - Claude sees this as the tool result
    return {
        "content": [
            {
                "type": "text",
                "text": f"Temperature: {data['current']['temperature_2m']}°F",
            }
        ]
    }


# Wrap the tool in an in-process MCP server
weather_server = create_sdk_mcp_server(
    name="weather",
    version="1.0.0",
    tools=[get_temperature],
)
```

```typescript TypeScript
import { tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

// Define a tool: name, description, input schema, handler
const getTemperature = tool(
  "get_temperature",
  "Get the current temperature at a location",
  {
    latitude: z.number().describe("Latitude coordinate"), // .describe() adds a field description Claude sees
    longitude: z.number().describe("Longitude coordinate")
  },
  async (args) => {
    // args is typed from the schema: { latitude: number; longitude: number }
    const response = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${args.latitude}&longitude=${args.longitude}&current=temperature_2m&temperature_unit=fahrenheit`
    );
    const data: any = await response.json();

    // Return a content array - Claude sees this as the tool result
    return {
      content: [{ type: "text", text: `Temperature: ${data.current.temperature_2m}°F` }]
    };
  }
);

// Wrap the tool in an in-process MCP server
const weatherServer = createSdkMcpServer({
  name: "weather",
  version: "1.0.0",
  tools: [getTemperature]
});
```

完整的参数细节（包括 JSON Schema 输入格式和返回值结构）见 [`tool()`](https://code.claude.com/docs/en/agent-sdk/typescript#tool) TypeScript 参考或 [`@tool`](https://code.claude.com/docs/en/agent-sdk/python#tool) Python 参考。

### 让参数可选

要让参数可选，在 schema 中将其声明为可选，并在处理函数中应用默认值：

* **TypeScript**：在 Zod 字段上添加 `.optional()`。
* **Python**：dict schema 要求每个键都存在。使用 JSON Schema 形式，将参数从 `required` 中省略，并用 `args.get()` 读取它。带可选键的类型化 schema 见 [TypedDict 类](https://code.claude.com/docs/en/agent-sdk/python.md#input-schema-options)。

[`get_precipitation_chance` 工具](#add-more-tools)展示了这两种模式。

### 调用自定义工具

要调用自定义工具，请按以下步骤操作：

1. 使用 `mcpServers` 选项，把创建的 MCP 服务器传给 `query`。
2. 在 `allowedTools` 中列出工具的[完全限定名](https://code.claude.com/docs/en/agent-sdk/mcp.md#tool-naming-convention)，以[预批准](https://code.claude.com/docs/en/agent-sdk/permissions.md#allow-and-deny-rules)对它的调用。该名称遵循 `mcp__{server_name}__{tool_name}` 的约定，其中 `{server_name}` 是你在 `mcpServers` 中为服务器指定的键。如果键中包含 `.` 或空格等字符，在写 `{server_name}` 时将它们替换为 `_`。

这些代码片段复用[天气工具示例](#weather-tool-example)中的 `weatherServer`，向 Claude 询问某个地点的天气。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={"weather": weather_server},
        allowed_tools=["mcp__weather__get_temperature"],
    )

    async for message in query(
        prompt="What's the temperature in San Francisco?",
        options=options,
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "What's the temperature in San Francisco?",
  options: {
    mcpServers: { weather: weatherServer },
    allowedTools: ["mcp__weather__get_temperature"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

将此代码片段与[天气工具示例](#weather-tool-example)中的工具和服务器定义合并到一个文件（`weather.py` 或 `weather.ts`）中，然后在终端运行：

> [tab] TypeScript
>
> ```bash
> npx tsx weather.ts
> ```

> [tab] Python (uv)
>
> ```bash
> uv run weather.py
> ```

> [tab] Python (pip)
>
> 激活你安装 SDK 所用的虚拟环境，然后运行：
>
> ```bash
> python weather.py
> ```

Claude 调用 `get_temperature`，脚本打印一行包含旧金山当前温度的回答。

### 添加更多工具

一个服务器可容纳的工具数量等于你在其 `tools` 数组中列出的数量。服务器上有多个工具时，你可以在 `allowedTools` 中逐个列出，或使用通配符 `mcp__weather__*` 覆盖该服务器暴露的所有工具。

下面的示例定义第二个工具 `get_precipitation_chance`，并替换[天气工具示例](#weather-tool-example)中的 `weatherServer` 定义，在数组中列出两个工具。

```python Python
# Define a second tool for the same server
@tool(
    "get_precipitation_chance",
    "Get the hourly precipitation probability for a location",
    {
        "type": "object",
        "properties": {
            "latitude": {"type": "number"},
            "longitude": {"type": "number"},
            "hours": {
                "type": "integer",
                "minimum": 1,
                "maximum": 24,
                "description": "How many hours of forecast to return",
            },
        },
        # 'hours' is left out of required, so Claude can omit it
        "required": ["latitude", "longitude"],
    },
)
async def get_precipitation_chance(args: dict[str, Any]) -> dict[str, Any]:
    # 'hours' isn't in required - read it with .get() to fall back to a default
    hours = args.get("hours", 12)
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={
                "latitude": args["latitude"],
                "longitude": args["longitude"],
                "hourly": "precipitation_probability",
                "forecast_days": 1,
            },
        )
        data = response.json()
    chances = data["hourly"]["precipitation_probability"][:hours]

    return {
        "content": [
            {
                "type": "text",
                "text": f"Next {hours} hours: {'%, '.join(map(str, chances))}%",
            }
        ]
    }


# Rebuild the server with both tools in the array
weather_server = create_sdk_mcp_server(
    name="weather",
    version="1.0.0",
    tools=[get_temperature, get_precipitation_chance],
)
```

```typescript TypeScript
// Define a second tool for the same server
const getPrecipitationChance = tool(
  "get_precipitation_chance",
  "Get the hourly precipitation probability for a location",
  {
    latitude: z.number(),
    longitude: z.number(),
    hours: z
      .number()
      .int()
      .min(1)
      .max(24)
      .optional() // .optional() lets Claude omit the parameter
      .describe("How many hours of forecast to return")
  },
  async (args) => {
    const hours = args.hours ?? 12; // Apply the default in the handler
    const response = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${args.latitude}&longitude=${args.longitude}&hourly=precipitation_probability&forecast_days=1`
    );
    const data: any = await response.json();
    const chances = data.hourly.precipitation_probability.slice(0, hours);

    return {
      content: [{ type: "text", text: `Next ${hours} hours: ${chances.join("%, ")}%` }]
    };
  }
);

// Rebuild the server with both tools in the array
const weatherServer = createSdkMcpServer({
  name: "weather",
  version: "1.0.0",
  tools: [getTemperature, getPrecipitationChance]
});
```

[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md)默认开启，并会延迟加载 SDK MCP 工具：Claude 在紧凑列表中看到每个工具的名称，并在需要时加载其完整 schema。关闭工具搜索后，此数组中的每个工具在每一轮都会占用上下文窗口空间。在 TypeScript 中，在 [`tool()`](https://code.claude.com/docs/en/agent-sdk/typescript#tool) 的 `extras` 参数或 [`createSdkMcpServer()`](https://code.claude.com/docs/en/agent-sdk/typescript#createsdkmcpserver) 的选项中传入 `alwaysLoad: true`，可将工具的完整 schema 保留在初始提示词中。

### 添加工具注解

[工具注解](https://modelcontextprotocol.io/docs/concepts/tools#tool-annotations)是可选元数据，描述工具的行为方式。在 TypeScript 中作为第五个参数传给 `tool()` 辅助函数，或在 Python 中通过 `@tool` 装饰器的 `annotations` 关键字参数传入。所有提示字段都是布尔值。

| 字段 | 默认值 | 含义 |
| :- | :- | :- |
| `readOnlyHint` | `false` | 工具不修改其环境。控制该工具是否可以与其他只读工具并行调用。 |
| `destructiveHint` | `true` | 工具可能执行破坏性更新。对于任何你[标记 `always_ask`](#require-approval-for-specific-tools) 的工具，请将其显式设为 `true`。 |
| `idempotentHint` | `false` | 使用相同参数重复调用不会产生额外效果。 |
| `openWorldHint` | `true` | 工具会访问你进程之外的系统。 |

注解是元数据，不是强制执行。标记为 `readOnlyHint: true` 的工具如果处理函数会写磁盘，仍然可以写磁盘。请让注解与处理函数保持一致。

此示例为[天气工具示例](#weather-tool-example)中的 `get_temperature` 工具添加 `readOnlyHint`。

```python Python
from claude_agent_sdk import tool, ToolAnnotations


@tool(
    "get_temperature",
    "Get the current temperature at a location",
    {"latitude": float, "longitude": float},
    annotations=ToolAnnotations(
        readOnlyHint=True
    ),  # Lets Claude batch this with other read-only calls
)
async def get_temperature(args):
    return {"content": [{"type": "text", "text": "..."}]}
```

```typescript TypeScript
import { tool } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

tool(
  "get_temperature",
  "Get the current temperature at a location",
  { latitude: z.number(), longitude: z.number() },
  async (args) => ({ content: [{ type: "text", text: `...` }] }),
  { annotations: { readOnlyHint: true } } // Lets Claude batch this with other read-only calls
);
```

`ToolAnnotations` 见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#toolannotations) 或 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#toolannotations) 参考文档。

## 控制工具访问

[天气工具示例](#weather-tool-example)注册了一个服务器并在 `allowedTools` 中列出了工具。本节介绍在有多个工具或想限制内置工具时如何限定访问范围。工具名称的构造方式见[调用自定义工具](#call-a-custom-tool)。

### 配置允许的工具

你通过 `tools`、`allowedTools` 和 `disallowedTools` 选项控制两个层面：

* **可用性（Availability）**：工具是否出现在 Claude 的上下文中。要更改它，使用 `tools` 选项，或在 `disallowedTools` 中列出不带参数的内置工具名称（如 `"Bash"`）。
* **权限（Permission）**：Claude 发起调用时 Claude Code 是否批准。要更改它，使用 `allowedTools` 或带作用域的 `disallowedTools` 规则（如 `"Bash(rm *)"`）。

| 选项 | 层面 | 效果 |
| :- | :- | :- |
| `tools: ["Read", "Grep"]` | 可用性 | 只有列出的内置工具出现在 Claude 的上下文中。未列出的内置工具被移除。MCP 工具不受影响。 |
| `tools: []` | 可用性 | 所有内置工具被移除。Claude 只能使用你的 MCP 工具。 |
| 允许的工具 | 权限 | 列出的工具被预批准，[没有任何允许规则会批准的调用](https://code.claude.com/docs/en/agent-sdk/permissions.md#calls-an-allow-rule-never-approves)除外。对未列入列表的工具的调用会走[权限流程](https://code.claude.com/docs/en/agent-sdk/permissions.md)。 |
| 不允许的工具 | 两者 | 像 `"Bash"` 这样不带参数的内置工具名称会把该工具从 Claude 的上下文中移除。像 `"Bash(rm *)"` 这样带作用域的规则会把工具保留在上下文中，并[按字面写法](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)拒绝匹配的调用。 |

要从 Claude 的上下文中移除内置工具，将其从 `tools` 中省略，或在 `disallowedTools`（TypeScript）或 `disallowed_tools`（Python）中列出其裸名称。完整求值顺序见[配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。

### 要求特定工具需要审批

将工具的 `permission_policy` 设为 `always_ask` 后，`allowedTools` 就不再批准对该工具的调用，因此即使该工具已列入列表，这些调用也能到达你的 [`canUseTool`](https://code.claude.com/docs/en/agent-sdk/user-input) 回调。改为设为 `always_deny` 则[阻止该工具](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-policy-values)。该字段仅限 TypeScript，需要 Agent SDK v0.3.301 或更高版本。

将策略条目放在 `createSdkMcpServer()` 返回的配置对象上的 `tools` 数组中，而不是传入该函数的 `tools` 选项中。此示例展开[天气工具示例](#weather-tool-example)中的 `weatherServer`，并添加一个 `tools` 数组，为 `get_temperature` 设置 `always_ask` 策略：

```typescript TypeScript
options: {
  mcpServers: {
    weather: {
      ...weatherServer,
      tools: [{ name: "get_temperature", permission_policy: "always_ask" as const }]
    }
  },
  allowedTools: ["mcp__weather__get_temperature"],
  permissionMode: "default",
  canUseTool: async (toolName, input) => {
    console.log(`Approval requested for ${toolName}`);
    return { behavior: "allow", updatedInput: input };
  }
}
```

要尝试该策略，将[调用自定义工具](#call-a-custom-tool)脚本中的 `options` 替换为此示例的 `options`，然后在终端运行该脚本。脚本打印 `Approval requested for mcp__weather__get_temperature`，随后是 Claude 关于温度的回答。完整脚本见 [TypeScript 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#mcpsdkserverconfigwithinstance)。

如果使用 `auto` 或 `plan` [权限模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes)，请在工具的[注解](#add-tool-annotations)中设置 `destructiveHint: true`，以阻止 [auto 模式分类器](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)代替你的回调批准调用。否则，分类器可能在 [TypeScript 参考中列出的条件](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)下批准某些 `always_ask` 调用。请显式设置该提示，因为未设置的 `destructiveHint` 对 `always_ask` 调用视为 `false`，而不是默认为 `true`。

## 处理错误

处理函数出错不会停止 agent 循环。SDK 的进程内 MCP 服务器会捕获未捕获的异常并将其作为错误结果返回，因此你如何报告错误决定了 Claude 读到什么，而不是决定查询是否失败：

| 情况 | 结果 |
| :- | :- |
| 处理函数抛出未捕获的异常 | MCP 服务器将其转换为携带原始异常消息的错误结果。Claude 看到该消息，agent 循环继续。 |
| 处理函数捕获错误并返回 `isError: true`（TS）/ `"is_error": True`（Python） | Claude 看到你组织的消息。你可以添加原始异常缺少的上下文，例如哪个请求失败或应尝试什么替代方案。 |

两种情况下 Claude 都能重试、尝试其他工具或解释失败。当原始异常消息不足以让 Claude 采取行动时，请自行捕获错误。

下面的示例在处理函数内捕获两类失败并组织 Claude 读取的错误消息。非 200 的 HTTP 状态从响应中捕获并作为错误结果返回。网络错误或无效 JSON 由外层的 `try/except`（Python）或 `try/catch`（TypeScript）捕获，同样作为错误结果返回。两种情况下 Claude 都会收到描述失败的消息，而不是赤裸的异常字符串。

```python Python
import json
import httpx
from typing import Any
from claude_agent_sdk import tool


@tool(
    "fetch_data",
    "Fetch data from an API",
    {"endpoint": str},  # Simple schema
)
async def fetch_data(args: dict[str, Any]) -> dict[str, Any]:
    try:
        async with httpx.AsyncClient() as client:
            response = await client.get(args["endpoint"])
            if response.status_code != 200:
                # Return the failure as a tool result so Claude can react to it.
                # is_error marks this as a failed call rather than odd-looking data.
                return {
                    "content": [
                        {
                            "type": "text",
                            "text": f"API error: {response.status_code} {response.reason_phrase}",
                        }
                    ],
                    "is_error": True,
                }

            data = response.json()
            return {"content": [{"type": "text", "text": json.dumps(data, indent=2)}]}
    except Exception as e:
        # Composes the message Claude reads. An uncaught exception would
        # reach Claude as the raw str(e) with no context.
        return {
            "content": [{"type": "text", "text": f"Failed to fetch data: {str(e)}"}],
            "is_error": True,
        }
```

```typescript TypeScript
import { tool } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

tool(
  "fetch_data",
  "Fetch data from an API",
  {
    endpoint: z.string().url().describe("API endpoint URL")
  },
  async (args) => {
    try {
      const response = await fetch(args.endpoint);

      if (!response.ok) {
        // Return the failure as a tool result so Claude can react to it.
        // isError marks this as a failed call rather than odd-looking data.
        return {
          content: [
            {
              type: "text",
              text: `API error: ${response.status} ${response.statusText}`
            }
          ],
          isError: true
        };
      }

      const data = await response.json();
      return {
        content: [
          {
            type: "text",
            text: JSON.stringify(data, null, 2)
          }
        ]
      };
    } catch (error) {
      // Composes the message Claude reads. An uncaught throw would
      // reach Claude as the raw error message with no context.
      return {
        content: [
          {
            type: "text",
            text: `Failed to fetch data: ${error instanceof Error ? error.message : String(error)}`
          }
        ],
        isError: true
      };
    }
  }
);
```

## 返回图片和资源

工具结果中的 `content` 数组接受 `text`、`image`、`audio`、`resource` 和 `resource_link` 块。你可以在同一响应中混合使用它们。在 TypeScript 中，SDK 将音频块保存到磁盘，Claude 收到包含保存文件路径的文本块；在 Python 中，SDK 从工具结果中丢弃音频块并记录警告。

Claude 将每个资源链接块接收为包含链接名称、URI 和描述的文本块。在 TypeScript 中，你的应用还会在用户消息的 `tool_use_result` 上以 [`resourceLinks`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkmcpresourcelink) 接收链接本身；在 Python 中，SDK 在 CLI 看到结果之前将它们展平为文本，因此对于进程内工具，Python 的 [`resourceLinks` 键](https://code.claude.com/docs/en/agent-sdk/python#usermessage)永远不会产生。

### 图片

图片块以内联方式携带图片字节，使用 base64 编码。没有 URL 字段。要返回位于某个 URL 的图片，在处理函数中获取它，读取响应字节，并在返回前进行 base64 编码。PNG、JPEG、GIF 或 WebP 图片作为视觉输入到达 Claude；任何其他类型的图片会保存到磁盘，Claude 改为以文本接收其文件路径。

| 字段 | 类型 | 说明 |
| :- | :- | :- |
| `type` | `"image"` | |
| `data` | `string` | Base64 编码的字节。仅原始 base64，不带 `data:image/...;base64,` 前缀 |
| `mimeType` | `string` | 必需。例如 `image/png`、`image/jpeg`、`image/webp`、`image/gif` |

```python Python
import base64
import httpx
from claude_agent_sdk import tool


# Define a tool that fetches an image from a URL and returns it to Claude
@tool("fetch_image", "Fetch an image from a URL and return it to Claude", {"url": str})
async def fetch_image(args):
    async with httpx.AsyncClient() as client:  # Fetch the image bytes
        response = await client.get(args["url"])

    return {
        "content": [
            {
                "type": "image",
                "data": base64.b64encode(response.content).decode(
                    "ascii"
                ),  # Base64-encode the raw bytes
                "mimeType": response.headers.get(
                    "content-type", "image/png"
                ),  # Read MIME type from the response
            }
        ]
    }
```

```typescript TypeScript
import { tool } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

tool(
  "fetch_image",
  "Fetch an image from a URL and return it to Claude",
  {
    url: z.string().url()
  },
  async (args) => {
    const response = await fetch(args.url); // Fetch the image bytes
    const buffer = Buffer.from(await response.arrayBuffer()); // Read into a Buffer for base64 encoding
    const mimeType = response.headers.get("content-type") ?? "image/png";

    return {
      content: [
        {
          type: "image",
          data: buffer.toString("base64"), // Base64-encode the raw bytes
          mimeType
        }
      ]
    };
  }
);
```

### 资源

资源块嵌入一段由 URI 标识的内容。实际内容位于块的 `text` 或 `blob` 字段中。当你的工具产生生成的文件或来自外部系统的记录时使用它。

| 字段 | 类型 | 说明 |
| :- | :- | :- |
| `type` | `"resource"` | |
| `resource.uri` | `string` | 内容的标识符。任意 URI scheme |
| `resource.text` | `string` | 内容（如果是文本）。提供此字段或 `blob`，不要同时提供两者 |
| `resource.blob` | `string` | 经 base64 编码的内容（如果是二进制）。仅 TypeScript：Python SDK 从工具结果中丢弃二进制资源并记录警告 |
| `resource.mimeType` | `string` | 可选 |

此示例展示从工具处理函数内部返回的资源块。SDK 不会从示例中的 URI `file:///tmp/report.md` 读取内容。

```typescript TypeScript
return {
  content: [
    {
      type: "resource",
      resource: {
        uri: "file:///tmp/report.md", // Label for Claude to reference, not a path the SDK reads
        mimeType: "text/markdown",
        text: "# Report\n..." // The actual content, inline
      }
    }
  ]
};
```

```python Python
return {
    "content": [
        {
            "type": "resource",
            "resource": {
                "uri": "file:///tmp/report.md",  # Not a path the SDK reads
                "mimeType": "text/markdown",
                "text": "# Report\n...",  # The actual content, inline
            },
        }
    ]
}
```

这些块结构来自 MCP 的 `CallToolResult` 类型。完整定义见 [MCP 规范](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#tool-result)。

## 返回结构化数据

`structuredContent` 是结果上的可选 JSON 对象，与 `content` 数组分开。用它返回原始值，让 Claude 能将其作为精确字段读取，而不是从文本字符串或图片中解析。Python 处理函数见 [Python 中的结构化内容](#structured-content-in-python)。

当 TypeScript `tool()` 处理函数设置 `structuredContent` 时，Claude 收到该 JSON 以及 `content` 中的图片和资源块，而 `content` 中的文本块不会到达 Claude。下面的示例将图表渲染为图片块，并从同一处理函数在 `structuredContent` 中返回其背后的数据点。代码片段中，`chartPngBuffer` 是一个保存渲染后 PNG 字节的 `Buffer`。

```typescript TypeScript
return {
  content: [
    {
      type: "image",
      data: chartPngBuffer.toString("base64"),
      mimeType: "image/png"
    }
  ],
  structuredContent: {
    series: "temperature_2m",
    unit: "fahrenheit",
    points: [62.1, 63.4, 65.0, 64.2]
  }
};
```

> [!NOTE]
>
> Python 的 `@tool` 装饰器只转发处理函数返回字典中的 `content` 和 `is_error`。要从 Python 返回 `structuredContent`，请运行[独立 MCP 服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md)，而不是进程内 SDK 服务器。

## 示例：单位转换器

此工具在长度、温度和重量单位之间转换数值。用户可以说「把 100 公里转换为英里」或「72°F 是多少摄氏度」，Claude 会从请求中选出正确的单位类型和单位。

它演示了两种模式：

* **枚举 schema（Enum schemas）：** `unit_type` 被限制为一组固定的值。在 TypeScript 中，使用 `z.enum()`。在 Python 中，dict schema 不支持枚举，因此需要完整的 JSON Schema dict。
* **不支持输入的处理（Unsupported input handling）：** 当找不到转换对时，处理函数返回 `isError: true`，让 Claude 可以告诉用户出了什么问题，而不是把失败当作正常结果。

```python Python
from typing import Any
from claude_agent_sdk import tool, create_sdk_mcp_server


# z.enum() in TypeScript becomes an "enum" constraint in JSON Schema.
# The dict schema has no equivalent, so full JSON Schema is required.
@tool(
    "convert_units",
    "Convert a value from one unit to another",
    {
        "type": "object",
        "properties": {
            "unit_type": {
                "type": "string",
                "enum": ["length", "temperature", "weight"],
                "description": "Category of unit",
            },
            "from_unit": {
                "type": "string",
                "description": "Unit to convert from, e.g. kilometers, fahrenheit, pounds",
            },
            "to_unit": {"type": "string", "description": "Unit to convert to"},
            "value": {"type": "number", "description": "Value to convert"},
        },
        "required": ["unit_type", "from_unit", "to_unit", "value"],
    },
)
async def convert_units(args: dict[str, Any]) -> dict[str, Any]:
    conversions = {
        "length": {
            "kilometers_to_miles": lambda v: v * 0.621371,
            "miles_to_kilometers": lambda v: v * 1.60934,
            "meters_to_feet": lambda v: v * 3.28084,
            "feet_to_meters": lambda v: v * 0.3048,
        },
        "temperature": {
            "celsius_to_fahrenheit": lambda v: (v * 9) / 5 + 32,
            "fahrenheit_to_celsius": lambda v: (v - 32) * 5 / 9,
            "celsius_to_kelvin": lambda v: v + 273.15,
            "kelvin_to_celsius": lambda v: v - 273.15,
        },
        "weight": {
            "kilograms_to_pounds": lambda v: v * 2.20462,
            "pounds_to_kilograms": lambda v: v * 0.453592,
            "grams_to_ounces": lambda v: v * 0.035274,
            "ounces_to_grams": lambda v: v * 28.3495,
        },
    }

    key = f"{args['from_unit']}_to_{args['to_unit']}"
    fn = conversions.get(args["unit_type"], {}).get(key)

    if not fn:
        return {
            "content": [
                {
                    "type": "text",
                    "text": f"Unsupported conversion: {args['from_unit']} to {args['to_unit']}",
                }
            ],
            "is_error": True,
        }

    result = fn(args["value"])
    return {
        "content": [
            {
                "type": "text",
                "text": f"{args['value']} {args['from_unit']} = {result:.4f} {args['to_unit']}",
            }
        ]
    }


converter_server = create_sdk_mcp_server(
    name="converter",
    version="1.0.0",
    tools=[convert_units],
)
```

```typescript TypeScript
import { tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const convert = tool(
  "convert_units",
  "Convert a value from one unit to another",
  {
    unit_type: z.enum(["length", "temperature", "weight"]).describe("Category of unit"),
    from_unit: z
      .string()
      .describe("Unit to convert from, e.g. kilometers, fahrenheit, pounds"),
    to_unit: z.string().describe("Unit to convert to"),
    value: z.number().describe("Value to convert")
  },
  async (args) => {
    type Conversions = Record<string, Record<string, (v: number) => number>>;

    const conversions: Conversions = {
      length: {
        kilometers_to_miles: (v) => v * 0.621371,
        miles_to_kilometers: (v) => v * 1.60934,
        meters_to_feet: (v) => v * 3.28084,
        feet_to_meters: (v) => v * 0.3048
      },
      temperature: {
        celsius_to_fahrenheit: (v) => (v * 9) / 5 + 32,
        fahrenheit_to_celsius: (v) => ((v - 32) * 5) / 9,
        celsius_to_kelvin: (v) => v + 273.15,
        kelvin_to_celsius: (v) => v - 273.15
      },
      weight: {
        kilograms_to_pounds: (v) => v * 2.20462,
        pounds_to_kilograms: (v) => v * 0.453592,
        grams_to_ounces: (v) => v * 0.035274,
        ounces_to_grams: (v) => v * 28.3495
      }
    };

    const key = `${args.from_unit}_to_${args.to_unit}`;
    const fn = conversions[args.unit_type]?.[key];

    if (!fn) {
      return {
        content: [
          {
            type: "text",
            text: `Unsupported conversion: ${args.from_unit} to ${args.to_unit}`
          }
        ],
        isError: true
      };
    }

    const result = fn(args.value);
    return {
      content: [
        {
          type: "text",
          text: `${args.value} ${args.from_unit} = ${result.toFixed(4)} ${args.to_unit}`
        }
      ]
    };
  }
);

const converterServer = createSdkMcpServer({
  name: "converter",
  version: "1.0.0",
  tools: [convert]
});
```

服务器定义好后，像天气示例那样将其传给 `query`。此示例在循环中发送三条不同的提示词，展示同一个工具处理不同的单位类型。对每个响应，它检查 `AssistantMessage` 对象（其中包含 Claude 在该轮中发起的工具调用），并在打印最终的 `ResultMessage` 文本之前打印每个 `ToolUseBlock`。这样你可以看出 Claude 何时在使用工具，何时在凭自身知识回答。

因为[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md)默认开启，输出中也可能包含一个 `ToolSearch` 调用，因为 Claude 会加载延迟加载的工具 schema。

```python Python
import asyncio
from claude_agent_sdk import (
    query,
    ClaudeAgentOptions,
    ResultMessage,
    AssistantMessage,
    ToolUseBlock,
)


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={"converter": converter_server},
        allowed_tools=["mcp__converter__convert_units"],
    )

    prompts = [
        "Convert 100 kilometers to miles.",
        "What is 72°F in Celsius?",
        "How many pounds is 5 kilograms?",
    ]

    for prompt in prompts:
        try:
            async for message in query(prompt=prompt, options=options):
                if isinstance(message, AssistantMessage):
                    for block in message.content:
                        if isinstance(block, ToolUseBlock):
                            print(f"[tool call] {block.name}({block.input})")
                elif isinstance(message, ResultMessage) and message.subtype == "success":
                    print(f"Q: {prompt}\nA: {message.result}\n")
        except Exception as error:
            # A single-shot query() raises after yielding an error result. Only success
            # results are printed above, so handle the failure here and continue with
            # the next prompt.
            print(f"Call failed: {error}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const prompts = [
  "Convert 100 kilometers to miles.",
  "What is 72°F in Celsius?",
  "How many pounds is 5 kilograms?"
];

for (const prompt of prompts) {
  try {
    for await (const message of query({
      prompt,
      options: {
        mcpServers: { converter: converterServer },
        allowedTools: ["mcp__converter__convert_units"]
      }
    })) {
      if (message.type === "assistant") {
        for (const block of message.message.content) {
          if (block.type === "tool_use") {
            console.log(`[tool call] ${block.name}`, block.input);
          }
        }
      } else if (message.type === "result" && message.subtype === "success") {
        console.log(`Q: ${prompt}\nA: ${message.result}\n`);
      }
    }
  } catch (error) {
    // A single-shot query() throws after yielding an error result. Only success
    // results are logged above, so handle the failure here and continue with
    // the next prompt.
    console.error(`Call failed: ${error}`);
  }
}
```

## 后续步骤

你可以在同一个服务器中混合使用本页的模式：单个服务器可以同时容纳数据库工具、API 网关工具和图片渲染器。

从这里可以继续：

* 如果你的服务器增长到几十个工具，见[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md)，将它们的加载延迟到 Claude 需要时。
* 如果要连接外部 MCP 服务器（filesystem、GitHub、Slack）而不是自己构建，见[连接 MCP 服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md)。
* 如果要控制哪些工具自动运行、哪些需要审批，见[配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。
