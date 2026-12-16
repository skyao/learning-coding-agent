---
title: "Codex 文档：用 Codex 评审 GitHub 拉取请求"
linkTitle: "GitHub PR 评审"
date: 2026-12-15
originalTitle: "Review GitHub pull requests with Codex"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/github"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的插图位置保留为文字说明行（Illustration: ...），未含图片文件；另含一个指向 YouTube 的视频链接行。已翻译。

**内容摘要**：文档说明如何使用 Codex 代码评审对 GitHub pull request 进行额外评审：Codex 阅读 PR diff、遵循仓库指引，并发布聚焦严重问题的标准 GitHub 代码评审。用户可在 PR 评论中 @codex review 触发评审，也可在 Codex 设置中开启 Automatic review 并选择触发时机；在 GitHub 中 Codex 只标记 P0 和 P1 问题。可通过在 AGENTS.md 中添加 ## Code Review Rules 段落定制评审规则，文档给出规则编写建议和示例。Security Review 处于研究预览阶段，可检查 PR diff、仓库上下文及配置的威胁模型或安全指引，通过自动安全评审或 @codex security review 触发。文档最后列出评审未触发时的排查步骤。

**保留理由**：这是 Codex 代码评审接入 GitHub 的官方配置和使用说明，包含触发方式、AGENTS.md 评审规则格式和 Security Review 设置，补充了已收资料中的 PR 评审流程细节。

---

用 Codex 评审 GitHub 拉取请求

使用 Codex 代码评审在 GitHub 拉取请求（pull request）上获得又一次高信噪比的评审。Codex 阅读拉取请求的 diff，遵循你的仓库指引，并发布聚焦严重问题的标准 GitHub 代码评审。Security Review 处于研究预览阶段，可对拉取请求中的潜在安全问题提供更深入的评审。

[观看：Codex 代码评审演示](https://www.youtube.com/watch?v=HwbSWVg5Ln4)

## 开始之前

请确保你具备：

- 一个连接到 Codex 的 GitHub 仓库。旧版集成的设置见 [Codex Cloud (Legacy)](https://learn.chatgpt.com/docs/environments/cloud-environment)。
- 对 [Codex 代码评审设置](https://chatgpt.com/settings/code-review)的访问权限。
- 一个 `AGENTS.md` 文件（如果你希望 Codex 遵循仓库专属的评审指引）。

## 设置 Codex 代码评审

要配置自动评审，你需要一个已连接的 GitHub 仓库，以及针对该仓库设置的 GitHub push 或 admin 权限。

1. 把你的 GitHub 仓库连接到 Codex。
2. 前往 [Codex 设置](https://chatgpt.com/settings/code-review)。
3. 选择你的仓库，然后在 **Review code** 下打开 **Automatic review**。

> 插图：Codex 设置页面，显示仓库列表和个人 Automatic review 开关

## 请求一次 Codex 评审

1. 在拉取请求评论中提及 `@codex review`。
2. 等待 Codex 做出反应（👀）并发布评审。

> 插图：一条包含 @codex review 的拉取请求评论

Codex 会像队友一样在拉取请求上发布评审。在 GitHub 中，Codex 只标记 P0 和 P1 问题，使评审评论聚焦于高优先级风险。

> 插图：拉取请求上 Codex 代码评审的示例

## 启用自动评审

要为你的拉取请求启用自动评审，请在 [Codex 设置](https://chatgpt.com/settings/code-review)的 **Personal preferences** 下打开 **Automatic review**。通过 **Review trigger** 选择评审何时运行。这适用于已启用代码评审的仓库，并且不需要 `@codex review` 评论。

## 自定义 Codex 评审的内容

Codex 会在你的仓库中搜索 `AGENTS.md` 文件，并遵循适用的代码评审规则。将 `## Code Review Rules` 小节添加到最接近规则所管辖代码的那个文件中。在有帮助时，用 `###` 标题对相关检查进行分组。

例如，一个实验上报服务可以避免暴露后行为改变比较队列：

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

把仓库范围的规则放在根目录的 `AGENTS.md` 中，把服务专属的规则放在嵌套文件中，例如 `services/experiment_reporting/AGENTS.md`。Codex 会应用涵盖每个已更改文件的根级和更具体的指引，因此无关的更改不必携带服务专属的上下文。

从两三条简洁的规则开始，它们应固化评审者经常解释的检查。有用的规则：

- **聚焦有重大影响、仓库专属的行为。** 描述需要标记的兼容性约束、数据边界或不安全的副作用，以及为什么这很重要。
- **说明安全路径或例外情况。** 给 Codex 足够的上下文来区分真正的问题与预期行为。
- **让规则范围明确且持久。** 优先描述结果而非可能变化的函数名，并把指引放在它所管辖的代码附近。
- **把机械化检查留在 CI 中。** 不要把格式、lint 和其他确定性检查写进评审规则。

打开一个有代表性的拉取请求，用 `@codex review` 请求评审。根据你看到的发现和反馈完善规则，并缩小或删除会产生噪声的指引。

代码评审规则引导 Codex；它们不替代测试、分支保护或必需的审批。

如果需要一次性的关注重点，可以把它加到你的拉取请求评论中：

`@codex review for issues in the database migration`

## 安全审查（Security Review）

Security Review 是为那些希望特别关注拉取请求中安全问题的客户提供的附加评审。它通过分析拉取请求 diff、辅助的仓库上下文以及配置的威胁模型或安全指引，在安全专属风险方面比 Code Review 更深入。

Code Review 在常规评审中也能识别与安全相关的问题，因此你可能会偶尔看到 Code Review 与 Security Review 的发现有所重叠。

### 设置 Security Review

更详细的设置说明和配置选项见 [Security Review](https://learn.chatgpt.com/docs/security/security-review)。

1. 把你的 GitHub 仓库连接到 Codex。
2. 前往 [Codex 设置](https://chatgpt.com/settings/code-review)。
3. 选择你的仓库。在 **Review security vulnerabilities** 下打开 **Auto security review**，并通过 **Review** 选择哪些人的拉取请求接受评审。将 **Trigger** 设为 **Whenever code review runs**，使其与 Code Review 一同运行。

### 请求一次 Security Review

要手动请求 Security Review，请在拉取请求中添加这条评论：

`@codex security review`

Codex 会在评审运行时做出反应，然后直接在拉取请求上发布安全发现。打开关联的 Codex 任务，选择 **Security Report** 标签页查看完整报告。

## 排查代码评审问题

如果 Codex 没有做出反应或没有发布评审：

- 确认你已在 [Codex 设置](https://chatgpt.com/settings/code-review)中为仓库打开代码评审。
- 确认该拉取请求属于连接到 Codex 的 GitHub 仓库。
- 在拉取请求评论中使用准确的触发词 `@codex review`。
- 对于自动评审，检查仓库设置下的 **Automatic review** 以及 [Codex 设置](https://chatgpt.com/settings/code-review)中的 **Personal preferences**。确认拉取请求事件与你的评审触发设置相匹配。
