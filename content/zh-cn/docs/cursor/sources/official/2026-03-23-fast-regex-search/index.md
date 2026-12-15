---
title: "面向 Agent 工具的快速正则搜索索引"
linkTitle: "快速正则搜索索引"
date: 2026-03-23
originalTitle: "Fast regex search: indexing text for agent tools"
sourceUrl: "https://cursor.com/blog/fast-regex-search"
author: "Vicent Marti"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 功能更新]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：文章从 Agent 默认使用的 ripgrep 需要扫描全部文件、大型 monorepo 中一次 rg 调用常超过 15 秒的问题出发，介绍为文本搜索建立本地索引的思路。内容回顾了 n-gram 倒排索引、后缀数组、带概率掩码的 trigram 索引和稀疏 n-gram 等方案，并说明 Cursor 选择在用户机器上构建和查询索引，索引状态基于 Git 提交，用户与 Agent 的改动作为叠加层保存。为控制编辑器内存占用，索引拆成存放 posting list 的文件和存放 n-gram 哈希及偏移的有序表，编辑器只对查找表做 mmap 并用二分查找定位。文章最后展示了在 Composer 2 工作流中加入该索引带来的时间节省。

**保留理由**：详细梳理了正则搜索索引的算法演进、本地化与增量同步设计、磁盘与内存布局，以及和 Agent 工作流的结合方式。

---
