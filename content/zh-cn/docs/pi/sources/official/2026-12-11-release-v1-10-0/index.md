---
title: "Pi 1.10.0 版本说明"
linkTitle: "1.10.0 版本说明"
date: 2026-12-11
originalTitle: "v1.10.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.10.0"
altUrls: ["https://pi.dev/changelog/releases/1.10.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 Release v1.10.0 的说明正文；pi.dev/changelog 同版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。待翻译。

**内容摘要**：Pi 1.10.0 新增 GPT-6.3 Astra（`gpt-6.3-astra`，用于 `openai` 与 `openai-codex` 提供商，拒绝 `none` 和 `minimal` 推理强度故没有 `off` 思考级别）、从聊天模板读取 llama.cpp 思考级别（如 Qwen3.8 的 `low`、`medium`、`xhigh`，且即使服务器设 `reasoning = off` 也能开启思考）以及长转录渲染提速：常规模式复用屏幕上方未变化的行，50,000 行转录的一帧从约 57 ms 降到约 8 ms、渲染器少占约 40 MB，西里尔文等非 ASCII 文本的换行约快 8 倍。破坏性变更是 `codemode` 工具的 `reachesTools` 不再返回任何工具，延迟注册工具的扩展改为调用新增的 `pi.registerPendingNamespace(namespace, ready)`，并新增 `pi.getPendingNamespaces()`；codemode 脚本不再在启动前等待可能用到的 MCP 服务器，连接中且尚无工具的服务器作为 pending namespace 显示为 connecting，只有点名它的调用与查询最多等待一分钟。其他变更包括启动时不再播放一次性的 Pi 到 Radius 介绍。修复列出模型切换后扩展的 `before_agent_start` 等仍拿到旧模型名、llama.cpp 思考级别、缓存未命中提示误归因模型切换、符号链接或 Windows 大小写导致同一 `AGENTS.md` 重复加入系统提示、以及 Qwen Token Plan 思考级别等问题。

**保留理由**：记录 `reachesTools` 不再返回工具、改以 `registerPendingNamespace()` 处理延迟到达工具这一扩展契约变更，以及 codemode 脚本不再启动前阻塞等待 MCP 服务器的调度变化。
