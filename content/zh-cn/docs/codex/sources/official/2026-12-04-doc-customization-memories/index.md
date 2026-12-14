---
title: "Codex 文档：记忆"
linkTitle: "记忆"
date: 2026-12-04
originalTitle: "Memories"
sourceUrl: "https://learn.chatgpt.com/docs/customization/memories"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Memories 让 ChatGPT 和 Codex 把早期工作中的有用上下文带入后续工作；ChatGPT 网页版使用 ChatGPT memory，本地 Codex 客户端则使用独立的本地记忆存储与控制。本地 Codex 记忆默认关闭，可在桌面应用 Settings > Personalization 中开启，或在 `config.toml` 中设置 `[features] memories = true`。启用后 Codex 会跳过活跃或短暂的会话，对生成的记忆字段做密钥脱敏，并在后台更新，记忆文件存放在 Codex home 下的 `memories_v2/`（已有 `memories/` 时仍沿用旧目录）。可用 `/memories` 控制单个聊天，并通过 `memories.generate_memories`、`memories.use_memories` 等设置项调整；页面建议必须遵守的团队规则仍放在 `AGENTS.md`。

**保留理由**：官方对本地记忆的生成时机、存储位置、控制开关与配置项的说明，是上下文工程中记忆机制的一手依据。

---

Memories（记忆）

Memories 让 ChatGPT 和 Codex 把早期工作中的有用上下文带入
后续工作。
ChatGPT 网页版使用 ChatGPT memory，而本地 Codex 客户端使用独立的本地
记忆存储和控制方式。

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

把必须遵守的团队指导放在 `AGENTS.md` 或纳入版本控制的文档中。把记忆当作有用的回忆层，
而不是必须始终适用的规则的唯一来源。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

在 ChatGPT 桌面应用中，用 `/memories` 选择某个聊天是否可以使用本地记忆或
为未来的记忆做贡献。在 **Settings >
Personalization** 中，用 **Enable Codex memories** 为所选机器开启或关闭该功能。用 **Allow memories from tool-assisted chats**
选择使用 MCP 工具或网页搜索的聊天是否可以贡献到未来的记忆。

要重置所选机器的记忆存储，选择 **Delete Codex memories**
并确认。在本地机器上，这还会在相应功能可用时清除 Computer History。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

从 **Settings > Personalization** 管理 ChatGPT memory。ChatGPT Work 使用
你的账户和工作区可用的记忆设置；它不使用本地 Codex 记忆存储或本地记忆控制。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 Codex CLI 中，于交互式会话里使用 `/memories` 控制当前聊天是否可以使用已有的本地记忆、
或成为未来记忆的输入。如果该命令不可用，见[配置本地记忆](#configure-local-memories)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

IDE 扩展使用所连接的 Codex 主机的本地记忆存储。当该主机启用了记忆时，
使用与 Codex CLI 相同的聊天级控制方式。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

[Computer History](https://learn.chatgpt.com/docs/customization/computer-history) 是一项 macOS 桌面
功能，它把在允许的应用和网站上的活动变成记忆，以及一份 ChatGPT 和 Codex 可以引用的
时间线。

</ContentModeSwitch>

<a id="how-memories-work"></a>
<a id="memory-storage"></a>
<a id="control-memories-per-thread"></a>
<a id="control-memories-per-chat"></a>
<a id="control-memories-per-task"></a>
<a id="review-memories"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 本地 Codex 记忆如何工作

启用记忆后，Codex 可以把符合条件的过往聊天中的有用上下文变成本地记忆文件。Codex 会跳过活跃或短暂的会话，
从生成的记忆字段中脱敏密钥，并在后台更新记忆，而不是在每个聊天结束时立即更新。

聊天结束时记忆可能不会立刻更新。Codex 会等到聊天空闲足够久，
以避免总结仍在进行中的工作。

当你的 Codex 速率限制剩余百分比低于配置的阈值时，记忆生成也会跳过某次后台处理，
这样在接近限额时 Codex 不会消耗配额。

## 本地记忆存储

Codex 把记忆存放在你的 Codex home 目录下。默认是
`~/.codex`。关于 Codex 如何使用 `CODEX_HOME`，见[配置与状态位置](https://learn.chatgpt.com/docs/config-file/config-advanced#config-and-state-locations)。

当你在一个全新的 Codex home 中启用记忆时，CLI 默认使用
`$CODEX_HOME/memories_v2/`。如果 `$CODEX_HOME/memories/` 已经
存在，CLI 默认继续使用那个存储。设置
`memories.version` 可显式选择某个版本。没有显式版本时，
`memories.dual_write = false` 会让即使在全新的配置目录里也保持使用 v1。

在桌面应用中，检查 `$CODEX_HOME/memories/` 和
`$CODEX_HOME/memories_v2/` 两处，寻找过往聊天生成的摘要和支持性证据。
在迁移期间，启用记忆的新本地聊天可以从 `memories/` 读取并写入两个目录，即使在全新的配置目录中也是如此。

把这些文件当作生成的状态。你可以在排查问题时、或在分享 Codex home 目录之前查看它们，
但不要把手动编辑它们当作主要控制手段。

<a id="control-local-memories-per-task"></a>

## 按聊天控制本地记忆

在 ChatGPT 桌面应用和 Codex TUI 中，用 `/memories` 控制当前聊天的记忆行为。
聊天级选择让你决定当前聊天是否可以使用已有记忆，
以及 Codex 是否可以使用该聊天生成未来的记忆。

聊天级选择不会改变你的全局记忆设置。

## 审查本地记忆

不要把密钥存进记忆。Codex 会从生成的记忆字段中脱敏密钥，
但在分享 Codex home 目录或生成的记忆产物之前，你仍应审查记忆文件。

<a id="enable-memories"></a>
<a id="configuration"></a>

## 配置本地记忆

本地 Codex 记忆默认关闭。在 ChatGPT 桌面应用中，打开
**Settings > Personalization** 并开启 **Enable Codex memories**。

若通过配置设置，把功能开关加入 `config.toml`：

```toml
[features]
memories = true
```

关于配置文件位置和记忆相关设置的完整列表，见
[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)和[配置
参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

常见的记忆专用设置包括：

- `memories.generate_memories`：控制新建的聊天是否可以
  被存为记忆生成的输入。
- `memories.use_memories`：控制 Codex 是否把已有记忆注入
  未来的会话。
- `memories.disable_on_external_context`：当为 `true` 时，使使用
  外部上下文（例如 MCP 工具调用、网页搜索或工具搜索）的聊天不参与
  记忆生成。较旧的 `memories.no_memories_if_mcp_or_web_search` 键
  仍可作为别名使用。
- `memories.min_rate_limit_remaining_percent`：控制记忆生成开始前
  所需的 Codex 速率限制剩余百分比最小值。
- `memories.extract_model`：覆盖用于逐个聊天提取记忆的模型。
- `memories.consolidation_model`：覆盖用于全局记忆整合的模型。

</ContentModeSwitch>
