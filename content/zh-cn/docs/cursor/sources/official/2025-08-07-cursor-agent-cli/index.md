---
title: "Cursor Agent CLI 发布"
linkTitle: "Agent CLI"
date: 2025-08-07
originalTitle: "Cursor Agent CLI"
sourceUrl: "https://cursor.com/blog/cli"
author: "Lukas Möller, Ian Huang & Balta Ruiz"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 宣布可在 CLI 或 headless 环境中使用 Cursor Agent，使 Neovim、JetBrains 等其他 IDE 的用户也能使用完整的 Cursor Agent。CLI 支持使用 Cursor 订阅中的任意模型，并可在终端或远程并行运行多个 agent。文中给出安装命令 curl https://cursor.com/install -fsSL | bash 和启动示例 agent chat "find one bug and fix it"。CLI 仍处于 beta，安全防护仍在演进，它可以读取、修改、删除文件，并执行用户批准的 shell 命令，仅建议在可信环境中使用。

**保留理由**：记录了 Cursor Agent CLI 的发布范围、安装与启动命令、模型支持方式及 beta 阶段的安全提示。

---
