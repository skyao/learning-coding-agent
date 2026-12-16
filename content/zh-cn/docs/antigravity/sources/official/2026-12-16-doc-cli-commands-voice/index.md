---
title: "语音模式与听写（/voice）"
linkTitle: "语音模式与听写"
date: 2026-12-16
originalTitle: "Voice mode and dictation (/voice)"
sourceUrl: "https://antigravity.google/docs/cli/commands/voice/"
altUrls: ["https://antigravity.google/docs/cli/commands/voice.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 的 `/voice` 命令：`/voice live` 或 F6 启动语音对话，`/voice dictate`、`/record` 或 F5 将麦克风实时转录写入输入框，停止录音后不会自动提交。听写需重新执行 `/logout` 并登录以刷新权限，仅支持交互式 TUI 会话（`--print` 模式禁用），且暂不支持 business 或 enterprise 账户。SSH 远程场景下，本地运行 `agy mic-serve`（默认监听 `127.0.0.1:4713`），通过 `ssh -R 24713:127.0.0.1:4713 <remote-machine>` 建立反向隧道，并在远端设置 `ANTIGRAVITY_MIC=127.0.0.1:24713` 启动 CLI。文中还给出音频流约 32 kB/s 的隧道验证方法和常见故障排查。

**保留理由**：完整记录 SSH 远程使用语音的端口转发、环境变量配置、录音操作键位及账号和运行模式限制。
