---
title: "Pi 的工作原理"
linkTitle: "工作原理"
date: 2026-09-22
originalTitle: "How Pi Works"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/how-pi-works.md"
altUrls: ["https://docs.pi.dev/latest/how-pi-works"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环]
products: [pi]
updatedAt: "提交 25cc5c7bf4（2026-09-22）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/how-pi-works.md；文档站 docs.pi.dev/latest/how-pi-works 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：文档概述 Pi 的架构：会话是消息和事件构成的树，当前分支为下一次模型请求提供历史。agent loop 为提交消息、构建请求、流式响应、执行工具、记录结果，直到不再需要新请求；steering 消息在当前轮后进入，follow-up 在待处理工作完成后进入。会话为 JSONL 文件，每个条目有 ID 和父引用；压缩插入摘要条目但原条目保留。接口有交互、print、JSON、RPC 模式和 TypeScript SDK；扩展是加载进 Pi 进程的 TypeScript 模块，扩展与工具使用 Pi 进程的操作系统权限，项目信任先于项目资源加载。

**保留理由**：官方对 Pi 内部机制的最简总览，可作为其他专题资料的术语锚点。
