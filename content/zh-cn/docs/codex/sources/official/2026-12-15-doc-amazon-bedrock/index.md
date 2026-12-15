---
title: "Codex 文档：通过 Amazon Bedrock 使用 Codex"
linkTitle: "Amazon Bedrock"
date: 2026-12-15
originalTitle: "Use ChatGPT and Codex with Amazon Bedrock"
sourceUrl: "https://learn.chatgpt.com/docs/amazon-bedrock"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。文中的 3 张示意图下载到 images/。待翻译。

**内容摘要**：该页说明如何把本地 ChatGPT 和 Codex 配置为使用 Amazon Bedrock 提供的 OpenAI 模型，此时请求不经过 OpenAI 托管的 Responses API，认证使用 Bedrock API key 或 AWS IAM 凭证。可在 CLI 或桌面端登录页选择 Use Amazon Bedrock，或手动编辑 `~/.codex/config.toml` 选择 `amazon-bedrock-runtime`（Bedrock Runtime，Global/Geo 跨区域推理）或 `amazon-bedrock`（Bedrock Mantle，区域内推理）。支持的模型包括 GPT-6 Astra、GPT-6 Sol、GPT-6 Luna，以及仅通过 Mantle 在 `us-east-2` 供获批客户使用的 Daybreak Blue 与 Daybreak Red。该配置仅支持本地 ChatGPT/Codex 工作流，不支持托管版 ChatGPT 网页、Codex cloud 及依赖 OpenAI 托管云服务的功能；Runtime 不提供托管 web search（可用 Mantle 并设置 `web_search = "cached"`），Fast mode 不可用。OpenAI 负责客户端配置与本地体验，AWS 凭证、权限、限额和 Bedrock 服务问题由 AWS 管理员或 AWS Support 处理。

**保留理由**：官方对 Codex/ChatGPT 接入 Amazon Bedrock 的认证方式、两种 provider、模型 ID、功能可用性差异和支持边界的完整说明。
