---
title: "远程工作方式"
linkTitle: "远程工作方式"
date: 2026-12-16
originalTitle: "Working remotely"
sourceUrl: "https://antigravity.google/docs/learn/working-remotely/"
altUrls: ["https://antigravity.google/docs/learn/working-remotely.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：页面对比 Antigravity 的三种跨机器方案：Connect over SSH 用于从笔记本 App 打开远程 Linux 服务器上的文件；Remote Control 用于文件和工具在本地电脑时从手机或其他浏览器查看和审批；Remote Agents 在 Google 云端使用 GitHub、Google Drive 或上传文件运行，电脑关机也能继续。文章用表格列出三者在适用计划、电脑休眠后的行为、可访问的文件与工具、内置浏览器等方面的差异，例如 Remote Agents 仅面向 Google AI Pro 或 Ultra 个人用户且不含 Free、Plus 或企业版，Connect over SSH 需要 64 位 Linux 服务器。文中还给出 App 和 CLI 的启动方法，包括 SSH 连接、/remote-control 与 agy remote-control start、agy --remote-agent 等命令。

**保留理由**：集中对比三种名称相近的远程方案的使用前提、休眠行为、文件访问和启动命令，帮助区分各自边界。

---

远程工作方式

适用于：Antigravity App、Antigravity CLI、Web

Antigravity 有三个名称相似的跨机器选项。忽略「remote」一词，问两个问题：**你在哪里输入？**以及**Antigravity 应该在哪里工作？**

要首先为自己的电脑挑选应用？请参见[选择使用形态](https://antigravity.google/docs/learn/choosing-a-surface)。

![按你在哪里输入、Antigravity 在哪里工作以及电脑休眠时会发生什么，对比 Connect over SSH、Remote Control 和 Remote Agents 的示意图](images/img-01-ad3997.svg)

* * *

## 你应该选哪一个？

*   **[通过 SSH 连接（Connect over SSH）](https://antigravity.google/docs/ssh)**（SSH 是通往另一台计算机的安全连接）：你的文件位于远程 Linux 服务器上，而你想从笔记本电脑上的 App 打开它们。
*   **[远程控制（Remote Control）](https://antigravity.google/docs/remote-control):** 你的文件和工具位于你自己的电脑上，而你想从手机或另一个浏览器查看进度或批准步骤。
*   **[远程智能体（Remote Agents）](https://antigravity.google/docs/remote-agents):** 你想让 Antigravity 使用 GitHub、Google Drive 或上传的文件在 Google 云端运行，这样你的笔记本电脑可以保持关机。

**Remote Control** 和 **Remote Agents** 都在 [antigravity.google.com](https://antigravity.google.com) 打开。使用切换器菜单在云端聊天和你已连接的电脑之间跳转，并将该站点添加到手机主屏幕，以便在 Antigravity 完成或需要输入时接收提醒。

* * *

## 需要检查的关键限制

| 检查项 | [Connect over SSH](https://antigravity.google/docs/ssh) | [Remote Control](https://antigravity.google/docs/remote-control) | [Remote Agents](https://antigravity.google/docs/remote-agents) |
| --- | --- | --- | --- |
| **谁可以使用** | 个人和商业计划；需要 64 位 Linux 服务器。 | 两台设备上使用同一个 Google 账户（受计划和组织策略约束）。 | 个人 **Google AI Pro** 或 **Ultra**（逐步推出）；不包含 Free、Plus 或商业版。 |
| **如果你的电脑休眠** | 在服务器上继续运行并自动重新连接。 | 手机或查看方可以休眠；你的主电脑必须保持唤醒。 | 在你离线时继续在云端运行。 |
| **文件与本地工具** | 远程服务器的文件夹、工具和[自定义配置](https://antigravity.google/docs/learn/extending-antigravity)。 | 你电脑上的文件、未保存的编辑和本地工具。 | GitHub 仓库、Google Drive 或上传内容，以及仓库或上传的规则和技能。不支持仅本地的文件夹或工具。 |
| **内置浏览器** | 不内置（链接在本地打开；`/browser` 可以附加到服务器上的 Chrome）。 | 使用你电脑的浏览器设置。 | 在云端环境中运行（在桌面网页上实时查看）。 |

请查看上面各个链接指南，了解完整的操作系统要求、最低版本、语音支持以及不支持的 CLI（终端应用）命令。

* * *

## 最快的开始方式

### 通过 SSH 连接

### Antigravity App

在侧边栏（需要**软件工程（Software Engineering）**布局）中，点击 **Create New Project** > **SSH Host…**，输入你的服务器详情并登录。设置帮助请参见[通过 SSH 连接](https://antigravity.google/docs/ssh)。

### Antigravity CLI

远程 App 窗口仅限 App 使用。请在终端（命令行窗口）中在服务器上安装 CLI，用 `ssh` 连接并运行 `agy`：

```bash
ssh user@host
agy
```

登录和麦克风提示请参见[通过 SSH 登录](https://antigravity.google/docs/install?tab=cli#remote-ssh-oauth-flow)和[通过 SSH 使用语音听写](https://antigravity.google/docs/cli/commands/voice)。

### 远程控制

### Antigravity App

打开 **Settings** > **Application**，开启 **Enable Remote Control**，并在 [antigravity.google.com](https://antigravity.google.com) 选择你的电脑。故障排查请参见[远程控制](https://antigravity.google/docs/remote-control)。

### Antigravity CLI

在活跃的 `agy` 聊天中运行 `/remote-control`，并在浏览器中打开打印出的链接（`/remote-control off` 会断开连接）。对于始终在线的电脑，请运行 `agy remote-control start`。参见[远程控制](https://antigravity.google/docs/remote-control?tab=cli)。

在 Antigravity CLI 中开启 Remote Control 并在浏览器中继续。

### 远程智能体

### Antigravity App

在消息框的项目菜单中，点击 **New Project** > **Remote**，附加 GitHub 仓库、Google Drive 文件或上传内容，然后开始聊天（或者无需安装，直接打开 [antigravity.google.com](https://antigravity.google.com)）。限制和插件请参见[远程智能体](https://antigravity.google/docs/remote-agents)。

![Antigravity App 中的 Create Project 对话框，已选中 Remote 标签页并显示 Add Resource 按钮](images/img-02-b6949b.png)

### Antigravity CLI

运行 `agy --remote-agent` 启动云端聊天，运行 `/projects` 附加文件，运行 `agy --remote-agent -c` 继续你上一次的聊天。版本和支持不支持的命令请参见[远程智能体](https://antigravity.google/docs/remote-agents?tab=cli)。

![Antigravity CLI Projects 连接菜单，显示 Google Drive、GitHub 和 Upload Files](images/img-03-710190.png)

离开时想让工作（或[多智能体运行](https://antigravity.google/docs/learn/choosing-an-agent-pattern)）继续进行？接下来，在[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs)中设置安全边界。

* * *

## 后续步骤

[

Learn 中的下一篇

权限与无人值守运行

设置你离开时 Antigravity 可以做什么。

](https://antigravity.google/docs/learn/permissions-and-unattended-runs/)[

功能

Connect over SSH

在 Antigravity App 中打开 Linux 服务器。

](https://antigravity.google/docs/ssh/)[

功能

Remote Control

从任何浏览器查看你保持唤醒的电脑。

](https://antigravity.google/docs/remote-control/)[

功能

Remote Agents

使用 GitHub、Drive 或上传内容运行云端聊天。

](https://antigravity.google/docs/remote-agents/)
