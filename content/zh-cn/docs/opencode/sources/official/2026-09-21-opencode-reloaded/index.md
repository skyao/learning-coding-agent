---
title: "OpenCode Reloaded：热重载与插件的状态变换"
linkTitle: "Reloaded 热重载"
date: 2026-09-21
originalTitle: "OpenCode Reloaded"
sourceUrl: "https://anoma.ly/notes/opencode-reloaded/"
altUrls: []
publisher: "Anomaly"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：取自 Anomaly 团队官方笔记站 anoma.ly 的正文。该页把文字拆成逐词 span 排版，用脚本按词还原为文本，行内链接保留；正文中的示意图与代码块的文件名标签未保留。

**内容摘要**：文章讲 OpenCode 2 让配置修改、MCP server 接入、插件编写的变化立即在所有会话生效，无需退出、输入 `/reload` 或新开会话，也不破坏缓存。先展示反例：插件直接原地改共享 model catalog 时，models.dev 插件每小时刷新会覆盖 provider-policy 插件的禁用；改用 `catalog.updated` 事件重放后，limits 插件每次重建都把模型输出上限再减半，128K 会变成 64K 甚至四分之一。解决办法是插件通过 `ctx.catalog.transform` 注册变换函数，OpenCode 按顺序把空 catalog 依次穿过这些函数，每次重建都从空开始、每个变换只运行一次。catalog 只是 State 抽象的一个实例，skills、commands、agents、tools、MCP servers、formatters 都建立在 State 上（`transform` 注册变换、`reload` 从零重建）；插件文件被创建、编辑、删除时由内置插件监听文件系统，编辑视为先删除再重跑，受影响的 State 重建，所有会话看到结果。

**保留理由**：完整给出「注册并回放变换函数」的 State 设计，以及它如何消除插件间覆盖和重复执行，是理解扩展机制、配置可重放性与热重载实现的一手材料。

---
