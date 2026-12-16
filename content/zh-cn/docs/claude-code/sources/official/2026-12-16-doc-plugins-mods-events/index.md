---
title: "文档：用 mod 响应事件"
linkTitle: "mod 事件 hook"
date: 2026-12-16
originalTitle: "React to events with a mod"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/events"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：mod 通过 `on(eventName, handler)` 注册事件 hook，hook 作为中间件链接收 `$`、事件 `e` 和 `next`，可观察、改写或直接返回结果短路事件；matcher 以对象字段过滤事件，字段可为单个值、值数组或正则表达式，事件名支持 `classic.*` 等通配符。`tool.call` 可拒绝、修改参数、重试、自行作答或扣留工具结果，`tool.check` 在 `PreToolUse` 之后、权限提示之前决定 `allow`、`ask` 或 `deny`。`prompt.submit` 可改写提示文本、追加 Claude 可见的上下文，或返回 `{ drop }` 停止提交；`turn.step` hook 需写成 async generator，可用 `next({ ...e, model })` 把请求改发给其他模型。多个 mod 的 hook 按来源排成一条链：内置 guard 与组织 mod、用户安装的 mod、`appendPlugins`、Claude Code 内置 mod；hook 失败时会根据是否已调用 `next` 决定跳过或保留结果，可用 `.catch` 处理器改为 fail closed。`{ plugin: '*' }` 需 Claude Code v2.1.323 或更高，`e.isReadOnly` 需 v2.1.304 或更高。

**保留理由**：说明 hook 的中间件链模型、matcher 与通配规则、各关键事件（tool.call、tool.check、prompt.submit、turn.step、settings.read 等）的返回结构与限权能力、mod 执行顺序和失败处理。
