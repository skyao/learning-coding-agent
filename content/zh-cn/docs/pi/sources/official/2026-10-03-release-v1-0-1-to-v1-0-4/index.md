---
title: "Pi 1.0.1–1.0.4 版本说明"
linkTitle: "1.0.1–1.0.4 版本说明"
date: 2026-10-03
originalTitle: "v1.0.1, v1.0.2, v1.0.3, v1.0.4"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.0.1"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.0.2", "https://github.com/earendil-works/pi/releases/tag/v1.0.3", "https://github.com/earendil-works/pi/releases/tag/v1.0.4", "https://pi.dev/changelog/releases/1.0.1", "https://pi.dev/changelog/releases/1.0.2", "https://pi.dev/changelog/releases/1.0.3", "https://pi.dev/changelog/releases/1.0.4"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.0.4（2026-10-05）"
dateNote: "date 取 v1.0.1 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.0.1、v1.0.2、v1.0.3、v1.0.4 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.0.1 的新功能有 Nix flake 安装、MCP 服务器的项目级覆盖（`.pi/mcp.json` 与 `/mcp` 可对用户级服务器单独启停或改 `exposure`）、MCP 的 `oauth.clientRegistration: "cimd"`（以 Client ID Metadata Document 标识 pi）、可为未注册工具绘制调用的 `pi.registerToolRenderer()`，以及 Cloudflare Clef 分类器模型可在 codemode 与扩展中使用；变更方面，Anthropic 对会话中途新增或重定义的工具改为内联定义，以便重定义同名工具时保留 prompt cache，另修复 codemode 循环打印导致内存耗尽（输出超过 16 Mi 字符或 100000 项即失败）以及 Bedrock thinking 签名错误等。v1.0.2 增加 `models.json` 的 `samplingParamsByThinkingLevel`，可按思考级别覆盖 OpenAI 兼容 API 的采样参数。v1.0.3 为破坏性变更：Azure provider 由 `azure-openai-responses` 改名为 `azure`，需在 `auth.json`、`models.json`、`settings.json` 中同步改名，旧会话恢复时回退到其他模型且 prompt cache 不复用；同时新增 Azure Foundry Chat Completions、codemode `image()` 将图片另存临时文件，输出文件改为仅用户可读。v1.0.4 让 `--tools`/`--exclude-tools` 支持 `*` 通配并默认保留 MCP 工具，新增 `--no-mcp`，`tools.read()` 读图返回图像块，`prepareLoadout` 隐藏的工具不再出现在系统提示规则中，codemode 内置对象改为冻结。

**保留理由**：记录了 MCP 项目级覆盖与 OAuth 注册、工具暴露与 loadout 控制、codemode 沙箱加固、工具变更下的 prompt cache 保持以及 provider 改名带来的会话兼容性影响。
