---
title: "忽略文件（.cursorignore）"
linkTitle: "忽略文件"
date: 2026-12-15
originalTitle: "Ignore file"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/ignore-file"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`.cursorignore` 用 `.gitignore` 语法控制 Grok Build 可访问的文件与目录，会阻止 Agent、Tab 以及 `@` mention 引用读取其中内容，但无法阻止 Agent 使用的终端和 MCP server 工具访问这些代码。语法支持 `*`、`**`、`?`、`!` 取反和 `#` 注释；可在 Grok Build Settings > Indexing > Ignore Files 启用 Hierarchical .cursorignore 搜索父目录，也可在用户设置中配置默认留空的全局忽略列表。Grok Build 自动忽略 `.gitignore` 和内置默认列表（包括各类 lock 文件、`.env*`、文档/媒体/压缩包、`.venv/`、`node_modules/`、缓存目录等），可用 `!` 覆盖；若父目录被 `*` 排除，不能重新包含嵌套文件，需显式排除嵌套目录。这些文件属于 Agents Window 功能，Terminal UI 不读取。

**保留理由**：列出 ignore 语法、层级与全局设置、内置默认忽略范围、取反限制，以及 Terminal UI 不读取该文件的差异。

---

忽略文件

> [!NOTE]
> 在另一个界面
>
> `.cursorignore` 和 `.cursorindexingignore` 是 Agents Window 的功能。Terminal UI 没有对应功能，也不读取这两个文件；它读取的设置见 [Terminal UI 设置参考](https://docs.grok.com/build/settings/reference)。

Grok Build 会读取你项目的代码库来支撑其功能。使用根目录下的 `.cursorignore` 文件控制哪些目录和文件可被 Grok Build 访问。

Grok Build 会阻止访问 `.cursorignore` 中列出的文件，范围包括：

* [Agent](https://docs.grok.com/build/agents-window/agent/overview) 和 Tab 可访问的代码
* 通过 [@ mention 引用](https://docs.grok.com/build/agents-window/agent/prompting)可访问的代码

> [!WARNING]
>
> Agent 使用的终端和 MCP server 工具无法阻止访问受 `.cursorignore` 管辖的代码

## 为什么要忽略文件？

**安全**：限制对 API 密钥、凭据和机密的访问。虽然 Grok Build 会阻止被忽略的文件，但由于 LLM 的不可预测性，不能保证完全保护。

**性能**：在大型代码库或 monorepo 中，排除不相关部分可获得更准确的文件发现。

## 配置 `.cursorignore`

在根目录下使用 `.gitignore` 语法创建一个 `.cursorignore` 文件。

### 模式语法

* `*` 匹配除 `/` 外的任意字符
* `**` 匹配包括 `/` 在内的任意字符
* `?` 匹配单个字符
* `!` 取反一个模式（取消忽略之前被忽略的路径）
* 以 `#` 开头的行是注释
* 行尾空格会被忽略，除非用 `\` 转义

### 模式示例

```bash
config.json      # Specific file
dist/           # Directory
*.log           # File extension
**/logs         # Nested directories
!app/           # Exclude from ignore (negate)
```

### 层级忽略

启用 **Grok Build Settings > Indexing > Ignore Files > Hierarchical .cursorignore** 以在父目录中搜索 `.cursorignore` 文件。

## 全局忽略文件

在用户设置中为所有项目设置忽略模式，无需逐项目配置即可排除敏感文件。全局忽略列表默认为空。

可添加的常见模式：

* 环境文件：`**/.env`、`**/.env.*`
* 凭据：`**/credentials.json`、`**/secrets.json`
* 密钥：`**/*.key`、`**/*.pem`、`**/id_rsa`

## 默认忽略的文件

Grok Build 会自动忽略 `.gitignore` 中的文件以及下面的默认忽略列表。可在 `.cursorignore` 中用 `!` 前缀覆盖。

**默认忽略列表**

除 `.gitignore` 和 `.cursorignore` 中的文件外，以下文件也会被忽略：

```bash
package-lock.json
pnpm-lock.yaml
yarn.lock
composer.lock
Gemfile.lock
bun.lockb
.env*
.git/
.svn/
.hg/
*.lock
*.bak
*.tmp
*.bin
*.exe
*.dll
*.so
*.lockb
*.qwoff
*.isl
*.csv
*.pdf
*.doc
*.doc
*.xls
*.xlsx
*.ppt
*.pptx
*.odt
*.ods
*.odp
*.odg
*.odf
*.sxw
*.sxc
*.sxi
*.sxd
*.sdc
*.jpg
*.jpeg
*.png
*.gif
*.bmp
*.tif
*.mp3
*.wav
*.wma
*.ogg
*.flac
*.aac
*.mp4
*.mov
*.wmv
*.flv
*.avi
*.zip
*.tar
*.gz
*.7z
*.rar
*.tgz
*.dmg
*.iso
*.cue
*.mdf
*.mds
*.vcd
*.toast
*.img
*.apk
*.msi
*.cab
*.tar.gz
*.tar.xz
*.tar.bz2
*.tar.lzma
*.tar.Z
*.tar.sz
*.lzma
*.ttf
*.otf
*.pak
*.woff
*.woff2
*.eot
*.webp
*.vsix
*.rmeta
*.rlib
*.parquet
*.svg
.egg-info/
.venv/
node_modules/
__pycache__/
.next/
.nuxt/
.cache/
.sass-cache/
.gradle/
.DS_Store/
.ipynb_checkpoints/
.pytest_cache/
.mypy_cache/
.tox/
.git/
.hg/
.svn/
.bzr/
.lock-wscript/
.Python/
.jupyter/
.history/
.yarn/
.yarn-cache/
.eslintcache/
.parcel-cache/
.cache-loader/
.nyc_output/
.node_repl_history/
.pnp.js/
.pnp/
```

### 取反模式的限制

使用取反模式（以 `!` 为前缀）时，如果父目录被 `*` 排除，则无法重新包含其中的文件。

```bash
# Ignore all files in public folder
public/*

# This works, as the file exists at the top level
!public/index.html

# This doesn't work - cannot re-include files from nested directories
!public/assets/style.css
```

**变通方法**：显式排除嵌套目录：

```bash
public/assets/*
!public/assets/style.css # This file is now accessible
```

出于性能考虑，被排除的目录不会被遍历，因此针对其中包含文件的模式不会生效。
这与 `.gitignore` 对嵌套目录中取反模式的实现一致。更多细节见 [Git 官方关于 gitignore 模式的文档](https://git-scm.com/docs/gitignore)。

## 故障排查

用 `git check-ignore -v [file]` 测试模式。
