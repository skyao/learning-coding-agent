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
translation: 已翻译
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

沙箱

本页介绍 Terminal UI。关于 Agents Window，请参见 [Agents Window 中的沙箱配置](/build/agents-window/reference/sandbox)。

沙箱限制智能体进程及其子进程可以读取、写入和通过网络访问的内容（Linux 上使用 Landlock，macOS 上使用 Seatbelt）。默认关闭。权限（Permissions）决定一次工具调用是否运行；沙箱限制一次已批准的调用能做什么——参见[权限（Permissions）](/build/features/permissions)。

## 配置档（Profiles）

| 配置档 | 文件系统读取 | 文件系统写入 | 子进程网络 | 用途 |
| --- | --- | --- | --- | --- |
| `off` | 不受限制 | 不受限制 | 允许 | 无沙箱（默认） |
| `workspace` | 所有位置 | 当前工作目录（CWD）、`~/.grok/`、临时目录 | 允许 | 常规开发 |
| `devbox` | 所有位置 | 除 `/data` 外的顶层目录 | 允许 | 云 devbox 环境 |
| `read-only` | 所有位置 | 仅 `~/.grok/` 和临时目录 | 阻止 | 代码评审、审计 |
| `strict` | 当前工作目录和系统路径 | 当前工作目录（CWD）、`~/.grok/`、临时目录 | 阻止 | 不可信仓库 |

| 限制 | 详情 |
| --- | --- |
| 子进程网络 | 仅在 Linux 上强制执行；在 macOS 上对 `read-only` / `strict` 不起作用 |
| 凭据 | 内置规则不会永久保护 `~/.ssh` 等路径；请使用自定义的 `deny` 列表 |
| `~/.grok/` | 在受沙箱限制的配置档下仍保持可写，以便会话持久化 |
| 进程内网络 | 模型 API 和 Web 工具不受子进程网络设置拦截 |

## 启用配置档

| 机制 | 示例 |
| --- | --- |
| CLI | `grok --sandbox workspace` |
| 配置 | `~/.grok/config.toml` 中的 `[sandbox] profile = "workspace"` |
| 环境变量 | `GROK_SANDBOX=workspace` |
| 托管固定（Managed pin） | `requirements.toml`（可覆盖 CLI）——[Enterprise](/build/enterprise#sandbox) |

## 自定义配置档

在 `~/.grok/sandbox.toml` 或项目的 `.grok/sandbox.toml` 中定义命名配置档：

```text
[profiles.my-profile]
extends = "workspace"
restrict_network = true
deny = ["/secrets", "**/.env", "**/*.pem"]
```

使用 `--sandbox my-profile` 或 `[sandbox] profile` 选择。内置名称不能重新定义用于选择。字段详情见[设置参考（Settings Reference）](/build/settings/reference)。

对于不可信的代码树，把 strict 配置档与范围很窄的[权限](/build/features/permissions)允许（或无头模式的 `dontAsk`）搭配使用。
