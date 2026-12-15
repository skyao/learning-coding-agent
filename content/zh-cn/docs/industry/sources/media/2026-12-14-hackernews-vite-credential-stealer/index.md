---
title: "攻击者利用 Vite 严重漏洞植入后门，瞄准 Claude Code 与 Codex"
linkTitle: "Vite 漏洞瞄准 AI 编程工具"
date: 2026-12-14
originalTitle: "Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex"
sourceUrl: "https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html"
author: "Ravie Lakshmanan"
publisher: "The Hacker News"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code, codex, antigravity, opencode]
reprintUrl: "https://web.archive.org/web/20261214201810id_/https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html"
dateNote: "date 取页面显示日期 2026-12-14；原站对自动访问返回 Cloudflare 验证页，依据 Internet Archive 2026-12-14 20:18:10（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：安全媒体 The Hacker News 的报道，作者 Ravie Lakshmanan。原站返回 Cloudflare 验证页，改用 Internet Archive 快照存档（fidelity 转载全文，reprintUrl 为快照地址）。删去文内两处赞助广告图、文末关注引导和广告位；延迟加载图片换回真实地址并下载到 images/。报道涉及 Claude Code、Codex、Antigravity（含 Gemini CLI）和 OpenCode 等多个跟踪产品的凭据窃取，按 industry 收录。待翻译。

**内容摘要**：The Hacker News 报道称，攻击者正利用近期修补的 Vite 漏洞 CVE-2026-140097（CVSS 评分 9.1）投放新型 implant，窃取 Anthropic Claude Code、OpenAI Codex、Google Antigravity 和 Gemini CLI 等 AI 编程工具的凭证与 token。利用要求 Vite 开发服务器通过网络可达，即使用 `--host` 或 `server.host` 配置；implant 在开发者的 dev server 内监听隐藏路径 `/_sw_rpc`，优先收集 Claude Code 登录信息（包括 macOS Keychain 中的副本）、OpenAI Codex token 和 Google OAuth token。载荷会修补 Node.js 的 `http.Server.prototype.emit` 和 `https.Server.prototype.emit`，解析路径以 `/_sw_rpc` 结尾的 HTTPS POST 请求并作为 JavaScript 执行，还会提取 `~/.codex/auth.json`、`~/.claude/.credentials.json` 等凭证以及 AWS、Docker Compose、Kubernetes、n8n、Supabase、Firebase、Cloudflare Workers 等配置。若无密码 sudo 则直接利用，否则可经 Docker socket 启动特权容器、挂载 `/etc` 并修改宿主机 sudo 配置提权；Lupovis 表示没有 C2，结果通过攻击者的请求返回。Lupovis 在 2026-12-12 的 7 小时内发现 3 个不同版本，并称攻击方法有 5 种、48 个地址分布在 20 个国家的 39 个网络中；CISA 已将 CVE-2026-140097 加入 KEV 目录，要求联邦机构在 2026-12-14 前修复。

**保留理由**：提供针对 Vite 开发服务器和 AI 编程工具凭证的供应链攻击的威胁情报细节（攻击路径、窃取目标、提权方式和 CISA 截止日期），是 2026-12 安全与信任主题的时间线证据。
