---
title: "沙箱逃逸周"
linkTitle: "沙箱逃逸周总览"
date: 2026-07-20
originalTitle: "The Week of Sandbox Escapes"
sourceUrl: "https://www.pillar.security/blog/the-week-of-sandbox-escapes"
author: "Eilon Cohen, Dan Lisichkin, Ariel Fogel"
publisher: "Pillar Security（博客）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex, cursor, antigravity]
reprintUrl: "https://web.archive.org/web/20261129144548/https://www.pillar.security/blog/the-week-of-sandbox-escapes"
dateNote: "date 取页面 JSON-LD 的 datePublished；依据 Wayback 快照 20261129144548。"
---

{{< source-info >}}

**收录说明**：安全公司 Pillar Security 的博客，「The Week of Sandbox Escapes」系列的总览篇；文末介绍自家端点防护产品，属厂商推广，照录。系列中专讲 Codex CLI 的第 5 篇另收为 codex 社区资料，第 2 篇（Docker socket）另收为行业综合。原站对 curl 返回 TLS 握手中断，按用户授权改用 Wayback 快照（20261129144548）下载，用 extract.py 抽取；删去站点导航、作者头像与署名、日期行、头图、文末空的 FAQ 占位与「Maybe you will find this interesting」推荐。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：Pillar Research 在数月间发现并复现了 Cursor、Codex、Gemini CLI 和 Antigravity 的沙箱逃逸与边界绕过，称多数情况下 agent 并不直接突破沙箱，而是写下一个沙箱外的受信组件之后会运行、加载或扫描的东西。文章把发现归为四类失败模式：denylist 沙箱跟不上操作系统的复杂度、工作区配置实为可执行代码、「安全」命令只按名字放行、特权本地守护进程在沙箱之外。系列共 7 篇，总表逐篇列出平台、失败方式与厂商处理结果：Codex CLI 的 GitPwned 在 v0.95.0 修复并发放高危漏洞赏金，Cursor 的多个问题已修复（如 CVE-2026-48124），两个 Antigravity 问题被 Google 归为「Other valid security vulnerabilities」。文末列出安全团队应向厂商提的问题和一组防御建议。

**保留理由**：跨四个编程智能体的沙箱逃逸分类与各厂商处理结果总表，可与 Codex 的 Heapjack、Overpatch 披露对照。
