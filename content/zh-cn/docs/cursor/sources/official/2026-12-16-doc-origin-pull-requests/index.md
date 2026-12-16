---
title: "Origin 的 Pull Request 功能"
linkTitle: "Origin PR"
date: 2026-12-16
originalTitle: "Pull requests"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/pull-requests"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 Origin 网页的仓库中打开 Pull Requests 标签页可查看开放的 PR，点开后可查看活动、提交、检查与改动文件。每个 PR 有 Activity、Commits、Checks、Changes 四个标签页，支持请求审阅、发表评论、逐行评论以及在审查和 CI 满足后合并，Origin 会标出合并冲突。仓库规则要求审阅时，有写权限者提交的 Request Changes 会阻止合并，直到该审阅者批准或有写权限者驳回该审阅。镜像自 GitHub 的仓库在该标签页显示 GitHub PR，可在 Agents Window 中审阅，GitHub 仍是事实来源，`origin/...` 分支只留在 Origin、不能作为 GitHub PR 的 head。直接在 Origin 创建的仓库上开的 PR 留在 Origin，不会镜像到别处。

**保留理由**：说明 Origin PR 页面的标签页、审阅和合并规则，以及镜像仓库与 Origin 自建仓库在 PR 归属上的边界。

---

拉取请求（Pull requests）

> [!NOTE]
>
> Origin 目前处于早期 beta 版。你可以创建仓库、使用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并拉取请求，并与你的 Grok Build 团队共享。

在 [Origin 网页版](https://cursor.com/codebase)中打开一个仓库，选择 **拉取请求（Pull Requests）** 标签页查看开放的拉取请求，并打开其中一个进行审查。

## 拉取请求列表

**拉取请求** 标签页列出该仓库的拉取请求。打开一行可审查活动、提交、检查和改动的文件。

## 打开拉取请求

把分支推送到 Origin，然后针对基础分支打开拉取请求：

```bash
git checkout -b my-change
git push -u origin my-change
```

分支到达 Origin 后，在仓库的 **Code** 标签页中使用创建拉取请求的流程。Grok Build 云智能体（cloud agents）也可以作为任务的一部分打开拉取请求。在[从 GitHub 镜像的仓库](https://docs.grok.com/build/agents-window/origin/mirror-github)上，这些 agent 打开的是 GitHub 拉取请求。

## 拉取请求页面

从列表中打开一个拉取请求进行审查。每个拉取请求有四个标签页：

* **活动（Activity）**：按顺序显示打开、评论、审查、状态变更及其他活动
* **提交（Commits）**：拉取请求中的提交；打开一个可查看其 diff
* **检查（Checks）**：该分支的检查运行和状态；结果以针对头部提交（head commit）的检查报告形式出现
* **更改（Changes）**：文件 diff；可在 diff 中对行评论并留下审查意见，或切换到**导览（Tour）**，使用 [Code Tours](https://docs.grok.com/build/agents-window/origin/code-tours) 获得引导式讲解

除了这些标签页，你还可以请求审阅者、留下审查意见、对拉取请求或单个行发表评论，并在审查和 CI 满足后合并。Origin 会标出合并冲突，以便你在合并前解决。

当仓库的[规则](https://docs.grok.com/build/agents-window/origin/settings#rules-and-protections)要求审查时，有写权限者给出的**请求更改（Request Changes）**审查会阻止合并。要解除阻止，该审阅者需要批准，或有写权限者驳回该审查。

## 从 GitHub 镜像的仓库

在[从 GitHub 镜像](https://docs.grok.com/build/agents-window/origin/mirror-github)的仓库上，**拉取请求** 标签页显示 GitHub 拉取请求。你可以在 Agents Window 中审查它们。GitHub 仍是事实来源。

附着在镜像仓库上的云智能体会打开 GitHub 拉取请求。

名为 `origin/...` 的分支会留在 Origin 上，以便你在 GitHub 不可用时继续工作。它们不是 GitHub 拉取请求的 head。请使用 `origin push local` 推送它们。见[forge-local 分支](https://docs.grok.com/build/agents-window/origin/git#forge-local-branches-on-mirrored-repos)。

在直接在 Origin 上创建的仓库中打开的拉取请求会留在 Origin 上。它们不会镜像到任何地方。
