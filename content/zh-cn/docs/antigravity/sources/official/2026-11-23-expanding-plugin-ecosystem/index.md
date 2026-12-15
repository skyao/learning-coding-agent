---
title: "扩展 Antigravity 插件生态"
linkTitle: "扩展插件生态"
date: 2026-11-23
originalTitle: "Expanding the Antigravity plugin ecosystem"
sourceUrl: "https://antigravity.google/blog/plugin-ecosystem-momentum/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，待翻译。

**内容摘要**：文章盘点 Antigravity 插件市场上线后新增的第三方与 Google 官方插件，按可观测性与事故响应、应用基础设施与质量门禁、知识工作与媒体、Google 自研插件和 Science 分类介绍。第三方新增包括 Better Stack、Grafana Cloud、incident.io、Arize AX、Cloudflare、Clerk、Neo4j、SonarQube、Scandit SDK、TestMu AI、Spacefast、ClickUp、Docusign、Granola、invideo、Keenable SELECT、Tavily 和 Levels.fyi 等；其中 SonarQube 覆盖 40 多种语言和 7,500 多种问题类型。Google 自研新增 Gmail、Looker、Robotics（含 MuJoCo 仿真和实时 web sidecar）与 Elephant-Goldfish Model，原有单个 Science 插件扩展为含 Chemistry、Genomics、Science Overview、Scientific Literature、Structural Biology 的五个插件。插件可在 App 的 Customizations > Marketplace 或 CLI 用 `agy plugin install <plugin-name>` 安装，开发者可用 `agy plugin validate` 校验 bundle 并通过伙伴意向表申请上架。

**保留理由**：汇总插件市场新增合作方与 Google 官方插件的完整清单和安装/上架命令，是观察 Antigravity 扩展生态覆盖面的直接材料。
