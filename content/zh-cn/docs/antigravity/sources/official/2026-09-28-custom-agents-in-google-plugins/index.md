---
title: "Google 插件中的自定义 agent"
linkTitle: "插件中的自定义 agent"
date: 2026-09-28
originalTitle: "Custom agents in Google plugins"
sourceUrl: "https://antigravity.google/blog/custom-agents-in-google-plugins/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，待翻译。

**内容摘要**：文章介绍 Google 将自定义 agent 打包进 Build with Google 官方插件，首批展示 Flutter/Dart、Firebase 和 Google Play 三个例子。Flutter Accessibility 自定义 agent 在开发工作区审计无障碍问题，包括缺失语义标签、低于 48x48 dp 的触控目标和颜色对比度违规，并生成报告和代码修复。Firebase Security Rules 自定义 agent 可依据数据模式和应用需求生成、验证并加固 Firestore 安全规则，提前捕捉过于宽松的读写规则。Google Play 插件提供只读发布前审计 agent，检查目标 SDK、前台服务类型、intent 导出安全与 R8 keep 规则；文中给出带 `mainAgent: true` 的 `.agents/agents/play-release-audit.md` 定义，并可用 `agy --agent play-release-audit` 调用。

**保留理由**：展示官方插件如何用自定义 agent 封装领域工作流，并附完整可复制的 Google Play 发布审计 agent 定义、权限/技能配置和调用命令。
