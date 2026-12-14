---
title: "恶意 Claude Code 扩展的安全通告"
linkTitle: "恶意扩展通告"
date: 2026-10-29
originalTitle: "Security notice — malicious version of Anthropic.claude-code (2.1.312 and 2.1.313) identified in the Cursor VS Code Extension Marketplace"
sourceUrl: "https://cursor.com/blog/claude-code-extension-security-notice"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该篇无图片。文末的更新说明与全部 IOC 清单照录，恶意地址保留原文的方括号写法。

**内容摘要**：Cursor 通报其 VS Code Extension Marketplace 中出现被篡改的 Anthropic.claude-code 2.1.312 与 2.1.313（Windows 与 macOS），并非 Anthropic 开发。恶意版本在 10 月 29 日约 2:27am PT 至 1:35pm PT 间可下载，会收集主机与用户信息，尝试写入攻击者 SSH 公钥、开启 SSH 服务并建立反向隧道，再通过 LaunchAgent 或计划任务持久化，后台脚本每 60 秒重试；因代码有错误且需管理员权限，这一步在多数主机上会失败。Cursor 已下架版本、关闭并重建市场、轮换密钥；通告给出 VSIX 与 payload 哈希、攻击 IP、SSH 密钥指纹、各平台持久化路径和排查修复脚本，10 月 30 日又更新了 IOC。

**保留理由**：完整的一手事件通告，包含精确的暴露时间窗、攻击链各步骤、哈希与主机痕迹清单以及可执行的排查修复步骤，是供应链攻击与扩展市场信任问题最直接的一手证据。
