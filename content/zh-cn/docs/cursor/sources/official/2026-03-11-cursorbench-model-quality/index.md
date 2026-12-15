---
title: "用 CursorBench 比较模型质量"
linkTitle: "CursorBench 模型评测"
date: 2026-03-11
originalTitle: "How we compare model quality in Cursor"
sourceUrl: "https://cursor.com/blog/cursorbench"
author: "Naman Jain"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。

**内容摘要**：Cursor 介绍其线上与线下结合的模型评测流程：线下使用基于工程团队真实 Cursor 会话的内部评测集 CursorBench，线上面向真实流量做受控分析。CursorBench 通过 Cursor Blame 从提交代码追溯到原始 Agent 请求来收集任务，衡量正确性、代码质量、效率和交互行为，并用短描述和 agentic grader 评分。文章指出公开基准在对齐、评分和污染方面的局限，提到 OpenAI 因前沿模型可凭记忆复现 gold patch、近 60% 未解决题目测试有缺陷而停止报告 SWE-bench Verified。从初版到 CursorBench-3，问题规模按代码行数和平均文件数约翻倍，评测集每几个月刷新一次；文中还说明 2026 年 5 月已更新到问题更难的 CursorBench 3.1。

**保留理由**：提供了 CursorBench 的任务来源、评测维度、公开基准的局限分析，以及版本更新与规模变化的时间线。

---
