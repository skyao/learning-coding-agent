---
title: "自定义配置命令（/agy-customizations）"
linkTitle: "自定义配置参考命令"
date: 2026-12-16
originalTitle: "Customizations command (/agy-customizations)"
sourceUrl: "https://antigravity.google/docs/commands/agy-customizations/"
altUrls: ["https://antigravity.google/docs/commands/agy-customizations.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/agy-customizations 是 Antigravity App、Antigravity CLI 和 Antigravity IDE 内置的 skill，运行后会在本次对话剩余时间内把 Antigravity Customization System Guide 提供给 agent，使其按照文档中的格式、位置和优先级处理 rule、skill、plugin、hook 和 MCP server 配置。指南涵盖各定制类型的用途与定义文件或目录、定制发现位置及同名时谁优先（如项目中的 .agents/ 目录和 ~/.gemini/config/）、skills 与 model_decision 规则的渐进披露及规则文件去重，以及用 skills.json 和 plugins.json 从其他目录加载技能与插件的发现清单。各定制类型链接到详细指南，由 agent 按需读取，因此在请求需要之前只占用很少上下文窗口；当请求涉及定制时 agent 也可自行加载该指南。命令可附带具体请求使用，例如创建阻止 git push --force 的 PreToolUse hook、排查部署 skill 不出现在 /deploy 的原因，或单独运行只加载参考内容。

**保留理由**：说明这个内置 skill 的存在、加载的指南内容范围、找到的目录与发现清单机制，并给出典型调用示例。

---

自定义配置命令（/agy-customizations）

适用于：Antigravity App、Antigravity CLI、IDE 扩展、Antigravity IDE

在你让智能体创建、更改或解释[规则](https://antigravity.google/docs/rules)、[技能](https://antigravity.google/docs/skills)、[插件](https://antigravity.google/docs/plugins)、[钩子](https://antigravity.google/docs/hooks)或 [MCP 服务器](https://antigravity.google/docs/mcp)配置之前，将 Antigravity 定制参考文档加载到智能体的上下文中。

## 概览

`/agy-customizations` 是 Antigravity App、Antigravity CLI 和 Antigravity IDE 中可用的内置技能。运行该命令会在本次对话的剩余时间内将 **Antigravity Customization System Guide** 提供给智能体，使智能体依据文档中规定的格式、位置和优先级规则工作。当请求涉及定制时，智能体也可以自行加载该指南；运行该命令可确保它加载。该指南涵盖：

*   **定制类型**：规则、技能、插件、钩子和 MCP 服务器的用途，以及每种类型由哪个文件或文件夹定义。
*   **发现与优先级**：Antigravity 在哪里查找定制，例如项目中的 `.agents/` 文件夹和 `~/.gemini/config/`，以及两个同名定制中哪一个优先。完整规则请参阅[定制发现](https://antigravity.google/docs/customization-discovery)。
*   **定制的应用方式**：技能和 `model_decision` 规则的渐进式披露，以及规则文件的去重。
*   **发现清单**：使用 `skills.json` 和 `plugins.json` 从其他文件夹加载技能和插件。所有清单类型和字段请参阅[发现清单](https://antigravity.google/docs/customization-discovery#discovery-manifests)。

每种定制类型都链接到一份详细指南，由智能体按需读取，因此该参考在请求需要之前只占用很少的上下文窗口。

## 运行 `/agy-customizations`

输入 `/agy-customizations` 后跟一个请求。智能体会加载该指南，读取适用的章节，并像处理任何其他提示词一样执行请求：

```prompt
/agy-customizations create a PreToolUse hook that blocks git push --force
```

```prompt
/agy-customizations my deploy skill never shows up as /deploy, figure out why
```

```prompt
/agy-customizations should this be a rule or a skill?
```

要在不带请求的情况下加载该参考文档，例如在开启关于你项目设置的较长对话之前，请单独运行该命令。

## 后续步骤

探索相关文档：

*   [规则](https://antigravity.google/docs/rules)：为智能体提供持久的指南和约束。
*   [智能体技能](https://antigravity.google/docs/skills)：教会智能体可按需运行或作为斜杠命令运行的流程。
*   [插件](https://antigravity.google/docs/plugins)：打包定制以在项目和团队之间共享。
*   [生命周期钩子](https://antigravity.google/docs/hooks)：在智能体循环中的特定时间点运行命令。
*   [MCP 服务器](https://antigravity.google/docs/mcp)：将智能体连接到外部工具和服务。
*   [定制发现](https://antigravity.google/docs/customization-discovery)：了解 Antigravity 在哪里查找定制以及哪一个优先。
*   [学习命令（`/learn`）](https://antigravity.google/docs/commands/learn)：将当前会话中的纠正转化为规则和技能。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
