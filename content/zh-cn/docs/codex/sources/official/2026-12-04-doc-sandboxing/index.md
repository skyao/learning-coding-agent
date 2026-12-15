---
title: "Codex 文档：沙箱"
linkTitle: "沙箱"
date: 2026-12-04
originalTitle: "Sandbox"
sourceUrl: "https://learn.chatgpt.com/docs/sandboxing"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT，云端执行说明改为「For cloud tasks, ChatGPT runs...」；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：沙箱是让 agent 自主行动又不给予机器无限制访问的边界：本地对话中运行的命令（含 `git`、包管理器、测试运行器）都继承同样的沙箱限制，审批策略则决定何时停下来询问。macOS 使用 Seatbelt，Linux 与 WSL2 需先安装 `bubblewrap`，Windows 在 PowerShell 下使用原生沙箱；页面给出 Ubuntu 24.04 上加载 AppArmor profile 的步骤。沙箱模式有 `read-only`、`workspace-write`（默认低摩擦模式）、`danger-full-access`，审批策略有 `on-request` 与 `never`，`untrusted` 已不再支持；`approvals_reviewer` 可选 `user` 或 `auto_review`。页面还说明桌面应用的权限菜单、ChatGPT 云任务的网络访问设置，以及用 rules 为特定命令前缀设例外。

**保留理由**：沙箱与审批两种控制的官方概念说明及各平台前置条件，是理解 permissions 与 auto-review 两页的入口。
