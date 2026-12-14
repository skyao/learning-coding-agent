---
title: "Cursor 3：面向 agent 的统一工作区"
linkTitle: "Cursor 3 新界面"
date: 2026-04-02
originalTitle: "Meet the new Cursor"
sourceUrl: "https://cursor.com/blog/cursor-3"
author: "Michael Truell"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [发布, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该页的产品演示为 Mux 视频播放器，抽取后写成视频占位行并保留播放地址，没有可下载的图片。

**内容摘要**：文章发布 Cursor 3，一个围绕 agent 从零构建的统一工作区，而不是在 VS Code 分支上继续加功能。新界面天然支持多仓库，本地与云 agent 都列在侧栏，包括从移动端、Web、桌面、Slack、GitHub 和 Linear 发起的会话；云 agent 的演示与截图体验也接入了桌面应用。本地与云之间可快速搬移会话：需要自己改和测时把云会话拉到本地，想让任务在离线或合上笔记本后继续时把本地会话推到云。界面另提供新的 diff 视图用于编辑、审阅、暂存、提交和管理 PR，同时保留文件浏览与完整 LSP 跳转、内置浏览器和市场插件。文中把 Composer 2 称为自家前沿编码模型、使用额度高，并说明按 `Cmd+Shift+P -> Agents Window` 可试用。

**保留理由**：Cursor 3 新界面的官方定位与功能清单，记录了产品从 IDE 转向 agent 工作区的节点，以及本地/云会话互转的具体交互。
