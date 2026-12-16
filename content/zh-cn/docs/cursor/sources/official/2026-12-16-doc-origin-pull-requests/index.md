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
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 Origin 网页的仓库中打开 Pull Requests 标签页可查看开放的 PR，点开后可查看活动、提交、检查与改动文件。每个 PR 有 Activity、Commits、Checks、Changes 四个标签页，支持请求审阅、发表评论、逐行评论以及在审查和 CI 满足后合并，Origin 会标出合并冲突。仓库规则要求审阅时，有写权限者提交的 Request Changes 会阻止合并，直到该审阅者批准或有写权限者驳回该审阅。镜像自 GitHub 的仓库在该标签页显示 GitHub PR，可在 Agents Window 中审阅，GitHub 仍是事实来源，`origin/...` 分支只留在 Origin、不能作为 GitHub PR 的 head。直接在 Origin 创建的仓库上开的 PR 留在 Origin，不会镜像到别处。

**保留理由**：说明 Origin PR 页面的标签页、审阅和合并规则，以及镜像仓库与 Origin 自建仓库在 PR 归属上的边界。
