---
title: "SDK 工具与 Skills：内置工具、自定义工具和 Skills"
linkTitle: "SDK 工具与 Skills"
date: 2026-12-15
originalTitle: "Tools and skills"
sourceUrl: "https://antigravity.google/docs/sdk/tools/"
altUrls: ["https://antigravity.google/docs/sdk/tools.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档列出 SDK 的 `BuiltinTools` 枚举及默认开关状态：`LocalAgentConfig` 默认启用 11 个工具，不含 `ASK_QUESTION` 和 3 个已弃用的目录搜索工具。可通过 `CapabilitiesConfig` 的 `enabled_tools` 或 `disabled_tools` 过滤内置工具，二者互斥；`run_command` 默认被 `policy.confirm_run_command()` 拒绝，`RunCommandConfig` 可配置守护进程、命令超时与 OS 沙箱，未设超时时默认 600 秒。自定义 Python 工具支持同步与异步函数、绑定方法、`functools.partial`、可调用类实例和 `ToolWithSchema`，可用 `ToolContext` 在会话内共享状态，并与内置工具走同一策略管线。Agent Skills 可从 `SKILL.md` 目录（`skills_paths`）或内存中的 `InlineSkill`（`inline_skills`）按需加载，二者在本地根配置上互斥。

**保留理由**：给出内置工具清单、默认开关、超时与截断等具体配置上限，以及自定义工具和 Skills 的完整接入方式，是 SDK 扩展机制的一手参考。
