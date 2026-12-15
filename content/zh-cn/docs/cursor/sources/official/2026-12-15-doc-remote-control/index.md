---
title: "远程控制（Remote Control）"
linkTitle: "远程控制"
date: 2026-12-15
originalTitle: "Remote control"
sourceUrl: "https://docs.grok.com/build/features/remote-control"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Remote Control 让用户在 Grok Build for iOS 上启动、跟进并回答运行在电脑上的会话，命令、文件编辑和测试仍在电脑本地执行，需要 Grok Build 2.0 或更高版本且设备登录同一账号。在打开的会话中运行 `/remote` 并回车开启，配对设备时双方显示短码并需在电脑端批准；面板会显示 Connecting…、Offline、Paused 等连接状态及对应按键。已配对设备可读取和新建电脑已打开文件夹中的会话、发送最多 8 张图片（文字与图片合计小于 1 MiB）、启停或取消排队消息、回答或跳过问题及单次允许或拒绝工具调用，但不能打开从未打开过的文件夹或添加 always-allow 规则。可用 `[features]` 下 `remote_control = false` 关闭，`GROK_REMOTE_CONTROL=0` 仅对本次启动的 Grok 生效。

**保留理由**：记录远程控制的启用条件、设备配对、连接状态机、设备权限边界及组织策略限制等一手操作细节。

---

远程控制

远程控制（Remote Control）让你从 Grok Build for iOS 启动、跟进并回答运行在你电脑上的会话。会话留在电脑上，因此命令、文件编辑和测试仍在电脑本地执行。一台电脑上的 Grok Build 不能控制另一台电脑。

远程控制需要 [Grok Build 2.0](https://docs.grok.com/build/whats-new) 或更高版本，且设备登录同一账号。只要电脑上运行着 Grok，电脑就保持可连接：在 TUI 中，或在运行 [`grok agent stdio`](https://docs.grok.com/build/cli/headless-scripting#acp) 的编辑器或 App 中。`grok -p` 运行不算。关闭 Grok 不会关闭远程控制：没有 Grok 运行在电脑上时，设备无法连接该电脑；下次 Grok 启动时会重新连接。要停止访问，请[暂停或移除该电脑](#pausing-and-removing)。

## 开启

打开一个会话并运行 `/remote`。在 **Remote Control** 行上按 `Enter`，等待它显示 `Connected`。关闭面板后，远程控制仍保持开启。

**Computer name** 行保存你的设备看到的名字；在其上按 `Enter` 可以修改。**Target** 行显示电脑的 id，无需对其进行任何操作。

`/remote` 需要全屏视图中有一个打开的会话，因此无法从 [dashboard](https://docs.grok.com/build/features/dashboard) 或欢迎屏幕打开。在最小模式下，先运行 `/fullscreen`。

## 配对设备

只有在你于电脑端批准一次之后，设备才能控制电脑：两块屏幕都会显示一个短代码，代码一致时你才批准。只批准你自己发起的请求。

\[图：Remote Control 面板：在电脑 studio-mac 上 Remote Control 显示 Connected，一台平板正用代码请求配对，一部手机已配对\]

配对从 App 中开始，而不是在 `/remote` 中开始：当远程控制已开启且没有设备配对时，面板显示 `No device is paired or asking to pair` 和 `Pair from Grok Build on your phone`。当 Grok Build for iOS 请求配对时，TUI 会通知你。运行 `/remote`，在 **Controlling this computer** 下选择标记为 `asking` 的设备，将其代码与 App 中的代码比对，然后按 `Enter` 批准或按 `x` 拒绝。

## 检查连接

面板之外没有任何地方显示远程控制是否开启，因此运行 `/remote` 检查。当设备可以连接此电脑时，**Remote Control** 行显示 `Connected`。开启后，它的其他状态有：

| 状态 | 含义 | 按键 |
| ----- | ------------- | ------------- |
| `Connecting…` | Grok 正在连接，或失败后正在重试 | 等待。如果一直停留，查看 **Last failure** |
| `Offline` | 连接已停止。**Last failure** 行会说明原因 | 当底栏显示 `Enter reconnect` 时按 `Enter` |
| `Paused` | 已开启，但不接受设备 | 按 `Enter` 恢复 |
| `Pausing…` | 你已暂停，但另一个 Grok 窗口仍在释放连接 | 等待 |
| `On in another Grok window` | 这台电脑上的另一个 Grok 窗口或编辑器持有连接 | 按 `t` 将其移到此处 |
| `Taking over from another Grok window…` | 你按了 `t`，另一个窗口尚未释放 | 等待 |
| `Another Grok window took over` | 此窗口原本持有连接，直到另一个窗口接管 | 按 `t` 夺回 |

## 设备可以做什么

已配对的设备可以：

* 读取电脑已打开过的文件夹中的会话，并在这些文件夹中启动新会话。
* 发送最多附带 8 张图片的消息（文字与图片合计小于 1 MiB），并从电脑允许的模型中选择模型。
* 向正在运行的回合中添加消息、停止回合，或取消排队中的消息。
* 回答或跳过问题，以及单次允许或拒绝工具调用。

已配对的设备不能打开电脑从未打开过的文件夹，也不能添加始终允许（always-allow）规则。它可以拒绝 MCP 表单、计划或登录提示，但不能接受它们。

设备的回合以 TUI 为该会话显示的模式运行，工具调用仍会经过电脑的[权限](https://docs.grok.com/build/features/permissions)和[沙箱](https://docs.grok.com/build/features/sandbox)。

## 暂停与移除

| 操作 | 在 `/remote` 中按 | 效果 |
| -- | ------------------- | ------ |
| 暂停 | 在 **Remote Control** 上按 `Enter`，或当底栏显示 `Enter reconnect` 时按 `p` | 已配对设备保持配对。只有开启远程控制的账号才能恢复 |
| 移除一台设备 | 在该设备上按 `x` | 立即移除。该设备必须重新配对 |
| 移除这台电脑 | 在 **Remote Control** 上按 `x`，然后按 `Enter` | 所有设备都必须重新配对 |

要立即切断访问，请暂停或移除该电脑。要关闭远程控制，在 `~/.grok/config.toml` 的 `[features]` 下设置 `remote_control = false`，并重启这台电脑上的每个 Grok，包括使用 Grok 的编辑器。`GROK_REMOTE_CONTROL=0` 仅对用它启动的那个 Grok 生效。

## 故障排查

`/remote` 只列出控制这台电脑的设备，不列出其他电脑。较早的版本还会列出 **Computers you control**，以及请求访问另一台电脑并连接它的按键。该列表已被移除，因为一台电脑上的 Grok Build 不能控制另一台电脑。要在另一台电脑上工作，请将 Grok Build for iOS 与那台电脑配对，或在那台电脑上运行 Grok。

如果 `/remote` 不在斜杠菜单中，运行 `grok --version`。在 2.0 之前，该命令不存在。在 2.0 或更高版本中，输入 `/remote` 并按 `Enter`；回复会说明它为何处于关闭状态。

对于 `the relay needs a signed-in login, not an API key`，使用 `/login` 登录。**Can't resume** 或 **Can't take over** 表示另一个账号开启了远程控制；请以该账号登录。**Last failure** 显示 `<organization> forbids Remote Control`，或 **Failed** 行显示 `remote control is denied by policy`，表示该组织不允许使用远程控制。重试仍会以同样方式失败，因此请让其管理员之一允许远程控制。
