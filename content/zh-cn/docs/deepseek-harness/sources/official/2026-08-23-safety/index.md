---
title: "DeepSeek Harness 安全说明（SAFETY）"
linkTitle: "安全说明"
date: 2026-08-23
sourceUrl: "https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.zh.md"
altUrls: ["https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md"]
author: "DeepSeek Harness 团队"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-01
tags: [安全, 运行环境]
products: [deepseek-harness]
updatedAt: "提交 cc8ea70dc0（2026-08-23）"
dateNote: "仓库文件不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库根目录的 SAFETY.zh.md（中文版，只收中文版）。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。

**内容摘要**：SAFETY 声明 DeepSeek Harness 是实验性的开发者预览软件，尚未接受安全审计，不得视为安全或可用于生产环境。项目可执行模型生成的代码与命令、加载第三方插件，并访问向其开放的网络、进程、凭据和文件。沙箱、审批提示与权限控制可降低风险，但不保证隔离，也不应作为不可信工作负载唯一的安全控制措施。文中列出五条使用建议（最小权限、优先在一次性虚拟机或容器中运行、备份文件、不暴露敏感凭据、运行前检查插件配置与命令），软件依 MIT License 提供，不附带保证、不承担责任。

**保留理由**：这是官方对该产品安全边界与沙箱局限的一手表述，同批其他资料不涉及这类声明。

---

安全

[English](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md) | 中文

## 实验性状态

DeepSeek Harness 是实验性的开发者预览软件。它尚未接受安全审计，不得视为安全或可用于生产环境的软件。

本项目可以执行模型生成的代码与命令、加载第三方插件，并访问向其开放的网络、进程、凭据和文件。错误的模型输出、缺陷、配置错误、恶意输入或不可信插件可能损坏宿主计算机、修改或删除文件、泄露数据或凭据，或造成其他非预期影响。

## 沙箱限制

沙箱、审批提示与权限控制可以降低风险，但不保证隔离，也不能保证防止损害。即使限制得到正确执行，也无法保护本项目获准访问的资源。

不要把 DeepSeek Harness 当作不可信工作负载唯一的安全控制措施。

## 负责任地使用

- 仅向本项目授予所需的最小权限和访问范围。
- 优先在一次性虚拟机、容器或专用环境中运行。
- 备份本项目可以访问的文件。
- 除非你接受相关风险，否则不要向其暴露敏感凭据或数据。
- 在允许运行前检查插件、配置和拟执行命令。

## 不提供保证，不承担责任

请在充分了解相关风险的前提下使用 DeepSeek Harness。本软件依照 [MIT License](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE) 提供，不附带任何保证。在适用法律允许的最大范围内，对于使用本项目造成的计算机损坏、数据丢失或泄露、文件丢失或其他损害，作者和版权持有人不承担责任。
