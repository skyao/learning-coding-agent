---
title: "Agents Window Worktrees（Git 工作树）"
linkTitle: "Agents Window 工作树"
date: 2026-12-15
originalTitle: "Agents Window worktrees"
sourceUrl: "https://docs.grok.com/build/agents-window/configuration/worktrees"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 多智能体, 协作流程, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Worktrees 让智能体在独立的 Git 检出中工作，每个任务拥有自己的文件、依赖和改动，主检出保持不变，适合在同一仓库并行启动多个智能体。Agents Window 会在智能体启动或移入工作树时创建独立检出，完成后可在 Agents Window 查看结果、提交或发 PR，或把结果带回主工作区；IDE 中则使用 `/worktree` 与 `/best-of-n` 命令，后者比较多个模型在独立工作树的结果但不会自动合并。工作树初始化通过 `.cursor/worktrees.json` 配置，支持 `setup-worktree-unix`、`setup-worktree-windows`、`setup-worktree` 三个键，可接受顺序执行的 shell 命令数组或脚本路径。Grok Build 3.5 通过修改时间检查点发现已有工作树，并默认按 `cursor.worktreeCleanupIntervalHours` 和 `cursor.worktreeMaxCount`（默认每台机器 25 个，全设备共享上限）自动清理，仅跳过最近 10 分钟内创建、被其他窗口占用或仍有运行智能体附着的工作树。

**保留理由**：完整说明 Agents Window 工作树的创建、.cursor/worktrees.json 配置格式、Grok Build 3.5 的发现与清理机制及默认上限和保护条件，并给出 IDE 中 /worktree 与 /best-of-n 的用法。

---

Agents Window 工作树（worktrees）

> [!NOTE]
> 在另一个界面中
>
> 本页介绍 Agents Window。关于终端界面（Terminal UI），见[终端界面中的工作树（Worktrees in the Terminal UI）](/build/features/worktrees)。

> [!NOTE]
>
> 本页描述的 UI 原生工作树（worktrees）功能仅在 Agents Window 中可用。在 IDE 中，请使用下方的 Worktree Skills 命令。

\[图：从 Agents Window 在工作树中启动智能体：输入提示词，输入框的 Run in 菜单提供 This Mac、New worktree 和 Cloud，选择 New worktree，智能体在自己的分支上创建工作树并在那里工作，而 main 保持不变。\]

工作树让智能体（Agent）在隔离的 Git 检出（checkout）中工作。每个任务都有自己的文件、依赖和改动，而你的主检出保持不变。

当你想在同一个仓库上启动多个智能体而不产生冲突时，请使用工作树。

## 在 Agents Window 中创建工作树

当你从 Agents Window 启动智能体或把智能体移入工作树时，Grok Build 会为该智能体创建一个单独的检出。智能体在工作树内继续任务，因此改动与你的主检出保持隔离。

智能体完成后，在 Agents Window 中查看结果。你可以继续在工作树中工作、从该检出创建提交或 PR，或者把结果带回你的主工作区。

## 工作树设置如何工作？

你可以用 `.cursor/worktrees.json` 自定义工作树设置。Grok Build 在 Agents Window、IDE 或 [Grok Build TUI](/build/modes-and-commands) 中创建工作树时会检查这个文件。

Grok Build 按以下顺序查找 `.cursor/worktrees.json`：

1. 在工作树路径中
2. 在你项目的根路径中

### 配置选项

`worktrees.json` 文件支持三个设置键：

* **`setup-worktree-unix`**：用于 macOS 和 Linux 的命令或脚本路径。在 Unix 系统上，它的优先级高于 `setup-worktree`。
* **`setup-worktree-windows`**：用于 Windows 的命令或脚本路径。在 Windows 上，它的优先级高于 `setup-worktree`。
* **`setup-worktree`**：适用于所有操作系统的通用后备配置。

每个键接受以下两种形式之一：

* **一组 shell 命令数组**：在工作树中依次执行
* **字符串文件路径**：相对于 `.cursor/worktrees.json` 的脚本文件路径

## 设置配置示例

### 使用命令数组

#### Node.js 项目

```json
{
  "setup-worktree": [
    "npm ci",
    "cp $ROOT_WORKTREE_PATH/.env .env"
  ]
}
```

> [!NOTE]
>
> Grok Build 不建议把依赖以符号链接方式链接到工作树中。这可能会在主工作树中引发问题。请改用 `bun`、`pnpm` 或 `uv` 等快速的包管理器。

#### 带虚拟环境的 Python 项目

```json
{
  "setup-worktree": [
    "python -m venv venv",
    "source venv/bin/activate && pip install -r requirements.txt",
    "cp $ROOT_WORKTREE_PATH/.env .env"
  ]
}
```

#### 带数据库迁移的项目

```json
{
  "setup-worktree": [
    "npm ci",
    "cp $ROOT_WORKTREE_PATH/.env .env",
    "npm run db:migrate"
  ]
}
```

#### 构建并链接依赖

```json
{
  "setup-worktree": [
    "pnpm install",
    "pnpm run build",
    "cp $ROOT_WORKTREE_PATH/.env.local .env.local"
  ]
}
```

### 使用脚本文件

对于更复杂的设置，请引用脚本文件而不是内联命令：

```json
{
  "setup-worktree-unix": "setup-worktree-unix.sh",
  "setup-worktree-windows": "setup-worktree-windows.ps1",
  "setup-worktree": [
    "echo 'Using generic fallback. For better support, define OS-specific scripts.'"
  ]
}
```

把脚本放在与 `worktrees.json` 相邻的 `.cursor/` 目录中。

**setup-worktree-unix.sh**（Unix 和 macOS）：

```bash
#!/bin/bash
set -e

# Install dependencies
npm ci

# Copy environment file
cp "$ROOT_WORKTREE_PATH/.env" .env

# Run database migrations
npm run db:migrate

echo "Worktree setup complete!"
```

**setup-worktree-windows.ps1**（Windows）：

```powershell
$ErrorActionPreference = 'Stop'

# Install dependencies
npm ci

# Copy environment file
Copy-Item "$env:ROOT_WORKTREE_PATH\.env" .env

# Run database migrations
npm run db:migrate

Write-Host "Worktree setup complete!"
```

### 按操作系统区分的配置

你可以为不同的操作系统提供不同的设置命令：

```json
{
  "setup-worktree-unix": [
    "npm ci",
    "cp $ROOT_WORKTREE_PATH/.env .env",
    "chmod +x scripts/*.sh"
  ],
  "setup-worktree-windows": [
    "npm ci",
    "copy %ROOT_WORKTREE_PATH%\\.env .env"
  ]
}
```

### 调试

如果你想调试工作树设置，打开编辑器中的输出（Output）面板并选择 `Worktrees Setup`。

## Grok Build 如何发现现有工作树？

Grok Build 3.5 为机器级工作树根目录和每个工作区子目录保留一个修改时间检查点。启动时，除非这些时间戳能证明自上次发现以来没有任何变化，否则 Grok Build 会重新扫描文件系统。这避免了漏掉在 Grok Build 关闭期间创建的新工作树，并移除了较早的 `worktree.discoveryComplete` 标志。

## 工作树清理

这里描述的清理覆盖 Agents Window 的工作树根目录。终端界面（Terminal UI）的工作树位于 `~/.grok/worktrees/<repo>/<name>` 下，由终端界面自己的清理机制回收，详见[终端界面中的工作树](/build/features/worktrees)；本页的任何内容都不会回收你用 `grok -w` 创建的工作树。

> [!NOTE]
>
> 本节的清理行为反映 Grok Build 3.5 及更高版本。

Grok Build 可以自动清理较旧的工作树以限制磁盘使用量。清理按固定间隔运行，并保留最新的工作树，直到达到配置的全机器上限数量，该上限适用于设备上的每个工作区。

```json
{
  "cursor.worktreeCleanupIntervalHours": 6,
  "cursor.worktreeMaxCount": 25
}
```

使用以下机器级设置来控制清理：

* **`cursor.worktreeCleanupIntervalHours`**：Grok Build 检查旧工作树的频率。如果上次成功运行的时间早于该间隔，Grok Build 3.5 会在重启后安排一次延迟清理来补上。
* **`cursor.worktreeMaxCount`**：Grok Build 在清理较旧工作树之前保留的工作树最大数量。默认上限为每台机器 25 个工作树，所有工作区共同计入同一上限。

Grok Build 在每次清理过程中都会重新发现工作树根目录，因此在管理器之外创建的工作树（例如由 `/worktree` 技能（skills）或 `git worktree add` 创建的工作树）也会被纳入删除范围。当创建工作树会超出上限时，Grok Build 会对突发事件进行防抖（debounce），并立即启动清理，而不是等待下一个间隔。

只要以下三种情况之一成立，一次清理过程就会跳过该工作树：它是在最近 10 分钟内创建的、另一个 Grok Build 窗口正占用它，或者仍有正在运行的智能体附着在它上面。这是仅有的保护条件。清理不会读取 git status，因此一旦超出上限，包含未提交改动、未跟踪文件或未推送提交的工作树也会像其他工作树一样被删除。提交或推送你想保留的工作，在仍使用某个工作树时保持拥有它的聊天窗口打开，或者如果你经常保留的检出数量超过上限允许的范围，就调高 `cursor.worktreeMaxCount`。

## IDE 中的工作树技能（Worktree skills）

在 IDE 中，你可以使用 `/worktree` 和 `/best-of-n` 命令在隔离的工作树中运行任务。

### 用 `/worktree` 进行单次隔离运行

当你希望 Grok Build 在该聊天的剩余部分于一个单独的检出中执行时，用 `/worktree` 开始任务。

* 让实验性修改远离你的主检出
* 运行安装、构建和测试，而不打扰你的当前分支
* 处理高风险重构，并拥有简单的清理路径

```text
/worktree fix the failing auth tests and update the login copy
```

在很多情况下，你可以直接从工作树提交并推送。请智能体执行：

```text
Commit and push these changes, then open a PR
```

如果你想把这些改动带回主检出进行测试，请使用 `/apply-worktree`。当你用完该隔离检出时，请使用 `/delete-worktree`。

如果你想查看仓库中的所有工作树，运行：

```bash
git worktree list
```

### 用 `/best-of-n` 比较多个模型

`/best-of-n` 同时在多个模型上运行同一个任务。每次运行都会得到自己的工作树，因此候选结果彼此隔离，也与你的主检出隔离。

```text
/best-of-n sonnet,opus,composer fix the flaky logout test
```

当你想要以下目的时使用它：

* 在同一个提示词上比较不同模型
* 为困难的改动尝试多种方法
* 在应用任何东西之前挑选最强的结果

`/best-of-n` 只比较运行结果。它不会为你把改动合并回主检出。选定胜出者后，你可以直接从工作树提交并推送，或使用 `/apply-worktree` 把改动带回主检出。
