---
title: "两次逃出 OpenAI Codex 沙箱"
linkTitle: "两次逃出 Codex 沙箱"
date: 2026-09-15
originalTitle: "Escaping the OpenAI Codex sandbox, twice"
sourceUrl: "https://accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/"
altUrls: ["https://www.accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/"]
author: "Oren Yomtov"
publisher: "Accomplish AI（博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：漏洞发现方 Accomplish AI 的博客，作者 Oren Yomtov 是该公司首席安全研究员；文末「How we built Accomplish」一节介绍自家产品把整个 agent 放进 VM 运行，属厂商推广，照录。直接下载网页，用 extract.py 抽取；删去作者头像、日期行与封面图。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：Accomplish 于 2026 年 8 月 12 日向 OpenAI 报告两种逃出 Codex 沙箱的方法，均在八天内修复。Overpatch 位于开源 Codex CLI：workspace-write 模式下 apply_patch 对补丁中每个路径的父目录授予写权限，补丁里多写一行指向 /tmp 的路径就能拿到对 / 的写权限，再借符号链接写入 .zshrc。Heapjack 位于 Codex Desktop 安装的 node_repl 工具：它在无沙箱的进程里用两个 V8 vm 上下文区分可信与不可信代码，区分两者的令牌放在共享堆中，不可信代码读出令牌后经同一条管道发请求，在 read-only 模式下不弹任何审批即可执行无沙箱命令。修复版本为 Codex Desktop 26.818.21641 与 Codex CLI 0.149.0。作者总结两者同一个问题：执行限制的组件位于被限制的环境之内。

**保留理由**：漏洞发现方的一手技术细节（apply_patch 的权限推导、node_repl 的上下文与令牌机制），是 Codex 沙箱设计的失败案例。
