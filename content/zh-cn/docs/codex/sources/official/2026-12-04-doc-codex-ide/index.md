---
title: "Codex 文档：Codex IDE 扩展"
linkTitle: "IDE 扩展"
date: 2026-12-04
originalTitle: "Codex IDE extension"
sourceUrl: "https://learn.chatgpt.com/docs/codex/ide"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex IDE 扩展把编辑器中已打开的文件、选中代码和最近的聊天直接带入 prompt，并在代码旁边查看摘要和精简 diff。页面列出支持的 IDE：Visual Studio Code、Cursor、Windsurf、Visual Studio Code Insiders 使用 Codex 扩展，Xcode 和 JetBrains IDEs 提供各自的集成。在 VS Code、Cursor 或 Windsurf 中点击 Codex 图标或运行 Codex: Open Codex Sidebar 即可打开。较长的任务可以连接 Codex web 委托到云端，之后回到编辑器查看结果，同样建议任务前后创建 Git checkpoint。

**保留理由**：IDE 形态的入口页，说明支持的编辑器、上下文引入方式以及与云端委托的衔接。

---

Codex IDE 扩展

## 用编辑器中已有的上下文来构建

在代码旁边与 Codex 协作。把已打开的文件和选中内容带入提示词，就地审阅编辑，并在不打断工作流的情况下把较长的任务交出去。

> 插图：位于代码编辑器旁的交互式 Codex IDE 扩展

### 从这里开始

- [安装扩展](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)
- [扩展快速入门](#getting-started)

### 为什么使用 Codex IDE 扩展

- **使用已经打开的上下文：**直接从 composer 中引用已打开的文件、选中的代码和最近的对话。Codex 从你正在看的代码开始工作，因此你花更少时间重复说明问题。
- **在代码旁边审阅改动：**阅读摘要、查看聚焦的 diff，并在同一个对话中继续追问。只保留你想要的改动，同时让源码和理由显示在一起。
- **任务变大时交出去：**快速迭代留在本地，任务需要更多时间和空间时连接 Codex web。之后回到同一个编辑器工作流中查看可审阅的结果。

## 开始使用

**在你的 IDE 中开始。**

安装或启用 Codex，登录，然后带着编辑器中已经打开的上下文开始对话。

### 1. 安装或启用 Codex

选择你的 IDE。VS Code 及兼容编辑器使用 Codex 扩展；Xcode 和 JetBrains IDE 提供各自的集成。

- [Visual Studio Code](vscode:extension/openai.chatgpt)
- [Cursor](cursor:extension/openai.chatgpt)
- [Windsurf](windsurf:extension/openai.chatgpt)
- [Visual Studio Code Insiders](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)
- [Xcode](https://developer.apple.com/documentation/Xcode/setting-up-coding-intelligence)
- [JetBrains IDEs](https://www.jetbrains.com/help/ai-assistant/codex-agent.html)

### 2. 打开 Codex

**VS Code、Cursor 或 Windsurf：**选择 Codex 图标。如果看不到图标，打开命令面板并运行 **Codex: Open Codex Sidebar**。

**Xcode：**打开编码助手，新建一个对话，并选择 Codex 作为 agent。

**JetBrains IDEs：**打开 AI Chat 并选择 Codex。

### 3. 开始第一次对话

打开一个项目，让 Codex 解释代码库、做一处聚焦的改动，或帮你调试某个问题。在任务前后创建 Git checkpoint，以便回退改动。

[阅读最佳实践](https://learn.chatgpt.com/guides/best-practices)

### 后续步骤

- [用编辑器上下文写提示词](https://learn.chatgpt.com/docs/prompting#use-editor-context)
- [了解 IDE 命令](https://learn.chatgpt.com/docs/developer-commands?surface=ide)
- [配置扩展](https://learn.chatgpt.com/docs/developer-settings?surface=ide)

## 看看 Codex 在你的 IDE 中能做什么

在 Codex 解释、编辑、评审和委派任务时，始终不离代码左右。

- [使用已经打开的上下文](https://learn.chatgpt.com/docs/prompting#use-editor-context)：把已打开的文件、选中的内容或最近的对话加入 composer，然后让 Codex 在已附带这些上下文的情况下解释或编辑代码。
- [在代码旁边审阅改动](https://learn.chatgpt.com/docs/prompting)：无需额外的导航窗格，即可审阅简洁的摘要和改动的行。查看涉及的两个文件，保留你想要的编辑，并从同一视图请求后续处理。
- [任务变大时交出去](https://learn.chatgpt.com/docs/cloud#delegate-from-the-ide-extension)：选择本地工作以获得快速、动手的迭代，或连接 Codex web 把较长的任务委派出去。你回来审阅结果时，这个对话仍然可用。

## 在这些情况下使用 Codex IDE 扩展……

- [你正在做聚焦的改动](https://learn.chatgpt.com/docs/prompting#use-editor-context)：让相关文件和 Codex 处于同一视图。
- [你正在熟悉不熟悉的代码](https://learn.chatgpt.com/docs/prompting#use-editor-context)：就编辑器中已经打开的文件和符号提问。
- [你想就地审阅改动](https://learn.chatgpt.com/docs/prompting)：在源码旁边查看并应用编辑。
- [你想把较大的任务委派出去](https://learn.chatgpt.com/docs/cloud#delegate-from-the-ide-extension)：从 IDE 发起云端工作，再回来查看结果。
