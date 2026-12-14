---
title: "openai/codex 仓库 README"
linkTitle: "仓库 README"
date: 2026-07-23
originalTitle: "Codex CLI README"
sourceUrl: "https://github.com/openai/codex/blob/main/README.md"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 开放与价格, 运行环境]
products: [codex]
updatedAt: "提交 39a2438（2026-07-23）"
dateNote: "README 不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub 下载仓库根目录 README.md 的原始文件，原文存为 original.md。README 开头的 HTML 片段照原样保留，头图下载到 images/，相对链接改为 GitHub 绝对地址。仓库 `docs/` 目录下的文档已只剩指向文档站的跳转说明，不另收。已翻译。

**内容摘要**：README 开头说明 Codex CLI 是 OpenAI 的编码 agent，在本机运行，并指向三种入口：IDE 扩展（VS Code、Cursor、Windsurf）、运行 codex app 的桌面体验、以及云端 agent Codex Web。快速开始给出 Mac/Linux 的 curl 安装脚本、Windows 的 PowerShell 安装脚本，也可用 npm 或 Homebrew 安装，安装器默认从 releases.openai.com 下载并在失败时回退到 GitHub Releases，并列出各平台的二进制文件名。登录建议选择 Sign in with ChatGPT，以 Plus、Pro、Business、Edu 或 Enterprise 套餐使用，也可用 API key，但需要额外设置。仓库采用 Apache-2.0 许可证。

**保留理由**：官方开源仓库对 CLI、IDE、桌面和云端几种形态的入口说明，以及安装、登录和许可证的权威来源。

---

<p align="center"><strong>Codex CLI</strong> 是 OpenAI 推出的编码 agent，在你的计算机上本地运行。
<p align="center">
  <img src="images/codex-cli-splash.png" alt="Codex CLI 启动画面" width="80%" />
</p>
</br>
如果你想在代码编辑器（VS Code、Cursor、Windsurf）中使用 Codex，<a href="https://developers.openai.com/codex/ide">请在 IDE 中安装。</a>
</br>如果你想要桌面应用体验，运行 <code>codex app</code> 或访问 <a href="https://chatgpt.com/codex?app-landing-page=true">Codex App 页面</a>。
</br>如果你在找 OpenAI 的<em>基于云的 agent</em> <strong>Codex Web</strong>，请前往 <a href="https://chatgpt.com/codex">chatgpt.com/codex</a>。</p>

---

## 快速开始

### 安装并运行 Codex CLI

在 Mac 或 Linux 上运行以下命令安装 Codex CLI：

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

在 Windows 上运行以下命令安装 Codex CLI：

```shell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

独立安装器默认从 `https://releases.openai.com/codex` 下载，如果元数据或文件下载不可用，则回退到 GitHub Releases。要强制使用 GitHub Releases，请把 `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM` 设为 `false`（也接受 `0` 和 `no`）：

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

```powershell
$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex
```

Codex CLI 也可以通过以下包管理器安装：

```shell
# Install using npm
npm install -g @openai/codex
```

```shell
# Install using Homebrew
brew install --cask codex
```

然后直接运行 `codex` 即可开始使用。

<details>
<summary>你也可以前往<a href="https://github.com/openai/codex/releases/latest">最新的 GitHub Release</a>，下载适合你平台的二进制文件。</summary>

每个 GitHub Release 都包含许多可执行文件，但实际上你很可能需要以下之一：

- macOS
  - Apple Silicon/arm64：`codex-aarch64-apple-darwin.tar.gz`
  - x86_64（较旧的 Mac 硬件）：`codex-x86_64-apple-darwin.tar.gz`
- Linux
  - x86_64：`codex-x86_64-unknown-linux-musl.tar.gz`
  - arm64：`codex-aarch64-unknown-linux-musl.tar.gz`

每个压缩包中只有一个条目，平台信息已写在名称里（例如 `codex-x86_64-unknown-linux-musl`），所以解压后你可能需要把它重命名为 `codex`。

</details>

### 配合你的 ChatGPT 计划使用 Codex

运行 `codex` 并选择 **Sign in with ChatGPT**。我们建议登录你的 ChatGPT 账号，以便在你的 Plus、Pro、Business、Edu 或 Enterprise 计划中使用 Codex。[进一步了解你的 ChatGPT 计划包含哪些内容](https://help.openai.com/en/articles/11369540-codex-in-chatgpt)。

你也可以用 API key 使用 Codex，但这需要[额外设置](https://developers.openai.com/codex/auth#sign-in-with-an-api-key)。

## 文档

- [**Codex 文档**](https://developers.openai.com/codex)
- [**贡献指南**](https://github.com/openai/codex/blob/main/docs/contributing.md)
- [**安装与构建**](https://github.com/openai/codex/blob/main/docs/install.md)
- [**开源基金**](https://github.com/openai/codex/blob/main/docs/open-source-fund.md)

本仓库采用 [Apache-2.0 许可证](LICENSE)。
