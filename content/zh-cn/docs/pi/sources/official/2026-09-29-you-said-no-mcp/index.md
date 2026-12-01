---
title: "「你们说过不做 MCP！」"
linkTitle: "为何加入 MCP"
date: 2026-09-29
originalTitle: "“You Said No MCP!”"
sourceUrl: "https://earendil.com/posts/you-said-no-mcp/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。待翻译。

**内容摘要**：文章回应「Pi 不做 MCP」的旧说法，称 MCP 此前以扩展形式存在，现在进入核心是重新思考的结果，且相关改动本身有用，同样让 Jev 更容易在 Pi 中使用。作者认为 MCP 最大的问题仍是难以组合，很多 MCP 服务器仍为「把工具全部塞进上下文」的 harness 设计、返回文本；他们希望 MCP 更接近带智能工具发现的 OpenAPI，返回结构化数据。原因之一是 Pi 的工具载荷（tool loadout）需要能区分工具对 LLM 可用还是只对 Codemode 可用，普通 MCP 扩展拿不到足够元数据。文章解释 Codemode 在 harness 一侧运行，是编排工具调用的沙箱，用 JavaScript 组合调用，状态保存在会话记录而非文件系统；配置了 MCP 时自动加载。示例回放中 Pi 通过 Linear MCP 和 Jev 分类 167 个未关闭 issue，156 个中性、11 个轻度沮丧、0 个高度沮丧。

**保留理由**：这是 Pi 团队本人解释放弃「不做 MCP」立场的理由和 Codemode 设计动机的一手说明，并附带一次 Codemode 加 Jev 的实际运行记录。
