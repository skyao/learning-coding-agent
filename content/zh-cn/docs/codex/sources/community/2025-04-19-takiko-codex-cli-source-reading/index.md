---
title: "阅读 OpenAI Codex CLI 的源码"
linkTitle: "Codex CLI 源码阅读"
date: 2025-04-19
originalTitle: "OpenAI Codex CLI のソースコードを読む"
sourceUrl: "https://zenn.dev/takiko/articles/e2b8065158c8d0"
author: "takigon（takiko）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程]
products: [codex]
updatedAt: "2025-04-20"
dateNote: "date 取页面数据的 publishedAt（日本时间 2025-04-19），updatedAt 取 bodyUpdatedAt。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文），作者 takigon（账号 takiko），分析的是 2025-04-19 时点 TypeScript 版的 Codex CLI；文中系统提示的日译是作者用 DeepL 翻译的。直接下载网页，用 extract.py 抽取；删去头像、发布与更新日期行、话题标签、文末作者卡片、讨论区与目录。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：文章基于 2025 年 4 月 19 日时点的 Codex CLI 源码，梳理从用户输入到改文件、执行命令的流程：app.tsx 渲染界面，AgentLoop.run() 以 stream: true 调用 responses.create，遇到 shell 函数调用交给 handleExecCommand，apply_patch 则走 execApplyPatch。文中完整贴出每次请求都带的系统提示（含「You are an agent - please keep going until the user's query is completely resolved」等规则）。错误处理一节说明：命令出错时返回非零 exitCode 和 stderr，整理成带 exit_code、duration_seconds 的结果，再作为 function_call_output 送回模型，CLI 不崩溃而模型能看到失败。

**保留理由**：收录了早期版本完整的系统提示，并专门分析工具执行失败如何回传给模型。
