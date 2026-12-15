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
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code, codex, antigravity, opencode]
reprintUrl: "https://web.archive.org/web/20261214201810id_/https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html"
dateNote: "date 取页面显示日期 2026-12-14；原站对自动访问返回 Cloudflare 验证页，依据 Internet Archive 2026-12-14 20:18:10（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：安全媒体 The Hacker News 的报道，作者 Ravie Lakshmanan。原站返回 Cloudflare 验证页，改用 Internet Archive 快照存档（fidelity 转载全文，reprintUrl 为快照地址）。删去文内两处赞助广告图、文末关注引导和广告位；延迟加载图片换回真实地址并下载到 images/。报道涉及 Claude Code、Codex、Antigravity（含 Gemini CLI）和 OpenCode 等多个跟踪产品的凭据窃取，按 industry 收录。已翻译。

**内容摘要**：The Hacker News 报道称，攻击者正利用近期修补的 Vite 漏洞 CVE-2026-140097（CVSS 评分 9.1）投放新型 implant，窃取 Anthropic Claude Code、OpenAI Codex、Google Antigravity 和 Gemini CLI 等 AI 编程工具的凭证与 token。利用要求 Vite 开发服务器通过网络可达，即使用 `--host` 或 `server.host` 配置；implant 在开发者的 dev server 内监听隐藏路径 `/_sw_rpc`，优先收集 Claude Code 登录信息（包括 macOS Keychain 中的副本）、OpenAI Codex token 和 Google OAuth token。载荷会修补 Node.js 的 `http.Server.prototype.emit` 和 `https.Server.prototype.emit`，解析路径以 `/_sw_rpc` 结尾的 HTTPS POST 请求并作为 JavaScript 执行，还会提取 `~/.codex/auth.json`、`~/.claude/.credentials.json` 等凭证以及 AWS、Docker Compose、Kubernetes、n8n、Supabase、Firebase、Cloudflare Workers 等配置。若无密码 sudo 则直接利用，否则可经 Docker socket 启动特权容器、挂载 `/etc` 并修改宿主机 sudo 配置提权；Lupovis 表示没有 C2，结果通过攻击者的请求返回。Lupovis 在 2026-12-12 的 7 小时内发现 3 个不同版本，并称攻击方法有 5 种、48 个地址分布在 20 个国家的 39 个网络中；CISA 已将 CVE-2026-140097 加入 KEV 目录，要求联邦机构在 2026-12-14 前修复。

**保留理由**：提供针对 Vite 开发服务器和 AI 编程工具凭证的供应链攻击的威胁情报细节（攻击路径、窃取目标、提权方式和 CISA 截止日期），是 2026-12 安全与信任主题的时间线证据。

---

![](images/img-01-f89504.webp)

威胁行为者正在利用最近修补的、影响 Vite 的安全漏洞，投放一种新的 implant，旨在窃取与 Anthropic Claude Code、OpenAI Codex、Google Antigravity 和 Gemini CLI 等人工智能（AI）编程工具相关的凭据和 token。

该[活动](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity)被发现将 [CVE-2026-140097](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html)（CVSS 评分：9.1）武器化，这是一个严重的转义不当漏洞，可被利用来读取敏感数据或执行任意代码。成功利用要求 Vite 开发服务器可通过网络访问，即使用了 --host 或 server.host 配置选项。

Lupovis 表示，该 implant「在开发者自己的开发服务器内部监听一个隐藏路径 /\_sw\_rpc，并且首先针对的是 AI 编程工具的凭据：Claude Code 登录信息（包括 macOS 保存在 Keychain 中的副本）、OpenAI Codex token，以及 Antigravity 和 Gemini CLI 持有的 Google OAuth token」。

具体来说，载荷会修补 Node.js 的「http.Server.prototype.emit」和「https.Server.prototype.emit」方法，解析任何发往以「/\_sw\_rpc」结尾路径的 HTTPS POST 请求，然后提取并作为 JavaScript 在开发服务器内运行。

它还会试图提取与以下 AI 编程工具相关的凭据和 token——

- Anthropic Claude（~/.claude/.credentials.json、~/.claude.json，以及 macOS 系统上 iCloud Keychain 中的「Claude Code-credentials」项）
- OpenAI Codex（~/.codex/auth.json，并通过 grep 命令搜索 OAuth 客户端 ID）
- Google Antigravity（acp\_token.json 和 state.vscdb）
- 与 Gemini CLI（oauth\_creds.json）、OpenCode（antigravity-accounts.json）、OpenClaw、Hermes 相关的文件
- cli-proxy-api、9router 和 sub2api 等 API 中继的配置
- 环境变量（.env\*）
- Amazon Web Services（~/.aws）
- Docker Compose
- Kubernetes（~/.kube/config）
- n8n（~/.n8n/config）
- Supabase
- Firebase
- Cloudflare Workers 配置

此外，恶意软件滥用用户权限来实现提权并获得 root 级访问权限。如果用户拥有免密码 sudo（即无需提供密码即可运行命令的能力），它就会利用这一点。

如果不是这种情况，但用户可以访问 Docker socket（「/var/run/docker.sock」），该工具包会从本地镜像启动一个特权容器，挂载「/etc」，并修改宿主机的 sudo 配置以授予免密码 sudo 权限。

![](images/img-02-f2ca7d.webp)

Lupovis 首席执行官兼联合创始人 Xavier Bellekens 在向 The Hacker News 提供的一份声明中表示：「它在开发服务器内部隐藏了一个 /\_sw\_rpc 端点，通过 Docker socket 提权到 root，植入 SSH 密钥并取走受害者自己的私钥。」「没有 C2：结果通过攻击者自己的请求返回。」

这家威胁情报公司表示，它发现了该 implant 的三个不同版本，在 2026 年 12 月 12 日的七个小时内被使用；并补充说，该活动不同于另一个名为 LILITH\_VITE\_V3 的家族，后者早在 2026 年 11 月 15 日就针对了它的传感器，比 VulnCheck 上周晚些时候报告的活动早了两周。

据发现，该活动背后的攻击者使用了五种不同方法将恶意载荷放入 Vite 开发服务器，并利用 CVE-2026-140097 获取信息或执行代码——

- 将代码隐藏在「[import.meta.glob](https://vite.dev/guide/features#glob-import)」中，使攻击者控制的 JavaScript 被求值（载荷版本 1 和 2 使用）
- 使用 \_\_vite-optional-peer-dep 虚拟模块注入载荷，并通过修改 Node.js 的 HTTP 响应处理机制，将结果作为以「//」开头的 JavaScript 注释包含进去，从而在不建立单独出站连接的情况下返回结果
- 提供 /proc/self/environ、/root/.claude/.credentials.json 和 /root/.openclaw/openclaw.json 等文件，以在不执行载荷的情况下收集敏感数据
- 将恶意载荷拆分成更小的块，以绕过那些限制 URL 长度的服务器上的限制
- 使用两步加载过程，引入一个精简的 Base64 编码存根，作为解压并执行实际载荷的通道，实际载荷通过 Base64URL 参数传入（载荷版本 3 使用）

这两个家族——/\_sw\_rpc 和 LILITH\_VITE\_V3——都使用了 import.meta.glob 技术，并且倾向于针对 AI 编程工具凭据。据 Lupovis 称，已发现分布在 20 个国家、39 个网络中的 48 个地址携带前者。

由于攻击针对的是可从互联网访问的 Vite 开发服务器，最终目的似乎是专门锁定开发者环境以收集其凭据，尤其侧重于 AI 工具。

Lupovis 表示：「那个用户的主目录正是 Claude Code、Codex、Gemini CLI 和 Antigravity 保存登录信息的地方。」「这些登录信息是订阅和 API 配额，可以通过载荷同样针对的中继工具转售。它们通常还拥有对该公司仓库和云账户的访问权限。」

建议暴露了开发服务器的用户检查是否有失陷迹象；如果检测到，则终止服务器，从 authorized\_keys 文件中移除攻击者的 SSH 密钥，替换公钥，撤销 AI 工具会话，并轮换所有可通过环境变量或配置文件访问的密钥。

CVE-2026-140097 的活跃利用促使美国网络安全和基础设施安全局（CISA）将该漏洞加入其已知被利用漏洞（KEV）目录，要求联邦机构在 2026 年 12 月 14 日前应用修复。
