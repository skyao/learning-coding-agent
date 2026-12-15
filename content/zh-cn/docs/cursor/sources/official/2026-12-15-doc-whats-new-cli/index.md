---
title: "新版 Grok Build CLI"
linkTitle: "新版 CLI"
date: 2026-12-15
originalTitle: "The new Grok Build CLI"
sourceUrl: "https://docs.grok.com/build/whats-new"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态, 多智能体, 模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：新版统一 CLI 合并了 Grok CLI 与 `agent` CLI，保留 Grok 终端界面并在底层运行改进的 agent harness，带来第三方模型、agent messaging、动态 workflow、Remote Control 和 cloud send。可用安装脚本安装，旧 Grok CLI 执行 `grok update --channel unified`，旧 `agent` CLI 执行 `cursor-agent update --channel grok`；版本号以 `2.` 开头即新 CLI。新特性包括同一会话内 agent 互相发送消息、JavaScript workflow 编排子 agent 并在 Rhai workflow 启动时自动转换为 `.js`、从 iOS 设备远程控制电脑会话、输入 `&` 或 `grok cloud send -m "<task>"` 将本地改动推到新分支交给云端 agent。`/model` 现在会在 Grok 旁列出第三方与开放模型，切换后对话保留；文档还给出回退旧版的命令。

**保留理由**：说明统一 CLI 的合并背景、升级与回退命令以及 agent messaging、动态 workflow、cloud send 等新能力。

---
