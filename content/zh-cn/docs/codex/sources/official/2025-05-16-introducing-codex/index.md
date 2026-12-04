---
title: "推出 Codex"
linkTitle: "推出 Codex"
date: 2025-05-16
originalTitle: "Introducing Codex"
sourceUrl: "https://openai.com/index/introducing-codex/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [发布, 产品形态, 运行环境, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。页首与正文开头重复出现的「This launch post is outdated」提示只保留一处；页面内嵌的 4 个 Vimeo 视频只在页面数据中，补为占位行，其中 3 个用例视频放在「Early use cases」一节末尾，位置是推断的；「Livestream replay」一节的直播回放嵌入未能从静态页面取得。待翻译。

**内容摘要**：Codex 以研究预览形式发布，是基于 codex-1（针对软件工程优化的 OpenAI o3 版本）的云端软件工程 agent，可并行处理多项任务，每个任务运行在预装了代码仓库的独立云沙箱中。任务通常耗时 1 到 30 分钟，完成后在环境中提交改动，并以终端日志和测试输出的引用作为可验证证据；agent 可由仓库内的 AGENTS.md 引导。启动时执行期间禁用互联网访问，同时发布了针对 Codex CLI 的 codex-mini-latest（o4-mini 版本），定价为每百万输入 token 1.50 美元、输出 token 6 美元，提示缓存折扣 75%。首批向 ChatGPT Pro、Enterprise、Business 用户推出，Plus 和 Edu 随后；文末附有 codex-1 的系统提示词。

**保留理由**：Codex 云端 agent 首次发布的一手公告，给出 codex-1、沙箱执行、AGENTS.md、早期限制与后续路线的原始表述，并附 codex-1 完整系统消息，是其他篇都无法替代的起点证据。
