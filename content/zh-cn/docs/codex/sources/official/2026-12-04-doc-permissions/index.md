---
title: "Codex 文档：权限"
linkTitle: "权限"
date: 2026-12-04
originalTitle: "Permissions"
sourceUrl: "https://learn.chatgpt.com/docs/permissions"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面标为 Beta，介绍权限 profile：一个命名策略，组合文件系统规则（read、write、deny）与网络规则，用于对本地命令施加最小权限。内置三个 profile：`:read-only`、`:workspace`、`:danger-full-access`，自定义 profile 写在 `[permissions.<name>]` 下并用 `default_permissions` 选择，可用 `extends` 继承；权限 profile 不能与旧的 `sandbox_mode` 设置并用。网络域名规则须同时开启 `features.network_proxy` 才会生效，代理默认带本地与私有网络保护，并列出代理管不到的范围（Web search、MCP、浏览器等）。执行层面，macOS 使用 Seatbelt，Linux 与 WSL 使用 bubblewrap 和 seccomp，Windows 使用 MXC；页面还给出旧沙箱设置的迁移建议和几种常见 profile 示例。

**保留理由**：权限 profile 的完整配置规格与各平台强制执行方式，是对沙箱页的底层补充，其他篇没有这些字段级细节。
