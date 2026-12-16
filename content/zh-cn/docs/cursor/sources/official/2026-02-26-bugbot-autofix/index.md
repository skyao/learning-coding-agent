---
title: "Bugbot Autofix 闭环代码审查"
linkTitle: "Bugbot Autofix"
date: 2026-02-26
originalTitle: "Closing the code review loop with Bugbot Autofix"
sourceUrl: "https://cursor.com/blog/bugbot-autofix"
author: "Jon Kaplan"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [功能更新, 多智能体, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 为其代码审查智能体 Bugbot 增加 Autofix 功能，可发现并自动修复 PR 中的问题。Bugbot Autofix 会启动云智能体，在各自虚拟机中独立测试软件，超过 35% 的 Autofix 改动被合并进原始 PR。Autofix 已脱离测试阶段，向所有 Bugbot 用户开放。过去六个月中，每次运行平均识别的问题数量几乎翻倍，解决率从 52% 提升至 76%；未来计划让团队配置自定义自动化，并让 Bugbot 验证自身发现、做深度研究和持续扫描代码库。

**保留理由**：提供 Bugbot Autofix 的云智能体自动修复机制、35% 合并率与问题解决率变化等一手数据。
