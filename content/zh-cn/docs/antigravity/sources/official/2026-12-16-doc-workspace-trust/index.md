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
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity App 的 workspace trust 在打开陌生或第三方仓库时保护电脑：在用户明确信任项目的每个文件夹之前，项目以 Restricted Mode 运行，阻止仓库内定义的可执行定制，该功能适用于个人、business 和 Enterprise 账号下的本地项目，Antigravity CLI 则另用启动信任提示。受限模式会丢弃仓库或工作区 mcp_config.json、hooks.json、工作区内或仓库清单列出的 custom agents、workflow.json 与 Python 工作流脚本、仓库打包或未安装插件中的可执行组件，以及仓库 .gemini/config.json 定义的环境变量；用户全局、组织管理和内置配置、通过插件管理器安装的插件、全局 plugins.json 列出的插件，以及仓库的规则、agent skills 和 Markdown 工作流仍可使用。多文件夹项目中只要有一个文件夹未信任，整个项目就保持受限，直到所有文件夹都被信任。可从创建项目时、Restricted Mode 横幅或 Settings > Projects 授予或撤销信任；信任按父目录、仓库根和 git worktree add 创建的关联 worktree 继承，App 数据目录内文件夹不从 home 继承，信任决定只保存在本机不跨设备同步，符号链接规范化到真实路径。信任变更从下一条消息起生效；撤销信任时若工作区 MCP server 已在运行，agent 在下一条消息停止使用它们并在重启 App 后退出。

**保留理由**：以对照表列出受限模式对 MCP、hooks、自定义 agent、Python 工作流、插件、环境变量、规则与技能的阻断和放行范围，并写明信任继承、路径规范化、多窗口同步及生效时机。

---

工作区信任

适用于：Antigravity App

工作区信任（Workspace trust）在你在 **Antigravity App** 中打开陌生或第三方仓库时保护你的电脑。在你明确信任[项目](https://antigravity.google/docs/projects)中的每个文件夹之前，项目以**受限模式（Restricted Mode）**运行，阻止仓库内定义的可执行定制。

提示

工作区信任适用于 Antigravity App 中个人、[business](https://antigravity.google/docs/business) 和 [Enterprise](https://antigravity.google/docs/enterprise) 账户下的本地项目（Antigravity CLI 使用自己单独的启动信任提示）。如果你的项目文件夹不包含任何仓库级的可执行定制，你可以正常工作，不会看到信任提示或横幅。

## 什么是受限模式？

仓库可以包含启动本地服务器、运行 shell 钩子、注入环境变量或执行 Python 工作流脚本的配置文件。在没有信任边界的情况下打开陌生仓库，可能会在你的机器上自动运行不受信任的代码。

当项目包含至少一个未受信任的文件夹时，Antigravity App 会强制执行受限模式：

*   **跳过可执行的仓库代码：** 由仓库控制的定制在读取或启动之前会被丢弃。
*   **个人工具和内置工具保持活动：** 你自己的全局定制、内置功能、组织管理的定制以及不可执行的仓库指令继续工作。
*   **多文件夹项目的全文件夹规则：** 如果项目包含多个文件夹，即使只有一个文件夹未受信任，整个项目也会保持在受限模式中，直到其所有文件夹都被信任。

## 阻止与允许的内容

受限模式将可执行的仓库代码与你自行安装的不可执行提示词文本和定制区分开来。

| 定制类型 | 在受限模式中阻止 | 在受限模式中允许 |
| --- | --- | --- |
| [模型上下文协议（MCP）服务器](https://antigravity.google/docs/mcp) | 仓库或工作区的 `mcp_config.json` 文件 | 用户全局、组织管理和内置的 MCP 配置 |
| [JSON 钩子](https://antigravity.google/docs/hooks) | 仓库或工作区的 `hooks.json` 文件 | 用户全局、组织管理和内置的钩子 |
| [自定义智能体](https://antigravity.google/docs/subagents) | 工作区内或由仓库清单列出的智能体文件 | 用户全局、组织管理、内置和对话创建的智能体 |
| [Python 工作流](https://antigravity.google/docs/dynamic-workflows) | 仓库中的 `workflow.json` 定义和 Python 工作流脚本 | 用户全局、组织管理和内置的工作流 |
| [插件](https://antigravity.google/docs/plugins) | 仓库自带或未安装插件的可执行组件（MCP 服务器、钩子、智能体、工作流和 sidecars） | 内置插件、组织管理的插件、使用插件管理器安装的插件、全局 `plugins.json` 中列出的插件，以及仓库插件中不可执行的规则和智能体技能 |
| 工作区环境变量 | 仓库 `.gemini/config.json` 文件中定义的环境变量 | 你正常的系统和用户环境 |
| [规则](https://antigravity.google/docs/rules)、[智能体技能](https://antigravity.google/docs/skills)和 Markdown 工作流 | 无 | 仓库规则、智能体技能和旧版 Markdown 工作流 |

## 信任或取消信任项目文件夹

你可以随时从 Antigravity App 的三个位置授予或撤销信任：创建项目时、从受限模式横幅，或在项目设置中。

### 创建项目时

当你创建的项目包含带有受阻定制的未受信任文件夹时，Antigravity App 会打开 **Trust folders in `<project>`?** 对话框。

![Antigravity App 中的 Trust folders 对话框，解释受限模式，列出未受信任的文件夹路径，并显示 Stay restricted 和 Trust 按钮](images/img-01-d7bbd2.png)

1.  查看对话框中显示的未受信任文件夹路径列表。
2.  点击 **Trust** 信任所有列出的文件夹，其定制从你的下一条消息起生效；或点击 **Stay restricted**（或按 Esc）让项目保持在受限模式。

警告

信任一个文件夹也会允许其父文件夹中的定制，直到其仓库的根目录。只信任你信任其来源和仓库内容的文件夹。

### 从受限模式横幅

只要打开的项目处于受限模式且存在受阻的定制，Antigravity App 就会在聊天输入框上方显示 **This project is in Restricted Mode**。

![Antigravity App 消息框上方的 Restricted Mode 横幅，其解释工具提示处于打开状态，右侧有一个 Trust 按钮](images/img-02-2b517c.png)

1.  悬停或聚焦 **This project is in Restricted Mode** 以查看受限模式会阻止哪些内容的摘要。
2.  点击 **Trust** 立即信任项目中所有未受信任的文件夹。横幅会消失，你的决定从下一条消息起生效。

### 从项目设置

要检查或更改单个本地文件夹的信任状态，打开 **Settings** > **Projects**。每个本地文件夹行会显示一个信任徽标和一个操作按钮：

![Antigravity App 的项目设置，列出三个本地文件夹，带有 Trusted、Trusted (inherited) 和 Not trusted 徽标，旁边是 Untrust 和 Trust 按钮](images/img-03-bf06b6.png)

*   **Trusted：** 你已明确信任此文件夹。点击 **Untrust** 撤销信任。
*   **Trusted (inherited)：** 此文件夹从已信任的父目录、仓库根或关联的 Git worktree 继承信任。悬停或聚焦徽标可查看授予信任的路径，或点击 **Untrust** 撤销信任。
*   **Not trusted：** 此文件夹未受信任。点击 **Trust** 信任它。

对继承的文件夹点击 **Untrust** 会移除所有授予其信任的已存信任条目，例如已信任的父目录或仓库根。同样依赖该父条目的其他子文件夹也会变为未受信任。

## 信任继承如何工作

工作区信任使用你本地的文件系统层级和 Git 仓库布局，因此你不必逐个批准每个子文件夹：

*   **子文件夹继承自已信任的父级：** 如果你信任父目录如 `/path/to/projects`，子文件夹如 `/path/to/projects/my-app` 会自动继承信任。
*   **向上发现父级直到仓库根：** 因为[定制发现](https://antigravity.google/docs/customization-discovery)会从项目文件夹向上遍历到其仓库根，信任一个子文件夹也会允许位于父目录中、直到该仓库根的定制。
*   **关联的 Git worktree：** 使用 `git worktree add` 创建的关联 Git worktree 从其经过验证的主仓库继承信任。未受信任的文件夹无法伪造 worktree 链接来借用无关的已信任仓库的信任。
*   **App 数据目录隔离：** 存储在 Antigravity App 数据目录内的文件夹（例如托管 worktree）不会从你的 home 目录或从 app 数据目录本身继承信任。它们仅通过自身条目或其经过验证的主仓库获得信任。

## 跨机器与窗口的信任

工作区信任决定保存在你的电脑本地，不会跨设备同步，因为已信任的文件夹路径特定于每台机器：

*   **符号链接：** 文件夹路径会规范化为其规范的、解析符号链接后的路径。例如 macOS 上的 `/var` 和 `/private/var` 会解析为同一个信任条目。
*   **多个窗口：** 信任更新以原子方式写入，并会自动重载到同一台电脑上打开的所有 Antigravity App 窗口。

## 常见问题

### 信任或取消信任的更改何时生效？

信任更改从对话中你的下一条消息起生效。如果你在取消信任某个文件夹时，该文件夹的工作区 MCP 服务器已在运行，智能体会在下一条消息时停止使用它们，并且这些服务器会在你重启 Antigravity App 时退出。

### 为什么创建项目时没有看到信任提示？

仅当新建项目包含至少一个未受信任的文件夹，且受限模式正在主动阻止某项仓库定制时，Antigravity App 才会提示你。没有受阻可执行定制的干净文件夹会立即打开，不会中断你的工作流。

### 受限模式会阻止我自己安装的插件吗？

不会。内置插件、组织管理的插件、使用插件管理器安装的插件，以及全局 `plugins.json` 中列出的插件在受限模式中保留全部能力。只有捆绑在未受信任仓库内或由仓库清单引用的插件会被限制为仅保留其不可执行的规则和智能体技能。

## 相关安全指南

*   [权限](https://antigravity.google/docs/permissions)：控制智能体可访问的工具、文件、命令和 URL。
*   [终端沙箱](https://antigravity.google/docs/sandbox)：在操作系统级容器边界内隔离智能体的 shell 命令。
*   [定制发现](https://antigravity.google/docs/customization-discovery)：了解 Antigravity 在哪里查找仓库和个人定制。
*   [管理控制与安全](https://antigravity.google/docs/business/security)：为 Gemini Enterprise 和 business 账户配置组织范围的策略。
