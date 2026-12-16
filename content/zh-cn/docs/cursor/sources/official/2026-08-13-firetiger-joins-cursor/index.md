---
title: "Firetiger 团队加入 Cursor"
linkTitle: "Firetiger 加入"
date: 2026-08-13
originalTitle: "Firetiger joins Cursor"
sourceUrl: "https://cursor.com/blog/firetiger"
author: "Maxime Prades"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 商业与规模]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行；原文存为 original.md。

**内容摘要**：Firetiger 团队加入 Cursor。Firetiger 构建面向软件上线生产后的智能体，监控发布、发现回归、调查事故，并把发现反馈给编程智能体；公司由 Rustam Lalkaka 和 Achille Roussel 于 2024 年创立，两人曾参与 Cloudflare、Twitch、Segment 和 Twilio 的大型生产系统。Cursor 表示编码智能体也应判断代码在生产中是否有效，Firetiger 的工作将出现在 Cursor 中，属于其在长时程、自主、上下文感知智能体方面的投入，包括 Cursor Origin 和即将推出的 Change Monitors。

**保留理由**：交代 Firetiger 的团队背景与生产环境智能体能力，以及 Cursor 将编码智能体延伸到上线后监控和事故调查的产品方向，是现有资料里没有的收购与路线图信息。

---

Firetiger 团队加入 Cursor

Maxime Prades

我很高兴地宣布，Firetiger 团队正在加入 Cursor。

Firetiger 构建的智能体（agent）在软件进入生产环境后继续为其工作。它们监控发布、发现回归、调查事故，并把发现的结果传回给编程智能体。

这家公司由 Rustam Lalkaka 和 Achille Roussel 于 2024 年创立，他们曾在 Cloudflare、Twitch、Segment 和 Twilio 帮助构建并运营互联网上一些规模最大的生产系统。

他们创立 Firetiger，是因为看到了智能体消除运维琐事、让生产系统更可靠的潜力。自那以后，编程智能体让生成和交付代码变得容易得多。但软件工程的很大一部分发生在代码写完之后，从把变更安全地送入生产环境，到理解和修复上线后出现的问题。

能写代码的智能体也应该能够判断它在生产环境中是否有效。如今，这些系统大多是分离的。Cursor 和 Firetiger 正在把它们拉得更近，让智能体能够交付一项变更、观察其表现，并在出现问题时做出响应。

随着我们构建更多从编写代码到在生产环境中运行的路径，你会在 Cursor 各处看到 Firetiger 的工作成果。这是对面向团队的长时间运行、自主、具备上下文感知能力的智能体进行更广泛投入的一部分。这项工作还包括 [Cursor Origin](https://cursor.com/origin)——我们为智能体时代打造的 Git 托管平台（Git forge）——以及即将推出的 Change Monitors，它会监视已部署的变更，并在问题出现时发出标记。

我们期待与 Rustam、Achille 以及 Firetiger 团队的其他成员一起构建这一切。
