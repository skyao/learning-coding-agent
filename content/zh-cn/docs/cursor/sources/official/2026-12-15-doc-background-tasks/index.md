---
title: "后台任务（Terminal UI）"
linkTitle: "后台任务"
date: 2026-12-15
originalTitle: "Background tasks"
sourceUrl: "https://docs.grok.com/build/features/background-tasks"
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

**内容摘要**：Grok 可在对话继续时在后台运行命令、子智能体和监视器，按 Ctrl+G 打开任务面板查看当前运行项，/tasks 在滚动记录中输出快照，Ctrl+B 将运行中的前台命令降级到后台；这与智能体的 todos（在智能体界面按 Ctrl+T 查看）不同，后者跟踪计划中的多步工作而非运行中的进程。智能体会自行把开发服务器、构建等长时命令作为后台任务启动并按需收集输出，也可在滚动记录中选中任务按 x 终止。定时提示可通过 /loop 按任意间隔（如 30s、2h）重复触发，省略间隔则由智能体自行决定节奏；每次触发是新的智能体轮次，循环会持续到指示智能体停止。监视器可附着到脚本，实时把脚本每行输出作为会话通知，适合监控日志、CI 运行或端口，需保持脚本输出精简。运行轮次期间提交的提示会进入队列而不会丢失，Ctrl+; 切换队列面板，/queue 列出队列，聚焦时可编辑、重排、删除或发送排队的提示。

**保留理由**：覆盖后台命令、/loop 定时提示、监视器脚本和提示队列的入口、快捷键与基本行为。

---
