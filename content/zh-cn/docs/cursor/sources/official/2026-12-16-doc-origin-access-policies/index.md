---
title: "Origin 自定义访问策略"
linkTitle: "自定义访问策略"
date: 2026-12-16
originalTitle: "Custom access policies"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/access-policies"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：自定义访问策略是团队代码库上的一组命名权限，用于在内置的 Read、Write、Admin 策略之外精确授予权限，目前处于 Preview 阶段。策略分为代码库策略（在代码库上授予，可包含仓库权限和创建仓库、安装应用等代码库权限）和仓库策略（在单个仓库上授予，只包含仓库权限）。该功能仅适用于团队代码库，个人代码库不支持；由拥有内置 Codebase Admin 策略的代码库管理员创建，入口分别在 Grok Dashboard 的 Codebase → Access 和 Origin 网页仓库的 Settings → Access。创建后的策略在授权选择器中以名称后加 (Custom) 显示。

**保留理由**：说明自定义访问策略的两种类型、适用对象、管理员权限要求及配置入口。
