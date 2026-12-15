---
title: "云端会话可调用本地工具"
linkTitle: "云端会话调用本地工具"
date: 2026-11-30
originalTitle: "Local tools are now available in Claude Code cloud sessions"
sourceUrl: "https://claude.com/changelog/local-folders-in-cloud-sessions"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境, 安全]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾“Earlier updates”列表。原文存为 original.md。

**内容摘要**：Claude Code 云端会话现在可以在 Claude 桌面 app 打开并保持连接时，访问计算机上的文件并运行命令。本地工具调用在 Pro、Max 和 Ultra 套餐上以研究预览提供，支持 macOS 和 Linux；需先在桌面 app 中打开并确认“Let cloud sessions run commands here in auto mode”，此前还要开启“Let your phone and claude.ai start sessions here”。在自动模式下，云端会话运行本地命令时不会每次询问；自动模式减少了权限提示，但不保证安全。

**保留理由**：记录云端会话调用本地工具的预览机制、平台与权限设置，补充了产品形态与运行环境交叉的官方说明。

---

Claude Code 云端会话现在可以在 Claude 桌面应用打开并在计算机上保持连接时，在这台计算机上处理文件并运行命令。

本地工具调用（local tool calls）在 Pro、Max 和 Ultra 套餐上以研究预览（research preview）提供，支持 macOS 和 Linux。开始使用时，请在桌面应用中打开「Let cloud sessions run commands here in auto mode」并确认。这需要先打开「Let your phone and claude.ai start sessions here」。

在自动模式下，云端会话在你的计算机上运行命令时不会每次都询问。自动模式减少了权限提示，但不保证安全。
