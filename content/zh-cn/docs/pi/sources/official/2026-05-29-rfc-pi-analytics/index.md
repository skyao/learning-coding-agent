---
title: "RFC 0038：Pi 的数据统计"
linkTitle: "RFC：数据统计"
date: 2026-05-29
originalTitle: "Pi Analytics"
sourceUrl: "https://rfc.earendil.com/0038/"
author: "Armin Ronacher"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [安全]
products: [pi]
dateNote: "date 取 RFC 页面的 Created 日期；收集时状态为 discussion（讨论中）。"
---

{{< source-info >}}

**收录说明**：Earendil 公开 RFC 站点的第 0038 号 RFC。直接下载网页，用 extract.py 抽取；删去页面顶部的状态与标签导航、标题后的锚点符号和页尾重复的目录。原文存为 original.md。待翻译。

**内容摘要**：RFC 0038 取代 RFC 0019，提出 Pi 数据统计的统一策略。默认只有更新检查产生的匿名请求，user agent 含 Pi 版本、CPU 架构和平台。自愿开启的用户会在 `settings.json` 中保存唯一跟踪 ID，更新检查带上该 ID，并向 pi.dev 发送实验事件（如各模型的 edit 工具成败、网络错误、WebSocket 降级为 SSE、上下文长度）。实验清单可在 `/privacy` 命令和源码中的单个文件里查看，也可在 `/settings` 中随时关闭；今后模型数据库更新会采用同样的匿名请求统计（见 RFC 0039）。

**保留理由**：说明 Pi 收集哪些数据、如何征得同意，是同批资料中唯一讲遥测与隐私边界的一篇。可对照官网和公告中关于用户规模的说法。
