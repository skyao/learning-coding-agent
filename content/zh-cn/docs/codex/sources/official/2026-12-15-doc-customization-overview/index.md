---
title: "Codex 文档：自定义概览"
linkTitle: "自定义概览"
date: 2026-12-15
originalTitle: "Customization"
sourceUrl: "https://learn.chatgpt.com/docs/customization/overview"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制, 多智能体]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文保留了两个 <FileTree> 组件树（~/.codex/AGENTS.md 与 repo-root/AGENTS.md；my-skill 目录结构），其内容以组件参数形式存档。待翻译。

**内容摘要**：本页介绍 Codex 的五类定制层：AGENTS.md 提供持久项目指引、Memories 保存过往工作中学到的上下文、Skills 封装可复用工作流、MCP 连接外部工具与系统、Subagents 将工作委派给专职子代理，并强调它们互补而非互相替代。页面分别说明 AGENTS.md 的编写内容与更新时机、全局文件与仓库文件的优先级，Skills 的 SKILL.md 结构、scripts/references/assets 目录与渐进式披露，MCP 的 Host/Client/Server 角色及 Tools/Resources/Prompts，以及子代理按角色分工的用法。最后说明技能与 MCP 结合时可在 agents/openai.yaml 声明依赖，并给出先 AGENTS.md、再插件或技能、然后 MCP、最后子代理的搭建顺序。

**保留理由**：用一页说明 AGENTS.md、记忆、技能、MCP 和子代理之间的分工与组合方式，并给出指引文件的更新时机与上手顺序。
