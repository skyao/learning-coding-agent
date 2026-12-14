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
collectedAt: 2026-12-04
tags: [Agent 循环, 多智能体]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：对多步骤任务，应给出明确结果、约束和完成标准，并把相关工作放在同一对话里。在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中输入 `/goal` 启动 Goal mode，目标文本既是首条提示也是完成标准；目标写法包含 Outcome、Constraints、Verification 三要素，并给出 JavaScript 迁移到 TypeScript 的示例。桌面应用的进度行可暂停、恢复、编辑或清除目标；启动目标不会扩大权限，仍受沙箱与审批策略约束。并行对话各有独立上下文，应避免两个对话改同一批文件，可用 worktrees 隔离，本地长时间任务可开启 **Prevent sleep while running**。

**保留理由**：Goal mode 的官方用法说明，提供长任务如何定义完成标准、控制与并行的做法，是其他篇没有的。

---

长时运行的工作

对于可能需要很多步骤的工作，给 ChatGPT 一个明确的结果、约束
和完成定义。把相关工作保持在同一个聊天中，这样
ChatGPT 可以用同一份上下文来选择下一步，并判断
工作何时完成。

<ContentModeSwitch group="codex-surface" id="app">

在 ChatGPT 桌面应用中，输入 `/goal` 启动目标模式（Goal mode）。进度行
让你在 ChatGPT 工作时暂停、恢复、编辑或清除目标。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

对于 ChatGPT 网页版中托管的长时运行工作，使用 ChatGPT Work，并把
结果、约束和评审标准直接写进你的提示词。

在同一个网页聊天中继续，以添加上下文、更改约束或
询问状态更新。当独立任务可以并行运行时，使用分开的聊天，
并避免让两个任务对同一个连接来源有写入权限。
对于相关工作，把聊天和源文件放在同一个
[项目](https://learn.chatgpt.com/docs/projects)中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在交互式 Codex CLI 会话中，输入 `/goal` 启动目标模式。继续
同一会话以引导工作或询问状态更新。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展的聊天中，输入 `/goal` 为打开的工作区启动目标模式。
在同一聊天中继续，以在任务运行时引导它。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

  

> 图示：ChatGPT 桌面应用中输入框上方的目标进度控件

</ContentModeSwitch>

<a id="start-a-goal"></a>
<a id="define-what-done-means"></a>
<a id="steer-a-running-goal"></a>
<a id="run-goals-in-parallel"></a>
<a id="related-docs"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 启动一个目标

在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中输入 `/goal`。目标文本
同时成为该任务的第一个提示词和完成标准。

如果结果仍不清晰，从 `/plan` 开始。让 ChatGPT 采访你、
梳理约束，并把结果变成一个带可衡量成功标准的目标。然后用 `/goal` 启动完善后的目标。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

## 定义「完成」意味着什么

写一个能让 ChatGPT 自行验证进度的目标。适用时包含三样东西：

| 目标要素     | 应包含的内容                                                               |
| ---------------- | ----------------------------------------------------------------------------- |
| **结果**      | 描述你想要的结果，而不仅是 ChatGPT 应执行的活动。   |
| **约束**  | 指明必需的工具、边界、兼容性需求，或要避免的做法。 |
| **验证** | 加入能证明工作已完成的测试、度量或评审标准。  |

例如：

```text
Migrate this codebase from JavaScript to TypeScript. Preserve existing behavior,
compile in strict mode without explicit `any` types, and make the full test suite pass.
```

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

## 引导运行中的目标

在 ChatGPT 桌面应用中，目标进度行出现在输入框上方。用它来
暂停或恢复工作、编辑目标或清除目标。你也可以在目标运行时发送后续
消息，以添加上下文或调整约束。

当你想在不打断主聊天的情况下获得状态回顾或解释时，使用侧边聊天。
在预计会断网之前暂停目标，准备好让 ChatGPT 继续时再恢复。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

<a id="steer-a-running-task"></a>

## 引导运行中的工作

在同一个聊天中继续，以添加上下文、调整约束或
询问状态回顾。当另一个任务可以独立运行时，启动单独的聊天。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

## 引导运行中的目标

在同一个交互式会话中发送后续消息，以添加上下文或
调整约束。当你希望 Codex 在继续之前总结进度时，询问状态回顾。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

## 引导运行中的目标

在同一个 IDE 聊天中继续，以添加上下文、调整约束或询问
状态回顾。目标运行时保持工作区可用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

启动目标不会给 ChatGPT 更大的访问权限。它保持相同的
[沙箱与审批策略](https://learn.chatgpt.com/docs/sandboxing)，并在
需要决定时暂停。借助[自动审批
评审](https://learn.chatgpt.com/docs/sandboxing/auto-review)，单独的评审者可以
在不扩大这些边界的情况下评估符合条件的请求。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 并行运行多个目标

每个聊天保持自己的上下文、消息、结果和目标。并发运行聊天，
但避免让两个聊天改动同一批文件。使用
[worktree](https://learn.chatgpt.com/docs/environments/git-worktrees)为并行的编码聊天提供各自独立的
检出。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

对于本地工作，在设置中开启 **Prevent sleep while running**，让你的 Mac
保持唤醒。使用 [Pets](https://learn.chatgpt.com/docs/pets?surface=app) 或[系统
通知](https://learn.chatgpt.com/docs/notifications?surface=app)来了解聊天何时需要输入
或已可评审。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 相关文档

- [项目与聊天](https://learn.chatgpt.com/docs/projects)
- [目标模式与提示](https://learn.chatgpt.com/docs/prompting#goal-mode)
- [Git worktree](https://learn.chatgpt.com/docs/environments/git-worktrees)

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

## 相关文档

- [项目与聊天](https://learn.chatgpt.com/docs/projects)
- [定时任务](https://learn.chatgpt.com/docs/automations)
- [沙箱与权限](https://learn.chatgpt.com/docs/sandboxing)

</ContentModeSwitch>
