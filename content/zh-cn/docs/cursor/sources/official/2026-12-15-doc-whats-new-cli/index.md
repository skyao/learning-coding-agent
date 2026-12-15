---
title: "新版 Grok Build CLI"
linkTitle: "新版 CLI"
date: 2026-12-15
originalTitle: "The new Grok Build CLI"
sourceUrl: "https://docs.grok.com/build/whats-new"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态, 多智能体, 模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：新版统一 CLI 合并了 Grok CLI 与 `agent` CLI，保留 Grok 终端界面并在底层运行改进的 agent harness，带来第三方模型、agent messaging、动态 workflow、Remote Control 和 cloud send。可用安装脚本安装，旧 Grok CLI 执行 `grok update --channel unified`，旧 `agent` CLI 执行 `cursor-agent update --channel grok`；版本号以 `2.` 开头即新 CLI。新特性包括同一会话内 agent 互相发送消息、JavaScript workflow 编排子 agent 并在 Rhai workflow 启动时自动转换为 `.js`、从 iOS 设备远程控制电脑会话、输入 `&` 或 `grok cloud send -m "<task>"` 将本地改动推到新分支交给云端 agent。`/model` 现在会在 Grok 旁列出第三方与开放模型，切换后对话保留；文档还给出回退旧版的命令。

**保留理由**：说明统一 CLI 的合并背景、升级与回退命令以及 agent messaging、动态 workflow、cloud send 等新能力。

---

新版 Grok Build CLI

新版 Grok Build CLI 融合了两个 CLI（Grok CLI 与 `agent` CLI）的长处。它保留 Grok 终端界面，底层运行全新且改进的 Grok Build 智能体运行框架（agent harness），具备第三方模型、智能体消息（agent messaging）、动态工作流（dynamic workflows）、远程控制（Remote Control）和云端发送（cloud send）等功能。

## 如何更新

在 macOS 或 Linux 上安装新 CLI：

```bash
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

如果你已经在使用两个 CLI 中的一个，改为更新它：

| 你使用的是 | 运行 |
| --- | --- |
| 旧版 Grok CLI | `grok update --channel unified` |
| 旧版 `agent` CLI | `cursor-agent update --channel grok` |

注意：对于组织管理的团队，管理员需要先[统一你的套餐](https://docs.grok.com/x-subscription/unify-accounts#team-plans)。

## 智能体消息

同一会话中的 agent 现在可以在工作时[互相发送消息](https://docs.grok.com/build/features/agent-messaging)。主 agent 可以在不停止子 agent 的情况下纠正它，子 agent 也可以互相传递发现。每条消息在转录中显示为一行，你可以打开正在运行的子 agent，自己给它发消息。要关闭此功能，见[关闭智能体消息](https://docs.grok.com/build/features/agent-messaging#turn-off-agent-messaging)。

\[图：一个 Grok Build 转录，其中主 agent 向子 agent 发送消息、子 agent 回复，另外三条消息折叠为一行]

## 动态工作流

[工作流（workflow）](https://docs.grok.com/build/features/workflows)是一个 JavaScript 模块，在后台运行许多[子 agent](https://docs.grok.com/build/features/subagents)并返回一个结果。把它保存为 `.grok/workflows/<name>.js`，或放在 `~/.grok/workflows/` 下以对所有项目生效，并用 `/<name>` 启动。`/workflow runs` 显示每个阶段及其 agent。

当你按名称启动一个 Rhai workflow 时，Grok 会把它转换为旁边的 `.js` 文件并启动新文件。

\[图：一个调研 workflow 的 Workflow Runs 视图：在 Explore 阶段一个 agent 已完成、一个正在运行，Report 阶段正在等待]

## 远程控制

[远程控制（Remote Control）](https://docs.grok.com/build/features/remote-control)让你从另一台设备（例如 iOS 上的 Grok Build）跟随并操控本机上的会话。命令、文件编辑和测试仍在这台电脑上运行。运行 `/remote`，在 **Remote Control** 行按 `Enter` 将其打开，然后批准你配对的每台设备。

\[图：Remote Control 面板：Remote Control 在电脑 studio-mac 上处于 Connected，一台平板正在用代码请求配对，一部手机已配对]

## 云端发送

[云端发送（Cloud send）](https://docs.grok.com/build/features/cloud-send)把你所在的会话交给云端 agent，这样关闭终端后工作仍会继续。在空提示词上输入 `&`，如需附带消息则添加一条，然后按 `Enter`。在 shell 中，`grok cloud send -m "<task>"` 会用新提示词启动一个云端 agent。两者都需要一个带有 `origin` 远程仓库的 git 仓库。Grok 会把你的本地改动推到该远程仓库的新分支上，包括未推送的提交和未提交的文件，因此请检查其中没有任何密钥。

\[图：处于 cloud 模式的 Grok Build 提示词，已输入一条消息，边框上带有 Send to cloud agent 标签]

## 第三方模型

`/model` 现在会根据你的套餐，在 Grok 旁边列出第三方模型和开放模型。从列表中选一个，或直接指定名称：`/model example-large` 会把当前会话移到 Example Large，对话内容随之保留。Example Large 是占位名称。

\[图：执行 /model example-large 后的 Grok Build 会话，先前的回答保留，提示词现在位于 Example Large 上]

## 常见问题

### 如何知道我是否在使用统一 CLI？

```bash
grok --version
```

如果版本号以 `2.` 开头，你就在使用新 CLI。

### 如何回到更早的版本？

对于组织管理的团队，请改问你的管理员。

| 你获得新 CLI 的方式 | 运行 |
| --- | --- |
| 更新旧版 Grok CLI | `grok update --legacy-stable` |
| 在 macOS 或 Linux 上用安装脚本安装 | `curl -fsSL https://x.ai/cli/install.sh \| bash && grok update --legacy-stable` |
| 更新旧版 `agent` CLI | `cursor-agent update --channel cursor` |

如果 `grok update --legacy-stable` 因 `unexpected argument` 失败，请运行 `grok update --stable`。

无论哪种情况，你的设置、会话和登录状态都会保留在磁盘上。
