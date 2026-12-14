---
title: "Grok Build Router"
linkTitle: "Router"
date: 2026-12-13
originalTitle: "Grok Build Router"
sourceUrl: "https://docs.grok.com/build/agents-window/cursor-router"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok Build Router 是 Auto 背后的模型路由系统，按任务类型与复杂度为每个请求挑模型：简单请求交给快速模型，复杂工作交给最强模型。在模型选择器里选 Auto 再选 Balance 或 Intelligence 即启用，用户不能指定具体模型，模型池由 Grok Build 管理并随时变化。三种优化模式为 Cost（沿用旧 Auto 逻辑）、Balance（兼顾智能、速度与成本）、Intelligence（难任务路由到最强模型，成本低于单用一个前沿模型）。企业版遵守团队的模型访问控制；团队面板可开关 Router、限定成员能选的模式，并把 Auto 设为全团队默认；SDK 里模型 id 是 `auto-smart`。

**保留理由**：展示 harness 把「模型选择」本身做成受策略约束的组件：路由不可手选、受团队模型白名单限制、还能被管理员强制为默认，是模型层治理的少见具体描述。
