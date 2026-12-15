---
title: "观察列表：暂未跟踪的编程智能体产品"
linkTitle: "观察列表"
weight: 950
date: 2026-12-01
description: >
  已经注意到、但暂不收集资料的编程智能体产品：简介与近况
---

这些产品是 2026-12-01 选定跟踪产品时整理出来的，后续收集中发现的产品补在「后续新增」一节。用户当天决定：只记录，不收资料、不建目录。以后某个产品有重大变化，或用户开始使用时，再决定是否纳入跟踪。

简介来自 2026-12-01 的检索摘要和整理时的已有了解，多为二手信息，官方网站尚未核实；后续新增条目来自当轮 industry 报道和项目 README，同样尚未逐一核实。

## 曾在第一批候选中

| 产品 | 厂商 | 形态 | 简介 |
| --- | --- | --- | --- |
| GitHub Copilot | GitHub（微软） | IDE 插件、CLI、云端 coding agent、桌面 app | Copilot CLI 2026-02 正式发布，可把任务转交云端 coding agent；Build 2026 推出 Copilot 桌面 app。按装机量和企业覆盖是最大的编程助手之一 |
| Devin（含 Windsurf） | Cognition | 云端自主 agent、IDE | Cognition 2026-04 把 Devin 集成进 Windsurf，2026-06 改名为 Devin Desktop，同时管理本地编辑与云端 agent |
| Trae | 字节跳动 | AI IDE | 国内 AI 原生 IDE，面向个人和中小团队，有免费额度 |
| Cline | Cline（开源） | VS Code 插件 | 开源 IDE 插件 agent 的基线产品，Apache-2.0 |

## 海外

| 产品 | 厂商 | 形态 | 简介 |
| --- | --- | --- | --- |
| Amp | Amp（2025-12 从 Sourcegraph 拆分） | CLI、IDE 插件 | Sourcegraph 联合创始人 Quinn Slack 带领独立运营 |
| Factory Droid | Factory | CLI、IDE、桌面、云端 | 可 headless 运行的终端 agent |
| Kiro | AWS | IDE、CLI、Web | 强调规格（spec）驱动开发与 steering |
| Kilo Code | Kilo（开源） | VS Code、JetBrains、CLI | 由 Cline 与 Roo Code 分叉而来，MIT |
| Aider | 开源项目 | CLI | 较早的开源终端结对编程工具 |
| Zed | Zed Industries | 编辑器 | 内置 agent 的开源编辑器 |
| Augment Code | Augment | IDE 插件、CLI | 主打大型代码库上下文 |
| Junie | JetBrains | JetBrains IDE | JetBrains 自家的编程 agent |

## 国内

| 产品 | 厂商 | 形态 | 简介 |
| --- | --- | --- | --- |
| Qoder（含 Qoder CN） | 阿里 | AI IDE、插件 | 通义灵码已改名 Qoder CN，改为 Credits 计费 |
| CodeBuddy | 腾讯 | IDE、插件 | 基于混元代码模型，与腾讯云生态联动；腾讯 WorkBuddy 出自同一团队 |
| Kimi Code | 月之暗面 | CLI、IDE 插件、Web | 依托 Kimi 长上下文模型的编程 agent |
| 文心快码 Comate | 百度 | IDE 插件 | 百度的编程助手 |
| Qwen Code | 阿里通义 | CLI | 开源终端 agent |

## 后续新增

2026-12-15 补充：2026-12 上旬 industry 资料收集中发现、暂不纳入跟踪的编程智能体产品。

| 产品 | 厂商 | 形态 | 简介 |
| --- | --- | --- | --- |
| Lumo Code | Proton（瑞士） | CLI（Windows、macOS、Linux） | 2026-12-10 发布，GPLv3 开源；默认使用基于 Z.ai GLM-5.3 的 Lumo 2.0 Max，在 Proton 欧洲服务器上推理，主打隐私；支持第三方与本地模型、MCP，以及自动发现问题并准备修复的 Hunting 功能 |
| MiniMax Code | MiniMax | CLI、SDK | 2026-12-09 随技术报告以 MIT 许可开源；`mcode` 终端应用，支持多家模型提供商，采用 Tool Search、PTC、上下文压缩和 Bunny 协调者等 harness 机制 |
| fx | Vercel Labs | CLI、SDK（可嵌入） | 用 Zig 编写的单文件原生编程智能体（实验性，Apache-2.0）；可通过 `fx ask`、ACP 编辑器接入和 libfx 嵌入，支持多种模型登录方式、MCP、skills 与 `AGENTS.md` |
| Kite | JetBrains | Slack 智能体（JetBrains Air） | 2026-12-09 开放早期访问；在 Slack 中调用 Claude Code、Codex 或 Junie 完成任务、开 PR，带团队共享记忆和事件触发；面向 JetBrains 商业客户，按 AI credits 计费 |

## 生成应用的平台

按 tracking.md 的范围定义暂不纳入，只观察。

| 产品 | 厂商 | 简介 |
| --- | --- | --- |
| Lovable | Lovable | 从描述生成完整 Web 应用 |
| Bolt.new | StackBlitz | 浏览器内生成并运行全栈应用 |
| v0 | Vercel | 生成前端界面与应用 |
| Replit Agent | Replit | 在 Replit 云端环境中生成并部署应用 |
