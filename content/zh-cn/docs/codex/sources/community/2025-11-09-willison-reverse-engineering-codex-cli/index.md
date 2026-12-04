---
title: "逆向 Codex CLI，让 GPT-5-Codex-Mini 给我画一只鹈鹕"
linkTitle: "逆向 Codex CLI"
date: 2025-11-09
originalTitle: "Reverse engineering Codex CLI to get GPT-5-Codex-Mini to draw me a pelican"
sourceUrl: "https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 模型]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾的「More recent articles」等侧栏。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：文章写在 OpenAI 部分发布 GPT-5-Codex-Mini 的次日，当时该模型只能通过 Codex CLI 和 VS Code 扩展使用。作者克隆 openai/codex 仓库，让 Codex 自己（以 --dangerously-bypass-approvals-and-sandbox 运行）为 CLI 加一个直接向模型发提示的 codex prompt 子命令。过程中发现 Codex 后端对缺少默认 instructions 的请求返回 400 "Instructions are not valid"，最终做法是保留默认指令、另注入一条不要运行工具的 developer 消息。加 --debug 打印出的请求发往 https://chatgpt.com/backend-api/codex/responses，store 为 false，带 reasoning.encrypted_content 与 prompt_cache_key。作者用鹈鹕骑自行车的 SVG 比较几个模型，认为 Mini 的结果很差。

**保留理由**：从实际运行的 Codex CLI 记录下请求体和私有后端端点，是官方 agent 循环文章之外的协议细节。
