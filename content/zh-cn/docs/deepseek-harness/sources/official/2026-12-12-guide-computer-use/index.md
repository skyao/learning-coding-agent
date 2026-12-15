---
title: "DeepSeek Harness 指南：自动电脑操作"
linkTitle: "自动电脑操作"
date: 2026-12-12
sourceUrl: "https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/computer-use.zh.md"
altUrls: ["https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/computer-use.md", "https://deepseek-harness.github.io/deepseek-harness/guide/computer-use", "https://deepseek-harness.github.io/deepseek-harness/en/guide/computer-use"]
author: "DeepSeek Harness 团队"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [deepseek-harness]
updatedAt: "提交 f25afee434（2026-12-12）"
dateNote: "仓库用户指南不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 docs/user/guide/computer-use.zh.md（中文版，与英文版 computer-use.md 成对维护，只收中文版）；文档站 guide/computer-use 页由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本；图片下载到 images/。

**内容摘要**：自动电脑操作让智能体按用户指令在 macOS 和 Windows 桌面应用中完成任务，模型根据窗口显示内容决定点击、输入和滚动，由 DSH 在本机执行并返回结果。该功能内置于 DSH、默认关闭，需在插件的内置插件配置中开启；macOS 需依次授予辅助功能和屏幕录制权限，Windows 无需额外权限但需保持桌面解锁。智能体只能操作用户已授权的应用，授权可仅对当前会话生效或记住以供后续会话使用。指南建议使用 PTC 模式，并提供显示实时预览、显示操作动画、允许请求使用系统鼠标和键盘三个偏好开关。使用限制为支持 macOS 14 及以上和 Windows 11 x64，不支持 WSL，锁屏或 Windows UAC 提示会阻止操作。

**保留理由**：官方用户指南首次系统说明 DSH 自动电脑操作的开启方式、应用授权、偏好设置、源码构建权限处理与平台限制，可补足官方操作细节。

---

自动电脑操作

[English](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/computer-use.md) | 中文

自动电脑操作让智能体能够按照你的指令，在 macOS 和 Windows 的桌面应用中完成任务。模型会根据应用窗口中显示的内容，判断在哪里点击、输入什么文字或何时滚动页面；DeepSeek Harness（DSH）在你的电脑上执行这些操作，并将结果返回给模型，以便它决定下一步。

DSH 内置了自动电脑操作功能，默认关闭。如果想把这项能力通过 MCP 接入 Claude Code、Cursor 或 VS Code 等其他应用，请参阅[自动电脑操作 MCP](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/computer-use-mcp.zh.md)。

## 目录

- [开启自动电脑操作](#enable-computer-use)
- [让智能体执行任务](#give-the-agent-a-task)
- [使用建议与偏好设置](#usage-tips-and-preferences)
- [从源码构建：权限与安全设置](#building-from-source-permissions-and-security)
- [使用限制](#limitations)
- [进一步了解](#further-exploration)

<a id="enable-computer-use"></a>
## 开启自动电脑操作

在侧栏打开**插件**，在**内置插件配置**下开启**自动电脑操作**。

![在内置插件配置中开启自动电脑操作](images/img-01-9565c7.png)

在 **macOS** 上，打开**自动电脑操作**插件详情页，在**系统权限**下依次授予两项权限：

1. 点击**辅助功能**旁的**申请权限**。
2. 在系统设置中，找到提示中显示的辅助程序（发行版为 `DSH Computer Use.app`，源码构建为 `DSH Computer Use Dev.app`），打开对应的开关。如果列表中没有该程序，请先将它拖入列表。
3. 重复以上步骤，授予**屏幕录制**权限。返回插件详情页，确认两项权限均显示**已允许**。

![申请两项权限，在系统设置中允许 DSH Computer Use 访问，然后返回插件详情页确认授权状态](images/img-02-14564f.png)

在 **Windows** 上无需额外授予系统权限，使用期间保持桌面处于解锁状态即可。

<a id="give-the-agent-a-task"></a>
## 让智能体执行任务

在对话中直接告诉智能体你想完成的任务（如果任务需要截图，请先配置支持图像输入的模型）。当 DSH 请求访问应用时，核对应用名称，点击**允许**即可继续。**智能体只能操作你已授权的应用。**

![DSH 请求访问“日历”，你可以选择是否记住本次授权](images/img-03-7c28be.png)

点击**允许**仅对当前会话（含子智能体）生效。勾选**记住对此应用的选择**后，后续会话也会沿用此次选择；需要修改时，可随时在**自动电脑操作**插件详情页的**已保存的应用权限**中重置。

<a id="usage-tips-and-preferences"></a>
## 使用建议与偏好设置

授权前，请确认应用支持自动化操作，且其使用条款允许你以自动化方式执行该任务。

建议使用 **PTC 模式**，让智能体可以在同一段代码里操作应用并调用其他工具。其他模式会提供 `cua_run_code` 工具以及持久保留的 `cua` 对象。

在**自动电脑操作**插件详情页的**偏好设置**中，可以按需调整三个开关：

- **显示实时预览**（桌面端默认开启）：在 DSH 中实时预览正在被操作的应用窗口。
- **显示操作动画**（默认开启）：在被操作的窗口上显示边框和虚拟指针。如果任务对时机要求精确、需要快速连续输入，或想减少性能开销，可以关闭此项。
- **允许请求使用系统鼠标和键盘**（默认关闭）：智能体会尽量在后台模拟按键和鼠标点击，减少对你的干扰。部分应用需要切换到前台，少数应用甚至需要直接控制鼠标和键盘。如果所需应用确实要求这项权限，可以开启此开关，之后智能体会在需要时向你申请当次会话的授权。

<a id="building-from-source-permissions-and-security"></a>
## 从源码构建：权限与安全设置

如果你从源码构建并运行 DSH，请阅读本节，以避免 macOS 系统权限失效或 Windows 智能应用控制拦截辅助程序。DSH 桌面端已自带签名的辅助程序，无需这些步骤。

### macOS

从源码构建时，DSH 默认为 `DSH Computer Use Dev.app` 添加临时签名（ad hoc），无需开发者证书即可使用。请按[上文的步骤](#enable-computer-use)为 **DSH Computer Use Dev** 授权。

如果重新编译后辅助程序的代码哈希发生变化，macOS 可能会要求重新授权。若权限开关已打开但仍无法访问，请从相应的权限列表中移除 `DSH Computer Use Dev.app`，再回到插件详情页，按提示添加重新编译的辅助程序并开启权限。

如果经常切换 Git 分支或重新编译，可以复用同一个签名身份，减少重复授权。在编程助手中打开 DSH 源码仓库，输入以下提示词：

> 请使用 `dsh-cua-macos-signing` 技能，为自动电脑操作辅助程序创建或复用本地签名身份。请在当前 DSH 主目录中配置后续源码构建使用该身份，并保留已有设置。

首次使用仍需手动授予两项权限。该技能会将钥匙串及其密码保存在 `~/.cua-macos-keys/` 下，以当前用户身份运行的其他进程也能使用该签名身份。如果重启后钥匙串被锁定，请让编程助手使用同一技能将其解锁。

### Windows

如果智能应用控制（Smart App Control）阻止本地编译的辅助程序运行，可以选择以下三种方式之一：

1. **为辅助程序签名。** 请使用[受信任的机构](https://learn.microsoft.com/windows/apps/develop/smart-app-control/code-signing-for-smart-app-control)颁发的有效代码签名证书。自签名证书不符合要求。
2. **关闭智能应用控制并重启 DSH。** 打开 [Windows 安全中心](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app)，进入**应用和浏览器控制 → 智能应用控制设置**，选择**关闭**。此操作会对设备上的所有应用关闭这项保护。
3. **复用桌面端中已签名的辅助程序。** 此方法适用于所有模式，无需关闭智能应用控制。

#### 使用桌面端的辅助程序

1. 安装 Windows x64 版 DSH 桌面端，在安装目录的 `resources\app.asar.unpacked` 下找到 `dsh-cua-windows.exe`。请将它保留在原目录中，以便加载配套的运行时文件。
2. 打开 `$DSH_HOME/profiles/<profile>/cordis.patch.yml`（DSH 主目录默认为 `~/.dsh`）。请将 `<profile>` 替换为开启自动电脑操作的配置名称，例如 `desktop` 或 `web`。
3. 将 `helperPath` 设为辅助程序的绝对路径。如果已有 `cua-windows` 条目，只需在其 `config` 中添加 `helperPath`，保留其他设置。否则，请添加以下条目，并将示例路径替换为实际路径：

   ```yaml
   - id: cua-windows
     config:
       helperPath: 'C:\DSH\resources\app.asar.unpacked\dsh\node_modules\@deepseek-ai\dsh-cua-windows\native\bin\win-x64\dsh-cua-windows.exe'
   ```

4. 重启 DSH。此时会直接使用 `helperPath` 指定的辅助程序，跳过本地编译。

<a id="limitations"></a>
## 使用限制

- 自动电脑操作支持 macOS 14 及以上版本和 Windows 11 x64。桌面端和 npm 安装包自带 Windows x64 辅助程序；Windows ARM64 需要自行编译辅助程序并配置 `helperPath`（参见 [Windows 后端说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/computer-use/cua-windows/README.zh.md#setup)）。不支持 WSL。
- macOS 和 Windows 上的部分系统应用不支持自动电脑操作。在 Windows 上，以管理员等更高权限运行的应用无法在普通用户会话中操作。
- macOS 或 Windows 锁屏，或 Windows 弹出用户账户控制（UAC）提示时，智能体操作会被阻止。请先解锁电脑或处理提示，再继续执行任务。

<a id="further-exploration"></a>
## 进一步了解

- [自动电脑操作 MCP](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/computer-use-mcp.zh.md)：将 Claude Code、Cursor 或 VS Code 接入 DSH 的自动电脑操作 MCP 服务器。
- [自动电脑操作子系统](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/computer-use.zh.md)：后端注册、事件与共享能力说明。
- [CUA 核心包](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/computer-use/cua/README.zh.md)：对象 API、权限控制与 `cua_run_code` 说明。
- [macOS 后端](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/computer-use/cua-macos/README.zh.md)与 [Windows 后端](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/computer-use/cua-windows/README.zh.md)：平台配置项、辅助程序构建与交互规则。
