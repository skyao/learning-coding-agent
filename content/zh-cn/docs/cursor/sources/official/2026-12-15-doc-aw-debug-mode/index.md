---
title: "Debug Mode 调试模式"
linkTitle: "调试模式（Debug Mode）"
date: 2026-12-15
originalTitle: "Debug mode"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/debug-mode"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Debug Mode 用于排查难以复现或理解的棘手 bug，不立即写代码，而是生成假设、添加日志语句，利用运行时信息定位根因后再做针对性修复。流程分六步：探索相关文件并生成多个根因假设；添加把数据发往 Grok Build 扩展中本地 debug server 的日志语句；要求用户按具体步骤复现 bug；分析收集到的日志；做通常只有几行的聚焦修复；用户重跑复现步骤验证后由 agent 移除所有 instrumentation。适用于能复现但原因不明、竞态与时序问题、性能问题和内存泄漏、回归问题；可通过模式下拉框或 `Shift+Tab` 切换。

**保留理由**：记录 Debug Mode 依赖本地 debug server 和用户复现的六步闭环、验证及清理 instrumentation 的机制。

---
