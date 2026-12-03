---
title: "Pi 文档：Pi 包"
linkTitle: "Pi 包"
date: 2026-10-29
originalTitle: "Pi Packages"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md"
altUrls: ["https://docs.pi.dev/latest/packages"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
updatedAt: "提交 bec1e0f5a4（2026-10-29）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/packages.md；文档站 docs.pi.dev/latest/packages 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：Pi 包（Pi Packages）把扩展、skills、提示词模板和主题作为一个整体安装与分发，来源可以是 npm、git、URL 或本地路径，用 `pi install`、`pi list`、`pi remove`、`pi update --extensions` 管理；个人安装写入 `~/.pi/agent/settings.json`，加 `--local` 写入 `.pi/settings.json`，项目级包只在项目信任（project trust）确认后才安装和加载。包既可用 `extensions/`、`skills/`、`prompts/`、`themes/` 约定目录，也可在 `package.json` 的 `pi` 键下声明清单；带 `pi-package` 关键字的 npm 包可进入 Pi 包画廊。文档还规定：Pi 提供的 `@earendil-works/pi-ai`、`pi-agent-core`、`pi-coding-agent`、`pi-tui` 和 `typebox` 应在 `peerDependencies` 中以 `"*"` 声明、不得放进 `dependencies`；设置里的对象形式可用 `[]`、`!pattern`、`+path`、`-path` 筛选包内资源；同一个包出现在个人和项目设置中时，项目条目通常替换个人条目，`autoload: false` 时则作为筛选增量。此外有包更新后显示 changelog（默认读 `CHANGELOG.md`，可用 `pi.changelogPath` 改路径或设为 `""` 关闭）的机制。

**保留理由**：已收资料中唯一系统说明「扩展机制」如何打包、分发、固定版本和做信任/依赖约束的一手文档，补足扩展文档对分发层的空白。

---

Pi 包（Pi Packages）

Pi 包把扩展、skills、提示词模板和主题作为一个整体安装与分发。当一项定制应当通过 npm 或 git 共享，或者多个资源应当放在一起时，就使用包。

包是一个普通目录或 npm 包。它可以暴露约定俗成的资源目录，在 `package.json` 的 `pi` 键下声明显式路径，并携带自己的运行时依赖。

## 安装与管理包

从 npm、git 或本地路径安装：

```bash
pi install npm:@example/pi-tools@1.0.0
pi install git:github.com/example/pi-tools@v1
pi install ./local-package
```

`pi list` 显示已配置的包。用 `pi remove <source>` 移除一个包，用 `pi update --extensions` 协调包的安装。所有包命令和选项见[命令行](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#package-commands)。

如果已配置的包在启动时安装失败，例如 npm 无法访问注册表，Pi 会给出警告，跳过该包的资源，并继续运行。Pi 会在下次启动或 `/reload` 时再次尝试安装。`pi install` 和 `pi update --extensions` 仍会报告失败并以非零状态退出。

个人安装写入 `~/.pi/agent/settings.json`。加上 `--local` 或 `-l` 可把包声明写入 `.pi/settings.json`。只有在项目信任（project trust）获得授权后，Pi 才会读取该文件中的声明。

项目级包只有在项目信任确定之后才会安装和加载。包可以执行扩展代码，也可以包含指示模型运行程序的 skills。安装第三方包之前请审查其源码。授予项目信任之前请审查项目的包声明。

用 `--extension` 或 `-e` 可以在一次调用中试用某个包，而不把它加入设置：

```bash
pi -e npm:@example/pi-tools
```

Pi 把 `-e` 包缓存在 `~/.pi/agent/tmp/extensions/` 下，并在每次启动和 `/reload` 时检查它们。当注册表有符合该规格的更新版本时，npm 包会被重新安装。固定到确切版本号（如 `@1.2.3`）的包不会被检查。git 包会被获取并重置到远程分支或 ref。如果 ref 是一个已经检出的提交哈希，则不会被获取。如果检查失败或处于离线模式，Pi 加载缓存副本。

## 选择来源

| 来源 | 示例 | 行为 |
|---|---|---|
| npm | `npm:@example/pi-tools@1.0.0` | 安装在 Pi 的 npm 目录下 |
| git | `git:github.com/example/pi-tools@v1` | 克隆并协调到选定的 ref |
| URL | `https://github.com/example/pi-tools` | 按 git 来源处理 |
| 本地 | `./pi-tools` | 从解析后的路径加载，不复制 |

带版本的 npm 规格会被固定。Git 标签和提交也会被固定；包更新会协调检出内容，但不会移动已配置的 ref。

相对本地路径从包含它们的设置文件所在位置解析。文件路径加载一个扩展。目录遵循正常的包发现规则。

## 创建包

最简单的包使用约定俗成的目录：

```text
my-pi-package/
├── package.json
├── extensions/
├── skills/
├── prompts/
└── themes/
```

没有 `pi` 清单时，Pi 从这些目录中发现 TypeScript 和 JavaScript 扩展、skills 目录、Markdown 提示词和 JSON 主题。

当资源放在别处或需要筛选时，使用显式清单：

```json
{
  "name": "my-pi-package",
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./src/extension.ts"],
    "skills": ["./resources/skills"],
    "prompts": ["./resources/prompts/*.md"],
    "themes": ["./resources/themes/*.json"]
  }
}
```

路径相对于包根目录。数组接受 glob 模式和排除项。当通过 glob 遍历无法发现以点开头或符号链接的资源根目录时，直接列出它们。

`pi-package` 关键字使 npm 包可被 [Pi 包画廊](https://pi.dev/packages)发现。可选的 `pi.image` 和 `pi.video` 字段会添加画廊预览。

## 显示 changelog

包更新之后，Pi 可以显示改了什么。在下一次全新启动时，Pi 读取包的 changelog，并在「Extension Updates」下显示比上次见到的版本更新的条目，方式与显示自己的 changelog 相同。Pi 第一次见到某个包时，只记录版本，不显示任何内容。

这适用于至少加载一个扩展的包。只提供 skills、提示词模板或主题的包不显示 changelog。

默认情况下，Pi 从包根目录读取 `CHANGELOG.md`。把 `pi.changelogPath` 指向包内的另一个文件，或把它设为 `""` 来停用 changelog：

```json
{
  "name": "my-pi-package",
  "version": "1.2.0",
  "pi": {
    "changelogPath": "./docs/CHANGELOG.md"
  }
}
```

使用与 Pi 的 changelog 相同格式的版本标题，例如 `## [1.2.0]` 或 `## 1.2.0 - 2026-01-01`。条目会与 `package.json` 中的 `version` 字段匹配，因此 git 包只有在该字段增大时才显示 changelog。`collapseChangelog` 设置会把这一节压缩为每个包一行，例如 `Updated my-pi-package to v1.2.0.`。与 Pi 自己的 changelog 不同，`/changelog` 不显示包的 changelog，因此详情请读包的 changelog 文件或仓库。

## 声明依赖

把扩展导入的运行时包放进 `dependencies`。Pi 在安装 npm 或 git 来源时会安装包的依赖。

Pi 向扩展和 skills 提供这些包：

- `@earendil-works/pi-ai`
- `@earendil-works/pi-agent-core`
- `@earendil-works/pi-coding-agent`
- `@earendil-works/pi-tui`
- `typebox`

把上面列出的宿主提供的包在 `peerDependencies` 中以 `"*"` 范围声明，并且不要打包它们。对于受管理的 npm 包，以及用 npm、pnpm 或 Bun 安装的 git 包，Pi 会抑制自动的 peer 安装。本地包不会被安装或修改，因此它们的依赖树仍由包作者负责。

不要把宿主提供的包列在 `dependencies` 中。一份物理副本可能绕过 Pi 在编译后的 ESM 中的扩展模块映射，并造成重复的类、注册表和初始化工作。Pi 检测到这种清单配置时会报告一条扩展警告。作为依赖使用的其他 Pi 包必须包含在发布的 tarball 中，并通过它们的 `node_modules` 资源路径引用。

已安装的包以各自独立的模块根加载。不要依赖两个包共享同一个依赖实例，也不要依赖一个包能解析另一个包未声明的依赖。

## 选择包的资源

设置里的对象形式会收窄从包中加载哪些资源：

```json
{
  "packages": [
    {
      "source": "npm:@example/pi-tools",
      "extensions": ["extensions/*.ts", "!extensions/legacy.ts"],
      "skills": [],
      "prompts": ["prompts/review.md"]
    }
  ]
}
```

对每一种资源类型：

- 省略该属性，加载包允许的一切。
- 用 `[]` 不加载该类型的任何资源。
- 用 `!pattern` 排除 glob 匹配项。
- 用 `+path` 包含一个确切允许的路径。
- 用 `-path` 排除一个确切的路径。

筛选器会缩小包清单的范围。它们不会暴露包本身未声明的资源。

运行 `pi config` 启用或停用已发现的资源和 Pi 的内置扩展。它从个人配置开始；按 Tab 切换作用域，或运行 `pi config --local` 从项目覆盖开始。

## 理解作用域与身份

同一个包可以同时出现在个人和项目设置中。项目条目通常会替换个人条目。设置 `autoload: false` 时，项目条目改为充当对个人包的筛选增量。

Pi 用包名识别 npm 包，用不含 ref 的仓库 URL 识别 git 包，用解析后的绝对路径识别本地包。这防止同一个包通过等价的声明被加载两次。

打包之前，用[扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)、[Skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)、[提示词模板](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md)、[主题](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/themes.md)分别设计每一种资源。
