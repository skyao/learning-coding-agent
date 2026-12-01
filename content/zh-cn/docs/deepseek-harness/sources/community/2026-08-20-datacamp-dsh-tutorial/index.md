---
title: "DeepSeek Harness 教程：搭建这个开源 agent"
linkTitle: "DataCamp 教程"
date: 2026-08-20
originalTitle: "DeepSeek Harness Tutorial: Set Up the Open-Source Agent"
sourceUrl: "https://www.datacamp.com/tutorial/deepseek-harness"
author: "Abid Ali Awan"
publisher: "DataCamp（教程）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 产品形态]
products: [deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261122054036id_/https://www.datacamp.com/tutorial/deepseek-harness"
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-08-20T13:15:00Z）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-22 05:40:36（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：在线教育平台 DataCamp 的教程，作者实际安装并使用 dsh 做编码与网页搜索任务，文末写了使用中遇到的问题并与 Pi、OpenCode 比较。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照，用 extract.py 抽取；删去课程推广块、作者卡片与分类标签，FAQ 问题后的折叠符号「⌄」删去；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：教程作者安装 dsh（版本 0.1.0-rc.7，Node.js 22.19 或更新版本为推荐），用 DeepSeek 模型和内置网页搜索，并通过 ModLens 插件与 Gemini 做图像理解，再用 `dsh web` 启动 Web UI（默认端口 3080）。依次测试了编码（Python 命令行计算器）、网页搜索、视觉和第三方模型（Kimi-K3）。文中写到 DeepSeek 的聊天模型在 Harness 中只支持文本，ModLens 作为桥接，添加 `modlens_read_image` 工具和 `(modlens vision)` 模型选项。文章称发布时仓库超过 160,000 star、18,000 fork。作者在结语中写道，他仍偏好 Pi Coding Agent 和 OpenCode，使用中 agent 有时无声停止、需输入 `continue`，插件安装配置较难、文档帮助不大。

**保留理由**：提供 Web UI 的完整上手流程，以及通过社区插件 ModLens 给文本模型加视觉的做法，这两点在已收资料里没有。另有作者使用后的主观感受与 Pi、OpenCode 的比较。
