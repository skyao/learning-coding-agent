---
title: "SDK 本地模型：LiteRT 与 OpenAI 兼容服务器"
linkTitle: "SDK 本地模型"
date: 2026-12-15
originalTitle: "Local models"
sourceUrl: "https://antigravity.google/docs/sdk/local-models/"
altUrls: ["https://antigravity.google/docs/sdk/local-models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 模型, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：介绍 Antigravity Python SDK 的两种本地模型配置：`LiteRTAgentConfig` 通过 LiteRT-LM 在设备上运行 `.litertlm` 检查点，默认使用 GPU 后端并支持 NPU/CPU，自动应用 `.lightweight()` 预设、40,960 token 压缩阈值和多轮 KV 前缀缓存；运行 Gemma 4 26B A4B 并带 64k KV 缓存建议至少 24 GB 显存或统一内存，导入约下载 16.8 GB 权重。`LocalOpenAIAgentConfig` 连接 Ollama、LM Studio 或 vLLM 等外部 OpenAI 兼容服务器，不会自动应用 `.lightweight()`。NVIDIA TensorRT-RTX 以预览形式提供，要求 Linux x86_64 或 Windows 11 x64、NVIDIA RTX 30 系列及以上且至少 16 GB 显存，解码约快 3 倍，启用 MTP 推测解码再提速 1.2 到 1.45 倍。设备端视觉需要 google-antigravity >= 0.1.24 和 litert-lm >= 0.19.1。

**保留理由**：提供 SDK 接入本地模型的配置分工、硬件门槛与性能数据，以及自动压缩、KV 缓存、视觉后端和 OpenAI 兼容服务器的错误处理等细节，是理解 SDK 离线运行机制的官方资料。
