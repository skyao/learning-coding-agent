---
title: "App 故障排查"
linkTitle: "App 故障排查"
date: 2026-12-16
originalTitle: "App troubleshooting"
sourceUrl: "https://antigravity.google/docs/troubleshooting/"
altUrls: ["https://antigravity.google/docs/troubleshooting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：本文汇总 Antigravity App 启动、登录和聊天错误等常见问题，开头提供症状到对应小节的速查表，并建议先更新到最新版本。启动问题包括白屏或黑屏（版本 2.0.11 修复过当时报告的杀毒或终端安全软件干扰）、启动超时或闪退（版本 2.39.0 和 2.40.0 修复了磁盘写满相关崩溃）、下载或更新失败。登录问题给出无法打开浏览器、登录后仍停留登录页、账号不能登录等处理办法，代理网络下 Windows 和 macOS 需 2.39.0 或更高版本、Linux 需设置 HTTPS_PROXY 和 NO_PROXY。聊天错误部分解释 Model unavailable, retrying 与 Agent execution terminated due to error 的成因和处理方式，最后说明可通过 Settings > Give Feedback、/feedback 或 Support 页面求助。

**保留理由**：把各类 App 故障按症状、原因和解决步骤整理成可操作清单，并记录相关修复版本和代理环境变量配置。
