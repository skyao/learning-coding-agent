---
title: "Grok Build 记忆功能上线"
linkTitle: "记忆功能"
date: 2026-09-16
originalTitle: "Memory in Grok Build"
sourceUrl: "https://grok.com/news/grok-build-memory"
reprintUrl: "https://web.archive.org/web/20261209214703/https://grok.com/news/grok-build-memory"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:47:03 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:47:03 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去页面中脚本渲染的终端与记忆浏览器界面演示及文末的安装引导。

**内容摘要**：Grok Build 推出记忆功能，会在工作过程中记录约定、决策和项目事实，后续会话在改动相关代码前先读取这些笔记。记忆保存团队编写和审查代码的方式、决策及其理由，以及子系统位置、运行测试套件的命令等项目长期事实，排除任务状态、临时结论、密钥以及仓库或文档已覆盖的内容；笔记按项目保存，另有适用于所有项目的全局集合。捕获在每轮结束后于后台运行，不阻塞会话，笔记以 markdown 保存，`/dream` 会把近期笔记整理成按主题划分的文件并也会在后台定期运行。`/memory` 打开按范围分组的只读浏览器和预览，当前对话中的指令优先于笔记。记忆适用于新会话，需运行 `/new` 或启动新的 `grok`，首个完成轮次后开始记录。

**保留理由**：说明记忆的捕获范围、后台写入与保存格式、浏览与整理命令及生效范围。

---

Grok Build 现已具备记忆功能

Grok Build 现在有了记忆功能。在你工作的过程中，它会记录出现的约定、决策和项目事实，之后的会话在改动相关代码之前会读取这些笔记。你使用 Grok Build 越多，它就变得越好。

## [它记住什么](#what-it-remembers)

记忆保存的是最有可能在后续会话中重要的细节：团队如何编写和评审代码、决策及其背后的理由，以及关于项目的长期事实，从某个子系统位于何处到哪个命令运行测试套件。任务状态、暂定结论、密钥，以及仓库或其文档已经涵盖的任何内容都会被排除在外。

笔记按项目保存，另有一套适用于所有地方的偏好的全局集合。

## [在后台写入](#written-in-the-background)

捕获在每轮对话完成后运行，绝不会阻塞会话。Grok 会审阅已完成的轮次，把任何值得保留的内容写成 markdown 笔记，然后继续。随着时间推移，`/dream` 会把这些笔记归入主题文件，每个主题一个文件，因此每个项目最终会有一小组有条理的参考资料。

当你回到某个项目时，Grok 会读取覆盖它即将处理的领域的主题。当前对话中的指令优先于笔记中的任何内容。

## [浏览记忆](#browsing-memory)

`/memory` 打开一个只读浏览器，列出所有记忆文件，按范围分组，并带有选中文件的预览。这是查看某个会话产生了什么的最快方式，也是在笔记有误时找到要编辑的文件的最快方式。

## [新命令](#new-commands)

- `/memory` 打开上面的浏览器。
- `/dream` 把近期笔记整理成主题文件，例如 `topics/testing.md`。Dream 也会在后台定期自行运行。

## [可用性](#availability)

记忆功能现在在 Grok Build 中可用。它适用于新会话：运行 `/new` 或启动一个新的 `grok`，笔记会在第一个完成的轮次之后开始记录。
