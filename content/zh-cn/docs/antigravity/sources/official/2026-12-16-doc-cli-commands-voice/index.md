---
title: "语音模式与听写（/voice）"
linkTitle: "语音模式与听写"
date: 2026-12-16
originalTitle: "Voice mode and dictation (/voice)"
sourceUrl: "https://antigravity.google/docs/cli/commands/voice/"
altUrls: ["https://antigravity.google/docs/cli/commands/voice.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 的 `/voice` 命令：`/voice live` 或 F6 启动语音对话，`/voice dictate`、`/record` 或 F5 将麦克风实时转录写入输入框，停止录音后不会自动提交。听写需重新执行 `/logout` 并登录以刷新权限，仅支持交互式 TUI 会话（`--print` 模式禁用），且暂不支持 business 或 enterprise 账户。SSH 远程场景下，本地运行 `agy mic-serve`（默认监听 `127.0.0.1:4713`），通过 `ssh -R 24713:127.0.0.1:4713 <remote-machine>` 建立反向隧道，并在远端设置 `ANTIGRAVITY_MIC=127.0.0.1:24713` 启动 CLI。文中还给出音频流约 32 kB/s 的隧道验证方法和常见故障排查。

**保留理由**：完整记录 SSH 远程使用语音的端口转发、环境变量配置、录音操作键位及账号和运行模式限制。

---

语音模式与听写（/voice）

适用于：Antigravity CLI

与智能体大声交谈，或说出提示词而不是打字输入。

## 概览

`/voice` 命令以两种方式使用你的麦克风：

*   **语音模式**：`/voice live` 或 F6 启动与智能体的语音双向对话。智能体大声回答，同时其工作内容显示在对话中。了解更多请参阅[语音模式](https://antigravity.google/docs/voice-mode)。
*   **语音听写**：`/voice dictate`、`/record` 或 F5 从麦克风录制音频，并在你说话时将实时转录文本直接流式写入输入框。

要选择单独运行 `/voice` 时启动哪种方式，请转到 `/settings` > **Voice Mode**。

语音听写会将文本写入输入框，不会自动提交你的提示词。停止录音后，转录文本会像你手动输入的一样留在输入框中，让你可以编辑、扩充，并在准备好时提交。

警告

**先退出登录再重新登录**：语音听写需要登录时授予的更新版身份验证权限。如果你的活动会话在语音听写功能推出之前已完成认证，转录会失败。运行 `/logout`，重新登录，然后重试。这是一次性的设置步骤。

## 听写提示词

要将提示词听写到终端中，请按以下步骤操作：

1.  按 F5，或在输入框中输入 `/voice dictate` 或 `/record` 并按 Enter。
2.  等待输入框下方的状态行从 **Connecting…** 变为 **Recording**。
3.  对着麦克风清晰说话。临时文本会显示在输入框中，并随着转录服务处理音频而更新。
4.  按 Enter（或 F5）停止录音并将转录文本保留在输入框中。

录音会话进行期间，输入框下方的状态行会显示已录音时长和可用的快捷键操作：

```text
● Recording 0:07  enter or f5 to insert · esc to discard
```

### 听写控制

以下键盘快捷键控制活动的听写会话。录音期间会忽略所有其他按键，以防意外输入：

| 按键 | 操作 |
| --- | --- |
| Enter（或 F5） | 停止录音并将转录文本插入输入框。 |
| Esc | 丢弃录音并恢复之前的输入框内容。 |
| Ctrl + \_ _（之后）_ | 将整段听写作为单次撤销操作还原。 |

如果开始听写前输入框已有文本，转录文本会追加到现有文本之后，而不是替换它。

提示

F5 键可以重新映射。使用 [`/keybindings`](https://antigravity.google/docs/cli/reference#default-keybindings) 将 `voice.start_dictation` 绑定到其他快捷键；屏幕上的提示会自动更新以反映你的自定义键绑定。

### 可用性

语音听写受以下运行约束：

*   听写需要交互式 TUI 会话，在非交互式打印模式（`--print`）中禁用。
*   听写目前不支持 business 或 enterprise 账户。

## 通过 SSH 使用语音

当 CLI 通过 Secure Shell（SSH）在远程机器上运行时，远程环境无法直接访问你本地的音频硬件。`mic-serve` 子命令通过本地回环套接字流式传输本地麦克风的音频，并经反向 SSH 隧道转发到远程 CLI，从而解决这一问题。

Antigravity CLI 必须同时安装在你的本地机器和远程主机上。

### 提供本地麦克风服务

在本地机器上启动麦克风服务器：

```bash
agy mic-serve
```

在使用语音模式或听写期间请保持此进程运行。在语音模式下，`mic-serve` 还会在本地机器上播放智能体的声音。默认情况下，`mic-serve` 监听 `127.0.0.1:4713`，并将默认输入设备的音频流式传输给连接的客户端。你可以在后台作业、`tmux` 窗格或单独的终端窗口中运行它。

如果端口 `4713` 已被占用，要绑定到自定义端口，请指定 `--addr` 参数：

```bash
agy mic-serve --addr 127.0.0.1:<UNUSED_PORT>
```

警告

**将 `mic-serve` 保持在 `127.0.0.1`**：麦克风服务器用于通过 SSH 隧道转发的本地连接。请将其保持在回环地址上，以免网络中的外部设备访问音频流。

### 打开反向隧道

从本地机器打开反向 SSH 隧道，将本地音频端口转发到远程机器：

```bash
ssh -R 24713:127.0.0.1:4713 <remote-machine>
```

听写期间隧道必须保持活动。要在不维持交互式 shell 会话的情况下在后台运行隧道，请在 `ssh` 命令中使用 `-f` 和 `-N` 参数。例如：

```bash
ssh -f -N -R 24713:127.0.0.1:4713 <remote-machine>
```

### 使用 `ANTIGRAVITY_MIC` 启动 CLI

在远程 SSH 会话中，将 `ANTIGRAVITY_MIC` 环境变量设置为转发的隧道端口后启动 CLI。例如：

```bash
ANTIGRAVITY_MIC=127.0.0.1:24713 agy
```

如果你使用的是带 PowerShell 的 Windows 远程主机，请设置环境变量并启动 CLI：

```powershell
$env:ANTIGRAVITY_MIC = "127.0.0.1:24713"; agy
```

或者，如果你使用的是带 Windows Command Prompt（`cmd.exe`）的 Windows 远程主机，请运行以下命令：

```cmd
set "ANTIGRAVITY_MIC=127.0.0.1:24713" && agy
```

在 CLI 中按 F5 或使用 `/voice`，然后对着麦克风说话。当 CLI 发起音频连接时，本地 `mic-serve` 进程会记录一条确认日志。例如：

```text
Recording for 127.0.0.1:54134.
```

### 验证隧道连接

如果在听写时 `mic-serve` 输出中没有出现连接日志，请在远程主机上捕获原始音频样本，以测试转发的端口是否可达。例如：

```bash
timeout 5 nc 127.0.0.1 24713 > /tmp/mic.raw
```

如果 `/tmp/mic.raw` 以大约 32 kB/s 的速度累积数据，说明通过反向隧道的音频流传输正常。

## 故障排查

如果遇到语音听写问题，请查阅以下解决方案：

*   **转录失败并提示权限消息**：你保存的凭据早于语音听写支持。执行 `/logout`，重新登录以刷新权限，然后重试。请注意，语音听写不适用于 business 或 enterprise 账户。
*   **没有任何转录且录音为静音**：活动的终端进程缺少操作系统麦克风权限（本地会话是运行 CLI 的终端，SSH 会话是运行 `agy mic-serve` 的终端）：
    *   **macOS**：批准系统权限对话框，或在 **System Settings** > **Privacy & Security** > **Microphone** 中授予访问权限。使用 Cmd + Q 重启终端以应用更新后的权限。
    *   **Windows**：在 **Settings** > **Privacy & Security** > **Microphone** 中启用麦克风访问，并确保开启 **Let desktop apps access your microphone**。
*   **通过 SSH 时连接立即失败**：没有进程正在监听转发的端口。确认本地机器上的 `agy mic-serve` 和 `ssh -R` 反向隧道都在运行。
*   **听写报告麦克风服务器关闭了连接**：服务器进程已终止或网络隧道断开。检查本地机器上 `agy mic-serve` 的输出以获取详细错误诊断。
*   **使用了错误的麦克风**：`mic-serve` 从系统默认输入设备捕获音频。请在 **System Settings** > **Sound** > **Input**（macOS）或 **Settings** > **System** > **Sound** > **Input**（Windows）中确认你的默认输入硬件。
*   **转录文本断断续续或丢词**：音频通过 SSH 隧道以未压缩方式流式传输；SSH 连接的高延迟或带宽饱和可能导致音频数据包丢失。

## 后续步骤

探索以下指南，进一步了解 CLI 命令与交互：

*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和键绑定。
*   **[提示词与交互](https://antigravity.google/docs/cli/prompting)**：多行编辑、中断，以及将媒体粘贴到提示词中。
*   **[安装与认证](https://antigravity.google/docs/install?tab=cli)**：登录流程，包括远程 SSH OAuth 循环。
