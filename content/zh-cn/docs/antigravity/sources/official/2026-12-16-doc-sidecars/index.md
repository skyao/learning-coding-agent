---
title: "Sidecars（后台进程）"
linkTitle: "Sidecars 后台进程"
date: 2026-12-16
originalTitle: "Sidecars"
sourceUrl: "https://antigravity.google/docs/sidecars/"
altUrls: ["https://antigravity.google/docs/sidecars.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Sidecars 是随 Antigravity 一起运行的后台进程，Antigravity 管理其生命周期，在崩溃或出错时自动重启，适用于常驻后台脚本、定时循环任务和响应事件。Antigravity 在 `~/.gemini/config/sidecars/` 和 `~/.gemini/config/plugins/<pluginName>/sidecars/` 中查找 `sidecar.json`，目录名作为 sidecar ID，插件中的 ID 为 `<pluginName>/<sidecarName>`。`sidecar.json` 支持 `command` 或 `builtin`（目前仅 `schedule`，二者互斥）、`args`、`restart_policy`（`always`、`on-failure`、`never`，默认 `always`）、`description`、`env` 和 `display_name`；sidecars 默认禁用，需在 `~/.gemini/config/config.json` 中为各 sidecar 设置 `enabled`，可选 `projectId`。`schedule` 内建以五字段 cron 表达式（可加 `CRON_TZ=<IANA zone>` 前缀）运行循环命令，Automations 则是结合 `schedule`、`agentapi new-conversation` 以及可选 `arguments`、`agent_permissions` 的定时 sidecar。`agentapi` CLI 提供 `new-conversation` 和 `send-message` 两个子命令，运行时数据存入 `~/.gemini/antigravity/sidecar_data/<sidecarId>/`。

**保留理由**：给出 sidecar.json 的完整字段与互斥规则、全局与插件 sidecar 的发现路径、用户启用配置、schedule 内建与 Automations 的参数结构，以及 agentapi 子命令和运行时数据目录。
