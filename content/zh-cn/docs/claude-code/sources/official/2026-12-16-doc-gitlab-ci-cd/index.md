---
title: "文档：Claude Code GitLab CI/CD"
linkTitle: "GitLab CI/CD"
date: 2026-12-16
originalTitle: "Claude Code GitLab CI/CD"
sourceUrl: "https://code.claude.com/docs/en/gitlab-ci-cd"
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

**内容摘要**：Claude Code for GitLab CI/CD 目前处于 beta，由 GitLab 维护，基于 Claude Code CLI 与 Agent SDK 构建，在隔离的 CI/CD 任务中运行 AI 任务并通过 MR 提交结果。最小设置是在 `.gitlab-ci.yml` 添加一个 job 并把 `ANTHROPIC_API_KEY` 设为 masked CI/CD 变量；评论中提及 `@claude` 可触发任务，让 Claude 把 issue 变成 MR、实现功能、修复 bug 并响应后续评论。除 Claude API 外，企业场景还支持 Amazon Bedrock 与 Google Cloud's Agent Platform，分别通过 AWS OIDC 和 Workload Identity Federation 认证，无需静态密钥。文档给出这两种云的任务配置示例、CLAUDE.md 最佳实践、成本构成与故障排查，以及 `-p`、`--max-turns`、`timeout` 等常用参数。

**保留理由**：给出 GitLab CI/CD 集成的具体 job 模板、Bedrock 与 Google Cloud Agent Platform 的 OIDC/WIF 认证流程及所需变量，以及 GitLab 侧的权限配置（`CI_JOB_TOKEN` 或 Project Access Token）。

---

> 了解如何使用 GitLab CI/CD 将 Claude Code 集成到你的开发工作流中

> [!NOTE]
>
> Claude Code for GitLab CI/CD 目前处于 beta 阶段。随着我们完善体验，特性与功能可能会发生变化。
>
> 此集成由 GitLab 维护。如需支持，请参见以下 [GitLab issue](https://gitlab.com/gitlab-org/gitlab/-/issues/573776)。

> [!NOTE]
>
> 此集成构建在 [Claude Code CLI 和 Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 之上，支持在 CI/CD 任务和自定义自动化工作流中以编程方式使用 Claude。

## 为什么在 GitLab 中使用 Claude Code？

* **即时创建 MR**：描述你的需求，Claude 提出包含更改和说明的完整 MR
* **自动化实现**：用一条命令或一次提及将 issue 转化为可运行的代码
* **了解项目**：Claude 遵循你的 `CLAUDE.md` 指南和现有代码模式
* **设置简单**：在 `.gitlab-ci.yml` 中添加一个任务和一个 masked CI/CD 变量
* **面向企业**：选择 Claude API、Amazon Bedrock 或 Google Cloud's Agent Platform，以满足数据驻留和采购需求
* **默认安全**：在你的 GitLab runner 中运行，遵循你的分支保护和批准规则

## 工作原理

Claude Code 使用 GitLab CI/CD 在隔离的任务中运行 AI 任务，并通过 MR 提交结果：

1. **事件驱动编排**：GitLab 监听你选择的触发器（例如在 issue、MR 或审查讨论串中提及 `@claude` 的评论）。任务从讨论串和仓库收集上下文，根据这些输入构建提示词，并运行 Claude Code。

2. **提供商抽象**：使用适合你的环境的提供商：
   * Claude API（SaaS）
   * Amazon Bedrock（基于 IAM 的访问，跨区域选项）
   * Google Cloud's Agent Platform（GCP 原生，Workload Identity Federation）

选择区域端点以降低延迟并满足数据主权要求，同时沿用现有云协议。

## Claude 能做什么？

在 GitLab 流水线中，Claude Code 可以：

* 根据 issue 描述或评论创建和更新 MR
* 分析性能回退并提出优化
* 直接在分支中实现功能，然后打开 MR
* 修复测试或评论发现的 bug 和回退
* 响应后续评论，按请求的更改迭代

## 设置

### 快速设置

最快的上手方式是在 `.gitlab-ci.yml` 中添加一个最小任务，并将 API 密钥设为 masked 变量。

1. **添加 masked CI/CD 变量**
   * 前往 **Settings** → **CI/CD** → **Variables**
   * 添加 `ANTHROPIC_API_KEY`（masked，按需设为 protected）

2. **向 `.gitlab-ci.yml` 添加 Claude 任务**

```yaml
stages:
  - ai

claude:
  stage: ai
  image: node:24-alpine3.21
  # Adjust rules to fit how you want to trigger the job:
  # - manual runs
  # - merge request events
  # - web/API triggers when a comment contains '@claude'
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  variables:
    GIT_STRATEGY: fetch
  before_script:
    - apk update
    - apk add --no-cache git curl bash
    - curl -fsSL https://claude.ai/install.sh | bash
    # The installer places claude in ~/.local/bin, which isn't on PATH in this image
    - export PATH="$HOME/.local/bin:$PATH"
  script:
    # Optional: start a GitLab MCP server if your setup provides one
    - /bin/gitlab-mcp-server || true
    # Use AI_FLOW_* variables when invoking via web/API triggers with context payloads
    - echo "$AI_FLOW_INPUT for $AI_FLOW_CONTEXT on $AI_FLOW_EVENT"
    - >
      claude
      -p "Task: ${AI_FLOW_INPUT:-'Review this MR and implement the requested changes'}"
      --permission-mode acceptEdits
      --allowedTools "Bash Read Edit Write mcp__gitlab"
      --debug
```

添加任务和 `ANTHROPIC_API_KEY` 变量后，可从 **CI/CD** → **Pipelines** 手动运行任务进行测试，或从 MR 触发，让 Claude 在分支中提出更新并在需要时打开 MR。

> [!NOTE]
>
> 要在 Amazon Bedrock 或 Google Cloud's Agent Platform 上而非 Claude API 上运行，请参见下方[配合 Amazon Bedrock 和 Google Cloud 使用](#using-with-amazon-bedrock-and-google-cloud)一节中的认证和环境设置。

### 手动设置（推荐用于生产环境）

如果你偏好更受控的设置，或需要企业级提供商：

1. **配置提供商访问**：
   * **Claude API**：创建 `ANTHROPIC_API_KEY` 并将其存储为 masked CI/CD 变量
   * **Amazon Bedrock**：**Configure GitLab** → **AWS OIDC** 并创建一个用于 Amazon Bedrock 的 IAM 角色
   * **Google Cloud's Agent Platform**：**Configure Workload Identity Federation for GitLab** → **GCP**

2. **添加用于 GitLab API 操作的项目凭据**：
   * 默认使用 `CI_JOB_TOKEN`，或创建具有 `api` 范围的 Project Access Token
   * 若使用 PAT，存储为 `GITLAB_ACCESS_TOKEN`（masked）

3. **向 `.gitlab-ci.yml` 添加 Claude 任务**：使用 Claude API 的[快速设置](#quick-setup)任务，或[配置示例](#configuration-examples)中的提供商任务

4. **（可选）启用提及驱动的触发器**：
   * 为 "Comments (notes)" 添加项目 webhook 到你的事件监听器（如果你有的话）
   * 当评论包含 `@claude` 时，让监听器用 `AI_FLOW_INPUT` 和 `AI_FLOW_CONTEXT` 等变量调用流水线触发 API

## 示例用例

### 将 issue 转化为 MR

在 issue 评论中：

```text
@claude implement this feature based on the issue description
```

Claude 分析 issue 和代码库，在分支中写入更改，并打开 MR 等待审查。

### 获取实现帮助

在 MR 讨论中：

```text
@claude suggest a concrete approach to cache the results of this API call
```

Claude 提出更改，添加带适当缓存的代码，并更新 MR。

### 快速修复 bug

在 issue 或 MR 评论中：

```text
@claude fix the TypeError in the user dashboard component
```

Claude 定位 bug，实现修复，并更新分支或打开新的 MR。

## 配合 Amazon Bedrock 和 Google Cloud 使用

对于企业环境，你可以把 Claude Code 完全运行在你自己的云基础设施上，获得相同的开发者体验。

> [tab] Amazon Bedrock
>
> ### 先决条件
>
> 在为 Claude Code 配置 Amazon Bedrock 之前，你需要：
>
> 1. 一个可访问所需 Claude 模型的 Amazon Bedrock 的 AWS 账号
> 2. 在 AWS IAM 中将 GitLab 配置为 OIDC 身份提供商
> 3. 具有 Amazon Bedrock 权限的 IAM 角色，且信任策略限制在你的 GitLab 项目/refs
> 4. 用于角色代入的 GitLab CI/CD 变量：
>    * `AWS_ROLE_TO_ASSUME`（角色 ARN）
>    * `AWS_REGION`（Amazon Bedrock 区域）
>
> ### 设置说明
>
> 配置 AWS 允许 GitLab CI 任务通过 OIDC 代入 IAM 角色（无需静态密钥）。
>
> **所需设置：**
>
> 1. 启用 Amazon Bedrock 并申请访问目标 Claude 模型
> 2. 如果尚不存在，创建一个用于 GitLab 的 IAM OIDC 提供商
> 3. 创建一个受 GitLab OIDC 提供商信任的 IAM 角色，限制在你的项目和受保护的 refs
> 4. 附加 Amazon Bedrock 调用 API 的最小权限
>
> 使用 [Amazon Bedrock 任务示例](#configuration-examples)在运行时用任务的 OIDC token 换取临时 AWS 凭据。

> [tab] Google Cloud's Agent Platform
>
> ### 先决条件
>
> 在为 Claude Code 配置 Google Cloud's Agent Platform 之前，你需要：
>
> 1. 一个满足以下条件的 Google Cloud 项目：
>    * 已启用 Google Cloud's Agent Platform API
>    * 配置了信任 GitLab OIDC 的 Workload Identity Federation
> 2. 一个仅具有所需 Google Cloud's Agent Platform 角色的专用服务账号
> 3. GitLab CI/CD 变量：
>    * `GCP_WORKLOAD_IDENTITY_PROVIDER`（不带 `//iam.googleapis.com/` 前缀的提供商资源名，例如 `projects/123456789/locations/global/workloadIdentityPools/my-pool/providers/my-provider`）
>    * `GCP_SERVICE_ACCOUNT`（服务账号邮箱）
>    * `GCP_PROJECT_ID`（Google Cloud 项目 ID）
>
> ### 设置说明
>
> 配置 Google Cloud 允许 GitLab CI 任务通过 Workload Identity Federation 模拟服务账号。
>
> **所需设置：**
>
> 1. 启用 IAM Credentials API、STS API 和 Google Cloud's Agent Platform API
> 2. 创建一个面向 GitLab OIDC 的 Workload Identity Pool 和提供商
> 3. 创建一个具有 Google Cloud's Agent Platform 角色的专用服务账号
> 4. 授予 WIF 主体模拟该服务账号的权限
>
> 使用 [Agent Platform 任务示例](#configuration-examples)在不存储密钥的情况下完成认证。

## 配置示例

以下是可以适配你的流水线的即用代码片段。

### Amazon Bedrock 任务示例（OIDC）

**先决条件：**

* 已启用 Amazon Bedrock 并可访问你选择的 Claude 模型
* 在 AWS 中配置了 GitLab OIDC，并有一个信任你的 GitLab 项目和 refs 的角色
* 具有 Amazon Bedrock 权限的 IAM 角色（建议最小权限）

**必需的 CI/CD 变量：**

* `AWS_ROLE_TO_ASSUME`：用于 Amazon Bedrock 访问的 IAM 角色 ARN
* `AWS_REGION`：Amazon Bedrock 区域（例如 `us-west-2`）

GitLab 从 `id_tokens:` 块生成任务的 OIDC token，并以 `GITLAB_OIDC_TOKEN` 提供。将 `aud` 设置为你为 AWS 中 IAM OIDC 身份提供商配置的受众值，例如你的 GitLab 实例 URL。

```yaml
stages:
  - ai

claude-bedrock:
  stage: ai
  image: node:24-alpine3.21
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.example.com
  before_script:
    - apk add --no-cache bash curl jq git aws-cli
    - curl -fsSL https://claude.ai/install.sh | bash
    # The installer places claude in ~/.local/bin, which isn't on PATH in this image
    - export PATH="$HOME/.local/bin:$PATH"
    # Exchange the job's OIDC token for AWS credentials
    - export AWS_WEB_IDENTITY_TOKEN_FILE="/tmp/oidc_token"
    - printf "%s" "$GITLAB_OIDC_TOKEN" > "$AWS_WEB_IDENTITY_TOKEN_FILE"
    - >
      aws sts assume-role-with-web-identity
      --role-arn "$AWS_ROLE_TO_ASSUME"
      --role-session-name "gitlab-claude-$(date +%s)"
      --web-identity-token "file://$AWS_WEB_IDENTITY_TOKEN_FILE"
      --duration-seconds 3600 > /tmp/aws_creds.json
    - export AWS_ACCESS_KEY_ID="$(jq -r .Credentials.AccessKeyId /tmp/aws_creds.json)"
    - export AWS_SECRET_ACCESS_KEY="$(jq -r .Credentials.SecretAccessKey /tmp/aws_creds.json)"
    - export AWS_SESSION_TOKEN="$(jq -r .Credentials.SessionToken /tmp/aws_creds.json)"
  script:
    - /bin/gitlab-mcp-server || true
    - >
      claude
      -p "Task: ${AI_FLOW_INPUT:-'Implement the requested changes and open an MR'}"
      --permission-mode acceptEdits
      --allowedTools "Bash Read Edit Write mcp__gitlab"
      --debug
  variables:
    AWS_REGION: "us-west-2"
    CLAUDE_CODE_USE_BEDROCK: "1"
```

> [!NOTE]
>
> Amazon Bedrock 的模型 ID 包含区域特定前缀（例如 `us.anthropic.claude-sonnet-4-6`）。如果你的工作流支持，请通过任务配置或提示词传入所需的模型。

### Agent Platform 任务示例（Workload Identity Federation）

**先决条件：**

* 在 GCP 项目中启用了 Google Cloud's Agent Platform API
* 已配置信任 GitLab OIDC 的 Workload Identity Federation
* 具有 Google Cloud's Agent Platform 权限的服务账号

**必需的 CI/CD 变量：**

* `GCP_WORKLOAD_IDENTITY_PROVIDER`：不带 `//iam.googleapis.com/` 前缀的提供商资源名，例如 `projects/123456789/locations/global/workloadIdentityPools/my-pool/providers/my-provider`
* `GCP_SERVICE_ACCOUNT`：服务账号邮箱
* `GCP_PROJECT_ID`：Google Cloud 项目 ID
* `CLOUD_ML_REGION`：Google Cloud's Agent Platform 区域（例如 `us-east5`）

GitLab 从 `id_tokens:` 块生成任务的 OIDC token，并以 `GITLAB_OIDC_TOKEN` 提供。将 `aud` 设置为你为 Workload Identity Pool 提供商配置的受众值，例如你的 GitLab 实例 URL。任务将 token 写入文件，凭据配置中的 `credential_source` 条目告诉 Google 认证库从那里读取。将 `GOOGLE_APPLICATION_CREDENTIALS` 设为该凭据配置文件，即可通过 [Application Default Credentials](https://code.claude.com/docs/en/google-vertex-ai.md#3-configure-gcp-credentials) 让 Claude Code 使用它。

```yaml
stages:
  - ai

claude-vertex:
  stage: ai
  image: gcr.io/google.com/cloudsdktool/google-cloud-cli:slim
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.example.com
  before_script:
    - apt-get update && apt-get install -y git && apt-get clean
    - curl -fsSL https://claude.ai/install.sh | bash
    # The installer places claude in ~/.local/bin, which isn't on PATH in this image
    - export PATH="$HOME/.local/bin:$PATH"
    # Write the job's OIDC token where credential_source expects it
    - printf "%s" "$GITLAB_OIDC_TOKEN" > /tmp/oidc_token
    # Write the WIF credential configuration to a file (no downloaded keys)
    - |
      cat > /tmp/cred.json <<EOF
      {
        "type": "external_account",
        "audience": "//iam.googleapis.com/${GCP_WORKLOAD_IDENTITY_PROVIDER}",
        "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
        "token_url": "https://sts.googleapis.com/v1/token",
        "credential_source": {
          "file": "/tmp/oidc_token"
        },
        "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/${GCP_SERVICE_ACCOUNT}:generateAccessToken"
      }
      EOF
    # Expose the credentials to Claude Code via Application Default Credentials
    - export GOOGLE_APPLICATION_CREDENTIALS=/tmp/cred.json
    # Authenticate the gcloud CLI with the same credential configuration
    - gcloud auth login --cred-file=/tmp/cred.json
    - gcloud config set project "$GCP_PROJECT_ID"
  script:
    - /bin/gitlab-mcp-server || true
    - >
      CLOUD_ML_REGION="${CLOUD_ML_REGION:-us-east5}"
      claude
      -p "Task: ${AI_FLOW_INPUT:-'Review and update code as requested'}"
      --permission-mode acceptEdits
      --allowedTools "Bash Read Edit Write mcp__gitlab"
      --debug
  variables:
    CLOUD_ML_REGION: "us-east5"
    CLAUDE_CODE_USE_VERTEX: "1"
    ANTHROPIC_VERTEX_PROJECT_ID: "$GCP_PROJECT_ID"
```

> [!NOTE]
>
> 使用 Workload Identity Federation 时，你无需存储服务账号密钥。请使用针对仓库的信任条件和最小权限服务账号。

## 最佳实践

### CLAUDE.md 配置

在仓库根目录创建 `CLAUDE.md` 文件，以定义编码标准、审查标准和项目专用规则。Claude 在运行期间读取此文件，并在提出更改时遵循你的约定。

### 安全考虑

**切勿将 API 密钥或云凭据提交到仓库**。始终使用 GitLab CI/CD 变量：

* 将 `ANTHROPIC_API_KEY` 添加为 masked 变量（需要时设为 protected）
* 尽可能使用提供商特定的 OIDC（无长期密钥）
* 限制任务权限和网络出口
* 像对待其他贡献者一样审查 Claude 的 MR

### 优化性能

* 保持 `CLAUDE.md` 聚焦且简洁
* 提供清晰的 issue/MR 描述以减少迭代
* 尽可能在运行器中缓存 npm 和包安装

### CI 成本

在 GitLab CI/CD 中使用 Claude Code 时，请注意相关成本：

* **GitLab Runner 时间**：
  * Claude 在你的 GitLab runner 上运行并消耗计算分钟数
  * 详情见你 GitLab 计划的 runner 计费

* **API 成本**：
  * 每次 Claude 交互根据提示词和响应大小消耗 token
  * token 用量因任务复杂度和代码库大小而异
  * 详情见 [Anthropic 定价](https://platform.claude.com/docs/en/about-claude/pricing)

* **成本优化建议**：
  * 使用具体的 `@claude` 命令以减少不必要的轮次
  * 设置适当的 `--max-turns` 和任务 `timeout` 值
  * 限制并发以控制并行运行

## 故障排查

### Claude 不响应 @claude 命令

* 确认你的流水线被触发（手动、MR 事件，或通过 note 事件监听器/webhook）
* 确保你的 `ANTHROPIC_API_KEY` 或云提供商变量存在
* 检查评论包含 `@claude`（而不是 `/claude`），并确认提及触发器已配置

### 任务无法写评论或打开 MR

* 确保 `CI_JOB_TOKEN` 对项目具有足够的权限，或使用具有 `api` 范围的 Project Access Token
* 检查 `--allowedTools` 中启用了 `mcp__gitlab` 工具
* 确认任务在 MR 上下文中运行，或通过 `AI_FLOW_*` 变量有足够的上下文

### 认证错误

* **对于 Claude API**：确认 `ANTHROPIC_API_KEY` 有效且未过期
* **对于 Amazon Bedrock 或 Google Cloud's Agent Platform**：验证 OIDC/WIF 配置、角色模拟和密钥名称；确认区域和模型可用

## 高级配置

### 常用参数和变量

使用以下 CLI 标志、GitLab 关键字和变量控制任务中 Claude Code 的运行：

* `-p`：内联提供指令，例如 `claude -p "Review this MR"`
* `--max-turns`：限制来回迭代次数
* `timeout`：使用 GitLab 任务级 `timeout` 关键字限制任务总执行时间，例如 `timeout: 30m`
* `ANTHROPIC_API_KEY`：Claude API 必需（Amazon Bedrock 或 Google Cloud's Agent Platform 不使用）
* 提供商特定环境：`AWS_REGION`、Google Cloud's Agent Platform 的项目/区域变量

> [!NOTE]
>
> 确切的标志和参数可能因 `@anthropic-ai/claude-code` 版本而异。在任务中运行 `claude --help` 查看支持的选项。

### 自定义 Claude 的行为

你可以通过两种主要方式引导 Claude：

1. **CLAUDE.md**：定义编码标准、安全要求和项目约定。Claude 在运行期间读取它并遵循你的规则。
2. **自定义提示词**：在任务中通过 `-p` 传入任务特定的指令。为不同任务使用不同的提示词（例如审查、实现、重构）。
