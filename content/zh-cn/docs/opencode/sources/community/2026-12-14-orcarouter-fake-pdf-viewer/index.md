---
title: "OrcaRouter 对假 PDF 查看器无人值守运行 OpenCode 的分析"
linkTitle: "OrcaRouter 事故分析"
date: 2026-12-14
originalTitle: "Microsoft: Fake PDF Viewer Ran OpenCode Unattended"
sourceUrl: "https://www.orcarouter.ai/blog/2026-12-08-clickfix-opencode-agent-browser-stealer"
altUrls: []
author: "Rowan Sterling"
publisher: "OrcaRouter"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, Agent 循环]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载 OrcaRouter 博客页面，用脚本抽取正文容器 `div.blog-prose`（删去网站的目录、侧栏与推广区块），正文图片下载到 `images/`。文章分析 Microsoft Threat Intelligence 2026-12-08 的 ClickFix 报告，并引用 The Hacker News、CSO Online、BleepingComputer 的后续报道与观点；作者为 Rowan Sterling，发布方 OrcaRouter 是提供模型路由的厂商。页面 URL 的 slug 含 `2026-12-08`，页面标注的发布日期为 2026-12-14，本文按页面日期填写。

**内容摘要**：文章复述 Microsoft 报告的 ClickFix 攻击链：伪造的加密货币价格页面用假 reCAPTCHA 诱导用户在运行框执行 PowerShell，安装伪装成 PDF Viewer 的浏览器扩展，并部署在无人值守、自动批准权限下运行 OpenCode 的 PowerShell 任务运行器，使用 `opencode/big-pickle` 等免费模型并按设备提供 `prompt.md`。文章把 Microsoft 的说法分为已证实、推断和未说明三类：扩展与脚本的路径、扩展 ID、命令与控制地址和哈希有代码级证据；攻击动机属于推断；Microsoft 没有给出攻击者、开始时间或受害设备数量，并指出 CSO Online、BleepingComputer、The Hacker News 的报道都转述同一篇 Microsoft 博客。文章还引用 The Hacker News 的报道称主域名 `wln[.]ink` 注册于 2026-09-22，并提到 CloudSEK 2026-11-29 关于 Rhysida 关联人员使用 OpenCode 的报告，以及 CSO Online 采访的分析师对编码智能体作为「super-LOLBins」和监控 `OPENCODE_CONFIG` 等检测建议的评论。

**保留理由**：把 Microsoft 报告拆成已证实、推断与未说明三类，补充域名注册日期和其他报道的引语，并给出 OpenCode 相关事件的脉络，可用于分析攻击事件中一手证据与二手转述的边界。
