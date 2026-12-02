---
title: "Pi 1.7.0 版本说明"
linkTitle: "1.7.0 版本说明"
date: 2026-11-27
originalTitle: "v1.7.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.7.0"
altUrls: ["https://pi.dev/changelog/releases/1.7.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.7.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.7.0 的新功能包括：终端会话恢复（通过 Program Resume Protocol，OSC 7577），在设置了 `OSC7577_TOKEN` 的终端中交互模式上报 `pi --session <id>`，pi 会从其启动的所有进程环境中移除该令牌，恢复命令会重复 `--tools`、`--no-extensions`、`-e`、`--skill`、`--system-prompt` 等限制与资源标志，使终端无法以更宽的工具或指令恢复会话；新增 `--agent-dir <dir>`（`PI_CODING_AGENT_DIR` 的命令行形式）；codemode 图像生成支持 Radius，`models.generateImages()` 第三参数可传 `{ aspectRatio, size }`；GitHub Copilot 在受支持的 Claude 5.x 与 GPT-6 模型上改变思考级别保留 prompt cache，Claude 5.x 改变工具也保留，Copilot Claude 模型支持缓存预热。破坏性变更：移除 pi 的遥测上报（`/api/report-install`）、`enableInstallTelemetry` 设置（及 `getEnableInstallTelemetry()`/`setEnableInstallTelemetry()`）和 `PI_TELEMETRY`。修复项包括 `!!` 命令输出不再计入上下文估算以免提前触发 compaction，print/JSON/RPC 模式现在报告无效的 `models.json`，以及 Bedrock Kimi 与 GLM 的思考级别和推理回传问题。

**保留理由**：记录了会话恢复协议中对工具与指令权限不得放宽的安全考虑、遥测移除，以及 Copilot 上 prompt cache 与上下文估算的细节。
