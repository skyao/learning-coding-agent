---
title: "推出 Debug Mode：带运行时日志的 Agent"
linkTitle: "Debug Mode"
date: 2025-12-10
originalTitle: "Introducing Debug Mode: Agents with runtime logs"
sourceUrl: "https://cursor.com/blog/debug-mode"
author: "Alexey Kozy & Albert Slepak"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 Debug Mode，这是一种围绕运行时信息和人工验证构建的新 agent 循环。Agent 会先阅读代码库，生成多个关于问题原因的假设，再在代码中插入日志语句以测试这些假设。用户复现 bug 时 agent 收集运行时日志，查看变量状态、执行路径和时序信息，定位根因并生成针对性修复；修复后用户再次复现验证，确认修复后 agent 会移除所有插桩。若问题未解决，agent 会添加更多日志并继续迭代；该功能随 Cursor 2.2 推出。

**保留理由**：说明了 Debug Mode 从生成假设、插桩收集日志到人工复现验证的完整循环及其所属版本。

---
