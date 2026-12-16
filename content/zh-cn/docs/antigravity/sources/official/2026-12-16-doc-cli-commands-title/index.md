---
title: "窗口标题命令（/title）"
linkTitle: "窗口标题命令 /title"
date: 2026-12-16
originalTitle: "Window title command (/title)"
sourceUrl: "https://antigravity.google/docs/cli/commands/title/"
altUrls: ["https://antigravity.google/docs/cli/commands/title.md"]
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

**内容摘要**：Antigravity CLI 的 /title 命令用于开关终端窗口标题功能，或显式设置其状态。启用后，终端标题栏会动态显示当前模型、工作区和 agent 状态。运行 /title 可在开关之间切换，/title on 显式启用，/title off 显式禁用。若要用自定义脚本格式化窗口标题，可参考终端标题定制指南。

**保留理由**：给出 /title 命令的三种调用方式及其控制的标题栏显示内容，并指向自定义脚本格式化指南。

---

窗口标题命令（/title）

适用于：Antigravity CLI

以交互方式配置动态终端窗口标题。

## 概述

`/title` 命令允许你开启和关闭终端窗口标题功能，或显式设置其状态。启用后，终端标题栏会动态更新，显示当前模型、工作区和智能体状态。

有关如何编写自定义脚本以格式化窗口标题的详细信息，请参阅概念性的 **[终端标题定制指南](https://antigravity.google/docs/cli/title)**。

## 交互式切换

你可以通过运行 `/title` 命令来控制窗口标题功能。

要开启和关闭该功能，请运行以下命令：

```text
/title
```

要显式启用它，请运行以下命令：

```text
/title on
```

要显式禁用它，请运行以下命令：

```text
/title off
```

## 后续步骤

探索以下指南以进一步自定义你的终端显示：

*   **[终端标题指南](https://antigravity.google/docs/cli/title)**：了解如何编写自定义脚本以格式化窗口标题。
*   **[状态行命令](https://antigravity.google/docs/cli/commands/statusline)**：自定义你的 TUI 状态行。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令。
