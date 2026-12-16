---
title: "Visual Studio Code 扩展"
linkTitle: "VS Code 扩展"
date: 2026-12-16
originalTitle: "Visual Studio Code"
sourceUrl: "https://antigravity.google/docs/ide/extensions/vscode/"
altUrls: ["https://antigravity.google/docs/ide/extensions/vscode.md"]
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

**内容摘要**：介绍 Antigravity for Visual Studio Code 扩展的安装条件与功能，需 VS Code 1.90 或更高版本，以及带有任意 Antigravity 套餐（含免费层）或启用 Gemini Enterprise 的 Google 账号，首次启动会自动安装本地 agy 后端服务。文档说明统一登录及 Cloud Workstations、Cloud Shell、Remote-SSH、WSL、Dev Containers 等环境的认证处理，@terminal 会附带终端工作目录、最后一条命令及退出码和约最后 8,000 字符输出，还介绍行内评论排队反馈、语音听写限制、内联或并排 diff 审核操作、两套快捷键方案及完整按键表。设置项列出 antigravity.keybindingScheme、enableInlineDiff、autoAcceptOnChat、autoOpenFiles、enableComments、serverPort、serverStartupTimeoutMs、heartbeatIntervalMs、caCertificates 等默认值与说明，并给出企业代理和自定义根 CA 配置、后台服务器连续 3 次健康探针失败自动重启（最多 10 分钟内 3 次）及支持下诊断日志的方法。

**保留理由**：提供 VS Code 扩展的快捷键对照表、全部设置项及默认值、远程/受限网络认证方式、企业 TLS 代理配置和后台服务器自动恢复规则。
