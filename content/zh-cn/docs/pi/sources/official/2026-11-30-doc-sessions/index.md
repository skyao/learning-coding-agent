---
title: "Pi 文档：会话与上下文"
linkTitle: "会话与上下文"
date: 2026-11-30
originalTitle: "Sessions and Context"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md"
altUrls: ["https://docs.pi.dev/latest/sessions"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
updatedAt: "提交 9063e9d1f0（2026-11-30）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/sessions.md；文档站 docs.pi.dev/latest/sessions 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：Pi 把对话保存为会话，活动分支为下一次模型请求提供历史；除非使用 `--no-session` 否则自动保存，`--continue` 打开当前目录最近的会话，`--resume` 或 `/resume` 打开会话选择器，`/new` 新建会话。每个会话记录创建时的工作目录且不会改变，目录不存在时交互模式让用户选择 Continue、Fork 或 Cancel。会话以树形存储：`/tree` 在同一文件内移动，`/fork` 从更早的用户消息创建新会话，`/clone` 把活动分支复制成新会话，离开分支时 Pi 可生成摘要附到所进入的分支。接近模型上限时 Pi 通常自动压缩（compaction）旧历史，加入摘要并保留最近消息，不删除原会话内容，也可用 `/compact` 手动触发；会话默认存放在 `~/.pi/agent/sessions/` 并按工作目录分组，`/export` 导出 HTML 或 JSONL，`/share` 上传（有 Radius 认证时用 Radius artifact，否则用私有 GitHub gist），`/bug` 可生成私有问题报告。

**保留理由**：从用户视角说明会话树、分支与压缩的操作语义，与 SDK 文档中的 `SessionManager` 对应，是 Pi 会话模型的一手说明。

---

会话与上下文

Pi 把对话保存为会话。该会话的活动分支为下一次模型请求提供对话历史。使用会话命令可以继续工作、探索另一个分支，或减少发送给模型的历史量。

## 继续或切换会话

除非用 `--no-session` 启动，Pi 会自动保存会话。

```bash
pi --continue
pi --resume
```

`--continue` 打开当前目录最近的会话。`--resume` 打开会话选择器。在交互模式下，`/resume` 打开同一个选择器，`/new` 开始一个新会话。

每个会话记录它创建时的工作目录，并且从不改变它。Pi 在会话的工作目录中运行会话，因此工具、`@path` 引用、项目配置和上下文文件都从那里解析。

| 入口 | 工作目录 |
|---|---|
| `--continue` | 当前目录 |
| `--resume`、`/resume`、`--session`、`/import` | 会话的工作目录，可能不同于当前目录 |
| `--fork`，或你选择 fork 的另一个目录中的 `--session` ID | 当前目录，位于一个新会话中 |

如果会话的工作目录已不存在，例如项目文件夹被重命名后，交互模式会询问如何打开它：

- **Continue** 在当前目录运行该会话。Pi 不存储这个选择，所以下次打开该会话时会再次询问。
- **Fork** 把会话复制到当前目录成为一个新 ID 的新会话，就像 `--fork`。原会话保持不变。副本像当前目录的其他新会话一样存储。
- **Cancel** 保持当前会话打开，或在启动时退出。

其他模式会以错误退出。

用 `/name` 或 `--name` 指定一个可识别的会话名。运行 `/session` 查看当前会话文件、ID、消息数、token 用量和成本。

会话选择器让你搜索、重命名和删除会话。它还能显示路径、更改排序，并把结果限制为已命名的会话。快捷方式见[键位绑定](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/keybindings.md#sessions)。

## 选择如何分叉

Pi 把条目存为树，所以回到更早的点不会抹掉你离开的分支。

| 操作 | 结果 | 何时使用 |
|---|---|---|
| `/tree` | 在当前会话文件内移动 | 相关的替代方案应放在一起 |
| `/fork` | 从更早的用户消息创建新会话 | 替代方案应成为独立的工作 |
| `/clone` | 把活动分支复制成新会话 | 你想要当前状态的独立副本 |

在 `/tree` 中，选中一条用户消息会把它的文本放回编辑器。编辑并提交即可创建另一个分支。选中一条助手回复或其他条目，会以空编辑器从该条目之后继续。

当你离开一个分支时，Pi 可以摘要它，并把该摘要附到你进入的分支上。这样既保留了被放弃路径中的相关工作，又不包含它的每一条消息。

关于持久化的树和条目类型，见[会话格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)。

## 管理对话上下文

模型收到的是活动分支，而不是会话文件中的每个分支。Pi 把这段历史与系统提示词、发现的上下文文件、可用工具和已加载的 skill 描述组合在一起。[Pi 如何工作](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/how-pi-works.md#context)描述了这些输入是如何组装的。

页脚显示当前上下文用量。当活动上下文接近模型限制时，Pi 通常自动压缩更早的历史。压缩会加入摘要并保留最近的消息。它不删除原始会话条目。

运行 `/compact` 手动压缩。当摘要应保留某个特定主题或决定时，你可以添加指令。通过[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#compaction)配置自动压缩和保留的历史。

如果提供商不可用或无法接受摘要请求，压缩可能失败。解决提供商问题后再次运行 `/compact`。禁用自动压缩不会禁用手动命令。

关于阈值、保留边界、分支摘要行为和扩展 hook，见[压缩参考](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md)。

## 控制会话存储

默认情况下，Pi 把会话存到 `~/.pi/agent/sessions/` 下，按工作目录分组。用 `--session-dir`、`PI_CODING_AGENT_SESSION_DIR` 或 `sessionDir` 设置选择其他位置。CLI 选项优先级最高。

如果没有这些设置，通过路径或另一个工作目录打开的会话，仍会把新会话（`/new`、`/fork`、`/clone`）保存到其工作目录的默认文件夹，而不是打开文件所在的文件夹。

用 `--no-session` 进行临时运行。临时会话在 Pi 退出后无法恢复。

## 导出或分享会话

用 `/export` 把当前会话写为 HTML 或 JSONL。用 `/share` 上传它并获得一个查看器链接。默认情况下，配置了 Radius 认证时 Pi 使用 Radius artifact；否则使用私有 GitHub gist。把 [`sessionShareDestination`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#sessions-and-context) 设为 `gist` 或 `radius` 可强制一个目标。

先审查导出或分享的会话。它们可能包含提示词、模型回复、工具参数、命令输出、文件内容和扩展消息。

## 报告 bug

运行 `/bug [description]` 为 Pi 开发者准备一份私有报告。你可以附上会话记录、省略它，或让当前模型总结问题。审查任何记录或生成的摘要，因为它可能包含敏感的对话数据。

报告包含不含凭据值的环境和提供商配置，以及记录的错误诊断。通过 `radius.pi.dev` 上传，或把同一份报告导出为 zip 自己检查并分享。上传不需要登录；Radius 认证会把报告归属到你的账户，以便开发者跟进。如果上传失败，Pi 会提供导出 zip。

