---
title: "Rules"
linkTitle: "Rules"
date: 2026-12-13
originalTitle: "Rules"
sourceUrl: "https://docs.grok.com/build/agents-window/rules"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Rules 给 Agent 提供系统级指令，应用时放在模型上下文开头；分为项目级 `.cursor/rules`（`.mdc`）、用户级 User Rules、团队级 Team Rules 与 `AGENTS.md` 四类。项目 rule 用 `description`、`globs`、`alwaysApply` 三个字段组合出四种激活方式：总是附加、匹配文件才附加、由 agent 判断是否取用、只在 `@` 提及时生效。`@file` 引用不会把文件内容内联进提示，agent 需要时用工具去读，所以必须常驻的内容要直接写进 rule 正文。规则按 Team → Project → User 合并，冲突时前者胜，团队规则可设为强制；Terminal UI 只读 `.grok/rules/` 等目录下的 `*.md`、每次会话全文加载，不读 `.mdc`。

**保留理由**：把「何时注入上下文」拆成可组合的三个字段并给出明确优先级，是规则式上下文注入最清晰的实现说明；两界面的 `.mdc`/`.md` 差异也提示了扩展格式与产品面之间的耦合。
