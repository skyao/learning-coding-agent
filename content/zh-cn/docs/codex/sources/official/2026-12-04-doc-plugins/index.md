---
title: "Codex 文档：插件"
linkTitle: "插件"
date: 2026-12-04
originalTitle: "Plugins"
sourceUrl: "https://learn.chatgpt.com/docs/plugins"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [扩展机制, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：插件把 skills、MCP 服务器等能力打包成 ChatGPT 与 Codex 共用的可复用工作流，两个产品使用同一个插件目录。插件可含 Skills、MCP servers、Browser extensions 和 Hooks 四类部分；在 Chat 与 Work 的网页、桌面、移动端以及桌面应用的 Codex 中可用，Codex CLI 用 `/plugins` 打开插件浏览器，IDE 扩展不支持插件。目录分为 OpenAI、工作区、Personal 三个标签，安装后新对话中可描述任务或用 `@` 指定插件；Sign in with ChatGPT 处于 beta，支持 Airtable、GitLab、HubSpot、Notion、Supabase、Vercel 等合作方。页面还介绍了 macOS 上的 Apple Messages 插件及其发送审批、API key 登录下的可用范围、卸载方式，并指向构建与提交插件的文档。

**保留理由**：官方对插件构成、安装入口、各端支持差异和权限边界的说明，补充 MCP 与 hooks 页之外的插件整体视图。
