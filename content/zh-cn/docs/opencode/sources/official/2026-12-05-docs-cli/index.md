---
title: "CLI 简介"
linkTitle: "CLI"
date: 2026-12-05
sourceUrl: "https://opencode.ai/zh/docs/cli/"
altUrls: ["https://opencode.ai/zh/docs/cli.md", "https://opencode.ai/docs/cli/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-14
tags: [产品形态, 运行环境]
products: [opencode]
updatedAt: "8fbc3def19"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/cli.md`，与站内渲染同源），正文为官方中文原文，未翻译；标题取自页面原标题，个别英文标题加了中文括注。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），除此之外未改动正文。

**内容摘要**：在项目目录运行 `opencode` 打开全屏终端界面，也可传入目录在其他项目中工作；支持真彩色的终端才能准确呈现主题色彩。`opencode run` 直接提交提示词、不打开交互界面，面向脚本与 CI；`opencode mini` 提供精简交互界面替代全屏 TUI。默认情况下 OpenCode 会为当前用户发现或启动一个共享后台服务器，由它负责会话、配置、集成、权限和工具执行，各本地客户端都连到它；`--standalone` 改用私有服务器，`--server` 连接指定 URL，`opencode service set disabled true` 可停用共享服务（停用期间配对不可用）。`opencode debug paths` 接受 `db`、`home`、`data`、`config`、`cache`、`state`、`tmp`、`bin`、`log`、`repos` 选择器，只打印路径，不启动服务器也不打开数据库；`opencode uninstall` 会先停止后台服务和持久终端再移除共享缓存目录，但会话数据、配置和状态不会被移除。

**保留理由**：说明 OpenCode 的进程结构：多个客户端共享一个后台服务器，由服务器统一承担会话、权限和工具执行，这直接决定权限判定和工具调用发生在哪一层；`debug paths` 与卸载行为给出数据、配置、状态的落盘位置与保留边界。

---

在项目中运行 CLI，即可打开全屏终端界面：

```bash
opencode
```

传入一个目录，可以在其他项目中工作：

```bash
opencode ~/code/my-project
```

推荐使用以下终端：

- [Ghostty](https://ghostty.org)
- [WezTerm](https://wezterm.org)
- [Alacritty](https://alacritty.org)
- [Kitty](https://sw.kovidgoyal.net/kitty/)

支持真彩色的终端能最准确地呈现主题色彩；不支持真彩色的终端则使用可用调色板中的近似颜色。

## 自动化

使用 `opencode run` 可以直接提交提示词，而不打开交互界面。它专为脚本、CI 任务以及其他需要在终端中直接获取模型输出的工作流设计。

```bash
opencode run "Explain this repository"
```

## Mini

使用 `opencode mini` 启动 OpenCode 的精简交互界面，代替全屏 TUI。

```bash
opencode mini
```

运行 `opencode mini --help` 可以查看其会话、模型、agent、提示词和重放选项。

## 后台服务

默认情况下，OpenCode 会为你的用户账号发现或启动一个共享的后台服务器。每个本地 OpenCode 客户端都会连接到该服务器，由它负责会话、配置、集成、权限和工具执行。

用 `--standalone` 改用私有服务器运行，或用 `--server` 连接指定的服务器 URL：

```bash
opencode --standalone
opencode --server http://localhost:4096
```

要让 CLI 命令默认使用私有服务器而不是启动共享服务，请禁用共享服务：

```bash
opencode service set disabled true
opencode
```

这会停止正在运行的后台服务。`--server` 仍可连接到显式选择的服务器；`opencode service start` 仍可显式启动共享服务。要恢复自动使用服务，请运行 `opencode service unset disabled`。配对需要共享服务，在禁用期间不可用。

共享服务的诊断请参阅[故障排查](https://opencode.ai/zh/docs/troubleshooting)，服务器端点请参阅 [API 参考](https://opencode.ai/zh/docs/build/api)。

## 路径

输出指定的本地路径，供其他工具使用：

```bash
opencode debug paths db
sqlite3 "$(opencode debug paths db)"
```

可选的选择器接受 `db`、`home`、`data`、`config`、`cache`、`state`、`tmp`、`bin`、`log` 或 `repos`，只打印路径和一个换行符。数据库路径取决于发布通道和 `OPENCODE_DB`；以相对路径覆盖数据库时，路径会在数据目录下解析，`:memory:` 则按原样输出。该命令不会启动服务器或打开数据库。

省略选择器会显示带标签的所有路径：

```bash
opencode debug paths
```

## 卸载

预览将被移除的文件和安装内容：

```bash
opencode uninstall --dry-run
```

运行 `opencode uninstall` 确认移除。OpenCode 会先停止已注册的后台服务和持久终端，然后移除由各 OpenCode 版本和发布通道共享的全局缓存目录。会话数据、配置和状态永远不会被移除。

- `--force`（`-f`）会跳过确认；用于非交互式移除。
- 包管理器安装会使用检测到的包管理器。Curl 安装会输出最终命令，供你手动移除可执行文件。
