---
title: "文档：SDK 中的插件"
linkTitle: "SDK 中的插件"
date: 2026-12-15
originalTitle: "Plugins in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/plugins"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：插件可为 Claude Code 和 SDK 会话扩展技能、代理、钩子和 MCP 服务器，SDK 通过 options 中的 `plugins` 字段加载本地目录插件，`type` 字段必须为 `"local"`。插件路径可为相对 `cwd` 的相对路径或绝对路径，应指向包含 `skills/`、`agents/`、`hooks/`、`commands/` 或 `.claude-plugin/` 的插件根目录；SDK 不展开波浪号路径，路径不存在时会跳过该插件。加载成功的插件会出现在系统初始化消息中，插件技能自动以插件名为命名空间，直接用 `/plugin-name:skill-name` 调用。TypeScript SDK 可在运行中的会话调用 `reloadPlugins()` 重载插件，并通过 `addPlugins` 添加新插件目录，需要 TypeScript Agent SDK v0.3.301 或更高；Python SDK 没有等价方法，可发送 `/reload-plugins`。

**保留理由**：说明 SDK 加载本地插件的写法、路径与目录结构要求、验证安装和命名空间调用方式，以及 TypeScript 会话中热重载与追加插件的接口。

---

SDK 中的插件

> 通过 Agent SDK 加载自定义插件，用技能（skills）、代理（agents）、钩子（hooks）和 MCP 服务器扩展 Claude Code

插件让你可以用可在项目之间共享的自定义功能扩展 Claude Code。通过 Agent SDK，你可以编程式地从本地目录加载插件，为你的代理会话添加能力。插件可以包含：

* **技能（Skills）**：Claude 在相关时自主调用的能力。你也可以用 `/plugin-name:skill-name` 直接调用插件技能。
* **代理（Agents）**：面向特定任务的专用子代理
* **钩子（Hooks）**：响应工具使用和其他事件的事件处理器
* **MCP 服务器**：通过模型上下文协议（Model Context Protocol）进行的外部工具集成

关于插件结构和如何创建插件的完整信息，见[插件](https://code.claude.com/docs/en/plugins/overview.md)。

## 加载插件

通过在选项配置中提供插件的本地文件系统路径来加载插件。`type` 字段必须是 `"local"`，这是 SDK 接受的唯一值。SDK 支持从不同位置加载多个插件。

要使用通过[市场（marketplace）](https://code.claude.com/docs/en/plugins/overview.md)或远程仓库分发的插件，请先将其下载，然后提供本地目录路径。插件所需的目录布局见下方的[插件结构参考](#plugin-structure-reference)。

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Hello",
  options: {
    plugins: [
      { type: "local", path: "./my-plugin" },
      { type: "local", path: "/absolute/path/to/another-plugin" }
    ]
  }
})) {
  // Plugin commands, agents, and other features are now available
}
```

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions


async def main():
    async for message in query(
        prompt="Hello",
        options=ClaudeAgentOptions(
            plugins=[
                {"type": "local", "path": "./my-plugin"},
                {"type": "local", "path": "/absolute/path/to/another-plugin"},
            ]
        ),
    ):
        # Plugin commands, agents, and other features are now available
        pass


asyncio.run(main())
```

### 路径规范

插件路径可以是：

* **相对路径**：相对于 `cwd` 选项解析（例如 `"./plugins/my-plugin"`）
* **绝对路径**：完整的文件系统路径（例如 `"/home/user/plugins/my-plugin"`）

> [!NOTE]
>
> 路径应指向插件的根目录：即 `skills/`、`agents/`、`hooks/`、`commands/` 或 `.claude-plugin/` 的父目录。

### 在运行中的会话中重新加载插件

要在不启动新会话的情况下应用对插件技能、命令、代理或钩子的更改，请在 TypeScript SDK 的 `Query` 对象上调用 [`reloadPlugins()`](https://code.claude.com/docs/en/agent-sdk/typescript#query-object)。Python SDK 没有暴露等价方法；请改为在会话中发送 [`/reload-plugins`](https://code.claude.com/docs/en/plugins/cli-reference#reload-plugins) 作为提示词。

### 向运行中的会话添加插件

在 TypeScript SDK 中，在 `query()` 返回的 `Query` 对象上调用 [`reloadPlugins()`](https://code.claude.com/docs/en/agent-sdk/typescript#load-more-plugin-folders-with-addplugins)，并在该调用的 `addPlugins` 选项中列出插件目录。每个 `addPlugins` 条目都是一个带有绝对 `path` 的 `{ type: "local", path }` 对象。需要 TypeScript Agent SDK v0.3.301 或更高版本。

在这个例子中，`q` 是 `query()` 返回的 `Query` 对象。该示例向运行中的会话添加一个插件目录，并在 `reloadPlugins()` 返回后打印会话中每个插件的路径：

```typescript
const result = await q.reloadPlugins({
  addPlugins: [{ type: "local", path: "/home/user/plugins/another-plugin" }]
});

console.log(result.plugins.map((plugin) => plugin.path));
```

如果插件已加载，打印出的列表会包含 `/home/user/plugins/another-plugin`。如果该路径不在列表中，或者 `reloadPlugins()` 被拒绝，原因见 [`reloadPlugins()` 不加载 `addPlugins` 文件夹的情况](https://code.claude.com/docs/en/agent-sdk/typescript#when-reloadplugins-doesnt-load-the-addplugins-folders)。

## 验证插件安装

当插件成功加载时，它们会出现在系统初始化消息中。你可以验证你的插件是否可用：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Hello",
  options: {
    plugins: [{ type: "local", path: "./my-plugin" }]
  }
})) {
  if (message.type === "system" && message.subtype === "init") {
    // Check loaded plugins
    console.log("Plugins:", message.plugins);
    // Example: [{ name: "my-plugin", path: "/absolute/path/to/my-plugin" }]

    // Plugin skills appear with the plugin name as a prefix
    console.log("Skills:", message.skills);
    // Example: ["my-plugin:greet"]

    // Plugin commands use the same prefix, and skills appear here too
    console.log("Commands:", message.slash_commands);
    // Example: ["compact", "context", "my-plugin:custom-command", "my-plugin:greet"]
  }
}
```

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage


async def main():
    async for message in query(
        prompt="Hello",
        options=ClaudeAgentOptions(
            plugins=[{"type": "local", "path": "./my-plugin"}]
        ),
    ):
        if isinstance(message, SystemMessage) and message.subtype == "init":
            # Check loaded plugins
            print("Plugins:", message.data.get("plugins"))
            # Example: [{"name": "my-plugin", "path": "/absolute/path/to/my-plugin"}]

            # Plugin skills appear with the plugin name as a prefix
            print("Skills:", message.data.get("skills"))
            # Example: ["my-plugin:greet"]

            # Plugin commands use the same prefix, and skills appear here too
            print("Commands:", message.data.get("slash_commands"))
            # Example: ["compact", "context", "my-plugin:custom-command", "my-plugin:greet"]


asyncio.run(main())
```

## 使用插件技能

来自插件的技能会自动以插件名作为命名空间，以避免冲突。要直接调用其中一个，请发送 `/plugin-name:skill-name` 作为提示词。

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Load a plugin with a custom /greet skill
for await (const message of query({
  prompt: "/my-plugin:greet", // Use plugin skill with namespace
  options: {
    plugins: [{ type: "local", path: "./my-plugin" }]
  }
})) {
  // Claude executes the custom greeting skill from the plugin
  if (message.type === "assistant") {
    console.log(message.message.content);
  }
}
```

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, TextBlock


async def main():
    # Load a plugin with a custom /greet skill
    async for message in query(
        prompt="/my-plugin:greet",  # Use plugin skill with namespace
        options=ClaudeAgentOptions(
            plugins=[{"type": "local", "path": "./my-plugin"}]
        ),
    ):
        # Claude executes the custom greeting skill from the plugin
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")


asyncio.run(main())
```

> [!NOTE]
>
> 如果你通过 CLI 安装了插件（例如 `/plugin install my-plugin@marketplace`），仍可通过提供其安装路径在 SDK 中使用它。CLI 安装的插件请查看 `~/.claude/plugins/`。

## 完整示例

下面是一个演示插件加载和使用的完整示例：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
import { fileURLToPath } from "node:url";

async function runWithPlugin() {
  const pluginPath = fileURLToPath(new URL("./plugins/my-plugin", import.meta.url));

  console.log("Loading plugin from:", pluginPath);

  for await (const message of query({
    prompt: "What custom commands do you have available?",
    options: {
      plugins: [{ type: "local", path: pluginPath }],
      maxTurns: 3
    }
  })) {
    if (message.type === "system" && message.subtype === "init") {
      console.log("Loaded plugins:", message.plugins);
      console.log("Available skills:", message.skills);
      console.log("Available commands:", message.slash_commands);
    }

    if (message.type === "assistant") {
      console.log("Assistant:", message.message.content);
    }
  }
}

runWithPlugin().catch(console.error);
```

```python
#!/usr/bin/env python3
"""Example demonstrating how to use plugins with the Agent SDK."""

import asyncio
from pathlib import Path

from claude_agent_sdk import (
    AssistantMessage,
    ClaudeAgentOptions,
    SystemMessage,
    TextBlock,
    query,
)


async def run_with_plugin():
    """Example using a custom plugin."""
    plugin_path = Path(__file__).parent / "plugins" / "my-plugin"

    print(f"Loading plugin from: {plugin_path}")

    options = ClaudeAgentOptions(
        plugins=[{"type": "local", "path": str(plugin_path)}],
        max_turns=3,
    )

    async for message in query(
        prompt="What custom commands do you have available?", options=options
    ):
        if isinstance(message, SystemMessage) and message.subtype == "init":
            print(f"Loaded plugins: {message.data.get('plugins')}")
            print(f"Available skills: {message.data.get('skills')}")
            print(f"Available commands: {message.data.get('slash_commands')}")

        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Assistant: {block.text}")


if __name__ == "__main__":
    asyncio.run(run_with_plugin())
```

## 插件结构参考

插件目录通常包含一个 `.claude-plugin/plugin.json` 清单文件。清单是可选的。省略时，Claude Code 会根据目录布局自动发现组件。目录可以包含：

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest (optional, components auto-discovered without it)
├── skills/                   # Agent Skills (invoked autonomously or via /plugin-name:skill-name)
│   └── my-skill/
│       └── SKILL.md
├── commands/                 # Skills as flat .md files
│   └── custom-cmd.md
├── agents/                   # Custom agents
│   └── specialist.md
├── hooks/                    # Event handlers
│   └── hooks.json
└── .mcp.json                # MCP server definitions
```

> [!NOTE]
>
> `commands/` 目录以扁平 Markdown 文件的形式存放技能。新插件请使用 `skills/`。Claude Code 支持这两个位置。

## 多个插件来源

组合来自不同位置的插件：

```typescript
import * as os from "node:os";
import * as path from "node:path";

plugins: [
  { type: "local", path: "./local-plugin" },
  {
    type: "local",
    path: path.join(os.homedir(), ".claude", "custom-plugins", "shared-plugin")
  }
];
```

> [!NOTE]
>
> SDK 不会展开 `~/plugins` 这样的波浪号路径。如果某个插件路径不存在，SDK 会跳过该插件并继续会话，因此请检查初始化消息中的 `plugins` 列表，以确认每个插件都已加载。

## 故障排查

### 插件未加载

如果你的插件没有出现在初始化消息的 `plugins` 列表中，请检查其 [`plugin_errors`](https://code.claude.com/docs/en/agent-sdk/typescript#sdksystemmessage) 字段以了解原因，然后逐项执行以下检查：

1. **检查路径**：确保路径指向插件根目录，即 `skills/`、`agents/`、`hooks/`、`commands/` 或 `.claude-plugin/` 的父目录
2. **校验 plugin.json**：如果你的插件包含清单，确保其 JSON 语法有效
3. **检查文件权限**：确保插件目录可读
4. **确认目录存在**：SDK 会跳过不存在的路径，插件不会出现在初始化消息的 `plugins` 列表中

### 技能未出现

如果插件技能无法工作：

1. **使用命名空间**：以 `/plugin-name:skill-name` 调用插件技能
2. **检查初始化消息**：确认该技能出现在 `skills` 列表中且命名空间正确
3. **校验技能文件**：确保每个技能在其 `skills/` 下的独立子目录中有一个 `SKILL.md` 文件，例如 `skills/my-skill/SKILL.md`

## 另见

* [插件](https://code.claude.com/docs/en/plugins/overview.md) - 完整的插件开发指南
* [插件参考](https://code.claude.com/docs/en/plugins/manifest-reference.md) - 技术规范
* [命令](https://code.claude.com/docs/en/agent-sdk/skills.md#dispatch-commands-by-name) - 在 SDK 中分发命令
* [子代理](https://code.claude.com/docs/en/agent-sdk/subagents.md) - 使用专用代理
* [技能](https://code.claude.com/docs/en/agent-sdk/skills.md) - 使用 Agent Skills
