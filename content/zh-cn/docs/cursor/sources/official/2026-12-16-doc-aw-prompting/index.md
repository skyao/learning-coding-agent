---
title: "向 Agent 提问与上下文管理"
linkTitle: "提示与上下文"
date: 2026-12-16
originalTitle: "Prompting agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/prompting"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 模型, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在聊天输入框中使用文本提示引导 Agent，可附加文件、文件夹、终端输出、历史聊天、Git diff、浏览器上下文、图片和语音，并随时切换模型。输入 `@` 可引用具体文件或文件夹、`@Terminals`、`@Chats`、Git diff 或 `@Browser`；输入 `/` 可调用 skill，按 `Enter` 仅附加到一条消息，按 `Option+Enter` / `Alt+Enter` 或选择 **Use as Mode** 可把 skill 作为 Custom Mode 持续保留在上下文中。图片可通过拖放或 `Cmd+V` / `Ctrl+V` 粘贴附加；语音可通过麦克风图标或 `Cmd Shift Space` / `Ctrl Shift Space` 转写，在 Agents Window 中按住 `Ctrl M` 说话。上下文用量环显示窗口占用，点击可按 System prompt、Tools、Rules、Skills、MCP、Subagents、Summarized conversation 和 Conversation 分类查看；窗口接近满时 Grok Build 会把较早的对话压缩成摘要。可用输入框顶部的模型选择器或 `Cmd /` / `Ctrl /` 切换模型，并在 **Settings > Models** 设置默认模型。

**保留理由**：记录了提示输入中的 @ 引用与 skill 作为模式、图片/语音输入、上下文窗口分类与压缩机制，以及模型切换方式。

---

向智能体提问

在聊天输入框中用文本提示指挥智能体（Agent）。你可以随时附加上下文、图片和语音，并切换模型。

## @ 引用

在聊天输入框中输入 `@`，可为提示附加特定的上下文。在 `@` 后开始输入，Grok Build 会显示匹配的建议。

* **文件与文件夹**：`@auth.ts` 或 `@src/components/` 用于包含文件或文件夹（选择文件夹后输入 `/` 可继续向下导航）
* **终端**：`@Terminals` 将终端输出作为上下文包含进来
* **聊天**：`@Chats` 引用先前对话中的上下文
* **Git diff**：`@Commit (Diff of Working State)` 用于未提交的更改，`@Branch (Diff with Main)` 用于完整的分支 diff
* **浏览器**：`@Browser` 附加来自内置浏览器的上下文

当你确知哪些文件相关时使用 @ 引用。如果不确定哪些文件重要，可以跳过——智能体会通过自己的搜索找到相关文件。

## 自定义模式（Custom modes）

在聊天输入框中输入 `/` 来调用[技能（skill）](https://docs.grok.com/build/agents-window/skills)。按 `Enter` 会把该技能附加到一条消息，随着对话推进它会逐渐淡出。将任意技能用作自定义模式（Custom Mode），可以让智能体在工作时一直专注于它。

改为从 `/` 菜单中选择该技能，然后按 `Option+Enter` / `Alt+Enter`（Mac）或 `Alt+Enter`（Windows）。你也可以从技能条目中选择 **Use as Mode**。进入某个模式后，即使智能体连续工作数小时，该技能在每一回合（turn）都保留在上下文中，直到你退出该模式。

对于描述工作方式而非一次性任务的技能，自定义模式很适用。你可以一边逐个处理多个文件，一边保持代码评审检查清单处于激活状态，或在整个功能开发期间保持像 `/tdd` 这样的团队操作手册开启。

自定义模式可在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window) 和 [Grok Build TUI](https://docs.grok.com/build/overview)中使用。任何拥有有效 frontmatter 块的技能都可以支撑一个模式，可选的 `icon` 和 `color` frontmatter 字段用于设置该模式徽章的样式。见[将技能用作自定义模式](https://docs.grok.com/build/agents-window/skills#using-a-skill-as-a-custom-mode)。

## 图片输入

为提示附加图片，为 UI 开发、调试和设计实现提供视觉上下文。

* **拖放**图片文件到聊天输入框
* **从剪贴板粘贴**：使用 `Cmd+V` / `Ctrl+V`，包括截图

这对于实现设计稿、调试视觉问题以及引用错误消息或堆栈跟踪而无需手动转录很有用。

## 语音输入

点击聊天输入框中的麦克风图标即可听写（dictate）提示，而无需打字。在 IDE 中，你也可以按 `Cmd Shift Space` / `Ctrl Shift Space`。在 Agents Window 中，说话时按住 `Ctrl M`。自然地说，包含文件名和函数名等技术细节，并在发送前检查转写结果。

听写会把语音转为文本，不会回话。要与智能体进行口头对话，请改为从波形按钮启动[语音对话（voice chat）](https://docs.grok.com/build/agents-window/agent/voice-chat)。

## 上下文用量

每个聊天都与模型共享一个固定的上下文窗口。随着你添加文件、运行工具并交换消息，这些 token 会逐渐填满窗口。当窗口接近满时，Grok Build 会把对话中较早的部分压缩成摘要，为新对话留出更多空间。

提示输入框旁的上下文环（context ring）让你一眼看出窗口有多满。点击该环打开明细面板（breakdown tray），其中按类别显示已使用的 token 总数：

* **系统提示（System prompt）**：Grok Build 为模型内置的指令
* **工具（Tools）**：智能体可用的每个工具的定义
* **规则（Rules）**：包含在提示中的项目规则和用户规则
* **技能（Skills）**：注入系统上下文的技能描述
* **MCP**：来自已连接 MCP 服务器的指令和目录
* **子智能体（Subagents）**：智能体可启动的子智能体类型文档
* **已摘要的对话（Summarized conversation）**：较早回合的压缩摘要
* **对话（Conversation）**：你的消息、智能体的回复和工具结果

将鼠标悬停在条中的某个分段或列表中的某一行上，即可高亮该类别。

## 切换模型

使用聊天输入框顶部的模型选择下拉菜单切换模型，或按 `Cmd /` / `Ctrl /` 在模型间循环切换。更改会从当前对话起向后生效。在 **Settings > Models** 中设置默认模型。

* **更快的模型（Faster models）**适用于快速编辑和常规任务
* **能力更强的模型（More capable models）**更适合复杂推理和多文件重构

你可以在对话中途切换模型，例如当更快的模型完成了探索，而你需要更深入的推理来进行实现时。完整列表见[模型与定价](https://docs.grok.com/build/agents-window/models-and-pricing)。
