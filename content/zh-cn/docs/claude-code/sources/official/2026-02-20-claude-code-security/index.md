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
translation: 已翻译
collectedAt: 2026-12-02
tags: [发布, 安全, 产品形态]
products: [claude-code]
updatedAt: "2026-10-14"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：Claude Code Security 是内置于 Claude Code on the web 的新能力，以限量研究预览向 Enterprise 和 Team 客户开放，开源仓库维护者可加速获得访问。它不匹配已知漏洞模式，而是像安全研究员一样阅读并推理代码，理解组件交互和数据流，以发现业务逻辑缺陷、访问控制失效等基于规则的静态分析会漏掉的漏洞。每个发现都经过多阶段验证：Claude 重新检查并尝试证明或推翻自己的结论以过滤误报，并给出严重程度和置信度评级。验证后的发现进入仪表盘供人审阅和批准补丁，没有人工批准不会应用任何修改。Anthropic 称使用 Claude Opus 4.6 在生产级开源代码库中发现了 500 多个漏洞。

**保留理由**：展示 Claude Code 在安全审计场景下的产品化方式：多阶段自我验证、严重度与置信度评级、人工批准才应用补丁，属于 agent 输出可信度和人工把关的设计实例。

---

让防御方用上前沿网络安全能力

**Claude Code Security** 是内置于网页版 Claude Code 的一项新能力，现在以限量研究预览的形式提供。它扫描代码库中的安全漏洞，并建议针对性的软件补丁供人工审阅，让团队能够发现并修复传统方法常常遗漏的安全问题。

安全团队面临一个共同的挑战：软件漏洞太多，而处理的人手不足。现有的分析工具有所帮助，但只能帮到一定程度，因为它们通常是在寻找已知的模式。要发现攻击者常常利用的细微、依赖上下文的漏洞，需要熟练的人类研究人员，而他们正面对着不断膨胀的积压。

AI 正开始改变这一局面。我们最近展示了 [Claude 能够检测出新出现的、高严重度的漏洞](https://red.anthropic.com/2026/zero-days/)。但帮助防御方发现并修复漏洞的同一批能力，也可能帮助攻击者利用它们。

Claude Code Security 旨在把这种能力明确地交到防御方手中，保护代码免受这一类由 AI 赋能的新型攻击。我们以限量研究预览的形式向 Enterprise 和 Team 客户发布它，并为开源仓库的维护者提供加速访问，以便我们共同完善其能力并确保它被负责任地部署。

### Claude Code Security 如何工作

[视频：YouTube 视频](https://www.youtube.com/watch?v=sDpkV_iEnck)

静态分析——一种广泛部署的自动化安全测试形式——通常基于规则，也就是说它把代码与已知的漏洞模式进行匹配。这能抓住常见问题，例如暴露的密码或过时的加密，但常常漏掉更复杂的漏洞，例如业务逻辑中的缺陷或访问控制失效。

Claude Code Security 不是扫描已知模式，而是像人类安全研究员那样阅读并推理你的代码：理解组件之间如何交互、追踪数据如何在应用中流动，并抓住基于规则的工具会漏掉的复杂漏洞。

每个发现都要经过多阶段验证流程，才会到达分析人员面前。Claude 会重新检查每一个结果，试图证明或推翻自己的发现，并过滤掉误报。发现还会被赋予严重程度评级，好让团队优先关注最重要的修复。

通过验证的发现会出现在 Claude Code Security 仪表盘中，团队可以在那里审阅它们、检查建议的补丁并批准修复。由于这些问题往往涉及仅从源代码难以评估的细微之处，Claude 还会为每个发现提供置信度评级。没有人工批准，任何改动都不会被应用：Claude Code Security 找出问题并建议解决方案，但始终由开发者做决定。

### 用 Claude 做网络安全

Claude Code Security 建立在一年多来对 Claude 网络安全能力的研究之上。我们的 Frontier Red Team 一直在系统地压力测试这些能力：让 Claude 参加[竞技性 Capture-the-Flag 赛事](https://red.anthropic.com/2025/ai-for-cyber-defenders/)，与 Pacific Northwest National Laboratory 合作[试验用 AI 防御关键基础设施](https://red.anthropic.com/2026/critical-infrastructure-defense/)，并打磨 Claude 在代码中发现和修补真实漏洞的能力。

Claude 的网络防御能力因此有了大幅提升。使用本月早些时候发布的 [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)，我们的团队在生产级开源代码库中[发现了 500 多个漏洞](https://red.anthropic.com/2026/zero-days/)——这些缺陷尽管经过多年的专家审查，仍数十年未被察觉。我们正在与维护者一起进行分诊和负责任的披露，并计划扩大与开源社区的安全工作。

我们也用 Claude 评审自己的代码，并发现它在保护 Anthropic 系统方面极其有效。我们构建 Claude Code Security，是为了让这些同样的防御能力能被更广泛地使用。而且由于它构建在 Claude Code 之上，团队可以在他们已经使用的工具中审阅发现并迭代修复。

### 前路

对网络安全来说这是一个关键时期。鉴于模型在发现长期隐藏的缺陷和安全问题方面已经变得如此有效，我们预计不久的将来，世界上相当一部分代码将由 AI 扫描。

攻击者会利用 AI 比以往更快地找到可利用的弱点。但行动迅速的防御方能够找到同样的弱点、修补它们，并降低被攻击的风险。Claude Code Security 是我们朝着更安全的代码库和全行业更高安全基线这一目标迈出的一步。

### 开始使用

我们今天向 Enterprise 和 Team 客户开放 Claude Code Security 的限量研究预览。参与者将获得早期访问权限，并与我们的团队直接协作打磨该工具的能力。我们也鼓励开源维护者申请免费的加速访问。

[在此申请访问](https://claude.com/contact-sales/security)。

了解更多，请访问 [claude.com/solutions/claude-code-security](http://claude.com/solutions/claude-code-security)。
