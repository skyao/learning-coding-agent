---
title: "状态栏命令（/statusline）"
linkTitle: "状态栏命令"
date: 2026-12-16
originalTitle: "Status line command (/statusline)"
sourceUrl: "https://antigravity.google/docs/cli/commands/statusline/"
altUrls: ["https://antigravity.google/docs/cli/commands/statusline.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 的 /statusline 命令，用于开关 TUI 底部状态栏或配置自定义渲染命令。无参数运行 /statusline 可切换开关，也可用 /statusline on 或 /statusline enable 启用、/statusline off 或 /statusline disable 禁用。传入脚本路径如 /statusline ~/.gemini/antigravity-cli/statusline.sh 可将 agent 状态 JSON 负载交给自定义脚本渲染，并立即更新设置。运行 /statusline delete 或 /statusline reset 可删除自定义命令配置并恢复内置默认状态栏，/statusline help 查看快速命令参考。自定义脚本写法和 JSON 状态负载结构见状态栏定制指南。

**保留理由**：汇总了 /statusline 各参数和恢复默认状态的具体命令写法，其他资料未列出这些精确命令。

---

状态栏命令（/statusline）

适用于：Antigravity CLI

切换 TUI 状态栏（status line）或配置自定义渲染命令。

## 概述

`/statusline` 命令让你无需手动编辑设置文件，即可快速启用或禁用 TUI 底部的状态栏，或配置自定义 shell 命令来动态渲染它。

有关如何编写自定义状态栏脚本以及 JSON 状态负载 schema 的详情，请参阅概念说明 **[状态栏自定义指南](https://antigravity.google/docs/cli/statusline)**。

## 用法

使用以下参数运行 `/statusline` 命令来控制其行为。

### 切换状态栏

输入不带参数的 `/statusline` 来开启和关闭状态栏：

```text
/statusline
```

### 显式启用或禁用

你可以显式启用或禁用状态栏：

*   **启用**：`/statusline on` 或 `/statusline enable`
*   **禁用**：`/statusline off` 或 `/statusline disable`

```bash
/statusline off
```

### 配置自定义命令

要将智能体（agent）状态的 JSON 负载路由到自定义脚本并在状态栏中渲染其输出，请将该命令作为参数传入：

```bash
/statusline ~/.gemini/antigravity-cli/statusline.sh
```

这会立即更新你的设置，并开始运行脚本以渲染状态栏。

### 恢复默认

要删除自定义命令配置并恢复内置默认状态栏，请运行以下命令：

```bash
/statusline delete
```

_（注：也支持 `/statusline reset`。）_

### 显示帮助

要查看快速命令参考，请运行以下命令：

```bash
/statusline help
```

## 后续步骤

探索以下指南，进一步自定义你的终端显示：

*   **[状态栏指南](https://antigravity.google/docs/cli/statusline)**：了解如何编写自定义脚本并处理 JSON 负载。
*   **[窗口标题命令](https://antigravity.google/docs/cli/commands/title)**：配置动态终端窗口标题。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令。
