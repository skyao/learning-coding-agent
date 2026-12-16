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
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/agy-customizations 是 Antigravity App、Antigravity CLI 和 Antigravity IDE 内置的 skill，运行后会在本次对话剩余时间内把 Antigravity Customization System Guide 提供给 agent，使其按照文档中的格式、位置和优先级处理 rule、skill、plugin、hook 和 MCP server 配置。指南涵盖各定制类型的用途与定义文件或目录、定制发现位置及同名时谁优先（如项目中的 .agents/ 目录和 ~/.gemini/config/）、skills 与 model_decision 规则的渐进披露及规则文件去重，以及用 skills.json 和 plugins.json 从其他目录加载技能与插件的发现清单。各定制类型链接到详细指南，由 agent 按需读取，因此在请求需要之前只占用很少上下文窗口；当请求涉及定制时 agent 也可自行加载该指南。命令可附带具体请求使用，例如创建阻止 git push --force 的 PreToolUse hook、排查部署 skill 不出现在 /deploy 的原因，或单独运行只加载参考内容。

**保留理由**：说明这个内置 skill 的存在、加载的指南内容范围、找到的目录与发现清单机制，并给出典型调用示例。
