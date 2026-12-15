---
title: "Grok Build 推出 Agent Dashboard"
linkTitle: "Agent Dashboard"
date: 2026-06-15
originalTitle: "Agent Dashboard in Grok Build"
sourceUrl: "https://grok.com/news/agent-dashboard"
reprintUrl: "https://web.archive.org/web/20261209214748/https://grok.com/news/agent-dashboard"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 多智能体, 协作流程]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:47:48 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:47:48 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去页面中脚本渲染的仪表盘界面演示与文末的安装引导。

**内容摘要**：Agent Dashboard 把所有 Grok Build 会话集中在一个屏幕，可查看每个会话在做什么、并行运行，并只在需要输入时介入。可从 shell 运行 `grok dashboard`，或在任意会话内用 `/dashboard`（`Ctrl+\`）打开。仪表盘按状态排序，等待输入的内容置顶，并显示每个会话正在做什么及持续时长；按 `Ctrl+S` 可按工作目录分组，子智能体归到启动它们的会话下。选中一行可预览最新输出并直接回复，空闲会话立即发送，活跃会话则把消息排队到当前轮结束；会话请求批准或提问时选项会内联显示。底部输入框可启动新会话，`Enter` 发送并留在仪表盘，`Shift+Enter` 发送并打开会话，发送前可设置模型、以 plan mode 启动或允许会话自行批准编辑；也可打开任意会话接管完整对话并在会话间切换，关闭仪表盘后所有会话继续运行。

**保留理由**：说明仪表盘的打开方式、状态分组、预览回复、新建会话和快捷键等交互细节。

---

Agent Dashboard 会把每个 Grok Build 会话放在同一个屏幕上。你可以查看每个会话正在做什么、并行运行它们，并且只在需要输入时才介入。

在 shell 中运行 `grok dashboard`，或在任意会话内运行 `/dashboard`（`Ctrl+\`）。

## [一览所有会话](#see-every-session-at-a-glance)

仪表盘按状态对会话排序，任何等待输入的内容都会被拉到最上面，这样你可以先处理阻碍项，让其余会话继续运行。快速扫一眼就能看到每个会话正在做什么以及持续了多久，你不必打开任何会话也能保持对全局的了解。

会话分散在多个仓库？用 `Ctrl+S` 按工作目录分组。子智能体（subagent）会归到启动它们的会话下，因此列表展示的是你派发的工作，而不是其下的扇出。

## [预览并回复](#peek-and-reply)

选中一行即可在不离开仪表盘的情况下预览其最新输出，然后直接在那里回复。空闲会话会立即发送；活跃会话则会把你的消息排队，等当前回合结束后再发送。

当某个会话请求批准或提出问题时，其选项会内联显示。用方向键或数字键作答即可继续。包含多个部分的问题会逐条出现。

## [派发新会话](#dispatch-new-sessions)

底部的输入框用于启动新会话。`Enter` 会派发会话并让你留在仪表盘；`Shift+Enter` 会派发并立即打开该会话。发送前可以设置模型、以 plan mode 启动，或允许会话自行批准其编辑。

## [接管任意会话](#take-over-any-session)

打开任意会话即可接管其完整对话。无需返回列表即可切换到下一个或上一个会话，完成后回到仪表盘。关闭仪表盘会让所有会话继续运行，重新打开时它们都还在。

## [开始使用](#get-started)

Agent Dashboard 随 Grok Build 提供。用一条命令安装后，即可运行 `grok dashboard`，或在任何已经打开的会话中运行 `/dashboard`。
