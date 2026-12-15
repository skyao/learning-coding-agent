---
title: "沙箱（Terminal UI）"
linkTitle: "沙箱（Terminal UI）"
date: 2026-12-15
originalTitle: "Sandbox"
sourceUrl: "https://docs.grok.com/build/features/sandbox"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：沙箱限制智能体进程及其子进程对文件的读写和网络访问（Linux 使用 Landlock，macOS 使用 Seatbelt），默认关闭。内置配置档包括 `off`（默认）、`workspace`（可读任意位置，可写 CWD、`~/.grok/` 和临时目录，允许子进程联网）、`devbox`（可写除 `/data` 外的顶层目录）、`read-only`（只能写 `~/.grok/` 和临时目录，阻止子进程联网）和 `strict`（只能读 CWD 与系统路径、写 CWD、`~/.grok/` 和临时目录，阻止子进程联网）。限制包括子进程网络仅在 Linux 强制、macOS 上对 `read-only`/`strict` 无效、内置规则不会保护 `~/.ssh` 等路径（需自定义 deny 列表），且模型 API 与 Web 工具等进程内网络不受子进程网络设置拦截。可用 `grok --sandbox workspace`、`[sandbox] profile`、`GROK_SANDBOX=workspace` 或托管 `requirements.toml` 启用，也可在 `~/.grok/sandbox.toml` 或项目 `.grok/sandbox.toml` 中定义自定义配置档。

**保留理由**：列出五种内置沙箱配置档的读写与联网边界、已知限制、启用方式及自定义配置档的写法。

---
