---
title: "文档：用工具搜索扩展到大量工具"
linkTitle: "工具搜索"
date: 2026-12-15
originalTitle: "Scale to many tools with tool search"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/tool-search"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：工具搜索让智能体按需发现和加载工具定义，而不是事先把所有定义放入上下文窗口，可处理数百到数千个工具。文档指出 50 个工具可能占用 10-20K tokens，一次加载超过 30-50 个工具会降低工具选择准确率；默认每次搜索加载最多 5 个最相关工具，目录上限为 10,000 个工具。工具搜索默认开启，可用 `ENABLE_TOOL_SEARCH` 环境变量控制：`true`、`auto`、`auto:N` 或 `false`；`auto` 在可延迟定义达到模型上下文窗口的 10% 时启用，`auto:5` 则在 5% 时启用。在 Microsoft Foundry 的 Azure 托管部署以及部分旧模型上不受支持或回退为预加载；Claude Code v2.1.221 之前，Google Cloud Agent Platform 上的所有模型默认禁用工具搜索，v2.1.304 之前经 `ANTHROPIC_BASE_URL` 网关时默认禁用。搜索匹配工具名和描述，可通过系统提示的 `claude_code` 预设配合 `append` 添加可用工具类别说明来优化发现。

**保留理由**：给出工具搜索的上下文与准确率数据、ENABLE_TOOL_SEARCH 各取值与平台/版本回退条件，以及工具命名与系统提示优化建议。

---

用工具搜索扩展到大量工具

> 通过按需发现和加载所需内容，将你的智能体扩展到数千个工具。

工具搜索使你的智能体能够按需动态发现和加载工具，从而使用数百或数千个工具。智能体不会预先将所有工具定义加载到上下文窗口，而是搜索你的工具目录，只加载它需要的工具。

随着工具库规模增长，这种方法解决了两个挑战：

* **上下文效率**：工具定义可能占用上下文窗口的很大一部分（50 个工具可占用 10-20K tokens），留给实际工作的空间更少。
* **工具选择准确率**：同时加载超过 30-50 个工具时，工具选择准确率会下降。

## 工具搜索如何工作

工具搜索默认开启，例外情况见[配置工具搜索](#configure-tool-search)。

当它处于活动状态时，工具定义不会放入上下文窗口。智能体会收到可用工具的摘要，并在任务需要尚未加载的能力时搜索相关工具。默认情况下最多将五个最相关的工具加载到上下文中，它们会在后续轮次中保持可用，直到 SDK 压缩智能体发现它们的那些消息。压缩之后，智能体下次需要这些工具时会再次搜索它们。

每次 Claude 搜索工具时，工具搜索都会增加一个额外的往返，但对于大型工具集，更小的每轮上下文会抵消这一开销。如果工具少于约 10 个且其定义能舒适地放入上下文窗口，预先加载所有内容通常更快。

API 底层机制的细节，请参阅 [API 中的工具搜索](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)。

> [!NOTE]
>
> 工具搜索在 [Azure 上托管的 Microsoft Foundry 部署](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)上不受支持，这些部署会在服务器端拒绝它：SDK 检测到拒绝后，会改为预先加载该部署的工具定义。[`ENABLE_TOOL_SEARCH`](#configure-tool-search) 无法覆盖此行为，因为拒绝来自部署本身。

## 配置工具搜索

工具搜索默认开启。对于 SDK 不支持模型列表中的模型，SDK 会改为预先加载工具定义，且没有任何 `ENABLE_TOOL_SEARCH` 值可以覆盖。在 Google Cloud's Agent Platform 上，SDK 根据模型世代决定：

* **Claude Opus 4.5、Sonnet 4.5、Haiku 4.5 及更高版本**：工具搜索默认开启。
* **更早的 Agent Platform 模型**：SDK 预先加载工具定义，因为它们的服务栈会拒绝所需的 beta 头。`ENABLE_TOOL_SEARCH` 无法覆盖。

在 Claude Code v2.1.221 之前，除非你设置 `ENABLE_TOOL_SEARCH`，否则 SDK 会对 Google Cloud's Agent Platform 上的所有模型禁用工具搜索。

> [!NOTE]
>
> 在 `ANTHROPIC_BASE_URL` 网关后面，工具搜索默认开启，无需设置任何内容。如果网关拒绝它，请参阅[通过 LLM 网关进行工具搜索](https://code.claude.com/docs/en/mcp.md#tool-search-through-a-gateway)。在 Claude Code v2.1.304 之前，除非 `ENABLE_TOOL_SEARCH` 为 `true`、`auto` 或 `auto:N`，否则 SDK 会在该网关后面禁用工具搜索。

你可以用 `ENABLE_TOOL_SEARCH` 环境变量控制是否以及何时延迟工具定义，它接受以下值：

| 值 | 行为 |
| :- | :- |
| （未设置） | 工具搜索开启，工具定义被延迟并按需发现。在早于 Opus 4 和 Sonnet 4 的模型、[更早的 Agent Platform 模型](#configure-tool-search)以及 Azure 上托管的 Microsoft Foundry 部署上回退为预先加载。 |
| `true` | 工具搜索开启，回退情况与（未设置）相同。 |
| `auto` | 工具搜索关闭，工具定义预先加载，直到它可以延迟的定义达到模型上下文窗口的 10%。随后工具搜索激活，并且可以[在同一对话中保持开启](https://code.claude.com/docs/en/mcp.md#tools-that-stay-deferred-below-the-threshold)，即使这些定义之后降到 10% 以下。 |
| `auto:N` | 与 `auto` 相同，但使用自定义百分比。`auto:5` 在这些定义达到上下文窗口的 5% 时激活。值越低激活越早。 |
| `false` | 工具搜索关闭。每一轮都会将所有工具定义加载到上下文中。 |

设置 [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/env-vars) 会使工具搜索保持关闭。你无法通过自行设置 `ENABLE_TOOL_SEARCH` 来覆盖它。在 Claude Code v2.1.227 或更高版本上，你的组织可以通过[管理设置](https://code.claude.com/docs/en/managed-settings.md)在此变量启用时让工具搜索保持开启。在[获得 HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect)的会话中，工具搜索关闭，`ENABLE_TOOL_SEARCH` 和管理设置都无法将其重新开启。[禁用预发布能力](https://code.claude.com/docs/en/llm-gateway-protocol.md#disable-pre-release-capabilities)说明了覆盖适用的范围以及该变量会剥离什么。

工具搜索适用于所有已注册工具，无论它们来自远程 MCP 服务器还是[自定义 SDK MCP 服务器](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)。当你使用 `auto` 时，SDK 会将工具搜索可以延迟的每个定义计入一个合并阈值：来自任意服务器的每个未标记 [`alwaysLoad`](https://code.claude.com/docs/en/mcp#exempt-a-server-from-deferral) 的 MCP 工具，加上按需加载的内置工具。SDK 会预先加载 Bash、Read 和 Edit 等核心内置工具，并且不将它们计入阈值。你某个插件中的 [mod](https://code.claude.com/docs/en/plugins/mods/reference.md#tools) 也可以延迟一个工具或预先加载它，从而改变该计数。

在 `query()` 的 `env` 选项中设置该值。在 TypeScript 中，`env` 会替换子进程环境，因此要展开 `...process.env` 以保留继承的变量。在 Python 中，`env` 会合并到继承环境之上。此示例连接到暴露许多工具的远程 MCP 服务器，用通配符预先批准所有工具，并使用 `auto:5`，使工具搜索在可延迟的定义达到上下文窗口的 5% 时激活：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({
    prompt: "Find and run the appropriate database query",
    options: {
      mcpServers: {
        "enterprise-tools": {
          // Connect to a remote MCP server
          type: "http",
          url: "https://tools.example.com/mcp"
        }
      },
      allowedTools: ["mcp__enterprise-tools__*"], // Wildcard pre-approves all tools from this server
      env: {
        ...process.env, // env replaces the subprocess environment, so keep inherited variables
        ENABLE_TOOL_SEARCH: "auto:5" // Activate tool search when deferrable definitions reach 5% of context
      }
    }
  })) {
    if (message.type === "result" && message.subtype === "success") {
      console.log(message.result);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result
  console.log(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "enterprise-tools": {
                "type": "http",
                "url": "https://tools.example.com/mcp",
            }
        },
        allowed_tools=[
            "mcp__enterprise-tools__*"
        ],  # Wildcard pre-approves all tools from this server
        env={
            "ENABLE_TOOL_SEARCH": "auto:5"  # Activate tool search when deferrable definitions reach 5% of context
        },
    )

    try:
        async for message in query(
            prompt="Find and run the appropriate database query",
            options=options,
        ):
            if isinstance(message, ResultMessage) and message.subtype == "success":
                print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

要运行此示例，请将 `https://tools.example.com/mcp` 替换为你自己的 MCP 服务器 URL。成功时结果文本会打印到控制台。

由于这是一次性的 `query()` 调用，SDK 在产生错误结果后会抛出异常，因此示例将循环包在 try 块中。要查看运行为何失败，请在循环内检查结果消息的 `subtype`，例如 `error_during_execution`。关于结果消息的更多内容，请参阅[处理结果](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#handle-the-result)。

## 优化工具发现

搜索机制会将查询与工具名称和描述进行匹配。像 `search_slack_messages` 这样的名称比 `query_slack` 能匹配更宽范围的请求。带有具体关键词的描述（「Search Slack messages by keyword, channel, or date range」）比泛泛的描述（「Query Slack」）能匹配更多查询。

你也可以添加一个系统提示词小节，列出可用的工具类别。这为智能体提供关于可以搜索哪些类型工具的上下文。在 TypeScript 中通过 `query()` 的 `systemPrompt` 选项传入文本，在 Python 中通过 `system_prompt` 传入。使用 `claude_code` 预设配合 `append`，它会将你的文本追加到预设的提示词中，而不是替换它：

```typescript TypeScript
options: {
  systemPrompt: {
    type: "preset",
    preset: "claude_code",
    append: "You can search for tools to interact with Slack, GitHub, and Jira."
  }
}
```

```python Python
options = ClaudeAgentOptions(
    system_prompt={
        "type": "preset",
        "preset": "claude_code",
        "append": "You can search for tools to interact with Slack, GitHub, and Jira.",
    }
)
```

完整的系统提示词选项，请参阅[修改系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md)。

## 限制

* **最大工具数**：目录中 10,000 个工具
* **搜索结果**：默认每次搜索返回最多五个最相关的工具
* **模型支持**：Opus 4、Sonnet 4、Haiku 4.5 及更高版本，或在 Google Cloud's Agent Platform 上的 Opus 4.5、Sonnet 4.5、Haiku 4.5 及更高版本。在更早的模型上，SDK 会预先加载工具定义，如[配置工具搜索](#configure-tool-search)所述。

## 相关文档

* [API 中的工具搜索](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)：工具搜索的完整 API 文档，包括自定义实现
* [连接 MCP 服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md)：通过 MCP 服务器连接外部工具
* [自定义工具](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)：使用 SDK MCP 服务器构建你自己的工具
* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)：完整 API 参考
* [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)：完整 API 参考
