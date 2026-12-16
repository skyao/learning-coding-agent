---
title: "允许列表与拒绝列表"
linkTitle: "允许列表与拒绝列表"
date: 2026-12-16
originalTitle: "Allowlist and denylist"
sourceUrl: "https://antigravity.google/docs/ide/allowlist-denylist/"
altUrls: ["https://antigravity.google/docs/ide/allowlist-denylist.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity 浏览器子代理的 Browser Actuation Rules，可预先设置允许或拒绝子代理打开网站及下载文件的域名。子代理访问无规则的站点时会弹出 Allow executing actions on this URL? 提示，选项包括本次任务允许、本会话允许、始终允许该域名加入允许规则以及拒绝。内置浏览器代理触发文件下载时（v2.31.0+）会显示 Allow the browser agent to download a file? 提示，data: 和 blob: 下载始终要求一次性批准，可执行或活动标记文件类型自动阻止。规则分为 Execute URLs（execute_url）和 Download files（download_url）两类，可在 Antigravity App（v2.30.0+）或 Antigravity IDE（v2.6.0+）设置中的 Browser Actuation Rules 编辑。规则匹配域名及其常规子域名、不匹配路径，跨源重定向每一跳都会检查，Deny 优先于 Allow（包括 Turbo 权限预设下），localhost 按端口隔离，Google 敏感子域名需单独显式规则且登录和支付主机保持阻止；组织管理员设置的域名以 Organization Allowed Domains (Read-Only) 只读显示。

**保留理由**：列出 Browser Actuation Rules 的两类规则、优先与匹配规则（含按端口隔离 localhost 和 Google 敏感子域名例外）以及相关版本号，其他资料未提供。
