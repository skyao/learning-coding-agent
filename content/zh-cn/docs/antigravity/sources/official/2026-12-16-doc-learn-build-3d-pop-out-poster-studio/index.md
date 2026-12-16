---
title: "构建 3D 弹出式海报工作室"
linkTitle: "构建 3D 海报工作室"
date: 2026-12-16
originalTitle: "Build a 3D pop-out poster studio"
sourceUrl: "https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio/"
altUrls: ["https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这篇教程从空文件夹构建 3D Pop-Out Poster Studio，使用 Antigravity App 或 Antigravity CLI 中的 /rewind（CLI 别名 /undo）、/btw 和 /copy，把一张平面京都海报拆成四个可倾斜、重新打光、逐层编辑并保存为独立 3D 网页卡片的浮动图层。示例由 Nano Banana 3 驱动，对个人 Google 账号无需额外设置即可使用；在本地工作室中实时调用 gemini-nano-banana-3 拆分海报和编辑图层是可选的，需要启用 API 计费的 GEMINI_API_KEY，内置 Kyoto 样本无需 API key 即可使用。构建要求 Node.js 22+、无外部 npm 包，使用 /v1beta/interactions，本地服务监听 127.0.0.1:4180，带 CSP 头和 /api/health、/api/samples、/api/decompose、/api/edit-layer、/api/export-html 接口，并用 node --test 测试。教程演示先构建干净的第 1 轮迭代，再测试霓虹 CRT 扫描线故障滤镜并用 /rewind 或 App 的 Undo 连文件带对话回滚到第 1 轮，用 /btw 起草把第 2 层三花猫换成柴犬的提示词并以 /copy btw 复制原始 Markdown，最后运行测试、启动服务器并逐项验证。可用性部分说明 /rewind 和 /btw 在所有套餐可用，该轻量构建可在所有套餐用 Gemini 4 Hydrogen（Medium），或在付费 Google AI Pro、Google AI Ultra 和 Gemini Enterprise 套餐用 Orchestrator。

**保留理由**：提供完整分步构建流程、起始提示词全文、/rewind 与 /btw、/copy btw 的具体操作、前提条件表、端口与鉴权排错，以及该任务的模型和套餐适用信息。
