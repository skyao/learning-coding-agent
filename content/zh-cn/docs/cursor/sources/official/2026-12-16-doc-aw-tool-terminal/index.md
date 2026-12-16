---
title: "终端工具与沙箱"
linkTitle: "终端工具"
date: 2026-12-16
originalTitle: "Terminal"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/terminal"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 直接在终端中运行 shell 命令，Run Mode 决定命令何时运行、何时询问以及何时进入沙箱。沙箱在受限环境中运行终端命令，阻止未授权的文件访问和网络活动，平台要求、网络模式、环境变量和 `sandbox.json` 配置见 Run Modes > Sandboxing。某些 shell 主题（如 Powerlevel9k/Powerlevel10k）可能干扰内联终端输出，可在 shell 配置中使用 `CURSOR_AGENT` 环境变量检测 Grok Build 会话，从而跳过主题初始化或改用简单提示符。

**保留理由**：记录了终端命令的运行与沙箱机制，以及重提示符主题干扰输出时的排查配置。
