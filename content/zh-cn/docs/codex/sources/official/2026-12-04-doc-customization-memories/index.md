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
collectedAt: 2026-12-15
tags: [上下文工程]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：Web 端记忆说明由 ChatGPT Work 改述为「On the web, ChatGPT uses」；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Memories 让 ChatGPT 和 Codex 把早期工作中的有用上下文带入后续工作；ChatGPT 网页版使用 ChatGPT memory，本地 Codex 客户端则使用独立的本地记忆存储与控制。本地 Codex 记忆默认关闭，可在桌面应用 Settings > Personalization 中开启，或在 `config.toml` 中设置 `[features] memories = true`。启用后 Codex 会跳过活跃或短暂的会话，对生成的记忆字段做密钥脱敏，并在后台更新，记忆文件存放在 Codex home 下的 `memories_v2/`（已有 `memories/` 时仍沿用旧目录）。可用 `/memories` 控制单个聊天，并通过 `memories.generate_memories`、`memories.use_memories` 等设置项调整；页面建议必须遵守的团队规则仍放在 `AGENTS.md`。

**保留理由**：官方对本地记忆的生成时机、存储位置、控制开关与配置项的说明，是上下文工程中记忆机制的一手依据。

---

Memories

记忆（Memories）让 ChatGPT 和 Codex 把早期工作中的有用上下文带入后续工作。
ChatGPT 网页版使用 ChatGPT 记忆（ChatGPT memory），而本地 Codex 客户端使用独立的本地记忆存储与控制。

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

将必须遵守的团队指引放在 `AGENTS.md` 或纳入版本控制的文档中。把记忆视为有帮助的回忆层，而不是必须始终适用的规则的唯一来源。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

在 ChatGPT 桌面应用中，使用 `/memories` 选择某个聊天是否可以使用本地记忆或为未来的记忆提供输入。在 **Settings > Personalization** 中，使用 **Enable Codex memories** 为选定的机器开启或关闭该功能。使用 **Allow memories from tool-assisted chats** 选择使用 MCP 工具或网页搜索的聊天是否可以贡献未来的记忆。

要重置所选机器的记忆存储，选择 **Delete Codex memories** 并确认。在本地机器上，当电脑历史（Computer History）功能可用时，这也会清除 Computer History。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

从 **Settings > Personalization** 管理 ChatGPT 记忆。在网页上，ChatGPT 使用你的账户和工作区可用的记忆设置；它不使用本地 Codex 记忆存储或本地记忆控制。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 Codex CLI 中，在交互式会话里使用 `/memories` 控制当前聊天是否可以使用已有的本地记忆，或成为未来记忆的输入。如果该命令不可用，请参见[配置本地记忆](#configure-local-memories)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

IDE 扩展使用所连接的 Codex 主机的本地记忆存储。当该主机启用了记忆时，使用与 Codex CLI 相同的聊天级控制。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

[电脑历史（Computer History）](https://learn.chatgpt.com/docs/customization/computer-history)是一项 macOS 桌面功能，它把允许的应用和网站上的活动转化为记忆以及 ChatGPT 和 Codex 可以参考的时间线。

</ContentModeSwitch>

<a id="how-memories-work"></a>
<a id="memory-storage"></a>
<a id="control-memories-per-thread"></a>
<a id="control-memories-per-chat"></a>
<a id="control-memories-per-task"></a>
<a id="review-memories"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 本地 Codex 记忆如何工作

启用记忆后，Codex 可以把符合条件的先前聊天中的有用上下文转化为本地记忆文件。Codex 会跳过活跃或短暂的会话，对生成的记忆字段中的密钥进行脱敏，并在后台更新记忆，而不是在每个聊天结束时立即更新。

聊天结束时，记忆可能不会马上更新。Codex 会等到某个聊天空闲足够长时间，以避免汇总仍在进行中的工作。

当你的 Codex 剩余速率限制百分比低于配置的阈值时，记忆生成也可以跳过一次后台处理，这样在你接近限额时 Codex 不会消耗额度。

## 本地记忆存储

Codex 将记忆存储在你的 Codex 主目录下。默认是 `~/.codex`。关于 Codex 如何使用 `CODEX_HOME`，见[配置与状态位置](https://learn.chatgpt.com/docs/config-file/config-advanced#config-and-state-locations)。

在一个全新的 Codex 主目录中启用记忆时，CLI 默认使用 `$CODEX_HOME/memories_v2/`。如果 `$CODEX_HOME/memories/` 已经存在，CLI 默认继续使用该存储。设置 `memories.version` 可以显式选择版本。如果没有显式指定版本，`memories.dual_write = false` 会让即便是全新的配置也保持在 v1。

在桌面应用中，请同时检查 `$CODEX_HOME/memories/` 和 `$CODEX_HOME/memories_v2/`，查看先前聊天生成的摘要和支撑证据。在迁移期间，启用了记忆的新本地聊天可以从 `memories/` 读取，并写入两个目录，即使是在全新的配置上也是如此。

这些文件应视为生成的状态。在排查问题或分享你的 Codex 主目录之前可以检查它们，但不要把手动编辑它们作为主要的控制方式。

<a id="control-local-memories-per-task"></a>

## 按聊天控制本地记忆

在 ChatGPT 桌面应用和 Codex TUI 中，使用 `/memories` 控制当前聊天的记忆行为。聊天级的选择让你可以决定当前聊天是否可以使用已有记忆，以及 Codex 是否可以使用该聊天生成未来的记忆。

聊天级选择不会更改你的全局记忆设置。

## 审查本地记忆

不要在记忆中存储密钥。Codex 会对生成的记忆字段中的密钥进行脱敏，但在分享你的 Codex 主目录或生成的记忆产物之前，你仍应审查记忆文件。

<a id="enable-memories"></a>
<a id="configuration"></a>

## 配置本地记忆

本地 Codex 记忆默认关闭。在 ChatGPT 桌面应用中，打开 **Settings > Personalization** 并开启 **Enable Codex memories**。

要通过配置设置，请将功能标志添加到 `config.toml`：

```toml
[features]
memories = true
```

配置文件位置和完整的记忆相关设置列表见[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

常见的记忆专用设置包括：

- `memories.generate_memories`：控制新创建的聊天是否可以作为记忆生成的输入被存储。
- `memories.use_memories`：控制 Codex 是否将已有记忆注入未来的会话。
- `memories.disable_on_external_context`：为 `true` 时，使使用过外部上下文（如 MCP 工具调用、网页搜索或工具搜索）的聊天不参与记忆生成。较早的 `memories.no_memories_if_mcp_or_web_search` 键仍作为别名被接受。
- `memories.min_rate_limit_remaining_percent`：控制开始记忆生成前所需的最低 Codex 剩余速率限制百分比。
- `memories.extract_model`：覆盖用于逐聊天记忆提取的模型。
- `memories.consolidation_model`：覆盖用于全局记忆整合的模型。

</ContentModeSwitch>
