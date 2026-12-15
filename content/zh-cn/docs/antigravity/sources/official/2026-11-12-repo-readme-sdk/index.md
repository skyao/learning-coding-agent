---
title: "Google Antigravity SDK"
linkTitle: "Antigravity SDK"
date: 2026-11-12
originalTitle: "Google Antigravity SDK"
sourceUrl: "https://github.com/google-antigravity/antigravity-sdk-python/blob/main/README.md"
altUrls: []
author: "Google Antigravity 团队"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
updatedAt: "68c6be75cc"
dateNote: "date 取仓库 README.md 最后一次提交的日期；updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：经 GitHub raw 取仓库根目录 README.md；原文存为 original.md，待翻译。

**内容摘要**：Google Antigravity SDK 是用于构建由 Antigravity 和 Gemini 驱动的 AI 智能体的 Python SDK，提供有状态的基础设施层封装智能体循环。通过 pip install google-antigravity 安装，SDK 依赖随平台 wheel 发布的编译运行时二进制，仓库本身不包含二进制，必须在 PyPI 安装。它支持 Gemini Enterprise Agent Platform（原 Vertex AI）的 Express Mode（API key）与 Standard Mode（project、location、ADC），并提供 Agent、Conversation、hooks 与策略、触发器、MCP、自定义工具和多模态输入等能力。默认策略拒绝执行 shell 命令 run_command，可通过 policies 与 CapabilitiesConfig 分别控制权限和模型可见工具。SDK 支持 Gemma 4 和 LiteRT-LM 的本地离线工作流，推荐 gemma-4-26B-A4B-it-gpu.litertlm、至少 24GB 显存或共享内存和 64K 上下文，项目以 Apache 2.0 许可发布。

**保留理由**：提供 Python SDK 的安装约束、三层架构、默认策略和本地 Gemma 4 离线运行条件，是 SDK 公告之外的具体接口与运行细节。

---
