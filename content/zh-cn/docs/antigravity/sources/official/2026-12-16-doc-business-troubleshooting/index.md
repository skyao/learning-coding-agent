---
title: "企业部署问题排查"
linkTitle: "企业部署问题排查"
date: 2026-12-16
originalTitle: "Business troubleshooting"
sourceUrl: "https://antigravity.google/docs/business/troubleshooting/"
altUrls: ["https://antigravity.google/docs/business/troubleshooting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：汇总 Gemini Team 套餐、Google Workspace、Gemini Enterprise 和 Google Cloud 部署中常见的登录、套餐选择、计费、IAM、策略与区域网络问题。列出 No plan found、登录时出现多个套餐或许可证、误登个人账号、Android Studio 不支持 BYOID、预付费余额不足、每周共享配额耗尽、支付信息待更新等报错的原因和解决方式。IAM 部分要求项目关联相应结算账号、开启 AI developer tools 并为用户分配席位与 roles/discoveryengine.agentspaceUser，管理员还需该角色才能登录；缺少服务代理时可开关 AI developer tools 或用 gcloud beta services identity create 重建并绑定 roles/businessaicode.serviceAgent。策略部分指出 Google Cloud 控制台首次设置时外部文件访问策略默认为 Deny，需改为 Always ask，MCP servers 和 Browser access 默认禁用；还给出 us 或 eu 区域 x509 证书不匹配时的区域 Private Service Connect 路由方案。文档提醒购买 Gemini Enterprise 订阅前先启用 discoveryengine.googleapis.com 和 businessaicode.googleapis.com 并等待约 5 分钟，并列出 CLI 与 Antigravity App 在 Linux、macOS、Windows 上供支持排查的日志路径。

**保留理由**：集中列出企业部署下具体报错文本、对应原因与解决步骤，以及购买许可证前的 API 启用顺序、服务代理命令和各平台诊断日志路径。
