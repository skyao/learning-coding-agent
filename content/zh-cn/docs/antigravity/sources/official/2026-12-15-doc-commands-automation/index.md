---
title: "Automation 命令（/automation）"
linkTitle: "Automation 命令"
date: 2026-12-15
originalTitle: "Automation command (/automation)"
sourceUrl: "https://antigravity.google/docs/commands/automation/"
altUrls: ["https://antigravity.google/docs/commands/automation.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/automation` 可在 Antigravity App 和 Web 上通过对话创建定时后台自动化，替代手写 `sidecar.json`。agent 会确认运行频率（每小时、每天、每周或自定义 cron）、日期时间和 IANA 时区（`CRON_TZ`），转换为五字段 cron 表达式，把任务改写为自包含提示词，并保存到 `~/.gemini/config/sidecars/<automation-id>/sidecar.json` 或云端 Remote Agents 环境；新自动化默认处于暂停状态。自动化默认使用 Flash 模型，可选 Flash Lite、Flash 或 Pro；可选立即试运行以记录精确的 `agent_permissions`，无人值守运行会自动拒绝原本需审批的操作。文中还对照了 `/automation` 与 `/schedule`：前者持久跨会话、面向无人值守任务，后者限于当前会话并唤醒带完整历史的 agent。

**保留理由**：这是 `/automation` 命令的完整说明，给出与 `/schedule` 在适用范围、生命周期、上下文、权限上的逐项对照，以及 `agent_permissions` 的权限模型和配置文件位置。

---

Automation 命令（/automation）

适用于：Antigravity App、Web

通过在对话中向 agent 描述任务来设置一个定时后台[自动化（automation）](https://antigravity.google/docs/sidecars#automations)，而不必手写 `sidecar.json`。

说明

**平台可用性**：`/automation` 在 Antigravity App（本地自动化）和 Antigravity Web（[Remote Agents](https://antigravity.google/docs/remote-agents#automations-and-swarm) 上的云端自动化）中可用。

## 概述

后台自动化（background automations，以前称为 Scheduled Tasks）按周期性日程运行 agent 提示词，例如每日摘要、每周 pull request 检查或夜间测试报告。在 Antigravity App 中，在 **Automations** 标签页创建的本地自动化默认在多次运行之间继续使用同一个 agent 对话（**Same conversation each run**，复用该自动化最新未归档的对话），你也可以在创建时从对话下拉菜单中选择 **New conversation each run**，或在编辑现有本地自动化时从 **Runs in** 下拉菜单中选择。用 `/automation` 创建的自动化每次运行都会启动新对话，除非你要求复用同一对话；而 Antigravity Web 上的云端自动化每次运行总是启动新对话。

`/automation` 命令会让 agent 逐步引导你创建一个自动化。你也可以从 **Automations** 标签页选择 **Create with Prompt** 来启动同样的流程，这会打开一个新对话，并已为你填好 `/automation` 命令，直接发送即可。agent 会：

*   **询问日程**：你选择频率、日期和时间。agent 总是使用 `CRON_TZ=<zone>` 将日程固定到一个 IANA 时区，使用你提到的时区或城市，或你电脑的时区。
*   **编写自包含的提示词**：它把你希望任务做的事情细化为无需任何先前对话即可工作的指令。
*   **创建自动化**：在 Antigravity App 中，它将自动化保存到 `~/.gemini/config/sidecars/<automation-id>/sidecar.json`（在 Antigravity Web 上，日程在你的云端 [Remote Agents](https://antigravity.google/docs/remote-agents#automations-and-swarm) 环境中运行）。新自动化在 **Automations** 标签页中一开始处于 **Paused** 状态，直到你将其开启。
*   **现在或稍后设置权限**：如果你选择现在设置，它会在当前对话中运行任务，并记录该次运行所需的确切权限。
*   **总结该自动化**：它列出日程、任务和权限，并提供一个 **Open Automations Dashboard** 按钮，你可以在那里开启自动化。

自动化默认使用 Flash 模型运行。你可以在 **Automations** 标签页创建或编辑自动化时选择 Flash Lite、Flash 或 Pro。

## 启动 `/automation`

通过以下任一方式从对话输入框启动 `/automation`：

*   **带内联提示词**：输入 `/automation`，后面跟上自动化应执行的操作及运行时间：

    ```prompt
    /automation every Monday at 9am Pacific time, check my open pull requests and list any with failing checks
    ```

*   **引导式设置**：单独运行 `/automation`，或在 **Automations** 标签页选择 **Create with Prompt** 并发送预填的命令。随后 agent 会逐项询问细节：

    ```prompt
    /automation
    ```

## `/automation` 的工作方式

agent 通过对话中的简短问答流程创建自动化：

1.  **选择频率**

    agent 询问自动化应多久运行一次：**Hourly**、**Daily**、**Weekly** 或 **Custom cron schedule**。

2.  **选择日期和时间**

    agent 询问日期和时间，然后用其时区确认日程。它会把你的回答转换为带 `CRON_TZ=<IANA zone>` 前缀的五字段 cron 表达式，例如 `CRON_TZ=America/Los_Angeles 0 9 * * 1`。

3.  **描述任务**

    agent 询问自动化应该做什么，并将你的回答细化为自包含的提示词，说明目标、在哪里查找以及要报告什么：

4.  **现在或稍后设置权限**

    agent 创建自动化。然后它询问是否现在运行一次测试来配置自动化的权限。如果你选择试运行，agent 会在当前对话中运行一次任务，并把该次运行所需的确切权限记录到自动化的 `agent_permissions` 中。如果你拒绝，可以在 Automations 标签页审查权限并开启自动化。

    说明

    无人值守运行会自动拒绝任何原本需要你批准的操作，这就是试运行很重要的原因。agent 被指示只写入有作用域的授权，例如 `command(gh issue list)`、`read_file(/abs/path)`、`write_file(/abs/path)`、`mcp(<server>/<tool>)` 或 `read_url(github.com)`，而不是裸授权或通配符授权。在开启自动化之前请审查这些授权。

5.  **审查摘要并打开 Automations 标签页**

    agent 总结该自动化：名称和 ID、日程、任务以及已授予的任何权限。它还会显示一个 **Open Automations Dashboard** 按钮，以便你开启自动化：

要开始使用该自动化，打开 **Automations** 标签页，它列在 **Paused** 下，审查其权限，然后将其开启。开启后，你还可以用 **Run Now** 立即启动一次运行。

有关自动化使用的 `sidecar.json` 字段（包括 `arguments` 和 `agent_permissions`），请参阅 [Automations](https://antigravity.google/docs/sidecars#automations)。

## 示例提示词

以下提示词展示了使用 `/automation` 的常见方式：

*   **每周 pull request 检查**：

    ```prompt
    /automation every Monday at 9am Pacific time, check my open pull requests and list any with failing checks
    ```

*   **工作日 issue 分诊**：

    ```prompt
    /automation every weekday at 9am in New York, triage new GitHub issues and label them by severity
    ```

*   **夜间测试报告**：

    ```prompt
    /automation every night at midnight UTC, run the integration test suite and summarize any failures
    ```

## `/automation` 与 `/schedule` 对比

`/automation` 和 [`/schedule`](https://antigravity.google/docs/commands/schedule) 都会按日程运行 agent 工作，但作用范围不同：

|  | `/automation` | [`/schedule`](https://antigravity.google/docs/commands/schedule) |
| --- | --- | --- |
| **最适合** | 每日报告、夜间维护、分诊等周期性任务 | 任务过程中的定时器、CI 轮询和检查 |
| **平台** | Antigravity App 和 Antigravity Web（[Remote Agents](https://antigravity.google/docs/remote-agents#automations-and-swarm)） | Antigravity App、Antigravity CLI 和 Antigravity IDE |
| **日程** | 用 `CRON_TZ=<IANA zone>` 固定的 cron 表达式 | 一次性定时器或 cron 循环 |
| **生命周期** | 跨会话和重启持续存在，直到你将其关闭 | 当前对话 |
| **上下文** | Antigravity App 中的本地自动化可以继续同一对话（**Same conversation each run**，在 **Automations** 标签页中为默认），或启动新对话（**New conversation each run**）；Antigravity Web 上的云端自动化每次运行都启动新对话 | 唤醒现有 agent，并带上其完整对话历史 |
| **存放位置** | 本地在 Antigravity App 中的 `~/.gemini/config/sidecars/<automation-id>/sidecar.json`，或在 Antigravity Web 上的云端环境中——两者都在 **Automations** 标签页管理 | agent 为你发起的一次工具调用 |
| **权限** | 试运行后记录的有作用域 `agent_permissions` | 当前对话的权限 |

当你需要无人值守、在没有对话打开时也持续运行的工作时，使用 `/automation`。当你希望当前对话中的 agent 在定时器到期后醒来，或在你继续工作的同时轮询某项操作时，使用 `/schedule`。

## 后续步骤

探索相关文档：

*   [Sidecars](https://antigravity.google/docs/sidecars)：了解如何配置自动化和其他 sidecar，包括 `arguments` 和 `agent_permissions`。
*   [Schedule 命令（`/schedule`）](https://antigravity.google/docs/commands/schedule)：在对话中设置一次性定时器和周期性日程。
*   [权限](https://antigravity.google/docs/permissions)：了解访问授权的工作方式。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
