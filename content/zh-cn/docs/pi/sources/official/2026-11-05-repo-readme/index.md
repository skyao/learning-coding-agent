---
title: "Pi 仓库 README"
linkTitle: "仓库 README"
date: 2026-11-05
originalTitle: "Pi"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/README.md"
altUrls: ["https://github.com/badlogic/pi-mono"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 开放与价格]
products: [pi]
updatedAt: "提交 e456b5e5da（2026-12-09）"
dateNote: "README 不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 e456b5e5da）：新增「Forks and the Google AI Ultra plan sign-in」小节，说明 Google AI Ultra 套餐登录使用的 Google OAuth 客户端仅获批给 pi，fork 或基于 Pi 包构建的应用须自行注册并替换，`@earendil-works/pi-ai` 不自带客户端；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 monorepo 根目录 README.md（旧仓库 badlogic/pi-mono 已重定向到 earendil-works/pi）。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本；徽章图片保留原地址。原文存为 original.md。已翻译。

**内容摘要**：仓库 README 把 Pi 定义为「极简、可扩展、可据个人需求定制的 agent harness」，默认不带子智能体（sub-agents）和计划模式（plan mode），主张通过扩展、skills、提示词模板、主题和 Pi 包来定制；使用方式包括交互、print/JSON、RPC 和 SDK。安装用 `curl -fsSL https://pi.dev/install.sh | sh` 或 `npm install -g --ignore-scripts @earendil-works/pi-coding-agent`，要求 Node.js 22.19 或更新版本，也可用 Nix（`nix run github:earendil-works/pi/stable`）。monorepo 包含 chord、pi-telemetry、pi-ai、pi-durable、pi-agent-core、pi-coding-agent、pi-tui 七个包；Pi 不内置权限系统，默认以启动它的用户权限运行，需要隔离时给出 Gondolin 扩展、Docker、OpenShell 三种容器化模式。README 还列出供应链加固措施（直接依赖固定精确版本、`.npmrc` 中 `min-release-age=2` 等）、新贡献者的 issue/PR 默认自动关闭、鼓励分享开源编程会话（`pi-share-hf`），许可证为 MIT。新版新增一节说明 Google AI Ultra 套餐登录使用的 Google OAuth 客户端仅获批给 pi（`PI_GOOGLE_AI_ULTRA_CLIENT`），fork 或基于 Pi 包构建的应用须注册并替换自己的 Google OAuth 客户端，`@earendil-works/pi-ai` 不自带客户端。

**保留理由**：官方对 Pi 定位、仓库包结构、权限边界和供应链策略的集中表述，可作为这些说法的出处。

---

<p align="center">
  <a href="https://pi.dev">
    <img alt="pi 标志" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square" /></a>
</p>

> 来自新贡献者的新 issue 和 PR 默认会被自动关闭。维护者每天审查自动关闭的 issue。见 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)。

Pi

Pi 是一个极简、可扩展的 agent harness，你可以把它改造成你自己的样子。

让 Pi 适应你的工作流，而不是反过来。用[扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)、[技能（skill）](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)、[提示词模板](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md)和[主题](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/themes.md)定制 Pi。把它们打包为 [Pi 包](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md)，通过 npm 或 git 分享。

Pi 附带强大的默认配置，但跳过子智能体（sub-agents）和计划模式（plan mode）等功能。让 Pi 构建你想要的功能，或者安装一个按你的方式实现的包。

以[交互方式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/usage.md)使用 Pi，在[打印或 JSON 模式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md)中自动化它，通过 [RPC](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc.md) 控制它，或者用 [Pi TypeScript SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md) 构建应用。真实世界的集成示例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 快速开始

安装命令行界面：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Windows 上：

```shell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装程序固定所有依赖，并通过 `pi update` 更新 Pi。或者，直接用 npm 安装，它不固定传递依赖：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Pi 需要 Node.js 22.19 或更新版本。macOS、Linux 和 Windows 安装程序可以在需要时安装它。正常 npm 安装不需要依赖生命周期脚本。

在你希望 Pi 工作的目录中启动 Pi：

```bash
cd /path/to/project
pi
```

要使用内置 AI 提供方，在 Pi 内运行 `/login` 连接订阅或 API key。然后给 Pi 分配一个任务。

完整设置和使用说明见[文档](https://pi.dev/docs/latest)，或[访问 pi.dev](https://pi.dev)观看演示。

## 用 Nix 运行

```bash
nix run github:earendil-works/pi/stable
```

`stable` 指向最新发布版本。用 `nix profile add github:earendil-works/pi/stable` 安装，用 `nix profile upgrade pi` 更新。使用发布标签如 `github:earendil-works/pi/v1.0.0` 固定版本，或使用 `github:earendil-works/pi` 获取 `main` 上未发布的更改。Nix 从源码构建 Pi。

支持 Linux 和 macOS 上的 ARM64 和 x86-64。用 `nix build .` 或 `nix run .` 构建或运行你的检出。

Nix 构建是离线的，因此内置模型数据来自固定在 `nix/model-catalog.json` 中的 pi.dev 模型目录修订版。运行时，Pi 仍然照常叠加来自 pi.dev 的更新目录数据。当固定版本不再匹配检出时（例如添加了提供方或其获得新的模型类型之后），Nix 工作流会在 `main` 上替换该固定值。手动刷新：

```bash
npm run update:model-catalog-pin
```

## 包

这个 monorepo 包含 Pi CLI 及其支撑库。

| 包 | 描述 |
|---------|-------------|
| **[@earendil-works/chord](https://github.com/earendil-works/pi/tree/main/packages/chord)** | 跨进程的应用对象运行时：契约、文档、存储、链接、支持热重载的插件、HTTP、worker、Web 和终端客户端 |
| **[@earendil-works/pi-telemetry](https://github.com/earendil-works/pi/tree/main/packages/telemetry)** | 供应商中立的遥测契约、参考适配器、一致性测试和带类型的 schema |
| **[@earendil-works/pi-ai](https://github.com/earendil-works/pi/tree/main/packages/ai)** | 统一的多提供方 LLM API（OpenAI、Anthropic、Google 等） |
| **[@earendil-works/pi-durable](https://github.com/earendil-works/pi/tree/main/packages/durable)** | 持久化的对话、任务和文档运行时 |
| **[@earendil-works/pi-agent-core](https://github.com/earendil-works/pi/tree/main/packages/agent)** | 支持工具调用和状态管理的 agent 运行时 |
| **[@earendil-works/pi-coding-agent](https://github.com/earendil-works/pi/tree/main/packages/coding-agent)** | 交互式编程智能体 CLI |
| **[@earendil-works/pi-tui](https://github.com/earendil-works/pi/tree/main/packages/tui)** | 带差分渲染的终端 UI 库 |

Slack/聊天自动化和工作流见 [earendil-works/pi-chat](https://github.com/earendil-works/pi-chat)。

## 权限与容器化

Pi 不包含用于限制文件系统、进程、网络或凭据访问的内置权限系统。默认情况下，它以启动它的用户和进程的权限运行。

如果需要更强的边界，请把 Pi 放入容器或沙箱。见 [packages/coding-agent/docs/containerization.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md) 了解三种模式：

- **Gondolin 扩展**：把 `pi` 和提供方认证留在主机上，同时把内置工具和 `!` 命令路由到本地 Linux 微型虚拟机中。
- **普通 Docker**：在本地容器中运行整个 `pi` 进程，以实现简单隔离。
- **OpenShell**：在策略控制的沙箱中运行整个 `pi` 进程。

## 贡献

贡献指南见 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)，项目特定规则（面向人类和 agent）见 [AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md)。Pi 的更长期计划也可在 [RFC](https://rfc.earendil.com/keyword/pi) 中找到。

## 开发

```bash
npm install --ignore-scripts  # Install all dependencies without running lifecycle scripts
npm run build         # Refresh model data, then build all packages
npm run build:offline # Rebuild using existing model data without network access
npm run check         # Lint, format, and type check
./test.sh            # Run tests (skips LLM-dependent tests without API keys)
./pi-test.sh         # Run pi from sources (can be run from any directory)
```

### 在 monorepo 之外使用本地包

将所有公共包构建为一组连贯的本地 artifact：

```bash
npm run pack:packages -- --out .artifacts/pi-packages
```

这会在构建 `pi-ai` 之前刷新模型数据。当模型数据已经准备好时，为避免网络访问，传入 `--offline-model-data`。

然后配置一个外部项目来使用一个包，并从同一组 artifact 解析其所有 Pi 依赖。默认使用 npm：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-durable \
  --package @earendil-works/pi-agent-core
cd ../my-project
npm install --ignore-scripts
```

对于 pnpm 项目，把 `--consumer` 指向工作区根：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-agent-core \
  --package-manager pnpm
cd ../my-project
pnpm install --ignore-scripts
```

对每个直接依赖重复 `--package`。该命令会用内容寻址的本地 `file:` 引用更新使用方的 `package.json`。它会把传递依赖的覆盖写入 npm 的 `package.json` 或 pnpm 的 `pnpm-workspace.yaml`。在安装或更新使用方期间，请保持 artifact 目录可用。更改 Pi 源码后重新运行这两个命令。

## 从发布源码构建独立二进制文件

GitHub release 包含一个带版本的源码归档，由该版本的 `SHA256SUMS` 文件覆盖。解压它并运行用于官方独立二进制文件的同一构建脚本：

```bash
VERSION="<release-version>"
tar -xzf "pi-${VERSION}-source.tar.gz"
cd "pi-${VERSION}"
./scripts/build-binaries.sh --offline-model-data --platform linux-x64 --out "$PWD/out"
```

归档包含发布模型数据和原生预构建产物。`--offline-model-data` 使用这些模型数据而不刷新提供方目录。脚本安装依赖并构建可执行文件及其运行时资源；如果依赖已经提供，传入 `--skip-install`。

## 供应链加固

我们把 npm 依赖变更视为经过审查的代码变更。

- 直接外部依赖固定为精确版本。内部工作区包保持版本范围。
- `.npmrc` 设置 `save-exact=true` 和 `min-release-age=2`，以避免 npm 解析期间使用当天发布的依赖。
- `package-lock.json` 是依赖的权威依据。除非设置 `PI_ALLOW_LOCKFILE_CHANGE=1`，否则 pre-commit 会阻止意外的锁文件提交。
- `npm run check` 验证固定的直接依赖、原生 TypeScript 导入兼容性，以及生成的 coding-agent 安装锁文件。
- pi.dev 安装程序从 `packages/coding-agent/install-lock/`（由根锁文件生成）安装，以固定传递依赖。npm 包不固定传递依赖。
- 本地发布冒烟测试和 npm 发布使用同一个 tarball 打包器；npm 发布经过验证的 tarball，而不是重新打包工作区目录。
- 本地发布安装、文档中的 npm 安装和 `pi update --self` 在支持处使用 `--ignore-scripts`。
- CI 使用 `npm ci --ignore-scripts` 安装，并有一个定时 GitHub 工作流运行 `npm audit --omit=dev` 以及 `npm audit signatures --omit=dev`。
- 安装锁文件生成对依赖生命周期脚本有显式允许列表；新的生命周期脚本依赖会通过不了检查，直到经过审查。

## 分享你的开源编程智能体会话

如果你使用 Pi 或其他编程智能体做开源工作，请分享你的会话。

公开的开源会话数据有助于用真实世界的任务、工具使用、失败和修复来改进编程智能体，而不是玩具基准测试。

完整解释见 [X 上的这篇文章](https://x.com/badlogicgames/status/2037811643774652911)。

要发布会话，使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)。设置说明阅读其 README.md。你只需要一个 Hugging Face 账户、Hugging Face CLI 和 `pi-share-hf`。

你也可以观看[这个视频](https://x.com/badlogicgames/status/2041151967695634619)，其中我展示了如何发布我的 `pi-mono` 会话。

我定期在这里发布我自己的 `pi-mono` 工作会话：

- [Hugging Face 上的 badlogicgames/pi-mono](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 许可证

MIT

### fork 与 Google AI Ultra 套餐登录

pi 的 Google AI Ultra 套餐登录使用一个 Google 仅批准给 pi 使用的 Google OAuth 客户端（`PI_GOOGLE_AI_ULTRA_CLIENT`，位于 [`packages/coding-agent/src/core/client-identity.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/client-identity.ts)）。fork 和基于 Pi 包构建的其他应用必须注册自己的 Google OAuth 客户端并替换 pi 的客户端。`@earendil-works/pi-ai` 不自带客户端；见 [`packages/ai/README.md`](https://github.com/earendil-works/pi/blob/main/packages/ai/README.md#oauth-providers) 中的「OAuth Providers（OAuth 提供方）」。

<p align="center">
  <a href="https://pi.dev">pi.dev</a> 域名由
  <br /><br />
  <a href="https://exe.dev"><img src="packages/coding-agent/docs/images/exy.png" alt="Exy 吉祥物" width="48" /><br />exe.dev</a> 慷慨捐赠
</p>
