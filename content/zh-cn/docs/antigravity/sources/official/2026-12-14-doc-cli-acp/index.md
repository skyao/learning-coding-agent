---
title: "ACP 服务器（agy acp）"
linkTitle: "ACP 服务器"
date: 2026-12-14
originalTitle: "ACP server (agy acp)"
sourceUrl: "https://antigravity.google/docs/cli/acp/"
altUrls: ["https://antigravity.google/docs/cli/acp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`agy acp` 启动 Agent Client Protocol（ACP）服务器，让支持 ACP 的编辑器（如 JetBrains IDE、Android Studio、Zed）在自己的聊天面板中调用 Antigravity CLI 智能体。编辑器把 `agy acp` 作为子进程启动，通过 `stdin` 和 `stdout` 上的 JSON-RPC 与之通信，智能体、工具、登录状态和设置均来自 Antigravity CLI。使用前需安装包含 ACP 的 CLI、交互式登录一次（或运行 `agy acp --login`），并在编辑器中把 `agy` 带 `acp` 参数注册为自定义智能体。

**保留理由**：补充了 CLI 作为 ACP 服务器的接入方式、JSON-RPC 传输机制和编辑器自定义智能体注册配置样例。

---

ACP 服务器（agy acp）

适用于：Antigravity CLI

在编辑器中将 Antigravity CLI 用作编码智能体。`agy acp` 命令启动一个 [Agent Client Protocol](https://agentclientprotocol.com)（ACP）服务器，使支持 ACP 的编辑器（如 JetBrains IDE、Android Studio 和 Zed）可以在自身的聊天面板中运行该智能体。

```bash
agy acp [flags]
```

你的编辑器会将 `agy acp` 作为子进程启动，并通过 `stdin` 和 `stdout` 上的 JSON-RPC 与之通信。你不需要自己运行该命令。智能体、其工具、你的登录状态和你的设置都来自 Antigravity CLI，因此智能体在编辑器中的行为与在终端中相同。

使用 JetBrains IDE、Android Studio 还是 Zed？

你可以直接从 ACP Registry 安装 Antigravity，无需手动配置 CLI——参见 [IDE 扩展](https://antigravity.google/docs/ide/extensions)下的专用编辑器指南。

此视频演示展示了如何在 Zed 编辑器中配置 ACP：

## 快速开始

1.  [安装 Antigravity CLI](https://antigravity.google/docs/getting-started?tab=cli)，并确认你的版本包含 ACP：

    ```bash
    agy acp --help
    ```

2.  使用交互式 `agy` 会话登录一次（或为个人 Google 账号运行 `agy acp --login`）。`agy acp` 会复用缓存的凭据。

3.  在编辑器中将带参数 `acp` 的 `agy` 注册为自定义智能体。例如，在 Zed 的 `settings.json` 中：

    ```json
    {
      "agent_servers": {
        "Antigravity": {
          "type": "custom",
          "command": "agy",
          "args": ["acp"]
        }
      }
    }
    ```

4.  在编辑器的智能体面板中以 **Antigravity** 启动新线程。

各编辑器的设置步骤、权限、认证方式、标志和故障排除，请参阅完整指南：

[Agent Client Protocol (ACP)](https://antigravity.google/docs/ide/extensions/acp) 将 JetBrains IDE、Android Studio、Zed 和其他 ACP 客户端连接到 Antigravity CLI。

## 后续步骤

*   **[无头模式（Headless mode）](https://antigravity.google/docs/cli/headless)**：在脚本和 CI 中以非交互方式运行智能体。
*   **[权限](https://antigravity.google/docs/permissions?tab=cli)**：配置智能体在无需询问的情况下可以执行哪些操作。
*   **[钩子（Hooks）](https://antigravity.google/docs/hooks?tab=cli)**：在工具调用、模型调用和回合前后运行自定义脚本。
*   **[参考](https://antigravity.google/docs/cli/reference)**：完整的命令与标志参考。
