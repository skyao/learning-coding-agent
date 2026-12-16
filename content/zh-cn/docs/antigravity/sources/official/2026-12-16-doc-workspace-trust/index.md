---
title: "工作区信任"
linkTitle: "工作区信任"
date: 2026-12-16
originalTitle: "Workspace trust"
sourceUrl: "https://antigravity.google/docs/workspace-trust/"
altUrls: ["https://antigravity.google/docs/workspace-trust.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity App 的 workspace trust 在打开陌生或第三方仓库时保护电脑：在用户明确信任项目的每个文件夹之前，项目以 Restricted Mode 运行，阻止仓库内定义的可执行定制，该功能适用于个人、business 和 Enterprise 账号下的本地项目，Antigravity CLI 则另用启动信任提示。受限模式会丢弃仓库或工作区 mcp_config.json、hooks.json、工作区内或仓库清单列出的 custom agents、workflow.json 与 Python 工作流脚本、仓库打包或未安装插件中的可执行组件，以及仓库 .gemini/config.json 定义的环境变量；用户全局、组织管理和内置配置、通过插件管理器安装的插件、全局 plugins.json 列出的插件，以及仓库的规则、agent skills 和 Markdown 工作流仍可使用。多文件夹项目中只要有一个文件夹未信任，整个项目就保持受限，直到所有文件夹都被信任。可从创建项目时、Restricted Mode 横幅或 Settings > Projects 授予或撤销信任；信任按父目录、仓库根和 git worktree add 创建的关联 worktree 继承，App 数据目录内文件夹不从 home 继承，信任决定只保存在本机不跨设备同步，符号链接规范化到真实路径。信任变更从下一条消息起生效；撤销信任时若工作区 MCP server 已在运行，agent 在下一条消息停止使用它们并在重启 App 后退出。

**保留理由**：以对照表列出受限模式对 MCP、hooks、自定义 agent、Python 工作流、插件、环境变量、规则与技能的阻断和放行范围，并写明信任继承、路径规范化、多窗口同步及生效时机。
