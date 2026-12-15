---
title: "CLI /resume 命令：恢复、管理与导入历史会话"
linkTitle: "/resume 命令"
date: 2026-12-15
originalTitle: "Resume command (/resume)"
sourceUrl: "https://antigravity.google/docs/cli/commands/resume/"
altUrls: ["https://antigravity.google/docs/cli/commands/resume.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/resume` 命令（别名 `/switch`、`/conversation`）打开会话选择器，按最近时间列出历史会话，可按标题、首条提示词或会话 ID 搜索。选择器支持按 F2 重命名、按 F4 删除、按 Ctrl + F 在平铺的 Conversation View 与按工作区聚合的 Grouped View 间切换，分组默认值可在 `/config` 或 `~/.gemini/antigravity-cli/settings.json` 的 `pickerGrouping` 中设置。按 Tab 切到 Other 标签可导入 Antigravity App 中开始的桌面会话，确认后 CLI 会把历史、上下文和工具轨迹克隆到终端会话。命令行可用 `agy -c`/`--continue` 恢复当前工作区最近会话，或用 `agy --conversation <conversation-id>` 指定会话；`-c` 通过 `~/.gemini/antigravity-cli/cache/last_conversations.json` 按工作区绝对路径查找最近会话 ID，并在加载前向后端确认会话仍存在。

**保留理由**：给出会话选择器的完整交互操作、桌面会话导入流程，以及 `-c` 恢复最近会话的缓存文件位置与解析步骤。

---

恢复命令（/resume）

适用于：Antigravity CLI

浏览、搜索并恢复过去的对话线程，或从命令行立即找回上一次会话。

## 概述

Antigravity CLI 让你可以维护多个进行中的开发线程。`/resume` 命令打开交互式对话选择器 TUI 面板以浏览和加载历史记录。你也可以使用命令行 flags 直接从宿主终端恢复会话。

* * *

## 交互式对话选择器

要在 TUI 内打开对话选择器，请按以下步骤操作：

1.  在提示词框中输入 `/resume`（或别名 `/switch`、`/conversation`）。
2.  按 Enter。

```text
/resume
```

你也可以不打开选择器，直接通过传入其对话 ID（或任意唯一前缀，例如状态行中显示的短 ID）从提示词跳转到特定线程：

```text
/resume a1b2c3d4
```

如果没有对话匹配该 ID——或者短前缀匹配到多个对话——CLI 会报告错误，而不是打开选择器。

### 导航和搜索对话

对话选择器显示按最近时间排序（最新在前）的过往对话列表。使用以下控件与列表交互：

*   **搜索**：开始输入会立即按标题、第一条提示词的首行或对话 ID 过滤对话。
*   **导航**：使用 ↑/↓ 在过滤后的列表中滚动。
*   **翻页**：使用 ←/→ 在更早的历史块之间向后和向前翻页。
*   **切换分组**：按 Ctrl + F 在按时间排序的平面列表（**Conversation View**）与按工作区分组的对话（**Grouped View**）之间切换，直到你关闭选择器。
*   **展开或折叠分组**：在 **Grouped View** 中，按 Ctrl + E 展开或折叠光标下的工作区分组。
*   **选择**：高亮目标会话并按 Enter 加载它。
*   **退出**：按 Esc 清除搜索。如果搜索为空，Esc 会关闭选择器并返回提示词。

选择器底部的键盘提示会显示可用的按键：

![对话选择器的 CLI 标签页，列出五个过往对话，每个都带有步骤数和最后更新时间。光标位于第二个对话上，键盘提示显示 Navigate、Page、Select、Rename (F2)、Delete (F4)、Switch Tab 和 Go back or Clear search。](images/img-01-94fc0d.png)

### 按工作区分组对话

默认情况下，`/resume` 选择器显示单个平面列表，按从最近到最早排序（`none`）。当你的历史跨越多个工作区时，可以临时切换视图或更改默认布局：

*   **临时切换视图**：在选择器内按 Ctrl + F 在 **Grouped View** 与 **Conversation View** 之间切换，而不更改保存的配置。切换持续到你关闭选择器，下一次 `/resume` 会以你的默认视图打开。在 **Grouped View** 中，在分组标题或该分组中的任意对话上按 Ctrl + E 展开或折叠它。
*   **在设置面板中设置持久默认值**（`/config`）：运行 `/config`（或 `/settings`），选择 **Conversation Picker Grouping**，然后选择 `grouped`（按工作区分组）或 `none`（平面列表）。
*   **在配置文件中设置持久默认值**（`settings.json`）：在 `~/.gemini/antigravity-cli/settings.json` 中设置 `pickerGrouping`（全部配置选项参见 [CLI 设置](https://antigravity.google/docs/settings?tab=cli)）。

以下配置让每次打开 `/resume` 时默认按工作区分组：

```json
{
    "pickerGrouping": "grouped"
}
```

### 重命名对话

为了让历史记录井然有序，你可以直接在选择器内重命名对话：

1.  使用 ↑/↓ 高亮你要重命名的对话。
2.  按 F2。标题变为可编辑字段，预填当前标题。
3.  输入新名称并按 Enter 保存，或按 Esc 取消。

在以下示例中，第二个对话的标题被替换为 `Integration test setup`：

![在第二个对话上按下 F2 后的对话选择器。其标题是一个可编辑字段，现在显示 Integration test setup，文本光标位于末尾。](images/img-02-ad1e4e.png)

### 删除对话

要清理过时的线程，请按以下步骤操作：

1.  在列表中高亮目标对话。
2.  按 F4。标题旁会出现 `[Delete? (y/n)]` 确认提示。
3.  按 Enter（或 Y）确认删除，或按 Esc（或 N）取消。

例如，在最早的对话上按 F4 会显示此提示：

![在最后一个对话 API Route Discovery 上按下 F4 后的对话选择器，其标题旁显示 Delete? (y/n) 确认提示。](images/img-03-dd48f5.png)

### 从 Antigravity App 导入

你可以导入并恢复在 Antigravity App 中发起的活动线程：

1.  对话选择器打开时，按 Tab 从 **CLI** 标签页切换到 **Other** 标签页。
2.  高亮你要导入的桌面端对话。
3.  按 Enter。会出现确认提示 `[Import this conversation? (y/n)]`。
4.  按 Enter（或 Y）确认。CLI 会把历史、上下文和工具轨迹克隆到你的终端会话中。

**Other** 标签页列出你在 Antigravity App 中开始的对话：

![对话选择器的 Other 标签页，列出两个在 Antigravity App 中开始的对话。选中的对话 Free Plan API Rate Limit 显示 Import this conversation? (y/n) 提示。](images/img-04-a4dbd1.png)

* * *

## 命令行快捷方式

从宿主 shell 启动 `agy` 时，你可以绕过 TUI 选择器直接恢复会话。

### 快速恢复上一次会话（`-c` / `--continue`）

要立即恢复与活动工作区关联的最近一次对话，运行以下命令：

```bash
agy -c
```

_（替代写法：`agy --continue`）_

### 恢复特定会话（`--conversation`）

要按唯一 ID 直接加载特定对话，运行以下命令：

```bash
agy --conversation <conversation-id>
```

* * *

## 原理：会话缓存

当你使用 `-c` / `--continue` flag 时，CLI 使用一个以本地工作区为键的缓存来解析目标会话。

### 缓存文件

会话缓存文件具有以下属性：

*   **位置**：`~/.gemini/antigravity-cli/cache/last_conversations.json`
*   **格式**：一个 JSON map，将工作区绝对目录路径关联到其最近活跃的对话 ID：

    ```json
    {
        "/usr/local/google/home/username/Develop/my-project": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "/usr/local/google/home/username/Develop/another-repo": "f9e8d7c6-b5a4-3210-fedc-ba9876543210"
    }
    ```

### 解析流程

CLI 按以下顺序解析会话：

1.  **启动**：你在 `/path/to/workspace` 中运行 `agy -c`。
2.  **查找**：CLI 读取 `last_conversations.json` 并查找键 `/path/to/workspace`。
3.  **验证**：如果找到 ID，CLI 查询后端以验证该对话仍然存在。
4.  **加载**：加载合适的会话：
    *   如果验证通过，则加载该会话。
    *   如果对话已删除或键不存在，则为该工作区启动新会话。

* * *

## 另请参阅

浏览以下指南以了解更多关于管理会话和设置的内容：

*   **[管理对话](https://antigravity.google/docs/cli/conversations)**：了解工作区作用域、用 `/fork` 分叉，以及用 `agy conversations` 列出、清理或压缩已保存的对话。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和默认键绑定。
*   **[设置、渲染和键绑定](https://antigravity.google/docs/settings?tab=cli)**：配置渲染模式并自定义键盘快捷键。
