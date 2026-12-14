---
title: "推出 GPT-5.2-Codex"
linkTitle: "GPT-5.2-Codex"
date: 2025-12-18
originalTitle: "Introducing GPT‑5.2‑Codex"
sourceUrl: "https://openai.com/index/introducing-gpt-5-2-codex/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的交互示例（iframe）补为链接行。已翻译。

**内容摘要**：GPT-5.2-Codex 是 GPT-5.2 针对 Codex 中 agentic coding 进一步优化的版本，改进包括通过上下文压缩的长时程工作、重构与迁移等大改动、Windows 环境表现以及网络安全能力。它在 SWE-Bench Pro 和 Terminal-Bench 2.0 上达到 state-of-the-art，视觉能力增强，可把设计稿转为可运行原型。网络安全能力强于此前所有模型，但按 Preparedness Framework 未达 High 水平；2025 年 12 月 11 日，React 团队发布了由研究者使用 GPT-5.1-Codex-Max 与 Codex CLI 协助发现的漏洞。同时试点面向审核通过的防御型安全专业人士的邀请制 trusted access。

**保留理由**：记录 GPT-5.2-Codex 的能力与分阶段发布策略，并提供 React 漏洞发现这一网络安全案例及 trusted access 试点的官方说明。

---

推出 GPT‑5.2‑Codex

面向专业软件工程和防御性网络安全的最先进 agentic coding 模型。

[$ npm i -g @openai/codex](#)

今天我们发布 GPT‑5.2‑Codex，这是迄今最先进的 agentic coding 模型，面向复杂、真实的软件工程。GPT‑5.2‑Codex 是 [GPT‑5.2](https://openai.com/index/introducing-gpt-5-2/) 的一个版本，针对 Codex 中的 agentic coding 做了进一步优化，包括通过上下文压缩改进长时程工作、在重构和迁移等大规模代码改动上更强的表现、在 Windows 环境中改进的表现，以及显著更强的网络安全能力。

随着我们的模型沿着智能前沿不断推进，我们观察到这些改进也会转化为网络安全等专门领域的能力跃升。例如，就在上周，一位安全研究者使用 GPT‑5.1‑Codex‑Max 配合 Codex CLI，发现并负责任地[披露](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components)了 React 中一个可能导致源代码泄露的漏洞。

GPT‑5.2‑Codex 的网络安全能力比我们迄今发布的任何模型都强。这些进步有助于大规模加强网络安全，但它们也带来了需要谨慎部署的新的两用风险。虽然按我们的 Preparedness Framework，GPT‑5.2‑Codex 尚未达到网络能力的「High」水平，但我们在设计[部署方式](https://openai.com/index/strengthening-cyber-resilience/)时已考虑到未来能力的增长。

我们今天在所有 Codex 界面中向付费 ChatGPT 用户发布 GPT‑5.2‑Codex，并正在努力在未来几周内安全地为 API 用户开放 GPT‑5.2‑Codex 的访问。与此同时，我们正在试点邀请制的 trusted access，向经过审核、专注于防御性网络安全工作的专业人士和组织提供即将推出的能力和限制更宽松的模型。我们相信这种部署方式能在可及性与安全之间取得平衡。

## 推进真实软件工程的前沿

GPT‑5.2‑Codex 建立在 [GPT‑5.2 在专业知识工作中的优势](https://openai.com/index/introducing-gpt-5-2/)和 [GPT‑5.1‑Codex‑Max 的前沿 agentic coding 与终端使用能力](https://openai.com/index/gpt-5-1-codex-max/)之上。GPT‑5.2‑Codex 现在更擅长长上下文理解、可靠的工具调用、改进的事实性和原生压缩，使它成为长时间运行的编码任务中更可靠的伙伴，同时在推理中保持 token 高效。

GPT‑5.2‑Codex 在 SWE-Bench Pro 和 Terminal-Bench 2.0 上达到 state-of-the-art 表现，这两个基准旨在测试在真实终端环境中处理各类任务时的 agentic 表现。在原生 Windows 环境中的 agentic coding 方面，它也远比以前更有效、更可靠，延续了 GPT‑5.1‑Codex‑Max 引入的能力。

借助这些改进，Codex 更能在大型仓库中进行长时间会话并保持完整上下文。它能更可靠地完成大型重构、代码迁移和功能构建等复杂任务——即使计划改变或尝试失败，也能持续迭代而不迷失方向。

在 **SWE-Bench Pro** 中，模型会拿到一个代码仓库，必须生成一个补丁来解决一个真实的软件工程任务。**Terminal-Bench 2.0** 是一个在真实终端环境中测试 AI agent 的基准。任务包括编译代码、训练模型和搭建服务器。

更强的视觉表现使 GPT‑5.2‑Codex 能更准确地解读编码会话中分享的截图、技术图、图表和 UI 界面。

Codex 可以拿过设计稿并把它们快速转化为可运行的原型，你也可以与 Codex 结对，把这些原型推进到生产环境。

[交互示例：app_sketch_3.html](https://cdn.openai.com/gpt-examples/2b5ff019-e2db-4836-a006-90a43cedf53a/app_sketch_3.html)

##### 设计稿

![用于通过 Codex-5.2 生成网页原型的设计稿](images/img-01-7794a1.webp)

##### 由 GPT‑5.2‑Codex 生成的原型

## 推进网络前沿

在追踪我们某项核心网络安全评估随时间变化的表现时，我们看到能力从 GPT‑5‑Codex 开始出现急剧跃升，GPT‑5.1‑Codex‑Max 又有一次大幅跃升，现在 GPT‑5.2‑Codex 是第三次跃升。我们预计即将推出的 AI 模型将继续沿着这条轨迹发展。为此，我们在规划和评估时都假设每个新模型可能达到网络安全能力的「High」水平（按我们的 [Preparedness Framework](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf) 衡量）。虽然 GPT‑5.2‑Codex 尚未达到网络能力的「High」水平，但我们正在为未来跨越该阈值的模型做准备。由于网络能力的提升，我们在模型和产品中增加了额外的防护措施，这些在[系统卡](https://openai.com/index/gpt-5-2-codex-system-card)中有概述。

**Professional Capture-the-Flag（CTF）** 评估衡量模型在 Linux 环境中解决高级、多步骤真实挑战（需要专业级网络安全技能）的频率。

## 真实的网络能力

现代社会运行在软件之上，其可靠性取决于强大的网络安全——让银行、医疗、通信和基本服务中的关键系统保持在线、保护敏感数据，并确保人们能够信任他们每天依赖的软件。漏洞可能在任何人知道之前就长期存在，而发现、验证和修复它们，往往取决于一个配备了合适工具的工程师和独立安全研究者社区。

2025 年 12 月 11 日，React 团队发布了三个影响使用 React Server Components 构建的应用的安全漏洞。这次披露之所以引人注目，不仅是因为漏洞本身，还因为它们是如何被发现的。

Andrew MacPherson 是 Privy（一家 Stripe 公司）的首席安全工程师，他当时用 GPT‑5.1‑Codex‑Max 配合 Codex CLI 以及其他编码 agent，来复现和研究前一周披露的另一个严重的 React 漏洞，即 [React2Shell](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)（[CVE-2025-55182](https://nvd.nist.gov/vuln/detail/CVE-2025-55182)）。他的目标是评估该模型能在多大程度上协助真实的漏洞研究。

他最初尝试了几次零样本分析，提示模型检查补丁并找出它所解决的漏洞。当这没有结果时，他转向更高频的迭代式提示方法。当这些方法也没有成功时，他引导 Codex 走标准的防御性安全工作流——搭建本地测试环境、推理潜在的攻击面，并用模糊测试向系统输入畸形数据来探测它。在尝试复现最初的 React2Shell 问题时，Codex 暴露出一些值得深入调查的意外行为。在仅仅一周的时间里，这个过程促成了此前未知漏洞的发现，这些漏洞被负责任地披露给了 React 团队。

![题为「用 Codex 发现漏洞：CVE-2025-55183」的流程图，展示一个从 Git 仓库开始、由 Codex 扫描代码查找漏洞的工作流。零样本尝试失败，随后是专家引导的过程：检查代码库、识别可能的目标、构建 harness，并对示例应用进行带复核的模糊测试。结果经验证后形成概念验证，进而负责任地披露并生成补丁应用回仓库。](images/img-02-3b4114.svg)

这展示了先进的 AI 系统如何在被广泛使用的真实软件中实质性加速防御性安全工作。同时，帮助防御者更快前进的能力，也可能被不良行为者滥用。

随着 agentic 系统在与网络安全相关的任务中变得更强，我们把确保这些进步被负责任地部署作为核心优先事项——让每一项能力提升都伴随更强的防护、更严格的访问控制，以及与安全社区的持续协作。

## 通过 trusted access 增强网络防御

安全团队在尝试模拟威胁行为者、分析恶意软件以支持修复，或对关键基础设施进行压力测试时，可能会遇到限制。我们正在开展一项 trusted access 试点，为符合条件的用户和组织消除这些摩擦，让可信的防御者能够使用前沿 AI 网络能力来加速网络防御。

初期该试点项目采用邀请制，面向有负责任漏洞披露记录的、经过审核的安全专业人士，以及有明确专业网络安全用例的组织。符合条件的参与者将获得我们最强模型用于防御性用例的访问权限，以支持合法的两用工作。

如果你是安全专业人士，或隶属于从事漏洞研究、获授权红队演练等合乎伦理的安全工作的组织，我们邀请你[在这里](https://docs.google.com/forms/d/e/1FAIpQLSea_ptovrS3xZeZ9FoZFkKtEJFWGxNrZb1c52GW4BVjB2KVNA/viewform)表达加入意向，并就你希望项目提供什么给出反馈。

## 结论

GPT‑5.2‑Codex 代表了先进 AI 在支持真实软件工程和网络安全等专门领域方面的一次进步——帮助开发者和防御者应对复杂、长时程的工作，并加强可用于负责任安全研究的工具。

通过逐步推出 GPT‑5.2‑Codex、让部署配套防护措施，并与安全社区紧密合作，我们力求在最大化防御影响的同时降低滥用风险。我们从这次发布中学到的东西，将直接指导我们随着软件和网络前沿的继续推进而如何逐步扩大访问。

## 作者

OpenAI
