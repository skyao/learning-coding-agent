---
title: "Introducing Aardvark：OpenAI 的智能体安全研究员"
linkTitle: "Introducing Aardvark"
date: 2025-10-30
originalTitle: "Introducing Aardvark: OpenAI’s agentic security researcher"
sourceUrl: "https://openai.com/index/introducing-aardvark/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 安全, Agent 循环]
products: [codex]
dateNote: "date 取页面显示的日期 October 30, 2025。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。原文开头附有 2026-03-06 更新说明：Aardvark 已更名为 Codex Security，并以研究预览版提供，通过 Codex web 向 ChatGPT Enterprise、Business 和 Edu 客户推出（第 8–10 行）；文中的漏洞发现代理工作流图已存档为 images/img-01-24df9c.svg。已翻译。

**内容摘要**：OpenAI 宣布推出 Aardvark，一个由 GPT‑5 驱动、处于私有测试阶段的智能体安全研究员，面向开发者和安全团队大规模发现并修复安全漏洞。Aardvark 不依赖 fuzzing 或软件组成分析等传统程序分析技术，而是通过 LLM 推理和工具使用理解代码，按“分析—提交扫描—验证—修复”的多阶段流水线工作，并在隔离沙箱中验证可利用性、通过 Codex 生成补丁，集成 GitHub、Codex 和现有工作流。在“golden”仓库的基准测试中，Aardvark 识别出 92% 的已知和人工引入漏洞；在开源项目中，它发现并负责任披露的漏洞中有 10 个获得 CVE 编号。原文还提到，2024 年报告了超过 40,000 个 CVE，OpenAI 的测试显示约 1.2% 的提交会引入缺陷。原文开头标注 2026-03-06 更新：Aardvark 已更名为 Codex Security，并以研究预览版提供。

**保留理由**：提供 Aardvark 原始发布、多阶段漏洞发现流程和私有测试安排的一手说明，并包含 92% 基准召回率、开源项目 10 个 CVE、2024 年 40,000 多个 CVE 和约 1.2% 提交引入缺陷等数据，以及更名为 Codex Security 的更新说明。

---

Introducing Aardvark：OpenAI 的智能体安全研究员

现已进入私有测试版：一个像安全研究员一样思考、并能规模化满足现代软件需求的 AI 智能体。

***2026 年 3 月 6 日更新：*** *Aardvark 现已更名为 Codex Security，并以研究预览版（research preview）提供。*

*Aardvark 现已作为 Codex Security 直接内置于 Codex，并通过 Codex web 向 ChatGPT Enterprise、Business 和 Edu 客户推出，未来一个月内可免费使用。请参阅我们[这里的](https://openai.com/index/codex-security-now-in-research-preview/)博客。*

今天，我们宣布推出 Aardvark，一个由 GPT‑5 驱动的智能体安全研究员。

软件安全是技术中最关键——也最具挑战性——的前沿领域之一。每年，企业和开源代码库中都会发现数以万计的新漏洞。防御者面临着艰巨的任务：要在对手之前发现并修补漏洞。在 OpenAI，我们正在努力使这种平衡向防御者倾斜。

Aardvark 代表了 AI 与安全研究领域的一项突破：一个能够帮助开发者和安全团队大规模发现并修复安全漏洞的自主智能体。Aardvark 现已提供私有测试版，以在实地验证并改进其能力。

## Aardvark 如何工作

Aardvark 持续分析源代码仓库，以识别漏洞、评估可利用性（exploitability）、按严重程度排序并提出有针对性的补丁。

Aardvark 通过监控代码库的提交和变更来工作，识别漏洞、它们可能被如何利用，并提出修复方案。Aardvark 不依赖模糊测试（fuzzing）或软件成分分析（software composition analysis）等传统程序分析技术。相反，它使用由大语言模型（LLM）驱动的推理和工具使用来理解代码行为并识别漏洞。Aardvark 像人类安全研究员一样寻找 bug：阅读代码、分析代码、编写并运行测试、使用工具等等。

![标题为「AARDVARK——漏洞发现代理工作流」的流程图，展示了从 Git 仓库到威胁建模（threat modeling）、漏洞发现、验证沙箱、用 Codex 打补丁以及人工审查并最终生成拉取请求的流程。](images/img-01-24df9c.svg)

Aardvark 依赖多阶段流水线来识别、解释和修复漏洞：

- **分析**：它首先分析整个仓库，生成威胁模型，反映其对项目安全目标和设计的理解。
- **提交扫描**：它在有新代码提交时，对照整个仓库和威胁模型检查提交级别的变更来扫描漏洞。当仓库首次连接时，Aardvark 会扫描其历史以识别现有问题。Aardvark 会逐步解释发现的漏洞，并标注代码供人工审查。
- **验证**：一旦 Aardvark 识别出潜在漏洞，它会尝试在隔离的沙箱环境中触发它，以确认其可利用性。Aardvark 会描述所采取的步骤，帮助确保返回给用户的是准确、高质量且低误报的洞察。
- **打补丁**：Aardvark 与 OpenAI Codex 集成，帮助修复其发现的漏洞。它为每项发现附上一个由 Codex 生成并经 Aardvark 扫描的补丁，供人工审查以及高效的一键修补。

Aardvark 与工程师并肩工作，集成 GitHub、Codex 和现有工作流，在不拖慢开发的情况下提供清晰、可操作的洞察。虽然 Aardvark 是为安全而构建的，但在我们的测试中，我们发现它也能发现逻辑缺陷、不完整的修复和隐私问题等 bug。

## 当下的实际影响

Aardvark 已投入使用数月，持续运行于 OpenAI 内部代码库和外部 alpha 合作伙伴的代码库中。在 OpenAI 内部，它发现了有意义的漏洞，为 OpenAI 的防御态势作出了贡献。合作伙伴强调了其分析的深度，Aardvark 发现了仅在复杂条件下才会出现的问题。

在对「golden」仓库的基准测试中，Aardvark 识别出 92% 的已知漏洞和人工合成引入的漏洞，展现出高召回率和现实有效性。

## 面向开源的 Aardvark

Aardvark 也已被应用于开源项目，它在那里发现了大量漏洞，我们已负责任地披露了这些漏洞——其中 10 个获得了通用漏洞披露（Common Vulnerabilities and Exposures，CVE）标识符。

作为数十年来开放研究和负责任披露的受益者，我们致力于回馈——贡献工具和发现，让数字生态系统对每个人都更安全。我们计划为选定的非商业开源仓库提供无偿扫描（pro-bono scanning），为开源软件生态系统和供应链的安全作出贡献。

我们最近[更新了](https://openai.com/index/scaling-coordinated-vulnerability-disclosure/)我们的[对外协调披露政策](https://openai.com/policies/outbound-coordinated-disclosure-policy/)，该政策采取对开发者友好的立场，侧重于协作和可扩展的影响，而不是可能给开发者造成压力的僵化披露时间线。我们预计像 Aardvark 这样的工具将导致发现越来越多的 bug，并希望可持续地协作以实现长期韧性。

## 为什么重要

软件如今已成为各个行业的支柱——这意味着软件漏洞是对企业、基础设施和社会的系统性风险。仅 2024 年就报告了超过 40,000 个 CVE。我们的测试表明，约 1.2% 的提交会引入 bug——这些微小的改动可能带来巨大的后果。

Aardvark 代表了一种新的防御者优先模型：一个智能体安全研究员，随着代码演进持续提供保护，与团队合作。通过及早捕获漏洞、验证现实世界的可利用性并提供清晰的修复方案，Aardvark 可以在不减缓创新的情况下增强安全性。我们相信应扩大安全专业知识的获取渠道。我们正从私有测试版开始，并将在学习过程中扩大可用范围。

## 私有测试版现已开放

我们邀请选定的合作伙伴加入 Aardvark 私有测试版。参与者将获得早期访问权限，并与我们的团队直接合作，以改进检测准确性、验证工作流和报告体验。

我们希望在多种环境中验证性能。如果你的组织或开源项目有兴趣加入，可以[在这里申请](https://www.openai.com/form/aardvark-beta-signup)。

## 作者

OpenAI

## 贡献者

Akshay Bhat, Andy Nguyen, Dave Aitel, Harold Nguyen, Ian Brelinsky, Tiffany Citra, Xin Hu, Matt Knight
