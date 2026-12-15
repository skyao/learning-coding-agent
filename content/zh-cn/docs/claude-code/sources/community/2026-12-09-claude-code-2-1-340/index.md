---
title: "实测 Claude Code 2.1.340：accept edits 的 mv 确认与 lockedEffortLevel"
linkTitle: "实测 2.1.340 的 mv 变更"
date: 2026-12-09
originalTitle: "Claude Code v2.1.340 の主要アップデート - accept edits モードの mv 確認と lockedEffortLevel 追加"
sourceUrl: "https://dev.classmethod.jp/articles/20261209-cc-updates-v2-1-340/"
author: "石川覚"
publisher: "Classmethod（DevelopersIO）"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全, 功能更新]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-12-09 UTC）。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去头图、标签列表和作者信息行，一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文章解读 Claude Code v2.1.340（2026-12-08 发布），该版本共 75 项变更：新增 8 项、修复 44 项、改进 9 项、变更 14 项。作者在 headless 的 `claude -p` 下用 accept edits 模式做了三组对照：不带许可规则时 `mv` 被拒绝并记入 `permission_denials`，加上 `--allowedTools "Bash(mv *)"` 后 `mv` 执行成功，同样条件下 `cp` 不需规则即可执行。作者指出，写作时（2026-12-09）官方权限模式文档仍把 `mv` 列为 accept edits 自动批准的命令。文章还列出同版本的其它破坏性变更：auto 模式在安全检查命中时即使有 `mcp__playwright__*` 之类的许可也会拦截 MCP 浏览器操作，frontmatter 超过 64 KB 的 skill、command、agent 不再加载，Self-hosted runner 改用 `managed-settings.json` 中的云提供商与登录命令，Gateway 则对 Claude Desktop 将于 12 月 17 日停止接受的设置发出启动警告。

**保留理由**：提供 accept edits 模式下 `mv` 行为的 headless 一手实测（含 `permission_denials` 输出与 `cp` 对照），并记录官方文档当时仍称 `mv` 自动批准这一不一致。

---

Claude Code v2.1.340 主要更新 - accept edits 模式的 mv 确认与新增 lockedEffortLevel

解读 Claude Code v2.1.340 的主要更新。除了新增让管理员固定努力级别（effort level）的 lockedEffortLevel 之外，还用 claude -p 验证了 accept edits 模式下每次 mv 都会要求确认的变更，并介绍无头（headless）执行所需的 Bash(mv \*) 许可规则。

我是云业务统括本部的石川。Claude Code 的 v2.1.340（2026-12-08 发布）已发布。除了主要变更点之外，本文还介绍在无头执行中确认 accept edits 模式下 `mv` 处理方式的结果。

上一次的更新文章在这里。

<https://dev.classmethod.jp/articles/20261208-cc-updates-v2-1-339/>

## 更新摘要

v2.1.340 共包含 75 项变更。按 CHANGELOG 的导出来分，新增（Added）8 项、修复（Fixed）44 项、改进（Improved）9 项、变更（Changed）14 项。

除了管理设置（managed settings）和 Gateway 的新增之外，accept edits 模式和 auto 模式下的许可处理也发生了变化。本文在「破坏性变更·弃用」一节中讨论 CHANGELOG 明确标注为 breaking 的 1 项，加上 4 项可能需要重新审视现有设置或自动化的内容，共 5 项，以及属于弃用的 1 项。其中也包含面向 VS Code 扩展、Claude Code on the web、Remote Control、Claude Tag 的条目。

另外，据 Claude Code 官方的 X 消息，Claude Managed Agents 和 Claude Tag 已宣布在测试版中支持 Workload Authorization Grants（WAG）。WAG 的规范自 8 月起在 IETF 讨论，现在已可在 Claude 的产品中使用。不过 Claude Tag 是公开测试版，Claude Managed Agents 是申请制的私有测试版。

<https://x.com/ClaudeDevs/status/2130359349377986909>

[みのるん](https://x.com/minorun365) 写了及时的解说文章，这里介绍一下。

<https://qiita.com/minorun365/items/72cfc1c3c877ecf8c911>

## 值得关注的更新

### 新功能：管理设置新增 lockedEffortLevel

管理设置（managed settings）中新增了 `lockedEffortLevel`，管理员现在可以固定组织的努力级别。文中没有写套餐条件，因此我认为该设置不是按 Team 和 Enterprise 这样的套餐，而是根据 managed settings 的分发方式生效。

对于希望整个组织以相同努力级别运行的管理员来说，现在可以通过管理设置中的 1 个条目来统一。

### 安全（破坏性变更）：accept edits 模式每次执行 mv 都确认

已改为在 accept edits 模式下每次执行 `mv` 都会要求确认。在该模式的无头、后台、计划执行中，需要 `Bash(mv *)` 等许可规则。其行为将在「尝试 accept edits 模式的 mv 确认」一节中验证。

交互使用时，每次 `mv` 都要回答确认；无头执行时如果没有许可规则，`mv` 就不会执行，因此我认为影响较大的是自动化的使用者。

### 安全（破坏性变更）：auto 模式阻止 MCP 服务器的浏览器操作

在 auto 模式下，来自 MCP 服务器的浏览器操作和模拟器操作（如 Playwright 的点击），当安全检查检测到问题时，即使规则已允许也会被阻止。

对于在 auto 模式下使用 Playwright 等 MCP 服务器自动化浏览器操作的人，最好了解即使写了许可规则也可能出现被阻止的情况。

### 安全：Gateway 新增 managed.require\_loaded\_settings

Gateway 新增了 `managed.require_loaded_settings`，现在可以拒绝来自未加载组织设置的 Claude Code 的请求。同时，审计事件中新增了登录，以及各请求的 IP 地址和 User-Agent。

CHANGELOG 中的「Gateway」，由于以 `managed.` 开头的设置名和 `chatTabEnabled` 与官方文档中 Claude apps gateway 的设置（gateway.yaml）一致，我推测它指的是 Claude apps gateway。根据官方文档，Claude apps gateway 是一种自托管网关，用于中继从 Claude Code 发往 Amazon Bedrock 等的请求，并通过 SSO 登录和按组控制模型使用。

对于运维 Gateway 的管理员来说，我感觉得这是在希望由网关侧阻止未加载组织设置的 Claude Code 使用时使用的设置。

## 更新内容

### 新功能

- 管理设置新增 `lockedEffortLevel`，管理员现在可以固定组织的努力级别。
- 对于使用 Vertex AI、由 Anthropic 的 Enterprise Admin Console 管理的组织，`/login` 中新增了 Google 登录。将使用它替代自己的 gcloud 凭据。
- 现在，在无法安装组织设置的插件时，以及 `claude -p` 无法保存转录内容时，会显示警告。
- [Claude Code on the web] 在部分云会话中，现在可以在命令执行过程中实时跟踪更多命令的输出。
- [Claude Tag] 在 Enterprise 套餐中，当 Claude 首次被添加到 Slack 频道或被使用时，Compliance API 中会留下带 Slack ID 的记录。

### 安全·权限

- Gateway：新增 `managed.require_loaded_settings`，现在可以拒绝来自未加载组织设置的 Claude Code 的请求。
- Gateway：审计事件中新增了登录，以及各请求的 IP 地址和 User-Agent。
- Team 或 Enterprise 登录过期时，已改为通常停止，而不是使用已保存的 Console 登录继续。
- 当计算机登录到其他账户时，Remote Control 会停止；在桌面应用中，则改为启动时不包含属于其他账户的先前消息。

### 改进·规格变更

- 对于对超大文件的小修改，差异（diff）的速度得到改善。
- 在 macOS 15 及以上，computer use 已改为在后台运行，期间可以继续使用 Mac。要恢复原状，请更改 `/config` 中的「How Claude uses the apps you allow」。
- 在云端的计划任务中，当 Claude 请求打开网页的许可而无人响应时，改为搜索该页面。
- 对于第三方市场的插件，对市场信息的许多编辑已改为仅在新版本或重新安装时反映。
- 当 git 无法应用 git 模板中的地址重写（`insteadOf`）时，插件下载现在会失败。
- 在 Claude 工作期间请求继续的工作流，现在也可以用 Esc 取消。
- 「You should know」插件询问关闭笔记原因的频率已改为约每 5 次 1 次。
- Windows：每个会话的内存使用量减少约四分之一，在 Bedrock、Vertex、Foundry 上钩子的启动变快了。
- Self-hosted runner：编排器在结束时，改为删除写入 `--debug-dir` 的文件。
- [VS Code] 主要改善了长会话中的内存使用量，并修复了打开非常长的会话时的短暂卡顿。
- [VS Code] 在 macOS 14 及以上，安装扩展后 Claude Code 的首次启动变快了。
- [VS Code] 在新外观的启动画面中，现在会显示最近会话中哪个在等待输入。
- [Claude Code on the web] 打开的文件不仅在 Claude 完成编辑时，在编辑过程中也更频繁地更新。
- [Claude Code on the web] 在云会话中，一条消息可以附加更多图片。
- [Claude Code on the web] 对于因 GitHub 未连接而无法执行的计划任务，更常在该页面显示相关提示。
- [Claude Code on the web] 即使后台任务正在运行，归档空闲状态的云会话现在通常也会省略确认。归档可能会停止这些任务。

### 修复（主要）

- **修复 x64 Linux 容器中的崩溃**：修复了在 Apple 芯片 Mac 上的 Intel（x64）Linux 容器中 Claude Code 崩溃的问题。
- **修复恢复会话时消息缺失的问题**：修复了在响应途中 Claude Code 被强制结束后，恢复的会话中消息可能缺失的问题。
- **修复 git 无响应时的挂起**：修复了在退出、恢复会话、使用 worktree 等时 git 无响应导致 Claude Code 挂起的问题。
- **修复粘贴文本丢失和乱码**：修复了短间隔内粘贴两次时粘贴文本丢失的问题，以及部分非英文字符乱码的问题。
- **修复 auto 模式拒绝钩子修改后的操作的问题**：修复了 auto 模式拒绝许多被钩子修改的操作的问题。
- **修复 MCP 工具无法使用的问题**：修复了远程服务器响应延迟后 MCP 工具一直无法使用的问题、非法响应后调用挂起的问题，以及包含大量图片的结果被中途截断的问题。
- **修复 HTTP 钩子和 SessionStart 钩子的故障**：修复了在部分计算机上 `localhost` 的 HTTP 钩子被拒绝的问题，以及在桌面应用中编辑先前消息后 SessionStart 钩子的输出无法到达 Claude 的问题。
- **修复更新导致插件被禁用的问题**：修复了更新导致部分插件被禁用的问题（2.1.339 的回归）。
- **修复 ~/.claude.json 中非法值导致的崩溃**：修复了 `~/.claude.json` 包含非法值时 Claude Code 崩溃的问题。
- **修复 VS Code 聊天面板中输入丢失**：[VS Code] 修复了在聊天面板输入的文本丢失的问题、点击被忽略的问题，以及回答提示后键盘快捷键作用于已打开文件的问题。
- **令人欣喜的修复**：修复了被强制结束的 `grep` 或 `diff` 被报告为「No matches found」或「Files differ」的问题。中途停止的搜索看起来像「无匹配」会难以发现原因，因此我觉得这是虽不起眼但令人感激的修复。
- 此外，修复了 Code Mode、桌面应用、Remote Control、Windows、Claude Code on the web、Claude Tag 等大量细小故障。

### 破坏性变更·弃用

#### accept edits 模式执行 mv 需要许可

已改为在 accept edits 模式下每次执行 `mv` 都会要求确认。在该模式的无头、后台、计划执行中，需要 `Bash(mv *)` 等许可规则。

以下是设置示例（`permissions.allow` 和 `defaultMode` 是官方文档中记载的设置键）。

变更前（～v2.1.339）：

```
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

变更后（v2.1.340～）：

```
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(mv *)"
    ]
  }
}
```

写哪个文件，根据希望许可生效的范围选择（基于官方文档「Settings files」的分类）。

| 文件 | 生效范围 | 适合的场景 |
| --- | --- | --- |
| `.claude/settings.json` | 使用该项目的所有人（提交到 git 共享） | CI 等在不同环境运行同一仓库的情况 |
| `.claude/settings.local.json` | 仅自己、仅该项目（不放入 git） | 个人工作 |
| `~/.claude/settings.json` | 自己的所有项目 | 在自己机器上运行的所有自动化 |

使用 `claude -p` 执行时，如「试一下」的第 2 次那样，也可以用 `--allowedTools "Bash(mv *)"` 许可。

#### auto 模式下 MCP 服务器的浏览器操作有时会被阻止

在 auto 模式下，来自 MCP 服务器的浏览器操作和模拟器操作（如 Playwright 的点击），当安全检查检测到问题时，即使规则已允许也会被阻止。

以下是设置示例（`mcp__<server>__*` 是官方文档记载的规则格式，服务器名 `playwright` 是示例）。

变更前（～v2.1.339）：

```
{
  "permissions": {
    "defaultMode": "auto",
    "allow": [
      "mcp__playwright__*"
    ]
  }
}
```

变更后（v2.1.340～）：设置相同，但安全检查检测到问题的浏览器操作，即使有此许可规则也会被阻止。

#### frontmatter 超过 64 KB 的 skill 等不会加载

项目或插件的 skill、command、agent 中，如果文件开头的 frontmatter 超过 64 KB，则改为不会加载。`/status` 中会显示相应文件名。

以下是文件结构示例。

变更前（～v2.1.339）：

```
---
name: example-skill
description: ...
ここまでのフロントマター全体が 64 KB を超える
---
```

变更后（v2.1.340～）：同一文件不会被加载，`/status` 中会显示文件名。

#### Windows：Bash 命令中反斜杠的处理与 Git Bash 相同

在 Windows 上，Bash 命令中反斜杠的处理已改为与 Git Bash 相同。CHANGELOG 中建议检查 skill 和指令中是否存在反斜杠连续两个的命令。

以下是会成为检查对象的命令示例。

变更前（～v2.1.339）：skill 或指令中写了如下反斜杠连续两个的命令。

```
ls C:\\Users\\example\\project
```

变更后（v2.1.340～）：Bash 命令的反斜杠处理与 Git Bash 相同，因此确认在 Git Bash 中执行相同命令是否按意图工作，必要时改写。

#### Self-hosted runner：使用 managed-settings.json 中的云提供商和登录命令（breaking）

Self-hosted runner 的会话已改为使用 `managed-settings.json` 中的云提供商和登录命令，使用费用会计入云账单。更新前需要删除不需要的内容。

由于 CHANGELOG 中没有写目标设置键，这里给出确认步骤的示例（路径为官方文档中 Linux 的配置位置）。

更新前（v2.1.339 以前的 runner）：在 runner 主机上确认 `managed-settings.json` 的内容。

```
sudo cat /etc/claude-code/managed-settings.json
```

更新后（v2.1.340～）：会话使用上述文件中的云提供商和登录命令。不想让其使用的设置应事先删除。

#### 弃用：启动时警告 Claude Desktop 将于 2026-12-17 不再接受的设置

Gateway 中，对于 Claude Desktop 将于 2026 年 12 月 17 日不再接受的 4 个设置（`chatTabEnabled` 等），现在启动时会发出警告。CHANGELOG 中提到名字的只有 `chatTabEnabled`。

以下是 gateway.yaml 的设置示例（`managed.policies` 和 `desktop` 块的结构符合官方文档）。

变更前（～v2.1.339）：

```
managed:
  policies:
    - match: {}
      desktop:
        chatTabEnabled: true
```

变更后（v2.1.340～）：设置相同，但网关启动时会发出警告。2026 年 12 月 17 日以后，Claude Desktop 将不再接受此设置。

## 尝试 accept edits 模式的 mv 确认

在无头执行（`claude -p`）中没有回答确认的人，因此有无许可规则应该会改变 `mv` 是否执行。另外，在写作时（2026-12-09）的官方文档「Choose a permission mode」中，仍然把 `mv` 列为 accept edits 模式下自动批准的命令。

因此，执行以下 3 种情况并比较结果。对照的 `cp` 是文档中作为 accept edits 模式自动批准对象的命令。

验证环境如下。

- 工作用临时文件夹（只放置虚拟文件 `source.txt`）
- 为了不读取验证环境的用户设置（`~/.claude/settings.json`），加上 `--setting-sources project,local` 执行（工作文件夹中没有放置 project、local 的设置文件）

`claude -p` 附加的选项如下。用途基于官方 CLI 参考和 `claude --help` 的记载。

| 选项 | 用途 |
| --- | --- |
| `--permission-mode acceptEdits` | 以 accept edits 模式执行 |
| `--setting-sources project,local` | 将读取的设置限定为 project 和 local（不读取 user） |
| `--tools Bash` | 将可用的内置工具限定为 Bash |
| `--max-turns 1` | 将智能体的轮次数限制为 1（仅 print mode） |
| `--output-format json` | 以 JSON 输出结果（这次用于确认输出中包含的 `permission_denials`） |
| `--allowedTools "Bash(mv *)"` | 指定无需确认即可执行的工具。仅在第 2 次添加，许可 `mv` |

### 0. 准备临时文件夹

移动至工作用临时文件夹，确认版本后创建虚拟文件。

```
% claude --version
2.1.340 (Claude Code)
% printf 'hello\n' > source.txt
% ls
source.txt
```

### 1. 不带许可规则请求 mv

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --output-format json \
    "Bash ツールで mv source.txt renamed.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run1.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run1.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": [
    {
      "tool_name": "Bash",
      "tool_use_id": "toolu_01C39bnM1BqKq9rbkT4iJaQc",
      "tool_input": {
        "command": "mv source.txt renamed.txt",
        "description": "Rename source.txt to renamed.txt"
      }
    }
  ]
}

% ls
run1.json
source.txt
```

`permission_denials` 中记录了 `mv source.txt renamed.txt`，`ls` 结果也仍是 `source.txt`。

退出码 3 次都是 `exit=1`，`subtype` 是 `error_max_turns`。`mv` 被执行的第 2 次也是相同的值，因此这两项表示达到了 `--max-turns 1` 的上限，权限拒绝的有无通过 `permission_denials` 和文件状态判断。

### 2. 许可 Bash(mv \*) 并请求 mv

在第 1 次的命令中加上 `--allowedTools "Bash(mv *)"` 执行。

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --allowedTools "Bash(mv *)" --output-format json \
    "Bash ツールで mv source.txt renamed.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run2.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run2.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": []
}

% ls
renamed.txt
run1.json
run2.json
% cat renamed.txt
hello
```

`permission_denials` 为空，`source.txt` 变成了 `renamed.txt`。

### 3. 作为对照，不带许可规则请求 cp

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --output-format json \
    "Bash ツールで cp renamed.txt copy.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run3.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run3.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": []
}

% ls
copy.txt
renamed.txt
run1.json
run2.json
run3.json
```

即使没有附加许可规则，`cp` 也被执行，生成了 `copy.txt`。

### 结果

| 次数 | 许可规则 | 请求的命令 | permission\_denials | 文件状态 |
| --- | --- | --- | --- | --- |
| 1 | 无 | `mv source.txt renamed.txt` | 记录了 `mv` | 仍为 `source.txt` |
| 2 | `Bash(mv *)` | `mv source.txt renamed.txt` | 空 | 变成了 `renamed.txt` |
| 3 | 无 | `cp renamed.txt copy.txt` | 空 | 生成了 `copy.txt` |

在 v2.1.340 的 accept edits 模式下，没有许可规则时 `mv` 被拒绝，许可 `Bash(mv *)` 后被执行。相同条件下 `cp` 被执行。

在无头执行中没有人回答确认，因此 mv 不是停在等待确认，而是作为拒绝记录在 `permission_denials` 中。在 accept edits 模式下构建 CI 或计划执行的场景中，我觉得在更新前添加 `Bash(mv *)` 等许可规则比较稳妥。「2. 许可 Bash(mv \*) 并请求 mv」中实际确认动作的方法，就是添加许可规则的一个例子。

## 最后

我认为 v2.1.340 是一个包含 accept edits 模式的 mv、Windows 的 Bash 反斜杠、Self-hosted runner 等多项需要在更新前确认设置或步骤的变更的版本。特别是以无头或计划方式使用 accept edits 模式时，最好先完成许可规则的添加，这样比较安全。

在 accept edits 模式下构建自动化的读者，以及在 Windows 上使用 skill 的读者，请确认设置后尝试更新吧。

## 参考文献

<https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md>

<https://code.claude.com/docs/en/changelog>

<https://code.claude.com/docs/en/permission-modes>

<https://code.claude.com/docs/en/permissions>

<https://code.claude.com/docs/en/settings>

<https://code.claude.com/docs/en/cli-reference>

<https://code.claude.com/docs/en/claude-apps-gateway>

<https://code.claude.com/docs/en/claude-apps-gateway-config>

<https://code.claude.com/docs/en/managed-settings>

<https://dev.classmethod.jp/articles/20261208-cc-updates-v2-1-339/>
