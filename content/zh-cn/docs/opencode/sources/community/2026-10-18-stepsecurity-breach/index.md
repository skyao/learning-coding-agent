---
title: "OpenCode 安全泄露：蒸馏攻击波及关联 AI 提供商的 Console 用户"
linkTitle: "泄露事件安全分析"
date: 2026-10-18
originalTitle: "OpenCode Security Breach: Distillation Attack Hit Console Users With Linked AI Providers. How to Find OpenCode on Developer Machines and Respond"
sourceUrl: "https://www.stepsecurity.io/blog/opencode-security-breach"
altUrls: []
author: "Ashish Kurmi"
publisher: "StepSecurity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去文末介绍自家 Dev Machine Guard 的推广段。

**内容摘要**：StepSecurity 于 2026 年 10 月 18 日发布的安全厂商分析。OpenCode 当日披露一起被其称作大规模蒸馏攻击的事件，影响 OpenCode Console 用户中的 1.4%，即关联了外部 AI 提供商的那部分用户，涉及提供商为 Anthropic、OpenAI 和 Google；公司称当天上午已邮件通知全部受影响用户，未收到邮件即未受影响，事件仍在进行，尚未公布根因或哪些数据被访问。文章指出 OpenCode 未公布受影响版本清单，影响取决于是否持有 Console 账户并关联了外部提供商，而非 CLI 的具体版本；关联凭据在 macOS 与 Linux 存于 `~/.local/share/opencode/auth.json`，Windows 存于 `%USERPROFILE%\.local\share\opencode\auth.json`。给出的处置步骤是：确认是否收到邮件、查看 `auth.json` 中关联了哪些提供商、轮换 Anthropic、OpenAI、Google 的 key 并检查用量中的异常请求。

**保留理由**：作为第三方安全厂商，明确区分 Console 与 CLI 的影响范围，给出凭据落盘的确切路径和可执行的清点、轮换步骤，补充了媒体报道与官方公告里没有的响应口径。

---
