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
translation: 已翻译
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

调试模式（Debug Mode）

Debug Mode 帮助你找到根因并修复难以复现或理解的棘手 bug。agent 不会立即写代码，而是生成假设、添加日志语句，并利用运行时信息精确定位确切问题，然后再做针对性修复。

## 何时使用调试模式

Debug Mode 最适合：

* **能复现但想不明白的 bug**：你知道有问题，但从代码上看不出明显原因
* **竞态条件和时序问题**：依赖执行顺序或异步行为的问题
* **性能问题和内存泄漏**：需要运行时性能分析才能理解的问题
* **曾正常工作过的回归问题**：需要追踪发生了什么变化

当标准 Agent 交互难以处理某个 bug 时，Debug Mode 提供一种不同的方法：使用运行时证据，而不是猜测修复方式。

## 工作原理

1. **探索并假设**：agent 探索相关文件、构建上下文，并生成多个关于潜在根因的假设。

2. **添加插桩（instrumentation）**：agent 添加日志语句，将数据发送到运行在 Grok Build 扩展中的本地 debug 服务器。

3. **复现 bug**：Debug Mode 要求你复现 bug 并提供具体步骤。这让你保持参与，并确保 agent 捕获真实的运行时行为。

4. **分析日志**：复现后，agent 审查收集到的日志，根据运行时证据找出实际根因。

5. **做针对性修复**：agent 做出直接解决根因的聚焦修复，通常只有几行代码。

6. **验证并清理**：你可以重新运行复现步骤来验证修复。确认后，agent 移除所有插桩。

## 调试模式技巧

* **提供详细上下文**：你对 bug 及其复现方式的描述越详细，agent 的插桩就越好。请包含错误消息、堆栈跟踪和具体步骤。
* **严格按复现步骤操作**：执行 agent 提供的步骤，确保日志捕获实际问题。
* **需要时多次复现**：多次复现 bug 可能帮助 agent 识别竞态条件之类的棘手问题。
* **明确说明预期行为与实际行为**：帮助 agent 理解应该发生什么以及实际发生了什么。

## 切换模式

* 使用 Agent 中的模式选择下拉框
* 按 `Shift+Tab` 快速切换

## 相关

* [调试模式帮助](https://docs.grok.com/build/agents-window/help/ai-features/debug-mode)
