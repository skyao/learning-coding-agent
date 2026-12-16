---
title: "模式与命令"
linkTitle: "模式与命令"
date: 2026-12-15
originalTitle: "Modes and commands"
sourceUrl: "https://docs.grok.com/build/modes-and-commands"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：TUI 的 `Shift+Tab` 在会话模式间循环：Agent → Plan → Ask → Auto（可用时）→ Always-approve；Plan 只允许编辑 Markdown，Ask 禁止文件编辑、删除和 shell 命令但可读、搜索、调用 MCP 和启动子 agent，Auto 用分类器自动批准安全工具，Always-approve 跳过权限提示（deny 规则与 hook 仍生效）。页面列出会话、上下文、模型、工具等核心斜杠命令（如 `/new`、`/fork`、`/compact`、`/rewind`、`/model`、`/plan`、`/loop`、`/tasks`、`/dashboard`），以及 `xai-grok-shell` 提供的 `/goal`、`/flush`、`/memory`、`/dream`；用户可调用的 skill 也以斜杠命令出现，冲突时使用 `/local:commit` 这类限定名。`/goal` 让 agent 跨多轮向目标推进，每轮检查进度、完成后自审，连续多轮停滞会暂停；workflow 在后台编排有限数量的子 agent，以 JavaScript 模块保存于 `.grok/workflows/<name>.js` 或 `~/.grok/workflows/`，默认开启。

**保留理由**：梳理模式语义、完整斜杠命令清单以及 `/goal` 和 workflow 的编排、预算与恢复机制。

---

模式与命令

TUI 有分页器本地的斜杠命令，以及由 `xai-grok-shell` 提供的较少一组命令。用户可调用的技能（skills）也会以斜杠命令的形式出现。

在 TUI 中，`Shift+Tab` 在会话模式间循环：Agent → Plan → Ask → Auto（可用时）→ Always-approve。完整按键参考见[键盘快捷键](https://docs.grok.com/build/keyboard-shortcuts)。

## 模式

### Plan

Plan 模式是规划优先：在你批准之前，只能编辑 Markdown 文件。该文件编辑门禁独立于权限模式（ask、auto 或 always-approve）。用 `/plan [description]` 或 `Shift+Tab` 进入，用 `/view-plan` 重新打开计划。见 [Plan 模式](https://docs.grok.com/build/features/plan-mode)。

### Ask

Ask 模式回答关于代码的问题而不改动代码。Grok 可以读取和搜索项目、调用 MCP 工具，以及启动[子 agent（subagents）](https://docs.grok.com/build/features/subagents)。文件编辑、删除和 shell 命令会被拒绝，对子 agent 也是如此，auto 和 always-approve 都不能解除这一限制。MCP 工具不受限制，因此会写入外部服务的 MCP 工具仍可能在你的[权限](https://docs.grok.com/build/features/permissions)下运行。用 `Shift+Tab` 进入和离开；状态显示为 `ask`。Ask 模式不同于 Ask 权限模式，后者会在工具调用运行前提示确认。

### Auto

Auto 使用分类器自动批准安全的工具；危险的工具仍可能弹出提示。在功能启用时，用 `/auto-review` 或 `Shift+Tab` 切换。完整模式表见[权限](https://docs.grok.com/build/features/permissions)。

### Always-approve

Always-approve 跳过工具调用的权限提示（`deny` 规则和 hook 仍适用）。用 `/always-approve` 或 `Shift+Tab` 切换，或以 `grok --always-approve` 启动。模式、允许/拒绝规则以及它们与沙箱的关系见[权限](https://docs.grok.com/build/features/permissions)。

## TUI 核心命令

命令面板把会话、上下文、模型和工具操作分组。

使用 `/context` 检查当前上下文用量。

| 命令 | 作用 |
| ------- | ------------ |
| `/quit`（别名 `/exit`） | 退出应用 |
| `/help` | 浏览命令和键盘快捷键 |
| `/home` | 返回欢迎界面 |
| `/new`（别名 `/clear`） | 开始新会话 |
| `/resume` | 恢复之前的会话 |
| `/sessions` | 切换、重命名或关闭活动会话 |
| `/fork` | 把当前会话分支为一个对等 agent |
| `/rename <title>`（别名 `/title`） | 重命名当前会话 |
| `/share` | 通过 URL 分享当前会话 |
| `/session-info` | 显示会话信息 |
| `/context` | 查看上下文用量 |
| `/compact [context]` | 压缩对话历史 |
| `/rewind` | 回退到之前的轮次 |
| `/export` | 把对话导出到文件或剪贴板 |
| `/copy [N]` | 把最后一条（或倒数第 N 条）回复复制到剪贴板 |
| `/find` | 搜索对话回滚缓冲区 |
| `/transcript` | 在分页器（`$PAGER`）中查看完整转录 |
| `/model <name>`（别名 `/m`） | 切换活动模型 |
| `/effort` | 设置当前模型的推理强度 |
| `/always-approve` | 切换 always-approve 模式 |
| `/auto-review` | 切换 auto 模式（分类器；功能启用时可用） |
| `/plan [description]` | 进入 Plan 模式 |
| `/view-plan` | 查看当前计划 |
| `/btw <question>` | 在不打断当前工作的情况下提一个旁支问题 |
| `/loop [interval] <prompt>` | 按固定间隔重复运行提示词——见[后台任务](https://docs.grok.com/build/features/background-tasks) |
| `/imagine <prompt>` | 根据文本描述生成图像 |
| `/imagine-video <prompt>` | 根据文本描述生成视频 |
| `/tasks` | 列出后台任务、子 agent 和定时任务 |
| `/create-workflow [description]` | 编写并保存新的 workflow |
| `/workflow <name> [args]` | 启动 workflow；用 `runs` 列出本会话的运行，或用 `stop`、`resume` 停止或恢复一次运行 |
| `/workflows` | 浏览 Grok 找到的 workflow |
| `/deep-research <query>` | 运行后台研究工作流 |
| `/queue` | 列出排在当前运行轮次之后的提示词 |
| `/dashboard` | 打开 [Agent 仪表盘](https://docs.grok.com/build/features/dashboard) |
| `/settings`（别名 `/config`） | 打开设置弹窗 |
| `/theme [name]`（别名 `/t`） | 切换配色主题 |
| `/compact-mode` | 切换更紧凑的 UI 布局 |
| `/multiline`（别名 `/ml`） | 切换多行输入 |
| `/vim-mode` | 切换 vim 风格的回滚区按键绑定 |
| `/timestamps <mode>` | 设置哪些消息显示时钟时间：`off`、`minimal` 或 `on` |
| `/density <level>` | 设置转录中每次工具调用显示多少内容：`Detailed`、`Diff focus`、`Balanced`、`Grouped` 或 `Compact` |
| `/terminal-setup` | 检查终端和剪贴板设置 |
| `/config-agents`（别名 `/agents`） | 管理 agent 定义 |
| `/personas` | 管理 persona |
| `/remember <note>` | 保存一条记忆笔记 |
| `/import-claude` | 打开 Claude 设置导入弹窗 |
| `/resume-claude [session]` | 从某个 Claude Code 会话继续：此文件夹最新的那个，或按描述或 ID 指定的那个 |
| `/resume-codex [session]` | 以同样方式从最近的 Codex 会话继续 |
| `/feedback [text]` | 发送关于当前会话的反馈 |
| `/release-notes`（别名 `/changelog`） | 查看当前版本的发布说明 |
| `/usage` | 查看额度用量或管理计费 |
| `/privacy` | 显示或切换隐私与数据保留状态 |
| `/login`、`/logout` | 登录或退出当前账号 |
| `/hooks` | 在 Hooks 标签页打开统一扩展面板 |
| `/plugins` | 在 Plugins 标签页打开统一扩展面板 |
| `/marketplace` | 在 Marketplace 标签页打开统一扩展面板 |
| `/skills` | 在 Skills 标签页打开统一扩展面板 |
| `/mcps`（别名 `/connectors`） | 在 MCP 标签页打开统一扩展面板 |

`/hooks`、`/plugins`、`/marketplace`、`/skills` 和 `/mcps` 都打开同一个扩展面板——它们只是预先选中不同的标签页。少数命令仅在其功能可用时出现（例如 `/imagine` 和 `/loop`）。

## 由 shell 提供的命令

| 命令 | 作用 |
| ------- | ------------ |
| `/goal <objective>` | 朝一个目标工作直到验证完成——见[目标（Goals）](#goals) |
| `/flush` | 立即把对话记忆刷写到磁盘 |
| `/memory`（别名 `/mem`） | 浏览、查看和管理你的记忆 |
| `/dream` | 运行记忆整合 |

## 作为命令的技能

任何用户可调用的技能也可以作为斜杠命令出现，例如 `/<skill-name>`。

如果名称冲突，请使用限定形式，例如 `/local:commit`。

## 目标

`/goal` 给 Grok 一个目标，让它跨多轮朝目标工作，无需你逐步提示。对于有可度量成功标准的长期困难任务，目标效果最好。

### 工作方式

* **每一轮之后**，Grok 检查自己的进度，并决定继续工作、因需要你提供某些东西而停下，还是把目标视为已完成。
* **当目标看起来完成时**，Grok 会在把目标标记为完成之前，对照目标审计自己的工作。
* **如果目标连续多轮停滞**，它会暂停。`/goal resume` 可继续它。

### 写好一个目标

说明「完成」是什么样子，这样就有具体标准来检查工作。

```text
/goal [objective]. Keep going until [verifiable end state].
```

**差：**无法判断何时完成。

```text
/goal Migrate the auth module to the new API
```

**好：**明确的终点和限制条件。

```text
/goal Migrate auth to the new API until tests pass; keep public endpoints.
```

### 命令

| 命令 | 作用 |
| ------- | ------------ |
| `/goal <objective>` | 启动一个目标。 |
| `/goal` 或 `/goal status` | 显示目标、其状态、已用 token 数和已用时间。 |
| `/goal pause` | 暂停目标。目标无法删除，因此这是停止目标的方式。 |
| `/goal resume` | 继续已暂停的目标。 |

## 工作流（Workflow）

Workflow 在后台编排一组有边界的[子 agent](https://docs.grok.com/build/features/subagents)：分发工作、验证，然后返回结果。它们默认开启。Workflow 是一个 JavaScript 模块。当你按名称启动一个 Rhai workflow（`.rhai`）时，Grok 会把它转换为旁边的 `.js` 文件并启动那个文件。如果启动时设置的 agent 预算低于 1,024，Grok 只做转换；再次运行命令才会启动。

用 `/create-workflow` 并描述它应该做什么来创建一个 workflow。Grok 会把文件保存为项目中的 `.grok/workflows/<name>.js`，或对所有项目生效的 `~/.grok/workflows/<name>.js`。

```text
/create-workflow Review the current branch for bugs, then verify each finding
```

用 `/<name>` 或 `/workflow <name>` 启动 workflow，后面跟纯文本或一个 JSON 对象。`/workflows` 列出 Grok 找到的 workflow，`/workflow runs` 显示本会话的运行（正在运行的和已结束的）。

```text
/workflow review-changes --agent-budget 32 {"target":"origin/main...HEAD"}
/workflow runs
/workflow resume review-changes --agent-budget 64
/workflow stop review-changes
```

`/workflow stop <run>` 永久结束一次运行，运行无法暂停。`/workflow resume` 只继续因 agent 预算（启动 workflow 时用 `--agent-budget N` 设置）而暂停的运行，并且要传入更高的预算。

`/deep-research <query>` 启动内置的研究 workflow。可在 `~/.grok/config.toml` 中用 `[workflows] enabled = false`，或用 `GROK_WORKFLOWS=0` 禁用该功能。
