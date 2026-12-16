---
title: "Antigravity Python SDK 示例"
linkTitle: "SDK 示例"
date: 2026-12-16
originalTitle: "Examples"
sourceUrl: "https://antigravity.google/docs/sdk/examples/"
altUrls: ["https://antigravity.google/docs/sdk/examples.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Google Antigravity 官方 Python SDK 仓库的 examples 目录包含 38 个可独立运行的脚本，其中 `examples/getting_started/` 有 28 个单功能示例，`examples/deep_dives/` 有 10 个多功能应用。运行前需创建 Python 3.10+ 虚拟环境、安装 PyPI 上的 `google-antigravity`、设置 `GEMINI_API_KEY` 并克隆仓库；仓库不含编译好的 `localharness` 二进制，因此必须先通过 pip 安装而不是仅把仓库根目录加入 `PYTHONPATH`。部分示例有额外依赖，如 OpenTelemetry 需要 `google-antigravity[otel]`，本地模型需要 `litert-lm` 与 `.litertlm` 检查点，`vertex.py` 需要 `VERTEX_API_KEY` 或 `GOOGLE_CLOUD_PROJECT` 加 ADC，`on_file_change` 需要 `watchfiles`。文档按主题用表格列出各脚本演示的 API 与配置，覆盖工具、Skills、MCP、子 agent、`@beta.workflows.define` 工作流、策略与沙箱、10 个生命周期 hook 装饰器、触发器、可观测性，以及可安装为 skill 的 `google-antigravity-sdk`。

**保留理由**：按主题整理了全部 38 个官方示例脚本的名称、演示 API、对应指南和运行要求（含 pip 安装 localharness 与可选依赖），是 SDK 能力清单和可直接运行代码入口的对照表。
