---
title: "Pi 仓库 README"
linkTitle: "仓库 README"
date: 2026-11-05
originalTitle: "Pi"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/README.md"
altUrls: ["https://github.com/badlogic/pi-mono"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 开放与价格]
products: [pi]
updatedAt: "提交 e456b5e5da（2026-12-09）"
dateNote: "README 不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 e456b5e5da）：新增「Forks and the Google AI Ultra plan sign-in」小节，说明 Google AI Ultra 套餐登录使用的 Google OAuth 客户端仅获批给 pi，fork 或基于 Pi 包构建的应用须自行注册并替换，`@earendil-works/pi-ai` 不自带客户端；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 monorepo 根目录 README.md（旧仓库 badlogic/pi-mono 已重定向到 earendil-works/pi）。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本；徽章图片保留原地址。原文存为 original.md。待翻译。

**内容摘要**：仓库 README 把 Pi 定义为「极简、可扩展、可据个人需求定制的 agent harness」，默认不带子智能体（sub-agents）和计划模式（plan mode），主张通过扩展、skills、提示词模板、主题和 Pi 包来定制；使用方式包括交互、print/JSON、RPC 和 SDK。安装用 `curl -fsSL https://pi.dev/install.sh | sh` 或 `npm install -g --ignore-scripts @earendil-works/pi-coding-agent`，要求 Node.js 22.19 或更新版本，也可用 Nix（`nix run github:earendil-works/pi/stable`）。monorepo 包含 chord、pi-telemetry、pi-ai、pi-durable、pi-agent-core、pi-coding-agent、pi-tui 七个包；Pi 不内置权限系统，默认以启动它的用户权限运行，需要隔离时给出 Gondolin 扩展、Docker、OpenShell 三种容器化模式。README 还列出供应链加固措施（直接依赖固定精确版本、`.npmrc` 中 `min-release-age=2` 等）、新贡献者的 issue/PR 默认自动关闭、鼓励分享开源编程会话（`pi-share-hf`），许可证为 MIT。新版新增一节说明 Google AI Ultra 套餐登录使用的 Google OAuth 客户端仅获批给 pi（`PI_GOOGLE_AI_ULTRA_CLIENT`），fork 或基于 Pi 包构建的应用须注册并替换自己的 Google OAuth 客户端，`@earendil-works/pi-ai` 不自带客户端。

**保留理由**：官方对 Pi 定位、仓库包结构、权限边界和供应链策略的集中表述，可作为这些说法的出处。
