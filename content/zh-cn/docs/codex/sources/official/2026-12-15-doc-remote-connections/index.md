---
title: "Codex 文档：远程连接"
linkTitle: "远程连接"
date: 2026-12-15
originalTitle: "Remote connections"
sourceUrl: "https://learn.chatgpt.com/docs/remote-connections"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 产品形态, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文含 WorkflowSteps 组件、锚点 HTML 和 Illustration 文字行，按抽取结果保留；未配图。待翻译。

**内容摘要**：Remote connections 让用户访问在另一台设备或机器上运行的工作：在 iOS 的 ChatGPT 移动 app 中打开 Codex，可与已连接的 Mac 或 Windows 设备上的 ChatGPT 或 Codex 对话协作，若移动 app 仍显示 Remote 则打开 Remote；也可从另一台支持远程控制的 ChatGPT 桌面 app 设备继续工作，或把 app 连接到 SSH 主机上的项目。移动访问要求主机运行 macOS 或 Windows 版 ChatGPT 桌面 app 并保持唤醒、在线、登录同一账号和工作区，工作区管理员可能需要启用 Remote Control access；设置时由桌面 app 生成二维码与手机配对，每个手机或受支持的桌面 app 设备都需与要控制的每个主机配对。原文写明自 June 8, 2026 起使用过的现有连接保持配对，未在该日期后使用过的连接需更新两端 app 并重新配对。连接的主机提供仓库文件、shell 命令执行、MCP 服务器、skills、浏览器访问和 Computer Use 等，电话端发送提示、批准和后续消息，sandbox 设置、安全控制和操作审批仍适用于已连接的会话。桌面 app 还可连接 SSH 主机项目并在远程文件系统和 shell 上运行对话，支持在本地与远程主机之间 Hand off 对话及其 Git 状态到 worktree；原文提示不要将 app-server transports 直接暴露在共享或公共网络，跨网络访问应使用 VPN 或 mesh networking 工具。

**保留理由**：该页是 Codex 远程连接官方文档，涵盖移动端配对、主机要求、SSH 主机接入、跨主机 handoff、认证网络暴露限制和故障排查，是远程运行环境形态的一手资料。
