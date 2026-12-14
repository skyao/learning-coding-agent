---
title: "配置权限"
linkTitle: "权限规则配置"
date: 2026-12-02
originalTitle: "Configure permissions"
sourceUrl: "https://code.claude.com/docs/en/permissions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 用分层权限系统平衡能力与安全：只读操作无需批准，Bash 命令、文件修改、WebFetch、WebSearch 默认需要批准，选择「不再询问」时规则保存到仓库根目录的 `.claude/settings.local.json`。规则分 allow、ask、deny 三类，按 deny、ask、allow 的顺序求值，首个匹配决定结果，更具体的 allow 规则无法给 deny 开例外；规则由 Claude Code 而非模型执行。Bash 规则能识别复合命令（`&&`、`||`、`;`、`|` 等），会剥离 `timeout`、`time`、`nice`、`nohup`、`stdbuf` 等固定包装命令后再匹配。PreToolUse hook 的 allow 决定不能绕过 deny 和 ask 规则，退出码 2 的 hook 会在规则求值前拦截调用。权限与沙箱互补，沙箱在操作系统层限制 shell 命令；托管设置中的 deny 无法被其他层级或 `--allowedTools` 覆盖。

**保留理由**：提供权限规则的语法、求值优先级、与 hooks 和沙箱的交互以及托管设置的覆盖关系，是研究权限控制与企业管控的细节来源。

---

配置权限

> 用细粒度的权限规则、模式与托管策略，控制 Claude Code 能访问什么、能做什么。

Claude Code 支持细粒度权限，你可以精确指定 agent 允许做什么、不能做什么。你可以把权限设置纳入版本控制，与组织里的每位开发者共享，每位开发者也可以自行定制。

## 权限系统

Claude Code 使用分层权限系统来平衡能力与安全。下表按工具类型列出：在手动模式（Manual mode）下，操作运行前是否会询问。其他[权限模式](#permission-modes)会改变其中哪些会询问你；在自动模式（auto mode）下，由分类器（classifier）代替你审查操作，[分类器如何评估操作](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)列出了它会审查哪些操作。

| 工具类型 | 示例 | 需要批准 | 「是，且不再询问」的行为 |
| :- | :- | :- | :- |
| 只读 | 读取文件、Grep | 不需要，限[工作目录与附加目录](#working-directories)内 | 不适用 |
| Bash 命令 | 执行 shell | 需要，内置的一组[只读命令](#read-only-commands)除外 | 永久，按仓库与命令 |
| 文件修改 | 编辑/写入文件 | 需要，Claude Code 自己的计划文件与[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)文件等除外 | 到会话结束 |
| 网页抓取 | WebFetch | 需要，内置的一组[预先批准的文档域名](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)除外 | 永久，按仓库与域名 |
| 网页搜索 | WebSearch | 需要 | 永久，按仓库 |

权限提示会显示 Claude 即将做什么，随后是你的选项。下面这个示例是手动模式会话中一条 Bash 命令的权限提示：

![一条标题为「Bash 命令」的 Claude Code 权限提示。在一条关于自动模式的提示文字下方，它显示描述「运行测试套件」、命令 npm test，以及一行「此命令需要批准」，然后问「是否继续？」，给出四个选项：是；是，且不再询问：npm test \*；是，并切换到自动模式；否。页脚列出两个按键：Esc 取消，Tab 修改。](images/img-01-5d4873.png)

第三个选项 **是，并切换到自动模式** [不会出现在每个提示里](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes)。

当你选择「是，且不再询问」并且该批准会永久保存时（例如针对某条 Bash 命令或某个 WebFetch 域名），Claude Code 会把规则保存到 git 仓库根目录的 `.claude/settings.local.json`，并通过 [worktree](https://code.claude.com/docs/en/worktrees.md) 解析到主检出。该规则适用于该仓库任意位置的后续会话，包括在子目录和 worktree 中启动的会话。文件修改的批准不会保存到该文件：如表所示，它只持续到会话结束。在有些情况下（例如不在 git 仓库内，或在 Windows 上），Claude Code 不使用仓库根目录；[Claude Code 在哪里查找各个文件](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)列出了这些情况以及它改为保存规则的位置。

有时权限提示只提供一次性批准，既没有「不再询问」选项，也没有「本次会话余下时间允许该操作」的选项。只有当提示能向你展示那些选项会允许的全部内容时，Claude Code 才提供它们，因此从提示中保存的规则只覆盖其选项所命名的内容。当提示只提供一次性批准时，请批准该操作一次，或在 [`/permissions`](#manage-permissions) 中自行添加规则。要停止以 `watch` 这类 exec 包装器开头的命令的提示，或带有 `-delete` 这类动作的 `find` 命令的提示，见 [exec 包装器与 `find` 动作](#exec-wrappers-and-find-actions)。

### 回答权限提示时添加评论

当你批准或拒绝单个操作时，可以给 Claude 附一条备注。在大多数权限提示上（包括 Bash、PowerShell、文件和 MCP 工具的提示），移到 **是** 或 **否** 并按 `Tab`，即可在该选项上打开评论字段。WebFetch 和浏览器提示不提供该字段。那些允许本次会话余下时间执行或保存规则的选项也不接受评论。

字段打开后，输入评论，然后按以下按键之一：

* `Enter`：提交你的回答，并附上评论。如果字段留空，Claude Code 提交不带评论的回答。
* `Tab`：关闭字段但不作答。要发送已输入的文本，请在作答前再按一次 `Tab`。
* `Shift+Tab`：在文件提示（如 Edit 或 Write 提示）上，与 `Tab` 一样关闭字段。在 v2.1.235 之前，在字段内按 `Shift+Tab` 会改为选中「本次会话余下时间允许该操作」的选项，于是 Claude Code 批准了该操作并丢弃了评论。

根据你的回答方式，Claude Code 传递评论的方式不同：

* **是**：Claude Code 先运行该操作，然后在结果之后把你的评论发给 Claude。
* **否**：Claude Code 把你的评论作为拒绝理由发给 Claude，Claude 继续工作。如果在主对话的提示上选择 **否** 且不带评论，Claude Code 会停止该轮。

## 管理权限

你可以用 `/permissions` 查看和管理 Claude Code 的工具权限。该对话框列出所有权限规则以及每条规则来自哪个 `settings.json` 文件。Claude 工作时你也可以打开该对话框：添加或移除规则后，Claude Code 从同一轮里 Claude 的下一次工具调用开始应用该变更。在 v2.1.234 之前，Claude Code 会把该命令排队到该轮结束。

* **允许（allow）**规则让 Claude Code 无需人工批准即可使用指定工具。
* **询问（ask）**规则在 Claude 尝试使用指定工具时提示确认。
* **拒绝（deny）**规则阻止 Claude Code 使用指定工具。

规则按顺序求值：先 deny，再 ask，后 allow。该顺序中第一个匹配项决定结果，规则的宽窄程度不改变顺序。

像 `Bash(aws *)` 这样宽泛的 deny 规则会阻止每一个匹配的调用，包括同时也匹配更窄的 allow 规则（如 `Bash(aws s3 ls)`）的调用。allow 规则无法从 deny 规则中切出例外。ask 与 allow 之间也是同样的优先级：即使更具体的 allow 规则也匹配同一调用，匹配的 ask 规则仍会提示。

deny 规则的行为取决于它是只命名一个工具，还是在一个工具内限定某个模式。像 `Bash` 这样的裸工具名会把该工具完全从 Claude 的上下文中移除，Claude 再也看不到它。如果你在会话中途添加这类规则，Claude 从下一次工具调用起就无法调用该工具；[拒绝整个工具](https://code.claude.com/docs/en/prompt-caching.md#denying-an-entire-tool)说明了 Claude 已经看到的定义会怎样。像 `Bash(rm *)` 这样带范围的规则会保留该工具可用，并在 Claude 尝试调用匹配的调用时阻止它。

裸名移除适用于除 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 之外的每个工具：只要还有其他工具存在，deny 规则就不能移除它，ask 规则也永远不会为它提示。

> [!NOTE]
>
> 权限规则由 Claude Code 执行，而不是由模型执行。提示词或 `CLAUDE.md` 中的指令会影响 Claude 尝试做什么，但不会改变这些规则。要授予或撤销访问，请使用 `/permissions`、此处描述的规则、[权限模式](https://code.claude.com/docs/en/permission-modes.md)，或 [PreToolUse hook](#extend-permissions-with-hooks)。

当你的会话可以使用[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)时，该对话框还包含[自动模式分类器规则](https://code.claude.com/docs/en/auto-mode-config.md#edit-rules-from-permissions)。选择 **自动模式（Auto mode）** 标签页即可查看它们。

## 权限模式

Claude Code 支持多种权限模式，控制它如何批准工具调用。何时使用各模式见[权限模式](https://code.claude.com/docs/en/permission-modes.md)。要更改新会话的默认权限模式，请在[设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)中设置 `defaultMode`。[会话以哪种模式启动](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)说明了各套餐的内置默认值，以及 VS Code 扩展读取的是什么。

| 模式 | 说明 |
| :- | :- |
| `default` | 在大多数编辑、shell 命令和网络请求之前提示。在 CLI、VS Code 与 JetBrains 扩展以及桌面应用中显示为 Manual，Claude Code 接受 `manual` 作为别名 |
| `acceptEdits` | 对工作目录或 `additionalDirectories` 中的路径，自动接受文件编辑和常见文件系统命令，如 `mkdir`、`touch`、`mv`、`cp` |
| `plan` | Claude 读取文件并运行只读 shell 命令来探索，但不编辑你的源文件；在可以使用[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)时，经分类器批准的命令也会运行。在 CLI 和 VS Code 扩展中显示为 Plan |
| `auto` | 不进行例行提示即可运行；在 shell 命令和网络请求等操作运行前，由后台[分类器](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)检查它们是否符合你的请求 |
| `dontAsk` | 自动拒绝每一个原本会提示的调用，不过在[某些设置](#precedence-among-rules-hooks-and-mods)下，你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准其中一些调用。工作目录中的文件读取和其他无需批准的操作仍会运行，通过 `/permissions` 或 `permissions.allow` 规则预先批准的工具也一样。`AskUserQuestion` 和[其他一些调用](https://code.claude.com/docs/en/permission-modes.md#allow-only-pre-approved-tools-with-dontask-mode)即使你已经允许，也会被拒绝 |
| `bypassPermissions` | 跳过权限提示，[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)除外 |

> [!WARNING]
>
> 在 `bypassPermissions` 模式下，Claude Code 会跳过权限提示，包括对 [受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)（如 `.git` 和 `.claude`）的写入。[跨会话消息传递的防护措施](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)仍然适用。只应在容器或虚拟机等隔离环境中使用此模式，使 Claude Code 无法造成破坏。

要禁止使用 `bypassPermissions` 或 `auto` 模式，请把 [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/en/settings-reference#permissions-disablebypasspermissionsmode) 或 [`permissions.disableAutoMode`](https://code.claude.com/docs/en/settings-reference#disableautomode) 设为 `"disable"`。这些设置在[托管设置](#managed-settings)中最有用，因为在那里它们无法被覆盖。

要拒绝那些会等待权限提示的调用，让无人值守的会话继续工作，请在用户设置或托管设置中把 [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) 设为 `true`。`dontAsk` 本身是一种权限模式，而这个键与你当前所处的权限模式配合生效。

## 权限规则语法

权限规则遵循 `Tool` 或 `Tool(specifier)` 的格式。

### 匹配某个工具的所有用法

要匹配某个工具的所有用法，只写工具名，不加括号：

| 规则 | 效果 |
| :- | :- |
| `Bash` | 匹配所有 Bash 命令 |
| `WebFetch` | 匹配所有网页抓取请求 |
| `Read` | 匹配所有文件读取 |

`Bash(*)` 等价于 `Bash`，匹配所有 Bash 命令。作为 deny 规则时，两种形式都会把该工具从 Claude 的上下文中移除。

工具在记录和权限对话框中显示的标签可能与其规范名称不同。例如，在记录中标签为 `Stop Task` 的工具，规范名称是 `TaskStop`。权限规则和 [hook 匹配器](https://code.claude.com/docs/en/hooks.md)不匹配标签，所以写成 `Stop Task` 的规则不会匹配。对于 deny 和 ask 规则，[启动警告](https://code.claude.com/docs/en/errors.md#matches-no-tool)会提示这一点。请使用[工具参考](https://code.claude.com/docs/en/tools-reference.md)中列出的规范名称。

#### 在工作目录之外允许文件工具

使用 `Edit(*)`、`Write(*)` 或 `NotebookEdit(*)` 允许规则时，你只是预先批准了该工具在[工作目录](#working-directories)中的使用。要同时预先批准之外路径，请写出每个工具的裸名称，例如 `Edit` 或 `Read`。有些调用仍不会被预先批准，例如对[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)的写入，以及从[网络路径](#network-paths)的读取。

当启动警告说你的 `Read(*)` 规则 `adds nothing to Read's default`（对 Read 的默认行为没有任何补充）时，你可以从设置文件中删掉该规则。

> [!WARNING]
>
> 不要依赖文件工具的 `(*)` 允许规则把该工具限制在工作目录内。v2.1.317 之前的版本会把该规则当作裸名称处理，如果 Anthropic 关掉工作目录限制，之后的版本也可能如此。请改[阻止工作目录之外的文件工具读写](#block-file-tool-reads-and-writes-outside-the-working-directories)。

### 使用限定符做细粒度控制

在括号中添加限定符（specifier），以匹配特定工具用法：

| 规则 | 效果 |
| :- | :- |
| `Bash(npm run build)` | 匹配确切命令 `npm run build` |
| `Read(./.env)` | 匹配读取当前目录中的 `.env` 文件 |
| `WebFetch(domain:example.com)` | 匹配到 example.com 的抓取请求 |

### 按输入参数匹配

deny 和 ask 规则可以用 `Tool(param:value)` 匹配任何内置工具的顶层输入参数。

要匹配 MCP 工具上的参数，请用 [`--disallowedTools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 传入 deny 规则。Claude Code 加载设置文件时，会跳过任何带括号的 `mcp__` 规则。交互式会话启动时，Claude Code 会在无效设置对话框中列出被跳过的规则，也会在 [`claude doctor`](https://code.claude.com/docs/en/debug-your-config#check-resolved-settings) 输出中列出。

当 Claude 调用该工具且该参数被设为该确切值时，参数规则才匹配。只针对一个参数值的 allow 规则无法确立该调用整体是安全的，因此 allow 规则继续使用各工具自己的限定符语法。这适用于该工具接受的任何标量参数：

| 规则 | 匹配 |
| :- | :- |
| `Agent(model:opus)` | 请求 Opus 模型档位的 Agent 调用 |
| `Agent(isolation:worktree)` | 请求 git worktree 的 Agent 调用 |
| `Bash(run_in_background:true)` | 在后台运行的 Bash 调用 |

参数匹配遵循以下规则：

* 参数名必须是该工具输入的直接字段，例如 Agent 工具的 `model`。嵌套在对象或数组内的字段无法匹配
* 每条规则只指定一个参数。要同时约束 `model` 和 `isolation`，请写两条规则 `Agent(model:opus)` 和 `Agent(isolation:worktree)`，而不是把它们合并到一条规则里
* 值支持 `*` 作为通配符，匹配任意字符序列，因此 `Agent(isolation:*)` 会匹配任何显式设置的 isolation 值。不带 `*` 时为精确匹配
* 模型省略的参数永远不会被匹配，因此 `Agent(model:*)` 不匹配未设置 `model` 的调用
* 值会与 Claude 发送的字面输入比较，不经过任何规范化。`Agent(model:opus)` 匹配别名 `opus`，但不匹配完整模型 ID
* `Skill(skill:<name>)` deny 规则则[匹配该技能在任意名称下的形式](https://code.claude.com/docs/en/skills.md#restrict-claude’s-skill-access)，例如其别名或显示名
* 冒号前后的空白会被忽略

你不能用这种方式匹配工具的主要内容字段：Bash 和 PowerShell 的 `command`，Read、Edit 和 Write 的 `file_path`，Grep 和 Glob 的 `path`，NotebookEdit 的 `notebook_path`，以及 WebFetch 的 `url`。像 `Bash(command:rm *)` 这样的规则可以被复合命令绕过，因此 Claude Code 会忽略它并发出启动警告。请改用 `Bash(rm *)`、`Read(./path)` 或 `WebFetch(domain:host)`。

#### 检查 Claude 发送的参数

要查看 Claude 发送给某个工具的参数名和值，请在你的 shell 中运行 `claude -p`，使用 [`stream-json` 输出](https://code.claude.com/docs/en/headless#stream-responses) 和一个会调用该工具的提示词。下面这个示例要求用一个 Opus 上的子代理，Claude 会通过 Agent 工具启动它：

```bash
claude -p "Use a subagent on Opus to list the test files" --output-format stream-json --verbose
```

在输出中找到 `name` 为你要检查的工具的 `tool_use` 块，本示例中是 `Agent`。它的 `input` 包含参数名和值。

### 通配符模式

Bash 规则中的 `*` 匹配任意文本，包括空格，因此一条规则可以覆盖一类命令。不含 `*` 的规则匹配一条确切命令。

> [!WARNING]
>
> 把 `*` 放在子命令之后。在 `git log --oneline main` 中，`git` 是程序，`log` 是子命令，也就是决定程序做什么的那个词。Claude Code 会把第一个 `*` 之前的全部内容按原样匹配，因此正是这些词限定了规则的范围：`Bash(git log *)` 只允许 `git log` 命令，而 `Bash(git *)` 允许所有 git 命令。对于 `*` 位于子命令之前的 allow 规则（如 `Bash(git * main)`），Claude Code 会[在启动时警告](https://code.claude.com/docs/en/errors.md#has-a-wildcard-before-the-rest-of-the-command)。

写下你希望 Claude 无需询问即可运行的命令，把会变化的部分换成 `*`。使用下面这份配置时，Claude Code 会不经询问就运行 npm 脚本和 git 提交，并拒绝以 `git push` 开头的命令。用另一种写法写出的 push（如 `git -C . push`）不会被匹配；见 [Bash 规则不匹配什么](#bash-rule-limits)。

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Bash(git push *)"
    ]
  }
}
```

`*` 可以放在规则中的任何位置：开头、中间或结尾。下表每行给出一条规则、它匹配的命令，以及附近它不匹配的命令：

| 你写的规则 | 匹配 | 不匹配 |
| :- | :- | :- |
| `Bash(npm run build)` | `npm run build` | `npm run build --watch` |
| `Bash(npm run *)` | `npm run build`、`npm run test --watch`、`npm run` | `npm install` |
| `Bash(git log * main)` | `git log --oneline main`、`git log -5 main`、`git log --output=<file> main` | `git log main`、`git push origin main` |
| `Bash(git * main)` | `git merge main`、`git push origin main`、`git -c core.fsmonitor=<script> diff main` | `git log` |
| `Bash(* --version)` | `node --version`、`bash -c 'echo hi' --version` | `node -v` |
| `Bash(ls *)` | `ls -la`、`ls` | `lsof` |
| `Bash(ls*)` | `ls -la`、`lsof` | |
| `Bash(* --help *)` | `npm --help x` | `npm --help` |

三条匹配规则产生了这些行：

* **`*` 代指它所处位置的任意文本。** 在 `Bash(git * main)` 中，它代指子命令，因此 Claude Code 会匹配每个 git 子命令以及它之前的每个选项。其中包括 `-c`，它会让 git 运行你指定的程序。在 `Bash(* --version)` 中，`*` 代指程序，因此任何程序都能匹配。
* **位于结尾且前面有空格的 `*` 也匹配裸命令。** `Bash(ls *)` 匹配 `ls`，`Bash(git log *)` 匹配 `git log`。只有当结尾的 `*` 是规则中唯一的通配符时才成立：`Bash(* --help *)` 匹配 `npm --help x`，但不匹配 `npm --help`。
* **结尾 `*` 前的空格是规则的一部分。** `Bash(ls *)` 要求 `ls` 后有一个空格，因此 `lsof` 不匹配。`Bash(ls*)` 没有空格，因此也匹配 `lsof`。

`:*` 后缀是写法等价的结尾通配符，因此 `Bash(ls:*)` 与 `Bash(ls *)` 匹配同样的命令。

当你为某个命令前缀选择「是，且不再询问」时，权限对话框会写入以空格分隔的形式。`:*` 形式只在模式末尾才会被识别。在 `Bash(git:* push)` 这样的模式中，冒号被当作字面字符，不会匹配 git 命令。

### 工具名通配符

deny 和 ask 规则在工具名位置也接受 glob 模式。模式必须匹配完整工具名：`"*"` 匹配每个工具，`"mcp__*"` 匹配所有服务器上的每个 MCP 工具。被裸名 glob deny 规则匹配的工具会从 Claude 的上下文中移除，与裸工具名相同，包括 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 这个例外：只要还有其他工具存在，glob deny 就不能移除它，glob ask 也永远不会为它提示。下面这份配置拒绝所有 MCP 工具：

```json
{
  "permissions": {
    "deny": [
      "mcp__*"
    ]
  }
}
```

allow 规则只有在字面 `mcp__<server>__` 前缀之后才接受工具名 glob。服务器段必须不含 glob，这样规则才指向你配置的某个具体服务器。`mcp__puppeteer__*` 匹配来自 `puppeteer` 服务器的每个工具，`mcp__github__get_*` 匹配它的 `get_` 开头的工具。像 `"*"`、`"B*"` 或 `"mcp__*"` 这样未锚定的 allow glob 会被跳过，不会自动批准任何东西。

工具名不匹配任何已知工具的 deny 或 ask 规则会产生[启动警告](https://code.claude.com/docs/en/errors.md#matches-no-tool)，以发现拼写错误。含 `_` 或 `*` 的工具名不在检查范围内，Claude Code 已移除的工具名（如 `TaskOutput`）也一样。

## 各工具专属的权限规则

### Bash

Bash 规则匹配整条命令文本，其中 `*` 代指任意文本。[通配符模式](#wildcard-patterns)展示了各种规则形状匹配哪些命令，以及 `*` 应放在哪里。本节其余部分说明 Claude Code 如何匹配复合命令和包装器、前缀规则无法批准哪些包装器和 `find` 动作、规则不匹配什么、只读命令，以及重定向。

#### 复合命令

> [!TIP]
>
> Claude Code 了解 shell 运算符，因此 `Bash(safe-cmd *)` 这样的规则不会给它运行 `safe-cmd && other-cmd` 的权限。可识别的命令分隔符有 `&&`、`||`、`;`、`|`、`|&`、`&` 和换行符。复合命令要在不提示的情况下运行，每个子命令都必须被允许，例如因为该子命令匹配 allow 规则或属于[只读命令](#read-only-commands)。

只要任一子命令匹配 deny 或 ask 规则，这些规则就会生效，包括嵌套在子 shell、命令替换或 `for` 循环这类控制流体内的命令。像 `Bash(git clean *)` 这样的 ask 规则，对 `cd /tmp && git clean -f` 或 `echo "$(git clean -f)"` 仍会提示你，即使在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下也是如此。

当 `&&` 或 `||` 后面没有内容时（例如 `npm test &&`），Claude Code 会把该命令视为无法解析，不为 allow 规则匹配而拆分它，因此 `Bash(npm *)` 这样的规则不会批准它。

当你用「是，且不再询问」批准一条复合命令时，Claude Code 会为每个需要批准的子命令分别保存一条规则，而不是为整条复合字符串保存一条规则。例如，批准 `git status && npm test` 会为 `npm test` 保存一条规则，因此以后调用 `npm test` 时不管 `&&` 前面是什么都能被识别。像 `cd` 到工作目录之外的目录这类子命令，会为该路径生成各自的 Read 规则。单条复合命令最多可保存 5 条规则。

#### 包装器

在匹配 Bash 规则之前，Claude Code 会剥离一组固定的包装器，因此 `Bash(npm test *)` 这样的规则也会匹配 `timeout 30 npm test`。被剥离的包装器有 `timeout`、`time`、`nice`、`nohup` 和 `stdbuf`，外加 shell 内建命令 `command` 和 `builtin`，以及 zsh 的 `noglob`。它们都会把参数当作实际命令来运行。有两种相关形式不会被剥离：查询形式 `command -v`（查找命令而不是运行命令），以及 zsh 的 `nocorrect`。

Claude Code 还会剥离某些已知安全环境变量的前导赋值，因此 `Bash(npm test *)` 匹配 `NODE_ENV=test npm test`。allow 规则不会越过任何其他变量的赋值去匹配。deny 或 ask 规则会越过任何前导赋值去匹配，因此 deny 中的 `Bash(rm *)` 仍会匹配 `FOO=bar rm -rf tmp/`。

裸 `xargs` 也会被剥离，因此 `Bash(grep *)` 匹配 `xargs grep pattern`。剥离仅适用于 `xargs` 不带标志的情况：像 `xargs -n1 grep pattern` 这样的调用会作为 `xargs` 命令来匹配，因此为内部命令写的规则覆盖不到它。

这份包装器列表是内置的，不可配置。`direnv exec`、`devbox run`、`mise exec`、`npx` 和 `docker exec` 这类开发环境运行器不在列表中。由于这些工具会把参数当作命令执行，`Bash(devbox run *)` 这样的规则会匹配 `run` 之后的任何内容，包括 `devbox run rm -rf .`。要批准在环境运行器内进行的工作，请写一条同时包含运行器和内部命令的具体规则，例如 `Bash(devbox run npm test)`。你希望允许的每个内部命令各加一条规则。

#### exec 包装器与 `find` 动作

像 `Bash(watch *)` 或 `Bash(find *)` 这样的前缀规则无法自动批准下列命令，因此在手动模式下它们会提示：

* **exec 包装器**：例如 `watch`、`setsid`、`ionice` 和 `flock`
* **`find`**：带有运行命令、删除文件或写入文件动作时，例如 `-exec`、`-delete`、`-rm` 或 `-fprint`，或带有 `-files0-from`（从文件读取要搜索的路径）时

要批准不含 `*` 的某个具体调用，请为完整命令字符串写一条精确匹配规则，例如 `Bash(find build -type f -delete)`。

当命令含 `*` 时（如 `find . -name '*.tmp' -delete`），Claude Code 会把规则读作[通配符模式](#wildcard-patterns)，而不是精确匹配，因此该命令仍会提示。请每次提示时批准，或使用对它返回 `"allow"` 的 [PreToolUse hook](https://code.claude.com/docs/en/hooks.md#pretooluse-decision-control)。

#### Bash 规则不匹配什么

Bash 规则匹配 Claude 写出的命令文本，是在 Claude Code 拆分[复合命令](#compound-commands)并剥离[包装器](#process-wrappers)之后。它不匹配以不同形式调用的同一程序，因此 deny 或 ask 规则覆盖的是 Claude 通常产生的调用，而不是该程序周围的安全边界。`deny` 或 `ask` 中的这些规则能阻止第一种形式，但阻止不了其他形式：

| 规则 | 阻止 | 不阻止 |
| :- | :- | :- |
| `Bash(curl *)` | `curl https://example.com` | `/usr/bin/curl https://example.com`，`sh -c 'curl https://example.com'` |
| `Bash(rm *)` | `rm -rf build/` | `/bin/rm -rf build/`、`bash -c 'rm -rf build/'` |
| `Bash(git push *)` | `git push origin main` | `git -C . push origin main`、`git -c push.default=current push origin main` |

最后一列中的命令由你的其他规则和权限模式决定。

对于不依赖命令文本的文件系统与网络强制限制，请使用[沙箱](https://code.claude.com/docs/en/sandboxing.md)。要在命令运行前用你自己的逻辑检查完整命令文本，请使用 [PreToolUse hook](#extend-permissions-with-hooks)。

#### 只读命令

Claude Code 把内置的一组 Bash 命令视为只读，并在每种模式下不经权限提示就运行它们，但 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 对工作目录之外的路径所做的改变除外。该集合包括 `ls`、`cat`、`echo`、`pwd`、`head`、`tail`、`grep`、`find`、`wc`、`which`、`diff`、`stat`、`du`、`cd` 以及 `git` 的只读形式。该集合不可配置；要要求对其中某条命令提示，请为它添加 `ask` 或 `deny` 规则。在自动模式下，这些命令也可能等待分类器审查；见[分类器如何评估操作](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)。

像 `ls > out.txt` 这样的重定向会增加对目标的检查。见[重定向](#redirections)。

在手动模式下，该集合中的命令在下列情况下仍会提示：

* **带可写标志的命令使用未加引号的 glob**：像 `find`、`sort`、`sed` 和 `git` 这类带可写或可执行标志的命令，出现未加引号的 glob 时会提示，因为该 glob 可能展开成 `-delete` 这样的标志。`ls *.ts` 和 `head src/*.py` 等命令尽管有未加引号的 glob，仍会不经提示运行。
* **`docker` 指向另一个守护进程**：当命令带有选择其他守护进程的标志（如 `-H`、`--context`，或 Podman 的 `--url`、`--connection`）时，`docker` 的只读形式会提示。
* **带打开路径标志的 `file`**：`file` 在传入 `-m`/`--magic-file` 或 `-f`/`--files-from` 时会提示，因为这些标志会让 `file` 打开标志值中指定的路径。
* **可能打印环境变量的 `ps`**：当 `ps` 的某个参数可能充当 `e` 选项时（如 `ps auxe` 或 `ps aux -e`），它会提示，因为该选项会打印进程环境变量。`ps aux` 和 `ps -ef` 不经提示即可运行。对 `ps aux -e` 这类带横线形式的检查需要 Claude Code v2.1.290 或更高版本。
* **带超出查找与显示用途标志的 `which`**：`which` 在传入 `-i`/`--read-alias` 或 `--read-functions` 这类标志时会提示。`which node` 和 `which -a node` 不经提示即可运行。
* **Windows 上的网络路径**：参数中包含网络（UNC）路径（如 `\\server\share\file`）的命令会提示，因为访问网络路径可能把你的 Windows 凭据发送给它指定的主机。同样的检查也适用于 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)命令。
* **对特殊 shell 变量的写入**：设置、取消或循环遍历某些特殊 shell 变量（如 `PATH` 或 `IFS`）的命令，即使命令其余部分是只读的，也会提示。
* **分析无法解析的命令**：当 Claude Code 无法完整解析一条命令时，它会请求批准，而不是把该命令当作只读。超过 10,000 字符的命令总是提示，因为它们超出了分析所解析的范围。

`cd` 到工作目录或[附加目录](#working-directories)内的路径也是只读的，像 `cd packages/api && ls` 这样的复合命令，只要各部分各自符合条件，就不经提示运行。下列组合即使各部分都是只读的，也会提示：

* **`cd` 与 `git`**：当 `cd` 切换到不同目录时提示，因为在新目录中运行 `git` 可能执行该目录的 hook。目标解析为当前工作目录的 `cd` 是空操作，不会触发提示。
* **`cd` 与重定向**：当 Claude Code 无法确定 `cd` 运行后重定向目标相对于哪个目录解析时提示。唯一重定向目标是 `/dev/null` 的命令（如 `cd app; grep -r pattern . 2>/dev/null`）不会提示，因为 `/dev/null` 不依赖于工作目录。

> [!WARNING]
>
> 试图约束命令参数的 Bash 权限模式很脆弱。例如，`Bash(curl http://github.com/ *)` 意在把 curl 限制到 GitHub URL，但匹配不了以下变体：
>
> * URL 之前的选项：`curl -X GET http://github.com/...`
> * 不同的协议：`curl https://github.com/...`
> * 重定向：`curl -L http://short.example.com/xyz`, 它会重定向到 GitHub
> * 变量：`URL=http://github.com && curl $URL`
>
> 要获得更可靠的 URL 过滤，可以考虑：
>
> * **限制 Bash 网络工具**：用 deny 规则阻止 `curl`、`wget` 和类似命令，然后对允许的域名使用带 `WebFetch(domain:github.com)` 权限的 WebFetch 工具。deny 规则不匹配按路径调用的同一程序，也不匹配 `sh -c` 内部的调用，因此当限制必须成立时，请把它与[沙箱网络允许列表](https://code.claude.com/docs/en/sandboxing.md#network-isolation)配合使用；见 [Bash 规则不匹配什么](#bash-rule-limits)
> * **使用 PreToolUse hook**：实现一个 hook，校验 Bash 命令中的 URL 并阻止不允许的域名
> * **添加 CLAUDE.md 指引**：在 `CLAUDE.md` 中描述你允许的 curl 模式。这只影响 Claude 尝试做什么，不构成强制边界，因此请与上面某个选项配合使用
>
> 注意，只用 WebFetch 并不能阻止网络访问。如果允许 Bash，Claude 仍可以用 `curl`、`wget` 或其他工具访问任意 URL。

#### 重定向

当 Claude Code [能够分析](#read-only-commands)的命令重定向输出或输入时，Claude Code 会检查重定向目标：

* **输出重定向**：对 `> file`、`>> file` 或 `2> file`，检查覆盖你的 `Edit` allow 与 deny 规则、[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)以及[工作目录](#working-directories)。`Bash(git commit *)` 这样的规则允许的是该命令，不是目标。以 `~` 开头或含 glob 字符的目标需要你的批准。
* **输入重定向**：对 `< file`，检查覆盖你的 `Read` allow 与 deny 规则以及工作目录。工作目录之外的目标需要你的批准，除非有 allow 规则覆盖它。含 glob 模式的目标，或同一命令中跟在 `cd` 之后的相对路径，即使有 allow 规则覆盖，也需要你的批准。Claude Code 从 v2.1.257 起检查输入目标。

背后没有文件的目标不检查：`/dev/null`、文件描述符形式（如 `2>&1` 和 `<&3`），以及 here-doc 和 here-string。

Claude Code 还会检查 `tee` 命令写入的文件，包括在 `make | tee build.log` 这样的管道中。检查覆盖你的 `Edit` allow 与 deny 规则、[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)以及[工作目录](#working-directories)。`Bash(tee *)` 这样的 allow 规则不覆盖工作目录之外的目标。Claude Code 从 v2.1.269 起检查 `tee` 目标。

### PowerShell

PowerShell 权限规则与 [Bash 规则](#wildcard-patterns)形状相同，裸 `PowerShell` 或 `PowerShell(*)` 匹配所有命令。下面这份配置允许 `Get-ChildItem` 和 `git commit` 命令，同时阻止 `Remove-Item`：

```json
{
  "permissions": {
    "allow": [
      "PowerShell(Get-ChildItem *)",
      "PowerShell(git commit *)"
    ],
    "deny": [
      "PowerShell(Remove-Item *)"
    ]
  }
}
```

常见别名在匹配前会被规范化。为 cmdlet 名写的规则也匹配这些别名，因此 `PowerShell(Get-ChildItem *)` 还匹配 `gci`、`ls` 和 `dir`。匹配不区分大小写。

Claude Code 解析 PowerShell AST，并独立检查复合命令中的每条命令。管道运算符 `|`、语句分隔符 `;`，以及在 PowerShell 7+ 上的链运算符 `&&` 和 `||`，会把复合命令拆成子命令。复合命令要在不提示的情况下运行，每个子命令都必须被允许，例如匹配 allow 规则。

### Read 与 Edit

要阻止 Claude 的文件工具读取某个文件或目录，请为其路径添加一条 `Read` deny 规则，例如 `Read(./.env)` 或 `Read(./secrets/**)`；[排除敏感文件](https://code.claude.com/docs/en/settings-reference.md#exclude-sensitive-files)给出了可直接粘贴的示例。如果你的项目有 `.claudeignore` 文件，它不会生效，请把其中的条目移入 `Read` deny 规则。

#### `Read` 与 `Edit` 规则覆盖什么

`Edit` 规则适用于所有编辑文件的内置工具。Claude 会尽力把 `Read(path)` deny 规则应用到所有读取文件的内置工具，如 Grep 和 Glob。它也会同样尝试把 `Read(path)` deny 规则应用到提示词中的 `@file` 提及，以及已连接的 [IDE](https://code.claude.com/docs/en/vs-code.md#the-built-in-ide-mcp-server) 与 Claude 共享的选区与打开文件上下文。

`Read(path)` deny 规则也适用于你粘贴到提示词中的图片路径，以及你 @ 提及的目录：

* **图片路径**：当你在终端中把图片路径粘贴到提示词，或把图片文件拖入提示词，且规则匹配该路径时，Claude Code 不会附上该图片。如果这次粘贴不包含其他图片，该路径会以文本形式留在提示词中。
* **目录**：[Claude 收到的列表](https://code.claude.com/docs/en/common-workflows.md#reference-files-and-directories)会省略规则匹配的文件名和目录名。

Claude Code 从 v2.1.290 起检查粘贴的图片路径和目录列表。

`Read` deny 规则还会在同一路径上阻止 [Edit 与 Write 工具](https://code.claude.com/docs/en/errors.md#file-is-covered-by-a-read-deny-rule)，包括在那里创建新文件。NotebookEdit 不在覆盖范围内，因此对于不允许任何工具改动的路径，请再添加一条 `Edit` deny 规则。对 Write 工具而言，该检查需要 Claude Code v2.1.228 或更高版本。

> [!WARNING]
>
> Read 和 Edit deny 规则适用于 Claude 的内置文件工具。在 Claude Code [能够分析](#read-only-commands)的 Bash 命令中，它们也适用于[重定向](#redirections)目标和它能识别的文件命令，如 `cat`、`head`、`tail`、`sed` 和 `tee`。
>
> 在 Bash 中，有些命令仍可以读取或改动被拒绝的文件。例如：
>
> * 不指名文件就读文件的命令，例如在存放该文件的目录中运行 `grep -r pattern .`
> * 间接读写文件的子进程，例如自己打开文件的 Python 或 Node 脚本
>
> 要给沙箱中的 shell 命令加上操作系统层面的限制，请[启用沙箱](https://code.claude.com/docs/en/sandboxing.md)并[关闭非沙箱重试](https://code.claude.com/docs/en/sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode)。

#### `Write(path)`、`Glob(path)` 与 `Grep(path)` 规则不匹配

Claude Code 用 `Edit(path)` 和 `Read(path)` 规则检查文件权限。它接受下列工具中路径不为 `*` 的规则，但不会拿它匹配读取、搜索或编辑。`Grep(docs/**)` deny 规则不会阻止 Grep 搜索 `docs`。请改为写 `Edit` 或 `Read` 规则：

* **`Write`、`NotebookEdit` 或旧版 `MultiEdit`**：用 `Edit(docs/**)` 代替 `Write(docs/**)`。
* **`Glob` 或 `Grep`**：用 `Read(docs/**)` 代替 `Grep(docs/**)`。作为 ask 规则时，Claude 在匹配路径上调用 Grep 或 Glob 会触发 `Read(docs/**)` 提示，但对上层工作目录的搜索返回匹配文件时不会提示。

要匹配这些工具中某一个的所有用法而不论路径，请[只写工具名](#match-all-uses-of-a-tool)。

#### 路径模式如何匹配

Read 和 Edit 规则都使用 [gitignore](https://git-scm.com/docs/gitignore) 模式语法，共有四种不同的模式类型：

| 模式 | 含义 | 示例 | 匹配 |
| - | - | - | - |
| `//path` | 从文件系统根目录起的绝对路径 | `Read(//Users/alice/secrets/**)` | `/Users/alice/secrets/**` |
| `~/path` | 从主目录起的路径 | `Read(~/Documents/*.pdf)` | `/Users/alice/Documents/*.pdf` |
| `/path` | 相对于设置来源的路径 | `Edit(/src/**/*.ts)` | 项目设置中的 `<primary working directory>/src/**/*.ts` |
| `path` 或 `./path` | 相对于当前目录的路径 | `Read(*.env)` | `<cwd>/*.env` |

> [!WARNING]
>
> 像 `/Users/alice/file` 这样的模式不是绝对路径。单个前导斜杠锚定在设置来源，而不是文件系统根目录。绝对路径请使用 `//Users/alice/file`。

##### 模式锚定在哪里

`/path` 模式锚定在定义它的设置来源所关联的目录，因此同一条规则放在不同位置会匹配不同位置：

| 规则定义于 | `/path` 解析为 |
| :- | :- |
| 位于 `.claude/settings.json` 的项目设置 | `<primary working directory>/path` |
| 位于 `.claude/settings.local.json` 的本地设置 | `<primary working directory>/path` |
| 位于 `~/.claude/settings.json` 的用户设置 | `~/.claude/path` |
| 用 `--settings <file>` 传入的文件 | `<directory of file>/path` |
| CLI 标志或会话规则 | `<primary working directory>/path` |

你通过 `/permissions` 添加的规则，按其保存到的设置文件对应表中那一行。

本地设置中的规则锚定在会话的[主工作目录](#working-directories)，而不是 Claude Code [存放该文件](#permission-system)的仓库根目录。在仓库根目录启动的会话中，这两个目录相同；在 [worktree](https://code.claude.com/docs/en/worktrees.md) 会话中，像 `Edit(/src/**)` 这样的共享规则匹配该 worktree 自己的 `src/` 目录。

用户设置中像 `Read(/secrets/**)` 这样的 deny 规则阻止的是 `~/.claude/secrets/**`，而不是你项目里的 `secrets` 目录。要在用户设置中写一条适用于每个项目内部的规则，请改用 `//` 绝对路径或 `~/` 主目录相对路径。

在 Windows 上，路径在匹配前会规范化为 POSIX 形式。`C:\Users\alice` 变成 `/c/Users/alice`，因此用 `//c/**/.env` 匹配该驱动器上任意位置的 `.env` 文件。要跨所有驱动器匹配，请用 `//**/.env`。

示例：

* `Edit(/docs/**)`：编辑 `<primary working directory>/docs/` 中的内容，而不是 `/docs/` 或 `<primary working directory>/.claude/docs/`
* `Read(~/.zshrc)`：读取你主目录中的 `.zshrc`
* `Edit(//tmp/scratch.txt)`：编辑绝对路径 `/tmp/scratch.txt`
* `Read(src/**)`：作为 allow 规则时，只读取 `<current-directory>/src/` 中的内容；作为 deny 或 ask 规则时，匹配当前目录下任意深度的 `src` 目录

##### 模式匹配多深

规则只匹配其锚点之下的文件；在这个界限之内，匹配深度取决于模式形状，对于单段目录模式还取决于规则类型，下面分别说明。裸文件名遵循 gitignore 语义，可在任意深度匹配，因此 `Read(.env)` 与 `Read(**/.env)` 等价：

| deny 规则 | 阻止 | 不阻止 |
| - | - | - |
| `Read(.env)` 或 `Read(**/.env)` | 当前目录及其下的任何 `.env` | 父目录或其他项目中的 `.env` |
| `Read(//**/.env)` | 文件系统上任何位置的 `.env` | 无；该规则锚定在文件系统根目录 |

像 `src/**` 这样只有一个目录段的相对模式，按规则类型在不同深度匹配：

* **allow 规则**：`Edit(src/**)` 只匹配 `<cwd>/src` 及其下的文件。要允许任意深度的某个目录名，请写 `Edit(**/src/**)`。
* **deny 和 ask 规则**：`Read(secrets/**)` 匹配当前目录下任意深度名为 `secrets` 的目录，因此该规则也适用于嵌套的副本。

其他每种模式形状在所有规则类型中都按同样深度匹配：`Edit(/src/**)` 和 `Edit(src/components/**)` 只在锚定位置匹配，而 `Edit(**/src/**)` 可在任意深度匹配。

下面的示例把一个含顶层 `src/` 目录、并在 `vendor/` 下有一个嵌套副本的项目，与各种模式形状逐一对照：

```text
<current-directory>/
├── src/
│   └── app.ts
└── vendor/
    └── pkg/
        └── src/
            └── lib.js
```

| 规则 | 匹配 `src/app.ts` | 匹配 `vendor/pkg/src/lib.js` |
| :- | :- | :- |
| 作为 allow 规则的 `Edit(src/**)` | 是 | 否 |
| 作为 deny 或 ask 规则的 `Edit(src/**)` | 是 | 是 |
| 任意规则类型中的 `Edit(/src/**)` | 是 | 否 |
| 任意规则类型中的 `Edit(**/src/**)` | 是 | 是 |

> [!NOTE]
>
> 在 gitignore 模式中，`*` 在单个路径段内匹配，可以出现在模式的任意位置，而 `**` 跨目录匹配。

#### 特殊字符与 `!` 取反

Claude Code 会把你写的路径当作 gitignore 模式来读：

* **括号**：`Edit(./Finance (2024)/**)` 按字面匹配 `Finance (2024)` 文件夹。
* **不可用的模式**：路径不能用作 gitignore 模式的 allow 规则不会批准任何东西。

以 `!` 开头的 deny 或 ask 模式是 gitignore 取反。它会把它匹配的路径从排在它之前的 `path` 或 `./path` 规则中切出来。在同一个设置文件的 `deny` 列表中，`Read(*.env)` 后面跟 `Read(!sample.env)`，会阻止任意深度文件名以 `.env` 结尾的所有文件，但名为 `sample.env` 的文件除外。排在首位的 `!` 规则切不出任何东西。

切出只作用于同一来源的规则。项目设置或 `--disallowedTools` 中的 `Read(!.env)`，不会取消托管设置或任何其他设置文件中的 `Read(./.env)` deny。

有两条限制会缩小 `!` 模式能切出的范围：

* 即使 `/`、`~/` 或 `//` 跟在 `!` 之后，Claude Code 也把 `!` 模式读作相对于当前目录，因此该模式无法触及以这些前缀锚定的规则。`Read(!~/notes/public/**)` 从 `Read(~/notes/**)` 中切不出任何东西。
* 切出无法重新打开被某条规则整体阻止的目录内的文件。同时有 `Read(secrets/**)` 和 `Read(!secrets/public/**)` 时，Claude Code 仍会阻止 `secrets/public` 以及 `secrets` 的其余部分。

#### 符号链接

当 Claude 请求的文件路径经过符号链接时，权限检查覆盖两条路径：Claude 请求的路径，以及它解析到的文件。这适用于 macOS、Linux 和 Windows 上的符号链接，以及 Windows 上的目录联接（junction）。

##### 规则如何匹配符号链接路径

allow 和 deny 规则对请求路径与其解析到的文件区别对待：

* **allow 规则**：只有请求路径和它解析到的文件都匹配时才生效。通过允许目录内指向其外部的符号链接进行读取，不匹配该规则。
* **deny 规则**：只要请求路径或它解析到的文件之一匹配就生效。指向被拒绝文件的符号链接本身也被拒绝。例如，允许 `Read(./project/**)` 并拒绝 `Read(~/.ssh/**)` 时，`./project/key` 处指向 `~/.ssh/id_rsa` 的符号链接会被阻止：目标未通过 allow 规则，且匹配 deny 规则。

在 macOS 和 Linux 上，通过符号链接目录、以 `//`、`~/` 或 `/` 模式写出的 deny 或 ask 规则，也适用于该目录的真实位置。例如在 macOS 上，`/etc` 解析为 `/private/etc`，因此 `Read(//etc/**)` 也会阻止 `/private/etc/hosts`。在 v2.1.268 之前，通过符号链接目录写出的 deny 或 ask 规则不适用于以真实位置给出的路径。

Grep 和 Glob 搜索 `path` 参数解析到的目录。Claude Code 会对该目录应用 `Read` deny 规则。

##### 通过符号链接的附件

`Read` deny 规则也覆盖下列附件，对每一项都按指名的路径或它解析到的文件匹配。规则匹配时，Claude Code 会把该附件留在对话之外：

* **`@` 提及**：你在提示词中提到的文件或目录。被拒绝的文件不会在对话中留下任何内容，[目录的列表](#read-and-edit)会省略规则覆盖的名称。
* **粘贴的图片**：你在终端中把其路径粘贴到提示词或拖入提示词的图片
* **变更的文件**：Claude Code 在文件于磁盘上变化后重新读取的文件
* **IDE 上下文**：已连接的 IDE 与终端会话共享的选区与打开文件上下文

在开启 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 时，或在 [`--restricted`](https://code.claude.com/docs/en/cli-reference#cli-flags) 会话中，如果这些附件来自该设置或标志拒绝 Claude 读取文件的那个路径，它们也会被留在对话之外。

如果你 `@` 提及的文件位置出现了下面这一行，说明 Claude Code 无法确定该路径通向哪里，例如因为它的符号链接构成了环：

```text
Referenced <path> (not read: could not be examined)
```

Claude 会被告知改用文件工具读取该路径；当 Claude Code 只是检查该路径时超时，这样做可以成功。

当该路径的符号链接无法解析时，那次读取也会被[拒绝](https://code.claude.com/docs/en/errors.md#refusing-after-a-symlink-changed)，所以请在磁盘上修复链接，或用一个能解析的路径 `@` 提及该文件。

##### 通过符号链接的写入

如果 Claude 请求编辑或写入的路径本身就是符号链接，Edit 和 Write 工具会[拒绝写入并把 Claude 指向链接的目标](https://code.claude.com/docs/en/errors.md#refusing-after-a-symlink-changed)。

当通向文件的某个目录是符号链接，或由 Bash、PowerShell 命令执行写入时，写入仍可能穿过符号链接。对这些写入，结果取决于写入解析到的文件相对于[工作目录](#working-directories)和[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)的位置：

* **解析到工作目录之外**：当请求路径在你的工作目录内、而它解析到的文件不在时，该写入在 [`acceptEdits` 模式](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode)下不会被自动批准。在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，除非有 allow 规则批准该写入，否则会提示你，而不是由分类器决定。提示中会写明该写入解析到的路径。
* **解析到请求路径未指名的受保护路径**：[受保护路径表](https://code.claude.com/docs/en/permission-modes.md#protected-paths)给出了各权限模式下的结果，区别在于表中把写入交给分类器的地方，这里会改为提示你。

##### 无法解析或会变化的路径

当 Claude Code 无法确定某条路径在磁盘上通向哪里时（例如其上的符号链接构成了环），Read、Edit 和 Write 工具会[拒绝该操作](https://code.claude.com/docs/en/errors.md#refusing-after-a-symlink-changed)。

当工具随后打开已批准的文件时，它会[确认该路径仍解析到权限检查批准的位置](https://code.claude.com/docs/en/errors.md#refusing-after-a-symlink-changed)。

#### 网络路径

当 Claude 的文件读取工具（如 Read、Grep 和 Glob）从网络路径读取时，该读取有自己单独的权限检查。网络路径是能够到达另一台计算机的路径：在 Windows 上，是 `\\server\share\file` 这样的 UNC 路径；在 macOS 和 Linux 上，是 `/net/fileserver/notes.txt` 这样的 `/net` 自动挂载路径。查找这类路径可能联系它指定的主机，而在 Windows 上，这种联系可能把你的凭据发送给该主机。Shell 命令有自己的检查：在手动模式下，参数中包含 UNC 路径的只读 Bash 或 PowerShell 命令[在 Windows 上仍会提示](#read-only-commands)。

在 Claude Code v2.1.292 及更高版本中，下列每一项都会让提示保留：

* **allow 规则**：规则不会预先批准该读取，包括针对整个工具的规则，如 `Read`
* **PreToolUse hook**：返回 `"allow"` 的 [hook](#extend-permissions-with-hooks) 不会跳过该提示
* **自动模式**：提示会来到你这里，[分类器](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)不决定该读取

在 `dontAsk` 模式下，Claude Code 会拒绝该读取而不是提示。在 `bypassPermissions` 模式下，以及在可使用[绕过权限](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)的计划模式交互式终端会话中，该读取可以不经此提示运行。

要在没有此提示的情况下读取网络共享上的文件，请先为该共享指定本地路径：

* **Windows**：把共享映射到盘符，并在启动 Claude Code 时用 `--add-dir` 传入该盘符，如[工作目录](#working-directories)所述。对于映射到 `Z:` 的共享，在 PowerShell 中运行 `claude --add-dir Z:\`。
* **macOS 和 Linux**：把共享挂载到本地路径，例如 `/mnt` 或 `/Volumes` 下的某个目录，并从那里读取文件，如[工作目录是网络路径](https://code.claude.com/docs/en/errors.md#working-directory-is-a-network-path)所述

### WebFetch

WebFetch 规则使用 `domain:` 前缀，并针对所请求 URL 的主机名进行匹配。匹配不区分大小写，支持 `*` 通配符，并会去掉规则和主机名末尾的 `.`，因此 `example.com.` 和 `example.com` 被视为相同。

* `WebFetch(domain:example.com)` 只匹配到 `example.com` 的请求。要同时覆盖 `api.example.com` 这样的子域名，请添加一条 `WebFetch(domain:*.example.com)` 规则
* `WebFetch(domain:*.example.com)` 匹配任意深度的任何子域名，如 `api.example.com` 或 `a.b.example.com`，但不匹配 `example.com` 本身
* `WebFetch(domain:*)` 匹配每个域名。它与裸 `WebFetch` 规则不同；见[允许或拒绝所有抓取](#allow-or-deny-every-fetch)

在开头 `*.` 或裸 `*` 以外的任何位置，通配符只匹配两个点之间的文本。`WebFetch(domain:example.*)` 匹配 `example.org`，其中 `*` 变成 `org`，但不匹配 `example.evil.com`，因为那里 `*` 必须变成 `evil.com` 并跨越一个点。这样可以防止结尾通配符匹配攻击者能够注册的域名。

`WebFetch` 规则中的通配符需要 Claude Code v2.1.172 或更高版本才能匹配抓取。

#### 允许或拒绝所有抓取

裸 `WebFetch` 规则就是不带 `domain:` 部分的工具名，例如 `"deny": ["WebFetch"]`。它和 `WebFetch(domain:*)` 都覆盖所有 URL，但 Claude Code 应用它们的方式不同，而且只有 `domain:` 形式还会把其域名加入沙箱的[允许或拒绝域名列表](https://code.claude.com/docs/en/sandboxing.md#network-isolation)。那一节列出了沙箱认可的通配符形式，以及添加裸 `*` 的版本。

下表每行展示一条规则在 `allow` 列表和 `deny` 列表中的作用：

| 规则 | 在 `allow` 中 | 在 `deny` 中 |
| :- | :- | :- |
| `WebFetch` | Claude 不经提示即可抓取。不改变沙箱中的命令能访问哪些主机。 | Claude Code 移除 `WebFetch` 工具，Claude 完全无法抓取。不改变沙箱中的命令能访问哪些主机。 |
| `WebFetch(domain:*)` | Claude 不经提示即可抓取，且沙箱中的命令能访问任何主机。 | Claude Code 保留该工具但拒绝每次抓取，且沙箱中的命令无法访问任何主机。 |

这两种形式在读取 [artifact](https://code.claude.com/docs/en/artifacts.md)（Artifact 工具发布在 claude.ai 上的页面）时也不同。裸 `WebFetch` deny 或 ask 规则不适用于 Artifact 工具的读取。覆盖 `claude.ai` 或 `*.claudeusercontent.com` 内容主机的 `domain:` 规则（如 `WebFetch(domain:claude.ai)` 或 `WebFetch(domain:*)`）会拒绝每次读取，或在其之前提示。

规则阻止读取时，拒绝信息会指明该规则。在 v2.1.268 之前，裸 `WebFetch` deny 规则会阻止每次 artifact 读取，裸 ask 规则则在每次读取前提示。

要让 Claude 自由抓取，同时保持沙箱允许列表不变，请使用裸形式。下面这份 `settings.json` 就是这样做的：

```json
{
  "permissions": {
    "allow": ["WebFetch"]
  }
}
```

当你让 Claude 抓取页面时，它会不经提示直接抓取。当你让它在沙箱中针对允许列表之外的主机运行[沙箱化](https://code.claude.com/docs/en/sandboxing.md)的 `curl` 时，Claude Code 仍会为该主机提示你，因为裸规则没有把该主机加入允许列表。

在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，Claude 改为在命令的[按命令允许域名](https://code.claude.com/docs/en/sandboxing.md#per-command-allowed-domains-in-auto-mode)中写明该主机，交给分类器审查。

### MCP

要匹配 MCP 服务器的每个工具，请写 `mcp__<server>__*`。要匹配一个工具，请写它的完整名称 `mcp__<server>__<tool>`。

* `mcp__puppeteer` 匹配 `puppeteer` 服务器提供的任何工具
* `mcp__puppeteer__*` 使用通配符语法，也匹配 `puppeteer` 服务器的所有工具
* `mcp__puppeteer__puppeteer_navigate` 匹配 `puppeteer` 服务器提供的 `puppeteer_navigate` 工具

为 MCP 工具写 allow 规则时不要带[限定符](#use-specifiers-for-fine-grained-control)，[权限更新](https://code.claude.com/docs/en/hooks.md#permission-update-entries)把限定符称为 `ruleContent`。如果你加上一个限定符来只允许某个工具的部分调用，该规则不会匹配任何调用。要改为阻止部分调用，见[按输入参数匹配](#match-by-input-parameter)。

对于 `<server>`，请按该服务器工具名中出现的方式写服务器名。下面的示例展示了特殊字符名称、插件提供的服务器，以及含 `__` 或以 `_` 结尾的名称应写的规则：

* **含 `.` 或空格等字符的名称**：这些字符会变成 `_`，因此对于你配置为 `my.server` 的服务器，请写 `mcp__my_server__*`
* **插件提供的服务器**：`<server>` 采用[插件作用域形式](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)，因此对于名为 `my-plugin` 的插件中的 `database-tools` 服务器，请写 `mcp__plugin_my-plugin_database-tools__*`
* **含 `__` 或以 `_` 结尾的 `<server>`**：请写通配符形式 `mcp__<server>__*`，带上完整名称。对于名为 `reports__v2` 的服务器，请写 `mcp__reports__v2__*`。作为 allow 规则，裸 `mcp__reports__v2` 和更短的 `mcp__reports` 不匹配它的工具，因为 Claude Code 把两者都读作针对名为 `reports` 的服务器的规则。

  不过作为 deny 或 ask 规则，这两个名称各自也会覆盖 `reports__v2` 服务器的每个工具。要只覆盖名为 `reports` 的服务器，请按 `mcp__reports__<tool>` 形式为每个工具写一条规则，或重命名其中一个服务器。

如果你的组织把某个 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#organization-controls-on-connector-tools)工具设置为 `ask`，且该设置在你的会话中传达给了 Claude Code，那么针对该工具的 allow 规则不会生效。Claude 每次调用该工具时，Claude Code 都会提示，即使在 `auto` 和 `bypassPermissions` 模式下也是如此。在 `dontAsk` 模式下，或无人能应答提示的 `-p` 运行中，Claude Code 会改为拒绝该调用。

Claude Code 自己抓取的连接器工具显示为 `mcp__claude_ai_<server>__<tool>`。

在 Claude Desktop 应用的 [Cowork](https://claude.com/docs/cowork/overview) 会话中，Claude 通过 Cowork 的 `mcp__workspace__bash` 工具而不是内置 `Bash` 工具运行 shell 命令，Cowork 同样为网页抓取提供 `mcp__workspace__web_fetch`。Claude Code 也会把指名整个 `Bash` 或 `WebFetch` 工具的 deny 规则应用到这些 Cowork 工具，因此托管的 `Bash` deny 规则会阻止 Claude 在 Cowork 中运行 shell 命令。Claude Code 阻止这类调用时，消息会指明 Cowork 工具：`Permission to use mcp__workspace__bash has been denied.`。allow 规则不会沿用：Claude Code 从不把 `Bash` allow 规则应用到 `mcp__workspace__bash`。

### Agent（子代理）

用 `Agent(AgentName)` 规则控制 Claude 可以使用哪些[子代理](https://code.claude.com/docs/en/sub-agents.md)：

* `Agent(Explore)` 匹配 Explore 子代理
* `Agent(Plan)` 匹配 Plan 子代理
* `Agent(my-custom-agent)` 匹配名为 `my-custom-agent` 的自定义子代理

把这些规则加到设置的 `deny` 数组，或使用 `--disallowedTools` CLI 标志来禁用特定 agent。要禁用 Explore agent：

```json
{
  "permissions": {
    "deny": ["Agent(Explore)"]
  }
}
```

### Cd

`Cd` 规则控制 [`/cd` 命令](https://code.claude.com/docs/en/commands)可以把会话移动到哪些目录。`Cd` 不是模型可调用的工具：Claude 无法调用它，规则只在你亲自运行 `/cd` 时生效。

裸 `Cd` deny 规则会完全禁用 `/cd`。`Cd(<path-pattern>)` deny 规则会阻止匹配的目标。deny 规则会检查目标的每种写法，包括它解析途中经过的每一跳符号链接，因此为某条路径写的规则也会阻止解析到它的目标。

添加任何 `Cd` allow 规则都会把 `/cd` 切换为允许列表模式：解析后的目标目录必须匹配你的某条 allow 规则，否则 `/cd` 会拒绝。未配置任何 `Cd` 规则时，`/cd` 保持默认行为，并提示你信任不熟悉的目录。

路径模式沿用 [Read 和 Edit 规则](#read-and-edit)中的 `//`、`~/` 和 `/` 锚点，但匹配的是整个目录路径，而不是 gitignore 风格。`*` 恰好匹配一个路径段，`**` 跨段匹配。结尾的 `/**` 也匹配它所命名的根目录。

| 规则 | 匹配 | 不匹配 |
| - | - | - |
| `Cd(~/code/*)` | `~/code/app` | `~/code/app/src`、`~/code` |
| `Cd(~/code/**)` | `~/code` 及其下任何目录 | `~/code` 之外的目录 |
| `Cd(**/node_modules)` | 当前目录下任意深度的任何 `node_modules` 目录 | `node_modules/pkg` |

## 用 hook 扩展权限

[Claude Code hook](https://code.claude.com/docs/en/hooks-guide.md) 让你注册在运行时评估权限的自定义 shell 命令。PreToolUse hook 在权限提示之前运行。hook 的输出可以拒绝工具调用、强制提示，或跳过提示让调用继续。`EndConversation` 调用会跳过 PreToolUse hook。

### 规则、hook 与 mod 之间的优先级

PreToolUse hook 的决定不会绕过权限规则。无论 PreToolUse hook 返回什么，Claude Code 都会评估 deny 和 ask 规则：匹配的 deny 规则会阻止该调用，匹配的 ask 规则仍会提示，即使 hook 返回了 `"allow"` 或 `"ask"`。这保持了[管理权限](#manage-permissions)中所述的 deny 优先，包括托管设置中设置的 deny 规则。

该优先级涵盖设置文件中和插件 `hooks/hooks.json` 中的 hook。你安装的、处理 [`tool.check`](https://code.claude.com/docs/en/plugins/mods/events#approve-or-refuse-a-tool-call-before-the-user-is-asked) 事件的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 在 `PreToolUse` hook 运行之后作答。在以下情况下，[内置防护](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)默认加载：有[托管设置](https://code.claude.com/docs/en/settings.md#check-what-your-organization-enforces)或 [`managed-mcp.json` 文件](https://code.claude.com/docs/en/managed-mcp#deploy-managed-mcp-json)，或以 Team 或 Enterprise 的 [`/login`](https://code.claude.com/docs/en/authentication#authentication-precedence) 作为会话凭据。当 Claude 的调用被一个并非[你组织的](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods) mod 批准时，下列结果默认成立：

* 被 deny 规则拒绝的调用保持被拒绝。
* 本会触发 ask 规则提示的调用仍会提示你。
* 本会触发 `PreToolUse` hook 或 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 提示的调用仍会提示你。
* 被 `PreToolUse` hook 阻止的调用保持被阻止，无论该 hook 来自哪个设置文件。
* 本会询问你的 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 Agent SDK [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input#handle-tool-approval-requests)的调用，仍会交给该工具或回调。

你的设置可能既没有托管设置，也没有 `managed-mcp.json` 文件，也没有以 Team 或 Enterprise `/login` 作为会话凭据。在这种设置下，mod 可以批准被 `PreToolUse` hook 阻止的调用，以及某些被 deny 规则拒绝的调用。以 API key 或长期 [`CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 运行的会话则没有使用该登录，即使该登录已保存。

在这种设置下，mod 批准的调用可以跳过 ask 规则、`PreToolUse` hook 或 `permissions.blockReadsOutsideWorkingDirectories` 产生的提示。它也可以跳过你的 `--permission-prompt-tool` 或 `canUseTool` 回调。在这种设置下，自动模式、计划模式和 `dontAsk` 模式各自还会带来一个额外结果：

* **[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)**：mod 批准的调用可以不经分类器检查就运行。
* **[计划模式](#hook-approvals-in-plan-mode)**：mod 无法批准非只读的调用，例如文件编辑或会写入的 shell 命令。
* **[`dontAsk` 模式](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)**：mod 可以批准仅因该模式才会被拒绝的调用。

见[判断是否信任某个 mod](https://code.claude.com/docs/en/plugins/mods/overview.md#decide-whether-to-trust-a-mod)，如果你部署托管设置，见[为组织管理 mod](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default)。

不要依赖权限规则去阻止 [mod 自己发起的工具调用](https://code.claude.com/docs/en/plugins/mods/reference.md#mods-api-methods)。

对于[需要用户交互的工具](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)，如 `AskUserQuestion` 或标记为 `requiresUserInteraction` 的 MCP 工具，mod 的 `tool.check` 批准不会跳过提示。需要 Claude Code v2.1.292 或更高版本。标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具在 hook 返回 `"allow"` 时也仍会提示，从[网络路径](#network-paths)的读取也一样，[你组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)的连接器工具在该设置传达给 Claude Code 的会话中也是如此。

阻止型 hook 也优先于 allow 规则。退出码为 2 的 hook 会在权限规则求值之前停止工具调用，因此即使 allow 规则原本会让该调用继续，阻止也会生效。要让所有 Bash 命令不经提示运行，只阻止你想阻止的少数几条，请把 `"Bash"` 加入允许列表，并注册一个拒绝那些特定命令的 PreToolUse hook。可改编的 hook 脚本见[阻止对受保护文件的编辑](https://code.claude.com/docs/en/hooks-guide.md#block-edits-to-protected-files)。

### 计划模式下的 hook 批准

在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，除 `ExitPlanMode` 之外，你的 `PreToolUse` hook 的 `"allow"` 对文件编辑或其他非只读调用没有效果。你会得到没有 hook 时该调用本会得到的同样提示、阻止或批准，而 Claude Code 仍会应用该 hook 返回的任何 `updatedInput`。如果该 hook 对 [`ExitPlanMode`](https://code.claude.com/docs/en/hooks#allow-with-updatedinput) 回答 `"allow"` 和 `updatedInput`，该工具仍会不经提示运行。

在计划模式下，处理 `tool.check` 的 mod 也无法批准文件编辑或其他非只读调用，不过它仍可以阻止这类调用。要解除对 hook 和 mod 批准的这一限制，请[批准计划](https://code.claude.com/docs/en/permission-modes.md#review-and-approve-a-plan)或切换到其他权限模式。

## 工作目录

默认情况下，Claude 可以访问你启动它时所在目录中的文件。该目录就是会话的主工作目录，直到你用 [`/cd`](#move-the-session-to-another-directory) 移动会话。你可以扩展这一访问范围：

* **启动时**：使用 `--add-dir <path>` CLI 参数
* **会话期间**：使用 `/add-dir` 命令
* **持久配置**：添加到[设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)中的 `additionalDirectories`

附加目录中的文件遵循与原始工作目录相同的权限规则：它们不经提示即可读取，[网络路径](#network-paths)检查除外，文件编辑权限则遵循当前权限模式。

你不能把大多数[网络路径](https://code.claude.com/docs/en/errors.md#working-directory-is-a-network-path)（如 UNC 共享 `\\server\share`）添加为工作目录，因为查找这类路径可能联系它指定的主机。在 Windows 上，请改为把共享映射到盘符，并在启动时用 `--add-dir` 传入该盘符。

> [!NOTE]
>
> 如果你在交互式终端会话中用 `claude --add-dir` 或 `/add-dir` 添加一个你的[工作区信任](#project-allow-rules-and-workspace-trust)未覆盖的文件夹，Claude Code 会先要求你信任它。需要 Claude Code v2.1.326 或更高版本。

在 macOS 的后台会话中，当 Claude 需要在 `~/Desktop`、`~/Documents` 和 `~/Downloads` 等受保护文件夹读写文件时，会话宿主会单独于你的终端请求访问这些文件夹；如果那里的读取失败并提示 `Operation not permitted`，见[如何给后台会话授予文件夹访问权限](https://code.claude.com/docs/en/agent-view.md#background-sessions-can’t-read-desktop-documents-or-downloads-on-macos)。

### 阻止工作目录之外的文件工具读写

要让 Claude 的文件工具在每种权限模式（包括 `bypassPermissions`）下都拒绝工作目录之外的路径，请把下列一个或两个键设为 `true`：

* **[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)**：文件工具拒绝在那里读取，Claude Code 自己需要的文件除外。在自动模式下，Claude 第一次[在工作目录之外读取](https://code.claude.com/docs/en/permission-modes.md#first-read-outside-the-working-directories)时，Claude Code 可以提议开启该设置。
* **[`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories)**：`Write`、`Edit` 和 `NotebookEdit` 工具拒绝在那里写入，Claude Code 自己的某些文件（如计划文件）除外。该键不限制 shell 命令、MCP 工具或 hook 运行的程序，因此请用[沙箱](https://code.claude.com/docs/en/sandboxing.md)限制 shell 命令的写入位置。需要 Claude Code v2.1.314 或更高版本。

要在任一键为 `true` 时仍让某个外部目录可达，请[把它添加为工作目录](https://code.claude.com/docs/en/settings-reference.md#let-one-directory-through-the-read-or-write-block)。

### 把会话移动到另一个目录

要把会话移动到另一个主工作目录（而不是在当前目录旁边[添加目录](#working-directories)），请运行 `/cd <path>`。Claude Code 会保留对话，加载新目录的 `CLAUDE.md`，如果你之前没在该目录工作过，还会提示你[信任工作区](#project-allow-rules-and-workspace-trust)。之后，当你从新目录运行 `--resume` 时，Claude Code 能[找到移动后的会话](https://code.claude.com/docs/en/sessions.md#where-the-session-picker-looks)。

你一移动，Claude Code 就会应用新目录的项目配置：

* 它的项目设置，包括其中的权限规则和 [hook](https://code.claude.com/docs/en/hooks.md)
* 它的 [`.mcp.json` 服务器](https://code.claude.com/docs/en/mcp#project-scope)，遵循与启动时相同的[服务器批准](https://code.claude.com/docs/en/mcp.md#project-server-approvals-and-workspace-trust)，以及你在其中注册的[本地作用域](https://code.claude.com/docs/en/mcp.md#local-scope) MCP 服务器
* 其设置启用的[插件](https://code.claude.com/docs/en/plugins/overview.md)、它的[技能](https://code.claude.com/docs/en/skills.md#discovery-from-parent-and-nested-directories)和它的[子代理](https://code.claude.com/docs/en/sub-agents.md)
* 它的 [`env`](https://code.claude.com/docs/en/settings-reference#env) 值，叠加在前一目录设置带来的环境变量之上，后者继续生效

Claude Code 还会断开前一目录的项目和[本地作用域](https://code.claude.com/docs/en/mcp.md#local-scope) MCP 服务器，以及移动后不再启用的[插件](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)服务器。它采用新目录设置中的[附加目录](#working-directories)而不是前一目录的，并保留你用 `--add-dir` 或 `/add-dir` 添加的目录。移动所激活的 hook 收到的 [`${CLAUDE_PROJECT_DIR}`](https://code.claude.com/docs/en/hooks#reference-scripts-by-path) 仍设为会话启动时的项目根目录。

当新目录尚未被信任时，Claude Code 会在信任提示中列出该目录设置将激活的 allow 规则、附加目录、hook 和辅助命令，让你在接受前查看。如果你拒绝，会话留在原处。在 v2.1.246 之前，`/cd` 在你恢复会话之前不会应用新目录的设置、hook、MCP 服务器或技能，其信任提示也不会列出该目录设置将激活的内容。

用 [`Cd` 权限规则](#cd)限制或禁用 `/cd` 目标。

### 附加目录只授予文件访问，不授予配置

添加目录会扩展 Claude 可以读取和编辑文件的位置。它不会让该目录成为完整的配置根目录：大多数 `.claude/` 配置不会从附加目录中发现，不过有少数类型作为例外被加载。

这些例外只适用于用 `--add-dir` 标志或 `/add-dir` 命令添加的目录，包括 Agent SDK 通过该标志添加的目录。设置文件 `permissions.additionalDirectories` 中列出的目录只授予文件访问，不加载下面任何配置。

Agent SDK 在 TypeScript 中的 [`additionalDirectories`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 选项和 Python 中的 [`add_dirs`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 选项也会获得这些例外，尽管 TypeScript 选项与设置键同名。SDK 把每个条目作为 `--add-dir` 传给 Claude Code，因此这些目录的行为与通过标志添加的目录相同。来自任何通过标志添加目录的技能、命令和子代理都通过 `project` [设置来源](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#control-filesystem-settings-with-settingsources)加载，因此当你在 CLI 上用 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference) 或在 SDK 中用 `settingSources` 排除该来源时，它们不会加载，而[裸模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)会跳过其中的命令和子代理。

下列配置类型会从 `--add-dir` 目录加载：

| 配置 | 是否从 `--add-dir` 加载 |
| :- | :- |
| `.claude/skills/` 中的[技能](https://code.claude.com/docs/en/skills.md) | 是，支持热重载 |
| `.claude/commands/` 中的[命令文件](https://code.claude.com/docs/en/skills.md#where-skills-live) | 是，不支持热重载。当添加的目录与你的项目定义了同名命令时，Claude Code 运行你项目的命令 |
| `.claude/agents/` 中的[子代理](https://code.claude.com/docs/en/sub-agents.md) | 是，不支持热重载 |
| `.claude/settings.json` 和 `.claude/settings.local.json` 中的[设置](https://code.claude.com/docs/en/settings.md) | 仅 `enabledPlugins` 和 [`extraKnownMarketplaces`](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces) 键。Claude Code 何时跳过它们，见[在 `--add-dir` 目录中启用但未加载](https://code.claude.com/docs/en/plugins/loading#enabled-in-an-add-dir-directory-but-not-loaded) |
| [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 文件、`.claude/rules/` 和 `CLAUDE.local.md` | 仅在设置了 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` 时。`CLAUDE.local.md` 还需要 `local` 设置来源，该来源默认启用 |

要在会话中途从[主工作目录](#working-directories)的子目录加载技能、命令和子代理，请用该子目录的路径运行 `/add-dir`。Claude Code 会在本次会话余下时间加载它们，而不添加工作目录。这需要 Claude Code v2.1.257 或更高版本。

#### 输出样式、hook 与本地设置从哪里加载

Claude Code 从当前工作目录及其父目录、位于 `~/.claude/` 的用户目录以及托管设置中发现输出样式。Hook 和其他 `.claude/settings.json` 键从当前工作目录的 `.claude/` 文件夹加载，没有父目录回退，同时还会加载你用户目录的 `~/.claude/settings.json` 和托管设置。

`.claude/settings.local.json` 则从 git 仓库根目录加载，即使你在子目录中启动 Claude Code 也是如此，除非 Claude Code [不使用仓库根目录](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)，例如在 Windows 上。

要在项目之间共享该配置，请采用以下方法之一：

* **用户级配置**：把文件放在 `~/.claude/agents/`、`~/.claude/output-styles/` 或 `~/.claude/settings.json`，即可在每个项目中可用
* **插件**：把配置打包成[插件](https://code.claude.com/docs/en/plugins/overview.md)分发，供团队安装
* **从配置目录启动**：从包含所需 `.claude/` 配置的目录运行 Claude Code

## 权限与沙箱如何配合

权限与[沙箱](https://code.claude.com/docs/en/sandboxing.md)是互补的安全层：

* **权限**控制 Claude Code 可以使用哪些工具、可以访问哪些文件或域名。它们适用于 Bash、Read、Edit、WebFetch、MCP 和其他工具。只要还有其他工具存在，deny 或 ask 规则就不能阻止 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior)。
* **沙箱**提供操作系统层面的强制限制，约束 shell 命令的文件系统和网络访问。它适用于 Bash、PowerShell 和 [Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 工具命令及其子进程。

两者一起用可形成纵深防御，因为即使提示注入绕过了 Claude 的决策，沙箱限制仍然生效。沙箱设置和权限规则中的路径与域名会[合并进最终的沙箱配置](https://code.claude.com/docs/en/sandboxing.md#permission-rules)。

当你启用沙箱并把 [`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed) 设为 `true` 时，沙箱中的 Bash 命令不经提示运行。这即使存在裸 `Bash` ask 规则或[等价的 `Bash(*)` 形式](#match-all-uses-of-a-tool)也成立：沙箱边界替代了整个工具层面的提示。

在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，Claude Code 跳过这一替代。没有 ask 规则时，[内置只读命令](#read-only-commands)仍不经提示运行，其他任何 shell 命令在你仍在规划时走常规权限流程；Claude Code 在那里如何把关命令，见[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)。存在裸 `Bash` ask 规则时，每条 Bash 命令都会提示，包括沙箱中的只读命令，与没有沙箱时相同。

下列检查仍然生效：

* 像 `Bash(git push *)` 这类内容范围的 ask 规则仍会强制提示
* 其他沙箱中的命令也可以走常规权限流程，如[自动允许模式](https://code.claude.com/docs/en/sandboxing.md#auto-allow-mode)所述

不会在沙箱中运行的命令（如被排除的命令）照常遵循裸 `Bash` ask 规则。要改变这一行为，见[沙箱模式](https://code.claude.com/docs/en/sandboxing.md#sandbox-modes)。

## 托管设置

对于需要集中控制的组织，管理员部署托管设置，用户设置和项目设置无法覆盖它们，少数[安全敏感键](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)除外。[部署托管设置](https://code.claude.com/docs/en/managed-settings.md)说明了交付机制、托管层内部的优先级，以及[只有托管设置才能设置的键](https://code.claude.com/docs/en/managed-settings.md#managed-only-settings)。

其中有一个键 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)，它使托管设置成为权限规则的唯一设置来源。该键的条目列出了 Claude Code 随后会忽略的每个来源。

`disableBypassPermissionsMode` 通常放在托管设置中，以执行组织策略，但它在任何作用域都有效。用户可以把它设在自己的设置里，把自己锁在绕过模式之外。

## 设置优先级

默认情况下，Claude Code 会[合并](https://code.claude.com/docs/en/settings.md#lists-merge-instead-of-overriding)每个设置层级以及命令行参数中的权限规则，[等待工作区信任的 allow 规则](#project-allow-rules-and-workspace-trust)除外。要看哪条规则起决定作用，请查看[求值顺序](#manage-permissions)。

如果某个工具在任一层级被拒绝，其他任何层级都无法允许它。例如，托管设置中的 deny 不能被 `--allowedTools` 覆盖，而 `--disallowedTools` 可以在托管设置定义之外增加限制。

跨设置作用域也是如此：如果用户设置允许某项权限而项目设置拒绝它，deny 规则会阻止它。反过来也一样：用户级的 deny 会阻止项目级的 allow，因为任何作用域的 deny 规则都在 allow 规则之前求值。

这一优先级是设置文件与命令行参数之间的。deny 规则对你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 是否成立，见[用 hook 扩展权限](#extend-permissions-with-hooks)。

嵌入宿主可以通过 SDK 的 `managedSettings` 选项提供额外的托管策略，包括权限 allow 规则，除非管理员设置了 `allowManaged*Only` 锁；[向 Claude Desktop 会话交付策略](https://code.claude.com/docs/en/claude-apps-gateway#deliver-policy-to-claude-desktop-sessions)说明了嵌入方策略究竟在何时生效。

## 项目 allow 规则与工作区信任

项目 `.claude/settings.json` 中的 `permissions.allow` 规则和 `permissions.additionalDirectories` 条目会授予能力，因此只有在你接受该文件夹的[工作区信任对话框](https://code.claude.com/docs/en/security.md#additional-safeguards)之后，Claude Code 才会应用它们。对话框会列出该文件夹将授予的规则和目录，供你先查看。`deny` 和 `ask` 规则不受影响，因为它们只做限制。

Claude Code 根据你启动它的位置来记录和存储你接受的信任：

* 在仓库中，Claude Code 以 git 仓库根目录来记录信任，因此该信任覆盖整个仓库，嵌套在其中的任何 git 仓库（如子模块）除外。在 [worktree](https://code.claude.com/docs/en/worktrees.md) 中，它使用主检出的根目录，与[保存的规则](#permission-system)的处理相同。
* 在仓库之外，Claude Code 以你启动它时所在的目录来记录信任，该信任覆盖该目录的任何子目录，嵌套在其中的 git 仓库（如克隆）除外。每个被覆盖的子目录随后都算作其父目录已被信任的文件夹。
* 当你从主目录启动时，Claude Code 只为当前会话保留信任，不写入磁盘；见[附加防护措施](https://code.claude.com/docs/en/security.md#additional-safeguards)中的说明。

VS Code 扩展在启动会话前，会在标题为 `Trust this folder in Claude Code?` 的对话框中请求同样的信任。Claude Code 在交互式终端会话中显示信任对话框，但在 `claude -p` 或 SDK 会话中不显示。信任父文件夹对这些规则不算数。[信任文件夹之前会运行什么](#what-runs-before-you-trust-a-folder)说明了在每种情况下 Claude Code 仍会使用哪些仓库内容。

在启动或重启[后台会话](https://code.claude.com/docs/en/agent-view.md)之前，Claude Code 还会检查该会话所运行目录的工作区信任。如果你在尚未信任的目录中的终端里运行 `claude --bg`，信任对话框会先出现，你接受后会话才启动。在无法出现对话框的地方（如脚本中），该命令会改为以 [`Workspace not trusted`](https://code.claude.com/docs/en/errors#workspace-not-trusted-when-dispatching-a-background-session) 错误退出。

### 本地设置文件何时需要信任

`.claude/settings.local.json` 通常是你自己的文件，因此 Claude Code 无需信任步骤就会应用它的 allow 规则和附加目录。当该文件被 git 跟踪，或 `.claude` 是符号链接时，Claude Code 会把它当作仓库提供的文件，在你信任该文件夹之前暂不应用其规则。

Claude Code 会运行 git 来区分这两种情况，而它只有在你信任该文件夹之后才运行 git：你已接受该文件夹或其信任延伸到它的父目录的信任对话框，或者你处于 `-p` 或 SDK 会话中（这算作已接受）。在此之前，你在哪里启动 Claude Code 决定了该文件规则的去向：

* **在你的配置主目录中**：Claude Code 不运行 git，立即应用该文件夹的 `.claude/settings.local.json`。你的配置主目录是你的主目录，或你把其 `.claude` 子目录设为 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars#variables) 的目录。如果该 `CLAUDE_CONFIG_DIR` 目录位于 git 仓库内，而 Claude Code 反而[把你的本地设置保存在仓库根目录](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)，它就会像其他位置一样暂不应用规则。
* **其他任何位置**：Claude Code 像对待项目设置那样暂不应用该文件的规则。检查运行之后，Claude Code 会应用未跟踪文件、或位于任何 git 仓库之外目录中的文件的规则，即使你并没有信任那个确切的文件夹。

> [!NOTE]
>
> 配置主目录例外只跳过信任步骤。`~/.claude/settings.local.json` 仍属于[本地作用域](https://code.claude.com/docs/en/settings.md#compare-the-scope-of-each-settings-file)，因此 Claude Code 只在你从主目录本身启动的会话中读取它，而不是在每个项目中都读取。要在你所有项目中应用权限规则，请把它们加到用户设置中：`~/.claude/settings.json`，或在设置了 `CLAUDE_CONFIG_DIR` 时用 `$CLAUDE_CONFIG_DIR/settings.json`。

### 信任文件夹之前会运行什么

每一行是仓库可以供给的一类内容。各列对应你尚未信任该文件夹本身的两种情形：你只信任了父文件夹，或你在那里运行了 `claude -p` 或 SDK（它们从不显示信任对话框）。父文件夹一列在[嵌套仓库](#project-allow-rules-and-workspace-trust)内不适用：在交互式会话中 Claude Code 会为它显示信任对话框，而在那里运行 `claude -p` 或 SDK 则遵循 `claude -p` 一列。

| 仓库供给的内容 | 你只信任了父文件夹 | `claude -p` 或 SDK，文件夹从未被信任 |
| :- | :- | :- |
| 设置文件中的 [hook](https://code.claude.com/docs/en/hooks.md)、[`env`](https://code.claude.com/docs/en/settings-reference#env) 块和 [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) 等辅助命令，以及项目技能的 [hook](https://code.claude.com/docs/en/hooks.md#hooks-in-skills-and-agents) 和 [`allowed-tools`](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill) | 使用 | 使用 |
| `.claude/settings.json` 中的 `permissions.allow` 规则和 `additionalDirectories` | 在你接受信任对话框（它会再次出现并列出它们）之前不使用 | 不使用。Claude Code 向 stderr 打印 [`this workspace has not been trusted`](https://code.claude.com/docs/en/errors#workspace-has-not-been-trusted) 警告 |
| 项目[子代理](https://code.claude.com/docs/en/sub-agents.md#hooks-in-subagent-frontmatter) frontmatter 中的 hook、项目 [`@skills-dir` 插件](https://code.claude.com/docs/en/plugins/loading#plugins-shared-through-a-repository)，以及来自仓库或 `--add-dir` 目录的 [`extraKnownMarketplaces`](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces) 条目 | 不使用，且不提供对话框 | 不使用 |
| 来自仓库或 `--add-dir` 目录的子代理 frontmatter 中内联的 [`mcpServers`](https://code.claude.com/docs/en/sub-agents#scope-mcp-servers-to-a-subagent) | 不使用，且不提供对话框 | 不使用 |
| `.mcp.json` 中的服务器，包括仓库[在其自己的设置中批准](https://code.claude.com/docs/en/mcp.md#project-server-approvals-and-workspace-trust)的服务器 | 连接前 Claude Code 会询问你。仓库自己的批准不算数 | 不经询问即连接，无论是否批准。仅当 `settingSources` 包含项目设置时 SDK 才会加载它们。同一文件夹中的 `claude mcp list` 仍会把这类服务器报告为待批准 |
| `.mcp.json` 中服务器上的 [`headersHelper`](https://code.claude.com/docs/en/mcp#trust-a-folder-before-its-headershelper-runs) | 在你接受信任对话框（它会再次出现并指明该辅助程序声明在哪里）之前不运行。在此之前 Claude Code 只使用静态 `headers` 连接服务器 | 不运行。Claude Code 只使用静态 `headers` 连接服务器，并针对每个服务器向 stderr 打印一行 [`headersHelper not run`](https://code.claude.com/docs/en/errors#headershelper-not-run) |

如果你在 `claude remote-control` 所服务目录的子文件夹中启动 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 会话，则适用 `claude -p` 一列，除非你信任了该子文件夹或其仓库。

对于需要精确信任此文件夹的行，请手动信任它：在 `~/.claude.json` 中把 `projects["<path>"].hasTrustDialogAccepted` 设为 `true`，其中 `<path>` 是仓库根目录，在仓库之外则是该文件夹本身。对于被跳过的子代理 hook 或内联 MCP 服务器，Claude Code 会在调试日志行中打印确切的键；对于被跳过的 allow 规则，会在 stderr 警告中打印；对于被跳过的辅助程序，会在 `headersHelper not run` 行中打印。

在你没有参与编写的仓库中运行 `claude -p` 之前，请先决定它可以在你的机器上运行什么：

* 传入 `--setting-sources user`，或设置 SDK 的 `settingSources` 且不含项目设置，使 Claude Code 既不读取项目的设置文件，也不读取其 `.mcp.json`
* 用 [`--bare`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) 启动，使 Claude Code 不从项目读取任何 hook、技能、自定义命令、子代理、插件或 `.mcp.json` 服务器。项目设置文件中的 `env` 块和 `awsAuthRefresh` 等辅助程序仍然生效，而 Claude Code 只从 `--settings` 读取 `apiKeyHelper`
* 传入 `--settings '{"disableAllHooks": true}'`，为那次运行[关闭 hook](https://code.claude.com/docs/en/hooks.md#disable-or-remove-hooks)。只在你自己的用户设置中设置它不够，因为仓库的项目设置优先于你的设置，可以把它改回 `false`
* 添加 [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers) 条目，在所有会话类型中按名称拒绝某个 `.mcp.json` 服务器

## 示例配置

这个[仓库](https://github.com/anthropics/claude-code/tree/main/examples/settings)包含常见部署场景的入门设置配置。可以把它们当作起点，并调整以满足你的需要。

## 另见

* [所有设置](https://code.claude.com/docs/en/settings-reference.md#permission-settings)：每个设置键，包括权限相关的键
* [配置自动模式](https://code.claude.com/docs/en/auto-mode-config.md)：告诉自动模式分类器你的组织信任哪些基础设施
* [沙箱](https://code.claude.com/docs/en/sandboxing.md)：为 Bash 命令提供操作系统层面的文件系统与网络隔离
* [认证](https://code.claude.com/docs/en/authentication.md)：设置用户对 Claude Code 的访问
* [安全](https://code.claude.com/docs/en/security.md)：安全防护措施与最佳实践
* [Hook](https://code.claude.com/docs/en/hooks-guide.md)：自动化工作流并扩展权限求值
