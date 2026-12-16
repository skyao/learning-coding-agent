---
title: "在 Linux 上让 Codex CLI、手机与桌面应用共享同一会话"
linkTitle: "Linux 共享 Codex 会话"
date: 2026-12-15
originalTitle: "Codex CLI・スマホ・デスクトップアプリで同一セッションを共有するまで【Linux】"
sourceUrl: "https://zenn.dev/daichim/articles/f699c751fb3132"
author: "Daichi_M（daichim）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 安全]
products: [codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-15）；updatedAt 为 Zenn API 的 body_updated_at。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文）；作者记录在 Linux 上让 Codex CLI、手机 ChatGPT 应用与 ChatGPT 桌面应用共用同一 Codex 会话的排查过程，文中注明该方法依赖桌面应用的内部实现，属于非官方绕过方案。通过 Zenn 文章 API 取正文；原文以多个一级标题作小节，按规则统一降一级；提示框还原为引用块，Mermaid 图保留为代码块。原文存为 original.md（无图片）。已翻译。

**内容摘要**：作者因 GPT-6.3 Astra 发布考虑从 Claude Code 转向 Codex，于 2026年12月15日在 Pop!_OS x86_64（Codex CLI 0.177.4、ChatGPT Desktop 26.1212.32238 等）上尝试让 Codex CLI、手机 ChatGPT 应用与 PC ChatGPT 桌面应用操作同一 Codex 会话，遇到手机无法连接、桌面端无法启用 Remote Control、CLI 会话无法被桌面端操作、启动桌面端后手机断连等问题。调查发现 CLI 与桌面应用各自启动独立的 app-server，导致同一会话的写入锁冲突（日志出现 `already has an active writer`）；另外用户不在 `tss` 组导致 TPM 访问权限报错，将用户加入 `tss` 组并重新配对 Remote Control 后恢复了 CLI 与手机的连接。最终作者用 `socat` 把 TCP `127.0.0.1:7355` 中继到 `~/.codex/app-server-control/app-server-control.sock`，再以 `CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355` 启动桌面应用，使桌面应用不再启动自己的 app-server 而连接共享的 Managed app-server，实现 CLI、手机、桌面三端操作同一会话。文中还用 systemd 用户服务管理 socat、编写 `chatgpt-shared` 启动脚本和 `ChatGPT Shared` 桌面入口，并说明这是依赖桌面应用内部实现的非官方规避方案，存在无认证本地 TCP 中继的安全风险，部分桌面专属功能未充分验证且可回滚。

**保留理由**：提供了 Linux 上让 CLI、手机与 ChatGPT 桌面应用共用同一 Codex app-server 的完整排障过程、失败尝试（重启、重装、`USE_LOCAL_DAEMON` 等）和可复现配置（socat、环境变量、systemd、桌面入口），以及写入锁机制与安全边界的一手验证。

---

---

## 引言

2026 年 12 月，我以 GPT-6.3 Astra 的发布为契机，着眼于从 Claude Code 迁移到 Codex，进行了环境搭建。在此过程中，我尝试在 Linux 环境下搭建一套环境，使 Codex CLI、智能手机上的 ChatGPT 应用以及 PC 上的 ChatGPT 桌面应用能够操作同一个 Codex 会话。  
然而，实际配置后遇到了以下问题。

- 无法从智能手机连接到 Codex
- 无法启用桌面应用的远程控制（Remote Control）
- 无法从桌面应用操作在 CLI 中打开的会话
- 启动桌面应用后，智能手机就无法连接了
- 重新安装应用也没有改善

最终，我调查了 Codex 的 app-server 启动结构，通过用 socat 中继 Unix 域套接字（Unix domain socket）与 WebSocket 的通信，实现了从 3 种界面操作同一会话。

此外，我还利用 systemd 和桌面启动器，使其能够通过常规的 GUI 操作启动。

本文不仅记录最终的解决方法，也记录到达该方案之前的调查过程和失败的方法。

> 本文介绍的方法依赖桌面应用的内部实现，属于非官方变通方案。
>
> 不保证在所有环境下都能运行。此外，还存在无认证的本地 TCP 中继带来的安全问题，以及桌面应用固有功能可能无法使用的可能性。
>
> 特别是在多用户使用的 PC 或运行不可信进程的环境中，不建议长期使用。

## 1. 结论

这次的问题在于，CLI 与桌面应用分别启动了相互独立的 Codex app-server，导致会话的写入锁发生竞争。

解决方法是让桌面应用连接到 CLI 侧已有的 app-server。

具体来说，使用了以下环境变量。

```
CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355
```

CLI 侧的 app-server 在 Unix 域套接字上监听，因此使用 socat 中继 TCP 端口与 Unix 域套接字。

```
socat \
  TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork \
  UNIX-CONNECT:"$HOME/.codex/app-server-control/app-server-control.sock"
```

在这种状态下启动桌面应用。

```
env -u CODEX_APP_SERVER_FORCE_CLI \
  CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355 \
  /usr/lib/chatgpt/ChatGPT
```

这样，桌面应用就不再启动自己专属的 app-server，而能利用 CLI 侧已有的 app-server。

结果，实现了以下结构。

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    Bridge[socat<br/>127.0.0.1:7355]
    Socket[Unix Domain Socket]
    Server[Managed Codex app-server]
    Thread[同一のCodexセッション]

    CLI --> Server
    Mobile -->|Remote Control| Server
    Desktop -->|WebSocket| Bridge
    Bridge --> Socket
    Socket --> Server
    Server --> Thread
```

另外，智能手机并不经过 socat，而是利用 Codex 的远程控制（Remote Control）功能。

## 2. 验证环境

环境如下。  
验证日期为 2026 年 12 月 15 日。

| 项目 | 内容 |
| --- | --- |
| OS | Pop!_OS |
| 架构 | x86_64 |
| 桌面环境 | GNOME |
| 显示服务器 | X11 |
| Linux 内核 | 6.16.3-76061603-generic |
| Codex CLI | 0.177.4 |
| Managed app-server | 0.177.4 |
| 桌面应用自带的 Codex | 0.178.0-alpha.5 |
| ChatGPT Desktop 软件包 | 26.1212.32238 |
| 中继工具 | socat |
| 服务管理 | systemd |

ChatGPT 桌面应用使用的是从官方 APT 仓库安装的版本。

```
apt-cache policy chatgpt
```

```
chatgpt:
  Installed: 26.1212.32238
  Candidate: 26.1212.32238
```

桌面应用的可执行文件位于以下位置。

```
/usr/lib/chatgpt/ChatGPT
```

此外，桌面应用中还内置了 Codex 的可执行文件。

```
/usr/lib/chatgpt/resources/codex
```

以下日志中，用户名、主机名、会话 ID 等部分内容已做匿名化处理。

## 3. 究竟想实现什么

Codex 有多种操作界面。

- 从终端使用的 Codex CLI
- 智能手机上的 ChatGPT 应用
- PC 上的 ChatGPT 桌面应用

理想状态是，不把这些界面当作彼此独立的应用程序使用，而是把它们作为针对一个工作会话的多个客户端来使用。

例如，在 PC 上让 Codex 实现功能，外出时从智能手机查看进度并给出追加指示，回家后在桌面应用中确认结果。

重要的是，不仅要共享对话历史，还要能够持续操作正在运行中的会话。

然而，在当前环境下，共享对话历史与共享运行中的会话是两个不同的问题。

## 4. 出现的问题

### 4.1 无法从智能手机连接

为了在 Codex CLI 中使用远程控制（Remote Control），我执行了以下命令。

```
codex remote-control
```

或者在 Codex 的对话界面中执行以下内容。

```
/rc
```

生成配对码，然后从智能手机上的 ChatGPT 应用进行连接。

但是，起初智能手机端显示了如下错误。

```
Another Codex session is using this task.
Finish and close that session, then try again.
```

CLI 侧有时也会出现与远程控制连接状态相关的错误。

### 4.2 无法从桌面应用操作同一对话

即使成功与智能手机配对后，从桌面应用打开同一对话时，也会显示以下消息。

```
This is open in another app.
Close it there to continue here.
```

反过来，在桌面应用正在使用对话的状态下尝试从 CLI 继续时，CLI 侧的对话有时会变为只读。

```
This conversation is read-only or unavailable.
```

这里重要的是，对话本身并没有消失。

历史记录虽然能够显示，但不允许对该对话进行写入。

### 4.3 无法启用控制此电脑（Control this PC）

我尝试从桌面应用的 Settings 中打开 Connections，启用控制此电脑（Control this PC）。

但是显示了以下错误。

```
Couldn't update remote control availability
```

或者显示如下错误。

```
Could not enable remote control
```

起初，我以为这些问题都是由同一个原因导致的。

但随着调查的深入，我了解到至少需要将以下问题分开考虑。

- 对 TPM 的访问权限
- 远程控制的连接与设备注册
- app-server 之间的写入锁竞争
- 桌面应用的启动方式

## 5. 最先发现的问题：TPM 的访问权限

在调查桌面应用的 Connections 时，显示了以下具体错误。

```
Linux denied Codex access to the TPM.
Check that your account has read and write access
to /dev/tpmrm0, then try again.
```

TPM 是 Trusted Platform Module（可信平台模块）的缩写，是用于保护加密密钥和进行设备认证等的机制。

这次的错误消息表明 Codex 无法访问 Linux 上的 TPM 设备。

### 5.1 确认设备文件的权限

```
ls -l /dev/tpm*
```

输出如下。

```
crw-rw---- 1 tss root ... /dev/tpm0
crw-rw---- 1 tss tss  ... /dev/tpmrm0
```

接着，确认当前用户所属的组。

```
id
```

```
getent group tss
```

当前用户并不属于 `tss` 组。

再确认是否实际可读可写。

```
test -r /dev/tpmrm0 && echo OK || echo NG
test -w /dev/tpmrm0 && echo OK || echo NG
```

```
NG
NG
```

由此确认，至少存在对 TPM 访问权限不足的问题。

### 5.2 将用户添加到 tss 组

在当前环境中，通过以下命令将用户添加到 `tss` 组。

```
sudo usermod -aG tss "$USER"
```

使用 `-aG` 可以在保留已有附加组的同时，添加新的组。

之后，重新登录或重启 PC。

```
id
```

```
groups=...,120(tss),...
```

确认运行中的 ChatGPT 进程也已反映该组。

```
grep '^Groups:' /proc/$(pgrep -o -x ChatGPT)/status
```

也确认了 Codex 的相关进程已反映 `tss` 组。

由此，TPM 访问权限的问题得到解决，能够启用控制其他设备（Control other devices）了。

> TPM 设备的所有组可能因发行版或配置而异。
>
> 本文的环境中为 `tss` 组，但请务必确认实际设备文件的权限。
>
> 应避免使用 `chmod 666 /dev/tpmrm0` 这样为所有用户授予访问权限的方法。

不过，仅靠这项修正，并不能解决从多个界面操作同一会话的问题。

## 6. 重新进行远程控制的配对

修正 TPM 权限后，仍然会出现因桌面应用的启动状态而导致智能手机无法连接的情况。

因此，我取消了已注册的远程连接设备，重新进行了配对。

在完全退出桌面应用的状态下，执行以下命令。

```
codex remote-control
```

```
Starting app-server daemon with remote control enabled...
This machine is available for remote control as workstation.
Daemon used app-server:
  path: ~/.codex/packages/app-server-daemon/current/bin/codex
  version: 0.177.4
```

接着，在 CLI 的对话界面中执行以下内容。

```
/rc
```

使用生成的代码配对了智能手机。

由此，CLI 与智能手机的连接正常恢复。

在这个阶段，弄清了以下情况。

| 操作 | 结果 |
| --- | --- |
| 从 CLI 启用远程控制 | 成功 |
| 配对智能手机 | 成功 |
| 从智能手机操作 CLI 的对话 | 成功 |
| 启动桌面应用 | 与智能手机的连接保持 |
| 从桌面应用打开同一对话 | 因写入锁而失败 |

也就是说，远程控制本身并没有完全损坏。

剩下的问题是桌面应用与 CLI 之间的会话共享问题。

另外，重新注册设备与重新启用远程控制之中，哪一项对恢复起了决定性作用，尚未能区分清楚。

## 7. 调查进程后发现存在两个 app-server

从这里开始，我调查了实际运行的进程。

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

简化输出后如下。

```
8839  8787 ~/.codex/packages/app-server-daemon/releases/.../bin/codex
           app-server
           --remote-control
           --listen unix://
           --analytics-default-enabled
           --managed-daemon

8910  8787 ~/.codex/packages/app-server-daemon/releases/.../bin/codex
           app-server daemon pid-update-loop

19298 ...  /usr/lib/chatgpt/resources/codex
           -c features.code_mode_host=true
           app-server
           --analytics-default-enabled
           -c plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
           ...
```

这里值得注意的是，存在两种 app-server。

### 7.1 CLI 侧的 Managed app-server

```
~/.codex/packages/app-server-daemon/.../bin/codex
```

这是 CLI 的远程控制所使用的 app-server。

带有以下选项。

```
--remote-control
--listen unix://
--managed-daemon
```

它在 Unix 域套接字上接受连接。

### 7.2 桌面应用侧的 app-server

```
/usr/lib/chatgpt/resources/codex
```

这是桌面应用内置的 Codex。

它随桌面应用固有的功能以及 MCP 服务器相关配置一起启动。

也就是说，同一台 PC 上运行着两个相互独立的 app-server。

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    A[Managed app-server]
    B[Desktop専用app-server]
    Thread[同一の会話データ]

    CLI --> A
    Mobile --> A
    Desktop --> B
    A --> Thread
    B --> Thread
```

这种结构对于理解本次问题非常重要。

## 8. 确认写入锁的竞争

仅仅存在两个 app-server，还不能断定这就是问题的原因。

因此，我查看了 Codex 的日志。

```
tail -n 80 ~/.codex/app-server-daemon/daemon.stderr.log
```

结果记录了以下错误。

```
ERROR codex_core::session::session:
failed to initialize thread persistence:
thread-store conflict:
thread <THREAD_ID> already has an active writer
```

```
Failed to create session
```

从 `already has an active writer` 这条消息可以看出，同一对话已经存在另一个写入主体。

### 8.1 确认锁文件

在 Linux 上，可以使用 `lslocks` 查看进程持有的文件锁。

```
lslocks --notruncate | grep thread-writer
```

```
codex 19298 FLOCK WRITE ... ~/.codex/thread-writer-locks/<THREAD_ID>.lock
```

从 `FLOCK WRITE` 这一显示可以看出，它持有用于写入的排他锁。

接着，确认持有锁的进程详情。

```
ps -p 19298 -o pid,ppid,args
```

```
readlink -f /proc/19298/exe
```

```
pstree -asp 19298
```

结果表明，是桌面应用内置的 Codex 持有该锁。

```
ChatGPT
  └─ ChatGPT
      └─ codex app-server
```

由此，不再是单纯的推测，而是确认了桌面应用侧的 app-server 持有对话的写入锁。

### 8.2 为什么需要锁

如果多个进程独立改写同一份对话数据，可能出现以下问题。

- 对话历史不一致
- 执行状态竞争
- 消息重复
- 工具执行状态不一致
- 持久化数据损坏

因此，Codex 限制了对话的写入主体。

本次问题与其说是排他锁本身异常，不如说在于多个 app-server 各自试图拥有同一对话的结构。

> 不建议通过直接删除锁文件来解决问题。
>
> 锁是用于保护数据一致性的机制。即使删除锁文件，也不一定能安全地解除已有进程持有的锁或执行状态。
>
> 本次的解决方案完全没有改动锁机制。

## 9. 重新安装或重启都没有解决

在调查原因的过程中，也进行了常规的故障排查。

### 9.1 重启 PC

重启 PC，初始化进程和连接状态。

但是，启动 CLI 和桌面应用后，又启动了相互独立的 app-server。

因此，仅靠重启无法从根本上解决。

### 9.2 重新安装桌面应用

首先，确认安装来源的软件包。

```
dpkg -S /usr/lib/chatgpt/ChatGPT
```

```
chatgpt: /usr/lib/chatgpt/ChatGPT
```

接着，执行重新安装。

```
sudo apt update
sudo apt install --reinstall chatgpt
```

但是症状没有变化。

由于重新安装的是同一版本的应用，可以认为 app-server 本身的启动方式不会改变。

### 9.3 确认登录状态

分别确认 CLI 侧和桌面应用侧的登录状态。

```
codex login status
```

```
/usr/lib/chatgpt/resources/codex login status
```

两者都得到以下结果。

```
Logged in using ChatGPT
```

此外，调查过程中还确认到守护进程日志中有以下错误。

```
401 token_revoked
```

不过，这个认证错误是否与写入锁竞争直接相关，尚未确认。

当日志中存在多个错误时，重要的是不要把它们全部当作同一个原因来处理。

## 10. 调查桌面应用的内部实现

至此，已经知道存在两个 app-server，并且它们正在争夺同一对话。

因此，我调查了是否有方法让桌面应用连接到已有的 Managed app-server。

### 10.1 确认应用的构成

```
ls -lh /usr/lib/chatgpt/resources/
```

存在以下文件。

```
app.asar
webview.asar
codex
codex-code-mode-host
...
```

ChatGPT 桌面应用是基于 Electron 的应用，JavaScript 代码等被存放在 ASAR 归档中。

ASAR 是 Electron 使用的归档格式。

这次并非要改造应用，而是为了调查现有的启动设置，仅进行了读取操作。

### 10.2 搜索环境变量

```
grep -aoE \
  'CODEX_APP_SERVER_[A-Z0-9_]+' \
  /usr/lib/chatgpt/resources/app.asar | sort -u
```

找到了以下环境变量。

```
CODEX_APP_SERVER_CHATGPT_BASE_URL
CODEX_APP_SERVER_FORCE_CLI
CODEX_APP_SERVER_LOGIN_CLIENT_ID
CODEX_APP_SERVER_LOGIN_ISSUER
CODEX_APP_SERVER_OPENAI_BASE_URL
CODEX_APP_SERVER_USE_LOCAL_DAEMON
CODEX_APP_SERVER_WS_URL
```

其中特别让我在意的是以下两个。

```
CODEX_APP_SERVER_USE_LOCAL_DAEMON
CODEX_APP_SERVER_WS_URL
```

从名称来看，前者可能是利用已有本地守护进程的设置，后者可能是指定 WebSocket 连接目标的设置。

## 11. 尝试 CODEX_APP_SERVER_USE_LOCAL_DAEMON

首先，尝试了被认为会直接利用本地守护进程的环境变量。

```
CODEX_APP_SERVER_USE_LOCAL_DAEMON=1 \
  /usr/lib/chatgpt/ChatGPT
```

但是，桌面应用专属的 app-server 仍然被启动了，问题没有解决。

### 11.1 确认 Managed app-server 的状态

使用桌面应用内置的 Codex，确认已有守护进程的状态。

```
/usr/lib/chatgpt/resources/codex app-server daemon version
```

```
{
  "status": "running",
  "backend": "pid",
  "managedCodexPath": "~/.codex/packages/app-server-daemon/current/bin/codex",
  "managedCodexVersion": "0.177.4",
  "socketPath": "~/.codex/app-server-control/app-server-control.sock",
  "cliVersion": "0.178.0-alpha.5",
  "appServerVersion": "0.177.4"
}
```

Managed app-server 正常运行，并且从桌面应用自带的 Codex 也能确认其存在。

不过，能够获取守护进程的状态，与桌面应用实际使用该守护进程是两回事。

### 11.2 调查启动条件

确认环境变量前后的 JavaScript 代码。

```
grep -aoE \
  '.{0,250}CODEX_APP_SERVER_USE_LOCAL_DAEMON.{0,350}' \
  /usr/lib/chatgpt/resources/app.asar
```

要查看更广的范围，可以使用 Python 获取目标字符串前后内容。

```
from pathlib import Path

data = Path(
    "/usr/lib/chatgpt/resources/app.asar"
).read_bytes()

keyword = b"CODEX_APP_SERVER_USE_LOCAL_DAEMON"

index = data.find(keyword)

if index >= 0:
    print(
        data[max(0, index - 4000):index + 4000]
        .decode("utf-8", errors="replace")
    )
```

解读代码后发现，连接到本地守护进程存在多个条件。

从概念上讲，条件大致如下。

```
if (
  platform !== "win32" &&
  configOverrides.length === 0 &&
  hostConfig.kind === "local" &&
  process.env.CODEX_APP_SERVER_USE_LOCAL_DAEMON === "1" &&
  process.env.CODEX_APP_SERVER_FORCE_CLI !== "1" &&
  !process.env.CODEX_CLI_PATH &&
  hostConfig.codex_cli_command == null &&
  daemonVersionIsCompatible
) {
  // Managed app-serverへ接続
}
```

※以上是将实际被压缩（minify）的代码整理成易于阅读的伪代码。

这里特别重要的是以下条件。

```
configOverrides.length === 0
```

桌面应用正常启动时，会追加与 MCP 服务器相关的设置。

在实际确认的代码中，作为面向本地主机的设置，追加了以下格式的值。

```
plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
```

这项设置即使根据插件状态变为 `false`，设置项本身也会被追加实现。

也就是说，在调查的启动路径中，配置覆盖项不会为空，因此很可能无法满足直接连接 Managed app-server 的条件。

```
flowchart TD
    A[Desktop起動]
    B[Desktop固有の設定を追加]
    C{configOverridesが空か}
    D[Managed app-serverに接続]
    E[独自app-serverを起動]

    A --> B
    B --> C
    C -->|Yes・その他条件も成立| D
    C -->|No| E
```

与这个问题相关的报告也存在于 Codex 的 GitHub 仓库中。

<https://github.com/openai/codex/issues/41014>

<https://github.com/openai/codex/issues/41014>

不过，调查中对环境变量的继承状态仍存在不明之处，无法断定在当前 Linux 环境中仅此条件就是唯一的失败原因。

## 12. 另一条连接路径：CODEX_APP_SERVER_WS_URL

接下来调查了另一个环境变量。

```
CODEX_APP_SERVER_WS_URL
```

ASAR 内从概念上讲存在以下处理。

```
function getWebSocketUrl(hostConfig) {
  if (process.env.CODEX_APP_SERVER_FORCE_CLI === "1") {
    return null;
  }

  const url =
    process.env.CODEX_APP_SERVER_WS_URL ??
    hostConfig.websocket_url;

  return typeof url === "string" && url
    ? url
    : null;
}
```

※这是将实际代码整理成易于阅读的伪代码。

可以看出，利用这个环境变量，有可能指定桌面应用所连接的 app-server 的 WebSocket URL。

但是，这里有一个问题。

CLI 侧的 Managed app-server 并不是在常规 TCP 端口上监听，而是在 Unix 域套接字上监听。

## 13. 什么是 Unix 域套接字

Unix 域套接字是用于同一台机器上进程间通信（IPC：Inter-Process Communication）的机制。

TCP 套接字使用 IP 地址和端口号，而 Unix 域套接字则使用文件系统上的路径等进行连接。

| 项目 | TCP 套接字 | Unix 域套接字 |
| --- | --- | --- |
| 连接目标 | IP 地址和端口 | 套接字路径等 |
| 主要用途 | 网络通信 | 同一机器内的 IPC |
| 访问控制 | 网络设置等 | 文件权限等 |
| 从其他机器直接连接 | 可以 | 通常不可以 |

Codex 的 Managed app-server 使用了以下套接字。

```
~/.codex/app-server-control/app-server-control.sock
```

实际确认一下。

```
ls -l ~/.codex/app-server-control/app-server-control.sock
```

```
app-server-control.sock -> /tmp/codex-daemon-1000/<HASH>
```

在这个环境中，主目录内的套接字路径是指向 `/tmp` 内实际套接字的符号链接。

也可以用以下命令确认监听状态。

```
ss -lxnp | grep codex
```

也确认了 TCP 的监听状态。

```
ss -ltnp | grep codex
```

本次想使用的 Managed app-server 在 Unix 域套接字上监听，不能直接指定为通常的 `ws://127.0.0.1:PORT`。

因此，我想到了一种在 TCP 与 Unix 域套接字之间架桥的方法。

## 14. 确认 WebSocket 能否在 Unix 域套接字上工作

WebSocket 通常通过 HTTP 的 Upgrade 请求建立连接。

但是，WebSocket 这一通信协议与其下层用于传输数据的套接字类型，属于不同层次的问题。

如果 Codex 的 Unix 域套接字能够接受 WebSocket 握手，就不需要转换通信内容。

只需要在 TCP 与 Unix 域套接字之间原样转发字节流即可。

### 14.1 第一次失败

起初，我利用 `codex app-server proxy` 直接发送 JSON-RPC 初始化消息。

但是没有返回期望的响应。

另外，向 Unix 套接字发送普通 HTTP 请求时，出现了以下错误。

```
curl: (52) Empty reply from server
```

仅凭这一点，不能判断套接字发生了故障。

可能是连接目标期望的通信协议与发送的数据不一致。

### 14.2 尝试 WebSocket 握手

于是，我使用 curl 发送了 WebSocket 的 Upgrade 请求。

```
curl -i --http1.1 --max-time 3 \
  --unix-socket "$HOME/.codex/app-server-control/app-server-control.sock" \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  http://localhost/rpc
```

结果如下。

```
HTTP/1.1 101 Switching Protocols
connection: Upgrade
upgrade: websocket
sec-websocket-accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
x-codex-websocket-max-unfragmented-message-bytes: 16777216

curl: (28) Operation timed out after 3004 milliseconds
with 0 bytes received
```

返回了 `HTTP/1.1 101 Switching Protocols`。

这表明切换到 WebSocket 的协议切换已被接受。

最后的超时是因为握手后没有发送 WebSocket 消息。

由此结果，实际确认了 Codex 的 Unix 域套接字能够接受 WebSocket 握手。

这是本次调查中的一大转折点。

## 15. 利用 socat 中继 TCP 与 Unix 域套接字

socat 是能够连接不同类型通信路径并双向转发数据的工具。

在本次用途中，它将从 TCP 端口接收的数据转发到 Unix 域套接字。

### 15.1 安装 socat

```
command -v socat
```

```
/usr/bin/socat
```

如果尚未安装，在 Debian、Ubuntu 系发行版中执行以下命令。

```
sudo apt install socat
```

### 15.2 启用远程控制

为了利用 CLI 侧的 Managed app-server，执行以下命令。

```
codex remote-control
```

也确认 Unix 套接字存在。

```
test -S "$HOME/.codex/app-server-control/app-server-control.sock" \
  && echo "Socket is available"
```

### 15.3 启动中继

在新的终端中执行以下命令。

```
socat -d -d \
  TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork \
  UNIX-CONNECT:"$HOME/.codex/app-server-control/app-server-control.sock"
```

各选项的含义如下。

| 选项 | 含义 |
| --- | --- |
| `-d -d` | 输出连接状态等日志 |
| `TCP4-LISTEN:7355` | 在 IPv4 的 TCP 端口 7355 上监听 |
| `bind=127.0.0.1` | 限制为回环地址 |
| `reuseaddr` | 允许复用地址 |
| `fork` | 为每个连接生成子进程 |
| `UNIX-CONNECT` | 连接到指定的 Unix 套接字 |

这里，socat 不需要解析 WebSocket 消息，也不需要转换 JSON-RPC。

已经确认 Unix 域套接字侧支持 WebSocket，因此只需原样转发字节流就足够了。

> 请务必指定 `bind=127.0.0.1`。
>
> 这个中继没有独立的认证机制。如果暴露到外部网络，存在第三方访问 Codex app-server 的风险。
>
> 此外，即使限制在回环地址，同一台 PC 上的其他用户或进程仍有可能访问。

## 16. 让桌面应用连接到共享 app-server

确认桌面应用中没有正在执行的任务，然后将其完全退出。

如果通过常规退出操作仍有进程残留，使用以下命令。

```
pkill -TERM -x ChatGPT
```

```
pgrep -a -x ChatGPT
```

确认没有输出后，用以下命令启动。

```
env -u CODEX_APP_SERVER_FORCE_CLI \
  CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355 \
  /usr/lib/chatgpt/ChatGPT
```

通过指定环境变量，向桌面应用传入连接目标的 WebSocket URL。

### 16.1 确认 socat 的日志

启动桌面应用后，socat 输出了以下日志。

```
N listening on AF=2 127.0.0.1:7355

N accepting connection from AF=2 127.0.0.1:46996
  on AF=2 127.0.0.1:7355

N forked off child process 63047

N opening connection to AF=1
  "~/.codex/app-server-control/app-server-control.sock"

N successfully connected

N starting data transfer loop with FDs [6,6] and [5,5]
```

从这段日志可以确认以下流程。

1. 在 TCP 端口 7355 上监听。
2. 接受伴随桌面应用启动的 TCP 连接。
3. 生成用于连接的子进程。
4. 连接到 Codex 的 Unix 域套接字。
5. 开始双向数据转发。

启动时还输出了以下警告。

```
Inappropriate ioctl for device
```

不过，之后的监听、连接和数据转发都正常开始，因此该警告并未妨碍本次运行。

### 16.2 确认 app-server 的进程

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

```
8839  8787 .../codex app-server
           --remote-control
           --listen unix://
           --managed-daemon

8910  8787 .../codex app-server daemon pid-update-loop

62152 ...  socat TCP4-LISTEN:7355,...
63047 ...  socat TCP4-LISTEN:7355,...
```

之前存在的以下进程已经消失。

```
/usr/lib/chatgpt/resources/codex app-server
```

也就是说，桌面应用专属的 app-server 没有被启动。

只有已有的 Managed app-server 和 socat 在运行。

### 16.3 实际打开对话

从桌面应用打开了 CLI 中正在使用的对话。

于是，之前显示的以下错误消失了。

```
This is open in another app.
Close it there to continue here.
```

并且，从桌面应用也能够操作同一对话了。

最终，实现了能够从 CLI、智能手机和桌面应用利用同一会话的结构。

## 17. 为什么这个方法能够解决

比较修改前与修改后。

### 修改前

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    A[Managed app-server]
    B[Desktop専用app-server]
    Lock[Thread Writer Lock]
    Data[会話データ]

    CLI --> A
    Mobile --> A
    Desktop --> B
    A --> Lock
    B -. 書き込み競合 .-> Lock
    Lock --> Data
```

两个 app-server 都试图成为同一对话的写入主体。

### 修改后

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    Socat[socat]
    Socket[Unix Domain Socket]
    Server[Managed app-server]
    Lock[Thread Writer Lock]
    Data[会話データ]

    CLI --> Server
    Mobile --> Server
    Desktop --> Socat
    Socat --> Socket
    Socket --> Server
    Server --> Lock
    Lock --> Data
```

改成了所有客户端都利用同一个 app-server 的结构。

管理对对话数据写入的 app-server 变为一个，因此可以认为避免了独立服务器之间的写入锁竞争。

重要的是以下几点。

- 没有改造 Codex 本体
- 没有改写桌面应用的代码
- 没有修改对话数据
- 没有删除锁文件
- 没有禁用排他控制

本次解决的关键不在于强行解除安全机制，而在于改变会产生竞争的结构本身。

## 18. 利用 systemd 将中继服务化

按照前面的方法，需要一直打开启动 socat 的终端。

而且每次重启 PC 都必须手动启动中继。

因此，利用 systemd 的用户服务来管理 socat。

### 18.1 创建服务文件

首先，停止手动启动的 socat。

接着，创建服务文件。

```
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/codex-bridge.service <<'EOF'
[Unit]
Description=Codex App Server Bridge

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork UNIX-CONNECT:%h/.codex/app-server-control/app-server-control.sock
Restart=on-failure
RestartSec=3
NoNewPrivileges=true

[Install]
WantedBy=default.target
EOF
```

`%h` 会展开为用户的 home 目录。

`NoNewPrivileges=true` 是限制服务的进程获取新权限的设置。不过，它并不会为 TCP 中继添加认证。

加载服务文件。

```
systemctl --user daemon-reload
```

启动服务。

```
systemctl --user start codex-bridge.service
```

### 18.2 注意端口冲突

第一次启动服务时，出现了以下错误。

```
Address already in use
```

这表示 7355 端口已被使用。

如果手动启动的 socat 等仍在运行，就无法在同一端口启动新服务。

先停止服务。

```
systemctl --user stop codex-bridge.service
```

确认端口的占用情况。

```
ss -ltnp 'sport = :7355'
```

必要时也确认 socat 的进程。

```
pgrep -a -x socat
```

如果还留有手动启动的中继，只停止该中继。

确认端口空出后，再次启动服务。

```
systemctl --user start codex-bridge.service

sleep 5

systemctl --user status codex-bridge.service --no-pager
```

```
Active: active (running)
Main PID: 73118 (socat)
```

也确认监听状态。

```
ss -ltnp 'sport = :7355'
```

```
LISTEN 0 5 127.0.0.1:7355 0.0.0.0:*
users:(("socat",pid=73118,fd=5))
```

至此，已经可以通过 systemd 管理 socat。

另外，服务并没有通过 `enable` 设置为登录时自动启动，而是采用由后述启动脚本启动的配置。

## 19. 创建桌面应用的启动脚本

每次都手动启动守护进程、开始中继、指定环境变量很麻烦。

因此，创建汇总这些操作的启动脚本。

```
mkdir -p ~/.local/bin

cat > ~/.local/bin/chatgpt-shared <<'EOF'
#!/usr/bin/env bash
set -e

codex remote-control

systemctl --user start codex-bridge.service

export CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355
unset CODEX_APP_SERVER_FORCE_CLI

exec /usr/lib/chatgpt/ChatGPT "$@"
EOF

chmod +x ~/.local/bin/chatgpt-shared
```

该脚本执行以下处理。

1. 启用 Codex 的远程控制。
2. 使 Managed app-server 处于可用状态。
3. 使用 systemd 启动 socat 中继服务。
4. 将 WebSocket 连接目标设置到环境变量中。
5. 启动桌面应用。

通过使用 `exec`，将 shell 进程替换为 ChatGPT 进程。

执行时使用以下命令。

```
~/.local/bin/chatgpt-shared
```

> 从 GUI 启动时，PATH 可能与终端中不同。
>
> 如果找不到 `codex` 命令，请用 `command -v codex` 确认实际路径，并在脚本中使用绝对路径。

## 20. 使其能够从应用图标启动

最终，我希望能不打开终端，直接从常规的应用图标启动。

在 Linux 桌面环境中，可以使用 `.desktop` 文件定义应用的启动方式。

### 20.1 调查现有的启动器

```
grep -E '^(Name|Exec)=' \
  /usr/share/applications/chatgpt.desktop
```

```
Name=ChatGPT
Exec=chatgpt %U
```

也确认了 `chatgpt` 命令的实际文件。

```
ls -l /usr/bin/chatgpt
```

```
/usr/bin/chatgpt -> ../lib/chatgpt/codex-launcher
```

启动器的内容如下。

```
#!/bin/sh
exec "$(dirname "$(readlink -f "$0")")/ChatGPT" "$@"
```

这是一个不进行特殊处理、直接启动 ChatGPT 可执行文件的简单 shell 脚本。

### 20.2 第一种方法：覆盖现有启动器

起初，我将系统侧的 `.desktop` 文件复制到用户侧，并修改了启动命令。

```
mkdir -p ~/.local/share/applications

cp /usr/share/applications/chatgpt.desktop \
   ~/.local/share/applications/chatgpt.desktop

sed -i \
  "s|^Exec=.*|Exec=$HOME/.local/bin/chatgpt-shared %U|" \
  ~/.local/share/applications/chatgpt.desktop
```

确认设置。

```
grep -E '^(Name|Exec|DBusActivatable)=' \
  ~/.local/share/applications/chatgpt.desktop
```

```
Name=ChatGPT
Exec=/home/user/.local/bin/chatgpt-shared %U
```

但是，从 GNOME 的应用列表启动 ChatGPT 时，桌面应用专属的 app-server 又重新启动了。

另一方面，通过以下命令启动时，能够利用共享 app-server。

```
gtk-launch chatgpt
```

从这一结果可知，不仅需要确认 `.desktop` 文件的内容，还需要确认从 GUI 实际使用了哪条启动路径。

可能与 GNOME 侧的缓存或应用识别方式等有关，但未能确定确切原因。

### 20.3 解决方法：新建专用启动器

我没有覆盖现有启动器，而是以不同名称新建了共享 app-server 专用的启动器。

以下是不修改现有启动器、从一开始就创建专用启动器的步骤。

```
mkdir -p ~/.local/share/applications

cp /usr/share/applications/chatgpt.desktop \
   ~/.local/share/applications/chatgpt-shared.desktop

sed -i \
  's/^Name=ChatGPT$/Name=ChatGPT Shared/' \
  ~/.local/share/applications/chatgpt-shared.desktop

sed -i \
  "s|^Exec=.*|Exec=$HOME/.local/bin/chatgpt-shared %U|" \
  ~/.local/share/applications/chatgpt-shared.desktop
```

更新桌面数据库。

```
update-desktop-database ~/.local/share/applications
```

完全退出应用后，在 GNOME 的应用列表中搜索以下内容。

```
ChatGPT Shared
```

从这个专用图标启动后，成功连接到了共享 app-server。

通过创建与现有 ChatGPT 不同的桌面条目，能够执行目标启动脚本。

这样，就不再需要每次都操作终端了。

## 21. 最终结构

最终创建的文件有以下 3 个。

```
~/.config/systemd/user/
└── codex-bridge.service

~/.local/bin/
└── chatgpt-shared

~/.local/share/applications/
└── chatgpt-shared.desktop
```

启动时的处理如下。

```
flowchart TD
    A[ChatGPT Sharedアイコン]
    B[chatgpt-shared]
    C[codex remote-control]
    D[Managed app-server]
    E[systemctl --user start]
    F[codex-bridge.service]
    G[環境変数を設定]
    H[ChatGPT Desktop]
    I[socat]

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    F --> I
    E --> G
    G --> H
    H -->|WebSocket| I
    I -->|Unix socket| D
```

平时只需从 ChatGPT Shared 图标启动即可。

CLI 和智能手机不需要改变以往的用法。

## 22. 运行确认方法

仅仅显示应用界面，并不能判断是否连接到了共享 app-server。

可以通过以下方法确认。

### 22.1 确认 app-server 的进程

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

确认以下桌面应用专属的 app-server 没有被启动。

```
/usr/lib/chatgpt/resources/codex ... app-server
```

如果 Managed app-server 和中继用的 socat 在运行，就接近期望的结构了。

### 22.2 确认 systemd 服务

```
systemctl --user status codex-bridge.service
```

```
Active: active (running)
```

### 22.3 确认 TCP 的连接状态

```
ss -ltnp 'sport = :7355'
```

也可以确认正在进行的通信。

```
ss -tnp '( sport = :7355 or dport = :7355 )'
```

### 22.4 确认服务日志

```
journalctl --user \
  -u codex-bridge.service \
  -n 50 --no-pager
```

### 22.5 不要仅凭环境变量判断

调查中，通过以下命令确认环境变量。

```
tr '\0' '\n' < /proc/$(pgrep -o -x ChatGPT)/environ \
  | grep '^CODEX_APP_SERVER_'
```

但是，即使已经成功连接到共享 app-server，也存在不显示环境变量的情况。

在其他 Linux 环境中的验证报告也提到，应用在启动处理过程中会清除连接目标的环境变量。

<https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d>

<https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d>

虽然未能确认当前环境是否进行了同样的内部处理，但不应仅以不显示环境变量为由判断连接失败。

重要的是结合进程结构、实际通信状态和应用的行为来判断。

### 22.6 实际操作同一对话

最终，需要进行以下确认。

- 能否在桌面应用中打开 CLI 正在使用的对话
- 是否不显示写入锁错误
- 智能手机是否仍能继续连接
- 能否从各界面操作对话
- 消息和执行状态是否正确同步

在当前环境中，确认了 CLI 与智能手机的连接，以及能够从桌面应用操作 CLI 正在使用的对话。

不过，并未对所有操作模式以及长时间运行时的行为进行全面验证。

## 23. 安全问题

当前方法还残留着一些重要问题。

### 23.1 TCP 中继没有认证

在当前结构中，socat 在以下地址监听。

```
127.0.0.1:7355
```

为了不被外部网络直接连接，限制在了回环地址。

但是，限制在回环地址与通过认证限制连接来源是不同的。

同一台 PC 上运行的其他进程可能连接到它。

本来，对 Unix 域套接字的访问可以通过文件权限等进行限制，但增加 TCP 中继后，这种访问控制边界会发生变化。

Codex 具有文件操作和命令执行等功能，因此这一点不容忽视。

今后，我考虑探讨以下改进方法。

- 不使用 TCP 中继，直接连接到 Unix 套接字
- 利用带认证的连接方式
- 限制可连接的进程或用户
- 在桌面应用退出时停止中继

目前，这些改进尚未实现和验证。

### 23.2 直接连接 Unix 套接字的选项

在相关 Linux 环境的调查报告中，也有人报告桌面应用内存在与 `ws+unix:` 相关的实现。

如果当前版本能够直接连接到 Unix 域套接字，就可能不再需要创建 TCP 中继。

这将是为了让当前结构更安全、更简洁的有力调查对象。

不过，笔者尚未在自己的环境中验证，因此本文不把它作为已确认可用的解决方案。

## 24. 对桌面应用固有功能的影响

桌面应用专属的 app-server 在正常启动时会追加多项设置。

例如以下设置。

```
features.code_mode_host=true
```

```
plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
```

此外，还指定了 Computer Use 和 MCP 相关的启动目录。

在当前方法中，桌面应用不再自己启动 app-server，而是连接到已有的 Managed app-server。

因此，桌面应用固有的设置和环境变量可能不会被共享守护进程继承。

实际上，有报告称在 macOS 上连接到共享 app-server 时，`codex_app` 的 MCP 工具无法工作。

<https://github.com/openai/codex/issues/47425>

<https://github.com/openai/codex/issues/47425>

在当前 Linux 环境中，虽然确认了可以操作同一对话，但以下功能尚未充分验证。

- 桌面应用固有的 MCP 工具
- Browser Use
- Computer Use
- 应用间的消息联动
- 审批对话框的路由
- CLI 与桌面应用版本差异的影响

会话共享成功与所有功能正常运行是两回事。

## 25. 恢复到原结构的方法

本次的修改仅涉及用户级别的设置，没有修改应用本体。

因此，可以比较容易地恢复到原结构。

首先，确认没有正在处理的任务，然后退出桌面应用。

停止中继服务。

```
systemctl --user stop codex-bridge.service
```

删除服务文件。

```
rm ~/.config/systemd/user/codex-bridge.service
```

```
systemctl --user daemon-reload
```

删除专用启动脚本和启动器。

```
rm ~/.local/bin/chatgpt-shared
rm ~/.local/share/applications/chatgpt-shared.desktop
```

如果在调查途中覆盖过现有启动器，请在确认是自己创建的用户侧启动器后再删除。

```
rm ~/.local/share/applications/chatgpt.desktop
```

```
update-desktop-database ~/.local/share/applications
```

从常规的 ChatGPT 图标或以下命令启动，就会恢复以往的启动方式。

```
chatgpt
```

不需要删除对话数据或 Codex 的认证信息。

另外，为修正 TPM 访问权限而添加的 `tss` 组，是与本次中继结构无关的设置。如果继续使用远程控制，请不要随意删除。

## 26. 尝试过的事项与结果汇总

| 尝试过的事项 | 结果 |
| --- | --- |
| 重启 PC | 未能从根本上解决 |
| 重新安装 ChatGPT | 没有改善 |
| 确认 CLI 与 Desktop 的登录 | 两者均已登录 |
| 确认 TPM 的访问权限 | 发现权限不足 |
| 添加到 tss 组 | 解决了 TPM 权限问题 |
| 重新配对远程控制 | CLI 与智能手机的连接恢复 |
| 从 Desktop 远程连接到同一台 PC | 未成功 |
| 调查 app-server 进程 | 发现两个独立的服务器 |
| 使用 lslocks 调查 | 确认对话的写入锁 |
| 在 ASAR 内搜索环境变量 | 发现与连接方式相关的设置 |
| 指定 USE_LOCAL_DAEMON | 连接共享守护进程失败 |
| 直接向 proxy 发送 JSON | 没有期望的响应 |
| 普通 HTTP 请求 | 没有期望的响应 |
| WebSocket 握手 | 成功 |
| 通过 socat 中继 | 成功 |
| 通过 WS_URL 指定连接目标 | 成功 |
| 通过 systemd 服务化 | 成功 |
| 覆盖现有启动器 | 从 GUI 启动失败 |
| 通过 gtk-launch 启动 | 成功 |
| 创建专用启动器 | 成功 |

## 27. 从本次故障排查中学到的东西

### 27.1 引用同一份数据与共享同一执行状态是不同的

CLI 和桌面应用能够引用同一份对话历史。

但是，由于各自持有相互独立的 app-server，无法共享运行中的会话。

区分数据共享与运行时共享非常重要。

### 27.2 不仅看错误消息，还要确认实际进程

本次对理解问题最有帮助的命令如下。

```
ps -eo pid,ppid,args
```

```
pstree -asp <PID>
```

```
lslocks --notruncate
```

```
ss -ltnp
```

```
ss -lxnp
```

组合使用这些命令，就能掌握哪个进程启动了哪个进程、使用了哪条通信路径、持有哪个锁。

### 27.3 将通信协议与传输层分开考虑

起初，我把 Unix 域套接字与 WebSocket 当作不同的通信方式。

但是，Unix 域套接字是用于在进程间传输数据的路径，而 WebSocket 是可以在该路径上使用的通信协议。

理解了这一区别后，就不需要实现专用的 WebSocket 服务器，只靠 socat 的简单中继就解决了问题。

### 27.4 不是解除安全机制，而是重新审视结构

本次错误来自写入锁。

如果删除锁文件，表面上问题可能会解决。

但是，那样多个写入主体存在的问题仍然存在。

本次通过将多个 app-server 统一为一个，在不使锁失效的情况下避开了问题。

### 27.5 重新安装并非万能

如果原因是应用损坏，重新安装是有效的。

但是，像本次这样由启动方式或进程结构引起的问题，即使重新安装同一版本，也会出现同样的问题。

需要根据原因进行验证。

### 27.6 设置过与实际生效是不同的

指定了环境变量、改写了 `.desktop` 文件、创建了 systemd 服务。

这些只能表明设置工作已经完成。

需要确认目标进程是否实际启动、是否连接到正确的套接字、是否能够进行期望的操作。

## 28. 今后的课题

在当前环境中，已经从专用的 ChatGPT Shared 图标启动，并实现了在 CLI、智能手机和桌面应用之间利用同一会话。

另一方面，还残留以下课题。

- 确认 PC 重启后能否自动恢复
- TCP 中继的认证与访问控制
- 验证直接连接 Unix 套接字
- 确认桌面应用固有功能的运行情况
- 确认应用更新后的兼容性
- 应用退出时自动停止中继服务
- 确认多个客户端同时操作时的长时间稳定性

特别是，如果在安全方面能找到不需要 TCP 中继的方法，就能形成更好的结构。

## 29. 结语

这次从一个看似简单的目标开始：让 Codex CLI、智能手机和 ChatGPT 桌面应用共享同一会话。

我们进行了各种验证，涉及 TPM 权限、远程控制的认证、进程管理、文件锁、Electron 的内部实现、Unix 域套接字、WebSocket、systemd、桌面启动器等，但最终的解决方法只是通过 socat 中继以及指定一个环境变量。

然而，要找到这个解决方法，必须理解实际运行系统的结构。

我再次深刻体会到，不仅要表面上消除错误，还要调查错误为何发生，并将系统改为不会产生该问题的结构。

这个问题也许很快会被修复，但如果本文能对像我们一样希望从多个界面使用 Codex 的人，或在 Linux 上遇到远程控制问题的人有所帮助，将不胜荣幸。

## 参考资料

- [OpenAI Codex GitHub 仓库](https://github.com/openai/codex)
- [Issue #41014：codex_app 的 MCP 覆盖设置导致无法使用 CODEX_APP_SERVER_USE_LOCAL_DAEMON=1](https://github.com/openai/codex/issues/41014)
- [Issue #47425：连接到受管 App Server 守护进程时桌面应用工具失效](https://github.com/openai/codex/issues/47425)
- [Issue #25914：说明 app-server 客户端如何发现并连接到活动的 Codex Desktop 线程](https://github.com/openai/codex/issues/25914)
- [macOS 与 Linux：在 Desktop、CLI 和 Remote 之间共享一个 Codex app-server](https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d)
- [WebSocket 协议 — RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)
- [systemd.service 手册](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
