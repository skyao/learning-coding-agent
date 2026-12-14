---
title: "Grok Build 的 agent"
linkTitle: "agent 概览"
date: 2026-12-13
originalTitle: "Grok Build agent"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/overview"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [Agent 循环, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：页面介绍 Agents Window 里的 Agent：独立完成较复杂的编码任务、运行终端命令、编辑代码，用 `Cmd+I` / `Ctrl+I` 打开。Agent 由指令（系统提示与 rules）、工具与模型三部分组成，Grok Build 针对每个前沿模型分别调优指令与工具。工具覆盖文件搜索、关键词检索、网页搜索、取用 rules、读写文件（含图片）、执行 shell、操作浏览器与生成图片，任务期间工具调用不设上限。Agent 在重大改动前自动创建本地 checkpoint（与 Git 分离），恢复只还原文件；另支持消息排队（`Enter`）、立即发送（`Cmd+Enter`）、在下一个工具调用处转向（连按两次 `Enter`）与侧边对话。

**保留理由**：一页把 agent 的三要素、完整工具清单、checkpoint 与消息排队/转向机制讲全，是理解其上下文与中断模型的主要入口。

---

Grok Build 的 agent

Agent 是 Grok Build 的助手，能独立完成复杂的编码任务、运行终端命令并编辑代码。在侧边栏中用 `Cmd+I` / `Ctrl+I` 打开。

进一步了解 [agent 如何工作](/build/agents-window/learn/agents)，帮你更快地构建。

对于更大规模的工作，例如一个功能或一次迁移，创建一个 [Project](/build/agents-window/agent/projects)：由协调 agent（coordinator agent）规划工作，并把它委派给其他 agent。

\[图：Agent 在打开的文件旁：被要求实现一个限流器（rate limiter）时，它读取代码，说出自己的计划，编辑中间件，在新标签页中逐行写出限流器，运行测试，并把自己的改动着色留待审查。]

## agent 如何工作

agent 由三个部分组成：

1. **指令（Instructions）**：指导 agent 行为的系统提示与 [rules](/build/agents-window/rules)
2. **工具（Tools）**：文件编辑、代码库搜索、终端执行等
3. **模型（Model）**：你为任务挑选的 agent 模型

Grok Build 的 agent 针对每个受支持的模型统筹这些组件，专门为每个前沿模型调优指令与工具。新模型发布后，你可以专注于构建软件，由 Grok Build 处理模型特定的优化。

## 工具

工具是 Agent 的构建块。它们用来搜索你的代码库和网页以找到相关信息、修改你的文件、运行终端命令等。

想了解工具调用在底层如何工作，见[工具调用基础](/build/agents-window/learn/tool-calling)。

Agent 在任务期间进行的工具调用次数没有上限。

**搜索文件与文件夹**

按名称搜索文件、读取目录结构，并找出文件中的确切关键词或模式。

**Web**

生成搜索查询并执行网页搜索。

**获取 rules（Fetch Rules）**

根据类型和描述取回特定的 [rules](/build/agents-window/rules)。

**读取文件**

智能地读取文件内容。也支持图片文件（.png、.jpg、.gif、.webp、.svg），并把它们纳入对话上下文，供有视觉能力的模型分析。

**编辑文件**

提出文件改动，并自动应用。

**运行 shell 命令**

执行终端命令并监控输出。默认情况下，Grok Build 使用第一个可用的终端 profile。

要设置你偏好的终端 profile：

1. 打开命令面板（`Cmd/Ctrl+Shift+P`）
2. 搜索 "Terminal: Select Default Profile"
3. 选择你想要的 profile

**浏览器**

控制浏览器截图、测试应用并验证视觉改动。Agent 可以导航页面、与元素交互，并捕获当前状态以作分析。细节见[浏览器文档](/build/agents-window/agent/tools/browser)。

**生成图片**

根据文字描述或参考图片生成图片。适合制作 UI 模型（mockup）、产品素材，以及把架构图可视化。图片默认保存到项目的 `assets/` 文件夹，并在聊天中内联显示。

**提问**

在任务过程中提出澄清问题。在等待你的回复期间，agent 会继续读取文件、做修改或运行命令。你的回答一到就会被纳入。

## 检查点

检查点（checkpoints）在 Agent 会话期间保存代码库的快照。Agent 会在做重大改动前自动创建它们，捕获所有被修改文件的状态。

如果 Agent 走错了方向，点击聊天时间线中的任一检查点，预览当时你的文件，然后恢复以把所有文件还原到该状态。你也可以用之前请求上的 `Restore Checkpoint` 按钮，或悬停在某条消息上时出现的 + 按钮来恢复。恢复检查点只还原文件，不会从对话中删除消息。

检查点适用于探索性工作、复杂重构，以及你希望有安全回滚点的迭代开发。

> [!WARNING]
>
> 检查点保存在本地，与 Git 分离。只把它们用于撤销 Agent 的改动；永久版本控制请用 Git。

## 排队的消息

agent 工作时，你有两种方式与它对话。排队一条消息，它会等当前任务结束；[立即发送一条后续消息](#steer-a-running-agent)，它会在 agent 的下一次工具调用处让当前回合转向。

\[图：agent 工作期间排队消息：两条后续消息被输入并排在输入框上方，agent 完成当前任务后，按顺序逐条取用排队的消息并处理。]

### 使用队列

1. Agent 工作时，输入你的下一条指令
2. 按 `Enter` 把它加入队列
3. 消息按顺序出现在当前任务下方
4. 需要时拖动以调整排队消息的顺序
5. Agent 完成当前任务后依次处理它们

### 键盘快捷键

Agent 工作时：

* 按 `Enter` 排队你的消息（它等到 Agent 完成当前任务）
* 按 `Cmd+Enter` / `Ctrl+Enter` 立即发送，绕过队列

### 立即发送消息

当你用 `Cmd+Enter` / `Ctrl+Enter` 立即发送时，你的消息会追加到聊天中最新的用户消息之后，立即处理，不进入队列等待。

* 你的消息附着到工具结果上并立即发送
* 这让紧急的后续消息获得更及时的响应
* 当你需要打断或改变 Agent 当前工作的方向时使用

### 让运行中的 agent 转向

你可以在 agent 工作时发送一条后续消息让它转向，而不打断它。输入后续消息并点 **Send now**，或连按两次 `Enter`。消息会在 agent 的下一次工具调用时送达，而不是在动作中途截断工作，从而保住进行中的工作并让 agent 保持专注。

这一功能现在在 [Grok Build web 应用](https://cursor.com/agents)中可用，并正在 [Agents Window](/build/agents-window/agent/agents-window) 中逐步推出。按 `Tab` 则把消息排到本回合之后再处理。

在 [Grok Build TUI](/build/overview) 中，agent 工作时按 `Enter` 会让当前运行在安全边界处转向，再按一次 `Enter` 则打断该回合。

## 侧边对话

打开[侧边对话](/build/agents-window/help/ai-features/side-chats)，在不打断主对话的情况下提问或探究一个支线。在聊天输入框中输入 `/side` 或 `/btw`，后面可选地跟上你的问题，或使用聊天面板顶部的加号按钮。

侧边对话是一段持久的 agent 对话。它把父 thread 作为隐藏的参考上下文，并保留自己的 transcript。在主 thread 中 @ 提及该侧边对话，可以把那份上下文拉回来。

## 会话搜索

从 [Agents Window](/build/agents-window/agent/agents-window) 搜索过去的 agent transcript。在 Mac 上按 `Cmd+K` / `Ctrl+K`，在 Windows 和 Linux 上按 `Ctrl+K` 打开命令面板，然后跨对话搜索。Grok Build 会建立本地搜索索引。

要在当前打开的对话中查找文本，在 Mac 上按 `Cmd+F` / `Ctrl+F`，在 Windows 和 Linux 上按 `Ctrl+F`。

## 用 /goal 设定目标

Agent 把每条消息当作一项新工作。用 `/goal` 给 agent 一个长期目标，让它持续朝着这个目标工作，直到完全完成：

```text
/goal fix all flaky tests and make CI green
```

在 [Grok Build TUI](/build/overview) 中，`Ctrl+C` 会暂停该目标。当你希望 agent 遵循一份操作手册时，把目标与[自定义模式](/build/agents-window/agent/prompting#custom-modes)搭配使用；或与内置的 [`/loop`](/build/agents-window/skills#built-in-grok-build-skills) skill 搭配，按固定或可变的间隔运行一个提示词或 skill。如果你没有指定固定间隔，由 agent 决定何时唤醒。想结束时停止该循环。

> [!NOTE]
>
> `/goal` 正在逐步推出。如果看不到它，在新聊天中试试。
