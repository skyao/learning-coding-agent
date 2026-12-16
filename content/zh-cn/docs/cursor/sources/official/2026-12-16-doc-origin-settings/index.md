---
title: "Origin 的仓库与代码库设置"
linkTitle: "Origin 设置"
date: 2026-12-16
originalTitle: "Settings"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/settings"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：仓库设置中团队仓库包含 Access 标签页，个人仓库包含 Collaborators 标签页，其余为 General、Apps、Rules and Protections 和 Advanced；个人仓库始终为 Private 且默认仅自己可见，团队仓库创建时可设 Internal 或 Private，切换为 Private 时操作者自动保留管理员权限。Advanced 中可将仓库连同 git 历史和 PR 转移到同一 organization 的另一个团队，转移会移除直接共享授权、团队组、源团队默认权限、apps、服务账户、自定义角色授权和待处理邀请等，旧名称持续重定向并保留；Detach from GitHub 会停止同步并把 Origin 副本变成独立仓库。代码库设置管理团队级权限、Slack 通知（PR 事件 DM、定时个人提醒、频道订阅）和重命名；私有或内部仓库的活动不会发布到与其他组织共享的 Slack Connect 频道，保存订阅会失败，已有订阅在该频道不再共享后恢复发布。重命名需代码库管理员，仓库会移到新路径，旧链接和克隆继续重定向，使用旧名称的自动化需手动更新。

**保留理由**：记录仓库设置的标签差异、可见性默认值、仓库转移与解绑的影响，以及代码库级权限、Slack 通知和重命名规则。

---

设置（Settings）

> [!NOTE]
>
> Origin 目前处于早期 beta 版。你可以创建仓库、使用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并拉取请求，并与你的 Grok Build 团队共享。

## 仓库设置

在 [Origin 网页版](https://cursor.com/codebase)中打开一个仓库，然后选择 **Settings** 标签页。这些设置应用于单个仓库。关于团队级的 Origin 设置，见[代码库设置](#codebase-settings)。

**Settings** 下的标签页取决于仓库的所有者。仓库可见性和 **Access** 标签页只会出现在团队所有的仓库上；个人仓库则在 **Collaborators** 下管理共享。

* 团队所有的仓库：**General**、**Access**、**Apps**、**Rules and Protections** 和 **Advanced**
* 个人仓库：**General**、**Collaborators**、**Apps**、**Rules and Protections** 和 **Advanced**

Access、Collaborators 和 Rules and Protections 的界面正在重新设计；在早期 beta 期间，标签和布局可能会变化。

### General（常规）

#### 同步状态

对于[从 GitHub 镜像](https://docs.grok.com/build/agents-window/origin/mirror-github)的仓库，**Sync Status** 会将 Origin 显示为镜像方、GitHub 显示为来源方，并提供指向源仓库的链接。在 Origin 上创建的仓库不显示同步状态。

### Access（访问）

> [!NOTE]
>
> **Access** 仅适用于团队所有的仓库。对于个人账户所有的仓库，见 [Collaborators](#collaborators)。

使用 **Access** 查看谁可以访问此仓库。

可见性在[创建仓库](https://docs.grok.com/build/agents-window/origin/create-repository)时选择。**Internal** 仓库对 Grok Build 团队中所有有权访问该代码库的人可见。**Private** 仓库仅对直接或通过代码库权限获得访问权的成员可见；当仓库切换为 Private 时，做出更改的人会自动保留管理员访问权限。

团队范围的 Origin 访问权（谁可以启用 Origin、创建仓库或禁用该功能）在[代码库设置](#permissions)中管理。

如需授予内置策略不覆盖的一组权限，见[自定义访问策略](https://docs.grok.com/build/agents-window/origin/access-policies)。

\[图：Origin 仓库的 Settings Access 标签页：该仓库为 Internal，团队和代码库及其角色（从 Admin 到 Read）列于其中。\]

### Collaborators（协作者）

> [!NOTE]
>
> **Collaborators** 仅适用于个人账户所有的仓库。团队所有的仓库在 [Access](#access) 下管理访问。

在个人账户下创建的仓库始终为 **Private**，默认仅对你可见。使用 **Collaborators** 邀请特定用户并授予他们访问此仓库的权限。

个人仓库没有按仓库设置的可见性控制；如果你需要类似 Internal 的团队范围访问，请在团队代码库下创建仓库。

### Rules and protections（规则与保护）

**Rules and Protections** 用于配置仓库的分支规则和合并保护。可用控件可能会在早期 beta 期间扩展。

### Apps（应用）

仓库的 **Apps** 标签页显示为此仓库安装的应用。要安装或管理应用，请选择 **Manage Apps**，它会打开代码库级的 [Apps 设置](https://docs.grok.com/build/agents-window/origin/apps)。

### Advanced（高级）

#### 转移到另一个团队

在 **Danger Zone** 中，**Transfer** 会把仓库连同其 git 历史和拉取请求一起移动到另一个团队的代码库。其可见性保持不变。团队代码库中的仓库可以移动到同一[组织](https://docs.grok.com/build/agents-window/enterprise/organizations)内的另一个团队，个人账户所有的仓库可以移动到该所有者拥有的某个团队中；仓库不能移动到个人账户。你需要当前代码库的管理员访问权以及目标位置创建仓库的权限。链接到 GitHub 的仓库在从 GitHub 解除关联之前无法转移。转移已解除关联的仓库会永久移除 GitHub 链接，因此无法重新关联。

选择 **Transfer**，选择一个**目标位置（Destination）**，如果想要重命名仓库，填写 **New name (optional)**，然后选择 **Preview**。预览会列出移动后将被移除的访问权限；勾选两个确认复选框，然后选择 **Transfer**。

任何通过目标位置自身设置获得访问权的人，在仓库移动后都会获得对该仓库的访问权；执行转移的人之后会成为该仓库的管理员。之前直接与仓库共享的人员，只有在其属于目标团队或该组织中的另一个团队时才会保留访问权；团队组、源团队的默认权限、应用、服务账户、自定义角色上的授权以及待处理的邀请不会随仓库转移。移动时移除的访问权限在仓库移回后不会恢复。

旧名称会继续重定向到该仓库并为其保留，在网页、API 和 git 中均如此；git 会打印新位置，以便你运行 `git remote set-url origin <new-repository-url>`。使用旧代码库名称或仓库名称的自动化不会随仓库移动。

#### 从 GitHub 解除关联

在 **Danger Zone** 中，**Detach from GitHub** 会停止与 GitHub 同步，并把 Origin 副本变成独立的 Origin 托管仓库：Origin 成为事实来源，推送到 Origin 远程的提交不再流向 GitHub。你的 GitHub 仓库不受影响。

## 代码库设置

代码库设置应用于你团队的所有 Origin 仓库，而不是单个仓库。从 [Origin 网页版](https://cursor.com/codebase)的代码库主页打开代码库设置，它与仓库的 **Settings** 标签页相互独立。

### 权限

团队级权限控制谁可以使用你代码库的 Origin：谁可以访问你已认领的代码库名称下的仓库，以及 Origin 如何与你的 Grok Build 团队成员资格关联。

* 任何团队成员都可以[认领代码库名称](https://docs.grok.com/build/agents-window/origin#enable-origin)并启用 Origin；无法创建仓库的成员可以选择 **Ask Admin for Access**，向团队管理员发送邮件
* 一旦 Origin 启用，管理员可以创建仓库，并使用 Permissions 向其他成员授予访问权（包括仓库创建权限）
* 管理员可以随时从 dashboard 为团队禁用 Origin；处于旧版隐私模式（legacy privacy mode）的团队无法启用 Origin，因此如果你想要访问权限，请先切换到[隐私模式](https://docs.grok.com/build/agents-window/help/security-and-privacy/privacy#how-do-i-enable-privacy-mode)

Permissions 界面中的具体控件可能会在早期 beta 期间变化。

要为代码库定义你自己的权限集，见[自定义访问策略](https://docs.grok.com/build/agents-window/origin/access-policies)。

### 通知

使用代码库设置中的 **Notifications** 选择代码库各仓库中哪些拉取请求事件会通过 `@Build` 向你发送 Slack 私信（DM）。如果你的 [Slack](https://docs.grok.com/build/agents-window/integrations/slack) 账户尚未关联，请在 **Slack** 行上进行连接。然后开启你想要的事件：**Review requested**、**Pull request merged**、**Review submitted**、**Comment** 和 **Mention**。**Apps and bots** 包含来自应用和机器人的活动，**Ignore drafts** 会跳过草稿拉取请求。每个开关一经更改就会立即保存。

要从 Slack 打开这些设置，请在私信菜单中选择 **Manage notifications**。

**定时个人提醒（Scheduled personal reminders）**会按重复计划向你发送打开中的审查请求的 Slack 私信摘要。选择 **Add reminder**，然后选择 **Days**（**Weekdays**、**Every day** 或 **Custom**）、**Times**、**Time zone** 和 **Repositories**。开启 **All open pull requests** 可列出这些仓库中所有开放的拉取请求，而不仅仅是你的审查请求。**Ignore drafts**、**Ignore approved pull requests** 和 **Labels** 可缩小摘要范围。要停止某个提醒，在其所在行选择 **Remove**，然后用 **Remove reminder** 确认。你之后可以再次添加它。

**频道订阅（Channel subscriptions）**会在 Slack 频道中发布代码库各仓库的拉取请求活动。请先把 `@Build` 邀请到频道中。只有频道成员才能管理其订阅。选择 **Add subscription**，选择频道和一个仓库，然后挑选要发布的事件：**Pull requests**、**Reviews** 或 **Comments**。添加 **Labels** 则仅在拉取请求具有每个标签时才发布。对于私有或内部仓库，频道中的所有人（包括之后加入的人）都能看到其活动。

Grok Build 不会把私有或内部仓库的活动发布到通过 Slack Connect 与其他组织共享的频道，包括存在待处理邀请的频道。在此类共享频道中为这类仓库保存订阅会失败，并提示 "This channel is shared with another organization, so it can't get updates from a private repository."（或 "an internal repository"）。已有订阅会保持保存状态，并在该频道不再共享后重新开始发布。

### 重命名代码库

要重命名代码库，你需要是[代码库管理员](https://docs.grok.com/build/agents-window/origin/access-policies#who-can-use-custom-policies)。

在代码库页面中，前往 **Advanced** 并选择 **Rename**。输入新名称，然后选择 **Rename**。

重命名后：

* 每个仓库都会移动到新路径。
* 旧仓库链接和克隆会继续重定向到新名称。其他任何人都无法认领旧名称。
* 你可以改回旧名称。
* SSH 证书可继续使用旧路径正常工作。
* 使用旧名称的自动化需要手动更新。
