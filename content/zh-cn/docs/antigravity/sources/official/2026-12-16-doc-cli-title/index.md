---
title: "终端标题自定义"
linkTitle: "终端标题自定义"
date: 2026-12-16
originalTitle: "Terminal title customization"
sourceUrl: "https://antigravity.google/docs/cli/title/"
altUrls: ["https://antigravity.google/docs/cli/title.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 如何通过自定义 title 命令设置终端窗口标题，以便在窗口最小化或失焦时仍能查看 agent 进度。在 ~/.gemini/antigravity-cli/settings.json 中添加 title 配置块，把 command 指向自定义 shell 脚本（例如 ~/.gemini/antigravity-cli/title.sh）。每当 agent 状态变化时，CLI 用 sh -c（Windows 为 cmd /c）运行该命令，把与状态栏脚本相同的会话 JSON 状态（包含 cwd、conversation_id、agent_state、vcs 等字段）从 stdin 传入，并用 stdout 输出设置窗口标题；多行输出以空格连接，控制字符会被移除，但不解析 ANSI 颜色码。title 块支持 command、type（默认 "command"，唯一支持类型）、enabled（默认 true）三个属性，且必须写成对象而不能是布尔值。官方 GitHub 提供可自适应的 title.sh 示例脚本。

**保留理由**：给出 title 配置块的字段与默认值、状态 JSON 的来源与字段范围、脚本执行及输出处理的具体规则。

---

终端标题自定义

适用于：Antigravity CLI

配置动态窗口标题、映射自定义脚本配置，并格式化 JSON 状态输出，以自定义终端标题栏。

注意

要在 TUI 中打开或关闭自定义标题，请参见 **[窗口标题命令](https://antigravity.google/docs/cli/commands/title)**。

## 概述

配置 `title` 命令后，CLI 会根据该命令的输出设置终端窗口标题，这样即使终端窗口最小化或未获得焦点，你也能跟踪智能体的进度。未配置 `title` 命令时，CLI 不会更改窗口标题。

## 自定义标题脚本

要自定义窗口标题格式，你可以将活跃的 TUI 状态详情路由到自定义 shell 脚本。

### 配置

在 `~/.gemini/antigravity-cli/settings.json` 文件中添加 `title` 配置块：

```json
{
    "title": {
        "type": "command",
        "command": "~/.gemini/antigravity-cli/title.sh"
    }
}
```

每当智能体状态变化时，CLI 会使用 `sh -c`（Windows 上为 `cmd /c`）运行你的命令，将会话状态以 JSON 形式通过管道传入其 `stdin`，并根据命令打印到 `stdout` 的内容设置终端窗口标题。如果命令打印多行，CLI 会用空格将它们连接起来。CLI 会移除控制字符（包括制表符和转义字符），但不会解释 ANSI 颜色码，因此请打印单行纯文本。

`title` 块接受以下属性：

*   **`command`**（字符串）：打印窗口标题的 shell 命令。
*   **`type`**（字符串，默认 `"command"`）：可选。`"command"` 是唯一受支持的类型。
*   **`enabled`**（布尔值，默认 `true`）：设为 `false` 可停止更新标题。命令会保留在 `settings.json` 中。

将 `title` 设为对象，而不是 `true` 或 `false`。CLI 会把布尔值当作没有 `command` 的对象读取，因此不会运行任何脚本。

### JSON 状态载荷 schema

JSON 状态载荷与发送给自定义状态栏脚本的载荷相同。它包含表示 `cwd`、`conversation_id`、`agent_state`、`vcs` 详情等内容的详细属性。完整属性列表请参见 **[状态栏 schema](https://antigravity.google/docs/cli/statusline#available-json-fields)**。

### 示例脚本

你可以从官方 [GitHub 上的 title.sh 示例](https://github.com/google-antigravity/antigravity-cli/blob/main/examples/title/title.sh)下载一个完整、可自适应布局的脚本。该脚本会将标题设为智能体状态（附带匹配的 emoji），后跟工作区文件夹名称。

将脚本保存到 `~/.gemini/antigravity-cli/title.sh` 并使其可执行：

```bash
chmod +x ~/.gemini/antigravity-cli/title.sh
```

## 另请参见

浏览以下指南以自定义其他 CLI 元素：

*   **[窗口标题命令](https://antigravity.google/docs/cli/commands/title)**：打开或关闭你的自定义标题。
*   **[状态栏自定义](https://antigravity.google/docs/cli/statusline)**：自定义动态 TUI 状态栏。
*   **[设置、渲染与键位绑定](https://antigravity.google/docs/settings?tab=cli)**：自定义键盘快捷键和缓冲区，并查看每个 `title` 属性。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：斜杠命令、键位绑定和配置键的快速参考。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：管理安全的目录权限。
