---
title: "用 Grok Build 加速后量子密码迁移"
linkTitle: "后量子密码迁移"
date: 2026-12-04
originalTitle: "Migrate to Post-Quantum Cryptography with Grok Build"
sourceUrl: "https://grok.com/news/post-quantum-migration-with-grok-build"
reprintUrl: "https://web.archive.org/web/20261209214819/https://grok.com/news/post-quantum-migration-with-grok-build"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 功能更新, 开放与价格]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:48:19 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:48:19 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。

**内容摘要**：在 12 月 2 日 NSA 敦促组织立即加速向后量子密码（PQC）迁移的背景下，Grok Build 推出 Post-Quantum Upgrade Project 模板，由协调智能体对照建议的六项行动审计代码库、生成迁移计划并开出升级 PR。该模板会标记弱算法（包括 P-384 和 P-521 之外的椭圆曲线、EdDSA、废弃的 Diffie-Hellman 组以及低于 3072 位的 RSA 密钥），并要求迁移到 TLS 1.3、后量子或混合密钥交换、后量子 CA 与根信任、重签证书与软件包、更新依赖及处置无法升级的系统。Security Review 智能体现在会标记削弱后量子保护的 PR，Vulnerability Remediation 则扫描整个仓库并为现有缺口提出补丁。截至 2026 年 12 月 2 日有效的付费 Teams 和 Enterprise 组织在 2027 年 1 月 31 日前从该模板启动项目，每个组织可获得一次性 $1,000 Grok 额度，额度仅用于该项目内的 Grok 模型用量、发放后 30 天内有效。前向部署工程师可帮助连接云环境、执行初始审计和搭建项目工作流。

**保留理由**：提供 PQC 迁移的六步审计流程、Grok Build 安全智能体更新、额度优惠与适用条款细节。

---
