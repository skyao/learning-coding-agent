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
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 多智能体, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agents Window 是 Grok Build 的 agent-first 界面，提供一个工作空间跨仓库和环境（本机、云端和远程 SSH 主机）使用智能体，并可随时切回编辑器或同时打开两者。在编辑器中按 `Cmd+Shift+P` / `Ctrl+Shift+P` 运行 **Open Agents Window** 打开，运行 **Open IDE** 返回编辑器；在窗口内也可用 `Cmd+P` / `Ctrl+P` 查找文件或用 `Cmd+Shift+F` / `Ctrl+Shift+F` 搜索所有文件。该窗口独有的能力包括多工作区、Diff 视图、并行云端智能体、本地与云端交接、通过 `/in-cloud` 派发云端子智能体或对 PR 使用 `/autopilot`，以及用 worktree 在隔离的 Git 检出中运行智能体。文档说明默认所有用户（包括 Enterprise 团队成员）都拥有 Agents Window。

**保留理由**：记录了 Agents Window 的定位、打开与返回方式，以及多工作区、并行智能体、云端交接和 worktree 等产品形态差异。
