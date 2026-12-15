---
title: "OpenCode 2.x 通过 /api/fs/read/ 的远程代码执行漏洞（GHSA-6rrh-crf8-pfvx）"
linkTitle: "2.x 远程代码执行公告"
date: 2026-12-12
originalTitle: "Remote code execution in OpenCode 2.x via /api/fs/read/"
sourceUrl: "https://github.com/anomalyco/opencode/security/advisories/GHSA-6rrh-crf8-pfvx"
altUrls: []
author: "christophetd"
publisher: "OpenCode（Anomaly）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 OpenCode 官方仓库安全公告 GHSA-6rrh-crf8-pfvx 的正文（description），原文存为 `original.md`；公告元数据不在正文中，据 API 字段写入本说明与摘要：严重性 high，受影响 npm 包 `@opencode/cli` 为 2.0.0 至 2.2.6 之前，修复版本 2.2.6，报告者 christophetd，CWE-79 与 CWE-693，尚无 CVE 编号和 CVSS 分数。公告正文注明由人工撰写，含完整 PoC HTML。

**内容摘要**：GitHub 安全公告 GHSA-6rrh-crf8-pfvx 披露 OpenCode 2.x 的远程代码执行漏洞，严重性 high，影响 npm 包 `@opencode/cli` 2.0.0 至 2.2.6 之前，2.2.6 已修复，报告者为 christophetd，尚无 CVE 编号或 CVSS 分数。漏洞串联两个本地 API 端点：`GET /api/fs/read/FILE?location[directory]=DIR` 按文件扩展名返回内容且不带 `Content-Security-Policy`、`X-Content-Type-Options`、`Content-Disposition` 等安全头，`POST /api/shell` 可执行任意命令。任意 HTTPS 网页可先让浏览器把恶意 HTML 下载到用户的 `Downloads` 目录，再顶层跳转到 `http://127.0.0.1:49374/api/fs/read/malicious.html?location[directory]=Downloads`，使浏览器在 OpenCode Web UI 源下执行该页面脚本，并以 `credentials: "include"` 调用 `/api/shell`。利用前提是浏览器在过去 30 天内完成过 `opencode pair`（公告也提到缓存了有效 HTTP Basic 凭据的情况），因为 2.x 的 Web UI 在后台持续运行；公告没有给出 CVSS 分数，但附有完整 PoC HTML。

**保留理由**：记录 OpenCode 2.x 本地后台服务把文件读取接口与 shell 执行接口暴露给浏览器页面时的完整利用链、受影响版本和修复版本，补充了首批未收的官方安全公告，可用于分析本地常驻 server 的攻击面。

---
