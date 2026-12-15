---
title: "opencode-native 0.1.0-preview.1：Rust 终端客户端预览"
linkTitle: "Rust 客户端预览"
date: 2026-12-08
originalTitle: "opencode-native 0.1.0-preview.1"
sourceUrl: "https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1"
altUrls: []
author: "OpenCode 团队"
publisher: "OpenCode（Anomaly）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 运行环境, 产品形态]
products: [opencode]
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release `cli-rs-v0.1.0-preview.1` 的说明正文，原文存为 `original.md`。

**内容摘要**：opencode-native 是用 Rust 写的 OpenCode 终端客户端，外观和行为与 opencode TUI 相同，使用同一个 server，且 server 包含在下载包内；该版本被明确标注为 preview。提供 Linux（x86_64、aarch64）、macOS（Apple silicon、Intel）、Windows（x86_64-msvc）的 0.1.0-preview.1 压缩包，没有 Alpine 等 musl 系统的构建。需与同目录的 opencode（2.4.6）放在一起，不要复制进已有 OpenCode 的目录以免覆盖；两者共享会话、设置和后台 server，可随时切换。已有 opencode 若不是 2.4.6 或更新，启动时各自会用自身版本重启 server，会话可自行继续但模型可能重做上一步，导致命令执行两次；opencode-native 不自动更新，`opencode upgrade` 只更新它自带的 opencode。

**保留理由**：记录 Rust 客户端预览的发布形态、与 2.4.6 server 的版本耦合及回退限制，可用来说明多客户端共用一个后台 server 带来的架构代价。

---

`opencode-native` 是 OpenCode 的新终端客户端，用 Rust 编写。它的外观和工作方式与 `opencode` TUI 相同，并使用同一个 server，该 server 已包含在下载包中。

**这是一个预览版。** 请在 https://github.com/anomalyco/opencode/issues 报告问题，并说明你在使用 `opencode-native`。

## 安装

下载适合你电脑的文件：

| 电脑 | 文件 |
| --- | --- |
| Linux，Intel 或 AMD | `opencode-native-0.1.0-preview.1-x86_64-unknown-linux-gnu.tar.gz` |
| Linux，ARM | `opencode-native-0.1.0-preview.1-aarch64-unknown-linux-gnu.tar.gz` |
| Mac，Apple silicon | `opencode-native-0.1.0-preview.1-aarch64-apple-darwin.tar.gz` |
| Mac，Intel | `opencode-native-0.1.0-preview.1-x86_64-apple-darwin.tar.gz` |
| Windows，Intel 或 AMD | `opencode-native-0.1.0-preview.1-x86_64-pc-windows-msvc.tar.gz` |

没有为 Alpine 或其他基于 musl 的 Linux 系统提供的构建。

解压到你希望保留它的位置，然后从你的项目文件夹启动 `opencode-native`。

**Linux 和 macOS**

```sh
mkdir -p ~/opencode-native
tar -xzf opencode-native-0.1.0-preview.1-*.tar.gz -C ~/opencode-native --strip-components=1
cd your-project
~/opencode-native/opencode-native
```

要按名称启动它，请将其链接到 `PATH` 上的某个文件夹：

```sh
ln -s ~/opencode-native/opencode-native ~/.local/bin/opencode-native
```

**Windows**，在 PowerShell 中：

```powershell
mkdir ~\opencode-native
tar -xzf opencode-native-0.1.0-preview.1-x86_64-pc-windows-msvc.tar.gz -C $HOME\opencode-native --strip-components=1
cd your-project
~\opencode-native\opencode-native.exe
```

**将两个程序放在一起。** 该文件夹中还包含一个名为 `opencode` 的程序，即此客户端所需的 server。请将它留在那里，并且只为 `opencode-native` 创建链接。不要把这些文件复制进你已有 OpenCode 的文件夹：那会替换掉你的 `opencode`。

### 在 macOS 和 Windows 上首次启动

Mac 和 Windows 程序由 Anomaly Innovations（OpenCode 背后的公司）签名。Apple 也检查了 Mac 版程序。

- **macOS：** 首次启动时需要联网。你的 Mac 可能会向 Apple 询问这些程序是否安全，若得不到答复则可能拒绝打开它们。
- **Windows：** SmartScreen 仍可能警告某个尚少有人使用的程序。选择**更多信息**，检查发布者是否为 Anomaly Innovations，然后选择**仍要运行**。

## 如果你已经在使用 OpenCode

你可以同时使用两者。它们共享你的会话、设置和后台 server，因此你可以随时在两者之间切换。

**请先将你的 `opencode` 更新到 v2.4.6 或更高版本，并关闭在此之后打开的所有 OpenCode 窗口。** 本次下载包含 opencode 2.4.6：

- **如果你的版本相同或更新，** `opencode-native` 会使用已在运行的 server。
- **如果你的版本较旧，** 启动时两者都会用各自的版本重启 server。终端和后台命令会继续运行。正在工作的会话会自行继续，但模型可能重做它上一步正在做的步骤，因此某条命令可能运行两次。

使用 2.4.6 后，你可以回到 opencode 2.4.5，会话会保持不变。只有**产物（artifacts）**——一项默认关闭的实验性功能——无法回退：2.4.5 不会显示任何产物，而在其中创建的产物也不会在 2.4.6 中出现。当你再次使用 2.4.6 时，其他内容都会回来。

## 更新

`opencode-native` 不会自动更新，`opencode upgrade` 只会更新你自己的 `opencode`，而不会更新此文件夹中的那个。退出 `opencode-native`，下载标签以 `cli-rs-v` 开头的最新版本，并替换整个文件夹。

## 移除

退出 `opencode-native`，运行 `~/opencode-native/opencode service stop`，然后删除该文件夹和链接。你的会话和设置会保留。

包含 [opencode 2.4.6](https://github.com/anomalyco/opencode/releases/tag/v2.4.6)。
