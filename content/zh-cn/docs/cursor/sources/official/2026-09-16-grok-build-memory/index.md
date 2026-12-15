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
translation: 待翻译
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
