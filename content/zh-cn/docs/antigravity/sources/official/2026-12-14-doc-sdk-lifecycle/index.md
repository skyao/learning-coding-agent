---
title: "生命周期钩子与触发器"
linkTitle: "生命周期 Hooks"
date: 2026-12-14
originalTitle: "Lifecycle hooks and triggers"
sourceUrl: "https://antigravity.google/docs/sdk/lifecycle/"
altUrls: ["https://antigravity.google/docs/sdk/lifecycle.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 通过 `google.antigravity.hooks` 拦截会话、轮次、工具调用、错误、压缩、交互提问和停止转换，通过 `google.antigravity.triggers` 运行并发后台定时器、文件监视或自定义监听器，两者都在 `LocalAgentConfig(hooks=[...], triggers=[...])` 中声明。钩子可继承 `InspectHook`、`DecideHook`、`TransformHook` 三类基类，或用 `@hooks.<event>` 函数装饰器编写，SDK 共导出 10 个生命周期钩子。`HookContext` 按 `SessionContext`、`TurnContext`、`OperationContext` 分层共享状态，且与自定义工具的 `ToolContext` 完全隔离。触发器支持 `triggers.every`、`triggers.on_file_change`（惰性导入 `watchfiles`）和 `@triggers.trigger`，会话退出时被取消，单个触发器的未处理异常只停止该触发器而不会影响其他触发器或会话。

**保留理由**：列出了 10 个钩子的触发时机与返回语义、`HookContext` 层级状态隔离规则，以及三类触发器的生命周期与错误隔离行为。

---
