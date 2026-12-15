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
translation: 待翻译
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
