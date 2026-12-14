---
title: "仓库 README：安装方式与内置 agent（简体中文）"
linkTitle: "仓库 README"
date: 2026-11-23
originalTitle: "仓库 README：安装方式与内置 agent（简体中文）"
sourceUrl: "https://github.com/anomalyco/opencode/blob/dev/README.zh.md"
altUrls: ["https://github.com/anomalyco/opencode/blob/dev/README.md"]
author: "OpenCode 团队"
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-14
tags: [产品形态, 运行环境, 多智能体]
products: [opencode]
updatedAt: "70c7f452a5"
dateNote: "README 不标发布日期，date 取仓库中该文件最后一次提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自仓库 `dev` 分支的 `README.zh.md`（官方简体中文版），删去页首 Logo、徽章与多语言链接列表，其余照录。页首的终端界面截图下载到 `images/`，徽章与 Logo 是装饰，未保留。官方英文版是 `README.md`，内容相近；两版在社区入口上不同（英文版写 Discord，中文版写飞书）。

**内容摘要**：官方简体中文 README 称 OpenCode 是开源的 AI Coding Agent，列出多种安装方式：curl 安装脚本、npm 的 `@opencode/cli`、brew 的 `anomalyco/tap/opencode-v2` 与官方 `opencode` formula、Arch 的 pacman 与 paru、mise、nix；脚本默认装到 `$HOME/.opencode/bin`，并提示先移除 0.1.x 之前的旧版本。桌面应用为 BETA，提供 macOS（Apple Silicon、Intel）、Windows 安装包和 Linux 的 `.deb`、`.rpm`、AppImage，macOS 也可用 brew cask 安装。内置 build（默认、完整权限）和 plan（只读、默认拒绝修改文件、运行 bash 前询问）两种 Agent，用 `Tab` 切换；另有内部 general 子 Agent，用于复杂搜索和多步任务，也可用 `@general` 调用。

**保留理由**：给出官方支持的安装渠道、桌面端形态，以及 build 与 plan 两种 Agent 的权限划分和 general 子 Agent 的定位，可作为判断产品形态与默认权限边界的基线。

---

[![OpenCode Terminal UI](images/img-01-7edcc8.png)](https://opencode.ai)

---

### 安装

```bash
# 直接安装 (YOLO)
curl -fsSL https://opencode.ai/v2/install | bash

# 软件包管理器
npm i -g @opencode/cli@latest      # 也可使用 bun/pnpm/yarn
brew install anomalyco/tap/opencode-v2 # macOS 和 Linux（推荐，始终保持最新）
brew install opencode              # macOS 和 Linux（官方 brew formula，更新频率较低）
sudo pacman -S opencode            # Arch Linux (Stable)
paru -S opencode-beta              # Arch Linux (Latest from AUR)
mise use -g opencode               # 任意系统
nix run github:anomalyco/opencode  # Nix
```

> [!TIP]
> 安装前请先移除 0.1.x 之前的旧版本。

### 桌面应用程序 (BETA)

OpenCode 也提供桌面版应用。可从 [opencode.ai/download](https://opencode.ai/download) 下载。

| 平台                  | 下载文件                           |
| --------------------- | ---------------------------------- |
| macOS (Apple Silicon) | `opencode-desktop-mac-arm64.dmg`   |
| macOS (Intel)         | `opencode-desktop-mac-x64.dmg`     |
| Windows               | `opencode-desktop-win-x64.exe`     |
| Linux                 | `.deb`、`.rpm` 或 AppImage         |

```bash
# macOS (Homebrew Cask)
brew install --cask opencode-desktop
```

#### 安装目录

安装脚本将 OpenCode 安装到 `$HOME/.opencode/bin`。

### Agents

OpenCode 内置两种 Agent，可用 `Tab` 键快速切换：

- **build** - 默认模式，具备完整权限，适合开发工作
- **plan** - 只读模式，适合代码分析与探索
  - 默认拒绝修改文件
  - 运行 bash 命令前会询问
  - 便于探索未知代码库或规划改动

另外还包含一个 **general** 子 Agent，用于复杂搜索和多步任务，内部使用，也可在消息中输入 `@general` 调用。

了解更多 [Agents](https://opencode.ai/docs/agents) 相关信息。

### 文档

更多配置说明请查看我们的 [**官方文档**](https://opencode.ai/docs)。

### 参与贡献

如有兴趣贡献代码，请在提交 PR 前阅读 [贡献指南 (Contributing Docs)](./CONTRIBUTING.md)。

### 基于 OpenCode 进行开发

如果你在项目名中使用了 “opencode”（如 “opencode-dashboard” 或 “opencode-mobile”），请在 README 里注明该项目不是 OpenCode 团队官方开发，且不存在隶属关系。

---

**加入我们的社区** [飞书](https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=a53kb082-3aff-41fb-b412-b3e669334f16&qr_code=true) | [X.com](https://x.com/opencode)
