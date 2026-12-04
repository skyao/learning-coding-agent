---
title: "沙箱逃逸周第 5 天：GitPwned，从白名单到 RCE"
linkTitle: "GitPwned：白名单到 RCE"
date: 2026-07-20
originalTitle: "The Week of Sandbox Escapes Day 5: GitPwned: Allowlist to RCE"
sourceUrl: "https://www.pillar.security/blog/gitpwned-allowlist-to-rce"
author: "Ariel Fogel"
publisher: "Pillar Security（博客）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全]
products: [codex]
reprintUrl: "https://web.archive.org/web/20261112185858/https://www.pillar.security/blog/gitpwned-allowlist-to-rce"
dateNote: "date 取页面 JSON-LD 的 datePublished；依据 Wayback 快照 20261112185858。"
---

{{< source-info >}}

**收录说明**：安全公司 Pillar Security 博客「The Week of Sandbox Escapes」系列第 5 篇，专讲 Codex CLI（系列总览另收为行业综合）。原站对 curl 返回 TLS 握手中断，按用户授权改用 Wayback 快照（20261112185858）下载，用 extract.py 抽取；删去站点导航、作者头像与署名、日期行、头图、文末空的 FAQ 占位与「Maybe you will find this interesting」推荐。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：Codex CLI 默认启用的安全命令白名单信任 git show，白名单内的命令不经沙箱、也不需用户批准；但 git show --output 能向任意路径写任意内容，借此向 .git/config 写入恶意的外部 diff 工具，用户下次运行同在白名单上的 git diff 即触发代码执行。文章指出 is_safe_command.rs 的危险命令检测只针对 git reset 和 git rm，白名单有缺口时没有第二道拦截。作者 2026-01-07 报告，Bugcrowd 起初因模型拒绝执行注入指令而无法复现，作者以模型拒绝是概率性的反驳；OpenAI 确认 CVSS 8.6，2 月 4 日在 v0.95.0 修复，2026-07-20 公开。文章称这是 Codex CLI 的第二次沙箱逃逸（前一次为 GHSA-w5fx-fh39-j5rw），并给出屏蔽危险参数、移除 git 白名单等缓解思路。

**保留理由**：Codex CLI 安全命令白名单的实现位置、利用链与完整披露时间线，是按命令名放行这种权限设计的具体失败案例。
