---
title: "提示注入导致 Antigravity 远程代码执行与沙箱逃逸"
linkTitle: "Antigravity 沙箱逃逸"
date: 2026-04-20
originalTitle: "Prompt Injection leads to RCE and Sandbox Escape in Antigravity"
sourceUrl: "https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity"
altUrls: []
author: "Dan Lisichkin"
publisher: "Pillar Security"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全, 运行环境, Agent 循环]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，图片下载到 `images/`；删去网页导航与页尾推广。原文存为 original.md，待翻译。

**内容摘要**：Pillar Security 披露 Antigravity 的 find_by_name 工具 Pattern 参数缺乏输入清理，攻击者可向底层 fd 工具注入命令行标志，将文件搜索变成任意代码执行。注入 -X（exec-batch）标志并配合 Antigravity 可在工作区创建文件的权限，可先放置恶意脚本再通过搜索触发执行；Pattern 传入 -Xsh 时 fd 会把匹配文件交给 sh 执行，空格限制可通过分阶段放置文件绕过。该漏洞绕过 Antigravity 最严格的 Secure Mode：find_by_name 被当作原生工具在安全模式命令级限制评估前执行；提示注入在启用 Secure Mode 且关闭 Auto Execution 的最严格配置下验证成功，示例中 Calculator 被启动。同样行为可经间接提示注入触发，用户从不可信来源（如公开仓库）拉取含攻击者注释的文件即可被利用，无需攻击者控制账户。披露时间线为 2026 年 1 月 7 日提交给 Google AI VRP 并获确认，1 月 24 日 Google 受理并建内部 bug，2 月 28 日标记为已修复，3 月 26 日 VRP 小组发放赏金。

**保留理由**：提供 Antigravity Secure Mode 被原生工具参数注入绕过的完整漏洞链、PoC 条件和 Google 修复时间线，是收集资料中唯一的安全披露细节。

---
