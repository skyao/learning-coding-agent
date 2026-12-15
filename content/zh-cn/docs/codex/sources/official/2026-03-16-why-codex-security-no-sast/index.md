---
title: "为什么 Codex Security 不包含 SAST 报告"
linkTitle: "Codex Security 不走 SAST"
date: 2026-03-16
originalTitle: "Why Codex Security Doesn’t Include a SAST Report"
sourceUrl: "https://openai.com/index/why-codex-security-doesnt-include-sast/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, Agent 循环]
products: [codex]
dateNote: "date 取页面显示的日期 March 16, 2026。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。待翻译。

**内容摘要**：这篇文章解释 Codex Security 为何有意不从静态应用安全测试（SAST）报告起步，而是从仓库本身、架构、信任边界和预期行为出发，并在请人投入时间前先验证发现。文章认为最难的漏洞通常不是数据流问题，而是代码看似执行了安全校验、实际未保证系统所依赖的性质，并以先校验 allowlist 正则再做 URL 解码的重定向场景和 Express 的 CVE-2024-29041 开放重定向问题为例说明。Codex Security 的做法包括利用仓库特定上下文和威胁模型、阅读相关代码路径、拆出最小可测试代码片段编写微模糊测试器、在需要时用带 z3-solver 的 Python 环境推理约束，以及在沙箱中执行假设验证。文章列出以 SAST 报告为起点的三种可预期失败模式：过早收窄范围、引入难以消除的隐含判断，以及难以区分 agent 自身发现与继承自其他工具的结果。文章同时表示 SAST 工具在强制安全编码标准、发现直接 source-to-sink 问题和规模化检测已知模式方面仍然重要，并提到并非所有漏洞都是数据流问题，许多真实缺陷是状态和不变量问题。

**保留理由**：说明 Codex Security 不以 SAST 报告为起点的设计理由、验证驱动的分析方法与三种失败模式，并提供 CVE-2024-29041 等具体例证，是理解其安全设计取舍的一手材料。
