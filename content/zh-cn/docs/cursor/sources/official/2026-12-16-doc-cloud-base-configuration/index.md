---
title: "团队与组织基础配置"
linkTitle: "团队和组织基础配置"
date: 2026-12-16
originalTitle: "Team and organization base configuration"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/base-configuration"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址；页面中的图片下载到 images/。

**内容摘要**：团队和组织可各设置一个共享的 Base install script，在克隆仓库前统一安装所有环境共需的工具，默认应用于 Ubuntu 平台，也仅在同一平台的环境生效。组织配置先于团队配置运行，团队管理员可在 Environment defaults 修改，组织管理员仅能在已登录的浏览器会话中修改，且需使用允许存储的 Privacy Mode，不支持 Privacy Mode (Legacy)。基础配置运行在默认镜像上，若环境原本使用快照、Dockerfile 或自定义镜像，会改用默认镜像并显示警告。共享脚本失败会使继承它的每个环境的下一次 Build 停止，环境继续从上次成功构建启动。

**保留理由**：记录了团队/组织级基础安装脚本的层级、权限、生效顺序以及故障和基础镜像覆盖边界。

---

团队与组织基础配置

基础配置（Base configuration）是由团队或组织为其所有[环境](https://docs.grok.com/build/agents-window/cloud-agent/setup)一次性设置的共享**基础安装脚本（Base install script）**。

> [!NOTE]
>
> 基础配置正在逐步推出。如果你在 **Cloud Agents** 下看不到**环境默认值（Environment defaults）**，说明你的团队尚未获得该功能。要申请访问权限，请联系你的 Grok Build 账户代表，或发送邮件至 [support@x.ai](mailto:support@x.ai)。

[]()

## 为什么使用基础配置

基础配置免去了在每个环境中重复相同设置的麻烦：

* 为整个团队或组织一次性设置共享工具。
* 保持环境一致，因为每个环境都会在运行自己的脚本之前先运行相同的共享脚本。
* 新环境在第一次 Build 时就会获得共享工具，无需额外设置。

![堆叠的三层。组织基础配置横跨顶层。其下，Team A 和 Team B 的基础配置各占一半。最底层是四个环境配置，每个团队下各有两个。](images/img-fix-632091.webp)

它如何应用于环境：

* 组织的 `baseInstall` 先运行，然后是团队的，之后才会克隆你的仓库。接着运行环境自己的脚本。
* 它仅适用于与基础配置处于同一平台的环境（默认是 Ubuntu）。
* 它运行在默认镜像上。见[环境切换到默认镜像](#an-environment-switched-to-the-default-image)。

关于各层由谁设置及其覆盖范围，见[团队与组织基础配置](#team-vs-organization-base-configuration)。

## 设置团队或组织基础配置

[]()

开始前，请确保：

* 你是[管理员](https://docs.grok.com/build/agents-window/enterprise/organizations#roles)：团队基础配置需要团队管理员，组织基础配置需要组织管理员。组织基础配置只能在已登录的浏览器会话中更改，因此 agent 无法更改它。
* 你的团队使用的[隐私模式（Privacy Mode）](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance)设置允许存储。基础配置不适用于[隐私模式（旧版，Privacy Mode (Legacy)）](https://docs.grok.com/build/agents-window/cloud-agent/security-network)。

要更改共享的**基础安装脚本**：

1. 打开 [Grok Dashboard](https://grok.com/dashboard)，前往 **Cloud Agents**。
2. 打开[**环境默认值**](https://grok.com/dashboard/cloud-agents/environments/defaults)（团队）或[**组织环境默认值（Organization environment defaults）**](https://grok.com/dashboard/cloud-agents/environments/organization-defaults)（组织）。
3. 如果基础配置应适用于 Ubuntu 以外的平台，设置**平台（Platform）**。
4. 编辑**基础安装脚本**，然后保存。它在仓库被克隆之前运行，因此不能依赖仓库文件。

[]()

保存后，更改到达各个环境的时间不同：

* **团队基础配置：**团队最常使用的环境会立即重建。其他环境会在下一次 Build 时应用更改。
* **组织基础配置：**每个环境都会在下一次 Build 时应用更改。

## 团队与组织基础配置

团队基础配置和组织基础配置在谁能更改、在哪里设置以及覆盖范围上有所不同：

| | 团队基础配置 | 组织基础配置 |
| :-- | :-- | :-- |
| 谁能更改 | 仅团队管理员 | 仅组织管理员，且只能在已登录的浏览器会话中更改（agent 不能） |
| 在哪里设置 | [**环境默认值**](https://grok.com/dashboard/cloud-agents/environments/defaults) | [**组织环境默认值**](https://grok.com/dashboard/cloud-agents/environments/organization-defaults) |
| 适用范围 | 团队的环境及其成员的个人环境，限于基础配置所设置的平台（除非另行选择，默认是 Ubuntu） | 组织中的每个团队，但关联到多个组织的团队除外 |
| 何时运行 | 在组织基础配置之后、克隆之前 | 在团队基础配置之前、克隆之前 |

团队和组织各有一个基础配置，适用于其在所设置平台（默认 Ubuntu）上的所有环境。

> [!TIP]
>
> 只将基础配置用于每个环境都需要的工具。将特定于某个仓库或环境的内容安装在该环境自己的**基础安装脚本**或**安装脚本（Install script）**中，它们会在共享层之后运行。

## 故障排查

基础配置可能导致环境的 Build 出现两类问题。

[]()

[]()

### 共享脚本失败

共享的**基础安装脚本**失败会导致继承它的每个环境的下一次 Build 停止。它在仓库被克隆之前运行，因此环境自己的脚本不会在本次 Build 中运行。在出现新的成功 Build 之前，这些环境会继续从上次成功的 Build 启动。

请你的团队管理员（针对团队基础配置）或组织管理员（针对组织基础配置）在[**环境默认值**](https://grok.com/dashboard/cloud-agents/environments/defaults)或[**组织环境默认值**](https://grok.com/dashboard/cloud-agents/environments/organization-defaults)中修复共享脚本。

### 环境切换到默认镜像

基础配置运行在默认镜像上。当共享的 `baseInstall` 应用于使用快照、Dockerfile 或自定义镜像的环境时，该环境会丢弃该基础，改用默认镜像构建，并显示警告。见[基础配置替换自定义基础](https://docs.grok.com/build/agents-window/cloud-agent/setup#set-up-your-base-image)。

如果环境需要其旧基础提供的工具，请将其安装在该环境自己的**基础安装脚本**中，它会在共享层之后运行。如果环境没有自定义基础就无法工作，请让团队或组织管理员更改共享基础配置。

## 相关

* [Build 和 agent 启动期间运行什么](https://docs.grok.com/build/agents-window/cloud-agent/builds#what-runs-during-a-build-and-an-agent-start)：共享层在 Build 顺序中的位置。
* [设置环境脚本](https://docs.grok.com/build/agents-window/cloud-agent/setup#set-up-your-environment-scripts)：环境自己的 `baseInstall` 和 `install`。
