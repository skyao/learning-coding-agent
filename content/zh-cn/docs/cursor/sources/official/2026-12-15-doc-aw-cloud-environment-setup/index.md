---
title: "云端环境配置（Cloud environment setup）"
linkTitle: "云端环境配置"
date: 2026-12-15
originalTitle: "Cloud environment setup"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/setup"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cloud agents 在隔离的 Ubuntu 或 Windows 环境中运行，环境包含克隆的仓库、依赖、secrets、启动命令和网络访问，可在 Cloud Agents dashboard 新建。推荐 agent-driven setup，称可在 less than 10 minutes 内完成，由 setup agent 提议基础镜像和脚本并验证 Build，保存后才生效。基础镜像可选默认镜像 + `baseInstall`（beta）、Dockerfile 的 `build`、自定义 `image` 或 `snapshot`；脚本字段按顺序为 `baseInstall`、`install`、`start` 和 `terminals`，其中 `baseInstall` 与 `install` 必须幂等，`install` 在每次 Build 克隆后运行，`start`/`terminals` 在每次 agent 启动时运行且在共享 tmux 会话中。`repositoryDependencies` 只为同主机（GitHub 还需同 owner 且可 push）的额外仓库添加 git 凭据；`clone` 支持 depth、shallowSince、singleBranch、tags、filter、bundleUri、extraArgs，默认浅克隆为找分叉点最多深挖五轮、每轮 100 commit。另支持多仓库环境、`AGENTS.md` 的 Cloud 专属说明，以及 Start from scratch（需含 Cloud Agents 和 Origin 的计划，非 Free/Plus）创建 Origin 草稿仓库、转发端口预览和 Vercel 发布。

**保留理由**：给出环境脚本字段与执行时机、clone 选项及冲突与浅克隆限制、repositoryDependencies 条件、资源限制和 Start from scratch 的套餐门槛。

---
