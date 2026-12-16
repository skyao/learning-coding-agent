---
title: "安装 Origin CLI"
linkTitle: "安装 Origin CLI"
date: 2026-12-16
originalTitle: "Install the CLI"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/cli"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin CLI 的命令是 `origin`，与 Grok Build TUI 的 `grok` 分开；macOS、Linux 和 Windows WSL 可用 `curl -fsSL https://downloads.cursor.com/origin/install.sh | sh` 安装，二进制位于 `~/.local/bin/origin`，原生 Windows 在 PowerShell 用 `irm https://downloads.cursor.com/origin/install.ps1 | iex` 安装到 `%LOCALAPPDATA%\cursor\bin` 并加入用户 PATH。执行 `origin auth login` 登录后还会设置 git credential helper，使对 Origin 远程的 `git push` 和 `git pull` 无需额外配置。CLI 可创建和删除仓库：`origin repo create` 不带斜杠时创建在账户命名空间下，`origin repo delete` 总是接受 `org/name`。`origin agent setup` 会安装 skill，让其他编码智能体读取为其已安装版本编写的 `origin agent prompt` 使用指南；`origin update` 用于升级到当前版本。

**保留理由**：记录 Origin CLI 在各平台的安装路径、登录与 git 凭据配置、仓库管理命令和面向编码智能体的 skill 安装方式。

---

安装 CLI

> [!NOTE]
>
> Origin 目前处于早期 beta 阶段。你可以创建仓库、用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并拉取请求，并与你的 Grok Build 团队共享。

> [!NOTE]
>
> Origin CLI（`origin`）与 [Grok Build TUI](https://docs.grok.com/build/overview) 的 `grok` 相互独立。

## macOS、Linux 和 Windows（WSL）

用一条命令安装 Origin CLI：

```bash
curl -fsSL https://downloads.cursor.com/origin/install.sh | sh
```

安装脚本会把二进制文件放到 `~/.local/bin/origin`。如果你的 shell 提示 `command not found: origin`（例如 `zsh: command not found: origin`），请把该目录加入你的 `PATH`。

对于 zsh：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

对于 bash：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Windows

在 PowerShell 中（原生 Windows，不是 WSL）：

```powershell
irm https://downloads.cursor.com/origin/install.ps1 | iex
```

安装脚本会把 `origin.exe` 放到 `%LOCALAPPDATA%\cursor\bin`，并将该目录加入用户 `PATH`。打开一个新终端使其生效。

## 验证

安装后，验证 Origin CLI 是否正常工作：

```bash
origin --version
```

## 登录

登录你的 Grok Build 账号：

```bash
origin auth login
```

使用拥有 Origin 访问权限的 Grok Build 账号完成浏览器流程。

登录还会设置 git 凭据助手（credential helper），因此对 Origin 远程仓库的 `git push` 和 `git pull` 无需额外配置即可使用。

## 管理仓库

CLI 可以创建和删除 Origin 仓库，因此你不必打开 Web UI：

```bash
origin repo create my-project
origin repo delete acme/my-project
```

不带斜杠的 `origin repo create` 会在你账号的命名空间中创建仓库。`origin repo delete` 始终接受完整的 `org/name`。

Grok Build 智能体可以执行同样的命令。让智能体把项目存到 Origin，它就能安装 CLI、登录、创建仓库、设置远程仓库并推送。要让另一个编码智能体了解这个 CLI，请运行 `origin agent setup`。它会安装一个技能（skill），告诉智能体读取 `origin agent prompt`——一份为你的已安装版本编写的使用指南。

所有命令和选项见[命令参考](https://docs.grok.com/build/agents-window/origin/cli/reference/commands)、[拉取请求命令](https://docs.grok.com/build/agents-window/origin/cli/reference/pull-requests)和 [stack 命令](https://docs.grok.com/build/agents-window/origin/cli/reference/stacks)。

## 更新

要将 Origin CLI 更新到当前发布版本：

```bash
origin update
```

## 后续步骤

* [命令](https://docs.grok.com/build/agents-window/origin/cli/reference/commands)
* [拉取请求命令](https://docs.grok.com/build/agents-window/origin/cli/reference/pull-requests)
* [堆栈命令](https://docs.grok.com/build/agents-window/origin/cli/reference/stacks)
* [创建仓库](https://docs.grok.com/build/agents-window/origin/create-repository)
* [克隆、推送与拉取](https://docs.grok.com/build/agents-window/origin/git)
* [镜像 GitHub 仓库](https://docs.grok.com/build/agents-window/origin/mirror-github)
* [浏览与搜索](https://docs.grok.com/build/agents-window/origin/browse)
* [智能体与自动化](https://docs.grok.com/build/agents-window/origin/agents)
