---
title: "agent swarm 与新的模型经济学"
linkTitle: "agent swarm 经济学"
date: 2026-07-20
originalTitle: "Agent swarms and the new model economics"
sourceUrl: "https://cursor.com/blog/agent-swarm-model-economics"
author: "Wilson Lin"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。开头的演示 GIF 写成一行视频占位并保留 MP4 原地址；正文部分图表在页面里重复渲染，图片文件也成对出现，按原文保留。

**内容摘要**：Cursor 用「从零按文档用 Rust 实现 SQLite」这一任务对比新旧两版 agent swarm，新 swarm 在每种模型组合上都更好：用 Grok 4.5 时四小时达到 80%，旧 swarm 在第二小时前就失控被暂停。新系统为支撑高频提交自建了版本控制系统，旧浏览器 swarm 峰值约每小时 1,000 次提交，新系统约每秒 1,000 次。文章列出并给出对策的五类失效模式是 split-brain 设计、planner 争用、合并冲突、巨型文件与代码僵化，另加多视角 review 与由 agent 自维护的 Field Guide。评测按 sqllogictest 打分，四小时截止时新 swarm 在 73%–85%，旧的在 11%–77%，所有新组合最终都通过 100%。成本差异极大：Opus 4.8 规划配 Composer 2.5 执行约 $1,339，全用 GPT-5.5 约 $10,565；worker 承担至少 69% 的 token，多数运行超过 90%，但规划 token 单价更高，Opus 规划约占三分之二成本。

**保留理由**：同时给出一手工程细节（自建 VCS、五类协调失效及修法、review lens）与可对照的运行数据（提交率、冲突数、crate 数、代码行数、各模型组合成本），是理解多 agent 编排与模型经济学最完整的一篇。
