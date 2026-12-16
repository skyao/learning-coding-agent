---
title: "Agent SDK 概览"
linkTitle: "Agent SDK 概览"
date: 2026-12-16
originalTitle: "Agent SDK"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent SDK 可用代码定义、测试、评估和部署智能体，底层使用支撑 Bugbot、Security Review、Approval Bot 和 Rollouts 的 Grok Build SDK harness。智能体行为由一组 Markdown 和 TypeScript 文件定义，把确定性代码与模型判断结合起来。使用前需 Node 22.13 或更新版本，运行 `npm install --global @grok/agent-sdk`；该包此前名为 `@cursor/bdk`。安装后可用 `agent-sdk init ./my-bot`、`agent-sdk dev` 等命令初始化并本地运行项目；文档还对比了 Grok Build Automations、Grok Bot 与 Agent SDK，并说明提示和确定性代码钩子由你编写，托管或自建基础设施提供触发器、模型路由、评估、MCP 连接、沙箱、部署和存储等。

**保留理由**：记录了 Agent SDK 的定位、与其他智能体产品的区别、Node 版本门槛、包名变更和项目脚手架命令。
