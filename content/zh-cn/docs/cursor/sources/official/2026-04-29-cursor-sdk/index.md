---
title: "用 Cursor SDK 构建编程智能体"
linkTitle: "Cursor SDK"
date: 2026-04-29
originalTitle: "Build programmatic agents with the Cursor SDK"
sourceUrl: "https://cursor.com/blog/typescript-sdk"
author: "Roshan Sadanani"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 TypeScript SDK，让开发者在自己的程序中调用与 Cursor 桌面端、CLI 和 Web 端相同的运行时、harness 和模型，当前对所有用户开放公测，可通过 npm install @cursor/sdk 安装并使用内置 /sdk skill。SDK 支持在本机、Cursor 云端的专属 VM 或自托管 worker 上运行 Agent；云端会话复用 Cloud Agents 运行时，有独立 VM、沙箱、仓库克隆和配置好的开发环境，可通过 Cloud Agents API 在 Agents Window 和 Web 端查看并接管任务。SDK 内置上下文管理、MCP 服务器、skills、hooks 和 subagents 等 harness 能力，并可使用 Cursor 支持的任何模型以及 Composer 2.5。文中给出代码示例、Cookbook 示例项目和客户案例，并按标准 token 消耗计费。

**保留理由**：记录了 Cursor SDK 的安装方式、代码示例、运行时选项、harness 能力、模型选择和计费方式。

---
