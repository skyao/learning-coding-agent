---
title: "Agents Window 概览"
linkTitle: "Agents Window"
date: 2026-12-16
originalTitle: "Agents Window"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/agents-window"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 多智能体, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agents Window 是 Grok Build 的 agent-first 界面，提供一个工作空间跨仓库和环境（本机、云端和远程 SSH 主机）使用智能体，并可随时切回编辑器或同时打开两者。在编辑器中按 `Cmd+Shift+P` / `Ctrl+Shift+P` 运行 **Open Agents Window** 打开，运行 **Open IDE** 返回编辑器；在窗口内也可用 `Cmd+P` / `Ctrl+P` 查找文件或用 `Cmd+Shift+F` / `Ctrl+Shift+F` 搜索所有文件。该窗口独有的能力包括多工作区、Diff 视图、并行云端智能体、本地与云端交接、通过 `/in-cloud` 派发云端子智能体或对 PR 使用 `/autopilot`，以及用 worktree 在隔离的 Git 检出中运行智能体。文档说明默认所有用户（包括 Enterprise 团队成员）都拥有 Agents Window。

**保留理由**：记录了 Agents Window 的定位、打开与返回方式，以及多工作区、并行智能体、云端交接和 worktree 等产品形态差异。

---

Agents Window（智能体窗口）

Agents Window 是 Grok Build 的 agent-first（智能体优先）界面。它提供一个工作空间，让你跨仓库和环境（包括你的机器、云端和远程 SSH 主机）使用智能体构建。它把并行智能体与开发环境的深度和控制力结合在一起。

你可以随时切回编辑器，也可以同时保持两者打开。

\[图：Agents Window：侧边栏列出仓库及其智能体，其中一个智能体的线程展示它接收请求、阅读、编辑并逐步测试，然后交回它更改过的文件供审查，同时另一个智能体在云端完成工作。]

## 打开 Agents Window

在编辑器中按 `Cmd+Shift+P` / `Ctrl+Shift+P`，运行 **Open Agents Window**（打开 Agents Window）。

\[图：编辑器中打开命令面板：已输入 Open，Open Agents Window 在匹配项中排在第一位。]

## 切回编辑器

要返回编辑器，按 `Cmd+Shift+P` / `Ctrl+Shift+P`，运行 **Open IDE**（打开 IDE）。当前工作区会在编辑器中打开。

\[图：Agents Window 中，命令面板在某个智能体的线程上方打开，并找到 Open IDE。]

要在不离开 Agents Window 的情况下查看或编辑文件，按 `Cmd+P` / `Ctrl+P` 查找文件，或按 `Cmd+Shift+F` / `Ctrl+Shift+F` 搜索所有文件。

\[图：Agents Window 中，currency.ts 在编辑器面板中打开，Cmd+P 正在查找与 invoice 匹配的文件。]

## 只有 Agents Window 才有的功能

* **多工作区（Multi-workspace）：** 在一个地方跨所有项目使用智能体。
* **Diff 视图（Diffs view）：** 不离开应用即可审查和提交更改，并管理 pull request。
* **并行智能体（Parallel agents）：** 在云端运行许多智能体，并从手机、Web、Slack、GitHub 和 Linear 关注它们。
* **本地与云端交接（Local and cloud handoff）：** 把智能体从云端移到你的机器上快速迭代，再移回云端让它自行继续工作。
* **云子智能体（Cloud subagents）：** 用 `/in-cloud` 把任务交给[云子智能体（cloud subagent）](https://docs.grok.com/build/agents-window/subagents#cloud-subagents)，或对 pull request 使用 `/autopilot`。长时间运行的工作随后会在自己的 VM 和分支上运行，同时你继续在本地工作。
* **工作树（Worktrees）：** [在隔离的 Git 检出（checkout）中运行智能体](https://docs.grok.com/build/agents-window/configuration/worktrees)，让每项任务都有各自的文件和改动。

## 在 Agents Window 和编辑器之间选择

使用 Agents Window 并行运行和管理许多智能体。如果大部分代码由智能体编写，它会把你提升到更高的抽象层次。

需要经典 IDE 时使用编辑器，它支持 VS Code 扩展，并可通过灵活的分屏一次显示多个文件。

两者都继续得到支持，你可以随时在它们之间切换。

## 可用性

默认情况下每位用户都有 Agents Window，包括 Enterprise 团队的成员。
