---
title: "测试 OpenAI Codex 并与 Claude Code 对比"
linkTitle: "实测 Codex 对比 Claude Code"
date: 2025-06-28
originalTitle: "Testing OpenAI Codex and Comparing It to Claude Code"
sourceUrl: "https://thenewstack.io/testing-openai-codex-and-comparing-it-to-claude-code/"
author: "David Eastman"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [实测评测]
products: [codex, claude-code]
reprintUrl: "https://web.archive.org/web/20260521160232/https://thenewstack.io/testing-openai-codex-and-comparing-it-to-claude-code/"
dateNote: "date 取页面 article:published_time；依据 Wayback 快照 20260521160232。"
---

{{< source-info >}}

**收录说明**：The New Stack 的实测文章，作者此前在同站写过 Claude Code 的实测，本文用同一个任务测试 Codex CLI 并对比。原站对直接下载返回 403，按用户授权改用 Wayback 快照（20260521160232）下载，用 extract.py 抽取；删去署名、头图与图注、页尾「Trending Stories」等。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者测试刚发布约一个月的 Codex CLI：用 npm 安装，以 OPENAI_API_KEY 环境变量配置，启动界面说明执行破坏性操作前会请求批准。任务是按规则把 updated_cities.json 合并进 original_cities.json，原文件里有尾随逗号和拼写错误。Codex 过程中多次请求权限（主要是 sed 命令），最终正确完成修改并给出说明。作者称 Claude Code 在同一任务上「made a bit of a mess」，但 Codex 不像 Claude Code 那样给出透明的计划，只输出一堆 sed 命令。

**保留理由**：2025 年中 Codex CLI 早期版本的第三方上手记录，以及与 Claude Code 在同一任务上的对比。
