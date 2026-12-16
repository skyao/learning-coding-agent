---
title: "CLI 故障排查"
linkTitle: "CLI 故障排查"
date: 2026-12-16
originalTitle: "CLI troubleshooting"
sourceUrl: "https://antigravity.google/docs/cli/troubleshooting/"
altUrls: ["https://antigravity.google/docs/cli/troubleshooting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：列出 Antigravity CLI 常见异常的症状、成因与解决方法，覆盖 shell PATH、keyring 访问权限、SSH 剪贴板转发和本地自更新锁。若出现 agy: command not found，需把 ~/.local/bin（Windows 为 C:\Users\<username>\AppData\Local\agy\bin）加入 PATH。keyring 被锁时可能挂起或报错，需在 macOS 钥匙串访问中授权 agy，或在 Linux 确认 D-Bus 会话与 keyring 守护进程运行。通过 SSH 粘贴截图失败时可使用支持剪贴板通道的 iTerm2 或 Ghostty 并配置 OSC 52 转发，tmux 中设置 set-clipboard on。自更新锁警告可删除 ~/.gemini/antigravity-cli/updater/update.lock、设置 AGY_CLI_DISABLE_AUTO_UPDATE=true 或检查安装目录写权限；CLI 使用 15 分钟 TTL 的 last_check.timestamp 去抖标记和 update.lock 咨询锁防止并发进程冲突。

**保留理由**：给出 agy 各故障的具体报错文本、配置路径和修复命令，如 update.lock 清理与环境变量设置，其他资料未收录。
