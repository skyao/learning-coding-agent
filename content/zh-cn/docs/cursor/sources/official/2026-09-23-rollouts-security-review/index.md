---
title: "Rollouts 与 Security Review"
linkTitle: "Rollouts"
date: 2026-09-23
originalTitle: "Bots for the last mile: Rollouts, Security Review"
sourceUrl: "https://cursor.com/blog/rollouts-and-security-reviewer"
author: "Rustam Lalkaka"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [协作流程, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。开头演示 GIF 写成一行视频占位并保留 MP4 原地址。

**内容摘要**：Cursor 发布两个软件开发 bot：Rollouts 跟踪一次改动从 PR 到生产的全过程，合并前读 diff 写出监控计划，部署后对照部署前基线比较指标，发现回归时按配置通知作者、暂停渐进发布或开出待批准的 revert PR；Security Reviewer 在每个 PR 上结合整个代码库阅读改动，报告漏洞并给出解释与修复建议。Rollouts 的强项包括捕捉只影响单区域单端点的回归、区分预期效果与回归、在合并前指出缺失的埋点；接下来会加入 feature flag 集成和对 release train、deploy freeze 的感知。Security Reviewer 覆盖注入、认证授权缺失、提交到源码的密钥、不安全反序列化与未校验跳转、引入已知漏洞的依赖、基础设施不安全默认值等类别，每条发现带严重级别、攻击路径与一键修复。文中称其把平均评审时间从 4.8 分钟降到 3.8 分钟，评论接受率从 45–50% 提升到 60–70%。两者即日起在 Teams 与 Enterprise 套餐提供。

**保留理由**：给出了「最后一公里」两个 bot 的具体工作机制、Rollouts 的监控计划与回归处置路径，以及评审时长和评论接受率这组内部效果数据，是 Cursor 自动化代码交付链条的关键一环。
