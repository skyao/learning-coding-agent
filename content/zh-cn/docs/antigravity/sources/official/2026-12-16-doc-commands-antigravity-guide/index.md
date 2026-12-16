---
title: "Antigravity 指南命令（/antigravity-guide）"
linkTitle: "指南命令"
date: 2026-12-16
originalTitle: "Antigravity guide command (/antigravity-guide)"
sourceUrl: "https://antigravity.google/docs/commands/antigravity-guide/"
altUrls: ["https://antigravity.google/docs/commands/antigravity-guide.md"]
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

**内容摘要**：介绍内置 skill 命令 `/antigravity-guide`，可在 Antigravity App 和 Antigravity CLI 中向 agent 提问如何使用 Antigravity。该命令向 agent 提供 Antigravity CLI、Antigravity IDE、Antigravity App 和 Antigravity SDK 的快速参考以及官方文档站点地图，agent 在用户询问用法时也可自行加载。快速参考未覆盖的问题，agent 会抓取 antigravity.google/docs 对应页面作答，抓取属于网页读取，可能依据权限预设请求批准。创建或调试规则、skill、hook、插件、MCP server 等定制项应使用 `/agy-customizations`。

**保留理由**：说明该内置 skill 覆盖的四个产品形态、自主加载行为、读取文档页的权限影响以及与 `/agy-customizations` 的分工。

---

Antigravity 指南命令（/antigravity-guide）

适用于：Antigravity App、Antigravity CLI

向智能体询问如何使用 Antigravity。`/antigravity-guide` 会把官方产品文档提供给智能体，因此它可以回答关于 Antigravity App、Antigravity CLI、Antigravity IDE 和 Antigravity SDK 的「我该如何……」问题，而无需你离开对话。

## 概述

`/antigravity-guide` 是 Antigravity App 和 Antigravity CLI 中可用的内置 skill。运行该命令会向智能体提供每个 Antigravity 形态的快速参考指南以及官方文档的站点地图。当你询问如何使用 Antigravity 时，即使不使用斜杠命令，智能体也可以自行加载此 skill：

*   **Antigravity CLI**：斜杠命令、标志、设置和最佳实践。
*   **Antigravity IDE**：Tab 补全、行内命令、聊天面板和编辑器集成。
*   **Antigravity App**：侧边栏、聊天画布以及智能体设置和权限。
*   **Antigravity SDK**：安装 Python SDK、使用 `Agent` 类的快速入门、流式响应和工具调用，以及交互式聊天循环。

对于快速参考未覆盖的问题（例如最近的变更或高级集成），智能体会从 [antigravity.google/docs](https://antigravity.google/docs) 获取相关页面，并依据当前文档作答。读取文档页面属于网页读取，因此根据你的[权限预设](https://antigravity.google/docs/permissions)，智能体在读取 `antigravity.google` 之前可能会请求批准。

## 运行 `/antigravity-guide`

输入 `/antigravity-guide` 后跟上你的问题。像问队友一样提问；智能体会挑选合适的参考，并在有更多内容可读时链接到文档页面：

```prompt
/antigravity-guide how do I run the CLI in headless mode in GitHub Actions with a JSON schema?
```

```prompt
/antigravity-guide where do I change the permission preset for this project?
```

```prompt
/antigravity-guide what's the keyboard shortcut for the inline command in the IDE?
```

注意

`/antigravity-guide` 回答关于使用 Antigravity 的问题。要让智能体创建或调试自定义项（例如规则、skill、hook、插件或 MCP 服务器），请改用 `/agy-customizations`，它会加载自定义项参考。

## 后续步骤

浏览相关文档：

*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
*   [Antigravity CLI 参考](https://antigravity.google/docs/cli/reference)：标志、子命令和 CLI 斜杠命令。
*   [设置](https://antigravity.google/docs/settings)：配置 Antigravity App 和 CLI。
*   [Antigravity SDK 概览](https://antigravity.google/docs/sdk/overview)：以编程方式在 Antigravity 之上构建。
