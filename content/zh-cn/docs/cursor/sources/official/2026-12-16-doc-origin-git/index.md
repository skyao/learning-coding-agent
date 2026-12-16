---
title: "Origin 的克隆、推送与拉取"
linkTitle: "Origin Git 操作"
date: 2026-12-16
originalTitle: "Clone, push & pull"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/git"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin 支持标准 git，HTTPS 克隆地址为 `https://origin.cursor.com/{owner}/{repo}.git`，SSH 地址为 `git@origin.cursor.com:{owner}/{repo}.git`，SSH 公钥通过 `origin ssh-key add` 注册到 Origin 账户。首次连接需核对唯一的 ED25519 主机密钥指纹，OpenSSH 默认显示 SHA256 形式，旧客户端或 `ssh -o FingerprintHash=md5` 显示 MD5 形式，也可从 `https://origin.cursor.com/.well-known/ssh-known-hosts` 获取或配置 KnownHostsCommand。镜像自 GitHub 的仓库仍以 GitHub 为事实来源，`git push` 实际发往 GitHub；GitHub 不可用时可用 `origin push local` 将 `origin/*` 分支推送到 `/local`，该端点按仓库启用且只接受 `origin/<name>` 形式的 ref，GitHub 上名为 `origin` 或 `origin/...` 的分支不会被同步导入。HTTPS 首次操作前需执行 `origin auth login`，SSH 使用账户中注册的密钥认证；安装后若提示找不到 `origin`，需将 `~/.local/bin` 加入 PATH。

**保留理由**：记录 Origin 的 git 接入方式、SSH 主机密钥指纹、镜像仓库的推送行为以及 `origin push local` 的命名空间与启用限制。

---

克隆、推送与拉取

> [!NOTE]
>
> Origin 目前处于 early beta（早期测试）发布阶段。你可以创建仓库、用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并 pull request，并与你的 Grok Build 团队共享。

Origin 支持标准 git。在 [Origin on the web](https://cursor.com/codebase) 中打开仓库，选择绿色的 **Code** 下拉菜单，复制克隆 URL。

## 使用 HTTPS 克隆

**Code** 菜单包含一个 **HTTPS** 标签页：

```text
https://origin.cursor.com/{owner}/{repo}.git
```

示例：

```bash
git clone https://origin.cursor.com/acme/checkout.git
```

## 使用 SSH 克隆

**SSH** 标签页显示 SSH 克隆 URL：

```text
git@origin.cursor.com:{owner}/{repo}.git
```

示例：

```bash
git clone git@origin.cursor.com:acme/checkout.git
```

SSH 使用注册在你 Origin 账户上的公钥进行认证。用 [Origin CLI](https://docs.grok.com/build/agents-window/origin/cli/reference/commands#ssh-keys) 添加一个：

```bash
origin ssh-key add ~/.ssh/id_ed25519.pub -t work-laptop
```

首次连接 `origin.cursor.com` 时会打印服务器的主机密钥指纹并询问是否继续。在输入 `yes` 之前，将其与 [Origin 的 SSH 主机密钥指纹](#ssh-host-key-fingerprints) 比对。

## SSH 主机密钥指纹

你的 SSH 客户端首次连接 Origin 时会显示类似如下的提示：

```text
The authenticity of host 'origin.cursor.com (...)' can't be established.
ED25519 key fingerprint is SHA256:EgIVKsf8fXGd7oj12nE0juHrGGPU8QLVfpGM3ymunGM.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Origin 只提供一把主机密钥：ED25519。在回答 `yes` 之前，先核对提示中的指纹是否属于以下这些：

* `SHA256:EgIVKsf8fXGd7oj12nE0juHrGGPU8QLVfpGM3ymunGM` (ED25519)
* `MD5:15:84:8d:05:5f:4f:cd:3b:37:19:3b:19:c5:02:30:6f` (ED25519)

OpenSSH 默认打印 SHA256 形式。较旧的客户端以及 `ssh -o FingerprintHash=md5` 打印 MD5 形式。如果提示显示的指纹不在上述列表中，回答 `no`。此时连接并没有到达 Origin。

要跳过提示，可将 Origin 的公共主机密钥添加到 `~/.ssh/known_hosts`。同一行也适用于 CI runner 的 `known_hosts` 文件：

```text
origin.cursor.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFaMKo6HCtmngBwlSH2ATs8+A6eTr+cCON5RKZX/3/MO
```

Origin 还会在 `https://origin.cursor.com/.well-known/ssh-known-hosts` 以 `known_hosts` 格式发布其主机密钥。要让 OpenSSH 在每次连接时获取它，可将以下内容添加到 `~/.ssh/config`：

```text
Host origin.cursor.com
    CheckHostIP no
    KnownHostsCommand /usr/bin/curl -fsS https://origin.cursor.com/.well-known/ssh-known-hosts
```

Grok Build 会在[变更日志](https://cursor.com/changelog)中提前宣布主机密钥轮换，并在密钥变更时更新本页。如果 SSH 客户端发出 `REMOTE HOST IDENTIFICATION HAS CHANGED` 警告且没有宣布轮换，说明连接没有到达 Origin；请停止操作，不要更新 `known_hosts`。

## 使用 Origin CLI 克隆

同一菜单中有一个 **Origin CLI** 标签页，提供面向 CLI 的设置。先安装并登录：

```bash
curl -fsSL https://downloads.cursor.com/origin/install.sh | sh
origin auth login
```

见[安装 Origin CLI](https://docs.grok.com/build/agents-window/origin/cli)。

## 认证

如果尚未登录，请在首次通过 HTTPS 执行 git 操作前用 Origin CLI 登录：

```bash
origin auth login
```

然后使用 git 克隆、获取、拉取或推送。通过 SSH 时，则使用注册在账户上的密钥进行认证。

## 为已有仓库添加远程

```bash
git remote add origin https://origin.cursor.com/{owner}/{repo}.git
git push -u origin main
```

若要在评估期间并行保留 GitHub 和 Origin：

```bash
git remote set-url --add --push origin https://github.com/acme/checkout.git
git remote set-url --add --push origin https://origin.cursor.com/acme/checkout.git
```

若要把 GitHub 的完整历史复制到 Origin，优先使用[镜像](https://docs.grok.com/build/agents-window/origin/mirror-github)。

## 镜像的 GitHub 仓库

从 GitHub 镜像的仓库使用相同的 HTTPS 克隆 URL：

```text
https://origin.cursor.com/{owner}/{repo}.git
```

GitHub 仍是事实来源。推送到该远程的 `git push` 会发往 GitHub。GitHub 接受推送后，Origin 才会更新。

当 GitHub 不可用时，可在 Origin 副本上继续使用 `origin/*` 分支和 `origin push local` 工作。已同步仓库的读取仍可通过同一 HTTPS 克隆 URL 进行。Git LFS 批处理不会故障转移。在 GitHub 宕机期间，`/local` 是受支持的写入路径。

## 镜像仓库上的 Forge 本地分支

在镜像仓库上，`origin/*` 分支是你在 Origin 副本上的工作区。当 GitHub 不可用，或你有任何只想留在 Origin 上的 git 状态时，可用它们继续工作。这些 ref 停留在 Origin 上。它们从不同步自 GitHub，也从不向 GitHub 同步。

Origin 不会同步名为 `origin` 或 `origin/...` 的 GitHub 分支。这是有意为之，这样 GitHub 上该名称的分支就无法覆盖你用 `origin push local` 推送的内容。应该成为 GitHub pull request 的功能分支仍使用普通的 `git push origin`。

### `origin push local`

`origin push local` 写入这些仅存在于 Origin 的分支。它不能替代 `git push origin`。

`git push origin <branch>` 使用克隆 URL，在入站镜像上会落到 GitHub。`origin push local` 则改为执行以下操作：

1. 确认检出的 `origin` 远程是入站镜像的 Origin 仓库
2. 在 `https://origin.cursor.com/{owner}/{repo}.git/local` 创建或更新名为 `origin-local` 的 git 远程
3. 将该远程的 fetch 和 push refspec 限定为 `refs/heads/origin/*`
4. 将每个本地 `origin/*` 分支推送到 `/local`

Origin 不会改写名称。`origin/my-state` 存储为 `refs/heads/origin/my-state`。

```bash
git branch origin/my-state HEAD
origin push local
```

首次运行后，`git remote -v` 会包含：

```text
origin-local    https://origin.cursor.com/{owner}/{repo}.git/local (fetch)
origin-local    https://origin.cursor.com/{owner}/{repo}.git/local (push)
```

`git push origin-local` 和 `git fetch origin-local` 使用同一限定的 refspec。`origin push local --dry-run` 打印推送内容但不实际发送。`--remote <name>` 选择其他远程名称。不要传入 `--remote origin` 或 `--remote github`；这些远程仍是 GitHub 支撑的上游。

`origin` 远程必须已经指向 Origin：

```text
https://origin.cursor.com/{owner}/{repo}.git
```

`/local` 仅存在于入站镜像上。对于直接在 Origin 上创建的仓库，可将任意分支推送到 `origin`。

> [!NOTE]
>
> `/local` 按仓库启用。如果 git 报告找不到仓库，说明该仓库尚未启用此端点。按 ref 返回的 `remote rejected` 消息表示服务器拒绝了 `origin/` 之外的 ref。

### 以 `origin/` 开头的分支名

匹配的是 `origin/` 之后的路径段。名称恰好为 `origin` 的分支是保留的，不能推送到 `/local`。像 `original/backup` 这样的名称也在命名空间之外。

在入站镜像上：

* **推送到 `/local`。** 只接受 `origin/<name>` ref。其余都会被拒绝，并提示将该 ref 推送到上游远程。
* **从 GitHub 获取。** 入站同步会跳过 `origin` 和 `origin/*`。这是有意为之：GitHub 上该名称的分支无法覆盖你用 `origin push local` 推送的内容。
* **推送到克隆 URL。** `git push origin origin/my-state` 仍会将 `origin/my-state` 发送到 GitHub。Origin 不会在下次同步时导入该 GitHub 分支。
* **Pull request。** 镜像仓库上的云智能体（Cloud Agents）会从你推送到 GitHub 的普通分支打开 [GitHub pull request](https://docs.grok.com/build/agents-window/origin/pull-requests#mirrored-github-repositories)。`origin/*` 分支不在 GitHub 上，因此不能作为 GitHub pull request 的 head。

Git 还会用 `origin/` 表示远程跟踪 ref：`origin/main` 表示 `origin` 远程上的 `main` 分支。请用明确的名称创建本地分支（`git branch origin/my-state HEAD` 或 `git switch -c origin/my-state`），以免误检出远程跟踪分支。

**什么时候应该使用 origin push local？**

当 GitHub 不可用，或你任何时候只想让 git 状态留在 Origin 副本上时。创建一个 `origin/...` 分支并运行 `origin push local`。对于你想放到 GitHub 上的工作（包括 pull request），运行 `git push origin`。

**Origin 会重命名 origin/ 分支吗？**

不会。Origin 上的分支名与本地名称相同。`git fetch origin-local` 会将它们跟踪为 `origin-local/origin/<name>`，这是因为 git 对远程跟踪 ref 的命名方式，而不是因为 Origin 剥离或改写了前缀。

**如果 GitHub 上已经有名为 origin/something 的分支怎么办？**

Origin 不会导入它。同步会跳过名为 `origin` 或 `origin/...` 的 GitHub 分支，这样它们就无法覆盖你用 `origin push local` 推送的内容。

## 拉取最新内容

```bash
git pull origin main
```

## 故障排除

如果通过 HTTPS 克隆或推送失败，确认你已用 `origin auth login` 登录。见[安装 Origin CLI](https://docs.grok.com/build/agents-window/origin/cli)。

如果通过 SSH 克隆或推送失败，用 `origin ssh-key list` 确认你使用的密钥已在你账户上；如果连接在主机密钥提示处被拒绝，检查[主机密钥指纹](#ssh-host-key-fingerprints)。

如果安装后 shell 提示 `command not found: origin`，请将 `~/.local/bin` 加入 `PATH`（对于 zsh：将 `export PATH="$HOME/.local/bin:$PATH"` 追加到 `~/.zshrc`，然后执行 `source ~/.zshrc`）。详情见 CLI 页面。
