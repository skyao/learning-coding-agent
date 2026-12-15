---
title: "Pi 1.9.0–1.9.1 版本说明"
linkTitle: "1.9.0–1.9.1 版本说明"
date: 2026-12-09
originalTitle: "v1.9.0, v1.9.1"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.9.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.9.1", "https://pi.dev/changelog/releases/1.9.0", "https://pi.dev/changelog/releases/1.9.1"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
updatedAt: "v1.9.1（2026-12-10）"
dateNote: "date 取 v1.9.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.9.0 与 v1.9.1 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。待翻译。

**内容摘要**：Pi 1.9.0（2026-12-09）新增 Google AI Ultra 套餐登录（`/login google-ai-ultra`，可使用 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite，计入该套餐月度额度）、codemode 脚本用 `api(...)` 查询命名空间和工具的紧凑 TypeScript 签名，以及 `/model` 和 `/scoped-models` 的模型标签与排序；`codemode` 工具说明长度约为原来的三分之一、各会话相同，`codemode.inlineBudget` 默认从 3000 改为 0，`pi.getAllTools()` 报告 `outputSchema`。1.9.0 还修复了 `searchTools` 按命名空间共享描述排序、MCP `direct` 工具参数名被提供商拒绝导致所有请求失败、仅用 `LLAMA_BASE_URL` 配置时 llama.cpp 模型列表为空、无效 `keybindings.json` 被静默忽略等问题。Pi 1.9.1（2026-12-10）推出 Radius 会员，系统提示新增随模型切换的 `model` 小节（没有它时 Qwen4 35B A3B 约一半 agent 回合跳过推理），Radius 默认模型改为 `deepseek-v4.1-flash` 并退役 `balanced` 虚拟模型。1.9.1 还修复 `/export`、`/share`、`--export` 的 token 与成本统计与 `/session` 不一致、长转录缩放重绘慢、`pi update` 在 Bun 全局安装上改掉 shebang、以及 stdio MCP 服务器退出后子进程残留和退出挂起等。

**保留理由**：给出 Google AI Ultra 登录、codemode 从工具说明内联声明转向 `api()` 查询与 `codemode` 系统提示区、以及模型标签排序的版本节点，并记录 1.9.1 起 Radius 会员与 `model` 系统提示小节进入 Pi。
