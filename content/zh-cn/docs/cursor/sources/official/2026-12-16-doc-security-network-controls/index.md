---
title: "网络控制"
linkTitle: "网络控制"
date: 2026-12-16
originalTitle: "Network controls"
sourceUrl: "https://docs.grok.com/build/agents-window/security/network-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 有两种方向相反的网络控制：入站的 IP allowlist 限制成员可从哪些地址登录和调用，出站的 Network access control 限制 agent 可连接的地址；IP allowlist 和团队网络访问列表仅在 Enterprise 计划提供。IP allowlist 最多 1,000 条 IPv4/IPv6 地址或 CIDR 条目，不接受域名和覆盖全部地址的范围，新列表默认开启 Shadow mode，关闭并确认 Enforce 后才真正拒绝列表外请求并返回 403；组织策略启用并执行后会替换各团队自己的 allowlist。Agent 网络访问的团队列表包括沙箱允许目的地、始终阻止的 Blocked domains and IPs 以及 Cloud Agent 允许目的地，Cloud Agent 还有 Allow all network access、Defaults + team allowlist、Team allowlist only 三种模式，其中 Team allowlist only 需 Enterprise，企业团队默认锁定网络策略，其他团队默认不锁定。组织可维护最多 50,000 个域名、最大 8 MB 的域名阻止列表，对新创建、fork 和重建的 Cloud Agent 生效，运行中的 agent 保持启动时的策略；自托管机器使用自身的网络、防火墙和代理。

**保留理由**：记录了 IP allowlist、组织阻止列表和 Agent 网络访问策略的条目上限、生效模式、默认锁定与适用范围边界。
