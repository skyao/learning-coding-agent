---
title: "Agent 设置"
linkTitle: "Agent 设置"
date: 2026-12-14
originalTitle: "Agent settings"
sourceUrl: "https://antigravity.google/docs/agent-settings/"
altUrls: ["https://antigravity.google/docs/agent-settings.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：页面说明如何配置智能体执行终端命令、修改文件和使用终端沙箱的方式。App 的更新权限设置包含 Request Review（默认）、Auto 和 Turbo 三种预设，自 v2.39.0 起原有的 Default 与 Request Review 合并为 Request Review，Auto 在 v2.23.0+（macOS/Linux）与 v2.26.0+（Windows）可用且不适用于企业账号；预设可在全局、单项目或消息框三处切换。App 的历史权限设置适用于商业和企业账号，包含 Terminal command auto execution、Agent non-workspace file access 和 Terminal sandbox mode，默认仅可访问项目内文件夹及 ~/.gemini/antigravity/。CLI 通过 agentMode（default、auto、accept-edits、plan）、toolPermission（request-review、proceed-in-sandbox、strict、always-proceed）、enableTerminalSandbox 和 allowNonWorkspaceAccess 控制行为，配置在 ~/.gemini/antigravity-cli/settings.json 或通过 /config、命令行参数设置；auto 模式自 v1.3.5+（macOS/Linux）和 v1.4.4+（Windows）可用，企业账号除外。

**保留理由**：汇总了 App 新旧两套权限预设的语义与版本变更历史，以及 CLI 的四个设置项取值、默认值和覆盖关系，包含版本门槛、企业账号例外与沙箱不可用时的回退行为。

---
