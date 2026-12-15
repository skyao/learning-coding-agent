---
title: "Codex 文档：更新日志"
linkTitle: "更新日志"
date: 2026-12-14
originalTitle: "ChatGPT & Codex changelog"
sourceUrl: "https://learn.chatgpt.com/docs/changelog"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [功能更新, 发布, 产品形态]
products: [codex]
updatedAt: "2026-12-14 条目（最新 CLI 0.177.4、Codex app 26.1209、ChatGPT for iOS 1.2026.336）"
dateNote: "更新日志整篇作为一页，date 取最新条目（2026-12-14「Chat and Work are now in one place」）的日期。2026-12-15 发现原文更新：条目从 201 个增至 217 个，新增 2026-12-04 至 2026-12-14 的 12 条，以及此前漏收的 4 条（2026-12-01 Codex app 26.1123 与 iOS 1.2026.328、2026-11-25 iOS 1.2026.321、2026-08-27 Codex CLI 0.150.1）；整页 original.md 用新下载的网页重建。2026-12-15 晚间再次发现原文更新：条目从 217 个增至 219 个，补入 2026-08-24 Codex CLI 0.149.1 与 2026-08-20 Codex CLI 0.149.0 两条，已插入 original.md 对应位置。"
---

{{< source-info >}}

**收录说明**：文档站更新日志的 `.md` 版本不存在，直接下载网页（约 4.7 MB）后用脚本从 `#codex-changelog-content` 按「月份 → 条目」重建结构：每个条目写成「### 日期 标题」，条目内的小标题降到四级以下，删去「View details」按钮；共 19 个月、217 个条目（2025-05-19 至 2026-12-14），约 101 万字符，原文存为 original.md。条目涵盖 Codex CLI、Codex app（后为 ChatGPT 桌面应用）、ChatGPT for iOS、模型与功能公告；CLI 条目的正文与 GitHub Releases 相同。按用户 2026-12-04 的决定（与 Claude Code 更新日志相同），不逐版本收、不全文翻译。

**内容摘要**：文档站更新日志按月份分组，从 2025 年 5 月到 2026 年 12 月共 19 个月份段、217 个条目，最新条目为 2026-12-14 的「Chat and Work are now in one place」，最早条目为 2025-05-19 的 Codex in the ChatGPT iOS app。条目类型包括 Codex CLI 版本（48 条，0.177.4 至 0.150.0，起于 2026-08-26）、Codex app 版本（63 条，2026-02-03 的 26.203 至 2026-12-10 的 26.1209）、ChatGPT for iOS 版本（28 条）以及功能公告。2026-12-14 的条目记录 ChatGPT 的 Chat 与 Work 合并、ChatGPT 与 Codex 共用 usage allowance、Codex 仍在桌面应用中独立；12-09 的 CLI 0.175.0 新增 `codex exec --cloud`、`/diff` 覆盖整个 worktree、插件可在 `plugin.json` 声明 hooks；12-11 的 CLI 0.177.0 支持在 Cloud 用 `/plugins` 搜索已安装插件；12-11 的 CLI 0.177.3 将 GPT-6.3 Astra 设为默认模型并支持 Amazon Bedrock 与 Google Vertex AI；12-08 的 Codex app 26.1204 允许管理员阻止本地 Codex 会话；12-02 条目宣布 GPT-5.6 Sol 与 Terra 退役并分别替换为 GPT-6.2 Sol 与 GPT-6.1 Terra；2026-07-09 条目记录 Codex 并入 ChatGPT 桌面应用（26.707）。此外还有 Team Config、Sign in with ChatGPT (beta)、Use Codex with Amazon Bedrock、Record & Replay 等条目。

**保留理由**：2025-05 至 2026-12 的官方逐条变更时间线，是核对各功能和版本上线日期的主要依据，覆盖其他篇没有的小版本细节。2026-12-15 更新覆盖了 original.md，补上此前漏收的 4 条，条目范围扩到 2026-12-14。
