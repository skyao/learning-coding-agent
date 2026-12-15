---
title: "企业部署"
linkTitle: "企业部署"
date: 2026-12-15
originalTitle: "Enterprise deployments"
sourceUrl: "https://docs.grok.com/build/enterprise"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [开放与价格, 安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：企业部署页覆盖 TUI 版的网络要求、配置管理、认证、安全控制和数据生命周期。网络仅用 HTTPS 443，必需主机为 `cli-chat-proxy.grok.com` 和 `auth.x.ai`，其余主机可按需开放；TLS 1.2/1.3 由 `rustls` 强制，支持标准代理变量。配置分五层优先级：`/etc/grok/managed_config.toml` < `~/.grok/managed_config.toml` < `~/.grok/config.toml` < `~/.grok/requirements.toml` < `/etc/grok/requirements.toml`，`requirements.toml` 中的锁定项不可被覆盖，并兼容读取 Claude Code `managed-settings.json` 的部分策略。认证支持浏览器 OIDC、设备码、外部认证提供者命令和 API key，企业 OIDC 使用 PKCE 与 refresh token，`disable_api_key_auth` 和 `force_login_team_uuid` 可限制登录方式。安全控制包括固定沙箱 profile、`dontAsk`/`acceptEdits` 模式及在根所有来源锁定 `disable_bypass_permissions_mode`；数据经六阶段生命周期，ZDR 按团队启用且推理层不持久化提示、代码与响应。

**保留理由**：记录企业部署的域名与代理要求、五层配置优先级、认证限制策略、安全锁定与 ZDR 数据生命周期等管理细节。

---
