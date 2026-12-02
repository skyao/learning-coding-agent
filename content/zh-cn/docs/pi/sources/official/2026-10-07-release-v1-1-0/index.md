---
title: "Pi 1.1.0 版本说明"
linkTitle: "1.1.0 版本说明"
date: 2026-10-07
originalTitle: "v1.1.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.1.0"
altUrls: ["https://pi.dev/changelog/releases/1.1.0"]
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

**收录说明**：经 GitHub API 取 Release v1.1.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.1.0 的新功能包括：通过 OSC 7501 上报程序状态（工作中、因对话框或登录阻塞、完成、失败，可用 `PI_PROGRAM_STATUS=1|0` 覆盖检测），`agent_settled` 事件新增 `aborted` 字段；`--tools` 支持 `+name`/`-name` 在默认工具集上增减（如 `pi -t +codemode,-write`）；新增 Claude Haiku 5.5（`anthropic/claude-haiku-5-5`，自适应思考到 `xhigh`/`max`）；GPT-6 Luna 作为 Decisions API 分类器，codemode 的 `models.classify()` 新增 `images` 上下文；llama.cpp 0.6.0 及以上的 Julia-1、Laya、Kev、lev、OpenJev 经 `/v1/systemone` 作为原生分类器。此外工具渲染上下文新增 `durationMs` 与 `outputPad`；codemode 多段输出加 `==> text N/M <==` 分隔并把 `console` 输出合并为 `<console_output>` 块；`/mcp` 不再等待所有服务器连接，MCP OAuth 登录可随时取消且单次请求 15 秒超时；上下文上限估算改为每 token 3.5 字符，独立二进制不再加载启动目录的 `.env`，并修正了长提示分层计价下的会话成本低估。

**保留理由**：涉及程序状态上报、工具集增减语法、codemode 分类器与输出格式、MCP 管理器与 OAuth 健壮性，以及上下文估算与成本核算等设计点。
