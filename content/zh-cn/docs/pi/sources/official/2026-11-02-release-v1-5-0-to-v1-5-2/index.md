---
title: "Pi 1.5.0–1.5.2 版本说明"
linkTitle: "1.5.0–1.5.2 版本说明"
date: 2026-11-02
originalTitle: "v1.5.0, v1.5.1, v1.5.2"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.5.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.5.1", "https://github.com/earendil-works/pi/releases/tag/v1.5.2", "https://pi.dev/changelog/releases/1.5.0", "https://pi.dev/changelog/releases/1.5.1", "https://pi.dev/changelog/releases/1.5.2"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.5.2（2026-11-10）"
dateNote: "date 取 v1.5.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.5.0、v1.5.1、v1.5.2 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.5.0 的新功能有：扩展包更新后在下次启动显示更新日志（`pi.changelogPath`、`collapseChangelog`）、大型工具调用增量解析与渲染复用带来的更快流式输出、`PI_SELF_UPDATE_COMMAND`/`selfUpdateCommand` 自定义自更新、GPT-6.1 Terra。其破坏性变更是工具参数校验改用 `@earendil-works/pi-schema`：TypeBox 中超出 JSON Schema 的特性（`Type.Refine()`、`Type.BigInt()`、`Type.Undefined()`、codecs、`Format.Set()`）不再生效，纯 JSON Schema 工具（含 MCP 工具）获得与 TypeBox 工具相同的类型转换，校验失败信息格式随之改变。MCP OAuth 默认改用 `oauth.clientRegistration: "auto"`（支持则用 CIMD，否则动态注册），系统提示被精简，并移除原生 OS `sandbox/` 扩展示例，改推 Gondolin 示例或容器化指南。v1.5.1 的新功能有 `pi auth login/logout <provider>`、`cacheWarming` 默认改为 `"idle"`（空闲时最多 30 分钟保持缓存预热）、Anthropic 消息线程（只发送新消息、上下文变化时回退完整请求）、Mermaid 图表增强、GitHub Copilot 的 Microsoft-Decision-1 分类器；破坏性变更两项：自定义 `GrepOperations.readFile` 不再被调用（grep 改由 ripgrep 提供上下文行，远程搜索须覆盖 `execute()`），以及禁用所有工具时 OpenAI 兼容模型不再发送 `"tools": []`，需要时设 `compat.requiresToolsWithToolHistory: true`；另新增 Claude Fable 5.2 并把 anthropic 默认模型改为 Claude Opus 5.5。v1.5.2 在会话工作目录已不存在时提供 `Continue`、`Fork`、`Cancel` 选择。

**保留理由**：覆盖工具参数校验体系迁移、MCP OAuth 注册策略、prompt cache 预热与 Anthropic 消息线程、沙箱方案取舍，以及会话目录丢失时的恢复策略。
