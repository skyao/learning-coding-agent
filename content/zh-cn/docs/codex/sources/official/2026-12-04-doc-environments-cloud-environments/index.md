---
title: "Codex 文档：云端环境"
linkTitle: "云端环境"
date: 2026-12-04
originalTitle: "Cloud environments"
sourceUrl: "https://learn.chatgpt.com/docs/environments/cloud-environments"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「在现有 Codex Cloud 对话中检查插件」链接，公网 IP allowlist 说明由 agent egress IP feed 改为联系 OpenAI 账户团队或支持；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Codex Cloud 在云端运行编码任务，每个任务有独立工作区；可创建并发布可复用环境，Codex 会检查仓库、安装依赖并测试工作流，设置记录为 Install script 与 Start skill 两个字段。环境变量直接传给程序，network secret 则让程序只拿到占位符、由代理为允许的 HTTPS 域名替换真实值；互联网访问可全开或按 Package managers 预设与指定域名限制，另可通过 Tailscale 访问私有网络（TCP 经 `proxy:8088`），并用 OIDC 获取 AWS、Google Cloud、Azure 的短期凭据。VM 默认资源为 Plus 2 vCPU/8 GiB/8 GiB，Pro、Business、Enterprise 为 4 vCPU/16 GiB/32 GiB，任务保存的 VM 状态默认可恢复 7 天；还说明了 Slack 与 Microsoft Teams 触发、不支持自托管 GitHub Enterprise Server，以及 Codex Cloud (Legacy) 计划弃用。页面新增在运行中的 Cloud 任务里检查插件工具的链接；公网服务的 IP allowlist 不再提供 agent egress IP feed，改为联系 OpenAI 账户团队或支持。

**保留理由**：云端运行环境的完整官方参考，涵盖环境创建、凭据与网络控制、VM 规格和已知限制，是运行环境维度的一手依据。
