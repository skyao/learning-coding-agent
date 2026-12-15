---
title: "CLI /permissions 命令：交互管理权限规则"
linkTitle: "/permissions 命令"
date: 2026-12-15
originalTitle: "Permissions command (/permissions)"
sourceUrl: "https://antigravity.google/docs/cli/commands/permissions/"
altUrls: ["https://antigravity.google/docs/cli/commands/permissions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/permissions` 命令打开 Permissions Manager 交互面板，分作用域选择、规则查看、添加或编辑规则三个面板管理细粒度权限规则。作用域包括 Project、Shared 和 Global，Project 仅作用于当前项目（未打开项目时禁用），Shared 规则跨所有 Antigravity 产品共享，Global 作用于所有会话。规则查看器有 allowlist、denylist、asklist 三个标签页，可用 A 添加、E 或 Ctrl + G 编辑、D 或 Backspace 删除规则，规则须符合 `action(target)` 格式（如 `command(git)`）。文档以将 `command(git)` 改为 `command(git diff)` 限制为仅自动允许 `git diff` 为例，演示了添加、编辑和删除规则的完整流程。

**保留理由**：补充权限规则在 TUI 中的作用域划分、三个规则列表及命令规则示例，是安全与审批规则配置的直接操作说明。

---

权限命令（/permissions）

适用平台：Antigravity CLI

在 TUI 中交互式管理细粒度的智能体权限规则。

## 概述

Antigravity CLI 使用细粒度权限引擎保护你的工作站。你可以在设置文件中手动配置这些规则，而 `/permissions` 命令会打开一个交互式的 **权限管理器（Permissions Manager）** TUI 面板，用于实时查看、添加、编辑和删除规则。

有关权限引擎如何工作、支持哪些动作以及手动配置的详情，请参阅概念性的 **[权限指南（Permissions guide）](https://antigravity.google/docs/permissions?tab=cli)**。

## 交互式管理权限

要打开权限管理器，请按以下步骤操作：

1. 在提示框中输入 `/permissions`。
2. 按 Enter。

```text
/permissions
```

### 导航与操作

权限管理器有三个面板：

1. **作用域选择器（Scope picker）**：选择要编辑的配置作用域：

    * **项目（Project）**：仅适用于当前项目的规则（未打开项目时禁用）。
    * **共享（Shared）**：在所有 Antigravity 产品之间共享的规则。
    * **全局（Global）**：适用于你所有会话的全局规则。

    使用 ↑/↓（或 J/K）导航，按 Enter 选择，按 Esc 退出。

2. **规则查看器（Rule viewer）**：查看所选作用域中配置的规则：

    * 使用 ←/→（或 Tab）在 **允许列表（allowlist）**、**拒绝列表（denylist）** 和 **询问列表（asklist）** 标签页之间切换。
    * 使用 ↑/↓（或 J/K）滚动规则列表。
    * 按 A 添加新规则。
    * 按 E（或 Ctrl + G）编辑高亮的规则。
    * 按 D（或 Backspace）删除高亮的规则。
    * 按 Esc 返回 **作用域选择器（Scope Picker）**。
3. **添加或编辑规则（Add or edit rule）**：在输入框中输入或编辑规则：

    * 规则必须遵循 `action(target)` 格式（例如 `command(git)`）。
    * 按 Enter 验证并保存规则。
    * 按 Esc 取消。

* * *

## 分步演示

下面介绍如何在 TUI 中实时查看、添加、编辑和删除规则。

### 选择作用域并查看规则

运行 `/permissions` 时，首先会打开 **作用域选择器（Scope Picker）**，其中 **项目（Project）** 处于高亮状态：

![作用域选择器，项目作用域处于高亮状态](images/img-01-2ce4fb.png)

使用 ↑/↓ 选择 **全局（Global）** 来管理全局规则，然后按 Enter 打开所选作用域的 **规则查看器（Rule Viewer）**。你可以使用 ←/→ 在 **允许（allow）**、**拒绝（deny）** 和 **询问（ask）** 标签页之间切换：

![全局规则查看器](images/img-02-855033.png)

### 添加权限规则

要让智能体自动运行 `git` 命令而无需提示，请按以下步骤操作：

1. 在 **规则查看器（Rule Viewer）** 中按 A。**添加规则（Add Rule）** 面板会在底部打开：

    ![添加规则面板](images/img-03-546eff.png)

2. 在输入框中输入 `command(git)`：

    ![输入规则](images/img-04-a686af.png)

3. 按 Enter。规则经验证并保存，你会回到 **规则查看器（Rule Viewer）**，此时 `command(git)` 已出现在允许列表中：

    ![规则保存成功](images/img-05-6afc89.png)


### 编辑权限规则

如果你想把智能体限制为仅能自动运行 `git diff`，可以编辑该规则：

1. 在 **规则查看器（Rule Viewer）** 中，使用 ↑/↓ 高亮 `command(git)`。
2. 按 E（或 Ctrl + G）。输入面板打开，并预填 `command(git)`。
3. 将文本修改为 `command(git diff)`。
4. 按 Enter 保存。新规则替换旧规则。

### 删除权限规则

要移除一条规则并恢复对这些操作进行提示，请按以下步骤操作：

1. 在 **规则查看器（Rule Viewer）** 中，高亮要删除的规则（例如 `command(git diff)`）。
2. 按 D（或 Backspace）。
3. 该规则会立即从列表中移除。

## 后续步骤

探索以下指南，了解更多安全与权限相关内容：

* **[权限指南（Permissions guide）](https://antigravity.google/docs/permissions?tab=cli)**：了解安全模型、动作类型和通配符匹配。
* **[沙箱与安全（Sandbox and security）](https://antigravity.google/docs/sandbox?tab=cli)**：配置用于运行命令的原生操作系统容器。
* **[CLI 参考（CLI reference）](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和按键绑定。
