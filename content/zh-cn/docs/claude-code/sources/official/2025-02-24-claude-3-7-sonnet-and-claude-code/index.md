---
title: "Claude 3.7 Sonnet 与 Claude Code"
linkTitle: "3.7 Sonnet 与 Claude Code"
date: 2025-02-24
originalTitle: "Claude 3.7 Sonnet and Claude Code"
sourceUrl: "https://www.anthropic.com/news/claude-3-7-sonnet"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [发布, 模型, 产品形态, 实测评测]
products: [claude-code]
updatedAt: "2026-10-15"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：Anthropic 发布 Claude 3.7 Sonnet，称其为首个混合推理模型：既能近乎即时作答，也能进行可见的逐步扩展思考，API 用户可设定思考 token 预算，上限为 128K 输出 token。定价与前代相同，每百万输入 token 3 美元、输出 token 15 美元（含思考 token）。同时推出 Claude Code 的限量研究预览，这是一个命令行智能体编码工具，可搜索读取代码、编辑文件、编写并运行测试、向 GitHub 提交推送代码、使用命令行工具。内部早期测试中，Claude Code 一次完成了通常需要 45 分钟以上手工完成的任务。附录说明 SWE-bench Verified 使用最小脚手架，只给模型 bash 工具和基于字符串替换的文件编辑工具，加上 planning 工具；不加高算力脚手架得分 63.7%，加后为 70.3%（489 题子集）。

**保留理由**：这是 Claude Code 的首次公开亮相，给出其初始能力范围与定位（终端、研究预览），并披露了评测所用的最小工具集（bash 加字符串替换编辑）。
