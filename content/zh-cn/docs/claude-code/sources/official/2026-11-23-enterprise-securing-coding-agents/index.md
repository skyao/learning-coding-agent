---
title: "企业指南：保护编程智能体安全"
linkTitle: "企业保护编程智能体"
date: 2026-11-23
originalTitle: "The enterprise guide to securing coding agents"
sourceUrl: "https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/，文末鸣谢与披露照录。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：该指南面向安全和技术负责人，讨论企业规模化使用 Claude Code 时如何界定和限制风险；开篇引用 Salesforce 标准化使用 Claude Code 后每个开发者合并的 PR 增加 79%、总事故减少 5%（文末注明 Salesforce Ventures 是 Anthropic 投资者）。指南提出评估编程智能体的六个问题，并列出四类 AI 特有风险（凭据泄露与权限滥用、未经审核的依赖与扩展、数据外泄、提示注入）及缓解做法。防御分为判断层（对齐训练、提示注入探测、auto mode 分类器）和固定边界层（权限规则、Bash 命令解析、hooks、沙箱与出口白名单）；文中引用多项测试数据：无生产防护时 Claude 模型拒绝 81% 到 85% 的恶意请求并完成 98% 到 100% 的双用途和良性请求，Gray Swan 测试中开启探测后 Fable 5.2 攻击成功率从 89.8% 降至 28.2%、Opus 5.5 从 54.6% 降至 11.1%，Anthropic 资助的 Trajectory Labs 2026 年 7 月测试中 Claude Code auto mode 在 720 次尝试中零成功、OpenAI Codex 使用 GPT-5.6 Sol 在自动评审模式成功率 5.83% 而完全访问模式 19.03%，2026 年 8 月 1,053 名付费测试者人工发现 13.6% 的危险命令而 auto mode 拦截 89%。指南比较本地、本地沙箱（支持 macOS、Linux、WSL2，不支持原生 Windows）和云端会话三种环境，说明通过 managed settings 可将沙箱、网络白名单、凭据遮罩、MCP 白名单等设为 baseline 或 locked，并提示默认只采用最高优先级的托管设置来源、需设置 `managedSourcesBehavior` 为 `merge` 才合并多个来源。最后给出在单个低风险仓库试点两周且不改策略、观察分类器拒绝和沙箱拦截等的上线清单。

**保留理由**：把 Claude Code 的安全机制集中整理为面向企业负责人的框架，并汇集多项模型抗注入、auto mode 拦截率等测试数字、托管设置字段和分阶段试点清单。

---
