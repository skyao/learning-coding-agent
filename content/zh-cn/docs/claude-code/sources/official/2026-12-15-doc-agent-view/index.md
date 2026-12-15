---
title: "文档：用 agent view 管理多个智能体"
linkTitle: "Agent view 多会话管理"
date: 2026-12-15
originalTitle: "Manage multiple agents with agent view"
sourceUrl: "https://code.claude.com/docs/en/agent-view"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程, 产品形态]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Agent view 处于 research preview，通过 `claude agents` 打开，把本机所有后台 Claude Code 会话集中在一屏，显示运行中、需要输入和已完成的会话；每个后台会话都是完整对话，脱离终端也能持续运行。在底部输入提示词并按 Enter 可派发新会话，按 Space 打开 peek 面板查看最近输出并回复，按 Enter 或 → 附加到完整会话，按 ← 或运行 /bg 可把现有会话转入后台，还可用 defaultToAgentsView 让 claude 默认打开 agent view。列表按状态分组为 Ready for review、Needs input、Working、Completed，支持 Ctrl+T 固定、Ctrl+X 两次删除、a:/s:/n:/o: 过滤器以及在派发输入框输入 /resume 恢复旧会话；行摘要是由 Haiku-class 模型生成的单行说明，会话活跃工作时最多每 15 秒更新一次。后台会话由单独的 supervisor 进程托管，关闭 agent view 后仍继续运行，已完成或等待下一条消息且未附加约一小时的会话会被停止进程以释放资源；派发或通过 `claude --bg` 启动的会话在编辑文件前会迁入 `.claude/worktrees/` 下的隔离 git worktree，也可用 `claude attach`、`claude logs`、`claude stop`、`claude respawn`、`claude agents --json` 等命令从 shell 管理。文档还覆盖权限模式与模型/effort/fast mode 默认值、配置与插件/MCP 传递、worktree 删除规则、supervisor 停止或计算机关机后的恢复、故障排查，以及后台会话同样消耗订阅配额、运行在本机等 limitations。

**保留理由**：详细说明了 agent view 的多会话监控与派发界面、键盘操作、后台 supervisor 托管、worktree 隔离和 shell 管理命令，并给出大量版本历史与限制信息。
