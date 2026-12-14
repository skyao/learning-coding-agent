---
title: "Agent SDK"
linkTitle: "Agent SDK"
date: 2026-10-20
originalTitle: "Introducing the Agent SDK"
sourceUrl: "https://cursor.com/blog/agent-sdk"
author: "Rustam Lalkaka"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [扩展机制, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；产品演示为 Mux 视频播放器，写成一行视频占位并保留播放地址；代码示例照录。

**内容摘要**：Cursor 发布 Agent SDK，即其构建 Bugbot、Security Reviewer、Rollouts 等托管 agent 所用的框架，让团队用代码定义 agent 并像普通软件项目一样管理。agent 目录里，提示词写成 Markdown，工具定义为 TypeScript 函数，配置文件、外部服务连接与评测并列存放，改动可走版本控制与评审。就绪后执行 `agent-sdk deploy` 一条命令即可构建、分配 URL 并跑在 Cursor 基础设施上，也可作为单个 Node 进程打包进容器自托管；SDK 内置 evals 与事件回放，并提供本地 playground。文中举例：Cursor 内部一个团队为让每个 PR 对照其经验知识库，用 SDK 约一天做出 kb-reviewer，现跑在其主仓库的每个 PR 上。PGA Tour 用该 SDK 支撑其软件开发工厂。SDK 即日起正式可用。

**保留理由**：官方说明了托管 agent 的代码组织方式、部署命令与自托管形态，并用 kb-reviewer 的一天开发周期与 PGA Tour 的采用作为落地证据，是理解 Cursor agent 平台化路径的一手资料。
