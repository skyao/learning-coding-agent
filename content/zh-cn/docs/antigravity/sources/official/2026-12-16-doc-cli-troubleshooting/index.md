---
title: "CLI 故障排查"
linkTitle: "CLI 故障排查"
date: 2026-12-16
originalTitle: "CLI troubleshooting"
sourceUrl: "https://antigravity.google/docs/cli/troubleshooting/"
altUrls: ["https://antigravity.google/docs/cli/troubleshooting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：列出 Antigravity CLI 常见异常的症状、成因与解决方法，覆盖 shell PATH、keyring 访问权限、SSH 剪贴板转发和本地自更新锁。若出现 agy: command not found，需把 ~/.local/bin（Windows 为 C:\Users\<username>\AppData\Local\agy\bin）加入 PATH。keyring 被锁时可能挂起或报错，需在 macOS 钥匙串访问中授权 agy，或在 Linux 确认 D-Bus 会话与 keyring 守护进程运行。通过 SSH 粘贴截图失败时可使用支持剪贴板通道的 iTerm2 或 Ghostty 并配置 OSC 52 转发，tmux 中设置 set-clipboard on。自更新锁警告可删除 ~/.gemini/antigravity-cli/updater/update.lock、设置 AGY_CLI_DISABLE_AUTO_UPDATE=true 或检查安装目录写权限；CLI 使用 15 分钟 TTL 的 last_check.timestamp 去抖标记和 update.lock 咨询锁防止并发进程冲突。

**保留理由**：给出 agy 各故障的具体报错文本、配置路径和修复命令，如 update.lock 清理与环境变量设置，其他资料未收录。

---

CLI 故障排查

诊断并解决安装 PATH、本地自更新锁、keyring 访问权限和 SSH 剪贴板转发方面的常见异常。

## 快速参考

浏览下表以识别症状并获取即时解决方案：

| 错误症状 | 可能原因 | 目标解决方法 |
| --- | --- | --- |
| **`agy: command not found`** | 二进制文件目录不在 shell 环境中。 | [配置 shell PATH](#configure-your-shell-path) |
| **`keyring: secure lock out`** | 缺少系统服务权限或存在活动锁定。 | [授权 keyring 权限](#authorize-keyring-permissions) |
| **`SSH Clipboard paste failures`** | 协议流被阻止或缺少转发配置。 | [启用模拟器剪贴板转发](#enable-emulator-clipboard-forwarding) |
| **`Advisory lock / update failures`** | 自更新线程被锁定或目录路径只读。 | [解决自更新锁和失败](#resolve-self-updater-locks-and-failures) |

* * *

## 配置 shell PATH

### 症状

执行 `agy` 会返回 shell 终端错误：

```bash
bash: agy: command not found
```

### 原因

安装工具会把二进制文件下载到 `~/.local/bin`（或 `C:\Users\<username>\AppData\Local\agy\bin`），但你的 shell 当前活动的 `$PATH` 环境没有索引这个目录。

### 解决方法

确保你的终端会话加载该二进制文件路径。

**macOS 和 Linux**：

要在 macOS 或 Linux 上把二进制文件目录添加到路径，请按以下步骤操作：

1.  打开你的 shell 配置文件（`~/.bashrc` 或 `~/.zshrc`）。
2.  验证或在文件末尾追加以下行：
    
    ```bash
    export PATH="~/.local/bin:$PATH"
    ```
    
3.  重新加载配置文件：
    
    ```bash
    source ~/.zshrc
    ```
    

**Windows (PowerShell)**：

要在 Windows 上把二进制文件目录添加到路径，请按以下步骤操作：

1.  打开 PowerShell 终端并运行以下命令：
    
    ```powershell
    $binDir = "$env:LOCALAPPDATA\agy\bin"
    $userPath = [System.Environment]::GetEnvironmentVariable("Path", "User")
    if (($userPath -split ";") -notcontains $binDir) {
        [System.Environment]::SetEnvironmentVariable("Path", (($userPath.TrimEnd(";"), $binDir | Where-Object { $_ }) -join ";"), "User")
    }
    ```
    
2.  重启终端模拟器，让系统注册表环境刷新。

* * *

## 授权 keyring 权限

### 症状

启动时，CLI 会挂起、打印 D-Bus 警告或抛出 keyring 访问异常：

```text
Error: failed to retrieve token: secret keyring is locked
```

### 原因

Antigravity CLI 使用安全钥匙串库（Apple Keychain、通过 D-Bus 的 Linux secret-service 或 Windows Credential Manager）加密你的会话令牌。如果后台守护进程被锁定或处于无头环境，CLI 无法读取凭据。

### 解决方法

**macOS**：

要在 macOS 上授权钥匙串访问，请按以下步骤操作：

1.  打开**钥匙串访问（Keychain Access）**应用。
2.  搜索 `Antigravity CLI` 安全项。
3.  右键点击，选择**显示简介（Get Info）**，选择**访问控制（Access Control）**标签页，并确认 `agy` 在允许的应用程序列表中。
4.  如果你在 macOS 上运行于无头 SSH 会话中，设置自动锁定空闲超时（例如 5 分钟），并以交互方式解锁钥匙串：
    
    ```bash
    security set-keychain-settings -l -u -t 300 ~/Library/Keychains/login.keychain-db
    security unlock-keychain ~/Library/Keychains/login.keychain-db
    ```
    
    会话结束后，可选择立即重新锁定钥匙串：
    
    ```bash
    security lock-keychain ~/Library/Keychains/login.keychain-db
    ```
    

**Linux**：

确保你的系统 keyring（如 GNOME Keyring 或 KWallet）已解锁且可访问。

如果你在无头环境或通过 SSH 运行，确保 D-Bus 会话处于活动状态且 keyring 守护进程正在运行。通常可以通过运行以下命令初始化 D-Bus 会话：

```bash
export $(dbus-launch)
```

如果仍遇到访问问题，请确保你的用户账号具有访问 keyring 服务所需的权限，或联系支持团队。

* * *

## 启用模拟器剪贴板转发

### 症状

在 SSH 终端内使用 Ctrl + V 粘贴截图或媒体文件时会返回失败通知：

```text
Error: local pasteboard is empty or unreachable over SSH connection
```

### 原因

标准 SSH 流不会转发图形剪贴板。图形上传需要特定的终端复用器协议。

### 解决方法

确认你使用的是受支持的终端模拟器和配置：

1.  **使用 iTerm2 或 Ghostty**：这些模拟器支持高级剪贴板通道。
2.  **配置 iTerm2 转发**：在终端设置中启用剪贴板访问：
    *   打开 iTerm2 偏好设置（Cmd + ,）。
    *   前往 **General** > **Selection**。
    *   选择 **Applications in terminal may access clipboard**（启用 OSC 52 写入通道）。
3.  **绕过复用器**：如果在 `tmux` 中运行，确保当前配置映射标准粘贴剪贴板：
    
    ```text
    set -s set-clipboard on
    ```
    

* * *

## 解决自更新锁和失败

### 症状

启动 `agy` 时挂起、无法应用升级，或返回咨询锁警告：

```text
Warning: another background updater process is already active (update.lock)
```

### 原因

Antigravity CLI 包含一个原生的、静态链接的后台自更新程序。它使用 15 分钟的生存时间（TTL）去抖标记（`last_check.timestamp`）和位于 `~/.gemini/antigravity-cli/updater/` 内的咨询锁（`update.lock`）来防止并发进程冲突。如果后台更新进程挂起、崩溃时未释放锁，或在可执行文件目录内没有足够的用户文件系统权限，后续更新就会被阻塞。

### 解决方法

尝试以下任一步骤来解决更新锁：

*   **释放咨询锁**：手动清除后台锁文件：
    
    ```bash
    rm -f ~/.gemini/antigravity-cli/updater/update.lock
    ```
    
    在 Windows PowerShell 中，运行 `Remove-Item -Force "$env:USERPROFILE\.gemini\antigravity-cli\updater\update.lock"`（或在命令提示符中运行 `del /f "%USERPROFILE%\.gemini\antigravity-cli\updater\update.lock"`）。
*   **退出或禁用自动更新**：在 shell 配置文件（`~/.bashrc` 或 `~/.zshrc`）中将 `AGY_CLI_DISABLE_AUTO_UPDATE` 环境变量设为 `true`：
    
    ```bash
    export AGY_CLI_DISABLE_AUTO_UPDATE=true
    ```
    
    在 Windows 中，运行 `setx AGY_CLI_DISABLE_AUTO_UPDATE true` 并打开新终端。
*   **验证目录写权限**：确保你的用户配置文件拥有目标安装目录（Unix 上为 `~/.local/bin/`，Windows 上为 `%LOCALAPPDATA%\agy\bin`）的所有权并具有写权限。

* * *

## 后续步骤

访问快速参考表或配置高级权限：

*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：列出所有斜杠命令和视觉设置键的参考表。
*   **[权限](https://antigravity.google/docs/permissions?tab=cli)**：配置细粒度的允许和拒绝操作策略。
*   **[沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：强制执行操作系统级容器隔离边界。
*   **[插件与技能](https://antigravity.google/docs/plugins?tab=cli)**：创建你自己的自定义技能。
