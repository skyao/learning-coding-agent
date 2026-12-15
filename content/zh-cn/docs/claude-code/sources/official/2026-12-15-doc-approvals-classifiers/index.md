---
title: "文档：Claude Approvals classifiers"
linkTitle: "Approvals 分类器"
date: 2026-12-15
originalTitle: "Claude Approvals classifiers"
sourceUrl: "https://code.claude.com/docs/en/approvals-classifiers"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 模型, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：在 Claude Approvals 中，classifier 针对变更回答一个问题（如 Code Review 是否通过或变更风险高低），规则可据其答案决定谁必须批准，例如仅当 classifier 评为 low risk 时只需一人。Anthropic 提供 claude/code_review（答案 pass 或 fail，另可读 severity：none、minimal、high）和 claude/diff（trivial、same_intent、different，用于 reuse）；自定义 classifier 是默认分支 .claude/classifiers/<name>/ 下含 def.yml 的文件夹，在策略中写作 repo/<name>，示例 change_risk 使用 model: opus 并输出 low、medium、high。def.yml 最大 64 KiB，必须含 version 1、description（最多 1,000 字符）、model 和 prompt（或用单独的 prompt.md，最大 512 KiB），可选 outputs、inputs、tools、budget；budget 默认 time 600 秒（最大 3600）和 cost 10 美元（最大 10）。调用模型的运行按 token 计入组织 usage credits，包括 observe 模式、advisory 下的运行和以无答案结束的运行；自定义 classifier 默认单次成本上限为 10 美元，可在 def.yml 用 budget: { cost: 5 } 降低，或在 Organization settings > Usage 设置 classifier 运行的月度支出上限。运行无答案时条件读到 incomplete（自行结束且无可用答案，如达到时间或成本限制）或 error（未能启动、中断或超过检查等待）；修改 def.yml 或 prompt.md 合并到默认分支后，开放 PR 下次评估会丢弃此前的答案并可能重新运行 classifier。

**保留理由**：详述内置与自定义 classifier 的定义文件键、用例与条件写法、工具权限、预算限制和计费规则。
