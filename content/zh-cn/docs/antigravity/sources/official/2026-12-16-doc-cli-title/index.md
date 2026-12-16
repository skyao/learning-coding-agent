---
title: "终端标题自定义"
linkTitle: "终端标题自定义"
date: 2026-12-16
originalTitle: "Terminal title customization"
sourceUrl: "https://antigravity.google/docs/cli/title/"
altUrls: ["https://antigravity.google/docs/cli/title.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 如何通过自定义 title 命令设置终端窗口标题，以便在窗口最小化或失焦时仍能查看 agent 进度。在 ~/.gemini/antigravity-cli/settings.json 中添加 title 配置块，把 command 指向自定义 shell 脚本（例如 ~/.gemini/antigravity-cli/title.sh）。每当 agent 状态变化时，CLI 用 sh -c（Windows 为 cmd /c）运行该命令，把与状态栏脚本相同的会话 JSON 状态（包含 cwd、conversation_id、agent_state、vcs 等字段）从 stdin 传入，并用 stdout 输出设置窗口标题；多行输出以空格连接，控制字符会被移除，但不解析 ANSI 颜色码。title 块支持 command、type（默认 "command"，唯一支持类型）、enabled（默认 true）三个属性，且必须写成对象而不能是布尔值。官方 GitHub 提供可自适应的 title.sh 示例脚本。

**保留理由**：给出 title 配置块的字段与默认值、状态 JSON 的来源与字段范围、脚本执行及输出处理的具体规则。
