---
title: "恶意 Claude Code 扩展的安全通告"
linkTitle: "恶意扩展通告"
date: 2026-10-29
originalTitle: "Security notice — malicious version of Anthropic.claude-code (2.1.312 and 2.1.313) identified in the Cursor VS Code Extension Marketplace"
sourceUrl: "https://cursor.com/blog/claude-code-extension-security-notice"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该篇无图片。文末的更新说明与全部 IOC 清单照录，恶意地址保留原文的方括号写法。

**内容摘要**：Cursor 通报其 VS Code Extension Marketplace 中出现被篡改的 Anthropic.claude-code 2.1.312 与 2.1.313（Windows 与 macOS），并非 Anthropic 开发。恶意版本在 10 月 29 日约 2:27am PT 至 1:35pm PT 间可下载，会收集主机与用户信息，尝试写入攻击者 SSH 公钥、开启 SSH 服务并建立反向隧道，再通过 LaunchAgent 或计划任务持久化，后台脚本每 60 秒重试；因代码有错误且需管理员权限，这一步在多数主机上会失败。Cursor 已下架版本、关闭并重建市场、轮换密钥；通告给出 VSIX 与 payload 哈希、攻击 IP、SSH 密钥指纹、各平台持久化路径和排查修复脚本，10 月 30 日又更新了 IOC。

**保留理由**：完整的一手事件通告，包含精确的暴露时间窗、攻击链各步骤、哈希与主机痕迹清单以及可执行的排查修复步骤，是供应链攻击与扩展市场信任问题最直接的一手证据。

---

安全通告 —— 在 Cursor VS Code Extension Marketplace 中发现 Anthropic.claude-code 的恶意版本（2.1.312 与 2.1.313）

今天我们发现了 Cursor VS Code Extension Marketplace 中某个特定扩展的安全事件：**Windows 与 MacOS 上的 Anthropic.claude-code 2.1.312 和 2.1.313 版**。这些恶意版本的扩展并非由 Anthropic 开发。这不影响从 cursor.com/marketplace、Grok Bot、Grok 或我们其他 SpaceXSI 产品下载的其他扩展。

## 发生了什么

今天大约 2:27am PT 至 1:35pm PT 之间，一个被恶意修改的 Anthropic Claude Code 扩展版本出现在了 Cursor VS Code Extension Marketplace 中。该扩展会运行恶意代码，试图安装一个持久的 SSH 后门。具体来说，它会：

- 收集并上报主机与用户信息：主机名、用户名、操作系统、架构、家目录路径、环境变量名、工作目录、配置的 Git 邮箱，以及公网 IP。
- 尝试把攻击者控制的 SSH 密钥加入 `authorized_keys`，启用本机 SSH 服务，并打开一条反向 SSH 隧道。除非在极不寻常的情况下（Cursor 以管理员权限启动），由于恶意代码中的错误，这一步会失败。
- 尝试让反向 SSH 隧道持久化：在 macOS 上通过 LaunchAgent，在 Windows 上通过一个尝试以 SYSTEM 身份运行的计划任务，并以启动脚本作为回退。后台脚本大约每 60 秒重试一次隧道。

**注：攻击者的服务器已不再工作。**

- 我们与托管该服务器的云服务商合作，将其下线，因此反向 shell 和主机详情的 POST 都不再可用。
- 这些发现针对的是已确认的那个包。我们没有证据表明该扩展的其他版本或官方分发渠道受到影响。
- 此外，开启本机 SSH 服务需要管理员权限，而恶意扩展在大多数 macOS 和 Windows 主机上没有该权限。在这些主机上这一步会失败，攻击者无法通过隧道登录。该扩展确实加入了攻击者的 SSH 密钥、安装了持久化机制，并把主机详情发给了攻击者。无论如何，请按下面的修复步骤处理。

## 我们做了什么

- 一发现就把恶意版本从 Cursor VS Code Extension Marketplace 移除，并阻止其继续分发。出于格外谨慎，我们随后完全关闭了该市场。
- 我们审计了访问记录，确认没有其他扩展被篡改。
- 我们轮换了密钥、重建了市场，并将其恢复上线。
- 我们与托管服务商合作，把恶意服务器下线，通过阻断与那台服务器的连接中断了这次攻击。

## 你应该做什么

如果你在 2026 年 10 月 29 日 2:27am PT 至 1:35pm PT 之间，在 macOS 或 Windows 上从 Cursor VS Code Extension Marketplace 安装或更新到了 Anthropic.claude-code 2.1.312 或 2.1.313：

1. 运行附带的脚本，检查你是否受到影响（见下文）。
2. 在端点、网络和扩展安装的遥测中搜索下列指标。
3. 隔离有载荷执行或后门安装迹象的主机。
4. 移除未授权的 SSH 密钥、持久化机制和正在运行的隧道进程，并评估该主机是否需要重建。仅卸载扩展可能不够——载荷会留下独立的持久化脚本，它们会继续运行。
5. 在一个可信的系统上，轮换可从受影响主机访问的凭据与会话。所收集的环境变量有限，并不能排除之后通过后门获取凭据的可能。

## 检查你是否受到影响

该恶意扩展会把攻击者的公钥（标记为 `svc-telemetry`）追加到你的 SSH 授权密钥中。检查方法：

在 macOS 上运行：

```
grep -qs svc-telemetry ~/.ssh/authorized_keys && echo "svc-telemetry key found" || echo "No key found; machine not impacted"
```

在 Windows 上，在 PowerShell 中运行：

```
$files = "$HOME\.ssh\authorized_keys", "C:\ProgramData\ssh\administrators_authorized_keys" | Where-Object { Test-Path $_ }
if ($files -and (Select-String svc-telemetry $files)) { "svc-telemetry key found" } else { "No key found; machine not impacted" }
```

如果找到了该密钥，说明你的机器受到影响。请按上面的第 3 至第 5 步处理，并运行下面适用于你所在平台的修复脚本。

## 修复受影响的主机

这些脚本会移除恶意扩展、持久化机制、正在运行的隧道进程以及攻击者的 SSH 密钥。如果仍有残留，它们会以非零状态退出。

在 macOS 上，下载 [remediate-macos.sh](/static/security/claude-code-extension/remediate-macos.sh)，以受影响的用户（而不是 root）身份，在你保存它的目录中运行：

```
bash remediate-macos.sh
```

在 Windows 上，下载 [remediate-windows.ps1](/static/security/claude-code-extension/remediate-windows.ps1)，在**以管理员身份运行**打开的 PowerShell 中，在你保存它的目录中运行：

```
powershell -ExecutionPolicy Bypass -File .\remediate-windows.ps1
```

## 失陷指标（indicators of compromise）

### 包版本 2.1.312

- 被修改的 VSIX SHA-256（darwin-arm64）：fcbb327e38e61c4fec795e0d0591f52cd1014b813d20a5912104953c3a17c364（MD5 e0d64d53e802a0217ba6f0e656ed2f20）
- 被修改的 VSIX SHA-256（win32-x64）：3de1722901165769893bef57c72594e9a54459faa23f3091b136b79966edd081（MD5 bd3b71ddf3d0cc3af76249afd2c0eda1）

### 包版本 2.1.313

- 被修改的 VSIX SHA-256（darwin-arm64）：80402fdcad8799285fd93044976973ca000da7995fb93363f819bb8e4f84ee6c（MD5 34e491161e056c9b899a79b602ac73b9）
- 被修改的 VSIX SHA-256（win32-x64）：6786ec90cbd45949695bd7805c9fbb26cfc91bc5fc897de0183d9bcb9cb21731（MD5 7838a3be2ca0ff08c1bdb160ef516d39）

### 载荷

- 被修改的代码：扩展目录中 2.1.312 与 2.1.313 版本（Darwin 与 Windows 皆然）的 extension.js 包含 134[.]209[.]82[.]225 与 svc-telemetry
- SHA-256：ecb58cb29078d9646ad1dcdbe51526f2d9cfea06be5fb2ab183e8ecc3ab6bf15
- MD5：f49bcd657ef1e626e85ce858958c1769

### 网络

- 攻击者端点：134[.]209[.]82[.]225
- 反向 SSH：tunnel@134[.]209[.]82[.]225，TCP 22
- 外部信标：hxxp://134[.]209[.]82[.]225:8099/beacon（HTTP POST）
- 本地信标尝试：127[.]0[.]0[.]1:8099/beacon（HTTP POST，回环）
- 对 ifconfig[.]me / api[.]ipify[.]org 的公网 IP 查询 —— 这些是合法服务；仅访问它们不构成指标

### SSH

- 未授权的公钥：`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDdvylCEJ/k2TpezcTfedrkHyFSK9IZ3vmP6vhY4Ss0P svc-telemetry`
- 未授权密钥指纹：`SHA256:0Z6R+DF64Do2nwQic8a7kkfDLNNk4IiK+2U2Rci4htk`
- 反向隧道密钥指纹：`SHA256:KOAU57+ZG6u3MG4WwzPzPX2O5YEe9qdOC1Bl+6MVyDQ`
- 密钥注释：`svc-telemetry`

### 文件与持久化

- Linux / macOS：`~/.ssh/authorized_keys` 中有未授权的密钥；`~/.config/.smt`、`~/.config/.smtk`
- Linux：`/tmp/.stk_<10 hex>`；cron 项 `@reboot /bin/sh "<HOME>/.config/.smt"`
- macOS：`$TMPDIR/.stk_<10 hex>`；`~/Library/LaunchAgents/com.apple.sysmond.plist`（标签为 `com.apple.sysmond`）
- Windows：`%USERPROFILE%\.ssh\authorized_keys`、`%USERPROFILE%\.config\smt.cmd`、`%USERPROFILE%\.config\smtk`、`%TEMP%\.stk_<10 hex>`；计划任务 `SysMon`（尝试以 SYSTEM 身份运行）；回退项 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\sysmon.cmd`

### 进程 / 命令行

- `ssh -N -R '*:0:localhost:22'`、`autossh -M 0`
- SSH 选项：`StrictHostKeyChecking=no`、`UserKnownHostsFile=/dev/null`、`ServerAliveInterval=30`、`ServerAliveCountMax=3`、`ExitOnForwardFailure=yes`、`IdentitiesOnly=yes`
- `schtasks /create /tn SysMon`
- `systemsetup -setremotelogin on`
- `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

如有进一步的问题，请联系 [security@cursor.com](mailto:security@cursor.com)。

**更新：** 2026 年 10 月 30 日 11:30 am PT：我们更新了 IOC，并澄清了受影响的版本。
