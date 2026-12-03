---
title: "Pi 文档：在隔离环境中运行 Pi"
linkTitle: "隔离环境"
date: 2026-09-22
originalTitle: "Run Pi in an isolated environment"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md"
altUrls: ["https://docs.pi.dev/latest/containerization"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [运行环境, 安全]
products: [pi]
updatedAt: "提交 25cc5c7bf4（2026-09-22）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/containerization.md；文档站 docs.pi.dev/latest/containerization 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：官方文档列出 4 种隔离方式：plain Docker、Docker Sandboxes、OpenShell 和 Gondolin 扩展，并比较 Pi 运行位置、隔离范围和凭据处理。前三种把整个 Pi 进程（含内置工具、`!` 命令和扩展）放进隔离环境；Gondolin 是本地 Linux micro-VM，Pi 留在主机，仅把内置工具和 `!` 命令路由进 VM，且命令会继承主机环境变量，不能当作凭据边界。文档给出 Dockerfile（node:24-bookworm-slim）、`docker run`、`sbx`、`openshell` 等命令，并提醒挂载 `~/.pi/agent`、可写挂载、环境变量和网络都会暴露资源。Gondolin 需要 Node.js 23.6 以上与 QEMU。

**保留理由**：说明官方给出的隔离做法及各自的边界（含凭据暴露与扩展仍在主机运行的限制），可与"安全运行 Pi"文档配合。

---

在隔离环境中运行 Pi

使用隔离环境来限制生成的命令可以访问或影响的文件、凭据、进程和网络服务。

你可以隔离整个 Pi 进程，也可以把 Pi 留在主机上，只把选定的工具路由到隔离环境中。

## 选择隔离方式

| 方式 | Pi 运行位置 | 隔离的内容 | 凭据处理 | 最适合 |
|---|---|---|---|---|
| 普通 Docker | 容器 | Pi、内置工具、`!` 命令和扩展 | 凭据传入容器 | 直截了当的本地容器边界 |
| Docker Sandboxes | 托管沙箱 | Pi、内置工具、`!` 命令和扩展 | 提供方凭据留在主机上，由代理替换 | 不暴露真实提供方密钥的托管式本地隔离 |
| OpenShell | 本地或远程沙箱 | Pi、内置工具、`!` 命令和扩展 | 策略控制的凭据和推理路由 | 文件系统、进程、网络和凭据策略 |
| Gondolin 扩展 | 主机 | 内置工具和 `!` 命令 | 存储的 Pi 凭据留在主机上，但命令继承主机环境变量 | 在保留主机界面的同时，用本地 micro-VM 执行工具 |

隔离方式会改变扩展运行的位置。当整个 Pi 进程在隔离环境中运行时，它的扩展也在那里运行。当主机上的 Pi 通过 Gondolin 委派内置工具时，其他扩展工具仍运行在主机上，除非它们也把工作委派出去。

## 决定 Pi 可以访问什么

隔离的进程仍然可以影响你向它暴露的资源：

- 读写主机挂载会让 Pi 修改那些主机文件。
- 挂载 `~/.pi/agent` 会暴露你的 Pi 凭据、设置、扩展和会话。
- 传入容器的环境变量对容器内的进程可用。
- 网络访问可能让代码或工具输出离开该环境。
- 仅隔离工具不会约束主机上的 Pi 进程，也不会约束不使用隔离后端的扩展工具。

只暴露任务所需的工作文件夹、凭据和网络目标。当你不希望写入影响主机时，使用只读挂载，或者在环境内外复制文件。

## 在普通 Docker 中运行 Pi

普通 Docker 提供最简单的整进程容器边界。

### 构建镜像

创建 `Dockerfile.pi`：

```dockerfile
FROM node:24-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent

WORKDIR /workspace
ENTRYPOINT ["pi"]
```

在包含该文件的目录中构建它：

```bash
docker build -t pi-sandbox -f Dockerfile.pi .
```

### 启动 Pi

在你希望 Pi 访问的工作文件夹中运行：

```bash
docker run --rm -it \
  -e ANTHROPIC_API_KEY \
  -v "$PWD:/workspace" \
  -v pi-agent-home:/root/.pi/agent \
  pi-sandbox
```

把 `ANTHROPIC_API_KEY` 替换为你的提供方所需的凭据。名为 `pi-agent-home` 的卷在多次运行之间保留容器本地的设置、凭据和会话。

不要挂载主机的 `~/.pi/agent`，除非容器应当访问你主机上的 Pi 配置和凭据。

### 验证工作区

在 Pi 内部运行：

```text
!pwd
```

命令应当报告 `/workspace`。`/workspace` 下的更改会写入挂载的主机文件夹。如果这不可接受，请移除绑定挂载或改用只读挂载。

## 使用 Docker Sandboxes 运行 Pi

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) 在托管沙箱中运行整个 Pi 进程。它的代理可以把真实的提供方凭据留在主机上，并在请求离开沙箱时替换它。

在创建沙箱之前配置凭据。不要在沙箱内运行 `/login`，因为那会把真实凭据写进去。

### 使用 Claude Pro 或 Max token

在装有 Claude Code 的机器上用 `claude setup-token` 生成 token。如果已经配置了 `anthropic` secret，请先移除它，以免代理在 bearer token 旁再加一个 API-key 头：

```bash
sbx secret rm anthropic

sbx secret set-custom \
  --host api.anthropic.com \
  --env ANTHROPIC_OAUTH_TOKEN \
  --placeholder 'sk-ant-oat01-{rand}'
```

`sbx secret set-custom` 从标准输入读取真实 token。沙箱收到一个 OAuth 形式的占位符，代理只对发往所配置主机的请求替换它。

对于 Anthropic API key，请改用 `sbx secret set anthropic`。

### 启动 Pi

在你希望挂载的工作文件夹中运行：

```bash
sbx run --kit "docker.io/sbx/pi-kit:latest" pi
```

对于已存在的沙箱，用以下命令以非交互方式运行 Pi：

```bash
sbx exec <sandbox-name> -- pi -p "list the failing tests"
```

其他提供方、故障排除和镜像固定请见 [Pi kit 文档](https://github.com/docker/sbx-kits-contrib/tree/main/pi)。

## 使用 OpenShell 运行 Pi

[NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview) 提供本地或远程沙箱，带有文件系统、进程、网络、凭据和推理策略。

### 选择网关

每个沙箱都需要一个活动的网关：

```bash
openshell gateway add <gateway-url> --name <name>
openshell gateway select <name>
```

### 创建沙箱

```bash
openshell sandbox create --name pi-sandbox --from pi -- pi
```

Pi、它的内置工具、`!` 命令和扩展工具都在 OpenShell 边界内运行。

### 把文件传输到远程沙箱

远程网关不会绑定挂载你的主机工作文件夹。请在沙箱内克隆仓库，或显式传输文件：

```bash
openshell sandbox upload pi-sandbox ./working-folder /workspace
openshell sandbox download pi-sandbox /workspace/working-folder ./working-folder-out
```

OpenShell 的推理路由可以把原始模型凭据留在沙箱之外。配置好之后，把 Pi 指向网关暴露的相应 OpenAI 兼容或 Anthropic 兼容端点。

## 通过 Gondolin 路由工具

[Gondolin](https://github.com/earendil-works/gondolin) 是一个本地 Linux micro-VM。它的示例扩展把 Pi 进程和基于文件的提供方凭据留在主机上，同时把内置工具和用户的 `!` 命令路由进 VM。

VM 内的命令继承主机进程环境。因此，通过环境变量提供的提供方密钥可能在 VM 内可见。除非你移除敏感变量或更改扩展的环境处理方式，否则不要把这种模式当作凭据边界。

Gondolin 需要 Node.js 23.6 或更新版本，以及通过操作系统包管理器安装的 QEMU。

### 安装扩展

在 Pi 源码检出目录中：

```bash
mkdir -p ~/.pi/agent/extensions
cp -R packages/coding-agent/examples/extensions/gondolin ~/.pi/agent/extensions/gondolin
cd ~/.pi/agent/extensions/gondolin
npm install --ignore-scripts
```

### 启动 Pi

在你希望挂载的工作文件夹中运行 Pi：

```bash
cd /path/to/working-folder
pi -e ~/.pi/agent/extensions/gondolin
```

该扩展把主机工作文件夹挂载到 VM 中的 `/workspace`，并覆盖 `read`、`write`、`edit`、`bash`、`grep`、`find` 和 `ls`。`/workspace` 下的文件更改会写入主机。

其他扩展工具仍运行在主机上，除非它们显式委派自己的操作。在添加可能绕过 VM 边界的工具之前，请先查看 [Gondolin 示例](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/gondolin)。
