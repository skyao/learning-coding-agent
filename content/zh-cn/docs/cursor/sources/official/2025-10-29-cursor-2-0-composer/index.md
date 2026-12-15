---
title: "发布 Cursor 2.0 与 Composer"
linkTitle: "Cursor 2.0"
date: 2025-10-29
originalTitle: "Introducing Cursor 2.0 and Composer"
sourceUrl: "https://cursor.com/blog/2-0"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 模型, 产品形态, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 发布 2.0 版本，同时推出其首个编码模型 Composer 和围绕多 agent 设计的新界面。Composer 比同等智能水平的模型快 4 倍，多数轮次在 30 秒内完成，训练中使用了包含全代码库语义搜索在内的工具。新界面以 agent 而非文件为中心，可通过 git worktrees 或远程机器并行运行多个 agent 而不互相干扰。Cursor 2.0 还在改进代码审查与测试流程，并推出原生浏览器工具，让 Cursor 能测试自身工作并迭代直至得到正确结果。

**保留理由**：概括了 Cursor 2.0 的 Composer 模型、多 agent 界面、并行运行机制及浏览器工具。

---

发布 Cursor 2.0 与 Composer

今天，我们发布两项重大更新，让 Cursor 成为与智能体（agent）协作的最佳场所：我们的首个编码模型 Composer，以及用于并行处理多个智能体的新界面。

[视频：演示（Mux 播放 ID 2W2j2u1tbSRruMvH2397JtYaL1bTPE1zC022EUELcrTU）](https://stream.mux.com/2W2j2u1tbSRruMvH2397JtYaL1bTPE1zC022EUELcrTU.m3u8)

## 介绍 Composer

Composer 是一个前沿模型，比同等智能水平的模型快 4 倍。

该模型专为 Cursor 中的低延迟智能体编码（agentic coding）而构建，大多数轮次在 30 秒内完成。早期测试者发现能够用该模型快速迭代非常令人愉悦，并且信任它来完成多步骤编码任务。

Composer 在[训练](https://cursor.com/blog/composer)时使用了一组强大的工具，包括全代码仓库语义搜索（codebase-wide semantic search），这使它更擅长理解和在大型代码库中工作。

![](images/img-01-6f5725.png)![](images/img-02-baa113.png)

## 多智能体界面

打开 Cursor 时你会注意到的第一件事是我们的新界面。

它更聚焦，并且从底层开始就是围绕智能体而非文件设计的。因此你可以专注于你想要的结果，而让智能体处理细节。当你需要深入代码时，仍然可以在新布局中轻松打开文件，或者切换回经典的 IDE。

![](images/img-03-cc9c31.jpg)

Cursor 2.0 让并行运行多个智能体变得容易，它们不会相互干扰，由 git 工作树（git worktrees）或远程机器提供支持。我们甚至发现，让多个模型尝试同一个问题并挑选最佳结果，可以显著改善最终输出，尤其是在更困难的任务上。

随着我们越来越多地用智能体编码，我们看到出现了两个新的瓶颈：评审代码和测试改动。在 Cursor 2.0 中，我们也开始解决这两个问题。我们让快速评审智能体所做的改动、以及在需要时深入代码变得容易得多。我们还构建了一个原生浏览器工具，让 Cursor 可以测试自己的工作并不断迭代，直到产生正确的最终结果。

## 开始构建

Cursor 2.0 现已推出：[cursor.com/download](http://cursor.com/download)。

查看完整的[更新日志（changelog）](https://cursor.com/changelog/2-0)以了解所有功能。
