---
title: "sandbox.json 参考"
linkTitle: "sandbox.json"
date: 2026-12-13
originalTitle: "sandbox.json reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/sandbox"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：`sandbox.json` 配置沙箱行为：`~/.cursor/sandbox.json` 作用于本机所有 workspace，`<workspace>/.cursor/sandbox.json` 只作用于单个仓库且优先级更高，两文件合并后再叠加团队管理员策略与硬编码安全规则。顶层字段全部可选，`type` 默认 `"workspace_readwrite"`（另有只读与 `"insecure_none"`），`readBoundary` 默认 `"system"`，`networkPolicy.default` 默认 `"deny"`。网络允许与拒绝列表接受精确域名、通配符与 CIDR，deny 永远压过 allow，私有地址段与云元数据地址 `169.254.169.254` 默认拦截。合并顺序为 per-user < per-repo < team-admin < hardcoded，路径类取并集，限制性布尔值取 `true`；页面还列出始终写保护的路径与临时目录规则。

**保留理由**：这是权限模型里可审计的配置面：把文件读写边界、网络默认拒绝与多源策略合并规则写死成 schema，可用来对照其他 harness 的沙箱粒度与优先级设计。

---

sandbox.json 参考

> [!NOTE]
> 在另一个界面上
>
> 本页介绍 Agents Window。终端界面的对应内容见 [`config.toml` 的 `[sandbox]` 节](/build/settings/reference#sandbox-configtoml)。

用 `sandbox.json` 文件配置[沙箱](/build/agents-window/agent/security/run-modes#sandboxing)行为，以控制网络访问、文件系统路径等。

## 文件位置

把 `sandbox.json` 放在下列一个或两个位置：

| 位置 | 作用范围 | 优先级 |
| :------- | :---- | :------- |
| `~/.cursor/sandbox.json` | 所有工作区（每用户） | 较低 |
| `<workspace>/.cursor/sandbox.json` | 单个工作区（每仓库） | 较高 |

两个文件都是可选的。两者都存在时会被合并，每仓库的设置优先。企业团队管理员策略和 Grok Build 硬编码的安全规则再叠在上面，且不能被任一文件削弱。

Grok Build Nightly 改为从 `~/.cursor-nightly/sandbox.json` 读取每用户文件，而不是 `~/.cursor/sandbox.json`。旧版 CLI（`cursor-agent`）始终读取 `~/.cursor/sandbox.json`。每仓库的 `<workspace>/.cursor/sandbox.json` 在每个构建中都有效。对于 Grok Build 终端界面（`grok`），使用 [`config.toml` 的 `[sandbox]` 节](/build/settings/reference#sandbox-configtoml)。

## 顶层字段

所有字段都是可选的。缺少的字段使用下面列出的默认值。

| 字段 | 类型 | 默认值 | 说明 |
| :---- | :--- | :------ | :---------- |
| `type` | string | `"workspace_readwrite"` | 沙箱模式。`"workspace_readwrite"` 在工作区内给出读写权限。`"workspace_readonly"` 限制为只读。`"insecure_none"` 完全关闭沙箱。 |
| `additionalReadwritePaths` | `string[]` | `[]` | agent 可以读写的额外路径。仅在 `type` 为 `"workspace_readwrite"` 时适用。 |
| `additionalReadonlyPaths` | `string[]` | `[]` | agent 可以读取的额外路径。 |
| `readBoundary` | `"system"` \| `"workspace"` | `"system"` | [读取权限](/build/agents-window/agent/security/run-modes#read-access)模式。`"workspace"` 在 agent 读取工作区之外的文件前先询问，并限制沙箱化命令能读什么。需要 Grok Build 3.23 或更高版本。 |
| `additionalReadPaths` | `string[]` | `[]` | 读取允许清单中的路径和通配模式，即 agent 可以在工作区之外读取的内容。仅在 `readBoundary` 为 `"workspace"` 时适用。 |
| `disableTmpWrite` | `boolean` | `false` | 为 `true` 时，移除对 `/tmp` 和系统临时目录的默认写权限。 |
| `privateTmp` | `boolean` | `false` | 仅限 Linux。为 `true` 时，沙箱化命令内部的 `/tmp` 变为工作区自己的[临时文件夹](#temporary-files)。仅在 `readBoundary` 为 `"workspace"` 且 `disableTmpWrite` 关闭时适用。需要旧版 CLI（`cursor-agent`）v2026.11.17 或更高版本，或 Agents Window 中的 Grok Build 3.32 或更高版本（最早在 [Nightly 通道](/build/agents-window/account/update-access) 提供）。 |
| `enableSharedBuildCache` | `boolean` | `false` | 把构建工具缓存（npm、cargo、pip 等）重定向到共享的 tmpdir，使沙箱化与非沙箱化的命令共用同一批缓存。 |

## `networkPolicy` 对象

| 字段 | 类型 | 默认值 | 说明 |
| :---- | :--- | :------ | :---------- |
| `default` | `"allow"` \| `"deny"` | `"deny"` | 没有允许/拒绝规则匹配时的动作。 |
| `allow` | `string[]` | `[]` | 要允许的模式。支持精确域名、通配符和 CIDR 表示法。 |
| `deny` | `string[]` | `[]` | 要拒绝的模式。优先级最高；即使同一模式也出现在 `allow` 中，也始终拦截。 |

## 网络模式语法

`allow` 和 `deny` 数组接受三种模式格式：

| 格式 | 示例 | 匹配 |
| :----- | :------ | :------ |
| 精确域名 | `"registry.npmjs.org"` | 该确切主机 |
| 通配符 | `"*.example.com"` | `example.com` 的任意子域，包括 `example.com` 本身 |
| CIDR | `"10.0.0.0/8"` | 该范围内的任意 IP |

**关键规则：**

* 拒绝总是压过允许。如果某个主机同时匹配两个列表，它会被拦截。
* 私有/RFC 1918 地址（`10.x`、`172.16.x`、`192.168.x`、`127.x`）和云元数据端点（`169.254.169.254`）默认被拦截，以防止 SSRF。
* IPv6 私有地址（`::1`、`fe80::/10`、`fc00::/7`）也会被拦截。
* URL 路径被忽略；只按域名/IP 匹配。

## 策略如何合并

存在多个策略来源时，它们按优先级顺序合并：

```text
per-user  <  per-repo  <  team-admin  <  hardcoded
(lowest)                                (highest)
```

合并规则：

* **路径**（`additionalReadwritePaths`、`additionalReadonlyPaths`）：在所有来源之间取并集。
* **`readBoundary`**：每仓库替换每用户。团队管理员的 `"workspace"` 策略对所有人生效。
* **`additionalReadPaths`**：每仓库替换每用户，然后加上团队管理员的读取允许清单。如果管理员关闭用户扩展，则只应用管理员列表。
* **网络允许列表**：取并集，除非存在团队管理员允许清单（它会替换并集）。
* **网络拒绝列表**：始终取并集。
* **`networkPolicy.default`**：`"deny"` 压过 `"allow"`。
* **限制性布尔值**（`disableTmpWrite`、`networkPolicyStrict`）：`true` 优先。
* **`privateTmp`**：每仓库替换每用户。

## 受保护路径

某些路径始终写保护，无论你的 `sandbox.json` 如何配置：

* `.cursor/*.json`、`.cursor/**/*.json`、`.cursor/.workspace-trusted`
* `.claude/*.json`、`.claude/**/*.json`
* `.vscode/**`
* `.code-workspace`
* `.git/hooks/**`、`.git/config`、`.git/info/attributes`
* `.cursorignore`

下列 `.cursor` 子目录**可以**写入：`rules/`、`commands/`、`worktrees/`、`skills/`、`agents/`。

当 `readBoundary` 为 `"system"` 时，SSL 证书路径和 `~/.ssh` 始终可读。用 `"workspace"` 时，沙箱化命令仍可读取证书存储，但从 `~/.ssh` 中只能读取 `~/.ssh/known_hosts`。

## 临时文件

当 `readBoundary` 设为 `"workspace"` 且 `disableTmpWrite` 关闭时，Grok Build 把每个工作区的临时文件保存在名为 `cursor-sandbox-<workspace>` 的临时文件夹中。默认的 `"system"` 边界没有临时文件夹，Windows 也没有。`<workspace>` 是工作区的绝对路径，其中每一段非字母数字字符都替换为 `-`，并去掉开头和结尾的连字符，因此 `/home/me/repo` 得到 `cursor-sandbox-home-me-repo`。

该临时文件夹位于 `$TMPDIR` 中，`TMPDIR` 未设置时位于 `/tmp`。在沙箱化命令内部，`$TMPDIR` 指向它的 `tmp/` 子文件夹。打开 `privateTmp` 后，沙箱化命令会在 `/tmp` 看到同一个 `tmp/` 文件夹。

在工作区边界下，为了让临时文件不落在较小的 `/tmp` 上，可以在启动 Grok Build 或旧版 CLI（`cursor-agent`）的 shell 中把 `TMPDIR` 设为较大磁盘上的文件夹。设 `TMPDIR=/data/tmp` 时，沙箱化命令使用 `/data/tmp/cursor-sandbox-<workspace>/tmp`。

* **所有权（Ownership）。** 该临时文件夹及其 `tmp/` 子文件夹必须是真实文件夹、由你拥有，并且组或其他用户不可写。否则 Grok Build 不使用临时文件夹：`privateTmp` 不生效，`$TMPDIR` 也不重定向。`TMPDIR` 文件夹本身可以共享，例如用 `1777` 模式。
* **位置（Location）。** 让 `TMPDIR` 保持未设置、设为 `/tmp`，或放在 `/tmp` 之外。当 `TMPDIR` 是 `/tmp` 内的任意文件夹时，例如 `/tmp/me` 或 `/tmp/user/1000`，Grok Build 会跳过 `privateTmp`，每条命令都会打印 `sandbox: privateTmp not applied: the scratch dir of this sandbox is under /tmp but not directly in it`。此时在 `readBoundary: "workspace"` 下对 `/tmp` 的写入会失败，而 `$TMPDIR` 仍然可用。
* **其他跳过条件。** 当工作区、某个 `additionalReadwritePaths` 条目，或链接 Git worktree 的主仓库是 `/tmp`、包含 `/tmp` 或位于 `/tmp` 内时，Grok Build 也会跳过 `privateTmp`，并向 stderr 打印 `sandbox: privateTmp not applied: <reason>`。
* **`/tmp` 下被隐藏的路径。** `privateTmp` 打开期间，宿主机 `/tmp` 内的 `additionalReadPaths` 和 `additionalReadonlyPaths` 条目对沙箱化命令隐藏。
* **工作区之内。** 位于工作区内的 `TMPDIR` 可用，但该临时文件夹会出现在 `git status` 中。把它加进 `.gitignore`。

## 环境变量

除上述配置外，Grok Build 还会向沙箱化的子进程注入环境变量，包括 `CURSOR_SANDBOX`、`CURSOR_ORIG_UID` 和 `CURSOR_ORIG_GID`。完整列表与用法见[运行模式：环境变量](/build/agents-window/agent/security/run-modes#environment-variables)。

## 示例

### 允许特定域名

```json
{
  "networkPolicy": {
    "default": "deny",
    "allow": [
      "registry.npmjs.org",
      "pypi.org",
      "*.githubusercontent.com"
    ]
  }
}
```

网络流量默认被拒绝。只有列出的域名可达。

### 允许所有网络

```json
{
  "networkPolicy": {
    "default": "allow"
  }
}
```

沙箱内允许所有出站网络流量。

### 全栈 Web 项目

一个项目，agent 需要安装软件包、拉取容器镜像、访问本地网络上的数据库，并读取一个共享的 design-tokens 仓库：

```json
{
  "networkPolicy": {
    "default": "deny",
    "allow": [
      "registry.npmjs.org",
      "registry.yarnpkg.com",
      "pypi.org",
      "files.pythonhosted.org",
      "*.docker.io",
      "ghcr.io",
      "*.googleapis.com"
    ],
    "deny": [
      "*.internal.corp.example.com"
    ]
  },
  "additionalReadwritePaths": [
    "/home/me/.docker"
  ],
  "additionalReadonlyPaths": [
    "/opt/shared/design-tokens"
  ],
  "enableSharedBuildCache": true
}
```

这份配置让 agent 可以：

* 安装 npm/pip 软件包并拉取 Docker 镜像。
* 访问 Google Cloud API。
* 阻止访问企业内部服务。
* 写入 `~/.docker` 以进行容器操作。
* 读取（但不修改）共享的 design-tokens 目录。
* 在沙箱化与非沙箱化运行之间共享 npm/pip/cargo 缓存。
