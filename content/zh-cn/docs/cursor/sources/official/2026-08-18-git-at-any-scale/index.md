---
title: "Git at any scale：Cursor 的 Git 存储系统 Continuity 与 Origin"
linkTitle: "Continuity 存储架构"
date: 2026-08-18
originalTitle: "Git at any scale"
sourceUrl: "https://cursor.com/blog/git-at-any-scale"
author: "Vicent Martí"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 商业与规模]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行；原文存为 original.md。页面开头的 `<video>` 演示视频改写为视频占位行，不下载海报。

**内容摘要**：文章回顾了大规模托管 Git 的难点：packfile 与 DAG 导致分布式存储和网络文件系统方案难以扩展，GitHub 的 Spokes 以 packfile 级多副本复制和 3PC 共识为核心，但 3PC 横向扩展受限且运维复杂。Cursor 的 Continuity 以放在 S3 兼容对象存储中的 write-ahead log 为核心，push 只有在完全持久化后才被确认，并通过 S3 上的原子 compare-and-swap 使所有 push 线性化。系统无状态，本地 NVMe 上的仓库只是缓存，按需从 WAL 重建，利用 rendezvous hashing 路由；副本读取前用带 ETag 的条件 GET 校验，未变化时 S3 返回无 body 的 304（平均不到 10ms）。只有 primary 执行 compaction，副本下载已压缩的 pack 以带宽换 CPU；压力测试显示最高 100 个副本的读扩展保持线性，S3 Standard 可维持最高 120 pushes/s，S3 Express One Zone 超过 300 pushes/s。文末介绍 Cursor 的 Git 托管平台 Origin。

**保留理由**：完整披露 Cursor 自研 Git 存储架构 Continuity 的 WAL、共识、复制与压缩设计及吞吐实测，以及 Origin 的平台定位，是现有资料里没有的底层基础设施细节。
