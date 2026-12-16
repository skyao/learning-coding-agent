---
title: "Antigravity 推出 Looker 插件：通过托管 MCP 与 OAuth 连接"
linkTitle: "Looker 插件正式可用"
date: 2026-12-11
originalTitle: "Build and query Looker from Antigravity with new plugin"
sourceUrl: "https://cloud.google.com/blog/products/business-intelligence/build-and-query-looker-from-antigravity-with-new-plugin"
altUrls: []
author: "Mike DeAngelo, Minhaz Kazi"
publisher: "Google Cloud Blog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首作者栏与推广块、页尾分类与相关文章，以及嵌入代码块残留的 Loading 和重复图片，图片下载到 `images/`。原文存为 original.md。

**内容摘要**：Google Cloud 宣布 Looker 插件已在 Antigravity Marketplace 正式可用。此前将智能体接入 Looker 需要在本地运行 MCP 服务器二进制、配置凭据、克隆 looker-skills 仓库并手动维护更新。新插件通过浏览器 OAuth 连接 Looker 托管 MCP 服务器并捆绑开源 looker-skills 技能，无需安装本地服务器。插件覆盖探索受治理数据、构建仪表盘、编写与校验 LookML、优化查询性能以及检查实例健康状况等工作流。

**保留理由**：官方说明了插件从本地 MCP 二进制和静态凭据迁移到托管 MCP 端点与 OAuth 的方案，并给出管理员启用 MCP 工具、注册 OAuth 客户端及安装插件的完整步骤。
