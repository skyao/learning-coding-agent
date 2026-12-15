---
title: "Cloud send（Terminal UI）"
linkTitle: "Cloud send"
date: 2026-12-15
originalTitle: "Cloud send"
sourceUrl: "https://docs.grok.com/build/features/cloud-send"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Cloud send 将当前打开的会话交给云智能体，使工作中断终端后仍能继续，云智能体从会话副本和代码（包括未提交改动）开始，需要 Grok Build 2.0 或更高版本（`grok --version` 需以 2. 开头）。发送前要求位于有 origin 远程且至少有一次提交的 git 仓库，完成未结束的合并、rebase、cherry-pick、revert 并解决冲突，且等待当前轮次及子智能体结束；在空提示符输入 `&` 进入发送状态，输入后续指令或留空继续当前任务后按 `Enter`，按 `Backspace` 或 `Esc` 可取消。云智能体收到会话与所用模型（不可用则改用账号默认模型），代码来自 origin，若本地检出与远程分支不一致则把未推送提交、未提交改动和未跟踪文件推送到 origin 的新临时分支，本地分支与文件不变。推送会排除被 git 忽略的文件及 `.env`、`.env.local`、`*.pem`、`*.key`、`.npmrc`、`.ssh/`、`.aws/` 等固定凭据文件，其他含密钥文件仍会被推送；发送中按 `Esc` 或 `Ctrl+C` 可停止并删除临时分支、把消息放回提示符，也可用 `grok cloud send` 及 `grok cloud list/get` 管理。

**保留理由**：给出 Cloud send 的版本门槛、发送前条件、& 入口与文件/凭据排除规则、取消方式及 shell 子命令参数与故障排查提示。

---

Cloud send

本页介绍如何从终端 UI（Terminal UI）发送。关于工作运行的位置，请参阅[云智能体](/build/agents-window/cloud-agent)。

Cloud send（云发送）将你当前打开的会话交给云智能体，这样在你关闭终端后工作仍可继续。智能体从你的对话副本和代码开始，包括未提交的工作。它需要 [Grok Build 2.0](/build/whats-new) 或更高版本：`grok --version` 应显示以 `2.` 开头的版本号。

## 发送前

* 在具有 `origin` 远程且至少有一次提交的 git 仓库中工作。
* 在你的 Grok Build 账户中为该仓库连接源代码管理（source control），以便云智能体可以克隆它。
* 完成或中止任何合并、rebase、cherry-pick 或 revert，并解决所有冲突。
* 等待正在运行的轮次以及任何子智能体或附加问题结束。

要连接源代码管理并设置智能体运行的环境，请参阅[如何访问](/build/agents-window/cloud-agent#how-to-access)和[云环境设置](/build/agents-window/cloud-agent/setup)。

## 发送会话

1. 在空提示符中输入 `&`。提示符现在以 `&` 开头，其边框上的标签显示 `Send to cloud agent`。
2. 输入智能体接下来应执行的操作，或留空让它继续当前任务。
3. 按 `Enter`。

\[图：Grok Build 提示符，已输入 & Finish the tests and open a pull request，标注为 Send to cloud agent]

要不发送而返回普通提示符，清空消息并按 `Backspace` 或 `Esc`。

## 云智能体收到什么

云智能体获得对话以及该会话使用的模型。对话按原样发送，包括会话读取过的文件内容。如果该模型对云智能体不可用，智能体将使用你账号的默认模型启动，TUI 会说明这一点。你消息中的图片不会被发送。

它从 `origin` 获取你的代码，而不是从你的计算机：

* 如果你的检出与 `origin` 上你的分支匹配，则不会推送任何内容。
* 否则，Cloud send 会把你未推送的提交、未提交的更改和未跟踪的文件推送到 `origin` 上的一个新临时分支，智能体从该分支开始。

你的分支、暂存的更改和你的文件都不会改变。提交钩子和提交签名不会运行；仓库的 pre-push 钩子会运行。

临时分支会排除 git 忽略的文件。它还会排除文件名匹配固定凭据文件列表的未提交文件，例如 `.env`、`.env.local`、`*.pem`、`*.key` 和 `.npmrc`，以及 `.ssh/` 或 `.aws/` 下的任何内容。任何其他包含密钥的文件都会被推送，因此在发送前请将其加入 `.gitignore`，如果你对它运行过 `git add`，请使用 `git restore --staged <file>` 取消暂存。你已经提交过的文件无论名称如何都会被发送（包括修改），`.gitignore` 不会改变这一点。

## 停止发送

要停止发送，按 `Esc` 或 `Ctrl+C`。如果 Grok 已经推送了临时分支，它会删除该分支，并把你的消息放回提示符中。如果你停止得太晚，智能体仍会启动，TUI 会显示其链接。

## 智能体启动之后

TUI 会退出并打印指向智能体页面的链接，如果推送了临时分支还会打印该临时分支的名称。你在发送期间提交的提示会以 `Not sent:` 行打印出来，因此请复制你仍需要的提示。

打开链接可在 Grok Build Web 应用中跟进智能体，或运行 `grok cloud list --format text` 查看你的云智能体及其状态和分支。`grok cloud get <id> --format text` 会追加拉取请求链接。

本地会话不会被更改。使用 [`grok --resume`](/build/features/sessions#resuming) 再次打开它。

临时分支会保留在 `origin` 上。完成后使用 `git push origin --delete <branch>` 删除它。

## 从 shell 发送

`grok cloud send` 启动一个云智能体而不打开 TUI。在仓库内运行它：

```bash
# A new agent, from a message
grok cloud send -m "Fix the flaky checkout test"

# A saved session, with a message
grok cloud send --session <session-id> -m "Open the pull request"
```

| 标志 | 作用 |
| ---- | ---- |
| `-m`, `--message <text>` | 智能体的第一条消息。没有 `--session` 时必填 |
| `--session <id>` | 要发送的会话，使用 `grok --resume` 所用的 ID |
| `--model <name>` | 智能体的模型。默认为会话的模型，其次为你的默认模型 |
| `--push` | 如果 `origin` 没有当前分支，则先推送当前分支 |

如果你处于分离的 HEAD（detached HEAD），或分支不在 `origin` 上且未传入 `--push`，它会拒绝。

## 故障排查

无法开始的发送会说明缺少什么，并将你的消息保留在提示符中。之后失败的发送会在会话中于 `Couldn't send to cloud:` 之后写入原因。

`couldn't push the cloud agent's branch: …` 之后会跟随 git 自身的输出。请检查你是否能推送到 `origin`。

在出现 `Failed to start the cloud agent, though it may have been created; …` 之后，再次发送前先运行 `grok cloud list --format text`，以免启动第二个智能体。

如果在空提示符中输入 `&` 只输入了普通的 `&`，说明云智能体已关闭。运行 `grok cloud list --format text`；其回复会指出该设置。
