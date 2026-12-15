---
title: "权限与无人值守运行"
linkTitle: "权限与无人值守"
date: 2026-12-15
originalTitle: "Permissions and unattended runs"
sourceUrl: "https://antigravity.google/docs/learn/permissions-and-unattended-runs/"
altUrls: ["https://antigravity.google/docs/learn/permissions-and-unattended-runs.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档说明权限控制与运行模式。权限控制由起始预设或模式、终端沙箱、rules 和 hooks 叠成，规则优先级为 Deny > Ask > Allow；App 预设包括 Request Review、Auto 和 Turbo（v2.39.0 起合并了旧的 Default），CLI 用 `default`、`accept-edits`、`auto`、`plan` 及 `--dangerously-skip-permissions` 等模式。运行模式对照表区分常规对话、`/goal`、`/schedule`、`/automation` 和 `agy -p` 的持续时间、可用界面与未批准动作处理方式；`/automation` 和 `agy -p` 不会等待确认，未批准动作会被自动阻止。另给出无人值守运行的安全建议，包括保持沙箱、检查暂停的 automation 权限、给 `agy -p` 传 `--print-timeout`（无默认超时），以及注意被阻止动作时 `agy -p` 仍以退出码 0 结束。

**保留理由**：汇总 App 与 CLI 的权限层级、运行模式对照、无人值守安全注意事项和 `agy -p` 退出码等脚本化行为细节。

---

权限与无人值守运行

[验证与护栏（Verification and guardrails）](https://antigravity.google/docs/learn/verification-and-guardrails)介绍了日常安全习惯。选定了[使用界面（surface）](https://antigravity.google/docs/learn/choosing-a-surface)和[智能体模式（agent pattern）](https://antigravity.google/docs/learn/choosing-an-agent-pattern)之后，有两个问题决定了你的安心程度：

1. **Antigravity 在不询问的情况下能做什么？**
2. **运行期间你会一直盯着吗？**

* * *

## Antigravity 在不询问的情况下能做什么？

三项控制从最宽松到最严格依次叠加：

1. **起始预设或模式（Starting preset or mode）：** 设定 Antigravity 是可以自行编辑文件、运行命令或使用工具，还是必须先询问。
2. **[沙箱（Sandbox）](https://antigravity.google/docs/sandbox)（一个隔离出来的命令执行空间）：** 将终端命令（你电脑上的文本指令）限制在项目文件夹内，并且未经批准不能访问网络。
3. **规则与[钩子（hooks）](https://antigravity.google/docs/hooks)（自动覆盖与检查）：** 自定义规则始终优先（**Deny** > **Ask** > **Allow**），钩子会在动作之前或之后自动运行额外检查。

### 选择起始级别

比较桌面端 **Antigravity App** 和终端 **Antigravity CLI**（命令行界面）中的权限级别：

| 场景 | Antigravity App | Antigravity CLI | 预期行为 |
| --- | --- | --- | --- |
| **敏感文件** | **Request Review** | `default` | 敏感操作前询问；为禁止触碰的条目添加 `Deny` 规则。 |
| **日常工作** | **Request Review** _（App 默认）_ | `default` + `--sandbox` _（或 `accept-edits`）_ | 在可用时，App 会自动在沙箱中运行命令，在沙箱之外则询问；CLI 会将命令限制在沙箱内，但运行前仍会询问，除非将 `toolPermission` 设置为 `proceed-in-sandbox`（`default` 也会在编辑文件前询问）。 |
| **更快的有人监督工作** _（个人账户）_ | **Auto** | `auto` _（在可用处的 CLI 默认值）_ | 安全操作自动运行；有风险的操作会暂停并询问。 |
| **仅限可信的隔离空间** | **Turbo** | `--dangerously-skip-permissions` | 关闭沙箱并跳过大多数审批提示；显式的 `Deny` 规则和敏感浏览器提示仍然生效。 |

注意

如果你的电脑不支持沙箱，App 和 CLI 都会稳妥起见，在执行命令前询问（`auto` 在 CLI 中保持隐藏）。工作账户和企业账户暂时没有 **Auto**；见[权限（Permissions）](https://antigravity.google/docs/permissions)和 [Gemini Enterprise](https://antigravity.google/docs/enterprise#autonomous-tool-permissions-and-human-in-the-loop-controls)。

### 快速更改权限级别

### Antigravity App

在 **Settings** > **General** > **Global Permissions** > **Permission preset** 中选择全局预设，在 **Settings** > **Projects** 中按项目覆盖，或从消息框中的权限菜单切换。见[权限（Permissions）](https://antigravity.google/docs/permissions)。

![Antigravity App 消息框上方打开的 Local Permissions 选择器，显示 Request Review 被选中，旁边还有 Default、Auto 和 Turbo](images/img-01-073bcb.png)

_图示为 `v2.39.0` 之前的版本；较新的版本将带沙箱的 **Default** 预设合并到了 **Request Review** 中。_

### Antigravity CLI

按 Shift + Tab 在 `default`、`accept-edits`（自动批准文件编辑）、`auto` 和 `plan`（编辑前先拟定计划）之间循环切换。你也可以为单次运行传入 `--mode` 或 `--sandbox`，或使用 [`/permissions`](https://antigravity.google/docs/cli/commands/permissions) 编辑规则。见[选择执行模式（Choose an execution mode）](https://antigravity.google/docs/cli/modes)。

![处于 auto 模式的 Antigravity CLI，显示 auto 状态栏标签和 Shift+Tab 模式提示](images/img-02-346a29.png)

需要超出允许/拒绝的自动化护栏？见[扩展 Antigravity（Extending Antigravity）](https://antigravity.google/docs/learn/extending-antigravity)和[钩子（Hooks）](https://antigravity.google/docs/hooks)。

* * *

## 运行期间你会一直盯着吗？

要从另一台设备查看正在进行的聊天，请使用[远程工作（Working remotely）](https://antigravity.google/docs/learn/working-remotely)。否则，请根据你的日程安排选择合适的运行模式：

| 运行模式 | 持续时间 | 可用界面 | 未批准的动作 | 最适合 |
| --- | --- | --- | --- | --- |
| **常规聊天（Regular chat）** | 在你聊天的期间 | App、CLI、IDE 扩展（代码编辑器） | 暂停并询问 | 日常写作、编码、提问。 |
| **[`/goal`](https://antigravity.google/docs/commands/goal)** | 直到 Antigravity 验证目标已完成 | App、CLI、IDE 扩展 | 暂停并询问 | 有明确完成标准的大型任务。 |
| **[`/schedule`](https://antigravity.google/docs/commands/schedule)** | 聊天保持打开期间的一次性定时器或重复计划 | App、CLI、IDE 扩展 | 当前聊天的规则 | 当天的提醒和签到检查。 |
| **[`/automation`](https://antigravity.google/docs/commands/automation)** | 在 App 重启后仍然保留；每次运行使用新的聊天 | App | 自动阻止 | 每日摘要和每周报告。 |
| **[`agy -p`](https://antigravity.google/docs/cli/headless)** | 一次性终端运行（无交互式聊天）；运行一次后退出 | CLI | 自动阻止 | 脚本和自动化检查。 |

`/automation` 和 `agy -p` 都不会停下来等待点击；任何未经批准的动作都会被自动阻止（`agy -p` 会把被阻止的动作记录到错误输出，并且仍以 `0` 正常退出，因此脚本应检查其输出）。在 Python 中嵌入 Antigravity？请使用 [Python SDK（开发者库）策略](https://antigravity.google/docs/sdk/policies)。

### 快速示例

#### 聊天内签到检查（`/schedule`）

### Antigravity App

```prompt
/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners
```

随时可以要求 Antigravity 列出或取消该计划。

在 Antigravity App 中设置工作日早上 9 点的 /schedule 定时器，同时消息框保持可用。

### Antigravity CLI

在交互式 `agy` 终端会话中，`/schedule` 使用相同的命令，并且在该终端会话保持打开期间一直有效：

```prompt
/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners
```

生效的计划会显示在屏幕底部的任务计数以及 `/tasks` 中；在 `/tasks` 里可以按 Enter 查看详情，或按 k 停止某个计划（也可以要求 Antigravity 取消它）。

在 Antigravity CLI 中设置工作日早上 9 点的 /schedule 定时器，并在 /tasks 中查看。

#### 后台任务（`/automation`）

### Antigravity App

```prompt
/automation every Monday at 9am Pacific time, check my open pull requests and list any with failing checks
```

选择运行频率、时区，以及可选的测试运行。新任务在 **Automations** 标签页中初始状态为**已暂停（Paused）**，以便你先检查保存的权限。

在 Antigravity App 的 Automations 标签页中设置并开启一个重复任务。

### Antigravity CLI

`/automation` 仅在 App 中提供。在 CLI 中，可以在打开的聊天中使用 [`/schedule`](https://antigravity.google/docs/commands/schedule)，或从系统调度器触发 [`agy -p`](https://antigravity.google/docs/cli/headless)。

#### 一次性终端运行（`agy -p`）

### Antigravity App

一次性 `-p` 模式仅限 CLI。在 App 中，请使用 [`/schedule`](https://antigravity.google/docs/commands/schedule)或 [`/automation`](https://antigravity.google/docs/commands/automation)。

### Antigravity CLI

把提示词直接放在 `-p` 后面：

```bash
agy -p "Check README.md for broken relative file links and list any mismatches." \
  --sandbox \
  --output-format json \
  --print-timeout 10m
```

输出格式和脚本选项见[无头模式（Headless mode）](https://antigravity.google/docs/cli/headless)。

运行带沙箱的一次性 agy -p 命令，为脚本打印机器可读的结果并正常退出。

* * *

## 确保无人值守运行安全

* 保持开启沙箱，让命令留在项目文件夹内，并且未经批准不能访问互联网。
* 只批准任务所需的特定动作，并在启用被暂停的 automation 之前检查其权限。
* 在 `agy -p` 脚本中传入 `--print-timeout`（以及特定的模式和模型），因为它没有默认超时。
* 在编写脚本前，先通过 `agy` 交互式登录一次，并检查错误输出中有没有被阻止的动作（动作被阻止时 `agy -p` 仍以 `0` 退出）。
* **Turbo** 和 `--dangerously-skip-permissions`（Turbo 的 CLI 等价项）仅用于隔离、可信的空间。二者都会关闭沙箱，不过显式的 `Deny` 规则和文件上传等敏感浏览器步骤仍然生效。

* * *

## 后续步骤

[

Learn 中的下一项

开始使用 Knowledge Work

设置 Knowledge Work 布局，连接本地文件夹和 Google Workspace，并安全地审阅草稿。

](https://antigravity.google/docs/learn/knowledge-work/)[

参考

权限（Permissions）

完整的 allow/ask/deny 规则、优先级顺序，以及 App 和 CLI 设置。

](https://antigravity.google/docs/permissions/)[

调度

自动化命令（/automation）

带有范围限定权限的持久后台任务。

](https://antigravity.google/docs/commands/automation/)[

CLI 自动化

无头模式（Headless mode）

agy -p 的选项、输出格式和脚本模式。

](https://antigravity.google/docs/cli/headless/)
