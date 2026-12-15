---
title: "Canvas 画布"
linkTitle: "Canvas 画布"
date: 2026-12-15
originalTitle: "Canvases"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/canvas"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Canvases 让 Grok Build 在聊天旁创建可重开、编辑和迭代的交互式产物，以分区、统计和表格布局展示，替代冗长的 Markdown 表格或代码块；Cloud agents 也能构建 canvas。创建后 Grok Build 会在聊天中插入引用并保存到 workspace 的 canvas 列表，可从响应末尾卡片、命令面板的 Open Canvas 或 Agents Window 新标签菜单打开。用工具栏 Publish 可发布或刷新只读分享快照链接；共享功能在付费计划（Premium 及以上、Teams、Enterprise 以及旧版 Pro、Pro+、Ultra）可用，需属于团队且隐私模式允许数据存储（Legacy Privacy Mode 会阻止），团队管理员可在团队设置中关闭。常见 canvas 工作流可打包为 skill，通常包含触发描述、布局说明、数据源与查询以及格式规则。

**保留理由**：说明 canvas 的生成与打开入口、分享的付费套餐和隐私模式前提、团队管理员开关，以及 canvas skill 的组成。

---

画布（Canvases）

画布（Canvases）让 Grok Build 创建在聊天旁边渲染的交互式产物。你不再需要滚动查看冗长的 Markdown 表格或代码块，而是得到一个独立视图，按分区、统计和表格布局，可以重新打开、编辑并继续迭代。

向智能体要求仪表板、分析、审计或报告，当画布更合适时，Grok Build 会在画布中打开结果。[Cloud agents](https://docs.grok.com/build/agents-window/cloud-agent) 也可以在其工作中构建画布。

## 工作原理

1. Grok Build 判断你的任务适合可视化或交互式视图，或者你直接要求一个。
2. Grok Build 构建画布，并在你的聊天中插入对它的引用。
3. 你审查渲染后的视图、切换到源码进行调整，或要求 Grok Build 修改它。
4. Grok Build 保存画布，以便你之后用新数据重新打开并重新运行它。

每个画布都会出现在你工作区的画布列表中，因此你可以跳回过去的画布而无需重新运行它们。

## 打开画布

* **从 Grok Build 中**：当 Grok Build 创建画布时，响应末尾会出现一张卡片。点击它即可打开。
* **命令面板**：从命令面板运行 **Open Canvas**，它列在 View 下。
* **Agents Window**：直接从 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window) 的新标签菜单打开画布标签页。

## 分享画布

分享画布会给队友一个指向该视图实时快照的链接：相同的布局、图表和表格，无需重新运行智能体或翻找聊天历史。使用画布工具栏中的 **Publish** 发布或刷新分享，然后从工具栏复制链接并发送给需要的队友。你团队中的任何人都可以在浏览器中打开该链接，具有只读访问权限。

[仪表板](https://grok.com/dashboard/shared-resources)上的 **Shared Canvases** 页面列出你自己发布的画布，因此你可以重新打开、复制或删除自己的分享。它不会列出队友发布的画布。要打开队友的画布，请向他们索取分享链接。

共享画布在付费计划上可用（Premium 及以上、Teams、Enterprise 以及旧版 Pro、Pro+ 和 Ultra）。免费账号无法创建分享。因为只有你团队的成员才能打开分享，你需要在某个团队中；属于个人付费计划但同时属于某个团队的成员也可以分享。分享还要求隐私模式允许数据存储（Legacy Privacy Mode 会阻止它）。

团队管理员可以从[团队设置](https://grok.com/dashboard/workspace-settings?section=sharing)的 **Shared Canvases** 下为组织关闭共享画布。

## 迭代画布

画布的设计便于细化调整。

* 如果布局不对，告诉 Grok Build 要改什么，而不是手动编辑。
* 如果数字看起来过时或不准确，请 Grok Build 重新运行底层查询或展示其过程。
* 对于较大的返工，请回退并带上更多细节重新提示 Grok Build。这通常比用多个小后续提示逐步推动更快。
* 对于小的调整，你也可以手动编辑源代码。

## 打包到技能中

常见的画布工作流可以打包为[技能（skills）](https://docs.grok.com/build/agents-window/skills)，让 Grok Build 在每次你要求时生成一致的布局。

画布技能通常包括：

* **触发描述**，让 Grok Build 知道何时使用它，例如 "quarterly revenue report" 或 "dependency audit"。
* **布局说明**，定义画布应包含的分区、统计和表格。
* **数据源和查询**，Grok Build 应运行它们来填充视图，例如 SQL 查询、API 调用或 shell 命令。
* **格式规则**，例如单位、日期范围或排序顺序。

技能就绪后，简短的提示词就足以用新数据重新生成画布，并且每个使用该技能的队友都会得到相同的输出形状。

## 相关

* [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)
* [技能](https://docs.grok.com/build/agents-window/skills)
* [提示（Prompting）](https://docs.grok.com/build/agents-window/agent/prompting)
