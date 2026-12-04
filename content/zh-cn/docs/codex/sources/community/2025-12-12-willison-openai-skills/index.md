---
title: "OpenAI 正在悄悄采用 skills，ChatGPT 与 Codex CLI 已可用"
linkTitle: "OpenAI 的 Skills 支持"
date: 2025-12-12
originalTitle: "OpenAI are quietly adopting skills, now available in ChatGPT and Codex CLI"
sourceUrl: "https://simonwillison.net/2025/Dec/12/openai-skills/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾侧栏。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者指出 OpenAI 已在 ChatGPT 和 Codex CLI 中悄悄支持 skills：一个带 Markdown 文件和可选资源脚本的文件夹。ChatGPT 的 Code Interpreter 环境里出现了 /home/oai/skills 目录，涵盖电子表格、docx 与 PDF，处理 PDF 时先把每页转成 PNG 再交给支持视觉的模型。Codex CLI 方面，约两周前合并的 PR「feat: experimental support for skills.md」把 ~/.codex/skills 下的文件夹视为 skill，需要用 --enable skills 启动；作者装入自己写的 Datasette 插件 skill，让 gpt-5.2 写出了可用的插件。作者认为 skills 规范很轻，建议由 Agentic AI Foundation 正式写成文档。

**保留理由**：记录 Codex CLI 引入 skills 的早期状态、开关与源码出处，是 Codex 扩展机制演变的时间线证据。
