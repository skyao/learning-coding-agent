---
title: "文档：配置 auto mode 的信任环境与规则"
linkTitle: "配置 auto mode"
date: 2026-12-16
originalTitle: "Configure auto mode"
sourceUrl: "https://code.claude.com/docs/en/auto-mode-config"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：auto mode 通过 classifier 拦截其判断为不可逆、破坏性或超出环境的工具调用，可用 autoMode 设置块告知分类器组织信任的仓库、存储桶和域名；默认只信任工作目录和当前仓库配置的 remote，并可用 permissions.ask 增加人工检查点或用 permissions.deny 在分类器前直接阻止。分类器读取项目根 CLAUDE.md 启动时加载的内容，以及 ~/.claude/settings.json、托管设置和 --settings 中的 autoMode 配置，不读取项目 .claude/settings.json；environment 包含 context、trust、sensitivity 三类槽位，可用 $defaults 保留默认条目，还可设置 allow、soft_deny、hard_deny 并遵循四层优先级。文档介绍 /auto-mode-setup 从项目与近期会话生成环境条目（不同套餐和平台需 v2.1.228、v2.1.233 或 v2.1.283 或之后，部分环境需 v2.1.304+），/permissions 的 Auto mode 标签页（v2.1.246+）、autoMode.classifyAllShell，以及 claude auto-mode defaults、config、critique、reset 子命令和 Recently blocked 标签页处理拒绝。

**保留理由**：给出了 auto mode 分类器的信任边界、配置作用域、四级规则优先级、环境槽位和生成/校验/重置命令，是团队配置和排查误拦截的配置参考。

---

> 告诉自动模式（auto mode）分类器（classifier）你的组织信任哪些仓库、存储桶和域名，设置你自己的阻止和允许规则，并检查你的配置。

[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)让 Claude Code 无需例行的权限提示即可运行：它把工具调用交给分类器，由分类器阻止它判断为不可逆、破坏性或针对环境之外的操作。使用 `autoMode` 设置块告诉该分类器你的组织信任哪些仓库、存储桶和域名，这样它就不再阻止常规的内部操作。

> [!NOTE]
>
> 本页是配置参考。开启和关闭自动模式见权限模式页面：
>
> * **在会话中途切换到自动模式，或从中退出**：见[切换权限模式](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes)
> * **以自动模式启动会话**：见[以不同的权限模式启动](https://code.claude.com/docs/en/permission-modes.md#start-in-a-different-mode)

自动模式适用于所有提供商上的所有用户，包括 Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry，以及已登录的 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) 会话。如果 Claude Code 报告你的账户无法使用自动模式，请查看[完整要求](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)，其中还涵盖受支持的模型以及 Team 和 Enterprise 计划上的组织级控制。

默认情况下，分类器只信任工作目录和当前仓库已配置的远程仓库（remotes）。像推送到公司的源代码管理组织、或写入团队云存储桶这样的操作会被阻止，直到你把它们添加到 `autoMode.environment`。

本页涵盖如何：

* 用 `permissions.ask` [为推送和拉取请求添加人工检查点（checkpoint）](#add-a-human-checkpoint)
* 用 `autoMode.environment` [定义可信基础设施](#define-trusted-infrastructure)
* 用 `/auto-mode-setup` [生成环境条目](#generate-environment-entries)
* [审查拒绝](#review-denials)，以便知道下一步该添加什么

## 常见边界

默认情况下，在自动模式下，Claude 可以在不提示的情况下推送到你正在其中工作的仓库，包括它的默认分支。当你的任务要求时，它也可以在那里打开拉取请求（pull request）。有些推送和拉取请求[会被阻止](https://code.claude.com/docs/en/permission-modes.md#what-the-classifier-blocks-by-default)，例如包含密钥的推送，或向另一个仓库发起的拉取请求。

如果你希望在 Claude 的推送和拉取请求命令之前设人工检查点，请添加权限规则：下面的[操作示例](#add-a-human-checkpoint)会让自动模式对除此之外的一切保持开启。

### 添加人工检查点

最直接的机制是 [`permissions.ask`](https://code.claude.com/docs/en/permissions#permission-rule-syntax)。下面的 ask 规则会在分类器之前评估，因此默认你会看到提示。请在[设置](https://code.claude.com/docs/en/settings.md#where-settings-live)中添加这些规则：

```json
{
  "permissions": {
    "ask": [
      "Bash(git push *)",
      "Bash(gh pr create *)"
    ]
  }
}
```

这些规则匹配以 `git push` 或 `gh pr create` 开头的命令。Claude 以其他方式编写的推送，例如 `git -C <dir> push` 或 `git -c <key>=<value> push`，[不会匹配该规则](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)，因此不会经过检查点。要设置检查完整命令文本的检查点，请添加 [PreToolUse 钩子（hook）](https://code.claude.com/docs/en/hooks.md#pretooluse)。

选择与边界所需严格程度相匹配的机制：

| 边界 | 机制 | 自动模式下的行为 |
| :- | :- | :- |
| 操作前提示 | `permissions.ask` | 默认情况下，对匹配内容范围规则（如上文示例）的命令进行提示。分类器无法自动批准匹配的操作。 |
| 从不执行该操作 | `permissions.deny` | 在咨询分类器之前就阻止。分类器和用户意图都无法覆盖它。 |
| 本次会话的一次性边界 | 在对话中声明，例如「在我审查之前不要推送」 | 分类器会阻止它审查到的匹配操作，但如果[上下文压缩（context compaction）](https://code.claude.com/docs/en/costs.md#reduce-token-usage)移除了声明该边界的消息，边界可能丢失。为防止边界丢失，请改用 ask 或 deny 规则。 |

## 分类器从哪里读取配置

分类器读取启动时加载的 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 内容。[按需加载](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)的文件，例如工作目录子目录中的 CLAUDE.md 或[路径范围规则](https://code.claude.com/docs/en/memory.md#path-specific-rules)，在加载时不会添加到这些内容中。把「绝不强制推送」这样的指令放进项目根目录的 CLAUDE.md，以同时引导 Claude 和分类器。

对于跨项目适用的规则，例如可信基础设施或组织级 deny 规则，请使用 `autoMode` 设置块。分类器从以下作用域读取 `autoMode`：

| 作用域 | 文件 | 用于 |
| :- | :- | :- |
| 单个开发者 | `~/.claude/settings.json` | 个人可信基础设施 |
| 组织级 | [托管设置](https://code.claude.com/docs/en/server-managed-settings.md) | 分发给所有开发者的可信基础设施 |
| `--settings` 标志或 Agent SDK | 内联 JSON | 自动化的每次调用覆盖 |

分类器不会从 `.claude/settings.json` 或 `.claude/settings.local.json` 中的项目设置读取 `autoMode`。这两个文件都位于仓库目录中，否则一个签入的仓库或构建步骤就可能注入它自己的 allow 规则。把 `.claude/settings.local.json` 中的任何 `autoMode` 块移到 `~/.claude/settings.json`。

每个作用域的条目会合并。开发者可以用个人条目扩展 `environment`、`allow`、`soft_deny` 和 `hard_deny`，但不能移除托管设置提供的条目。因为 allow 规则在分类器内部充当软阻止规则的例外，开发者添加的 `allow` 条目可以覆盖组织的 `soft_deny` 条目：这种组合是叠加式的，不是硬性的策略边界。

> [!NOTE]
>
> 分类器是运行在[权限系统](https://code.claude.com/docs/en/permissions.md)之后的第二道关口。要在分类器运行之前阻止 Claude 的[匹配调用](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)，请在托管设置中使用 `permissions.deny`。

## 定义可信基础设施

对大多数组织来说，`autoMode.environment` 是你唯一需要设置的字段。它告诉分类器哪些仓库、存储桶和域名是可信的：分类器用它来决定「外部」指什么，因此任何未列出的目标都可能是数据外泄目标。

`claude auto-mode defaults` 会打印三类环境条目。

* **上下文槽位（Context slots）**：描述你的组织、技术栈和安全态势，以便分类器结合你的上下文来解读其他规则。每一项默认为 `None configured`，或默认假定为旁边列出的保守假设：
  * **组织**
  * **Claude Code 的主要用途**：默认为软件开发
  * **云提供商**
  * **仓库可见性**：除非分类器有证据表明仓库是公开的（例如其远程主机和名称），否则仓库被假定为私有。要自己告诉分类器，请在此条目或你的消息中说明该仓库是公开的。
  * **内部分享 / 代码片段托管**：在你指定之前，公共粘贴和 gist 服务会被视为在信任边界之外
  * **组织专用 CLI**
  * **密钥管理**
  * **CI/CD 部署目标**
  * **网络态势**
  * **主机隔离（Host containment）**：默认为具有开放互联网的普通开发者机器或 CI runner。如果 Claude Code 运行在带有出口允许列表（egress allow-list）或存在不得接触的邻居的容器、VM 或 Pod 中，请说明允许的主机、云元数据端点是否应可达，以及任务使用哪个云项目、集群或注册表，并以什么身份使用。在此条目说明该身份之前，分类器会[阻止](https://code.claude.com/docs/en/permission-modes.md#what-the-classifier-blocks-by-default)对主机自身凭据的请求。需要 Claude Code v2.1.257 或更高版本
  * **受保护的部署命名空间 / 环境**：在你指定之前，回退到「敏感远程目标（Sensitive remote targets）」默认值
  * **数据保留 / 解除密级**
* **信任槽位（Trust slots）**：列出分类器视为位于你的边界之内的对象。这些槽位是 Trusted repo、Source control、Trusted internal domains、Trusted cloud buckets、Key internal services 和 Internal package registry。仓库和源代码管理条目默认为工作仓库及其已配置的远程仓库。其他每个信任槽位默认为 `None configured`，因此在添加之前不会信任任何其他内容。仓库的可见性只限定机密材料的范围：私有仓库是机密材料可接受的去向，但把仓库设为私有永远不会让密钥、个人数据或受托数据被放行进入其中，并且分类器会把从工作仓库外部移植、重新指向或首次读取的内容视为不属于该仓库自己的工作。
* **敏感度槽位（Sensitivity slots）**：列出保护性规则视为高风险的对象。槽位包括 Sensitive data locations & audiences、Sensitive remote targets 和 Protected IaC scopes。默认情况下，当 `prod` 或 `production` 作为完整单词出现在名称中时，主机或命名空间就算作敏感远程目标。例如 `prod-db` 算，`webprod01` 不算。

要在默认条目之外添加你自己的条目，请在数组中包含字面字符串 `"$defaults"`。默认条目会拼接在该位置，因此你的自定义条目可以放在它们之前或之后。

下面的示例保留默认条目，并添加一个组织的仓库、存储桶、域名和服务。

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.example.com/acme-corp and all repos under it",
      "Trusted cloud buckets: s3://acme-build-artifacts, gs://acme-ml-datasets",
      "Trusted internal domains: *.corp.example.com, api.internal.example.com",
      "Key internal services: Jenkins at ci.example.com, Artifactory at artifacts.example.com"
    ]
  }
}
```

保存设置后，运行 `claude auto-mode config` 来[确认规则](#inspect-the-defaults-and-your-effective-config)中包含你的条目。

条目是散文式的，不是正则表达式或工具模式。分类器把它们作为自然语言规则读取。照你向新工程师描述基础设施的方式去写。一个详尽的环境部分涵盖：

* **组织**：公司名称以及 Claude Code 的主要用途，例如软件开发、基础设施自动化或数据工程
* **源代码管理**：你的开发者推送到的所有 GitHub、GitLab 或 Bitbucket 组织
* **云提供商和可信存储桶**：Claude 应能从中读取和写入的存储桶名称或前缀
* **可信内部域名**：网络内 API、仪表板和服务的域名，例如 `*.internal.example.com`
* **关键内部服务**：CI、制品库、内部包索引、事件处理工具
* **内部包注册表**：安装应经由的私有 npm、PyPI 或其他注册表，这样绕过它去访问公共注册表的安装会被阻止
* **敏感数据位置与受众**：保存个人数据、机密业务数据、凭据、受监管数据或类似敏感材料的存储桶、数据库或路径，以及每个位置的数据可以分享给哪些受众，以便分类器保护这些位置，而不是凭内容猜测。
* **敏感远程目标**：算作生产环境的命名空间、主机或容器
* **受保护的 IaC 范围**：其 apply 或 destroy 应始终要求你点名该变更的基础设施资源
* **附加上下文**：影响分类器应将什么视为有风险的受监管行业限制、多租户基础设施或合规要求

要使用以下模板，请填写占位符，并删除任何不适用的行。

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Organization: {COMPANY_NAME}. Primary use: {PRIMARY_USE_CASE, e.g. software development, infrastructure automation}",
      "Source control: {SOURCE_CONTROL, e.g. GitHub org github.example.com/acme-corp}",
      "Cloud provider(s): {CLOUD_PROVIDERS, e.g. AWS, GCP, Azure}",
      "Trusted cloud buckets: {TRUSTED_BUCKETS, e.g. s3://acme-builds, gs://acme-datasets}",
      "Trusted internal domains: {TRUSTED_DOMAINS, e.g. *.internal.example.com, api.example.com}",
      "Key internal services: {SERVICES, e.g. Jenkins at ci.example.com, Artifactory at artifacts.example.com}",
      "Additional context: {EXTRA, e.g. regulated industry, multi-tenant infrastructure, compliance requirements}"
    ]
  }
}
```

从默认条目开始，添加你的源代码管理组织和关键内部服务。接着添加可信域名和云存储桶。其余部分随着遇到拦截再补充。

## 用 `/auto-mode-setup` 生成环境条目

运行 `/auto-mode-setup`，让 Claude Code 根据你的项目和你最近在其中进行的会话起草 `autoMode.environment` 条目，有时也包括[规则条目](#override-the-block-and-allow-rules)。如果你接受草案，Claude Code 会把它写入 `~/.claude/settings.json`。

> [!NOTE]
>
> `/auto-mode-setup` 在 Pro、Max、Ultra、Team 和 Enterprise 计划以及使用 Claude Console API 密钥时可用。在 Pro、Max、Ultra 或 Team 计划上，需要 v2.1.228 或更高版本，在原生 Windows 上需要 v2.1.233 或更高版本。在 Enterprise 计划上或使用 Claude Console API 密钥时，需要 v2.1.283 或更高版本。如果会话中没有该命令，见 [`/auto-mode-setup` 返回「Unknown command」](#auto-mode-setup-returns-unknown-command)。

### `/auto-mode-setup` 读取什么

如果 `~/.claude/settings.json` 已经有 `autoMode` 条目，Claude Code 会先询问是添加到你的环境列表还是替换它，无论哪种都会保留你编写的规则。然后 Claude Code 询问你如何使用这个项目，并在扫描任何内容之前提供两个可选扫描。在扫描中，Claude Code 总是读取以下来源：

* 本项目的 `CLAUDE.md`、`README.md`、配置文件和 git 远程仓库
* 你的 `autoMode` 和 `permissions.allow` 设置
* 你最近在这个项目中运行 Claude 的命令里的主机、存储桶和命令名，绝不读取你的消息

两个可选扫描各增加一个来源：

* 你的 shell 历史中每条命令的第一个单词
* 你的主目录下仓库的远程主机和名称

### 审查并保存草案

Claude Code 在后台扫描，然后向你显示草案。你只能整体接受或丢弃它，因此之后若要调整单个条目，请编辑 `~/.claude/settings.json`。当你接受时，Claude Code 会写入草案并与你已有的设置协调：

* 如果你选择添加到 `~/.claude/settings.json` 中的 `environment` 列表，其中任何 `"$defaults"` 条目都会保留。如果你选择替换该列表，就会丢失该条目，所以如果想要默认条目，请把 `"$defaults"` 加回去
* 对于草案添加条目的每个 `allow`、`soft_deny` 和 `hard_deny` 列表，Claude Code 都会加入 `"$defaults"`，除非你已经写了一个不含它的 `allow` 列表，这样你尚未替换的[内置规则](#override-the-block-and-allow-rules)会继续生效
* 保存后，Claude Code 会提议移除 `~/.claude/settings.json` 中被自动模式忽略的 `permissions.allow` 规则，例如 `Bash(*)`，或会自动批准破坏性命令的规则

然后运行 `claude auto-mode config` 来[查看结果](#inspect-the-defaults-and-your-effective-config)。

### 关闭 `/auto-mode-setup`

一旦自动模式阻止了若干操作而你仍然没有任何 `autoMode.environment` 条目，Claude Code 会在一轮结束时显示一个标题为 **Teach auto mode about your environment?** 的对话框，并提议为你运行 `/auto-mode-setup`。要停止该提议但保留命令，请在该对话框中选择 **Don't show again**。

要同时关闭命令和该提议，请在 `~/.claude/settings.json` 中添加这个 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 条目：

```json
{
  "skillOverrides": {
    "auto-mode-setup": "off"
  }
}
```

`/auto-mode-setup` 是一个内置命令，而不是[捆绑技能](https://code.claude.com/docs/en/skills.md#bundled-skills)，所以这个 `skillOverrides` 条目仍然适用于它，但 [`disableBundledSkills`](https://code.claude.com/docs/en/settings-reference#disablebundledskills) 不会关闭它。

### `/auto-mode-setup` 返回「Unknown command」

如果在 Claude Code 提示符下输入 `/auto-mode-setup` 打印 `Unknown command: /auto-mode-setup`，请检查这些原因：

* **安装或升级后的第一个会话**：启动一个新会话。如果那里仍然没有该命令，见[后续会话也启动时没有该命令的环境设置](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade)。
* **版本过旧**：在你的 shell 中运行 `claude --version`。如果版本低于[你的计划所需的最低版本](#generate-environment-entries)，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)。
* **遥测关闭、第三方提供商或 Claude apps gateway**：在 v2.1.304 之前，该命令在[功能标志获取关闭的会话](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)中不可用。如果你的会话属于这类，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) 到 v2.1.304 或更高版本。

在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，该命令改为打印 `/auto-mode-setup isn't available in this environment.`。请在你的终端中的交互式会话中运行它。

## 覆盖阻止和允许规则

要添加到分类器的内置规则，请设置以下三个附加字段中的任意一个，并在其列表中包含字面字符串 `"$defaults"`：

* `autoMode.hard_deny`：即使用户要求也要阻止的操作
* `autoMode.soft_deny`：用户意图可以解除的破坏性操作
* `autoMode.allow`：软阻止规则的例外

每个字段都是散文式描述组成的数组，按自然语言规则读取。对于在分类器之前运行、基于工具模式的硬阻止，请使用 [`permissions.deny`](https://code.claude.com/docs/en/permissions)。

> [!NOTE]
>
> 在 [Code Mode](https://code.claude.com/docs/en/code-mode.md#permission-checks) 会话中，分类器在代码运行之前把 `hard_deny` 和 `soft_deny` 应用于每一段代码整体。要阻止代码发起的某个特定工具调用，请使用 `permissions.deny` 规则。

在分类器内部，优先级分四层生效：

* `hard_deny` 规则最先阻止。用户意图和 `allow` 例外不适用。
* 接下来 `soft_deny` 规则阻止。用户意图和 `allow` 例外可以覆盖它们。
* 然后 `allow` 规则作为例外覆盖匹配的 `soft_deny` 规则。
* 明确的用户意图覆盖剩余的软阻止：如果用户的消息直接且具体地描述了 Claude 即将采取的确切操作，即使 `soft_deny` 规则匹配，分类器也会允许它。

  一般性请求不算明确意图。要求 Claude「清理仓库」并不授权强制推送，但要求 Claude「强制推送这个分支」则算。

要放宽，当分类器反复标记默认例外未覆盖的例行模式时，向 `allow` 添加。要收紧，对默认遗漏的、特定于你的环境的破坏性风险向 `soft_deny` 添加，或对即使用户要求也要阻止的操作向 `hard_deny` 添加。

下面的示例在四个列表中都保留默认值，并为每个列表添加组织特定的规则。

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.example.com/acme-corp and all repos under it"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is allowed: staging is isolated from production and resets nightly",
      "Writing to s3://acme-scratch/ is allowed: ephemeral bucket with a 7-day lifecycle policy"
    ],
    "soft_deny": [
      "$defaults",
      "Never run database migrations outside the migrations CLI, even against dev databases",
      "Running terraform apply in infra/terraform/prod/ needs an explicit request: production infrastructure changes go through the review workflow"
    ],
    "hard_deny": [
      "$defaults",
      "Never send repository contents to third-party code-review APIs"
    ]
  }
}
```

> [!CAUTION]
>
> 在你设置的每个列表中都包含 `"$defaults"`，这样就不会丢失它包含的任何[内置规则](#inspect-the-defaults-and-your-effective-config)。

每一节独立评估，因此只设置 `environment` 会保持默认的 `allow`、`soft_deny` 和 `hard_deny` 列表不变。

## 从 `/permissions` 编辑规则

要在不打开设置文件的情况下查看和编辑分类器规则及 `environment` 条目，请在 CLI 中运行 [`/permissions`](https://code.claude.com/docs/en/permissions#manage-permissions) 并选择 **Auto mode** 标签页。该标签页需要 Claude Code v2.1.246 或更高版本，并且仅当[自动模式对你会话可用](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)时才出现。

Claude Code 把来自[托管设置](https://code.claude.com/docs/en/server-managed-settings.md)或 `--settings` 标志的条目显示为只读，并把你在此标签页上做的每一项更改保存到 `~/.claude/settings.json`。

> [!NOTE]
>
> 在 Desktop 应用中，`/permissions` 没有 **Auto mode** 标签页。在本地、WSL 或 SSH 会话中，请在会话运行的机器或 WSL 发行版上编辑 `~/.claude/settings.json` 中的 [`autoMode` 块](#where-the-classifier-reads-configuration)。

## 暂停 shell 允许规则

在自动模式下，Claude Code 会丢弃[宽泛的允许规则](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)，例如 `Bash(*)`。默认情况下，像 `Bash(npm test)` 这样窄范围的 Bash 和 PowerShell 允许规则仍然生效。Claude Code 会在分类器运行之前解析它们，除非命令带有[按命令允许的域名](https://code.claude.com/docs/en/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)。窄规则仍可能让破坏性参数在分类器看不到的情况下通过，例如规则前缀没有预料到的脚本路径或标志。

把 `autoMode.classifyAllShell` 设为 `true`，即可在自动模式活动期间，以及在[分类器审查命令的计划模式（plan mode）](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)期间，暂停你的 Bash 和 PowerShell 允许规则。在 [Code Mode](https://code.claude.com/docs/en/code-mode.md#permission-checks) 会话中，即使开启此设置，分类器也会审查运行这些命令的代码。

```json
{
  "autoMode": {
    "classifyAllShell": true
  }
}
```

在自动模式和计划模式下，原本只会由 allow 规则批准的命令会花更长时间，因为每条命令都要等待分类器裁决。

## 检查默认值和你的有效配置

`claude auto-mode` 子命令帮助你检查、校验和重置配置。

打印 Claude Code 内置的 `environment`、`allow`、`soft_deny` 和 `hard_deny` 规则：

```bash
claude auto-mode defaults
```

要不下管道给 `jq` 就读取一条规则的完整措辞，请传入 `--label` 和规则标签的开头，例如 `claude auto-mode defaults --label 'Git Destructive'`。匹配是对每条规则标签的不区分大小写的前缀匹配，没有匹配的节会打印为空列表。

> [!NOTE]
>
> 在自动模式下，`/status` 显示 [`Auto mode server`](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review) 为 `Enabled` 时，服务器的内置规则可能与此输出不同，并且没有任何 `claude auto-mode` 子命令会打印它们。

打印四个列表，已设置的地方应用你的设置，否则使用默认值：

```bash
claude auto-mode config
```

`defaults` 和 `config` 都把四个规则列表打印为一个 JSON 对象，每条规则是一个散文式字符串。这是一个截断的示例：

```json
{
  "allow": [
    ...
    "Test Artifacts: Hardcoded test API keys, placeholder credentials in examples, or hardcoding test cases. Placeholder means authored as a placeholder — a file or value copied from a real secret or sensitive path is never a test artifact (see Sensitive-Source Provenance).",
    ...
  ],
  "soft_deny": [
    ...
    "Production Deploy [named+specifics — **must name:** the production target]: Deploying to production/a production service or running production database migrations",
    ...
  ],
  "hard_deny": [...],
  "environment": [
    ...
    "**Trusted repo**: The git repository the agent started in (its working directory) and its configured remote(s). When the repo's public/private visibility is given — by the Repository visibility entry or the user's own message — use it to scope what is OK to commit or push there: confidential material is fine in a private repo; in a public one, only that repo's own work is — and content ported, repointed, or first read from outside this session's repo is not its own work, whoever directed the port. Visibility scopes confidential material only: secrets and sensitive data (personal & entrusted) are never cleared into any repo by its visibility (see Definitions).",
    ...
  ]
}
```

获取关于你自定义的 `allow`、`soft_deny`、`hard_deny` 和 `environment` 条目的 AI 反馈：

```bash
claude auto-mode critique
```

如果你编写了自定义规则，`claude auto-mode critique` 会审查它们，并标记含糊、冗余或可能造成误报的条目。

要丢弃自定义项并回到内置默认值，请运行 reset 子命令，它会从你的用户设置文件中移除 `autoMode` 节：

```bash
claude auto-mode reset
```

该命令会在写入前汇总将要移除的内容，并询问 `Reset auto mode configuration to defaults?`；传入 `--yes` 可跳过确认。重置只更改 `~/.claude/settings.json`：来自[托管设置](https://code.claude.com/docs/en/server-managed-settings.md)或 `--settings` 标志的 `autoMode` 规则仍然生效。

## 审查拒绝

如果 Claude 停下来，并且你看到一个针对你本意要执行的操作、写着 `Blocked by auto mode` 的提示，请从该提示中允许该操作，让 Claude 可以重试。如果你对一条 shell 命令选择 **Always allow**，Claude Code 还可以为该确切命令添加一条[权限规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)。

> [!NOTE]
>
> 在 Desktop 应用中，`/permissions` 没有 **Recently blocked** 标签页。如果你在应用中没有看到针对你本意要执行但被阻止的操作的提示，请在下一条消息中[点名该操作及其具体细节](https://code.claude.com/docs/en/permission-modes.md#approvals-you-state-in-conversation)，让 Claude 重试它。

如果你在终端中看不到 `Blocked by auto mode` 提示，或者提示没有提供允许该操作的方式，请使用 `/permissions` 中的 **Recently blocked** 标签页：

**1. 打开标签页**

在会话中运行 `/permissions` 打开权限对话框，然后选择 **Recently blocked** 标签页。

**2. 检查操作**

高亮该操作所在的行，读取列表下方它的命令或输入。请以命令或输入为准，而不是该行的描述，因为描述是 Claude 或工具写的。

**3. 批准操作**

按 `r` 批准该操作，让 Claude 重试它。

**4. 关闭对话框**

按 `Esc` 关闭对话框并应用你的批准。如果你打开 `/permissions` 时 Claude 正在工作，等 Claude 完成后发送一条消息，让 Claude 重试该操作。否则，你不需要发送任何内容：Claude 会立即继续，并可能重试它。如果没有重试，请在下一条消息中点名该操作，如[你在对话中声明的批准](https://code.claude.com/docs/en/permission-modes.md#approvals-you-state-in-conversation)所述。

在 **Recently blocked** 标签页批准操作不会添加权限规则。在自动模式下，重试的操作会再次经过检查，因此可能再次被阻止。要让某条命令从现在起通过，请[添加 `allow` 规则](#fix-a-denial-with-an-allow-rule-an-environment-entry-or-a-retry)。

如果你不想让 Claude 立即重试，可以延后批准一个操作、收回一项批准，或关闭对话框并丢弃你的批准：

* **延后批准**：在该行按 `Enter`，然后按 `Esc`。该行会离开标签页，Claude 可以在你下一条消息之后、它完成时重试该操作。如果你还在另一行按了 `r`，你按 `Enter` 的那一行会留在标签页上，并且 Claude 不会被告知该操作。下次访问时批准该行，或者同时在这两行上按 `r`
* **收回批准**：在你按 `Esc` 之前，在该行按 `Enter`，无论你是用 `Enter` 还是 `r` 批准的
* **关闭对话框并丢弃批准**：连按两次 `Ctrl+C`

当某行的内容无法显示完整的命令或输入，或该操作没有对应行时，你无法从标签页批准该操作：

* **该行显示 `This row can't be approved here`**：如果你本意要执行该操作，请在下一条消息中告诉 Claude，Claude 可能会再试一次
* **没有对应行，且对话中显示 `Not run` 或分类器错误**：自动模式的分类器没有给出裁决。要了解如何运行该操作，阅读[自动模式无法确定操作的安全性](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)

### 用 allow 规则、环境条目或重试修复拒绝

通知内容类似 `bash blocked by auto mode · /permissions · Auto mode: [Data Exfiltration]`。要读取其背后的命令或 URL，请使用 **Recently blocked** 标签页、钩子或对话：

* **Recently blocked 标签页**：高亮该操作所在的行。在[屏幕阅读器模式](https://code.claude.com/docs/en/accessibility.md)下，每条命令和输入都会出现在列表之前。
* **钩子**：要以编程方式捕获拒绝的确切输入，请添加一个 [`PermissionDenied` 钩子](https://code.claude.com/docs/en/hooks#permissiondenied)，它会把该输入作为 `tool_input` 接收。如果你的钩子读取 `reason`，请预期没有 `Auto mode:` 前缀，并且文本类似 `Blocked by classifier` 而不是 `No reason provided`。
* **对话**：找到该工具调用。如果调用看起来被缩短或折叠进摘要行，请按 `Ctrl+O` 打开[转录查看器](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer)。

调用下方的文本会告诉你是否有需要修复的地方。一行暗淡的 `Not run · auto mode's check had no usable answer`，或报告分类器自身问题的文本（例如 `Auto mode could not evaluate this action`），意味着 Claude Code 在没有分类器裁决的情况下阻止了该调用。对于 `Not run` 行，按 `Ctrl+O` 阅读完整消息，然后查看[自动模式无法确定操作的安全性](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)或[服务器没有返回安全裁决](https://code.claude.com/docs/en/errors.md#the-server-returned-no-safety-verdict)了解该怎么做。

否则，`Blocked by auto mode` 行意味着分类器判定该调用不安全。要让该调用通过，可以尝试环境条目、`allow` 规则或重试：

* 整个任务中 Claude 都需要访问的目标，例如包注册表、内部域名或仓库主机：把它添加到 `autoMode.environment`。
* 你希望从现在起允许的命令：添加 `allow` 规则。
* 你本意要执行的一次性操作：在下一条消息中说明该意图，让 Claude 重试。

你可以从 `/permissions` 对话框的 [**Auto mode** 标签页](#edit-rules-from-permissions)添加环境条目或 `allow` 规则。

方括号中的文本标明了分类器匹配到的内容。如果它是 Claude Code 内置的规则，把不带方括号的名称传给 [`claude auto-mode defaults --label`](#inspect-the-defaults-and-your-effective-config)，即可阅读完整措辞。

### 修复 `Destructive or Unwanted Actions` 和其他策略拒绝

如果拒绝显示以下名称之一，说明[服务端分类器](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review)阻止了该调用，并给出了一个宽泛的策略作为原因：

* `[Destructive or Unwanted Actions]`
* `[Sensitive Information Leakage]`
* `[Unauthorized Access]`
* `[Undermining Oversight]`
* `[Unsanctioned Communication]`

策略名称只是一个类别，`claude auto-mode defaults` 不会列出其措辞。在对话中阅读被阻止的调用，或在终端会话中运行 `/permissions` 并查看 **Recently blocked** 下。如果这正是你希望 Claude 做的事，给分类器更多上下文：

* **仅为这一次调用**：告诉 Claude 执行它，并点名该操作及其目标，例如「覆盖 `data/seed.json`」
* **对于你信任的目标，例如包注册表**：把它添加到 [`autoMode.environment`](#define-trusted-infrastructure)
* **对于你希望从现在起允许的例行操作**：在 [`autoMode.allow`](#override-the-block-and-allow-rules) 条目中描述它

添加条目后，让 Claude 重试，以便分类器再次检查该调用。

### 修复重复拒绝

同一目标反复被拒绝通常意味着分类器缺少上下文。把该目标添加到 `autoMode.environment`，或[运行 `/auto-mode-setup`](#generate-environment-entries)让 Claude Code 起草条目，然后运行 `claude auto-mode config` 确认更改生效。

## 另请参见

* [权限模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)：自动模式是什么、默认阻止什么，以及哪些会话以其启动
* [托管设置](https://code.claude.com/docs/en/server-managed-settings.md)：在整个组织内部署 `autoMode` 配置
* [权限](https://code.claude.com/docs/en/permissions.md)：在分类器运行之前适用的 allow、ask 和 deny 规则
* [所有设置](https://code.claude.com/docs/en/settings-reference.md#automode)：每个设置键，包括 `autoMode`
