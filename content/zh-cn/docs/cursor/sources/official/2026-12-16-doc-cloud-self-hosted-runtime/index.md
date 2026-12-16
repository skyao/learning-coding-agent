---
title: "选择 Cloud Agents 的运行位置"
linkTitle: "选择云代理运行位置"
date: 2026-12-16
originalTitle: "Choose where Cloud Agents run"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/choose-runtime"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档比较三种 Cloud Agents 运行方式：托管 Cloud Agents 在隔离云 VM 中运行，自托管 My Machines 通过个人机器执行工具调用，Pools 为组织管理的 worker 池；三种方式的 agent loop 都仍运行在 Grok Build 的云端。托管 VM 为 x86_64（amd64），arm64 需在 arm64 硬件上运行自托管 worker。决策树将是否符合书面策略的边界要求、是否能通过现有网络访问内部服务、是否需要自定义系统、特殊硬件或持久本地磁盘作为选自托管的依据。安全模型上三者都支持 Privacy Mode，但 My Machines 使用机器自身凭据，Pools 仅通过 Secret sync 获取控制台密钥。

**保留理由**：记录托管 Cloud Agents、My Machines 与 Pools 的选型边界、职责划分和凭据差异。
