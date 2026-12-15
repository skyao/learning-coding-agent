---
title: "Codex 文档：Windows 沙箱"
linkTitle: "Windows 沙箱"
date: 2026-12-15
originalTitle: "Windows sandbox"
sourceUrl: "https://learn.chatgpt.com/docs/windows/windows-sandbox"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文含插图文字说明（Illustration: ...）和一段未渲染的 CodexCallout 组件源码（第 30-35 行），无图片文件；FAQ 中部分内容为多行排版保留原样。待翻译。

**内容摘要**：文档说明在 Windows 上使用 Codex 的原生沙箱：ChatGPT 桌面应用、CLI 和 IDE 扩展可用 Windows 沙箱原生运行于 PowerShell，无需 WSL 或虚拟机，同时执行文件系统和网络权限限制。Codex 支持三种 Windows 沙箱实现：推荐的 mxc（原生进程隔离，无需管理员批准的设置）、旧版回退 elevated（需要管理员批准的设置）和 unelevated（网络隔离较弱，不支持 denied read paths）。文档介绍通过 config.toml 的 features.prefer_mxc 启用 MXC、用 requirements.toml 的 windows.allow_mxc = false 禁止 MXC、配置旧版回退和管理员限制 allowed_sandbox_implementations，并说明 MXC 引入于 Windows 11 24H2 (build 26100.9278) 和 25H2 (build 26200.9278)、可在 Codex CLI 0.162.0 及更高版本检测兼容性。还介绍 IT 主导的 elevated 沙箱预配置、Windows 版本支持矩阵、权限说明和 沙箱故障排查与诊断信息收集。

**保留理由**：这是 Codex Windows 原生沙箱的官方说明，给出三种沙箱实现、MXC 的配置与兼容性、企业 requirements.toml 管控和排障条目，是已收资料中没有的 Windows 运行环境细节。
