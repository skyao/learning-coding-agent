---
title: "让防御方用上前沿网络安全能力（Claude Code Security）"
linkTitle: "Claude Code Security"
date: 2026-02-20
originalTitle: "Making frontier cybersecurity capabilities available to defenders"
sourceUrl: "https://www.anthropic.com/news/claude-code-security"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [发布, 安全, 产品形态]
products: [claude-code]
updatedAt: "2026-10-14"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：Claude Code Security 是内置于 Claude Code on the web 的新能力，以限量研究预览向 Enterprise 和 Team 客户开放，开源仓库维护者可加速获得访问。它不匹配已知漏洞模式，而是像安全研究员一样阅读并推理代码，理解组件交互和数据流，以发现业务逻辑缺陷、访问控制失效等基于规则的静态分析会漏掉的漏洞。每个发现都经过多阶段验证：Claude 重新检查并尝试证明或推翻自己的结论以过滤误报，并给出严重程度和置信度评级。验证后的发现进入仪表盘供人审阅和批准补丁，没有人工批准不会应用任何修改。Anthropic 称使用 Claude Opus 4.6 在生产级开源代码库中发现了 500 多个漏洞。

**保留理由**：展示 Claude Code 在安全审计场景下的产品化方式：多阶段自我验证、严重度与置信度评级、人工批准才应用补丁，属于 agent 输出可信度和人工把关的设计实例。
