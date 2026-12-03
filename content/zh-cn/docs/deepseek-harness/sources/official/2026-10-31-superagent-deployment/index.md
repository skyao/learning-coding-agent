---
title: "dsh-superagent 设计文档 006：部署"
linkTitle: "superagent 部署"
date: 2026-10-31
originalTitle: "006 Deployment"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [运行环境, 安全]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 006 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：006 Deployment 是安装、配置与运维指南：运行体包括专用的 `superagent` DeepSeek Harness profile、一个独立 GitHub 账号（GitHub App 不能充当智能体），以及可选的飞书 bot。前置条件含 Node.js 22.19+ 或 24+、git 2.32+、`gh` 2.48+，仅支持 github.com；安装用 `npm install -g @deepseek-ai/dsh@0.2.1-rc.3`。两个 preset 均以 `danger-full-access` 运行，账号 wrapper 只选凭据，不构成隔离。`scripts/dsh-superagent` 的 `status` 等命令有 0–3 四个退出码，另有本地 Management API、setup checks、升级步骤和故障排查表。

**保留理由**：提供 README 与 007 之外的实际部署步骤、权限边界的明确说明（danger-full-access、wrapper 不是隔离）和运维接口。

---

006 部署

用本指南安装、配置和运行 dsh-superagent。它涵盖账号、启动检查、升级和故障排查，并建立在[001 领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md)到[005 面板](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/005-panel.md)之上。

## 运行的内容

- **一个专用的 DeepSeek Harness profile**，本指南中称为 `superagent`。从 Web profile 模板创建它。它加载 bundle，并在 `127.0.0.1` 上提供其面板。让它与你工作所用的 profile 保持分离：该插件会修改进程级的 `PATH` 和 git 设置，其进程需要独立重启和升级。
- **一个 agent GitHub 账号。** agent 以该账号发表评论、推送分支并创建拉取请求，通过一个只以该账号登录的 GitHub CLI 进行。
- **可选：** 一个用于聊天请求的飞书 bot。

插件配置保存状态目录和机器限额。其余一切用面板：Sources 用于仓库和账号，Policy 用于允许列表，Execution 用于工作者目录和命令。

### 权限与隔离

该 bundle 为执行器（Executor）定义 `dsh-superagent-worker`，为主 Session 定义 `dsh-superagent-router`。它们出现在 DeepSeek Harness 的预设列表中，但仅供 dsh-superagent 使用。不要为个人 Session 选择它们，也不要禁用它们的配置行。应用需要它们来创建和恢复其 Session。

在 Web UI 中打开一个空白的受管 Session 可能会选中该 profile 的默认预设。dsh-superagent 会在第一轮之前恢复其按角色区分的预设。

两个预设都以 `danger-full-access`、以运营者的 OS 用户身份运行，并从订阅的线程（Thread）读取消息。账号 wrapper 默认选择 agent 的凭据；它们并不隔离进程。工作者可以按路径执行程序，并读取运营者的主目录。要隔离，请使用一个只含 agent 凭据的专用 OS 账号。

## 前置条件

- Node.js 22.19+ 或 24+、pnpm、git 2.32+、Python 3.8+ 和 tmux
- GitHub CLI（`gh`）2.48 或更高版本。来源 CLI 字段必须指向 `gh` 或 `lark-cli` 的 wrapper；宿主依赖它们的子命令和输出格式。
- 一个位于 github.com 上的仓库；不支持 GitHub Enterprise Server。要为每个工单（Ticket）创建一个检出，请保留一个本地克隆，让 prepare 命令能从它添加 worktree。如果该仓库使用 Git LFS，请安装 `git-lfs`。
- 一个为 DeepSeek Harness 配置好的模型提供商。除非 Eval 或 Execution 设置指定了别的模型，dsh-superagent 使用该 profile 的默认模型。
- 用于飞书时：`lark-cli`（以 1.0.90 测试）和一个带 bot 的飞书或 Lark 应用

## 账号

### agent GitHub 账号

1. 为 agent 创建一个 GitHub 用户账号，并给它该仓库的写入权限。GitHub App 不能充当 agent，因为 dsh-superagent 会读取该账号的通知。
2. 给它一个只使用自身凭据的 GitHub CLI：

   ```sh
   mkdir -p ~/.local/bin
   cat > ~/.local/bin/gh-agent <<'EOF'
   #!/bin/sh
   GH_CONFIG_DIR="$HOME/.config/gh-agent" exec gh "$@"
   EOF
   chmod +x ~/.local/bin/gh-agent
   gh-agent auth login
   gh-agent api user --jq .login
   ```

   以 agent 账号登录；最后一条命令会打印其登录名。dsh-superagent 以同样的方式读取登录名。

### 飞书 bot（可选）

1. 创建一个具备 bot 能力的自建应用。授予它接收消息事件、读取和发送聊天消息、读取聊天成员所需的权限，然后发布应用版本。
2. 给 bot 一个自己的 `lark-cli` 配置，限制为 bot 身份，并加一个 wrapper：

   ```sh
   LARKSUITE_CLI_CONFIG_DIR="$HOME/.lark-cli-dsh-superagent" lark-cli config init --app-id <cli_…> --app-secret-stdin
   LARKSUITE_CLI_CONFIG_DIR="$HOME/.lark-cli-dsh-superagent" lark-cli config strict-mode bot --global
   cat > ~/.local/bin/lark-bot <<'EOF'
   #!/bin/sh
   export LARKSUITE_CLI_CONFIG_DIR="$HOME/.lark-cli-dsh-superagent"
   exec lark-cli "$@"
   EOF
   chmod +x ~/.local/bin/lark-bot
   ```

   第一条命令从标准输入读取应用密钥。请使用单独的配置目录：`lark-cli` 每个应用 id 只允许一个 profile，而你个人的配置可能已经包含该应用的某个用户登录。

   宿主会拒绝能以用户身份行动的 CLI。它从 bot 配置中读取应用 id、飞书/Lark 品牌和 bot 的 `open_id`。

   两个配置共享应用密钥的钥匙串条目。要只移除 bot 配置，请删除它的目录；不要运行 `lark-cli config remove`，那会影响共享的密钥。

## 安装

在一个还没有 `superagent` profile 的机器上运行一次这段代码：

```sh
npm install -g @deepseek-ai/dsh@0.2.1-rc.3
git clone <this repository> dsh-superagent && cd dsh-superagent
pnpm install && pnpm build
dsh superagent --from-default-profile web --dump-config > /dev/null
dsh plugin --profile superagent add "link:$PWD"
```

上面锁定的版本是公开版本；其他版本必须满足 `package.json` 中的 `engines.dsh`。

第四条命令从 DeepSeek Harness Web 模板创建 `~/.dsh/profiles/superagent`。第五条安装本 bundle。设置 `DSH_HOME` 可以迁移默认的 `~/.dsh` 目录。

只在全新安装时运行创建 profile 的命令。如果 profile 已存在，该命令会替换它，并删除其 `cordis.patch.yml`，包括机器配置。不要用它来升级。

## 机器配置

把 [examples/profile.cordis.patch.yml](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/examples/profile.cordis.patch.yml) 复制到 `~/.dsh/profiles/superagent/cordis.patch.yml`，替换该文件，并替换每个 `<placeholder>`。用于飞书时，还要在那里启用 `dsh-superagent-feishu` 条目。`webserver` 条目设置面板的端口。

| 键 | 是否必需 | 含义 |
| --- | --- | --- |
| `stateDir` | 是 | 绝对路径：数据库、锁、`worker-bin` 中的命令 shim、agent 的 git 配置，以及默认情况下 `work` 中的工单目录。升级前备份它 |
| `promptMaxChars`、`admissionContextMaxPages`、`admissionContextTimeoutMs` | 否 | 保存的提示词配置的最大值，以及一次评估在什么时间内读取多少个线程页面 |

首次启动后，在 **Settings → Deployment** 或 DeepSeek Harness 的 Plugin Manager 中修改机器限额。更改无需重启即可生效。`stateDir` 不能在那里修改。无效值或未知配置键会阻止启动；日志会指出是哪个键。

## 启动与停止

```sh
scripts/dsh-superagent start
scripts/dsh-superagent status
```

`start` 在 tmux 会话 `dsh-superagent` 中运行 `dsh --profile superagent`，若为其他 profile 则运行 `dsh-<profile>`。它最多等待一分钟，让运行时进入就绪状态或报告一项设置需求。首次运行时，它会打印缺失的设置信息。它拒绝重复实例，包括在本脚本之外启动的实例。

`stop` 和 `restart` 请求优雅关闭，并为执行器最多等待五分钟。它们从不强制杀死进程，也不触碰其他 tmux 会话。

`status` 打印进程 id、健康状况和设置问题。要针对其他 profile 或端口，使用 `--profile` 和 `--url`，或设置 `DSH_SUPERAGENT_PROFILE` 和 `DSH_SUPERAGENT_URL`。

`status`、`start` 和 `restart` 以四种退出码之一退出：

| 退出码 | 含义 |
| --- | --- |
| 0 | 服务正常运行 |
| 1 | 它没有运行、运行了两个实例、不响应，或其运行时报告错误；重启可能修复 |
| 2 | 它正在运行，但运行时之外的某一部分，例如某个来源或某次策略同步（`sync:<source id>`），报告错误；重启不能修复 |
| 3 | 它正在运行并等待设置；重启不能修复 |

仍在启动的来源算作正常运行。设置未能检查的飞书 bot 也算。

`status` 在 `errors` 下返回失败的各部分及其详情，在 `setup` 下返回设置需求。`start` 和 `restart` 逐行打印这些问题；如果服务始终没有起来，它们以退出码 1 退出。只有有意的 `stop` 会暂停自动恢复。

每个 profile 在 `.artifacts/` 下存储日志和控制文件：

- 启动日志：`dsh-superagent-<profile>-<date>-<time>-<pid>.log`，其中 pid 属于脚本。保留最新的 20 个。
- 控制文件：`control/profiles/<profile>/`，包含停止标记、锁和进程 id。

打开日志中打印的 URL，然后在侧栏选择 **Superagent**。

### 每小时检查

在你通常使用的 DeepSeek Harness profile 中创建每小时检查，而不是在 `superagent` 中。它必须在 agent 服务停机时仍保持运行。在那个 profile 中让 agent 用这段提示词创建一个每小时计划，并填入检出路径：

```text
Check dsh-superagent: run `scripts/dsh-superagent --profile superagent status` in <checkout>. Exit 0: do nothing and say nothing. Exit 2: do not restart; tell me each part under `errors` with its detail, unless you already told me about the same ones. Exit 3: do not restart; tell me what `setup` says setup needs, unless you already told me. If it reports manually_stopped: true, leave it stopped. Otherwise (exit 1) run `scripts/dsh-superagent --profile superagent --respect-stop restart`, which exits the same way: 0 means it recovered, so say nothing; 2 and 3 are reported as above; if it exits 1 or fails otherwise, read the newest .artifacts/dsh-superagent-superagent-*.log and the Troubleshooting section of docs/006-deployment.md, fix what you can, and tell me what was wrong and what you did.
```

`--respect-stop` 会保留有意的停止。只有 `stop` 写入标记；`start` 清除它。`restart` 不写标记，所以检查可以恢复一次关闭超时的重启。

## 设置

轮询或工作开始之前，设置必须成功。Overview 列出缺失的需求，并链接到它们的设置。更改设置会再次运行设置。如果你在应用之外修复了某些东西，例如 CLI 认证，请选择 **Check again**。

1. **Sources。** 设置 GitHub 仓库（`owner/name`）和 agent CLI，例如 `/home/me/.local/bin/gh-agent`。请求通常通过 agent 账号的通知到达。提及该账号的新 Issue 或评论会在下一次轮询时到达；通过编辑已有 Issue 正文来添加提及则不会。请改为发一条新评论。用于飞书时，设置 bot CLI、聊天、每个聊天的全接收或仅提及模式，以及是否接收私信。
2. **Policy。** 两条示例规则可以编辑或删除。在 **On each Source** 下，添加可以请求工作的 GitHub 账号和飞书用户；在列表里有人之前，任何请求都不能成为工单。使用飞书时，可以选择一个聊天在启动时和 **Sync now** 时同步该列表。
3. **Execution。** 目录根和一个 prepare 命令。要让每个工单都有一个仓库检出：

   ```sh
   git -C /home/me/src/widgets fetch --no-tags "https://github.com/$DSH_SUPERAGENT_GITHUB_REPOSITORY.git" "${DSH_SUPERAGENT_GITHUB_PR_HEAD:-HEAD}:refs/dsh-superagent/$DSH_SUPERAGENT_TICKET" &&
   git -C /home/me/src/widgets worktree add -b "agent/$DSH_SUPERAGENT_NAME" "$DSH_SUPERAGENT_DIR" "refs/dsh-superagent/$DSH_SUPERAGENT_TICKET"
   ```

   把个人 CLI，例如登录到你自己的账号的那个，列为被阻止的命令。
4. **Prompts。** 设置团队段落：GitHub 披露行、审查 bot、提交作者和自动合并条件。

### Management API

面板使用一个本地 HTTP API，agent 也可以调用它。`SETUP.md` 用它保存设置，服务脚本读取 `GET state`。

把请求发送到 `http://127.0.0.1:<port>/orchestrator/api/`，并带上 `x-orchestrator-request: 1`。宿主必须是 `127.0.0.1:<port>` 或 `localhost:<port>`。缺少请求头或 `Origin` 来自其他站点会收到 403。

API 保存拥有面板的权限。与通过主 Session 的工具进行的保存不同，它们可以更改执行环境和设置中的账号字段。

agent 可以依赖这些路由和字段。`src/app/api.ts` 中的其他路由服务于面板，会随面板变化。

| 请求 | 应答 |
| --- | --- |
| `GET state` | 每个页面读取的内容：`setup`，带有 `problem` 和 `feishuProblem`，各自为 `null` 或一个设置问题（含 `place`、`code`、`values` 和 `detail`），以及设置解决之后的 `accounts`；`health`，每个部分一条，见下文，含 `state`（`starting`、`ready`、`paused` 或 `error`）、`detail` 和 `at`；`load`，即 Executor Session 的 `running`、工单的 `queued` 和 `maxWorkers`；`paused`；以及 `masterId` |
| `GET settings` | `blocks`：`policy`、`eval` 和 `executor`，各自带有 `value` 和 `revision`；`sources`：来源实例，各自带有 `id`、`kind`、`installed`、其 block 的 `value`（`{"enabled": …, "config": {…}}`）和 `revision`、其 kind 的表单，以及在其存在时的 setup `problem`；`policyVersion`；以及 `environment`，即执行环境的 `root` 和 `variables` |
| `GET sources` | 每个来源的状态：`state`（`missing`、`off`、`error`、`setup`、`starting`、`paused` 或 `ready`）、其各部分的 `health`、其 setup `problem`、最近一天的 `stats`、它在当天 `filtered` 的触发器，以及它在当天 `dropped` 的消息（最新的丢弃在前，每条带有 `channel`、`preview`、`ticket`（`id` 和 `title`，当它针对某个工单时）、`thread`（当存储中有它时），以及 `dropped.at` 和 `dropped.reason`、`channelGone` 或 `channelIgnored`） |
| `PUT settings/<block>`，带 `{"value": …, "revision": n}` | 保存一个 block：`saved`、该 block 的新 `revision`、`policy_changed` 和 `restarting`。`value` 是整个 block，与 `GET settings` 所持有的相同；缺失的键取其默认值 |
| `POST executor/pause`，带 `{"paused": true}` 或 `false` | 暂停或恢复处理：`paused` |
| `POST setup/check` | 通过重启 dsh-superagent 再次运行设置：`restarting: true`。当设置没有可修的东西时拒绝 |
| `POST policy-sync/<source id>` | 立即同步该来源的允许列表：`policy`，即该来源按保存内容的部分 |
| `GET prompts`、`PUT prompts`，带 `{"config", "baseRevision"}` | 读取提示词配置：`current`，带有其 `revision` 和 `config`；`defaults`；`sections`，即 Session 读取顺序下的团队段落；`skillName`，团队技能名称的模式；`builtin`，团队技能不能取的名字；以及 `skillPrefix`，Session 加载技能名称时所用的前缀。或保存它：新的 `revision` |
| `POST tickets/<id>/retry`、`POST tickets/<id>/stop` | 重试或停止一个工单，与面板所做相同 |

健康条目按职责分组：

| 条目 | 报告内容 |
| --- | --- |
| `runtime` | 应用本身 |
| `models` | 等待模型预算重试的 Session |
| `evals` | 最近一小时内不可用、之后没有判定或驳回的评估 |
| `assessment`、`launch`、`delivery`、`relay`、`notice`、`reply` | [003 执行](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)中描述的已存储工作；delivery 统计等待中的工作，而 reply 涵盖渠道（Channel）消息 |
| `worker` | Executor Session 事件处理；在其第一次失败后出现 |
| `github`、`feishu`、`history` | 来源轮询、事件和历史恢复 |
| `sync:<source id>` | 允许列表同步 |

拒绝响应带有状态码和 `error`（即其英文文本）：

- 400：无效值（`issues`，各自带有 `path`）、失败的账号检查（`setup`）、固定的拒绝（`code` 和 `values`），或不是 JSON 或过大的请求体。
- 404：不存在的东西。
- 409：过期的修订版本。
- 500：其他一切。

各个 block：

- `source:github`、`source:feishu`：`{"enabled": true, "config": {…}}`。GitHub 的配置有 `repository` 和 `cli`，以及开关 `observeIssues`、`observePulls`、`observeComments` 和 `observeCi`，默认关闭，它们接收仓库中的每个新 Issue、新拉取请求和评论，以及默认分支的 CI；飞书的配置有 `cli`、`chats`（形如 `[{"chatId": "oc_…", "name": "…", "listen": "mentions"}]`，或 `"all"`）、`directMessages`，以及 `otherChats`（`"none"` 或 `"mentions"`）。
- `policy`：`{"rules": […], "sources": {"github": {"allowed": [{"id": "<login>"}], "bots": [{"id": "dependabot[bot]"}]}, "feishu": {"allowed": [{"id": "ou_…", "name": "…"}], "syncChat": "oc_…", "admission": {"oc_…": {"unlistedAddressed": "explicit"}}}}}`。`bots` 列出其消息可以成为推断候选的 bot。`admission` 行对于飞书以聊天 id、`other` 或 `direct` 为键，对于 GitHub 以 `issues`、`pulls`、`comments` 或 `ci` 为键；未设置的单元格取其默认值（见 [002 授权](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md)）。
- `eval`：`mode`、`timeoutSeconds` 和 `model`。
- `executor`：`model`、`maxWorkers`、`directory`、`prepare` 和 `blockedCommands`。处理暂停是一个单独的设置，`paused`，由 `POST executor/pause` 设置。

更改仓库或 CLI 会先运行相应的设置检查。失败的检查返回 400，详情在 `setup` 中。成功的账号更改，或设置待定期间的任何保存，返回 `restarting: true`。应用重启期间 API 暂时不可用。

```sh
api=http://127.0.0.1:3082/orchestrator/api
rev=$(curl -s -H 'x-orchestrator-request: 1' $api/settings | jq '.sources[] | select(.id == "github") | .revision')
curl -s -X PUT -H 'x-orchestrator-request: 1' -H 'content-type: application/json' $api/settings/source:github \
  -d "{\"value\": {\"enabled\": true, \"config\": {\"repository\": \"acme/widgets\", \"cli\": \"$HOME/.local/bin/gh-agent\"}}, \"revision\": $rev}"
```

## 设置检查

设置使用 DeepSeek Harness 的子进程服务，与工作者 shell 一样。它会移除名称中包含 KEY、PASSWORD、SECRET 或 TOKEN 的环境变量。

设置会验证 GitHub 仓库和 agent 的推送权限，写入工作者环境，并检查 git 对 github.com 只使用 agent 凭据。飞书设置失败只会禁用飞书来源。

设置写入的进程环境：

- **命令 shim** 位于 `<stateDir>/worker-bin`，在 `PATH` 最前：`gh` 运行 agent 的 CLI；`lark-cli` 运行 bot 的 CLI；被阻止的命令会失败。shim 在运行其目标之前会从 `PATH` 中移除自己的目录。
- **git 配置** 位于 `<stateDir>/worker-gitconfig`：替换运营者的全局和系统 git 配置。它选择 agent CLI 作为 github.com 的凭据助手，把 GitHub SSH 地址重写为 HTTPS，并定义 Git LFS 过滤器。HTTP 代理等个人 git 设置不适用。这里不设置提交身份，git 从不提示输入凭据，且 `GH_TOKEN` 和 `GITHUB_TOKEN` 会被移除。

`worker-bin` 或 `worker-gitconfig` 中不是 dsh-superagent 写入的文件会阻止设置。位于某个 git 仓库内、且该仓库自身配置添加了凭据的工单目录会使该工单失败。

## 试一试

从一个被允许的 GitHub 账号，开一个 Issue 或发一条包含 `@<agent login> <request>` 的评论。在一个轮询间隔内（默认一分钟），Overview 应显示一个工单。agent 确认请求，在自己的 Session 和目录中工作，并在原对话中交付。用于飞书时，在已配置的聊天中提及 bot。

## 升级

1. 等到没有执行器正处在一轮中。
2. 备份 `<stateDir>/orchestrator.sqlite`。
3. 运行 `git pull && pnpm install && pnpm build`。
4. 运行 `scripts/dsh-superagent restart` 并检查其状态。

重启会结束正在运行的派工（Assignment），并带着恢复说明启动替代者。团队文本和被覆盖的提示词部分会保留；没有覆盖的部分遵循新的默认值。升级后检查标记为 **Default updated** 的部分。

被较新版本迁移过的数据库无法被较旧版本打开。因此回滚需要升级前的备份。升级 DeepSeek Harness 本身之后，重启正在运行的实例，让面板加载匹配的产物。

### agent 预设

worker 和 router 预设会在 5 秒后把 shell 命令移到后台。Session 没有其预设就无法加载。当其 Session 在使用中时，请在 `cordis.patch.yml` 中保留 `dsh-superagent-worker` 和 `dsh-superagent-router` 行；否则恢复会以 `agent-preset/not-found` 失败。

## 故障排查

设置问题会以面板的语言出现在概览上，并附有修复链接；日志和 API 显示下面的英文文本。

| 症状 | 原因与修复 |
| --- | --- |
| `The agent GitHub CLI is not set.` | 在 GitHub 卡片上设置 agent 的 CLI |
| `The agent GitHub CLI was not found.` | 设置 wrapper 的绝对路径，或 `PATH` 上的命令名 |
| `The agent GitHub CLI cannot read its account` | 用 `auth login` 登录该 wrapper |
| `@… cannot read …` 或 `@… cannot push to …` | 给 agent 账号该仓库的写入权限 |
| `The GitHub Source names no repository.` | 在 GitHub 卡片上设置仓库，`owner/name` |
| 工单失败并显示 `The prepare command failed: …` | 输出指出了原因，例如错误的克隆路径；修正命令，然后重试该工单 |
| `git does not read the github.com credential configuration dsh-superagent writes` | 安装 git 2.32 或更高版本 |
| 工单失败并显示 `The git configuration of the repository in … sets …` | 从克隆的 `.git/config` 中移除所指的凭据或 `http.*.extraheader` 设置 |
| `… was not written by dsh-superagent` | 把所指文件移出 `<stateDir>/worker-bin` 或 `<stateDir>/worker-gitconfig`，或选择另一个 `stateDir` |
| `The bot lark-cli allows user identities` | 让飞书来源指向仅限 bot 的配置，如上面的飞书 bot 所述 |
| `The bot lark-cli does not work.` 或 `The bot identity of app … is …` | 检查配置的应用 id 和密钥 |
| `The Feishu bot is not a member of the chat.` | 在该聊天的设置中把 bot 加入聊天；下一次尝试会成功 |
| `status` 以退出码 2 退出 | 某一部分报告错误，重启不能修复：`errors` 按 Management API 下所列指出每个部分及其详情；每个部分在恢复正常后会清除自己的条目 |
| `status` 以退出码 3 退出 | 设置正在等待：`setup` 说明缺什么，概览链接到可修复它的设置 |
| `status` 以退出码 1 退出 | 服务没有运行、运行了两个实例、不响应，或其运行时报告错误；输出和最新日志说明是哪种 |
| `… timed out after 90 s`、`… was stopped by …`、`… exited with code …` 或 `… could not run: …` | 某个 CLI 失败但没有打印原因；以运营者用户手动运行所指程序，查看它自己的消息 |
| 面板说 dsh-superagent 没有响应 | 它正在重启，或因配置而没有启动；DeepSeek Harness 日志指出原因 |
| `dsh-superagent configuration has keys it does not use`（日志） | 移除所指的键；消息说明每个值现在位于何处 |
| 日志说该插件与正在运行的 dsh 不兼容 | 安装 `engines.dsh` 范围内的 DeepSeek Harness 版本 |
| DeepSeek Harness 升级后面板显示 "Failed to load plugins" | 重启正在运行的实例 |
| 提及之后没有任何反应 | 检查作者是否在来源的允许列表上、来源是否开启、处理是否未暂停。在 GitHub 上，通过编辑 Issue 正文添加的提及不会被接收；请在评论中提及 agent |
