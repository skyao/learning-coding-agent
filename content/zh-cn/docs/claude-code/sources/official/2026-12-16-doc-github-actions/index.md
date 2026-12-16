---
title: "文档：Claude Code GitHub Actions"
linkTitle: "GitHub Actions"
date: 2026-12-16
originalTitle: "Claude Code GitHub Actions"
sourceUrl: "https://code.claude.com/docs/en/github-actions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code GitHub Actions 是一个 GitHub Action，在仓库的 GitHub Actions 工作流中运行 Claude Code：在 PR 或 issue 评论中提及 `@claude` 即可分析代码、实现修改并推送提交，也可以传入 `prompt` 自动响应任意 GitHub 事件。它支持快速设置（`/install-github-app`，仅支持 github.com 仓库）和手动设置，需要通过 `ANTHROPIC_API_KEY` 或 `CLAUDE_CODE_OAUTH_TOKEN` 认证，并可在组织层面统一安装 Claude GitHub App，或用 OIDC 工作负载身份联合会话免去长期密钥。该 Action 根据工作流是否提供 `prompt` 自动区分交互模式与自动化模式，两种模式都会检查触发者的仓库写权限并拒绝 bot 触发，除非将其列入 `allowed_bots`。文档给出 `@claude` 响应、运行 skill（含 code-review 插件）、定时任务等示例，并说明成本控制、云提供商（Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry）配置及从 `@beta` 升级到 `@v1` 的步骤。

**保留理由**：提供 GitHub Actions 集成的完整配置与权限模型：交互/自动化模式判定、触发者写权限与 bot 过滤检查、GitHub App 权限表、工作负载身份联合输入项和迁移映射。

---

> 在 GitHub Actions 工作流中运行 Claude Code，以响应 @claude 提及、自动化任务，并将 issue 转化为 pull request

[Claude Code GitHub Actions](https://github.com/anthropics/claude-code-action) 是一个 GitHub Action，可在你的仓库工作流中运行 Claude Code。在 pull request 或 issue 评论中提及 `@claude`，让 Claude 分析代码、实现修改并推送提交。你也可以给 Claude Code GitHub Action 提供提示词，让它在任意 GitHub 事件上自动运行。用它可以把 issue 转化为 pull request、通过评论修复 bug，或自动化重复性任务。

有多个产品共用 Claude Code 这个名称。本页介绍 `claude-code-action` 工作流集成，你通过在仓库中配置工作流文件来使用它。相关产品见：

* [代码审查（Code Review）](https://code.claude.com/docs/en/code-review.md)：自动审查每个 pull request，无需编写工作流
* [云端 Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web.md)：在云基础设施而非你的机器上运行的 Claude Code 会话
* [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md)：GitHub Actions 之外的自定义自动化。Claude Code GitHub Action 基于该 SDK 构建
* [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md)：搭配自托管 GitHub 的 Claude Code

## 设置

你可以通过以下两种方式之一设置 Claude Code GitHub Action：

* **快速设置（Quick setup）**：在 Claude Code 中运行 `/install-github-app`，它会为你设置认证密钥和工作流文件
* **手动设置（Manual setup）**：安装应用、添加密钥，并自己把工作流文件复制到仓库中。如果你不在本地运行 Claude Code、命令失败，或想完全控制工作流文件，请使用这种方式

两种方式都需要你拥有该仓库的管理员访问权限。

### 快速设置

`/install-github-app` 仅适用于 github.com 仓库。如果你的仓库的 git remote 位于 gitlab.com 或 bitbucket.org，该命令会打印提示并退出，不会启动设置。要从 GitLab 流水线运行 Claude Code，请参见 [Claude Code GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md)。

快速设置期间，你在浏览器中安装 Claude GitHub App，然后创建并合并一个 pull request。

**1. 登录 GitHub CLI**

安装 [GitHub CLI](https://cli.github.com)。如果尚未登录，在 shell 中运行 `gh auth login`。

**2. 从 Claude Code 启动设置**

在 shell 中，于你想连接的仓库里运行 `claude`。在 Claude Code 提示符下运行 `/install-github-app`。

如果设置报告缺少 GitHub CLI 权限，请运行它打印的命令并重新开始。

**3. 安装 Claude GitHub App**

当 [Claude GitHub App](https://github.com/apps/claude) 页面在浏览器中打开时，安装应用并授予它对仓库的访问权限。然后返回 Claude Code 并按 Enter。

**4. 选择工作流**

选择 **Set up GitHub Actions workflows**。若想只安装应用到此为止，请拒绝工作流设置，之后再运行 `/install-github-app`。

在工作流列表中，如果不需要两者，取消选择 `@claude` 提及工作流或 pull request 审查工作流。

如果仓库已有 `claude.yml` 工作流文件，更新提示会取代工作流列表。要保留你的文件，选择 **Skip workflow update (configure secrets only)**，然后跳过 pull request 步骤。

**5. 为工作流选择凭据**

当被询问时，在「用 Claude 订阅创建长期有效的 token」和「粘贴 API 密钥」之间选择。如果 Claude Code 已有 API 密钥，你会跳过此问题并直接使用该密钥。

默认情况下，Claude Code 会将凭据保存为仓库密钥：API 密钥命名为 `ANTHROPIC_API_KEY`，订阅 token 命名为 `CLAUDE_CODE_OAUTH_TOKEN`。

**6. 确认更改**

当 Claude Code 列出计划对仓库所做的更改时，选择 **Yes, make these changes**。

**7. 创建并合并 pull request**

Claude Code 会推送包含工作流文件的分支（已设置为使用你的密钥），并打开 GitHub，显示一个等待你创建的 pull request。创建并合并该 pull request 即可启用工作流。要测试提及功能，请在 issue 评论中标记 `@claude`。

要在设置中途停止，在 Claude Code 中按 Esc。Claude Code 会完成已开始写入仓库的更改，不会启动新的更改。结束消息会列出仓库中已经发生的事情，例如已推送的分支或已保存的密钥。

如果你选择审查工作流，Claude 会在 pull request 本身发布每条审查：在它发现的每个问题上发布行内评论；未发现问题时发布一条摘要评论。Claude 会跳过一些 pull request，例如草稿。[审查工作流示例](#run-a-skill)使用相同的 skill 并列出了这些情况。在 v2.1.229 之前，Claude 只把审查写入工作流运行日志。

要更新在 v2.1.229 之前创建的审查工作流文件，请添加：

* 在 `prompt` 行添加 `--comment`，如[审查示例](#run-a-skill)所示
* 示例中的 `claude_args` 行

> [!NOTE]
>
> * 安装 GitHub App 时，你会授予它多项权限。完整列表见 [GitHub App 权限](#github-app-permissions)
> * 快速设置适用于 Claude API 和 Claude 订阅。如果你使用 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry，请参见[将 Claude Code GitHub Actions 与云提供商配合使用](https://code.claude.com/docs/en/github-actions-cloud-providers.md)

### 手动设置

若要在不运行 `/install-github-app` 的情况下配置 Claude Code GitHub Action，请安装应用、添加密钥，并自行复制工作流文件：

**1. 安装 Claude GitHub App**

将 [Claude GitHub App](https://github.com/apps/claude) 安装到你的仓库。Claude Code GitHub Action 依赖该应用的以下三项权限：

* **Contents**：读写，以便 Claude 修改仓库文件
* **Issues**：读写，以便 Claude 响应 issue
* **Pull requests**：读写，以便 Claude 创建 PR 并推送更改

安装期间，你还会授予其他 Claude 功能使用的权限。完整列表见 [GitHub App 权限](#github-app-permissions)。

**2. 添加认证密钥**

根据你的认证方式，将以下密钥之一添加到仓库。参见 GitHub 关于[在 GitHub Actions 中使用密钥](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)的指南。

* `ANTHROPIC_API_KEY`：来自 [Claude Console](https://platform.claude.com) 的 Claude API 密钥
* `CLAUDE_CODE_OAUTH_TOKEN`：用于通过 Claude 订阅认证的 OAuth token，适用于 Pro、Max、Ultra、Team 和 Enterprise 计划。可在本地运行 `claude setup-token` 生成。参见[生成长效 token](https://code.claude.com/docs/en/authentication.md#generate-a-long-lived-token)

在工作流文件中，将密钥传给对应的输入项：API 密钥使用 `anthropic_api_key`，OAuth token 使用 `claude_code_oauth_token`。

**3. 复制工作流文件**

将 [examples/claude.yml](https://github.com/anthropics/claude-code-action/blob/main/examples/claude.yml) 复制到仓库的 `.github/workflows/` 目录。该文件是一个可用的工作流，而不只是示例。按原样提交后，只要有人在 issue 或 pull request 中提及 `@claude`，Claude 就会响应，并使用 `ANTHROPIC_API_KEY` 密钥认证。如果你添加的是 `CLAUDE_CODE_OAUTH_TOKEN`，请将工作流中的 `anthropic_api_key` 行改为 `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}`。

> [!TIP]
>
> 设置完成后，在 issue 或 PR 评论中标记 `@claude` 来测试 Claude Code GitHub Action。

### 为组织设置

通过快速设置或手动设置，你一次配置一个仓库。要在整个组织推行 Claude Code GitHub Action，请执行以下操作：

* 在组织级别安装一次 [Claude GitHub App](https://github.com/apps/claude)，选择所有仓库或选定列表
* 将认证密钥存储为组织级 Actions 密钥，这样每个仓库无需各自保存一份
* 将工作流文件添加到每个应运行 Claude Code GitHub Action 的仓库，或将其定义为[可复用工作流](https://docs.github.com/en/actions/using-workflows/reusing-workflows)，由每个仓库调用

对于跨仓库共享的密钥，请使用来自 [Claude Console](https://platform.claude.com) 的 API 密钥认证，而不是 OAuth token，因为 OAuth token 绑定到运行 `claude setup-token` 的那个人的订阅。

如果完全不希望存储长期有效的密钥，请通过工作负载身份联合（workload identity federation）进行认证：Claude Code GitHub Action 用工作流的 GitHub OpenID Connect（OIDC）token 向 Claude Console 服务账号换取 Claude API 访问权限。设置以下输入项：

* `anthropic_federation_rule_id`：联合会话规则 ID，`fdrl_...`
* `anthropic_organization_id`：你的 Anthropic 组织 ID
* `anthropic_service_account_id`：服务账号 ID，`svac_...`。可选，因为你在 Console 中创建的联合会话规则已经指向一个服务账号
* `anthropic_workspace_id`：工作区 ID，`wrkspc_...`。当联合会话规则指向单个工作区时可选

为工作流授予 `id-token: write` 权限，即使你传入自己的 `github_token`，Claude Code GitHub Action 进行联合会话交换时也需要该权限。Console 侧的配置见 [Claude Code GitHub Action 设置指南](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md)。

关于安全审查中的数据处置和保留问题，见[数据使用](https://code.claude.com/docs/en/data-usage.md)和[安全](https://code.claude.com/docs/en/security.md)。

### 卸载

要移除 Claude Code GitHub Action，请撤销与你的安装方式相对应的每一项设置：

* **工作流文件**：从 `.github/workflows/` 删除使用 `anthropics/claude-code-action` 的工作流。如果你使用快速设置，查找 `claude.yml`，若选择了审查工作流，还包括 `claude-code-review.yml`。删除工作流后，Claude Code GitHub Action 不再运行
* **密钥**：从仓库删除 `ANTHROPIC_API_KEY` 或 `CLAUDE_CODE_OAUTH_TOKEN` 密钥；如果你跨仓库[共享了它](#set-up-for-an-organization)，还要从组织级 Actions 密钥中删除。删除密钥后，其中保存的凭据仍然有效。要彻底停用 API 密钥，还需在 [Claude Console](https://platform.claude.com) 中删除该密钥
* **GitHub App**：在仓库或组织的 GitHub Apps 设置中卸载 Claude GitHub App，但仅当你没有将其用于其他 Claude 功能（如 Code Review 或 Web 自动修复）时

如果你配置了[云提供商](https://code.claude.com/docs/en/github-actions-cloud-providers.md)，还需删除提供商密钥，例如 `AWS_ROLE_TO_ASSUME`、`GCP_*` 密钥或 `AZURE_*` 密钥，并卸载自定义 GitHub App 及其 `APP_ID` 和 `APP_PRIVATE_KEY` 密钥。

### GitHub App 权限

[Claude GitHub App](https://github.com/apps/claude) 由所有与 GitHub 集成的 Claude 功能共用，包括 Claude Code GitHub Action、[Code Review](https://code.claude.com/docs/en/code-review.md)，以及云会话中的[pull request 自动修复](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests)。一个 GitHub App 只有一组覆盖其所有功能的权限，因此这组权限包含一些 Claude Code GitHub Action 未使用的权限。

安装应用时，你会授予以下权限：

| 权限 | 访问级别 |
| - | - |
| Actions | 读写 |
| Administration | 读 |
| Checks | 读写 |
| Contents | 读写 |
| Dependabot alerts | 读 |
| Discussions | 读写 |
| Issues | 读写 |
| Members | 读 |
| Merge queues | 读 |
| Metadata | 读 |
| Pull requests | 读写 |
| Repository creation | 读写 |
| Repository hooks | 读写 |
| Statuses | 读 |
| Workflows | 读写 |

权限集也可能先于使用它的功能发生变化。当应用请求以前没有的权限时，GitHub 会提示账号所有者（组织安装则为组织所有者）批准，批准前安装保持旧权限。例如，当 Actions 访问从读变为读写时，应用可以重新运行工作流而不只是查看运行和日志，因此 GitHub 会请所有者批准该变更。

安装应用时，你接受其完整权限集。GitHub 不允许接受子集。如果你的组织只要求 Claude Code GitHub Action 使用的权限，请按照 [Claude Code GitHub Action 设置指南](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md)创建具有 Contents、Issues 和 Pull requests 权限的自定义 GitHub App。自定义应用只涵盖 Claude Code GitHub Action。Code Review 和 Web 自动修复仍然需要官方应用。

关于 Claude Code GitHub Action 如何限制 Claude 使用这些权限可执行的操作，详见[安全文档](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)。

## 交互模式和自动化模式

Claude Code GitHub Action 根据你的工作流配置判断如何运行：

* **交互模式（Interactive mode）**：当工作流未提供 `prompt` 输入时，Claude 等待触发短语（默认 `@claude`），出现在 issue 或 pull request 评论、pull request 审查，或新打开的 issue 正文或标题中，然后响应该请求。进度和结果以评论形式显示在触发用的 issue 或 PR 上。
* **自动化模式（Automation mode）**：当工作流提供 `prompt` 输入时，Claude 无需等待提及即可运行，仅受[谁可以触发运行](#who-can-trigger-runs)中的检查约束。默认情况下，结果出现在工作流运行日志中而不是评论中。当提示词指示 Claude 发帖，且它拥有可发帖的工具时，Claude 可以发到 issue 或 pull request，如[代码审查示例](#run-a-skill)所示。

### 谁可以触发运行

在两种模式下，Claude Code GitHub Action 都会在 Claude 启动前对触发者运行两项检查，任一检查拒绝则运行失败：

* **写权限**：在 issue 和 pull request 事件上，触发用户必须对仓库具有写权限。要允许没有写权限的特定用户，请设置 `allowed_non_write_users` 并传入你自己的 `github_token` 输入项。没有用户操作者的事件（例如 `schedule` 触发器）跳过此检查。
* **人类操作者**：在每个事件上，Claude Code GitHub Action 都会拒绝 bot 操作者，除非你在 `allowed_bots` 中列出它，以防止 bot 循环触发 Claude。该检查同样适用于定时运行：GitHub 会将其归属于某个仓库用户，通常是最后更改工作流 `cron` 计划的人。如果该用户是 bot，请将其列入 `allowed_bots`。

## 示例用例

[examples 目录](https://github.com/anthropics/claude-code-action/tree/main/examples)包含适用于不同场景的即用工作流。

本页示例展示 API 密钥认证。如果你使用 Claude 订阅认证，请将任何示例中的 `anthropic_api_key` 行替换为 `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}`。

### 响应 @claude 提及

此工作流以交互模式运行 Claude Code GitHub Action，因此只要有人在 issue 或 PR 评论中提及 `@claude`，Claude 就会响应。

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

此工作流中非样板的部分：

* `id-token: write`：Claude Code GitHub Action 默认的 GitHub App 认证所必需
* `actions: read`：让 Claude 可读取 PR 上的 CI 结果
* `actions/checkout`：为 Claude 提供仓库的本地副本以便在其中工作
* `if`：避免在未提及 `@claude` 的评论上启动运行器。Claude Code GitHub Action 在响应前也会自行检查触发短语

工作流就位后，在任何 issue 或 PR 评论中提及 `@claude` 并附上请求：

```text
@claude implement this feature based on the issue description
@claude how should I implement user authentication for this endpoint?
@claude fix the TypeError in the user dashboard component
```

Claude 会在同一 issue 或 PR 的评论中回复，并在工作过程中更新它。

### 运行 skill

`prompt` 输入除了纯文本，还接受 [skill](https://code.claude.com/docs/en/skills.md) 调用：

* 对于仓库 `.claude/skills/` 目录中的 skill，在 `anthropics/claude-code-action` 步骤之前运行 `actions/checkout` 使 skill 文件在运行器上可用，然后将 `/skill-name` 作为 `prompt` 传入。
* 对于打包在[插件（plugin）](https://code.claude.com/docs/en/plugins/overview.md)中的 skill，使用 `plugin_marketplaces` 和 `plugins` 输入项安装插件，然后将带命名空间的 `/plugin-name:skill-name` 作为 `prompt` 传入。`plugins` 输入接受 `plugin-name@marketplace-name`，其中 marketplace 名称来自 marketplace 自身的 manifest，而不是其仓库 URL。

以下工作流安装 `code-review` 插件，并在 pull request 被打开、更新、重新打开或标记为可审查时运行其 skill。它运行的插件与快速设置中的审查工作流相同。当你想自己控制提示词、模型和触发器时，使用类似的工作流。若无需维护工作流文件即可自动审查，请参见 [Code Review](https://code.claude.com/docs/en/code-review.md)。在公开仓库上，GitHub 会不向由 fork pull request 触发的运行提供密钥，因此审查只在来自同一仓库分支的 pull request 上运行。

```yaml
name: Code Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: "https://github.com/anthropics/claude-plugins-official.git"
          plugins: "code-review@claude-plugins-official"
          prompt: "/code-review:code-review --comment ${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
          claude_args: '--allowedTools "mcp__github_inline_comment__create_inline_comment"'
```

此工作流中有两行控制审查结果的去向：

* **`--comment`**：Claude 将审查发布在 pull request 上，对发现的每个问题发一条行内评论，未发现问题时发一条摘要评论。没有它，Claude 不发布任何内容，你在工作流运行日志中查看结果。
* **`claude_args`**：即使 skill 自身的 `allowed-tools` frontmatter 指定了同一个工具，也请保留这一行，因为只有当 `claude_args` 中的 `--allowedTools` 指定它时，Claude Code GitHub Action 才会启动发布行内评论的 MCP 服务器。

Claude 会跳过草稿和已关闭的 pull request、它判断不需要审查的 pull request（例如自动化或琐碎的）、以及已经有 Claude 评论的 pull request。

### 定时运行

要在 cron 计划上运行 Claude Code GitHub Action，添加 `schedule` 触发器和 `prompt` 输入。GitHub 只从默认分支运行定时工作流，并在公开仓库中 60 天无仓库活动后禁用该计划。

此工作流每天 09:00 UTC 在工作流运行日志中生成报告。它的 `claude_args` 行[传递 CLI 参数](#pass-cli-arguments)，用于选择模型并允许两个 GitHub MCP 工具。Claude 通过这些工具经 GitHub API 读取提交和 issue，因此你可以省略 checkout 步骤：

```yaml
name: Daily Report
on:
  schedule:
    - cron: "0 9 * * *"
jobs:
  report:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: read
      id-token: write
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Generate a summary of yesterday's commits and open issues"
          claude_args: |
            --model claude-opus-5-5
            --allowedTools "mcp__github__list_commits,mcp__github__list_issues"
```

## 最佳实践

### 在 CLAUDE.md 中定义项目标准

在仓库根目录创建 `CLAUDE.md` 文件，以定义代码风格指南、审查标准、项目专用规则和首选模式。Claude 在创建 PR 和响应请求时会遵循这些指南。详情见[记忆文档](https://code.claude.com/docs/en/memory.md)。

### 保护你的凭据

> [!WARNING]
>
> 切勿将 API 密钥或 OAuth token 直接提交到仓库。始终将它们保存为 GitHub Secrets，并在工作流中引用，例如 `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}`。

只向工作流授予它需要的权限，并在合并前审查 Claude 的更改。

有关包括权限和认证在内的安全指引，请参见 [Claude Code Action 安全文档](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)。

### 管理成本

每次运行消耗两类资源：

* **GitHub Actions 分钟数**：Claude Code GitHub Action 在 GitHub 托管的运行器上运行，会消耗你的 GitHub Actions 分钟数。价格和分钟数限制见 [GitHub 计费文档](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions)。
* **API token**：每次交互根据提示词和响应的长度、任务复杂度和代码库大小消耗 token。当前 token 费率见 [Claude 定价页](https://claude.com/platform/api)。如果你使用 OAuth token 认证，运行会消耗你的 Claude 订阅而不是 API 计费。

你可以通过给 Claude 更清晰的上下文以及限制每次运行的工作量来降低这两类成本：

* 编写具体的 `@claude` 请求，使 Claude 需要更少的轮次完成任务
* 使用 issue 模板预先提供上下文
* 保持 `CLAUDE.md` 简洁，因为 Claude 每次运行都会读取它
* 在 `claude_args` 中设置 `--max-turns` 限制迭代次数
* 设置工作流级超时，避免失控的任务
* 使用 GitHub 的并发控制限制并行运行

跨组织的用量跟踪见[分析仪表板](https://code.claude.com/docs/en/analytics.md)和[监控](https://code.claude.com/docs/en/monitoring-usage.md)。用量如何计量和计费见[成本](https://code.claude.com/docs/en/costs.md)。

## 使用云提供商

默认情况下，Claude Code GitHub Action 使用你的 API 密钥或 OAuth token 直接调用 Claude API。要通过你自己的云账号路由推理，请设置对应提供商的输入项，并按照[将 Claude Code GitHub Actions 与云提供商配合使用](https://code.claude.com/docs/en/github-actions-cloud-providers.md)操作：

* **Amazon Bedrock**：`use_bedrock: "true"`
* **Google Cloud's Agent Platform**：`use_vertex: "true"`
* **Microsoft Foundry**：`use_foundry: "true"`

在三种提供商下，你都通过 OIDC 身份联合而不是 Claude API 密钥进行认证，因此无需在仓库中存储静态云凭据。

## 故障排查

### Claude 不响应 @claude 命令

* 确认 GitHub App 已安装在仓库上
* 检查仓库已启用工作流
* 确保 API 密钥或 OAuth token 已设置在仓库密钥中
* 确认评论包含作为完整单词的 `@claude`，而不是 `/claude` 或 `@claude-bot`
* 确认评论用户对仓库具有写权限。例外情况见[谁可以触发运行](#who-can-trigger-runs)

### CI 不在 Claude 的提交上运行

* GitHub 不会为使用默认 `GITHUB_TOKEN` 创建的提交触发工作流。如果你向 Claude Code GitHub Action 传入了 `github_token: ${{ secrets.GITHUB_TOKEN }}`，请将其移除，使其改为以 Claude GitHub App 认证，或改传自定义应用 token
* 检查 CI 工作流的触发器是否包含 Claude 推送产生的事件，例如 `push` 或 `pull_request`

### 认证错误

* 在调试工作流之前，先在本地用 `claude` 测试 API 密钥或 OAuth token 是否有效
* 对于 Bedrock、Agent Platform 和 Foundry，见云提供商页面的[故障排查部分](https://code.claude.com/docs/en/github-actions-cloud-providers.md#troubleshooting)

更多解决方案见 Claude Code GitHub Action 的 [FAQ](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md)。

## 高级配置

### Action 参数

以下是最常用的输入项。每个都对应 `anthropics/claude-code-action` 步骤中的 `with:` 键。

| 参数 | 描述 | 是否必需 |
| - | - | - |
| `prompt` | 给 Claude 的指令，纯文本或 [skill](https://code.claude.com/docs/en/skills.md) 调用。省略时，Claude 改为响应[触发短语](#interactive-and-automation-modes) | 否 |
| `claude_args` | 传递给 Claude Code 的 CLI 参数 | 否 |
| `anthropic_api_key` | Claude API 密钥 | 用于 Claude API，除非你使用 `claude_code_oauth_token` 或[工作负载身份联合](#set-up-for-an-organization)。不用于 Bedrock、Agent Platform 或 Foundry |
| `claude_code_oauth_token` | 用于通过 Claude 订阅认证的 OAuth token，使用 `claude setup-token` 生成 | 否 |
| `github_token` | 用于 GitHub 操作的 token。省略时，Claude Code GitHub Action 以 Claude GitHub App 认证 | 否 |
| `plugin_marketplaces` | 插件 marketplace 的 Git URL 列表，换行分隔 | 否 |
| `plugins` | 执行前要安装的插件名列表，换行分隔 | 否 |
| `settings` | Claude Code 设置，JSON 字符串或设置 JSON 文件的路径 | 否 |
| `trigger_phrase` | Claude 响应的触发短语。默认：`@claude` | 否 |
| `use_bedrock` | 使用 Amazon Bedrock 而非 Claude API | 否 |
| `use_vertex` | 使用 Google Cloud's Agent Platform 而非 Claude API | 否 |
| `use_foundry` | 使用 Microsoft Foundry 而非 Claude API | 否 |

完整输入列表见 Claude Code GitHub Action 的[配置参考](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#inputs)。

### 传递 CLI 参数

`claude_args` 参数接受任何 [Claude Code CLI 参数](https://code.claude.com/docs/en/cli-reference.md)：

```yaml
claude_args: "--max-turns 5 --model claude-sonnet-5 --mcp-config /path/to/config.json"
```

常用参数：

* `--max-turns`：限制对话轮次数
* `--model`：要使用的模型，例如 `claude-sonnet-5`。不传此参数时，Claude Code GitHub Action 使用 Claude Code 的[默认模型](https://code.claude.com/docs/en/model-config.md)
* `--mcp-config`：[MCP 配置](https://code.claude.com/docs/en/mcp.md)的路径
* `--allowedTools`：预先批准的工具的逗号分隔列表。别名 `--allowed-tools` 同样有效
* `--debug`：启用调试输出

要通过设置预先批准内置工具，请在 `settings` 输入中添加一条 [`permissions.allow` 规则](https://code.claude.com/docs/en/permissions#permission-rule-syntax)。

## 从 beta 升级

如果你的工作流仍引用 `anthropics/claude-code-action@beta`，请将其更新到 v1：

1. 在 `uses` 行中将 `@beta` 改为 `@v1`
2. 移除 `mode` 输入，因为 Claude Code GitHub Action 现在会[自动检测模式](#interactive-and-automation-modes)
3. 用 `prompt` 替换 `direct_prompt`
4. 将 `max_turns` 和 `model` 等 CLI 选项移入 `claude_args`。`custom_instructions` 没有同名标志，改为 `--append-system-prompt`

完整输入映射和前后对照示例见[迁移指南](https://github.com/anthropics/claude-code-action/blob/main/docs/migration-guide.md)。

## 下一步

* [将 Claude Code GitHub Actions 与云提供商配合使用](https://code.claude.com/docs/en/github-actions-cloud-providers.md)：通过 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry 路由推理
* [配置参考](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#inputs)：action 输入的完整列表
* [示例目录](https://github.com/anthropics/claude-code-action/tree/main/examples)：适用于更多场景的即用工作流
* [Code Review](https://code.claude.com/docs/en/code-review.md)：无需维护工作流文件的自动 pull request 审查
