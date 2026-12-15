---
title: "CLI /agents 命令：agent 选择与子 agent 监控"
linkTitle: "/agents 命令"
date: 2026-12-15
originalTitle: "Agents command (/agents)"
sourceUrl: "https://antigravity.google/docs/cli/commands/agents/"
altUrls: ["https://antigravity.google/docs/cli/commands/agents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/agents` 命令打开交互式 Agent Manager 面板，用于选择默认或自定义 agent，并监控、检查和终止后台子 agent。CLI 会在 `.agents/agents/` 和 `~/.gemini/config/agents/` 下一层扫描 `<name>.md` 与 `<name>/agent.md`，其他目录需在 `.agents/agents.json` 或 `~/.gemini/config/agents.json` 注册。自定义 agent 通过带 YAML frontmatter 的 `agent.md` 定义；在已有会话中切换 agent 会自动 fork 当前会话，全新会话则直接新建会话。面板可显示子 agent 的 running、done、error、killed 生命周期状态和完整详情，按 K 终止运行中的子 agent，按 A 或 D 处理内联审批。

**保留理由**：给出 `/agents` 面板的完整键位、自定义 agent 目录扫描与注册规则，以及子 agent 监控和会话 fork 机制，是 CLI 多智能体管理的操作参考。

---

Agents 命令（/agents）

适用于：Antigravity CLI

直接在交互式 TUI 面板中浏览、选择并在自定义 agent 之间切换，或者监控处于活动和已完成状态的后台子代理（subagent）。

## 开始之前

请确保满足以下前提条件：

*   [安装 Antigravity CLI](https://antigravity.google/docs/install?tab=cli)。
*   了解[异步执行模型](https://antigravity.google/docs/subagents?tab=cli)。

## 概述

`/agents` 命令打开交互式 **Agent Manager** 面板。此界面有两个不同的用途：

1.  **自定义 agent 的选择与发现**：在默认 agent 和面向特定工作流的自定义 agent 之间选择，或者了解在哪里本地和全局定义新的 agent。
2.  **子代理监控与控制**：跟踪、检查或终止在你的活动会话期间并发运行的后台子代理。

注意

**子代理规范**：关于子代理生命周期状态、代理间通信和自定义 Markdown agent 规范（`.md`）的完整细节，请参阅 [Antigravity App 子代理文档](https://antigravity.google/docs/subagents)和 [CLI 子代理指南](https://antigravity.google/docs/subagents?tab=cli)。

要在 TUI 中打开该面板，请输入 `/agents` 并按 Enter：

```bash
/agents
```

![交互式 Agents 面板](images/img-01-c08dea.png)

* * *

## 自定义 agent 的选择与发现

Antigravity CLI 支持加载带有专用系统指令和工具权限的自定义 agent 定义。**Available Agents** 部分列出你的会话当前可用的所有 agent。

CLI 会在 `.agents/agents/` 和 `~/.gemini/config/agents/` 中向下扫描一层，查找 `<name>.md` 和 `<name>/agent.md` 文件。要从其他文件夹或更深层的子目录加载自定义 agent，请在 `.agents/agents.json` 或 `~/.gemini/config/agents.json` 中注册它们（见[自定义发现](https://antigravity.google/docs/customization-discovery?tab=cli#discovery-manifests)）。

### 在 agent 之间切换

要在面板中的 agent 之间切换，请使用以下控件：

*   **选择**：使用 ↑/↓ 在 **Available Agents** 下高亮某个 agent（`Default agent` 或自定义 agent），然后按 Enter。
*   **状态指示**：绿色圆圈（`●`）表示处于活动或已准备好的 agent。
*   **应用并退出**：按 Esc 关闭面板并应用你的选择。

注意

如果你当前正处于活动对话中，切换自定义 agent 会自动 fork 你的当前会话（`[ Switch will fork the current conversation on exit ]`），因此不会丢失上下文。如果你从全新会话开始，切换会直接应用（`[ Switch will create a new conversation on exit ]`）。

### 创建自定义 agent

`/agents` 面板的标题显示用于创建新自定义 agent 的模板位置：

```text
Create New Agents
  Workspace: {workspace}/.agents/agents/{agent_name}/agent.md
  Global: ~/.gemini/config/agents/{agent_name}/agent.md
```

要创建一个在你的所有工作区和项目中都可用的自定义 agent，请将其放在全局自定义目录（`~/.gemini/config/agents/`）下。创建一个与你的 agent 名称匹配的目录，并添加一个带 YAML frontmatter 的 `agent.md` 文件：

```bash
mkdir -p ~/.gemini/config/agents/code-reviewer
cat << 'EOF' > ~/.gemini/config/agents/code-reviewer/agent.md
---
name: code-reviewer
description: Rigorous code review specialist focusing on edge cases and security.
---
You are an expert code reviewer. Analyze diffs carefully and verify edge cases.
EOF
```

当你重新打开 `/agents` 时，CLI 会自动发现 `code-reviewer` 并将其列在 **Available Agents** 下。如果你需要一个严格限定在单个项目仓库的 agent，请将它放在该工作区的 `.agents/agents/` 目录中（例如 `/home/user/projects/my-app/.agents/agents/code-reviewer/agent.md`）。你也可以将自定义 agent 打包并分发到[插件](https://antigravity.google/docs/plugins?tab=cli)中。

* * *

## 子代理监控与控制

当你的主 agent 委派任务（例如运行测试或查询大型代码库）时，派生出的线程会出现在 `/agents` 面板的 **Subagents** 下，并按触发它们的提示词分组。

### 检查子代理进度

使用以下控件监控子代理的状态和日志：

*   **分组切换**：在子代理分组标题（`▸ Subagents (1 running, 2 done)`）上按 Enter，可展开或折叠（`▾`）该分组。
*   **状态指示**：每个子代理行显示实时生命周期状态：
    *   `running`：正在主动执行工具或生成推理步骤。
    *   `done`：已完成其分配的后台任务。
    *   `error`：执行期间遇到终止性失败。
    *   `killed`：被你或父进程手动终止。
*   **详情视图**：高亮某个子代理行并按 Enter 打开全屏的 **Subagent Detail View**。此视图显示子代理完整的内部思考、工具调用和执行标准输出，并列出任何待处理的审批，以便你批准或拒绝每个请求。按 Esc 返回列表。

### 终止活动子代理

如果后台子代理陷入循环或运行时间超出所需，你可以立即终止它，而无需离开会话：

1.  打开 `/agents` 并高亮正在运行的子代理行。
2.  按 K 终止活动子代理及其所有子线程。

### 内联工具审批

如果子代理尝试执行受保护的操作（例如修改文件或在沙盒环境中运行 shell 命令），授权提示会内联显示在 `/agents` 面板中。你可以直接在列表上按 A 批准或按 D 拒绝。

提示

**直接向子代理发消息**：要从主提示框引导任何正在运行或已完成的子代理，请以 `@` 开头，后跟子代理的名称和你的消息（例如 `@research:Codebase-Researcher Also check the tests.`）。请参阅[提及与引用](https://antigravity.google/docs/at-mentions?tab=cli)。

* * *

## 面板键位参考

当焦点位于 `/agents` 面板内时，适用以下键盘快捷键：

| 键 | 操作 | 行为 |
| --- | --- | --- |
| ↑ / ↓ | 导航 | 在标题、子代理和可用 agent 之间移动光标。 |
| Enter | 选择 / 切换 | 展开/折叠分组、打开 Subagent Detail View，或选择自定义 agent。 |
| K | 终止活动子代理 | 立即取消（`CancelSubagent`）高亮的正在运行的子代理。 |
| Esc | 返回 | 退出面板、返回提示框，并应用任何已准备好的 agent 切换。 |

* * *

## 常见错误

| 错误 | 失败原因 | 修复方法 |
| --- | --- | --- |
| 期望切换自定义 agent 会修改回合历史 | 切换 agent 会 fork 对话以保持历史完整性 | 在新 fork 的会话中继续你的工作流 |
| 将 agent 文件直接放在配置根目录 | 扫描器专门查找 `agents/` 目录内部 | 将定义移到 `.agents/agents/<name>/agent.md` |
| 对已完成的子代理按 K | 只针对活动（`running`）的子代理进程 | 改为按 Enter 检查已完成的日志 |

* * *

## 后续步骤

探索以下指南，进一步了解子代理和权限：

*   **[后台任务与子代理](https://antigravity.google/docs/subagents?tab=cli)**：进一步了解多线程异步执行架构。
*   **[插件与技能](https://antigravity.google/docs/plugins?tab=cli)**：了解如何将自定义 agent、技能和 MCP 配置打包成可共享的插件。
*   **[权限与沙盒](https://antigravity.google/docs/sandbox?tab=cli)**：为后台子代理配置安全护栏和审批规则。
