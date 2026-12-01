---
title: "Pi 1.0.0 版本说明"
linkTitle: "1.0.0 版本说明"
date: 2026-10-01
originalTitle: "v1.0.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.0.0"
altUrls: ["https://pi.dev/changelog/releases/1.0.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.0.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.0.0 的新功能包括默认全屏 TUI（`tuiMode` 设为 `"regular"` 可恢复普通滚动）、更精简的 Codemode、Codemode 中的图像生成 `models.generateImages()`、`/login` 里的 Radius 登录、Anthropic 的 copy code 登录方式、MCP OAuth 加固（`oauth.authServerMetadataUrl`、RFC 9207 `iss` 检查、按服务器保存凭据、保留已授权 scope），以及 `quietStartup: "header"`。Codemode 在默认工具下一次 GPT-5.6 请求的提示词从约 5,300 降到 3,300 tokens，说明约少 40%；出错信息会提示如何恢复，用 `typeof tools.name` 探测工具的脚本需改用 `"name" in tools`。另有若干 MCP OAuth、`--provider` 缺 `--model` 等修复。

**保留理由**：1.0 版本在发布公告之外的具体变更清单，含 Codemode 提示词缩减的实测数字和不兼容之处。
