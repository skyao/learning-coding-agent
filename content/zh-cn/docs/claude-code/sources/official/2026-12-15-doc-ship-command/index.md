---
title: "文档：用 /ship 和 /steward 准备 pull request"
linkTitle: "/ship 与 /steward"
date: 2026-12-15
originalTitle: "Get a pull request ready with /ship and /steward"
sourceUrl: "https://code.claude.com/docs/en/ship-command"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：/ship 是 Claude Code 终端命令，可在分支尚无 PR 时提交、推送并创建 GitHub pull request，运行 /code-review 评审，然后进入 watch 持续处理失败检查、合并冲突、评审意见和评审发现并推送修复；/steward 跳过前两步，直接对已打开的 PR 启动 watch。两者在用户会话中运行并计入用量，前提为 Claude Code v2.1.330 或更高、GitHub CLI 2.63 或更高（gh auth login 登录）、git 2.38 或更高；原生 Windows 的 watch 还需 Git for Windows 和 Claude Code v2.1.339+，在 GitLab、Bitbucket、Azure DevOps 等非 GitHub 主机上 watch 最长七天。在 auto mode 下，watch 会无需询问地处理评审发现、推送提交、合并基分支、处理并重跑失败检查、回复评论和重新请求评审；它使用用户的 gh 和 git 登录，因此 GitHub 上的操作以用户名出现。运行中的 watch 可在 /tasks 中显示为名称以 /steward --tend 开头的计划任务，用 /ship stop 停止，用 /steward 重新开始；PR 合并或关闭、被 PR Steward 打标签、七天到期、切换分支或修改 git 设置、按 Esc/Ctrl+C、会话结束或执行 /clear、/resume、/branch 等都会结束它。无人消息时 Claude Code 会在 watch 中阻止 Claude 的 gh/git 合并、批准、开启自动合并或强推等命令并限制工具；组织可用 skillOverrides 将 ship-local 和 steward 设为 off，或设 CLAUDE_CODE_DISABLE_SHIP=1（需 v2.1.331+）关闭两个命令，参数支持 low、medium、high、xhigh、max 等级（/ship 默认 high）、PR 编号/URL、+botname、远程分支（需 v2.1.331+）、stop 与 terms。

**保留理由**：详述 /ship 与 /steward 的流程、版本前提、watch 的自动操作与结束条件、安全限制、组织关闭方式和命令参数。
