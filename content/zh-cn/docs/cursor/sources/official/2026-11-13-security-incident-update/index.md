---
title: "安全事件调查更新"
linkTitle: "安全事件更新"
date: 2026-11-13
originalTitle: "An update on our recent security incident"
sourceUrl: "https://cursor.com/blog/security-incident-update"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该篇无图片。加粗段落按原文保留。

**内容摘要**：Cursor 对 10 月 29 日安全事件给出调查更新，称绝大多数客户未受影响。起点是 Fireworks 泄露了 Cursor 签发给它的访问密钥，攻击者据此从只读存储桶复制主要用于 2025 年、非 Privacy Mode 会话的 coding agent 轨迹，其中少量轨迹含未脱敏凭据，不到 0.01% 的客户 API 凭据暴露；攻击者由此进入部分 SaaS 工具，访问了归档的非生产源码仓库、有限的客服数据、用量指标和部分 agent 对话摘要。10 月 29 日攻击者用窃得凭据把恶意 Claude Code 扩展放进市场缓存，最多 5,000 名用户可能收到，持续约 11 小时。Cursor 已把推理流量迁离 Fireworks、轮换全部暴露凭据、重建扩展市场、加入密钥扫描并重新部署生产基础设施。

**保留理由**：官方对同一事件的完整事后复盘，串起 Fireworks 密钥泄露、存储桶数据、SaaS 横向移动、扩展市场投毒的时间线与暴露比例，并给出「未受影响」清单，是判断事件范围与责任边界的一手依据。
