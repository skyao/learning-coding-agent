---
title: "用影子工作区迭代代码"
linkTitle: "影子工作区"
date: 2024-09-01
originalTitle: "Iterating with shadow workspaces"
sourceUrl: "https://cursor.com/blog/shadow-workspace"
author: "Arvid Lunnemark"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 提出影子工作区（shadow workspace）：让 AI 在后台不改动用户工作区的前提下编辑代码并获取 LSP lint。当前实现是隐藏的 Electron 窗口，复用窗口并在请求之间重置文件夹状态以支持并发；该功能可选开启，闲置 15 分钟后会自动关闭，且尚未支持 Rust 的 LSP-usability（除非用户使用已弃用的 RLS）。文中还讨论了实现可运行性的几种方案，包括 cp -r、硬链接/符号链接/copy-on-write、内核级文件夹代理和基于 FUSE 的 C++ 原型，以及 macOS 与 Windows 上的限制。

**保留理由**：记录了 Cursor 影子工作区的设计目标、隐藏窗口实现方式、并发调度思路，以及磁盘隔离与文件系统代理的探索细节。

---
