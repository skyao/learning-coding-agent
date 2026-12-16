---
title: "文档：用 Artifacts 分享会话输出"
linkTitle: "Artifacts 分享输出"
date: 2026-12-16
originalTitle: "Share session output as artifacts"
sourceUrl: "https://code.claude.com/docs/en/artifacts"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [功能更新, 协作流程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md，图片下载到 images/。

**内容摘要**：Artifacts 是 Claude Code 从会话发布到 claude.ai 私有 URL 的实时交互网页，会随会话更新，并可在页头分享给组织成员、共享文件夹或公开链接；它要求 Pro、Max、Ultra、Team 或 Enterprise 套餐并通过 /login 登录 claude.ai，不支持 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 等第三方模型提供方。页面受严格 Content Security Policy 限制，只能加载 Google Fonts 和六个公共 CDN 主机上的脚本等资源且没有后端，源文件须为 .html、.htm 或 .md 并解码为 UTF-8 或带 BOM 的 UTF-16LE，渲染页面不得超过 23 MiB（超过 16 MiB 需 v2.1.348 或之后）。Artifacts 可通过 claude.ai MCP connectors 在页面加载时拉取实时数据（需 v2.1.209+），支持文件下载、评论与 Claude 自动回复、/artifacts 查找、/design 画布、/design-sync 设计系统同步和 Claude Docs 模板。Team 和 Enterprise 的 Owner 可控制 Artifacts 开关、connector 调用、External sharing 和保留策略，并通过 Compliance API 的 Activity Feed 审计及接口列出、获取或删除 artifact，查看器域名 *.claudeusercontent.com 需加入网络白名单。

**保留理由**：完整说明 Artifacts 的创建、更新、分享评论、MCP 实时数据、页面 CSP 与大小限制、可用性条件以及团队管理与 Compliance API，是使用和管控该功能的主要参考。
