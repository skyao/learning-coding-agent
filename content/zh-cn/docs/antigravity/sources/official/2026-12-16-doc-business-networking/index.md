---
title: "网络配置与端点"
linkTitle: "网络配置与端点"
date: 2026-12-16
originalTitle: "Networking and endpoints"
sourceUrl: "https://antigravity.google/docs/business/networking/"
altUrls: ["https://antigravity.google/docs/business/networking.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Google Cloud 上 Google Antigravity 的区域部署位置、企业防火墙与 mTLS 允许列表以及 Private Service Connect (PSC) 路由配置。多区域数据驻留端点 us 和 eu 及 PSC 仅适用于 Google Cloud 托管的 Gemini Enterprise 和 Google Cloud 项目部署，Gemini Team 套餐、Google Workspace 按量付费和 Gemini Admin Console 部署目前运行在 global 端点。列出 Antigravity App、Antigravity CLI (agy) 和 IDE 扩展在 TCP 443 端口需放行的 OAuth/SSO、编排服务、Gemini Platform API、Discovery Engine、客户端服务及更新安装器主机名表格，使用 us 或 eu 时仍需保持全局端点 businessaicode.googleapis.com 和 cloudcode-pa.googleapis.com 可达。还说明屏蔽 daily-cloudcode-pa.googleapis.com 和 aicode.googleapis.com 以阻止个人 Google 账号登录的做法，以及为 us 或 eu 区域配置 PSC 区域端点、私有 Cloud DNS 区域并保留全局端点路由的步骤。

**保留理由**：提供了企业环境按区域配置防火墙允许列表和 mTLS 端点的完整主机名清单、阻止个人账号的域名以及 PSC 配置步骤，其他页面没有这些具体网络细节。
