---
title: "DeepSeek Harness 与 Claude Code（及 OpenCode、Codex）：同一模型下的实测对比"
linkTitle: "同一模型九个 harness"
date: 2026-11-05
originalTitle: "DeepSeek Harness vs Claude Code (and OpenCode, Codex): The Same Model, Measured"
sourceUrl: "https://www.productcompass.pm/p/deepseek-harness-vs-claude-code"
author: "Paweł Huryn"
publisher: "The Product Compass（Substack）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 模型]
products: [deepseek-harness, claude-code, opencode, codex, pi]
updatedAt: "2026-11-29"
dateNote: "date 取页面 JSON-LD 的 datePublished；updatedAt 取 og 元数据 article:modified_time。页面 og 标题为「DeepSeek Harness vs Claude Code: one DeepSeek model, nine harnesses, 89 runs」，与正文标题不同，originalTitle 取正文标题。"
---

{{< source-info >}}

**收录说明**：Newsletter 作者用自建的 Bug Hunt Bench，固定 DeepSeek V4.1 Flash 1017，在九个 harness 中各跑多次并公开评分与成本。作者自己开发 VS Code 扩展 AFK Pilot，文中有该扩展的使用介绍。直接下载网页，用 extract.py 抽取；删去文末的 AFK Pilot 安装链接与安装量说明；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者用自建的 Bug Hunt Bench（在两个生产代码库中埋入 105 个真实 bug，评审盲评 diff，只计入埋入的 bug），固定 DeepSeek V4.1 Flash 1017，在九个 harness 中测试，时间为 2026 年 10 月 17–20 日，DeepSeek Harness 为 0.2.1-rc.2、Claude Code 为 2.1.302，共 89 次运行。max 档平均修复 bug 数：DeepSeek Harness 42.7（每次 $1.84）、Pi 42.2（$0.83）、Claude Code 39.1（$1.01）、OpenCode 37.6（$0.96）；high 档 Pi 与 Grok Build CLI 均为 40.4，DeepSeek Harness 39.2，Codex CLI 33.2（$3.97）；low 档 DeepSeek Harness 34.8、Claude Code 34.4、Pi 33.8。作者称 max 档 DeepSeek Harness 与 Claude Code 的差距在运行间噪声之内（p = 0.14），Claude Code 关闭了子 Agent 而 DeepSeek Harness 开启，Codex 的分数是下限（五次运行中四次触及三小时上限）。文中还列出许可、状态、运行环境和定价的对照，并给出 Claude Code 接入 DeepSeek Anthropic 端点的环境变量配置。

**保留理由**：同批资料中仅此篇是独立第三方在同一模型下对 DeepSeek Harness 与 Claude Code、OpenCode、Codex、Pi 等的量化对比，并公开了每次运行的成本与统计检验。
