---
title: "安全地索引大型代码库"
linkTitle: "安全索引大型代码库"
date: 2026-01-27
originalTitle: "Securely indexing large codebases"
sourceUrl: "https://cursor.com/blog/secure-codebase-indexing"
author: "Jeremy Stribling"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。

**内容摘要**：Cursor 介绍了支撑语义搜索的代码库索引机制，以及如何在组织内安全复用队友已有的索引。首次索引基于 Merkle 树，按文件内容和目录哈希检测变更并只同步差异分支；同一组织的代码库克隆平均有 92% 的相似度，因此新用户可先上传 simhash 在团队向量库中匹配已有索引，并借助 Merkle 树内容证明过滤结果，确保只能看到自己拥有的文件。效果方面，中位仓库的首次查询时间从 7.87 秒降到 525 毫秒，90 分位从 2.82 分钟降到 1.87 秒，99 分位从 4.03 小时降到 21 秒。

**保留理由**：提供了语义索引的增量同步、simhash 索引复用与内容证明授权机制，以及仓库规模相关的时延数据。

---
