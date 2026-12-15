---
title: "选择执行模式"
linkTitle: "CLI 执行模式"
date: 2026-12-14
originalTitle: "Choose an execution mode"
sourceUrl: "https://antigravity.google/docs/cli/modes/"
altUrls: ["https://antigravity.google/docs/cli/modes.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity CLI 通过执行模式控制会话中修改文件或执行命令前是否暂停询问，提供 `default`、`auto`、`accept-edits`、`plan` 四种模式。`auto` 在 macOS 和 Linux 需 `v1.3.5+`、Windows 需 `v1.4.4+`，依赖终端沙箱且不适用于企业账户，自 `v1.5.7` 起 `agy` 在 `auto` 可用时默认以 `auto` 启动。会话中可按 Shift+Tab 在 `default` > `accept-edits` > `auto` > `plan` 间循环切换，也可在 `/config` 或 `settings.json` 的 `agentMode`（文件位于 `~/.gemini/antigravity-cli/settings.json`）中持久设置，或用 `--mode` 临时覆盖。`/permissions` 规则及 `--dangerously-skip-permissions`、`strict` 等全局覆盖在所有模式下仍然优先。

**保留理由**：给出各模式的精确行为与版本门槛、`agentMode`/`--mode` 的配置语义与文件路径、循环切换顺序，以及 `--mode` 取代 `--permission-mode` 和旧命令移除等迁移注意事项。

---
