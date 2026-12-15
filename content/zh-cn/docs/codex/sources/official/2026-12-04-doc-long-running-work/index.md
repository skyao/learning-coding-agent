---
title: "Codex 文档：长时间运行的工作"
linkTitle: "长时间运行"
date: 2026-12-04
originalTitle: "Long-running work"
sourceUrl: "https://learn.chatgpt.com/docs/long-running-work"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 多智能体]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增 Persistent mode 整节（默认关闭，桌面应用设置中开启，GPT-6.3 Astra 的无穷按钮，/persistent 与 /goal 的关系，等待新输入、可视化迭代与引导等），另有 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面新增桌面应用的 **Persistent mode**：Codex 可在看到改进机会时持续迭代而无需等待新提示，但某些任务会消耗显著更多 token、可能更早达到用量上限；该模式默认关闭，需在 **Settings > General** 开启，随后模型选择器出现无穷按钮（∞），选择 GPT-6.3 Astra 并打开该按钮后选择器显示 **Persistent**，推理强度固定。与依赖轮次间提醒恢复未完成工作的原 `/goal` 流程相比，Persistent mode 可在同一轮中根据反馈继续推进；在支持的模型上 `/persistent` 和 `/goal` 都会开启 Persistent mode，仍需保留原有权限和审批策略。Persistent mode 还能让任务保持打开以等待新输入，应用显示 **Resting** 时不消耗模型 token，自行恢复后检查变化并行动；页面举例同一 Navier–Stokes 方程证明动画请求中 Persistent mode 用了约 25 分钟、Ultra mode 用了 7 分钟。其他内容仍包括其他模型上用 `/goal` 启动 Goal mode、目标写法的 Outcome/Constraints/Verification 三要素、暂停/恢复/编辑/清除目标、独立上下文与 worktrees，以及 **Prevent sleep while running**。

**保留理由**：新增 Persistent mode 的官方用法、与 `/goal` 的区别及成本提示，并保留长任务定义完成标准、权限和并行的完整说明。

---

长时间运行的工作

<ContentModeSwitch group="codex-surface" id="app">

## 使用 Persistent 模式

**Persistent 模式（Persistent mode）** 让 Codex 能够随着时间持续朝你的目标推进。当 Codex 看到有机会改进其工作时，它可以继续迭代，而无需等待另一个提示。

**在某些任务上，Persistent 模式可能消耗显著更多的 token。** 你可能会更早达到[用量上限](https://learn.chatgpt.com/docs/pricing?surface=app)。

### 快速上手

Persistent 模式默认关闭。在 ChatGPT 桌面应用中，前往 **Settings > General** 并开启 **Persistent mode**。这会在模型选择器中添加无穷按钮（∞）。

1. 回到你的聊天，打开提示框下方的模型选择器，然后选择 **GPT-6.3 Astra**。
2. 选择推理强度滑块旁边的无穷按钮。选择器会显示 **Persistent**。Persistent 模式启用期间，推理强度固定不变。
3. 描述你希望 Codex 完成的事情，然后发送你的提示。

> 插图：选择推理强度滑块旁边的无穷按钮，为 GPT-6.3 Astra 开启 Persistent 模式。

### 长时间运行的任务

当你希望 Codex 无需等待你启动每个阶段就能完成一项任务的多个阶段时，请使用 Persistent 模式。

你可以让 Codex 把一个 React Native 应用重建为两个原生应用，一个用 Kotlin 面向 Android，一个用 Swift 面向 iOS。Codex 可以以现有应用为参考，逐个功能地推进迁移。

#### `/persistent` 与 `/goal`

原有的 `/goal` 工作流程依赖轮次之间的提醒来恢复未完成的工作。在 Persistent 模式下，Codex 可以根据针对某个功能的反馈采取行动，并在同一轮中继续完成迁移的其余部分。

在支持的模型上，`/persistent` 和 `/goal` 都会开启 Persistent 模式。你可以继续输入 `/goal` 后跟你的请求。不存在需要单独管理的目标。

你通常的[权限与审批](https://learn.chatgpt.com/docs/sandboxing?surface=app)仍然适用。

### 等待新输入

Persistent 模式可以让任务保持打开，同时 Codex 等待新的输入。告诉 Codex 要检查什么、发生变化时该做什么，以及何时停止。

当应用显示 **Resting**（休息中）时，Codex 正在两次检查之间等待，不消耗任何模型 token。它会自行恢复，并消耗 token 检查变化并据此行动。

例如，在你审阅 [ChatGPT Space 中的页面](https://learn.chatgpt.com/docs/space/pages#comment-and-collaborate)时，Codex 可以检查新评论、进行你要求的修改，并在每个讨论串中回复。在评论之间，它会等待你的下一次修订，无需在聊天中发送新的提示。

> 插图：一位审阅者询问有哪些可用的导出格式。Codex 在草稿中列出 CSV 和 JSON，并在评论讨论串中回复。

### 针对视觉工作进行迭代

对于 3D 场景，你可以指定观看者应该看到什么，并把创意决策交给 Codex。改变摄像机角度可能会露出需要更多细节的区域。Codex 可以检查渲染结果，调整几何形状或光照，然后再次渲染场景以查看这些改动如何协同生效。

这些片段展示了同一个请求的两种结果：为一则关于 Navier–Stokes 方程的证明制作动画。Codex 在 Persistent 模式下花了约 25 分钟（左），在 Ultra 模式下花了 7 分钟（右）。

> 插图：同一证明的两段动画，左侧为 Persistent 模式，右侧为 Ultra 模式。

### 在 Codex 工作时引导它

Persistent 模式帮助 Codex 在较长的对话过程中始终专注于你的原始目标。当你[引导 Codex](https://learn.chatgpt.com/docs/prompting#steering-and-queuing)时，它可以纳入你的反馈，并在同一轮中回到未完成的工作。

如果你在 Codex 修复某个 bug 时询问它是什么原因导致的，Codex 可以解释它的发现，并继续修复工作，而无需等待另一个提示。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="web,cli,ide">

对于可能需要许多步骤的工作，给 ChatGPT 一个明确的结果、约束和完成标准。把相关工作放在同一个聊天中，这样
ChatGPT 可以使用相同的上下文来选择下一步，并决定工作何时完成。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

对于 ChatGPT 网页版中的长时间运行任务，考虑使用更高的推理强度设置。在你的提示中包含结果、
约束和审阅标准。

继续在同一个网页聊天中添加上下文、更改约束或
询问状态更新。当独立任务可以并行运行时，使用单独的聊天，并避免让两个任务对同一个已连接来源具有写入权限。
对于相关工作，把聊天和源文件放在同一个
[项目](https://learn.chatgpt.com/docs/projects)中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在交互式 Codex CLI 会话中，输入 `/goal` 来启动 Goal 模式。继续
同一个会话以引导工作或询问状态更新。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展的聊天中，输入 `/goal` 为当前打开的
工作区启动 Goal 模式。继续同一个聊天以在任务运行期间引导它。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

## 在其他模型上使用 Goal 模式

如果 Persistent 模式不可用，输入 `/goal` 来启动 Goal 模式（Goal mode）。
进度行让你可以在 ChatGPT 工作期间暂停、恢复、编辑或清除目标。

  

> 插图：ChatGPT 桌面应用中输入框上方的目标进度控件

</ContentModeSwitch>

<a id="start-a-goal"></a>
<a id="define-what-done-means"></a>
<a id="steer-a-running-goal"></a>
<a id="run-goals-in-parallel"></a>
<a id="related-docs"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 启动目标

在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中输入 `/goal`。
目标文本既成为第一个提示，也成为该任务的完成标准。

如果结果仍不明确，可以从 `/plan` 开始。让 ChatGPT 访谈你、
识别约束，并把结果整理成一个带有可衡量成功标准的目标。
然后用 `/goal` 启动细化后的目标。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

## 定义「完成」的含义

写一个能让 ChatGPT 自行验证进度的目标。在适用时包含以下三项：

| 目标要素     | 应包含的内容                                                               |
| ---------------- | ----------------------------------------------------------------------------- |
| **结果（Outcome）**      | 描述你想要的结果，而不仅仅是 ChatGPT 应执行的活动。   |
| **约束（Constraints）**  | 指明必需的工具、边界、兼容性需求，或应避免的做法。 |
| **验证（Verification）** | 添加能证明工作已完成的测试、测量或审阅标准。  |

例如：

```text
Migrate this codebase from JavaScript to TypeScript. Preserve existing behavior,
compile in strict mode without explicit `any` types, and make the full test suite pass.
```

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

## 引导正在运行的目标

在 Goal 模式下，使用输入框上方的进度行来暂停或恢复工作、
编辑目标或清除目标。你也可以在目标运行期间发送后续消息，
以添加上下文或调整约束。

当你想要状态回顾或解释而又不想打断主聊天时，请使用侧边聊天。
在预计会失去网络连接之前暂停目标，然后在你准备好让 ChatGPT 继续时恢复它。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

<a id="steer-a-running-task"></a>

## 引导正在运行的工作

继续在同一个聊天中添加上下文、调整约束，或
请求状态回顾。当另一个任务可以独立运行时，开始一个单独的聊天。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

## 引导正在运行的目标

在同一个交互式会话中发送后续消息，以添加上下文或
调整约束。当你希望 Codex 在继续之前总结进度时，请求一次状态回顾。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

## 引导正在运行的目标

继续在同一个 IDE 聊天中添加上下文、调整约束，或请求
状态回顾。在目标运行期间保持工作区可用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

启动目标并不会授予 ChatGPT 更广泛的访问权限。它保持相同的
[沙箱与审批策略](https://learn.chatgpt.com/docs/sandboxing)，并在
需要决策时暂停。借助[自动审批
审阅](https://learn.chatgpt.com/docs/sandboxing/auto-review)，单独的审阅者可以
评估符合条件的请求，而不会扩大这些边界。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 并行运行目标

每个聊天保留自己的上下文、消息、结果和目标。可以
并发运行多个聊天，但避免让两个聊天更改同一批文件。使用
[worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) 为并行的编码聊天提供各自独立的
检出。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

对于本地工作，在设置中开启 **Prevent sleep while running**，让你的 Mac
保持唤醒。使用 [Pets](https://learn.chatgpt.com/docs/pets?surface=app) 或 [系统
通知](https://learn.chatgpt.com/docs/notifications?surface=app)来查看聊天何时需要输入
或已可供审阅。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 相关文档

- [项目与聊天](https://learn.chatgpt.com/docs/projects)
- [Goal 模式与提示](https://learn.chatgpt.com/docs/prompting#goal-mode)
- [Git worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

## 相关文档

- [项目与聊天](https://learn.chatgpt.com/docs/projects)
- [计划任务](https://learn.chatgpt.com/docs/automations)
- [沙箱与权限](https://learn.chatgpt.com/docs/sandboxing)

</ContentModeSwitch>
