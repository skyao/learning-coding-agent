---
title: "用一队并行的 Claude 构建 C 编译器"
linkTitle: "并行 Claude 写 C 编译器"
date: 2026-02-05
originalTitle: "Building a C compiler with a team of parallel Claudes"
sourceUrl: "https://www.anthropic.com/engineering/building-c-compiler"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, Agent 循环, 实测评测, 运行环境]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：作者让 16 个 agent 并行从零编写基于 Rust 的 C 编译器，历经近 2,000 个 Claude Code 会话、约 $20,000 API 费用，产出 10 万行代码，能在 x86、ARM 和 RISC-V 上构建 Linux 6.9。harness 用 bash 循环反复调用 claude --dangerously-skip-permissions，每个 agent 在独立 Docker 容器中工作，通过向 current_tasks/ 写文本文件「加锁」认领任务，并经共享的 git 仓库合并，没有编排 agent。经验包括：测试验证器必须近乎完美、输出要避免污染上下文并考虑 Claude 的「时间盲区」（--fast 抽样）、Linux 内核这类单一大任务用 GCC 作为已知良好的 oracle 拆分并行，以及设置去重、性能、代码质量等专门角色。局限是缺少 16 位 x86 编译器、自有汇编器和链接器，生成代码效率低于关闭优化的 GCC；Opus 4.6 共消耗 20 亿输入 token 和 1.4 亿输出 token。

**保留理由**：给出多 agent 并行的最简实现（容器、git 锁、无编排者）和 harness 设计经验，并有成本与上限的实测数据，对研究多智能体与长时间自主运行有直接参考价值。
