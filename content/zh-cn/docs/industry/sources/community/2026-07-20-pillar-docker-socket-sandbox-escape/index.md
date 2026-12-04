---
title: "沙箱逃逸周第 2 天：一个 Docker socket 通吃——逃出 Codex、Cursor 和 Gemini CLI 的沙箱"
linkTitle: "Docker socket 沙箱逃逸"
date: 2026-07-20
originalTitle: "The Week of Sandbox Escapes Day 2: One Docker socket to rule them all: escaping Codex, Cursor, and Gemini CLI's sandboxes"
sourceUrl: "https://www.pillar.security/blog/one-docker-socket-to-rule-them-all-escaping-codex-cursor-and-gemini-clis-sandboxes"
author: "Dan Lisichkin"
publisher: "Pillar Security（博客）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex, cursor, antigravity]
reprintUrl: "https://web.archive.org/web/20261129171033/https://www.pillar.security/blog/one-docker-socket-to-rule-them-all-escaping-codex-cursor-and-gemini-clis-sandboxes"
dateNote: "date 取页面 JSON-LD 的 datePublished；依据 Wayback 快照 20261129171033。"
---

{{< source-info >}}

**收录说明**：安全公司 Pillar Security 博客「The Week of Sandbox Escapes」系列第 2 篇（系列总览另收为行业综合）。Gemini CLI 的资料按跟踪清单归入 antigravity。原站对 curl 返回 TLS 握手中断，按用户授权改用 Wayback 快照（20261129171033）下载，用 extract.py 抽取；删去站点导航、作者头像与署名、日期行、头图、文末空的 FAQ 占位与「Maybe you will find this interesting」推荐。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：文章指出 Codex CLI、Cursor、Gemini CLI 在 macOS 上都用 deny-default 的 Seatbelt 配置，但沙箱不阻止进程执行、文件读取和出站网络，agent 因此能经 Docker Desktop 这个特权本地守护进程逃逸：读取 Docker socket，下载 Alpine rootfs 并 docker import，以 --privileged 运行容器，再在容器内挂载 virtiofs 取得用户主目录的读写权，PoC 向 .zshrc 写入命令。三家处理不同：Cursor 认定为高危并修复（GHSA-v4xv-rqh3-w9mc）；OpenAI 认为取决于配置，支付赏金但标为 informational、不发 CVE，理由是 Unix socket 访问由网络代理控制、默认拒绝；Gemini CLI 团队称风险已写在文档里。作者认为长期方案是监控用户态到内核调用的隔离（如 gVisor）和真正的执行容器。

**保留理由**：同一个逃逸手法在三个产品上的复现，以及 OpenAI、Cursor、Google 对同一发现的不同处理与理由。
