---
title: "按仓库划分的控制项"
linkTitle: "按仓库划分的控制项"
date: 2026-12-16
originalTitle: "Per-repository controls"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/per-repository-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：页面按作用域列出 Grok Build 控制项的位置：仓库、仓库组（保存的 Cloud Agent 环境）、团队、设备和组织。仓库级控制包括 `.cursor/rules/` 项目规则、`.cursor/hooks.json` 项目 hooks、`.cursor/sandbox.json` 沙箱设置、`.cursor/permissions.json` 中的 `autoRun`、`.cursor/environment.json`、Bugbot 仓库设置与 `.cursor/config/bugbot.yaml`、`.cursor/BUGBOT.md`。仓库组级控制包括保存环境的网络访问模式与允许列表及环境密钥；团队级包括仓库阻止/允许列表、团队网络策略、团队与个人密钥、团队规则、团队 hooks、团队 Auto-review 配置和 Bugbot 团队规则；设备级包括 MDM hooks 文件，组织级包括 Protected Git Scopes。页面最后给出多作用域叠加规则：规则冲突时团队规则优先于项目规则，hooks 中任何 `deny` 优先于 `ask`、`ask` 优先于 `allow`，密钥取最具体来源等。

**保留理由**：把所有控制项映射到仓库、环境、团队、设备和组织作用域，并列出跨作用域冲突的判定优先级。

---

按仓库划分的控制项（Per-repository controls）

Grok Build 的一些控制项位于仓库中，一些位于覆盖一组仓库的保存环境中，还有一些作用于整个团队。本页将每个控制项映射到其作用域，并链接到配置它的页面。按产品界面划分的控制项见[按界面划分的控制项（Controls by surface）](https://docs.grok.com/build/agents-window/enterprise/controls-by-surface)。

## 作用域

* **仓库（Repository）。** 提交到仓库的文件，或针对单个仓库的仪表盘设置。它作用于在该仓库中工作的所有人。
* **仓库组（Repository group）。** Cloud Agent 的[保存环境（saved environment）](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-resolution-order)。一个环境覆盖一个仓库或一[组仓库](https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments)。
* **团队（Team）。** 作用于团队所有仓库的仪表盘设置。
* **设备（Device）。** MDM 工具放置在每台机器上的文件。
* **组织（Organization）。** 覆盖 Grok Build 组织中每个团队的设置。

## 仓库

| 控制项 | 设置位置 | 作用于 |
| :--- | :--- | :--- |
| [项目规则](https://docs.grok.com/build/agents-window/rules#project-rules) | `.cursor/rules/` | 该仓库中的智能体 |
| [项目钩子（hooks）](https://docs.grok.com/build/agents-window/hooks#project-hooks-version-control) | `.cursor/hooks.json` | 受信任工作区中的编辑器、Cloud Agents 和自托管机器（Self-Hosted Machines） |
| [沙箱设置](https://docs.grok.com/build/agents-window/reference/sandbox#file-locations) | `.cursor/sandbox.json` | 该工作区中智能体命令的沙箱 |
| [自动审查（Auto-review）说明](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review) | `.cursor/permissions.json` 中的 `autoRun` | 该项目中的自动审查 |
| [环境配置](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-resolution-order) | `.cursor/environment.json` | 在没有保存环境的情况下运行单仓库任务的 Cloud Agents，以及指向该文件的保存环境 |
| [Bugbot 仓库设置](https://docs.grok.com/build/agents-window/bugbot#configuration) | Bugbot 仪表盘，按仓库设置 | Bugbot 是否审查该仓库、审查者允许和拒绝列表，以及每个 PR 是否只运行一次 |
| [Bugbot 配置文件](https://docs.grok.com/build/agents-window/bugbot#repository-config-file) | `.cursor/config/bugbot.yaml`，从 PR 的基础分支读取 | 该仓库的 Bugbot 触发器、effort（力度）、PR 摘要和 Autofix 模式 |
| [Bugbot 项目规则](https://docs.grok.com/build/agents-window/bugbot#project-rules) | 根目录和子目录中的 `.cursor/BUGBOT.md` | 该仓库的 Bugbot 审查 |

## 仓库组

| 控制项 | 设置位置 | 作用于 |
| :--- | :--- | :--- |
| [环境网络访问](https://docs.grok.com/build/agents-window/cloud-agent/security-network#environment-level-settings) | 保存环境的网络访问模式和允许列表 | 使用该环境的 Cloud Agents |
| [环境密钥](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-scoped-secrets) | 保存环境的密钥 | 该环境中的每个仓库，且不影响其他环境。它们永远不会到达自托管机器（Self-Hosted Machines） |

## 团队

| 控制项 | 设置位置 | 作用于 |
| :--- | :--- | :--- |
| [仓库阻止列表和允许列表](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#repository-blocklist-and-allowlist) | 团队 **Security**（安全）页面上的 **Blocklist / allowlist**（阻止列表 / 允许列表），以及每个列出仓库的文件模式 | 编辑器和 CLI。不适用于 Cloud Agents、自动化或 Bugbot |
| [团队网络策略](https://docs.grok.com/build/agents-window/security/network-controls#agent-network-access) | 团队 **Security** 页面上的 **Network access control**（网络访问控制）列表，以及其 Cloud Agent 的 **Network access policy**（网络访问策略） | 沙箱，以及 Grok Build 托管的 Cloud Agents |
| [团队和个人密钥](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#secrets) | Cloud Agents 仪表盘的 **Secrets**（密钥）选项卡，或 Cloud Agents API。密钥版本可以限定到具名仓库 | Cloud Agents，应用于每个仓库或仅具名仓库 |
| [团队规则](https://docs.grok.com/build/agents-window/rules#team-rules) | 仪表盘中的 [Rules](https://grok.com/dashboard/rules)。glob 模式可以把规则限定到匹配的文件 | 智能体，覆盖团队的所有仓库 |
| [团队钩子（hooks）](https://docs.grok.com/build/agents-window/hooks#cloud-distribution-enterprise-only) | 仪表盘中的 [Hooks](https://grok.com/dashboard/rules/hooks)，仅 Enterprise 提供 | 团队成员的桌面应用，以及 Cloud Agents |
| [团队自动审查配置](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review) | 团队仪表盘 | 每位成员的自动审查 |
| [Bugbot 团队规则](https://docs.grok.com/build/agents-window/bugbot#team-rules) | Bugbot 自动化（Bugbot Automations） | 每个已启用仓库的 Bugbot 审查 |

## 设备和组织

| 控制项 | 设置位置 | 作用于 |
| :--- | :--- | :--- |
| [MDM 钩子](https://docs.grok.com/build/agents-window/hooks#mdm-distribution) | Linux 和 WSL 上的 `/etc/cursor/hooks.json`，macOS 上的 `/Library/Application Support/Cursor/hooks.json`，Windows 上的 `C:\ProgramData\Cursor\hooks.json` | 该机器上的 Grok Build |
| [受保护的 Git 范围（Protected Git Scopes）](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#protected-git-scopes) | 针对一个 Git 组织、组或命名空间的 [Integrations](https://grok.com/dashboard/integrations)（集成）选项卡 | 该范围仓库上的 Cloud Agents、自动化和 Bugbot。只有你组织的团队可以使用它们 |

## 作用域如何叠加

当一个控制项在多个作用域设置时，以下规则决定生效的内容：

* **规则。** 团队规则、项目规则和用户规则都会生效。指导内容冲突时，团队规则优先，其次是项目规则。见[团队规则](https://docs.grok.com/build/agents-window/rules#team-rules)。
* **钩子。** 所有来源的钩子都会运行。任何 `deny` 都优先于 `ask`，`ask` 优先于 `allow`。见[配置](https://docs.grok.com/build/agents-window/hooks#configuration)。
* **沙箱设置。** 仓库的 `sandbox.json` 优先于按用户的文件。团队管理员策略叠加在最上层，这两个文件都不能削弱它们。见[文件位置](https://docs.grok.com/build/agents-window/reference/sandbox#file-locations)。
* **自动审查说明。** 用户文件和项目文件会合并。团队自动审查配置会替换两者。见[配置自动审查](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review)。
* **Bugbot 设置。** PR 作者的个人覆盖优先，然后是 `.cursor/config/bugbot.yaml`，最后是仪表盘。该文件可以降低 Autofix 模式，但不能提高它。见[仓库配置文件](https://docs.grok.com/build/agents-window/bugbot#repository-config-file)。
* **Cloud Agent 网络访问。** 锁定的团队策略作用于每位成员和每个保存环境。没有锁定时，依次应用环境自身的模式、成员的设置、团队默认值。见[网络访问](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)。
* **密钥。** 智能体获得最具体的值：智能体启动时传入的值，然后是环境密钥、个人密钥、团队密钥。见[智能体获取哪个值](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#which-value-an-agent-gets)。
* **仓库列表。** 团队一次只维护一个列表：阻止列表或允许列表。见[选择模式](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#choose-a-mode)。

## 相关

* [按界面划分的控制项](https://docs.grok.com/build/agents-window/enterprise/controls-by-surface)
* [安全与隐私加固](https://docs.grok.com/build/agents-window/enterprise/security-hardening)
* [模型与集成](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management)
* [网络控制](https://docs.grok.com/build/agents-window/security/network-controls)
