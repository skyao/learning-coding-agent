---
title: "Claude Code 在 Pro、Max、Ultra 和 Team 计划中默认启用 auto mode"
linkTitle: "auto mode 成为默认"
date: 2026-08-07
originalTitle: "Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans"
sourceUrl: "https://claude.com/resources/articles/auto-mode-default-in-claude-code"
author: "Conner Phillippi"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, 功能更新, 实测评测, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：自 8 月 14 日起，Pro、Max、Team 计划的新会话默认运行 auto mode：每次工具调用交给分类器判断，拦截不可逆、破坏性或指向环境外的操作，被拦截时 Claude 通常自行改道或询问用户；分类器的额外 token 开销不再向这些计划收费。文中数据：用户批准 97% 的权限提示；在 1,053 名付费测试者的对照实验中，人工只拦下 13.6% 的危险命令，auto mode 拦下 89%；2026 年 5 至 6 月被标记会话中，严重度 7 以上的有害操作在手动批准会话占 6.3%，auto mode 会话占 2.4%；Apollo Research 红队后分类器漏检率从 12% 降到 7%。第三方 Trajectory Labs 的 720 次提示注入攻击没有一次成功攻破运行 auto mode 的 Claude 模型，GPT-5.6 Sol 在 Codex Auto-review 下为 5.83%。新增 hard deny、数据访问与共享规则、破坏性 git 操作前检查状态、提示注入探测；Enterprise 与 API 暂时仍为可选开启。

**保留理由**：披露 auto mode 的分类器审批机制、权限规则与分类器的优先关系、红队与对照实验数据，以及 managed settings 中 defaultMode 与 disableAutoMode，是研究权限与审批设计的具体数据。
