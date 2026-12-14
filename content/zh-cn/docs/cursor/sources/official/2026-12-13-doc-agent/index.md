---
title: "Grok Build 的 agent"
linkTitle: "agent 概览"
date: 2026-12-13
originalTitle: "Grok Build agent"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/overview"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [Agent 循环, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：页面介绍 Agents Window 里的 Agent：独立完成较复杂的编码任务、运行终端命令、编辑代码，用 `Cmd+I` / `Ctrl+I` 打开。Agent 由指令（系统提示与 rules）、工具与模型三部分组成，Grok Build 针对每个前沿模型分别调优指令与工具。工具覆盖文件搜索、关键词检索、网页搜索、取用 rules、读写文件（含图片）、执行 shell、操作浏览器与生成图片，任务期间工具调用不设上限。Agent 在重大改动前自动创建本地 checkpoint（与 Git 分离），恢复只还原文件；另支持消息排队（`Enter`）、立即发送（`Cmd+Enter`）、在下一个工具调用处转向（连按两次 `Enter`）与侧边对话。

**保留理由**：一页把 agent 的三要素、完整工具清单、checkpoint 与消息排队/转向机制讲全，是理解其上下文与中断模型的主要入口。
