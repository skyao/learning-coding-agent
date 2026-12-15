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
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 安全, Agent 循环]
products: [codex]
dateNote: "date 取页面显示的日期 October 30, 2025。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。原文开头附有 2026-03-06 更新说明：Aardvark 已更名为 Codex Security，并以研究预览版提供，通过 Codex web 向 ChatGPT Enterprise、Business 和 Edu 客户推出（第 8–10 行）；文中的漏洞发现代理工作流图已存档为 images/img-01-24df9c.svg。待翻译。

**内容摘要**：OpenAI 宣布推出 Aardvark，一个由 GPT‑5 驱动、处于私有测试阶段的智能体安全研究员，面向开发者和安全团队大规模发现并修复安全漏洞。Aardvark 不依赖 fuzzing 或软件组成分析等传统程序分析技术，而是通过 LLM 推理和工具使用理解代码，按“分析—提交扫描—验证—修复”的多阶段流水线工作，并在隔离沙箱中验证可利用性、通过 Codex 生成补丁，集成 GitHub、Codex 和现有工作流。在“golden”仓库的基准测试中，Aardvark 识别出 92% 的已知和人工引入漏洞；在开源项目中，它发现并负责任披露的漏洞中有 10 个获得 CVE 编号。原文还提到，2024 年报告了超过 40,000 个 CVE，OpenAI 的测试显示约 1.2% 的提交会引入缺陷。原文开头标注 2026-03-06 更新：Aardvark 已更名为 Codex Security，并以研究预览版提供。

**保留理由**：提供 Aardvark 原始发布、多阶段漏洞发现流程和私有测试安排的一手说明，并包含 92% 基准召回率、开源项目 10 个 CVE、2024 年 40,000 多个 CVE 和约 1.2% 提交引入缺陷等数据，以及更名为 Codex Security 的更新说明。
