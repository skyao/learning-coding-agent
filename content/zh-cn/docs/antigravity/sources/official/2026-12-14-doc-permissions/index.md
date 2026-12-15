---
title: "Agent 权限"
linkTitle: "Agent 权限"
date: 2026-12-14
originalTitle: "Agent permissions"
sourceUrl: "https://antigravity.google/docs/permissions/"
altUrls: ["https://antigravity.google/docs/permissions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 使用统一细粒度权限引擎，把敏感操作表示为 action(target) 权限资源，并依 Deny > Ask > Allow 的优先级在 Deny、Ask、Allow 三个列表中评估；默认回退中文件读写在工作区内自动允许，网页读取、个别域名操作、命令和 MCP 默认询问。App 提供 Request Review（默认）、Auto、Turbo 三种权限预设，v2.39.0 起合并旧的 Default，并支持 read_file、write_file、read_url、execute_url、download_url、command、mcp 等动作，其中 command 支持前缀、regex: 正则与通配符，遇到命令替换、重定向、可执行子命令工具参数或设置 PATH、HOME 等环境变量时整行必须精确匹配，否则回退 Ask。CLI 在 ~/.gemini/antigravity-cli/settings.json 中配置 allow/ask/deny 规则，覆盖 read_file、write_file、read_url、execute_url、command、unsandboxed、mcp，并结合执行模式与 toolPermission 判断，v1.5.8+ 中 Windows 所有命令默认要求整行精确匹配。插件权限按 hooks.json、MCP 环境变量和 sidecar 声明变更触发重新确认，v2.38.0+ 在开启终端沙箱时对个人账号运行经摘要校验的固定可信 CLI，并仅授予其对应插件凭据。

**保留理由**：完整给出权限动作的 target 格式、匹配规则、默认回退与优先级示例，说明了命令精确匹配触发条件、URL/沙箱联动方式以及插件与可信 CLI 的凭据隔离机制。

---
