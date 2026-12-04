---
title: "Codex Security 进入研究预览"
linkTitle: "Codex Security 预览"
date: 2026-03-06
originalTitle: "Codex Security: now in research preview"
sourceUrl: "https://openai.com/index/codex-security-now-in-research-preview/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [发布, 安全, 开放与价格]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。待翻译。

**内容摘要**：OpenAI 推出应用安全 agent Codex Security，前身是 Aardvark，此前有一年的私测。它先生成可编辑的项目威胁模型，再在沙箱验证环境中对发现的问题进行验证并排序，最后给出结合系统上下文的修复补丁。早期数据显示，同一批仓库的噪声最多降低 84%，严重度被高估的发现减少 90% 以上，误报率在所有仓库上下降 50% 以上。过去 30 天内，它在 beta 外部仓库中扫描了超过 120 万次提交，发现 792 个 critical 和 10,561 个 high 级别问题，critical 出现于不到 0.1% 的提交。该功能面向 ChatGPT Pro、Enterprise、Business 和 Edu 客户通过 Codex web 提供，首月免费；文中还介绍了面向开源的 Codex for OSS 计划，向 OpenSSH、GnuTLS、GOGS 等项目报告漏洞，已分配 14 个 CVE。

**保留理由**：Codex Security 的官方发布说明，给出工作流程、规模数据和开源贡献的一手信息，是 Codex 向安全方向延伸的时间线证据。
