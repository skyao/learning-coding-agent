---
title: "远程工作方式"
linkTitle: "远程工作方式"
date: 2026-12-16
originalTitle: "Working remotely"
sourceUrl: "https://antigravity.google/docs/learn/working-remotely/"
altUrls: ["https://antigravity.google/docs/learn/working-remotely.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：页面对比 Antigravity 的三种跨机器方案：Connect over SSH 用于从笔记本 App 打开远程 Linux 服务器上的文件；Remote Control 用于文件和工具在本地电脑时从手机或其他浏览器查看和审批；Remote Agents 在 Google 云端使用 GitHub、Google Drive 或上传文件运行，电脑关机也能继续。文章用表格列出三者在适用计划、电脑休眠后的行为、可访问的文件与工具、内置浏览器等方面的差异，例如 Remote Agents 仅面向 Google AI Pro 或 Ultra 个人用户且不含 Free、Plus 或企业版，Connect over SSH 需要 64 位 Linux 服务器。文中还给出 App 和 CLI 的启动方法，包括 SSH 连接、/remote-control 与 agy remote-control start、agy --remote-agent 等命令。

**保留理由**：集中对比三种名称相近的远程方案的使用前提、休眠行为、文件访问和启动命令，帮助区分各自边界。
