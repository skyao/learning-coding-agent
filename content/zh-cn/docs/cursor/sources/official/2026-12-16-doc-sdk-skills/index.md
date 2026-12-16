---
title: "Skills（按需加载技能）"
linkTitle: "Skills"
date: 2026-12-16
originalTitle: "Skills"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/skills"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Skill 是采用 `SKILL.md` 约定的按需过程，Agent SDK 按 description 广告每个 skill，模型只在任务需要时加载，从而把多步工作流放在常驻 instructions 之外。编写形式包括 `bot/skills/<name>.md`（静态 Markdown，`description` frontmatter 可选，缺省取正文第一行）、`bot/skills/<name>/SKILL.md` 加同级文件（要求 `description` frontmatter）以及 `bot/skills/<name>.ts`（用 `defineSkill` 生成内容并可内联兄弟文件）。本地会话把每个 skill 放到会话工作区的 `.cursor/skills/<name>/SKILL.md`，模型从那里列出和加载。原文指出必须每次都正确的规则应放入类型化工具以免被改写，description 只是路由提示，应说明何时使用该 skill。

**保留理由**：记录 skill 的三种编写形式、frontmatter 要求、本地投递路径，以及它和 instructions、tools 的职责边界。
