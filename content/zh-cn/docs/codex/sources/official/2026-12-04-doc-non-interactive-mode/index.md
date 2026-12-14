---
title: "Codex 文档：非交互模式"
linkTitle: "非交互模式"
date: 2026-12-04
originalTitle: "Non-interactive mode"
sourceUrl: "https://learn.chatgpt.com/docs/non-interactive-mode"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 协作流程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：`codex exec` 让 Codex 在脚本和 CI 中运行而不打开交互 TUI，进度输出到 `stderr`，只有最终消息写入 `stdout`。默认使用只读沙箱，可用 `--sandbox workspace-write` 或 `danger-full-access` 放宽，`--full-auto` 已不再支持。`--json` 输出 JSONL 事件流，`--output-schema` 让最终响应符合 JSON Schema，`-o` 将最终消息写入文件。认证方面推荐 API key（`CODEX_API_KEY`），GitHub Actions 推荐用 `openai/codex-action`，也介绍了在 CI 中使用 ChatGPT 托管认证的高级做法；还有 `codex exec resume`、要求在 Git 仓库内运行（可用 `--skip-git-repo-check` 覆盖）、CI 失败后自动修复并开 PR 的 workflow 示例，以及 stdin 管道用法。

**保留理由**：官方对 headless 与 CI 场景下 Codex 用法的完整说明，含安全默认值和自动修复 CI 的完整工作流，其他篇未覆盖。

---

非交互模式

非交互模式让你从脚本（例如持续集成（continuous integration，CI）任务）中运行 Codex，而无需打开交互式 TUI。
通过 `codex exec` 调用它。

关于各标志的细节，参见 [`codex exec`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-exec)。

## 何时使用 `codex exec`

当你需要 Codex 做以下事情时，使用 `codex exec`：

- 作为流水线的一部分运行（CI、合并前检查、定时任务）。
- 产出可以管道传给其他工具的输出（例如用于生成发布说明或摘要）。
- 自然地融入 CLI 工作流：把命令输出串给 Codex，再把 Codex 的输出交给其他工具。
- 使用事先明确设定的沙箱和审批设置运行。

## 基本用法

把任务提示词作为单个参数传入：

```bash
codex exec "summarize the repository structure and list the top 5 risky areas"
```

（译注：意为「总结仓库结构并列出风险最高的 5 个区域」。）

`codex exec` 运行期间，Codex 把进度流式输出到 `stderr`，只把最终的智能体消息打印到 `stdout`。这让重定向或管道传递最终结果变得很直接：

```bash
codex exec "generate release notes for the last 10 commits" | tee release-notes.md
```

当你不希望把会话 rollout 文件持久化到磁盘时，使用 `--ephemeral`：

```bash
codex exec --ephemeral "triage this repository and suggest next steps"
```

对于家目录挂载在网络上的 worker，参见如何[让任务状态保持在本地并保留会话 rollout](https://learn.chatgpt.com/docs/environments/network-file-systems#run-independent-batch-jobs)。

如果 stdin 被管道输入，同时你也提供了提示词参数，Codex 会把提示词当作指令，把管道输入的内容当作附加上下文。

这样你就可以用一条命令生成输入，直接交给 Codex：

```bash
curl -s https://jsonplaceholder.typicode.com/comments \
  | codex exec "format the top 20 items into a markdown table" \
  > table.md
```

（译注：意为「把前 20 项格式化为 markdown 表格」。）

关于更多高级 stdin 管道用法，参见[高级 stdin 管道](#advanced-stdin-piping)。

## 权限与安全

默认情况下，`codex exec` 在只读沙箱中运行。在自动化中，按工作流所需的最小权限来设置：

- 允许编辑：`codex exec --sandbox workspace-write "<task>"`
- 允许更广的访问：`codex exec --sandbox danger-full-access "<task>"`

只在受控环境中（例如隔离的 CI runner 或容器）使用 `danger-full-access`。

`--full-auto` 已不再支持。请更新脚本改用
`--sandbox workspace-write`，或使用 `--approve-for-me` 把审批
请求交给 workspace-write 沙箱的自动审查处理。

本地的 `codex exec` 和 `codex review` 运行只对受信任的项目加载项目配置和项目定义的 MCP 服务器，即使在可写沙箱中也是如此。传入 `--trust` 可为本次及以后的聊天保存信任。项目定义的 MCP 服务器可以在沙箱之外运行命令。

信任状态在 `--ephemeral` 下也会保留。如果你已把该项目标记为不受信任，请先更改该设置。`--trust` 不能与 `--ignore-user-config` 组合使用。

当你需要一次不加载 `$CODEX_HOME/config.toml` 的运行，使用 `--ignore-user-config`；当你在受控的自动化环境中需要跳过用户和项目的 execpolicy `.rules` 文件，使用 `--ignore-rules`。

如果你把某个已启用的 MCP 服务器配置为 `required = true`，而它初始化失败，`codex exec` 会以错误退出，而不是在没有该服务器的情况下继续。

## 让输出可被机器读取

要在脚本中消费 Codex 的输出，使用 JSON Lines 输出：

```bash
codex exec --json "summarize the repo structure" | jq
```

启用 `--json` 后，`stdout` 变为 JSON Lines（JSONL）流，你可以捕获 Codex 运行期间发出的每个事件。事件类型包括 `thread.started`、`turn.started`、`turn.completed`、`turn.failed`、`item.*` 和 `error`。

条目（item）类型包括智能体消息、推理、命令执行、文件变更、MCP 工具调用、网页搜索和计划更新。

示例 JSON 流（每行是一个 JSON 对象）：

```jsonl
{"type":"thread.started","thread_id":"0199a213-81c0-7800-8aa1-bbab2a035a53"}
{"type":"turn.started"}
{"type":"item.started","item":{"id":"item_1","type":"command_execution","command":"bash -lc ls","status":"in_progress"}}
{"type":"item.completed","item":{"id":"item_3","type":"agent_message","text":"Repo contains docs, sdk, and examples directories."}}
{"type":"turn.completed","usage":{"input_tokens":24763,"cached_input_tokens":24448,"output_tokens":122,"reasoning_output_tokens":0}}
```

如果你只需要最终消息，用 `-o <path>`/`--output-last-message <path>` 把它写入文件。这会把最终消息写入文件，同时仍然打印到 `stdout`（细节见 [`codex exec`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-exec)）。

## 用 schema 创建结构化输出

如果你需要供下游步骤使用的结构化数据，用 `--output-schema` 要求最终响应符合某个 JSON Schema。
这对需要稳定字段的自动化工作流很有用（例如任务摘要、风险报告或发布元数据）。

`schema.json`

```json
{
  "type": "object",
  "properties": {
    "project_name": { "type": "string" },
    "programming_languages": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["project_name", "programming_languages"],
  "additionalProperties": false
}
```

用该 schema 运行 Codex，并把最终的 JSON 响应写入磁盘：

```bash
codex exec "Extract project metadata" \
  --output-schema ./schema.json \
  -o ./project-metadata.json
```

最终输出示例（stdout）：

```json
{
  "project_name": "Codex CLI",
  "programming_languages": ["Rust", "TypeScript", "Shell"]
}
```

## 在自动化中认证

`codex exec` 默认复用已保存的 CLI 认证。在 CI 中，通常需要显式提供凭据：

### 使用 API key 认证

在 GitHub Actions 中，使用 [Codex GitHub Action](https://learn.chatgpt.com/docs/github-action) 而不是自行安装并认证 CLI。该 action 旨在减少 API key 暴露：它安装 Codex、启动一个 Responses API 代理，并通过可配置的安全策略运行 Codex。

在会检出或运行仓库所控制代码的工作流中，不要把 `OPENAI_API_KEY` 或 `CODEX_API_KEY` 设为任务级（job-level）环境变量。同一任务中的构建脚本、测试、依赖生命周期钩子或被攻破的 action 都可能读取这些环境变量。

对于其他自动化环境，只为需要它的 Codex 调用设置 `CODEX_API_KEY`，并确保同一进程环境中不运行不受信任的代码。

要为单次运行使用不同的 API key，内联设置 `CODEX_API_KEY`：

```bash
CODEX_API_KEY=<api-key> codex exec --json "triage open bug reports"
```

`CODEX_API_KEY` 可用于 `codex exec`、`codex review`、TypeScript
SDK 和 `codex exec-server --remote`。

<ToggleSection title="在 CI/CD 中使用 ChatGPT 托管认证（高级）">
如果你需要用 Codex 用户账号而不是 API key 来运行 CI/CD 任务，请阅读本节，例如在受信任的 runner 上使用 ChatGPT 托管的 Codex 访问权限的企业团队，或者需要使用 ChatGPT/Codex 速率限制而非 API key 用量的用户。

API key 是自动化的合适默认选择，因为它们更容易配置和轮换。只有在你确实需要以你的 Codex 账号运行时，才使用这条路径。

把 `~/.codex/auth.json` 当作密码对待：它包含访问令牌。不要提交它、粘贴到工单里或在聊天中分享。

不要对公开或开源仓库使用此工作流。如果 runner 上无法使用 `codex login`，通过安全存储注入 `auth.json`，在 runner 上运行 Codex 让 Codex 就地刷新它，并在两次运行之间持久化更新后的文件。

参见[在 CI/CD 中维护 Codex 账号认证（高级）](https://learn.chatgpt.com/docs/auth/ci-cd-auth)。

</ToggleSection>

## 恢复非交互会话

如果你需要继续之前的一次运行（例如两阶段流水线），使用 `resume` 子命令：

```bash
codex exec "review the change for race conditions"
codex exec resume --last "fix the race conditions you found"
```

你也可以用 `codex exec resume <SESSION_ID>` 指定某个会话 ID。
Codex 会复用该会话的工作目录、工作区根目录和沙箱
权限。要覆盖工作目录或沙箱，在 `resume` 之前传入 `-C` 或
`--sandbox`。在 `resume` 之前使用 `--add-dir`，向已保存的集合添加一个
工作区根目录。

## 需要 Git 仓库

Codex 要求命令在 Git 仓库内运行，以防止破坏性更改。如果你确定环境是安全的，可以用 `codex exec --skip-git-repo-check` 覆盖这项检查。

## 常见自动化模式

### 示例：在 GitHub Actions 中自动修复 CI 失败

对于 GitHub Actions 工作流，使用 [`openai/codex-action`](https://github.com/openai/codex-action) 而不是安装 Codex 并把 API key 传给某个 shell 步骤。该 action 会为 OpenAI API key 启动一个安全代理。

你可以让 Codex 在 CI 工作流失败时自动提出修复建议。模式如下：

1. 在主 CI 工作流以错误结束时触发一个后续工作流。
2. 只使用仓库读取权限检出失败的那个提交。
3. 在 Codex 之前运行安装命令，并且不向这些步骤暴露 OpenAI API key。
4. 运行 Codex GitHub Action。
5. 把 Codex 的本地更改保存为补丁产物（artifact）。
6. 在单独的任务中应用该补丁并打开 pull request。

下面的 Codex 任务只有 `contents: read` 权限。Codex 运行后，它只把 diff 序列化为产物。`open_pr` 任务获得仓库写权限，但它不会获得 `OPENAI_API_KEY`。

示例假设是 Node.js 项目。请按你的技术栈调整安装和测试命令。

更深入的安全检查清单，参见 [Codex GitHub Action 安全指引](https://github.com/openai/codex-action/blob/main/docs/security.md)。

```yaml
name: Codex auto-fix on CI failure

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]

jobs:
  generate_fix:
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      has_patch: ${{ steps.diff.outputs.has_patch }}
    steps:
      - uses: actions/checkout@v5
        with:
          ref: ${{ github.event.workflow_run.head_sha }}
          fetch-depth: 0
          persist-credentials: false

      - uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies
        run: |
          if [ -f package-lock.json ]; then npm ci; fi

      - name: Run Codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt: |
            The CI workflow "${{ github.event.workflow_run.name }}" failed for commit
            ${{ github.event.workflow_run.head_sha }}.

            Run `npm test --silent` to reproduce the failure. Identify the minimal
            change needed to make the tests pass, implement only that change, and
            run `npm test --silent` again.

            Do not refactor unrelated files.

      - name: Create patch artifact
        id: diff
        run: |
          git add -N .
          git diff --binary HEAD > codex.patch
          if [ -s codex.patch ]; then
            echo "has_patch=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_patch=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Upload patch artifact
        if: steps.diff.outputs.has_patch == 'true'
        uses: actions/upload-artifact@v4
        with:
          name: codex-fix-patch
          path: codex.patch
          if-no-files-found: error

  open_pr:
    runs-on: ubuntu-latest
    needs: generate_fix
    if: needs.generate_fix.outputs.has_patch == 'true'
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v5
        with:
          ref: ${{ github.event.workflow_run.head_sha }}
          fetch-depth: 0

      - uses: actions/download-artifact@v4
        with:
          name: codex-fix-patch

      - name: Apply Codex patch
        run: git apply --index codex.patch

      - name: Open pull request
        env:
          GH_TOKEN: ${{ github.token }}
          FAILED_HEAD_BRANCH: ${{ github.event.workflow_run.head_branch }}
          FAILED_HEAD_SHA: ${{ github.event.workflow_run.head_sha }}
          RUN_ID: ${{ github.event.workflow_run.run_id }}
        run: |
          branch="codex/auto-fix-$RUN_ID"

          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git switch -c "$branch"
          git commit -m "Auto-fix failing CI via Codex"
          git push origin "$branch"

          {
            echo "Codex generated this patch after CI failed for \`$FAILED_HEAD_SHA\`."
            echo
            echo "Review the changes before merging."
          } > pr-body.md

          gh pr create \
            --base "$FAILED_HEAD_BRANCH" \
            --head "$branch" \
            --title "Auto-fix failing CI via Codex" \
            --body-file pr-body.md
```

## 高级 stdin 管道

当另一个命令为 Codex 生成输入时，根据指令应该来自哪里选择 stdin 模式。当你已经知道指令、想把管道输出作为上下文传入时，使用 prompt-plus-stdin。当 stdin 本身就应该成为完整提示词时，使用 `codex exec -`。

### 使用 prompt-plus-stdin

当另一个命令已经产出你希望 Codex 检查的数据时，prompt-plus-stdin 很有用。在这种模式下，你自己写指令，把命令输出作为上下文管道传入，因此它非常适合围绕命令输出、日志和生成数据构建的 CLI 工作流。

```bash
npm test 2>&1 \
  | codex exec "summarize the failing tests and propose the smallest likely fix" \
  | tee test-summary.md
```

<ToggleSection title="更多 prompt-plus-stdin 示例">

### 总结日志

```bash
tail -n 200 app.log \
  | codex exec "identify the likely root cause, cite the most important errors, and suggest the next three debugging steps" \
  > log-triage.md
```

### 检查 TLS 或 HTTP 问题

```bash
curl -vv https://api.example.com/health 2>&1 \
  | codex exec "explain the TLS or HTTP failure and suggest the most likely fix" \
  > tls-debug.md
```

### 准备一条可直接发到 Slack 的更新

```bash
gh run view 123456 --log \
  | codex exec "write a concise Slack-ready update on the CI failure, including the likely cause and next step" \
  | pbcopy
```

### 根据 CI 日志起草 pull request 评论

```bash
gh run view 123456 --log \
  | codex exec "summarize the failure in 5 bullets for the pull request thread" \
  | gh pr comment 789 --body-file -
```

</ToggleSection>

### 当 stdin 就是提示词时使用 `codex exec -`

如果省略提示词参数，Codex 会从 stdin 读取提示词。当你想显式强制这一行为时，使用 `codex exec -`。

当另一个命令或脚本动态生成整个提示词时，`-` 这个哨兵值很有用。当你把提示词存在文件里、用 shell 脚本拼装提示词，或者在把整个提示词交给 Codex 之前把实时命令输出与指令组合起来时，这都很合适。

```bash
cat prompt.txt | codex exec -
```

```bash
printf "Summarize this error log in 3 bullets:\n\n%s\n" "$(tail -n 200 app.log)" \
  | codex exec -
```

```bash
generate_prompt.sh | codex exec - --json > result.jsonl
```
