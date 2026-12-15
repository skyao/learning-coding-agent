---
title: "文档：配置权限（Agent SDK）"
linkTitle: "配置权限"
date: 2026-12-15
originalTitle: "Configure permissions"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/permissions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Agent SDK 用权限模式和规则控制 Claude 如何使用工具：工具请求依次经过钩子、拒绝规则、询问规则、权限模式、允许规则和 `canUseTool` 回调六个步骤。文档列出六种权限模式：`default`、`dontAsk`、`acceptEdits`、`bypassPermissions`、`plan`、`auto`；v2.1.302 及以后，除非显式设置或由 `permissions.defaultMode` 指定，应用从 `default` 模式开始。`allowed_tools` 和 `disallowed_tools`（TypeScript 为 `allowedTools`、`disallowedTools`）分别加入允许和拒绝规则列表，自动批准的工具不会到达 `canUseTool` 回调，`allowed_tools` 也不约束 `bypassPermissions` 模式。`plan` 模式下子代理即使设置 `permissionMode: "acceptEdits"` 仍按 plan 模式运行；若会话在 `auto` 模式切换到不支持的模型，会变为 `default` 模式，该行为需要 Claude Code v2.1.299 或更高。

**保留理由**：给出权限评估六步流程、各权限模式的工具行为与适用场景，以及允许/拒绝规则、路径模式、子代理继承和运行中切换模式的细节。

---

配置权限

> 通过权限模式、钩子和声明式允许/拒绝规则，控制你的 agent 如何使用工具。

Claude Agent SDK 提供权限控制，用于管理 Claude 如何使用工具。使用权限模式（permission modes）和规则定义哪些操作会自动允许，并使用 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)处理仍需要批准的调用。

## 权限如何评估

> [!NOTE]
>
> 如果你加载了包含 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 的插件，请参阅 [mod 的决策在规则和钩子中的位置](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

当 Claude 请求使用工具时，Claude Code 按以下步骤检查该调用。每个步骤都可以决定该调用、将其发送到你的 `canUseTool` 回调，或将其传递下去：

**1. 钩子**

运行[钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)。钩子可以直接拒绝该调用，或将其传递下去。返回 `allow` 的钩子不会跳过拒绝规则和询问规则步骤，这两个步骤无论钩子结果如何都会评估。

返回 `allow` 的 `PreToolUse` 钩子也无法批准 Claude Code 识别出目标为[关键路径](https://code.claude.com/docs/en/permission-modes.md#critical-paths)的 `rm` 或 `rmdir` 命令，例如 `rm -rf ~`。关于该 `allow` 在 plan 模式下的作用，请参阅 [plan 模式下的钩子批准](https://code.claude.com/docs/en/permissions.md#hook-approvals-in-plan-mode)。

**2. 拒绝规则**

如果来自 `disallowed_tools` 或 [SDK 加载的设置文件](#rules-in-settings-files)的拒绝规则匹配，该调用会被拒绝，且不会调用 [`canUseTool`](https://code.claude.com/docs/en/agent-sdk/user-input)。即使处于 [`bypassPermissions`](#bypass-permissions-mode-bypasspermissions) 模式，或钩子返回了 `allow`，该调用也会以这种方式被拒绝。

**3. 询问规则**

检查来自 [settings.json](https://code.claude.com/docs/en/settings-reference.md#permission-settings) 的 `ask` 规则。如果询问规则匹配，该调用会交给你的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)进行确认，即使处于 `bypassPermissions` 模式也一样。

需要用户交互的工具行为相同。即使允许规则匹配，`AskUserQuestion` 以及服务器设置了 [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具也会交给回调。在 `dontAsk` 模式下，这两种情况反而会被拒绝，因为该模式会把每次提示变为拒绝。该 MCP 注解需要 Claude Code v2.1.199 或更高版本。

你的组织设为 `ask` 的 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#organization-controls-on-connector-tools)工具也在这一步离开该流程。即使处于 `bypassPermissions` 模式且允许规则匹配，每次调用也会交给回调。回调收到的原因文本为 `Your organization requires approval for this tool`。在 `dontAsk` 模式下该调用反而会被拒绝，因为该模式从不提示。

在 TypeScript SDK 中，如果你把自定义工具的 `permission_policy` 设为 [`always_ask`](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools)，没有任何允许规则会批准其调用，连 `allowedTools` 条目也不行。在 `dontAsk` 模式下 Claude Code 会拒绝这些调用，而在 `auto`、`plan` 或 `bypassPermissions` 模式下，它可以在你的回调运行前[批准它们](https://code.claude.com/docs/en/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)。

**4. 权限模式**

应用当前的[权限模式](#permission-modes)：

* 在 `bypassPermissions` 模式下，Claude Code 会批准到达此步骤的每个调用，除非它是[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)之一。关于其中哪些操作会交给你的 `canUseTool` 回调，请参阅[绕过权限模式](#bypass-permissions-mode-bypasspermissions)。
* 在 `acceptEdits` 模式下，Claude Code 会批准[接受编辑模式](#accept-edits-mode-acceptedits)下列出的文件操作。
* 在 `plan` 模式下，一些调用会到达你的回调，在自动模式可用时，另一些调用则会转而发送给其分类器。更多信息见 [Plan 模式](#plan-mode-plan)。
* 在 `default` 和 `dontAsk` 模式下，调用继续交由允许规则处理。
* 关于 `auto` 模式，见[自动模式](#auto-mode-auto)。

**5. 允许规则**

检查 `allow` 规则（来自 `allowed_tools` 和 settings.json）。如果规则匹配，该工具即被批准。工具自身批准的调用也会在这一步解决，无需规则：例如工作目录内的文件读取或[只读 Bash 命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)。

已识别的[关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-paths)不会被允许规则批准，被标记为 `Dangerous rm operation not ruled out` 的命令也不会被 `Bash` 或 `Bash(*)` 规则批准。它们随后是否会到达你的回调[取决于权限模式](https://code.claude.com/docs/en/permission-modes.md#critical-path-removals-in-each-permission-mode)。例如，在 `auto` 模式的 Agent SDK 会话中，Claude Code 默认会拒绝 `rm -rf ~` 而不调用回调。

允许规则不会批准从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取。

**6. canUseTool 回调**

如果之前的步骤都没有解决该请求，则调用你的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)作出决定。在 `dontAsk` 模式下，此步骤被跳过，工具会被拒绝，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中一些调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

在 TypeScript SDK 中，如果你设置 [`permissionPrompts: 'none'`](https://code.claude.com/docs/en/agent-sdk/typescript#options)，此步骤不会调用你的回调。[`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)仍有机会作出决定；如果它不决定，Claude Code 会拒绝该调用。该选项需要 Claude Code v2.1.259 或更高版本。

![与上述步骤对应的六步权限评估流程图：工具请求依次经过钩子、拒绝规则、询问规则、权限模式、允许规则和 canUseTool。钩子、拒绝规则和 canUseTool 可向下转到 Blocked（阻止）；权限模式 bypass、允许规则和 canUseTool 可向上转到 Execute（执行）；询问规则转到 canUseTool。](images/img-01-d31027.svg)

如果你在 TypeScript SDK 预期评估顺序会在咨询回调之前自动批准调用的配置中传入 `canUseTool` 回调，SDK 会在构造查询时发出一次 Node.js 进程警告。该警告的代码是 `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED`。以下两种配置会触发它：

* `permissionMode: 'bypassPermissions'`：警告文本以 `canUseTool will not be invoked: permissionMode 'bypassPermissions'` 开头。工具调用会在咨询 `canUseTool` 之前被批准，因此你的回调只会针对少数调用运行，例如[绕过权限模式](#bypass-permissions-mode-bypasspermissions)下列出的调用。要同时检查已批准的调用，请把回调中的检查放到 [`PreToolUse` 钩子](https://code.claude.com/docs/en/agent-sdk/hooks)中
* 仅包含工具名的 `allowedTools` 条目，例如 `"Read"`：警告会在 `canUseTool will not be invoked for:` 之后列出每个此类条目。除[允许规则永不批准的调用](#calls-an-allow-rule-never-approves)外，对所列工具的调用会在咨询 `canUseTool` 之前被批准。要让回调处理所列工具中需要批准的调用，请从 `allowedTools` 中移除该工具的条目

带限定符的条目（如 `Bash(ls *)`）和 `acceptEdits` 模式不会触发它，并且来自设置文件的允许规则对该检查不可见。

该警告不会阻止任何调用，也不会更改任何选项。如果你的回调已经收到你想检查的每个调用，请保持配置不变。要记录该警告，可用 `process.on('warning', ...)` 监听并匹配 `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED` 代码。

本页重点介绍**允许和拒绝规则**以及**权限模式**。其他步骤见：

* **钩子：** 运行自定义代码来允许、拒绝或修改工具请求。见[用钩子控制执行](https://code.claude.com/docs/en/agent-sdk/hooks.md)。
* **canUseTool 回调：** 当之前步骤没有解决调用时，在运行时向用户请求批准。见[处理批准与用户输入](https://code.claude.com/docs/en/agent-sdk/user-input.md)。

## 允许和拒绝规则

当你设置 `allowedTools` 和 `disallowedTools`（TypeScript）或 `allowed_tools` 和 `disallowed_tools`（Python）时，Claude Code 会把它们的条目加入[权限评估流程](#how-permissions-are-evaluated)中的允许和拒绝规则列表。未在 `allowed_tools` 中列出的其他工具对 Claude 仍然可用，对其需要批准的调用会继续交由权限模式处理。

| 选项 | 效果 |
| :- | :- |
| `allowed_tools=["Read", "Grep"]` | `Read` 和 `Grep` 自动批准，[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)除外。此处未列出的其他工具仍然存在，对其需要批准的调用会继续交由权限模式和 `canUseTool`。 |
| `disallowed_tools=["Bash"]` | `Bash` 工具定义会从请求中移除。 |
| `disallowed_tools=["Bash(rm *)"]` | `Bash` 保持可用。按[字面写法](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)匹配 `rm *` 的调用在所有权限模式下都会被拒绝，包括 `bypassPermissions`。其他 `Bash` 调用（包括 `/bin/rm`）继续交由权限模式处理。 |
| `disallowed_tools=["*"]` | 拒绝规则支持工具名通配符：`"*"` 匹配所有工具，`"mcp__*"` 匹配所有服务器上的每个 MCP 工具。 |

允许规则只接受字面量 `mcp__<server>__` 前缀之后的工具名通配符。服务器段不能包含通配符，以便规则指向你配置的特定服务器：`mcp__puppeteer__*` 匹配 `puppeteer` 服务器的每个工具，`mcp__github__get_*` 匹配其 `get_` 工具。像 `allowed_tools=["*"]` 或 `allowed_tools=["mcp__*"]` 这样没有锚定前缀的条目会被忽略，不会自动批准任何内容。

> [!WARNING]
>
> **自动批准的工具永远不会到达 `canUseTool`。** 在之前任一步骤中被 `acceptEdits`、`bypassPermissions` 或允许规则批准的工具调用会跳过你的 `canUseTool` 回调，因此你放在该回调中的权限检查对该工具会被静默绕过。
>
> 如果对 `allowed_tools` 中某个工具的调用仍然到达你的 `canUseTool` 回调，或在 `dontAsk` 模式下被拒绝，请检查它们是否属于[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)，或属于以下调用。没有任何允许规则会批准这些调用。在从不提示的 `dontAsk` 模式下，Claude Code 会拒绝它们而不调用 `canUseTool`；在其他权限模式下，按各项说明处理：
>
> * `AskUserQuestion`、标记了 [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具，以及[你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的连接器工具：在回调中回答它们。[处理澄清问题](https://code.claude.com/docs/en/agent-sdk/user-input.md#handle-clarifying-questions)说明了如何回答 `AskUserQuestion`，连接器调用到达时原因文本为 `Your organization requires approval for this tool`
>
> * 你的应用标记为 [`always_ask`](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools) 的自定义工具：在回调中决定该调用。要停止这些调用到达，可[在会话中途更改策略](https://code.claude.com/docs/en/agent-sdk/typescript.md#mcpsdkserverconfigwithinstance)。在 `auto`、`plan` 和 `bypassPermissions` 模式下，调用反而可在回调前被批准，具体情况列在[可批准 `always_ask` 调用的权限模式](https://code.claude.com/docs/en/agent-sdk/typescript#permission-modes-that-can-approve-an-always_ask-call)下
>
> * 已识别的 `rm` 和 `rmdir` [关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-paths)：对到达回调的每次删除进行允许或拒绝。关于哪些权限模式会询问、哪些会拒绝，见[各权限模式下的关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-path-removals-in-each-permission-mode)
>
> * **裸名称**：像 `Read` 或 `mcp__github__get_issue` 这样的条目会自动批准对该工具的每次调用，[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)和[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)除外。
>
> * **限定范围的规则**：像 `Bash(npm test *)` 这样的条目会自动批准匹配它的调用，其他需要批准的 `Bash` 调用会继续交由权限模式处理。
>
> 要检查被允许规则、`acceptEdits` 或 `bypassPermissions` 批准的调用，请使用 [`PreToolUse` 钩子](https://code.claude.com/docs/en/agent-sdk/hooks)，它也会对这些调用运行。即使在 `bypassPermissions` 模式下，钩子的拒绝也会生效。

对于受限严格的 agent，可将 `allowedTools` 与 `permissionMode: "dontAsk"` 搭配使用：

```typescript
const options = {
  allowedTools: ["Read", "Glob", "Grep"],
  permissionMode: "dontAsk"
};
```

列出的 `Read`、`Glob` 和 `Grep` 调用会被批准，[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)和[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)除外。其他每个原本会提示的调用都会被拒绝，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中一些调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。

在 `default` 模式下无需批准的调用无论是否列出都会运行。这包括[只读 Bash 命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)、像 `Agent` 这样运行前不询问的工具，以及工作目录内的文件读取。要完全对 Claude 隐藏某个内置工具而非拒绝其调用，请把它的裸名称加入 `disallowedTools`。

> [!WARNING]
>
> **`allowed_tools` 不约束 `bypassPermissions`。** `allowed_tools` 会预先批准你列出的工具。在 `bypassPermissions` 模式下，除非调用属于[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)，Claude Code 会批准对未列出工具的调用。
>
> 如果你设置 `allowed_tools=["Read"]` 且 `permission_mode="bypassPermissions"`，Claude Code 仍会批准对 `Bash`、`Write` 和 `Edit` 等工具的调用。如果你需要 `bypassPermissions` 但想阻止特定工具，请使用 `disallowed_tools`。关于此模式下仍会到达 `canUseTool` 回调的调用，见[绕过权限模式](#bypass-permissions-mode-bypasspermissions)。

你也可以在 `.claude/settings.json` 中声明式地配置允许、拒绝和询问规则。当 `project` 设置源启用时会读取这些规则，默认的 `query()` 选项会启用它。如果你显式设置 `setting_sources`（TypeScript：`settingSources`），请包含 `"project"` 它们才会生效。规则语法见[权限设置](https://code.claude.com/docs/en/settings-reference.md#permission-settings)。

关于项目 `.claude/settings.json` 中允许规则何时生效，见[项目允许规则与工作区信任](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)。

### 规则中的路径模式

`Read` 和 `Edit` 的限定规则接受路径模式（path pattern）。`Edit(path)` 规则管辖所有写入文件的内置工具，包括 `Write` 和 `NotebookEdit`，因此为其中任何一个写路径规则时都应写成 `Edit(path)`。如果把路径规则写成 `Write(path)` 或 `NotebookEdit(path)`，它会[不匹配任何调用](https://code.claude.com/docs/en/permissions.md#path-rules-that-never-match)且没有效果。

在 `allowed_tools` 和 `disallowed_tools` 中，路径模式以 `//` 开头表示绝对路径，以单个 `/` 开头表示会话工作目录内的路径：

* **`//path`**：使用拒绝规则 `Edit(//secrets/**)` 时，Claude Code 会阻止 Claude 的文件工具写入磁盘上的 `/secrets`。Claude 运行且自行打开文件的脚本仍可在 `/secrets` 下写入。要阻止沙箱化命令在那里写入，请开启 [Bash 沙箱](https://code.claude.com/docs/en/sandboxing.md)，并把该路径加入 [`denyWrite` 设置](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denywrite)。
* **`/path`**：`Edit(/secrets/**)` 匹配工作目录内的 `secrets` 目录。

路径模式的其他开头写法见 [Read 和 Edit 规则](https://code.claude.com/docs/en/permissions.md#read-and-edit)。

## 权限模式

权限模式对 Claude 如何使用工具提供全局控制。你可以在调用 `query()` 时设置权限模式，或在流式会话期间动态更改它。

在 Claude Code v2.1.302 或更高版本中，除非你设置权限模式，或它从设置文件的 [`permissions.defaultMode`](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode) 获得模式，否则应用以 `default` 模式启动。在 `default` 模式下，Claude Code 会拒绝任何需要批准的工具调用，除非你通过允许规则、钩子、`canUseTool` 回调或权限提示工具批准它。如果工具调用被拒绝，见 [`claude -p` 和 Agent SDK 运行中被拒绝的工具调用](https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in)。

### 可用模式

SDK 支持以下权限模式：

| 模式 | 说明 | 工具行为 |
| :- | :- | :- |
| `default` | 标准权限行为 | 没有基于模式的自动批准；需要批准且不匹配任何允许规则的调用会触发你的 `canUseTool` 回调 |
| `dontAsk` | 拒绝而不提示 | 任何原本会提示的调用都会被拒绝而不调用 `canUseTool`，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中一些调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。由 `allowed_tools` 或 `settings.json` 允许规则批准的调用会运行，在 `default` 模式下无需批准的调用也会运行。某些调用（如[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)）即使 `allowed_tools` 或允许规则匹配也会被拒绝。清单见[不问模式](#don’t-ask-mode-dontask) |
| `acceptEdits` | 自动接受文件编辑 | [工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)内的文件编辑和[文件系统操作](#accept-edits-mode-acceptedits)（`mkdir`、`rm`、`mv` 等）会自动批准 |
| `bypassPermissions` | 绕过权限检查 | 工具无需权限提示即可运行，[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)除外；在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)之外，你的应用[标记为 `always_ask`](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools) 的自定义工具也除外。请谨慎使用 |
| `plan` | 规划模式 | Claude 探索并规划。即使允许规则匹配，用 Claude 的文件工具所做的编辑也会交给你的 `canUseTool` 回调 |
| `auto` | 模型分类批准 | 模型分类器审查 shell 命令和网络请求等操作，允许或阻止它审查的每项操作。可用性和决策顺序见[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) |

> [!WARNING]
>
> **子代理继承：** 如果你的主会话处于 [plan 模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)，某个子代理的 [`AgentDefinition`](https://code.claude.com/docs/en/agent-sdk/typescript#agentdefinition) 即使设置了 `permissionMode: "acceptEdits"`，它仍以 plan 模式运行。该子代理对你源文件的 `Edit` 和 `Write` 调用仍会到达你的 `canUseTool` 回调。plan 模式对你定义的子代理同样有效，因此把工作交给子代理无法绕过先审查计划的步骤。
>
> 子代理会从主会话继承 `plan`、`acceptEdits`、`auto` 或 `bypassPermissions`；在主会话处于 `default` 或 `dontAsk` 模式时，它按你设置的模式运行。即便如此，Claude Code 也绝不会应用 `"bypassPermissions"` 值，并且只有当该子代理[可以使用自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)时才会应用 `"auto"` 值。`bypassPermissions` 例外需要 Claude Code v2.1.267 或更高版本。
>
> 子代理的系统提示词可能不同，行为约束也可能比主 agent 更少，因此继承 `bypassPermissions` 会授予它们完全自主的系统访问权限。[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)仍然适用。

### 设置权限模式

你可以在启动查询时设置一次权限模式，或在会话活跃时动态更改它。

> [tab] 查询时
>
> 创建查询时传入 `permission_mode`（Python）或 `permissionMode`（TypeScript）。
>
> ```python Python
> import asyncio
> from claude_agent_sdk import query, ClaudeAgentOptions
>
>
> async def main():
>     async for message in query(
>         prompt="Help me refactor this code",
>         options=ClaudeAgentOptions(
>             permission_mode="default",  # Set the mode here
>         ),
>     ):
>         if hasattr(message, "result"):
>             print(message.result)
>
>
> asyncio.run(main())
> ```
>
> ```typescript TypeScript
> import { query } from "@anthropic-ai/claude-agent-sdk";
>
> async function main() {
>   for await (const message of query({
>     prompt: "Help me refactor this code",
>     options: {
>       permissionMode: "default" // Set the mode here
>     }
>   })) {
>     if ("result" in message) {
>       console.log(message.result);
>     }
>   }
> }
>
> main();
> ```

> [tab] 流式会话期间
>
> 调用 `set_permission_mode()`（Python）或 `setPermissionMode()`（TypeScript）在会话中途更改模式。新模式立即对所有后续工具请求生效。这让你可以从严格限制开始，随着信任建立再放宽权限，例如审查 Claude 的初步方案后切换到 `acceptEdits`。
>
> ```python Python
> import asyncio
> from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions
>
>
> async def main():
>     async with ClaudeSDKClient(
>         options=ClaudeAgentOptions(
>             permission_mode="default",  # Start in default mode
>         )
>     ) as client:
>         await client.query("Help me refactor this code")
>
>         # Change mode dynamically mid-session
>         await client.set_permission_mode("acceptEdits")
>
>         # Process messages with the new permission mode
>         async for message in client.receive_response():
>             if hasattr(message, "result"):
>                 print(message.result)
>
>
> asyncio.run(main())
> ```
>
> ```typescript TypeScript
> import { query } from "@anthropic-ai/claude-agent-sdk";
>
> async function main() {
>   const q = query({
>     prompt: "Help me refactor this code",
>     options: {
>       permissionMode: "default" // Start in default mode
>     }
>   });
>
>   // Change mode dynamically mid-session
>   await q.setPermissionMode("acceptEdits");
>
>   // Process messages with the new permission mode
>   for await (const message of q) {
>     if ("result" in message) {
>       console.log(message.result);
>     }
>   }
> }
>
> main();
> ```

### 模式细节

#### 接受编辑模式（`acceptEdits`）

自动批准文件操作，让 Claude 无需提示即可编辑代码。其他工具（如不是文件系统操作的 Bash 命令）仍需要正常权限。

**自动批准的操作：**

* 使用 Edit、Write 和 NotebookEdit 工具的文件编辑
* 文件系统命令：`mkdir`、`touch`、`rm`、`rmdir`、`mv`、`cp`、`sed`

两者都适用于工作目录内或你添加的目录内的路径。在 Python 中用 `add_dirs` 添加目录，在 TypeScript 中用 `additionalDirectories`。在 `acceptEdits` 模式下，当 Claude 执行以下操作时，Claude Code 不会自动批准请求：

* 处理该范围之外的路径
* 写入[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)
* 使用 `rm` 或 `rmdir` 删除 Claude Code 识别为[关键路径](https://code.claude.com/docs/en/permission-modes.md#critical-paths)的路径
* 运行带选项、通配符或 `timeout 5`、`LANG=C` 前缀的 [`touch`](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode) 等情况

**适用场景：** 你信任 Claude 的编辑并希望更快迭代，例如原型开发期间或在隔离目录中工作时。

#### 不问模式（`dontAsk`）

把任何权限提示转换为拒绝，而不调用 `canUseTool`，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中一些调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。由 `allowed_tools`、`settings.json` 允许规则或钩子预先批准的工具正常运行。在 `default` 模式下无需批准的调用也正常运行，例如工作目录内的文件读取和对 `Agent` 的调用。

即使允许规则匹配，以下调用也会被拒绝：

* [你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的连接器工具
* 需要用户交互的工具，例如 `AskUserQuestion` 以及服务器设置了 [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具
* 应用把其 `permission_policy` 设为 [`always_ask`](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools) 的自定义工具
* [从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)
* 已识别的[关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-paths)

如果你的 `PreToolUse` 钩子对已识别的关键路径删除、从网络路径读取或对标记为 `always_ask` 的工具的调用返回 `allow`，该调用仍会被拒绝。识别这些删除的检查[可能漏掉某些命令](https://code.claude.com/docs/en/permission-modes.md#critical-paths)。

**适用场景：** 你运行无头 agent，并希望对每个原本会提示的调用硬性拒绝。

#### 绕过权限模式（`bypassPermissions`）

自动批准工具使用而不提示，[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)除外。钩子仍会执行，并可在需要时阻止操作。在 Linux 和 macOS 上，Claude Code 拒绝在 root 或 `sudo` 下以此模式启动，除非处于[已识别的沙箱](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)中，并且查询会在第一轮之前失败。

> [!WARNING]
>
> 请极其谨慎地使用。此模式下 Claude 拥有完整系统访问权限。仅在受控环境中使用，并信任所有可能的操作。
>
> `allowed_tools` 不约束此模式，对未列出工具的调用也会被批准。以下控制仍然适用：
>
> * 拒绝规则、显式 `ask` 规则和钩子在模式检查之前评估，仍可阻止工具。
> * [你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的连接器工具、需要用户交互的工具、已识别的[关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-paths)，以及被标记为 [`Dangerous rm operation not ruled out`](https://code.claude.com/docs/en/permission-modes#dangerous-rm-operation-not-ruled-out) 的 Bash 命令仍会交给你的 `canUseTool` 回调。识别关键路径删除的检查[可能漏掉某些命令](https://code.claude.com/docs/en/permission-modes.md#critical-paths)，你也可以[关闭关键路径删除提示](https://code.claude.com/docs/en/permission-modes.md#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)之外，对应用[标记为 `always_ask`](https://code.claude.com/docs/en/agent-sdk/custom-tools#require-approval-for-specific-tools) 的自定义工具的调用也会交给回调。
> * [跨会话消息传递防护措施](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)仍然适用。

#### Plan 模式（`plan`）

Claude 探索代码库并生成计划。规划期间，Claude 的文件工具在[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)之外所做的编辑会到达你的 `canUseTool` 回调，即使允许规则匹配或 `PreToolUse` 钩子返回 `allow` 也一样。[`AskUserQuestion`](https://code.claude.com/docs/en/agent-sdk/user-input#handle-clarifying-questions) 调用也会到达你的回调，即使允许规则点名了该工具。

当[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)可用且没有允许规则批准这些调用时，Claude Code 会在规划期间把这些调用发送给[自动模式的分类器](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)审查，而不是发送给你的回调：

* shell 命令
* 网页抓取
* 网页搜索
* 对其服务器标记为只读的 MCP 工具的调用

该审查默认开启。要关闭它，请在传给 `query()` 的 `settings` 选项或用户设置中把 [`useAutoModeDuringPlan`](https://code.claude.com/docs/en/settings-reference#useautomodeduringplan) 设为 `false`。审查关闭时，网页搜索和对标记为只读的 MCP 工具的调用会到达你的回调。

对于 shell 命令和网页抓取，下表显示各调用是否会到达你的回调：

| 规划期间的调用 | 审查开启 | 审查关闭，或自动模式不可用 |
| :- | :- | :- |
| [只读](https://code.claude.com/docs/en/permissions.md#read-only-commands) shell 命令，例如 `ls` | 运行且不会到达你的回调 | 运行且不会到达你的回调 |
| 未被任何允许规则批准的其他 shell 命令，某些[关键路径删除](https://code.claude.com/docs/en/permission-modes.md#critical-paths)除外 | 发送给分类器，由分类器批准或拒绝，不经过你的回调 | 到达你的回调 |
| 对[预批准文档域](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)的 `WebFetch` 调用 | 运行且不会到达你的回调 | 运行且不会到达你的回调 |
| 未被任何允许规则批准的其他 `WebFetch` 调用 | 发送给分类器，由分类器批准或拒绝，不经过你的回调 | 到达你的回调 |

分类器连续拒绝多次调用后会发生什么，见[重复阻止阈值](https://code.claude.com/docs/en/permission-modes.md#repeated-block-thresholds)。

> [!NOTE]
>
> 在 TypeScript SDK 中，如果你在设置 `permissionMode: 'plan'` 的同时设置 `allowDangerouslySkipPermissions: true`，文件编辑仍会到达你的 `canUseTool` 回调。要以 `setPermissionMode()` 把从 plan 模式启动的会话之后切换到 `bypassPermissions`，需要从一开始就设置 `allowDangerouslySkipPermissions`。

**适用场景：** 你希望 Claude 先产出计划，例如代码审查期间或大型改动之前。

#### 自动模式（`auto`）

分类器模型在 shell 命令和网络请求等操作运行前审查它们，并对其审查的每项操作进行允许或阻止。关于自动模式所需的模型和提供商以及评估操作的顺序，见[用自动模式消除权限提示](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)。

如果你使用 [`set_model()`](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)、[`setModel()`](https://code.claude.com/docs/en/agent-sdk/typescript#query-object) 或 [`applyFlagSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)，把处于自动模式的会话切换到自动模式不支持的模型，会话会变为 `default` 模式：

* **你会看到**：一条 `system` 消息，其子类型为 `status`，`permissionMode` 设为 `"default"`，TypeScript SDK 将其类型定为 [`SDKStatusMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkstatusmessage)。从那时起，需要批准且不匹配任何允许规则的调用会到达你的 `canUseTool` 回调。
* **要返回自动模式**：切换到受支持的模型，然后调用 `set_permission_mode("auto")` 或 `setPermissionMode("auto")`。如果你切回模型但没有进行该调用，会话保持在 `default` 模式。在不支持的模型活跃期间，该调用会失败，报错为 `Cannot set permission mode to auto: auto mode unavailable for this model`。

`set_model()`、`setModel()` 或 `applyFlagSettings()` 调用后变为 `default` 模式的行为需要 Claude Code v2.1.299 或更高版本。

## 相关资源

权限评估流程中的其他步骤：

* [处理批准与用户输入](https://code.claude.com/docs/en/agent-sdk/user-input.md)：交互式批准提示和澄清问题
* [钩子指南](https://code.claude.com/docs/en/agent-sdk/hooks.md)：在 agent 生命周期的关键点运行自定义代码
* [权限规则](https://code.claude.com/docs/en/settings-reference.md#permission-settings)：`settings.json` 中声明式的允许/拒绝规则
