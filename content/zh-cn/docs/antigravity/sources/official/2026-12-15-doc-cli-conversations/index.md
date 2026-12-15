---
title: "管理对话"
linkTitle: "管理对话"
date: 2026-12-15
originalTitle: "Managing conversations"
sourceUrl: "https://antigravity.google/docs/cli/conversations/"
altUrls: ["https://antigravity.google/docs/cli/conversations.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：介绍 Antigravity CLI 的对话管理。对话历史按当前工作目录隔离；/resume（别名 /switch、/conversation）打开 Session Picker，也支持按 ID 或前缀恢复及 agy -c / --continue。 /fork 克隆对话到新独立会话（可指定 project_id），只复制对话线程不改工作区文件；/rewind 回退对话并撤销之后文件改动（App 可通过 Revert file changes 只回退对话）；v1.5.19 起 Esc 两次打开 transcript 模式可只回退对话，/compact 把对话压缩为 checkpoint。agy conversations list/clean/compact 可在 TUI 外管理磁盘会话：list 默认显示 20 条最大会话，clean 支持按年龄、大小或 ID 删除；compact 默认处理至少 10 MB、最近 10 分钟未修改且无备份的空闲 SQLite 会话，原库保留在 conversations_precompact/ 可 --undo 恢复，恢复会丢弃压缩后新增轮次。

**保留理由**：详述 /fork 只克隆对话不克隆文件、/rewind 与仅回退对话的区别，以及 agy conversations 的磁盘清理与离线压缩阈值、备份和 --undo 恢复规则，是 CLI 会话管理的机制说明。

---

管理对话

适用于：Antigravity CLI

恢复之前的开发线程，把活跃历史限定在本地工作区范围内，对会话进行分叉（fork）或压缩，并从命令行列出、清理或压缩已保存的对话。

## 工作区范围限定

为保持上下文卫生，Antigravity CLI 将对话历史直接限定在你的当前工作目录内。当你在某个特定目录中启动 `agy` 时，智能体只显示并恢复与该特定本地仓库或子目录关联的会话。

这可以防止上下文污染，确保智能体的语义记忆和 token 上限始终只聚焦于相关的代码库。

## 恢复会话

你可以随时回到之前的对话，继续实现、改进方案或从被中断的会话中恢复。

Antigravity CLI 支持交互式 **会话选择器（Session Picker）** TUI 浮层（`/resume`，或别名 `/switch` 与 `/conversation`）、按 ID 直接恢复（`/resume <conversation-id>`，可使用完整 ID 或唯一前缀），以及命令行参数（`agy -c`／`agy --continue`），根据你的活跃工作区恢复线程。在选择器中，按 Ctrl + F 可在平铺列表与按工作区分组的视图之间切换（或在 `/config` 中设置 `pickerGrouping`）。

关于交互式选择器、工作区分组、键盘快捷键以及按目录限定的会话缓存如何工作的完整说明，请参阅专门的 **[恢复命令指南](https://antigravity.google/docs/cli/commands/resume)**。

## 用 `/fork` 分叉

在开发复杂功能时，你可能希望探索多种设计方案而不丢失当前进度。`/fork` 命令支持在当前工作区内或跨项目进行安全、并行的实验。

运行不带参数的 `/fork` 可在当前项目中分叉，或传入已配置的 `project_id` 分叉到另一个项目：

```text
/fork
/fork <project_id>
```

_（别名：`/branch`）_

`/fork` 命令会将截至当前轮次的整个对话历史克隆到一个新的独立会话，并打印一条 `/resume <conversation-id>` 命令，让你随时可以跳回原始线程。覆盖 Antigravity App 和 Antigravity CLI 的完整说明，见[分叉对话](https://antigravity.google/docs/fork?tab=cli)。

### 分叉工作流程

要将一个活跃对话分叉到新分支，请按以下步骤操作：

1.  在提示词面板中输入 `/fork`（或 `/fork <project_id>` 以指定另一个已配置的项目），然后按 Enter。
2.  CLI 会分配一个新的唯一会话 ID，并复制到该时间点为止的对话历史与上下文，同时保留现有工作区。当你指定 `<project_id>` 时，CLI 会加载 `~/.gemini/config/projects/<project_id>.json`，将分叉出的对话关联到该项目，并将其本地资源目录同步到你的活跃会话中（项目配置详情见[项目](https://antigravity.google/docs/projects?tab=cli)）。
3.  你的活跃终端会立即切换到新分支，并打印用于原始线程的 `/resume <conversation-id>` 命令。
4.  如果实验失败，运行打印出的 `/resume <conversation-id>` 命令或打开 `/resume`，恢复你原先稳定的对话分支。

注意

**分叉文件系统**：分叉克隆的是*对话线程*，而不是你本地的 Git 检出。要在并行分叉时完全隔离文件，请使用 Git 分支，或在测试不同方案前先暂存本地改动。

## 用 `/rewind` 回退对话

要在原地撤销错误的一步，而不是分支到第二个对话，请运行 `/rewind`（别名 `/undo`），将对话历史回退到更早的一条消息：

```text
/rewind
```

使用 ↑/↓ 在回退面板中选择一条消息，然后按 Enter。CLI 会将对话回退到该消息之前的位置，移除这条消息及其之后的所有内容，并把消息文本放回提示词框中，以便你编辑后重新发送。

警告

**回退也会还原文件**：在 CLI 中，`/rewind` 会随对话历史一起撤销回退点之后所做的文件改动。要保留这些编辑，请在回退前提交或复制它们。

注意

**Antigravity App 中仅回退对话**：在 Antigravity App 中，点击较早轮次上的 **撤销（Undo）** 会打开 **确认撤销（Confirm Undo）** 对话框，其中有一个 **还原文件更改（Revert file changes）** 复选框。取消勾选 **还原文件更改**，即可只回退对话历史，同时保持工作区文件编辑不变。在 CLI 中，请使用 [transcript 模式](#browsing-and-rewinding-with-transcript-mode)只回退对话。

## 使用 transcript 模式浏览和回退

在 Antigravity CLI `v1.5.19` 及更高版本中，当智能体空闲时，在空提示词框中按两次 Esc，即可回看对话，或在不触碰文件的情况下回退对话。第一次按 Esc 会在提示词下方显示提示，第二次按下会打开视图：

*   **全屏（备用屏幕）模式**：打开 transcript 模式，你可以滚动、搜索和回退对话。
*   **内联模式**：打开仅含聊天的回退选择器。它的工作方式与 `/rewind` 类似，但会保持你的文件原样，且仅在对话中存在可回退的提示词时才会打开。

在 transcript 模式中，使用以下按键：

| 按键 | 操作 |
| --- | --- |
| / | 搜索对话。按 n 或 Shift + N 跳到下一个或上一个匹配项。 |
| \[ / \] | 跳到你已经发送的上一条或下一条提示词。 |
| r | 将对话回退到某个提示词。 |
| j / k | 向下或向上滚动。 |
| g / Shift + G | 跳到对话顶部或底部。 |
| Esc | 清除搜索。如果没有搜索，则关闭 transcript 模式。 |
| q | 关闭 transcript 模式。 |

要回退，先按一次 r 高亮要回退到的提示词（最新的一条提示词，或者如果你向上滚动过，则位于视图顶部或上方最近的一条），然后再按一次 r。如果你已经用 \[ 或 \] 选中了一条提示词，按一次 r 就会立即回退。CLI 会把该提示词放回输入框，以便你编辑并重新发送，同时你的工作区文件保持不变。

## 用 `/compact` 压缩长会话

当长会话积累了大量的搜索结果输出或已完成的里程碑时，运行 [`/compact`](https://antigravity.google/docs/commands/compact) 可将到目前为止的对话总结成一个检查点（checkpoint），而无需重新开始：

```text
/compact
```

你也可以在 `/compact` 之后传入指令（例如 `/compact Now add unit tests for the new handler`），先压缩，然后立即基于压缩后的上下文继续工作。之后运行 [`/context`](https://antigravity.google/docs/cli/commands/context) 查看更新后的 token 明细。

## 列出、清理和压缩已保存的对话

在 shell 中使用 `agy conversations` 子命令，可以在不启动交互式 TUI 的情况下，检查已保存对话占用了多少磁盘空间、安全地删除过旧或过大的会话，或收缩大型空闲对话数据库。

```bash
agy conversations <subcommand> [flags] [args]
```

运行 `agy conversations --help`（或 `agy conversations <subcommand> --help`）打印可用的子命令（`list`、`clean`、`compact`）和参数。

### 列出已保存的对话

运行 `agy conversations list` 检查你已保存的对话、它们占用的磁盘空间，以及其中是否有任何对话当前正在另一个会话中打开：

```bash
# List the 20 largest saved conversations (default)
agy conversations list

# Sort by oldest first and show up to 50 rows
agy conversations list --sort age --limit 50

# Show all saved conversations without truncation
agy conversations list --limit 0
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| **`--sort`** | `size` | 排序顺序：`size`（从大到小，并列时按最近修改时间排序）或 `age`（从旧到新）。 |
| **`--limit`** | `20` | 最多显示的对话数。传 `0` 显示所有已保存的对话。 |

示例输出：

```text
Saved conversations: 3 (total 117.1 MB)

ID                                    SIZE     MODIFIED          STATUS  TITLE
3c587aa5-f234-4b1e-9d04-3a1f8c2b9e41  81.3 MB  2026-11-20 14:30  idle    (untitled)
0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08  21.6 MB  2026-11-20 14:32  idle    API cleanup
9b2a4c11-e081-4f3d-a516-2e8c4b7d1a93  14.2 MB  2026-11-27 09:15  active  Fix cache miss
```

每一行都会报告完整的对话 `ID`（可直接传给 `agy -r <id>` 或 `agy --conversation <id>`）、磁盘上的总 `SIZE`（包括数据库预写日志文件）、最后 `MODIFIED` 的时间戳、`STATUS`（如果正在另一个 Antigravity CLI 或 Antigravity App 进程中打开则为 `active`，否则为 `idle`）以及 `TITLE`（对话标题、第一条提示词预览或 `(untitled)`）。如果存在来自 `agy conversations compact` 的压缩前备份，`list` 还会打印备份总数、大小、目录以及撤销／删除命令。`agy conversations list` 严格只读，不会修改对话文件或时间戳。

### 清理已保存的对话

运行 `agy conversations clean` 可按存在时长、最近程度、磁盘大小或明确的对话 ID 删除已保存的对话：

```bash
# Preview conversations older than 30 days without modifying disk
agy conversations clean --older-than 30d --dry-run

# Delete conversations older than 30 days while keeping the 10 most recent
agy conversations clean --older-than 30d --keep-recent 10

# Preview conversation trees using at least 100MB on disk
agy conversations clean --min-size 100MB --dry-run

# Delete specific conversations by full ID or unambiguous prefix
agy conversations clean 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Delete non-interactively in a script
agy conversations clean --older-than 30d --yes
```

至少传入一个规则过滤器（`--older-than`、`--keep-recent`、`--min-size`）或一个或多个对话 ID。同一条命令中不能将明确的对话 ID 与规则过滤器组合使用。

| 参数／实参 | 默认值 | 说明 |
| --- | --- | --- |
| **`--older-than`** `<duration>` | — | 匹配早于指定时长的对话（例如 `30d`、`2w`、`24h`）。支持 `d`（天）、`w`（周）以及标准时长单位（`h`、`m`、`s`）。以主对话及其子代理中最新的修改时间为准进行评估。 |
| **`--keep-recent`** `<N>` | `0` | 始终保留最近修改的 `<N>` 个主对话（及其子代理），即使它们符合其他过滤条件。 |
| **`--min-size`** `<size>` | — | 匹配磁盘总占用至少达到该大小的对话（例如 `50MB`、`500KB`、`1GB`、`1.5GB`；以 1024 为进位支持 `B`、`KB`/`KiB`、`MB`/`MiB`、`GB`/`GiB`）。以主对话及其所有后代子代理的总大小进行评估。 |
| **`[id...]`** | — | 一个或多个完整对话 ID（来自 `agy conversations list`）或无歧义 ID 前缀。如果某个前缀匹配多个对话，请传入更长的前缀。不能与规则过滤器组合使用。 |
| **`--dry-run`** | `false` | 预览匹配的对话和因活跃而被跳过的项，不删除或修改磁盘上的任何文件。 |
| **`--yes`**、**`-y`** | `false` | 跳过交互式 `[y/N]` 确认提示。在非交互式命令中必须传入，除非设置了 `--dry-run`。 |

#### 子代理树预览

规则过滤器（`--older-than`、`--keep-recent` 和 `--min-size`）会将每个主对话及其所有后代子代理作为一个单一子树一起评估。在删除之前——或当你传入 `--dry-run` 时——CLI 会打印一棵树，显示每个匹配的主对话及其嵌套的子代理：

```text
Matched 1 main conversation(s) and 2 subagent(s) to delete (178.8 MB on disk):
  ID                                       SIZE     MODIFIED    ROLE      TITLE
  0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08     21.6 MB  2026-11-08  main      API cleanup (178.8 MB with subagents)
  ├─ 3c587aa5-f234-4b1e-9d04-3a1f8c2b9e41  81.3 MB  2026-11-08  subagent  (untitled)
  └─ 0cdbb2e3-0341-4a7b-9c21-6f5e8d1a4b29  75.9 MB  2026-11-08  subagent  (untitled)

Dry run only; no changes made.
```

每一行显示自身的磁盘大小，而当存在子代理时，`main` 行还会显示整个子树的总计。子树自底向上删除（子代理先于其父对话），这样即使删除被中断，也不会留下孤立的子代理会话。

### 压缩已保存的对话

运行 `agy conversations compact` 可收缩磁盘上大型空闲对话数据库，而不删除你的对话历史。与 `/compact`（在实时会话中总结你的提示词上下文）不同，`agy conversations compact` 离线地对重复元数据进行去重并回收数据库空闲页，同时将原始文件保留为可恢复的备份。

```bash
# Preview idle conversations >= 10 MB eligible for compaction
agy conversations compact --dry-run

# Compact eligible idle conversations (keeps originals as backups)
agy conversations compact

# Compact specific conversations by full ID or unambiguous prefix
agy conversations compact 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Restore a conversation from its pre-compact backup
agy conversations compact --undo 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Delete all pre-compact backups to permanently free disk space
agy conversations compact --delete-backups

# Delete a specific backup non-interactively
agy conversations compact --delete-backups 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08 --yes
```

当运行不带对话 ID 的 `agy conversations compact` 时，它会选中所有满足以下条件的空闲 SQLite 对话：磁盘上至少 **10 MB**、最近 **10 分钟**内未被修改、未在另一个进程中打开，并且尚无压缩前备份。当你传入明确的 `[id...]` 参数时，会忽略 10 MB 的大小阈值，但空闲、活跃会话和已有备份检查仍然适用。

| 参数／实参 | 默认值 | 说明 |
| --- | --- | --- |
| **`[id...]`** | — | 可选的完整对话 ID 或无歧义前缀。对于压缩，仅针对这些对话（忽略 10 MB 阈值）。与 `--undo` 一起使用时为必需；与 `--delete-backups` 一起使用时为可选（省略则删除所有备份）。 |
| **`--dry-run`** | `false` | 预览匹配的对话或备份，不修改磁盘。 |
| **`--undo`** | `false` | 使用压缩前备份恢复指定的对话 ID。与 `--delete-backups` 互斥。 |
| **`--delete-backups`** | `false` | 永久删除压缩前备份（所有备份，或仅指定的 ID），以释放磁盘空间。一旦删除，压缩将无法撤销。与 `--undo` 互斥。 |
| **`--yes`**、**`-y`** | `false` | 跳过交互式 `[y/N]` 确认提示。在非交互式命令中必须传入，除非设置了 `--dry-run`。 |

压缩从不原地编辑原始数据库。它会先写入一个有去重并执行过 vacuum 的副本，跳过压缩后副本未变小或源文件在运行中途发生变化的对话，保留原始修改时间戳，换入压缩后的文件，并把原始文件移到应用数据目录内的 `conversations_precompact/` 中。压缩完成后，CLI 会打印压缩前后的大小，以及撤销或删除备份的命令。

警告

**用 `--undo` 恢复**：从压缩前备份恢复某个对话，会用原始快照替换压缩后的数据库。压缩之后添加到该对话的任何轮次都会被丢弃。

### 安全保障

*   **保护活跃和近期会话**：`clean` 和 `compact` 都会跳过当前正在另一个 Antigravity CLI 或 Antigravity App 进程中打开的对话（对于 `clean`，主对话／子代理树中任意位置的活跃成员都会导致整个子树被跳过）。`compact` 还会跳过最近 10 分钟内修改过的对话，并跳过任何已有压缩前备份的对话，以确保真正的原始文件永远不会被覆盖。
*   **可逆压缩**：`compact` 会将每个原始数据库保留在 `conversations_precompact/` 中，直到你验证好对话并运行 `agy conversations compact --delete-backups`。用 `clean` 删除对话时也会删除其压缩前备份。
*   **保留产物（artifact）**：清理或压缩对话会完整保留面向用户的产物文件（例如实现计划和演练导览）。
*   **明确确认**：交互式终端在删除、压缩、恢复或移除备份之前会提示 `[y/N]`。非交互式 shell（如管道命令或 CI 作业）除非传入 `--yes`（`-y`）或 `--dry-run`，否则拒绝修改文件。

提示

先运行 `agy conversations clean ... --dry-run` 或 `agy conversations compact --dry-run`，在确认之前查看匹配的对话、子代理以及磁盘总占用。

## 后续步骤

探索智能体如何处理复杂的异步操作和并行任务：

*   **[后台任务与子代理](https://antigravity.google/docs/subagents?tab=cli)**：监控子代理并处理快路径批准。
*   **[设置、渲染与按键绑定](https://antigravity.google/docs/settings?tab=cli)**：配置渲染缓冲区并覆盖 JSON 偏好设置。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：管理安全配置档和系统命令列表。
*   **[构建 3D 弹出式海报工作室](https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio)**：在动手构建指南中端到端练习 `/rewind`、`/btw` 和 `/copy btw`。
