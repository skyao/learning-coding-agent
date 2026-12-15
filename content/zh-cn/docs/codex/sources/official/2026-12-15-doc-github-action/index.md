---
title: "Codex 文档：Codex GitHub Action"
linkTitle: "GitHub Action"
date: 2026-12-15
originalTitle: "Codex GitHub Action"
sourceUrl: "https://learn.chatgpt.com/docs/github-action"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文示例插图位置保留为文字说明行（Illustration: ...），未含图片文件；示例工作流代码块完整保留。已翻译。

**内容摘要**：Codex GitHub Action（openai/codex-action@v1）用于在 GitHub Actions 工作流的 CI/CD 任务中运行 Codex、应用补丁或发布评审。该 action 会安装 Codex CLI，在提供 API key 时启动 Responses API 代理，并在指定权限下运行 codex exec。文档给出反映 PR 新变更并将 Codex 回复发回 PR 的示例工作流，以及 prompt/prompt-file、codex-args、model、effort、sandbox、output-file、codex-version、codex-home 等配置项。权限管理部分说明 safety-strategy 默认为 drop-sudo，Windows 上必须设为 unsafe，并介绍 unprivileged-user、read-only、sandbox、allow-users 和 allow-bots 等输入。文档还说明通过 final-message 输出捕获结果、用 --output-schema 约束 JSON 结构，并列出安全检查清单和故障排查方法。

**保留理由**：这是 Codex 作为 CI/CD 工作流组件运行的官方说明，给出 action 的输入项、权限模型和安全清单，是已收资料中没有的官方集成细节。

---

Codex GitHub Action

使用 Codex GitHub Action（`openai/codex-action@v1`）在 CI/CD 任务中运行 Codex、应用补丁，或从 GitHub Actions 工作流发布评审。
该 action 会安装 Codex CLI，在你提供 API key 时启动 Responses API 代理，并在你指定的权限下运行 `codex exec`。

在以下情况下使用该 action：

- 自动在拉取请求或发布上获得 Codex 反馈，而无需自己管理 CLI。
- 在 CI 流水线中以 Codex 驱动的质量检查作为变更门槛。
- 从工作流文件运行可重复的 Codex 任务（代码评审、发布准备、迁移）。

关于 CI 示例，参见[非交互模式](https://learn.chatgpt.com/docs/non-interactive-mode)，并在 [openai/codex-action 仓库](https://github.com/openai/codex-action)中查看源码。

## 前提条件

- 将你的 OpenAI 密钥存储为 GitHub secret（例如 `OPENAI_API_KEY`），并在工作流中引用它。
- 在 Linux 或 macOS 运行器上运行该任务。对于 Windows，设置 `safety-strategy: unsafe`。
- 在调用该 action 之前检出你的代码，以便 Codex 可以读取仓库内容。
- 决定你想运行哪些提示词。你可以通过 `prompt` 提供内联文本，或通过 `prompt-file` 指向仓库中提交的文件。

## 示例工作流

下面的示例工作流会评审新的拉取请求，捕获 Codex 的回复，并将其发回 PR。

```yaml
name: Codex pull request review
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  codex:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      final_message: ${{ steps.run_codex.outputs.final-message }}
    steps:
      - uses: actions/checkout@v5
        with:
          ref: refs/pull/${{ github.event.pull_request.number }}/merge
          fetch-depth: 0
          persist-credentials: false

      - name: Run Codex
        id: run_codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt-file: .github/codex/prompts/review.md
          output-file: codex-output.md

  post_feedback:
    runs-on: ubuntu-latest
    needs: codex
    if: needs.codex.outputs.final_message != ''
    permissions:
      issues: write
      pull-requests: write
    steps:
      - name: Post Codex feedback
        uses: actions/github-script@v7
        with:
          github-token: ${{ github.token }}
          script: |
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.payload.pull_request.number,
              body: process.env.CODEX_FINAL_MESSAGE,
            });
        env:
          CODEX_FINAL_MESSAGE: ${{ needs.codex.outputs.final_message }}
```

将 `.github/codex/prompts/review.md` 替换为你自己的提示词文件，或使用 `prompt` 输入提供内联文本。该示例还会把 Codex 的最终消息写入 `codex-output.md`，以便之后检查或上传为 artifact。

## 配置 `codex exec`

通过设置对应 `codex exec` 选项的 action 输入项来微调 Codex 的运行方式：

- `prompt` 或 `prompt-file`（二选一）：内联指令，或包含任务的 Markdown/文本文件的仓库路径。建议把提示词存放在 `.github/codex/prompts/`。
- `codex-args`：额外的 CLI 标志。提供 JSON 数组（例如 `["--ephemeral"]`）或 shell 字符串（`--profile ci`）来配置会话、配置文件或 MCP 设置。
- `model` 和 `effort`：选择你想要的 Codex 智能体配置；留空则使用默认值。
- `sandbox`：将沙箱模式（`workspace-write`、`read-only`、`danger-full-access`）与 Codex 在运行期间所需的权限相匹配。
- `output-file`：将 Codex 的最终消息保存到磁盘，以便后续步骤上传或比较差异。
- `codex-version`：固定到特定的 CLI 版本。留空则使用最新发布的版本。
- `codex-home`：如果你想在各步骤之间复用配置文件或 MCP 设置，指向一个共享的 Codex 主目录。

## 管理权限

除非你加以限制，否则 Codex 在 GitHub 托管的运行器上拥有广泛的访问权限。使用这些输入项来控制暴露面：

- `safety-strategy`（默认 `drop-sudo`）在运行 Codex 之前移除 `sudo`。这对该任务不可逆，并保护内存中的密钥。在 Windows 上你必须设置 `safety-strategy: unsafe`。
- `unprivileged-user` 将 `safety-strategy: unprivileged-user` 与 `codex-user` 配合使用，以特定账户运行 Codex。确保该用户能读写仓库检出目录（所有权修复参见 [`unprivileged-user` 示例](https://github.com/openai/codex-action/blob/main/examples/unprivileged-user.yml)）。
- `read-only` 阻止 Codex 更改文件或使用网络，但它仍以提升的权限运行。不要单独依赖 `read-only` 来保护密钥。
- `sandbox` 限制 Codex 自身的文件系统和网络访问。选择仍能让任务完成的限制最严的选项。
- `allow-users` 和 `allow-bots` 限制谁可以触发该工作流。默认只有具有写权限的用户才能运行该 action；请明确列出额外的受信账户，或留空该字段以采用默认行为。

## 捕获输出

该 action 通过 `final-message` 输出发出 Codex 的最后一条消息。将其映射为任务输出（如上所示），或在后续步骤中直接处理。如果你更愿意从运行器收集完整转录，可以将 `output-file` 与上传 artifact 功能结合使用。当你需要结构化数据时，通过 `codex-args` 传入 `--output-schema` 来强制使用特定的 JSON 结构。

## 安全检查清单

- 限制谁可以启动该工作流。优先使用受信事件或显式批准，而不是允许所有人对你的仓库运行 Codex。
- 清理来自拉取请求、提交消息或 issue 正文的提示词输入，以避免提示词注入。在把 HTML 注释或隐藏文本提供给 Codex 之前先检查它们。
- 通过让 `safety-strategy` 保持为 `drop-sudo` 或将 Codex 移到非特权用户来保护你的 `OPENAI_API_KEY`。切勿在多租户运行器上让该 action 处于 `unsafe` 模式。
- 在一项任务的最后一步运行 Codex，这样后续步骤不会继承任何意外的状态变化。
- 如果你怀疑代理日志或 action 输出泄露了机密材料，立即轮换密钥。

## 故障排查

- **你同时设置了 prompt 和 prompt-file**：移除重复的输入，确保只提供一个来源。
- **responses-api-proxy 没有写入服务器信息**：确认 API key 存在且有效；代理仅在你提供 `openai-api-key` 时启动。
- **预期会移除 `sudo`，但 `sudo` 仍能成功执行**：确保没有更早的步骤恢复了 `sudo`，并且运行器操作系统是 Linux 或 macOS。用全新的任务重新运行。
- **`drop-sudo` 之后出现权限错误**：在该 action 运行之前授予写权限（例如使用 `chmod -R g+rwX "$GITHUB_WORKSPACE"` 或采用 unprivileged-user 模式）。
- **未授权的触发被阻止**：如果你需要允许默认写权限协作者之外的服务账户，调整 `allow-users` 或 `allow-bots` 输入项。
