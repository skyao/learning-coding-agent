---
title: "用 mods 定制 Claude Code"
linkTitle: "Mods：TypeScript 扩展"
date: 2026-10-01
originalTitle: "Customize Claude Code with mods"
sourceUrl: "https://claude.com/resources/articles/claude-code-mods"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 发布, 安全]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：mods 是改变 Claude Code 行为的小型 TypeScript 函数，可改写提示词、增加界面、替换内置功能或添加新功能，可自己编写或让 Claude Code 编写，随插件分发，在 CLI 和桌面应用中可用。Claude Code 每做一件事都会发出事件（调用工具、请求权限、绘制界面片段等），mod 可在事件之前、之后、替代或包裹它执行，例如改写提示、拦截重试工具调用、批准或拒绝权限请求、在 Claude 读取前遮蔽工具输出中的密钥。多个 mod 按加载顺序运行；内置 /diff 现在是 mod，计划把更多内置功能迁为 mod。mods 不在沙箱中运行，与 Claude Code 有相同的本机权限。Team 和 Enterprise 计划及有托管设置的机器上，内置 mod sec-default 最先加载，阻止用户安装的 mod 覆盖权限 deny 规则；管理员可通过插件市场的允许或屏蔽控制。

**保留理由**：说明 mods 相对 hooks 的能力扩展（可改写事件、绘制界面、替换内置功能）、事件模型与加载顺序，以及不在沙箱、由 sec-default 和插件管控的安全边界。

---

用 mods 定制 Claude Code

今天我们推出 mods，它是改变 Claude Code 工作方式的小型 TypeScript 函数。mod 可以改写提示词、增加新的界面、替换某项内置功能，或者添加全新的功能。你可以自己编写 mod，也可以让 Claude Code 替你写一个。mods 随插件分发，所以你可以像安装和分享任何插件一样安装和分享它们。它们在 Claude Code 命令行界面（CLI）和桌面应用中都可使用。

mods 运行时对机器的访问权限与 Claude Code 本身相同。它们不在沙箱中运行，因此你只应从信任的来源安装 mods，就像安装任何来自计算机上的代码一样。

想看 mods 能做什么，[请阅读我们的第一个 mod 构建指南](https://claude.dev/blog/getting-started-with-claude-code-mods/)。

### 我们为什么开发 mods

开发者一直希望对 Claude Code 的工作方式有更多控制权，而不必等我们发布某项功能。[Hooks](https://code.claude.com/docs/en/hooks) 曾帮助用户获得了一部分这种控制能力，但 hooks 无法改写事件、绘制新界面或替换功能。mods 可以。

我们希望 Claude Code 用起来像是你自己的工具，让你能按自己的工作方式塑造它。我们在发布前[在 GitHub 上分享了 mods 的设计](https://github.com/anthropics/claude-code/issues/91870)，以收集开发者的反馈。感谢每一位参与讨论的人。

### mods 的工作方式

Claude Code 每做一件事，都会发出一个事件，例如调用工具、请求权限、绘制屏幕的一部分。mod 就是挂接到其中一个事件的函数。mod 可以在事件之前、事件之后或替代事件运行，也可以包裹事件，在事件前后都运行代码。用一个函数，mod 就可以：

- 在提示词到达模型之前改写它。
- 阻止、改写或重试工具调用。
- 批准或拒绝权限请求。
- 在 Claude 读取工具输出之前遮蔽其中的密钥。

mod 还可以改变你看到的画面。它可以编辑或替换 Claude Code 绘制的界面的一部分，例如工具结果或 Claude 提出的问题。它可以添加按钮和输入框，其他 mod 可以在你按下按钮时做出响应。目前，mod 可以面向终端、桌面应用或两者。

当多个 mod 挂接同一个事件时，它们按加载顺序运行。最先加载的 mod 最先看到事件，最后拿到结果。这样你就可以把不同作者的 mod 叠加使用。

你也可以用 Claude Code 给 Claude Code 写 mod。让 Claude 创建一个 mod，它可以编写 TypeScript 代码、安装它，并在你的会话中热重载它。

### 用自己的实现替换内置功能

Claude Code 的一些内置功能现在以 mod 的形式提供。例如，内置的 `/diff` 功能现在就是一个 mod，因此你可以关掉它（在 `/plugin` 中），或用自己的版本替换它。我们计划逐步把更多内置功能迁移为 mod，这样你可以把 Claude Code 精简到很小的核心，只把想要的部分加回来。

### 面向团队和企业的 mods

mods 随插件分发，所以现有的插件管控措施同样适用。管理员可以允许或屏蔽插件市场。在 Team 和 Enterprise 计划中，由所有者（owner）在管理控制台设置；在 Claude API 和第三方 API 计划中，管理员把托管设置推送到用户的机器。

在 Team 和 Enterprise 计划中，以及在任何配置了托管设置的机器上，一个名为 `sec-default`（「安全默认值」）的内置 mod 会最先加载。它会阻止用户安装的 mod 做有风险的事情，例如覆盖你的权限拒绝规则。你可以[查看源代码](http://github.com/anthropics/claude-code/tree/main/mods)了解它限制了哪些行为。管理员也可以改为先加载自己的 mod。如果你这样做，请把 `sec-default` 加入你的列表，以保留它的限制。

团队还可以用 mods 构建自己的管控措施和功能。例如：

- **CI/CD 状态：** mod 可以在对话旁边的窗格中显示流水线状态，并在构建通过或失败时更新。
- **生产环境防护：** mod 可以要求在任何命令接触生产配置之前先确认。
- **审计日志：** 最先加载的 mod 可以记录其他每个 mod 发出的每一次调用。

### 开始使用

mods 现已在 Claude Code 命令行界面（CLI）和桌面应用中可用。可以从 [Claude directory](https://claude.ai/directory) 安装包含 mods 的插件，或在 CLI 中运行 `/plugin`。要分享 mod，请把它打包进插件并[提交到 directory](https://claude.ai/directory/manage)。

要构建你自己的 mod，请阅读我们的[入门指南](https://claude.dev/blog/getting-started-with-claude-code-mods/)，或查看[文档](https://code.claude.com/docs/en/plugins/mods/overview)。
