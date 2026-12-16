---
title: "云 Agent 能力（Capabilities）"
linkTitle: "云 Agent 能力"
date: 2026-12-16
originalTitle: "Capabilities"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/capabilities"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境, 安全, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：每个云 agent 在带完整桌面环境的独立隔离 VM 中运行，可用鼠标键盘控制桌面和浏览器；自托管机器需以 `--computer-use` 启动 worker，macOS 和 x64 Windows worker 使用 Cursor Computer Use 辅助应用，Linux worker 使用 X11 显示。Agent 生成截图、视频和日志引用等 artifacts 并附加到 PR，开启 **Post artifacts to GitHub** 后会嵌入 GitHub PR 描述；由于 GitHub 图片代理要求公共 URL，PR 描述中的 artifacts 使用无需认证的长不可猜 URL。MCP 支持 HTTP 和 stdio 传输，不支持 SSE 与 `mcp-remote`；`env`、`headers`、`CLIENT_SECRET` 等敏感字段加密静态存储且保存后不可读回，HTTP 配置不进入 VM 环境，stdio 服务器在 VM 内运行，OAuth 按用户生效。内置 Grok Build Cloud MCP 提供 `run-info`、`environment-info`、`get-events`、`list-cloud-agents`、`batch-fetch-details` 等诊断工具，管理员可访问团队内其有权限仓库的运行，非管理员只能查看自己的运行和转录。订阅可等待 GitHub、Slack、Linear 或定时器事件并以跟进消息唤醒同一会话，单次订阅最长 180 天且服务账号拥有的 agent 不提供订阅工具；云 agent 还会自动修复其创建的 PR 中的 GitHub Actions CI 失败，在人工推送新提交、收到跟进消息、基础提交同样失败或已有 10 次 CI 失败跟进时跳过，该功能仅 Teams 和 Enterprise 方案提供。

**保留理由**：记录云 agent 的桌面控制、artifacts、MCP 配置与加密、内置诊断 MCP 权限、事件订阅限制和 CI 自动修复的触发与跳过条件。

---

能力

## 计算机使用（Computer use）

每个云 agent 运行在自己独立的 VM 中，具备完整的桌面环境。Agent 可以用鼠标和键盘控制桌面和浏览器，从而像人类开发者一样与它们所构建的软件交互。

这意味着 agent 可以启动开发服务器、在浏览器中打开应用、点击走查 UI 流程，并在推送 PR 之前验证改动有效。更多内容见[公告博客文章](https://cursor.com/blog/agent-computer-use)。

在[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)上，以 `--computer-use` 启动 worker，即可让 agent 操作该机器的桌面。macOS 和 x64 [Windows](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use#windows) worker 使用 Cursor Computer Use 辅助应用；Linux worker 使用 X11 显示。见[计算机使用与桌面共享](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use)。

## 演示与 artifacts

\[图：一个 Cloud Agent 正在完成其运行：它编辑仪表盘、运行测试、部署到 staging 并录制一段演示讲解，然后交还录制视频和一张截图并打开 pull request，与此同时其他 Cloud Agents 在侧边栏中工作。]

Agent 会创建截图、视频和日志引用等 artifacts 来展示其工作。这些 artifacts 会附加到 PR 上，让你无需在本地检出分支即可快速验证改动。

### GitHub 中的 artifacts

你可以在 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents/preferences)中启用 **Post artifacts to GitHub** 设置，选择让 Cloud Agents 将 artifacts 直接嵌入 GitHub pull request 描述。

> [!NOTE]
>
> GitHub 的[图片代理](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-anonymized-urls)要求公共 URL，因此 PR 描述中的 artifacts 使用无需认证即可查看的长且不可猜测的 URL。背景信息：在 [2023 年 5 月](https://github.blog/changelog/2023-05-08-more-secure-private-attachments)之前，GitHub 对所有 issue 和 PR 附件都使用公共 URL。

## 远程桌面控制

你可以接管 agent 的远程桌面，与 agent 正在构建的软件交互。随时可以把控制权交还给 agent，让它继续工作。

云 agent 在远程 VM 中运行，该 VM 可以完整配置你的仓库、依赖、工具链和安装脚本。这样你无需在本地机器上检出分支，就能直接在 agent 的 VM 中测试改动。

## MCP 工具

云 agent 可以使用为你的团队配置的 [MCP（Model Context Protocol，模型上下文协议）](https://docs.grok.com/build/agents-window/mcp) 服务器。这使 agent 在运行期间可以访问外部工具和数据源，例如数据库、API 和第三方服务。

通过 [Grok Build Web 应用](https://cursor.com/agents)中的 MCP 下拉菜单添加并启用个人 MCP 服务器。团队管理员在 **Dashboard -> Plugins & MCPs** 下配置共享服务器。

管理员可以将共享的 Team MCP 服务器关联到[默认团队市场](https://docs.grok.com/build/agents-window/plugins#migrate-existing-team-mcps)。关联后，这些服务器不仅对 Cloud Agents 保持可用，还会让队友可以在 Agents Window、IDE 和 CLI 中安装和配置。

云 agent 为需要 OAuth 的 MCP 服务器支持 OAuth。OAuth 按用户生效，团队级共享的 MCP 服务器也是如此。

### 自定义 MCP 服务器

你可以使用 **HTTP** 或 **stdio** 传输方式添加自定义 MCP 服务器。不支持 SSE 和 `mcp-remote`。

MCP 配置静态加密。保存后，敏感字段会被隐去，任何用户都无法读回：

* **`env`**：stdio 服务器的环境变量
* **`headers`**：HTTP 服务器的请求头
* **`CLIENT_SECRET`**：HTTP 服务器的 OAuth 客户端密钥

### HTTP 与 stdio

* **HTTP（推荐）**：服务器配置从不出现在云 agent 的 VM 环境中。Agent 无法访问刷新 token、请求头或其他凭据。工具调用通过后端代理。
* **Stdio**：服务器在云 agent 的 VM 内运行，因此 agent 可以访问服务器的配置和环境变量。这与 Grok Build IDE 中 stdio MCP 的工作方式类似。

> [!NOTE]
>
> Stdio 服务器依赖 VM 环境来执行。在云 agent 启动之前，Grok Build 无法验证 stdio 服务器能否运行。请尽可能优先使用 HTTP MCP 服务器，如果使用 stdio 服务器，请正确配置你的[环境设置](https://docs.grok.com/build/agents-window/cloud-agent/setup)。

### Grok Build 云 MCP

Grok Build Cloud MCP 是 Cloud Agent 运行期间可用的内置诊断服务器。它让 agent 检查当前运行、浏览同一环境中的相关运行，并获取转录、diff 元数据、环境详情、运行事件和安装日志，无需手动收集链接和文件。

团队管理员可以在[团队设置](https://grok.com/dashboard/workspace-settings?section=mcp-configuration)的 **MCP Configuration** 中为团队禁用 Grok Build Cloud MCP。关于 MCP 管理控制的更多内容见[团队控制台](https://docs.grok.com/build/agents-window/account/teams/dashboard#integrations)。

#### 访问与权限

Cloud Agent 对话可能包含提示词、代码、工具输出和密钥。所有工具都会在每次请求时执行访问检查。

| 角色 | 你可以访问的内容 |
| :-- | :-- |
| 团队管理员 | 列出并获取团队内 Cloud Agent 运行的详情（包括转录），限于你已有权限的仓库和环境 |
| 非管理员 | 只能访问你自己的运行和转录。你无法通过此 MCP 查看其他团队成员的对话 |

即使在共享环境中列出运行，非管理员也只能看到自己启动或拥有的 agent。服务账号遵循其运行时所处的用户或团队上下文的相同规则。

#### 你可以检查的内容

| 类别 | 示例 |
| :-- | :-- |
| 当前运行 | 运行 ID、URL、仓库、分支、模型、所有者、生命周期状态，以及运行启动的位置（Grok Build、Slack、GitHub、API 等） |
| 事件 | 运行控制台上显示的安装、pull request、artifact 和 MCP 认证结果。当前运行使用 `get-events`，其他运行使用带 `include_events` 的 `batch-fetch-details`。事件类型见 Tools 一节。 |
| 相关运行 | 同一环境中的其他 Cloud Agents；未附加已保存环境时，为同一仓库上的其他 Cloud Agents |
| 环境 | 环境版本、完整环境配置、控制台 URL，以及生效的出站网络策略 |
| 转录 | 完整的用户-agent 对话，包含可用的工具调用 |
| Diff 元数据 | agent 是否改动了代码、改动量，以及是否打开了 PR |
| 安装日志 | 环境安装和镜像构建步骤的原始日志 |

#### 工具

取决于你的 MCP 客户端，工具名称可能带服务器前缀（例如 `cursor-cloud-run-info`）。底层工具如下：

| 工具 | 用途 |
| :-- | :-- |
| `run-info` | 获取当前运行的标识、元数据和 URL。从这里开始。 |
| `environment-info` | 获取当前运行的环境版本、配置、控制台 URL、生效的出站策略，以及该运行起始的 [Build](https://docs.grok.com/build/agents-window/cloud-agent/builds)。 |
| `get-events` | 列出当前运行的控制台事件，最早的在前。 |
| `rename-chat` | 重命名当前运行的对话。新标题最多 200 个字符，显示在 agents 列表和对话标题栏中。 |
| `list-cloud-agents` | 浏览此环境中对你可见的 Cloud Agent 运行。可按来源、状态、日期、代码改动、PR 创建和归档状态筛选。 |
| `batch-fetch-details` | 获取特定运行 ID（`bcId`）的详情。可通过 `include_events` 可选地包含转录、diff 元数据、安装日志、环境信息和运行事件（为每个运行写入 `events.json`；每批最多 50 个运行）。 |
| `get-automation` | 根据自动化 ID 获取其名称、所有者等详情。 |
| `list-environment-builds` | 列出当前环境的近期 [Builds](https://docs.grok.com/build/agents-window/cloud-agent/builds) 并检查其状态。 |
| `environment-build-logs` | 下载某个 Build 的安装和设置日志。 |
| `trigger-environment-build` | 使用当前配置或提议的安装和启动命令运行一次测试 Build。 |
| `propose-environment-json` | 展示安装和启动命令供你在保存环境之前审阅。 |
| `take-environment-snapshot` | 在 agent 验证其环境设置后为机器拍摄快照。 |
| `check-environment-snapshot` | 检查环境快照是否就绪。 |
| `request-environment-setup-actions` | 请求需要用户执行的阻塞环境设置的操作，例如添加 secret。 |

来自 `get-events` 和带 `include_events` 的 `batch-fetch-details` 的控制台事件 `kind` 值如下：

| `kind` | 含义 |
| :-- | :-- |
| `setup_started` | 环境设置开始。 |
| `setup_completed` | 环境设置完成。 |
| `setup_failed` | 环境设置失败。 |
| `pr_created` | Pull request 已打开。 |
| `pr_creation_failed` | Pull request 创建失败。 |
| `artifact_created` | Walkthrough artifact 已上传。 |
| `mcp_auth_error` | MCP 服务器认证失败；其工具被跳过，运行继续。 |

典型的诊断流程是 `run-info` → `get-events` → `environment-info` → `list-cloud-agents` → `batch-fetch-details`（需要其他运行的控制台事件时设置 `include_events`）。

## 订阅

Agent 任务很少在最后一次提交时结束。CI 还得通过。审阅者会留评论。队友需要在 Slack 中回答问题。订阅让云 agent 等待这些事件，并在事件发生时继续工作，无需你再次提示。

Agent 订阅一个事件源，结束自己的轮次，并在匹配的事件到达时唤醒。事件会作为跟进消息落入同一对话，因此 agent 带着完整上下文继续：

* 打开 PR，然后响应审阅意见和 CI 失败
* 在 Slack 中提问，等有人回复后继续
* 用定时器回查一个长时间运行的任务

要订阅，在提示词中描述要等待什么。例如「打开一个 PR 并保持 CI 通过」或「在 #releases 中询问并等待批准」。你也可以调用内置的 `/subscribe` 技能，它的工作方式相同：告诉它要关注什么，agent 会选择合适的订阅。

Agent 可以订阅以下集成的事件：

| 集成 | 事件 |
| :-- | :-- |
| GitHub | 单个 PR 的 pull request 活动（评论、审阅和生命周期变化），以及分支上的 CI 结果。使用 [GitHub 集成](https://docs.grok.com/build/agents-window/integrations/github)。 |
| Slack | 线程中的回复和频道中的消息。使用 [Slack 集成](https://docs.grok.com/build/agents-window/integrations/slack)。 |
| Linear | issue 创建或状态变化，以及 issue 上的新评论。使用 [Linear 集成](https://docs.grok.com/build/agents-window/integrations/linear)。 |
| 定时器 | 某个时间点：延迟后的一次性提醒，或循环的 cron 计划。循环也可以使用内置的 [`/loop`](https://docs.grok.com/build/agents-window/skills#built-in-grok-build-skills) 技能。 |

### 订阅如何工作

* 订阅属于单个 agent 对话。事件会以跟进消息唤醒该 agent。
* 突发事件会合并。短时间内到达的多个事件可以只唤醒 agent 一次，agent 在行动前会重新读取来源（PR、线程或 issue）。
* 订阅最长持续 180 天。等待结束后，agent 也会自行取消订阅。
* 订阅需要一个由个人拥有的 agent。由[服务账号](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)拥有的 agent，包括设置为 [Run as: Service account](https://docs.grok.com/build/agents-window/cloud-agent/automations#run-as) 的自动化，不会获得 `/subscribe` 技能或订阅工具。

### GitHub CI 订阅

CI 订阅会等到该提交上的所有检查都完成后，交付一个提交级的结果：成功，或失败并附带失败检查的名称。

有些检查会长时间处于待处理状态，例如等待人工批准时。单个待处理的检查会挡住整个结果，agent 会继续等待。

用 GitHub 的 [`action_required`](https://docs.github.com/en/rest/checks/runs#create-a-check-run) 结论结束这些检查，而不是让它们保持待处理。检查会完成，但仍需要采取行动；如果是必需检查，仍会阻止合并，因此 CI 订阅可以交付结果，同时合并仍受保护。

## 修复 CI 失败

Cloud Agents 会自动尝试修复其创建的 PR 中的 CI 失败。目前仅支持 GitHub Actions。

在以下情况下，Cloud Agents 会跳过自动 CI 跟进：

* 你已向分支推送了新提交；云 agent 不会自动修复人工提交上的 CI 失败。
* 你已向 agent 发送了跟进消息。
* 同一检查已在 PR 的基础提交上失败。
* 该 PR 已经有 10 次 CI 失败跟进。

要对你所有的个人 Cloud Agents 禁用此功能，请前往 [Grok Dashboard → Cloud Agents → My Settings](https://grok.com/dashboard/cloud-agents) 并关闭 "Automatically fix CI Failures" 选项。

要对某个特定 Cloud Agent PR 禁用此功能，可以在 PR 上评论 `@cursor autofix off`。要重新启用，评论 `@cursor autofix on`。

如果你希望云 agent 修复你自己 PR 中的 CI 失败，只需像平常一样在评论中标记 Grok Build 请它处理。例如 `@cursor please fix the CI failures` 或 `@cursor fix the CI lint check failure`。

> [!NOTE]
>
> 自动修复 CI 失败在 Teams 和 Enterprise 方案中提供。其他方案中，请让云 agent 监控并修复 PR 上的 CI 失败。

## OIDC 身份令牌

托管的 Cloud Agent VM 可以从本地 socket 签发短期 OIDC JWT。Agent 使用它们来担任云角色或调用内部 API，而无需存储长期密钥。见 [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity)。

## Agent 元数据

同一个 socket 还提供 [agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)。Agent、hooks 和脚本可以以纯文本读取 agent id、所有者、当前轮次和工作区。
