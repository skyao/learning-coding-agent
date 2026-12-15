---
title: "自托管机器（Self-Hosted Machines）"
linkTitle: "自托管机器"
date: 2026-12-15
originalTitle: "Self-hosted machines"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Self-Hosted Machines 把 Cloud Agent 的工具执行移到团队管理的机器：Grok Build 云端负责 agent loop、推理和规划，worker 通过 `cursor-agent worker start` 建立长连接执行文件编辑、终端命令、computer use 和本地 MCP，无需入站端口、公网 IP 或 VPN。worker 分 My Machines（个人/一次性）和 Pools（团队共享、服务账号认证、每机器一个 agent），可用 controller 按需扩缩容量；每用户和每团队最多连接 10,000 个 worker。完整 checkout、构建缓存和机器本地凭据留在机器上，仅发送文件内容、终端输出、diff、截图、本地 MCP 结果等；worker 需出站 HTTPS 访问 `api2.cursor.sh`、`api2direct.cursor.sh`、`api3.cursor.sh`、`downloads.cursor.com`、`agent-stores.s3.us-east-1.amazonaws.com` 和 `cloud-agent-artifacts.s3.us-east-1.amazonaws.com`。Linux worker 传 `--connect-workspace` 可开启 live workspace，需 Grok Build 3.25 或更高版本、校验服务端构建签名，并以 worker 的 OS 用户身份提供终端和文件访问。Pool worker 需要 Enterprise 计划和 service account API key，环境仅沿用仓库设置，secret 可由 `--sync-dashboard-secrets` 和团队管理员开启的 Secret sync 同步。

**保留理由**：记录自托管 worker 的网络端点与数量上限、环境设置映射、live workspace 的 Linux/版本/签名前提，以及 pool 的 Enterprise 和凭据门槛。

---

自托管机器

Self-Hosted Machines（自托管机器）把 Cloud Agent 的工具执行移到一台你管理的机器上。你的团队仍通过桌面应用、[Grok Build 网页应用](https://cursor.com/agents)和[移动端](https://docs.grok.com/build/agents-window/cloud-agent/mobile)使用 Cloud Agents。Grok Build 运行 agent 循环、推理和规划。你的 worker 执行文件编辑和终端命令，还运行 computer-use 工具和本地 MCP 服务器。

> [!NOTE]
>
> 托管 Cloud Agents 是大多数团队推荐的方式，也是最快的上手途径。在把 Cloud Agents 带到自己的机器之前，见[选择 Cloud Agents 的运行位置](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/choose-runtime)。

## 谁应该使用自托管机器

当 Grok Build 的托管云无法满足你的约束时，使用 Self-Hosted Machines：

* 你有严格的网络要求，代码或服务无法从你的网络外部访问。对于私有源代码管理或包仓库，先从托管 Cloud Agents 和[私有连接](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity)（[AWS PrivateLink](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity#aws-privatelink) 或 [Cloudflare Tunnel](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity#cloudflare-tunnel)）开始。
* 你有自定义硬件，例如 GPU 机器或用于 iOS 开发的 Mac。使用你已经在运行的机器，或来自[合作主机](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations)的 VM，例如 AWS Lambda、Cloudflare、Namespace、Modal、Daytona、E2B、Vercel、Tensorlake、Superserve 或 Render。
* 你有自定义镜像，例如不同的操作系统或已有的构建管线，难以保存为 [Cloud Agent 构建](https://docs.grok.com/build/agents-window/cloud-agent/builds)。

> [!TIP]
>
> 如果你想试用，请查看 [My Machines 快速开始](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines#quickstart)。

### 以下情况优先选择托管 Cloud Agents

你不需要拥有计算资源就能把 agent 保留在安全边界内。当以下控制满足你的需求时，请继续使用托管 Cloud Agents：

* 每个 agent 使用隔离 VM，由 Grok Build 提供和销毁，无需自行规划、打补丁、扩缩或随时待命维护 worker 机群。
* 按用户、团队或环境限制出站域名的[网络允许列表](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)。
* 通过 AWS PrivateLink 或 Cloudflare Tunnel 到自托管 GitHub Enterprise Server、GitLab Enterprise 和私有源代码管理 API 的[私有连接](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity)，以及用于 VPC 中服务的 [Tailscale 或类似客户端](https://docs.grok.com/build/agents-window/cloud-agent/security-network#private-network-access)。
* 限定在你所选环境的 Privacy Mode 和客户控制的 secret。完整模型见 [Cloud Agent 安全与网络](https://docs.grok.com/build/agents-window/cloud-agent/security-network)。

## 什么会离开你的网络

完整 checkout、构建缓存和机器本地凭据留在你的机器上。运行期间，worker 会把 agent 需要的内容发送给 Grok Build，例如文件内容、终端输出、diff、截图、本地 MCP 结果和路由元数据。如果你启用[桌面共享](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use#share-the-agent-desktop)，它还会流式传输 agent 桌面。如果你启用[实时工作区](#live-workspace)，它会把 agent 的文件、终端和转发端口中继给在桌面应用中打开该 agent 的人。

worker 会把 Cloud Agent 产物（如截图、视频和日志引用）上传到托管存储，以便它们出现在 pull request 和仪表板中。请避免 secret 出现在工具输出和产物中。

> [!NOTE]
>
> [Privacy Mode](https://cursor.com/data-use) 也适用于 Self-Hosted Machines。启用后，worker 发送的代码不会被 Grok Build 或模型提供商用于训练。

worker 需要出站 HTTPS 访问以下地址：

* `api2.cursor.sh` 和 `api2direct.cursor.sh`：用于 agent 会话
* `api3.cursor.sh`：用于 worker 指标
* `downloads.cursor.com`：用于 CLI 安装程序和更新
* `agent-stores.s3.us-east-1.amazonaws.com`：用于 agent 存储同步和产物上传，包括截图
* `cloud-agent-artifacts.s3.us-east-1.amazonaws.com`：当 agent 的存储不可用时用于产物上传

连通性检查以及每个主机被阻止时会影响什么，见[网络](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#networking)。

不需要入站端口、公网 IP 或 VPN 隧道。如果你使用代理，请在 worker 环境中设置 `HTTPS_PROXY` 或 `https_proxy`。

要禁用产物上传，请在 worker 上阻止到两个产物主机的出站流量。worker 把产物上传到 `agent-stores.s3.us-east-1.amazonaws.com`，仅在 agent 的存储不可用时才使用 `cloud-agent-artifacts.s3.us-east-1.amazonaws.com`，因此只阻止 `cloud-agent-artifacts` 不会停止上传。同时阻止两者只会阻止产物上传。agent 继续工作，包括工具调用和结果，但其产物不会出现在 pull request 或仪表板中。

> [!NOTE]
>
> 每个用户最多可连接 10,000 个 worker，每个团队最多 10,000 个。对于更大规模的公司级部署，请[联系我们](https://cursor.com/contact-sales?source=self-hosted-agents)讨论扩容。

## 工作原理

| 术语 | 定义 | 示例 |
| :--- | :--- | :--- |
| **Worker** | 你拥有的机器，使用 `cursor-agent` 注册到 Grok Build。agent 完成工作的地方：编辑文件、运行命令和访问代码。 | 你 AWS 账户中的 Linux VM，或你桌上的 Mac mini。 |
| **Pool** | 一个可在 Grok Build 客户端 UI 中选择的路由目标。聊天在池中等待，直到某个 worker 认领它。worker 认领聊天后，该聊天中的所有活动都会转发给该 worker。 | `gpu` 池路由需要 GPU 的请求，仅由带 GPU 的机器提供服务。`ios` 池仅由 Mac 为与 iOS 开发相关的聊天提供服务。 |
| **Controller** | 你运行的代码，根据需求调整 worker 容量。 | 一个请求到达没有空闲 worker 的池。你的 controller 注意到并启动一台新机器。 |

使用 `cursor-agent`（运行自托管 worker 的 CLI）在你的机器上启动 worker。`cursor-agent worker start` 打开一条到 Grok Build 后端的长期出站 HTTPS 连接，Grok Build 通过该连接发送 agent 工具调用。Grok Build 绝不连接进入你的网络：只需要你的机器到 Grok Build 的出站连接。

图示：Agents Window 中，agent 循环和推理运行在 Grok Build 的云中；worker 及其终端、文件系统和浏览器工具运行在你的网络内，由 worker 打开的一条出站 HTTP/2 连接相连。

worker 有两种配置：

1. **My Machines。** 最适合个人工作流和一次性任务：你的开发机、备用 VM，或带有你不想重建的状态的机器。将机器连接到你的账户。多台 agent 可在同一台机器上运行。见 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)。
2. **Pools。** 最适合团队和企业：共享容量、服务账号认证和集中管理的镜像。在池名称下注册机器，Grok Build 把每个新聊天路由到池中的可用机器，每台机器一个 agent。运行 controller 来扩缩池。见[池](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)。

要在第三方 VM 或沙箱上运行池 worker，见[集成](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations)。

## 自托管机器上的环境

[Cloud Agent 环境](https://docs.grok.com/build/agents-window/cloud-agent/setup#what-is-a-cloud-agent-environment)是托管 agent 启动时使用的已保存设置：仓库、依赖、secret、启动命令和网络访问。自托管运行只使用该环境的仓库。选择启用 Secret sync 的池 worker 还会获得团队和用户 secret。其他所有环境设置只适用于托管 Cloud Agents，因此需要在机器上进行设置。

**仓库。** worker 如何处理环境中的仓库取决于运行方式：

* 以 `--clone-git-repos` 启动的[任意仓库池](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#any-repo-pools) worker 会按请求的分支或提交 checkout 每个仓库。
* 绑定仓库的池 worker 或 My Machines worker 使用已有的 checkout，不切换分支也不克隆。你的 [`sessionStart` 钩子](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#hooks)会以 `repo_urls` 和 `repos` 接收请求中的每个仓库，因此可以克隆 worker 没有的仓库。

**Secret。** 团队管理员在 [Cloud Agents 仪表板](https://grok.com/dashboard/cloud-agents/machines)中开启 **Secret sync** 后，以 `--sync-dashboard-secrets` 启动的池 worker 会把 secret 作为环境变量获取：

* 运行所用仓库可用的团队和用户 secret。任意仓库池只获得未限定到某个仓库的 secret。
* 传给 [Create An Agent](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#create-an-agent) 的 `envVars`。

环境范围的 secret 和 Build Secrets 永远不会到达 worker。My Machines worker 不获取仪表板 secret，而使用机器自己的凭据。

**其他所有内容。** 用自托管等价项替换每个剩余设置：

| 环境设置 | 自托管等价项 |
| :--- | :--- |
| 安装脚本和启动命令 | `.cursor/hooks.json` 中的 `sessionStart` 钩子、池 worker 上的 [`--on-session-start`](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#hooks)，或 worker 镜像 |
| 终端和端口 | 钩子或你自己的进程管理器 |
| Dockerfile、镜像、快照和用户 | 机器或 worker 镜像，以 worker 的操作系统用户运行 |
| [构建](https://docs.grok.com/build/agents-window/cloud-agent/builds) | 准备好的 worker 镜像，或来自 [worker controller](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#warm-pool) 的热 worker |
| [网络访问设置](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access) | 机器的防火墙或 HTTPS 代理 |
| 环境范围的 secret | 机器上的 secret，或通过 Secret sync 获取的团队和用户 secret |
| `environment.json` 中的 MCP 服务器限制 | 你团队的 [MCP 服务器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#mcp-servers)，每次运行都可用，无按环境限制 |
| 仓库中的 `.cursor/environment.json` | worker 目录中的 `.cursor/hooks.json` |

## 实时工作区

以 `--connect-workspace` 启动 Linux worker，即可从 Grok Build 桌面应用打开 agent 的实时工作区：其文件和更改、终端以及转发端口。它适用于 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) 和[池](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool) worker。

```bash
# My Machines
cursor-agent worker --connect-workspace start

# Pools
cursor-agent worker --pool my-pool --connect-workspace start
```

* **默认关闭。** Grok Build 绝不会替你开启它。worker 在启动时读取该标志，因此添加标志后需要重启 worker。要关闭它，请不带该标志重启 worker。
* **仅限 Linux。** 在 macOS 和 Windows 上，worker 会记录 `--connect-workspace requires a Linux worker` 并在没有实时工作区的情况下启动。这些 worker 的行为与目前相同。
* **Grok Build 3.25 或更高版本。** worker 只安装已发布签名验证通过的服务端构建。较旧的 Grok Build 版本会显示「将 Grok Build 更新到 3.25 或更高版本以打开此工作区。」
* **服务端下载。** 当桌面应用打开其中一个 agent 时，worker 会从 `downloads.cursor.com` 下载对应 Grok Build 版本的服务端构建，回退地址为 `cursor.blob.core.windows.net`，下载到 `~/.cursor-server/bin/<commit>/`，每个版本下载一次，并在 `127.0.0.1` 上运行。工作区流量使用 worker 现有的出站连接，因此不会打开入站端口。

> [!WARNING]
>
> 实时工作区以 worker 的操作系统用户身份运行。任何能打开 worker 某个 agent 的人都会获得以该用户身份使用的终端和文件访问权限：包括 agent 的所有者，以及团队管理员在 [Cloud Agents 仪表板](https://grok.com/dashboard/cloud-agents)中开启 **Allow VM sharing** 后的队友。在[受限池](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#pool-access)中，他们每个人还需要在池的列表中。仓库中的任务和设置也以该用户身份运行，包括工作区打开时运行的任务。worker 只服务它已经在运行的 agent。

### 排查实时工作区问题

**为什么工作区显示 Worker offline（worker 离线）？**

该 agent 的 worker 未连接到 Grok Build。请重新启动 worker。worker 恢复后桌面应用会自动重连。

**为什么终端不可用？**

终端标签页会说明原因。「要使用终端，请带 --connect-workspace 标志重启 worker」表示 worker 启动时没有带该标志。「终端仅在 Linux worker 上可用」表示它运行在 macOS 或 Windows 上。要确认标志已生效，请带 `--verbose` 重启，并在启动输出中查找 `cursor-server enabled (--connect-workspace)`。

**为什么 Grok Build 要求我更新到 3.25 或更高版本？**

你的 Grok Build 版本没有已签名的服务端构建，worker 拒绝未签名的构建。请更新桌面应用，然后再次打开该 agent。

**为什么服务端下载未通过验证？**

当下载与其 Grok Build 签名不匹配或携带无效签名时，worker 不会安装或运行任何内容，worker 日志会说明原因。如果机器上的另一个 agent 或 worker 进程仍在运行该构建的副本，请结束该会话或停止该 worker，然后重试。字节不匹配的下载在重试时仍会失败。如果日志显示下载本身失败，请允许出站 HTTPS 访问 `downloads.cursor.com` 和 `cursor.blob.core.windows.net`。Grok Build 不提供镜像。

## 支持的部署模式

在可以安装 `cursor-agent` 及其依赖的任何位置运行 worker：

* **个人机器。** 通过 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) 连接笔记本电脑、开发机、Mac 或远程 VM。
* **常驻主机或容器。** 在 `systemd`、`launchd`、Docker 或其他进程管理器下运行一个或多个池 worker。
* **动态基础设施。** 使用内置的 [worker controller](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#worker-controller) 或 Cloud Agents API 在请求到达时启动机器。
* **Kubernetes。** 从 [anysphere/k8s-workers](https://github.com/anysphere/k8s-workers) 模板开始。它在你的集群中运行 `cursor-agent worker controller --spawn`，为每个被认领的请求创建一个 worker Pod，或用 `--warm-idle` 保持热 Pod，无需 CRD。见[集成](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations#reference-templates)。
* **合作主机和模板。** 按合作指南在 AWS Lambda、Cloudflare、Namespace、Modal、Daytona、E2B、Vercel、Tensorlake、Coder、Superserve 或 Render 上运行池 worker，或克隆用于 AWS Lambda MicroVMs、Cloudflare Containers 或 Kubernetes 的 Grok Build 参考模板。见[集成](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations)。

部署指南、合作指南和模板是参考架构。worker 镜像、基础设施、secret、扩缩策略和生产验证均由你负责。

## 成本

每种运行时选项都使用选定的模型并遵循其[定价](https://docs.grok.com/build/agents-window/models-and-pricing#model-pricing)。托管 Cloud Agents 包含执行基础设施。使用 Self-Hosted Machines 时，你还需要为机器、容器或集群付费并自行运营。

## 要求

每个 worker 都需要 [`cursor-agent`](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/worker-reference#install-grok-build-tui) 和出站 HTTPS 访问。在每台机器上安装：

```bash
curl https://cursor.com/install -fsS | bash
```

在 Windows 上，在 PowerShell 中运行 `irm 'https://cursor.com/install?win32=true' | iex`。Grok Build TUI 安装程序不会安装 `cursor-agent`。

**My Machines**

* 个人凭据：浏览器登录，或来自 [Grok Dashboard → API Keys](https://grok.com/dashboard/api-keys) 的个人用户 API key。

  ```bash
  cursor-agent login
  ```

* 在团队中，需要团队管理员在 [Cloud Agents 仪表板](https://grok.com/dashboard/cloud-agents/machines)中开启 **Allow personal machines** 或 **Enable self-hosted machines**。**Allow personal machines** 是团队的 Remote Control 设置。两者都关闭时，Cloud Agents 无法在成员的机器上运行。当管理员关闭 **Allow personal machines** 时，任何运行（包括[自动化](https://docs.grok.com/build/agents-window/cloud-agent/automations)运行）都不能使用以个人登录注册的机器。以服务账号注册的 worker 不受影响。

**Pools**

* **Grok Build Enterprise 套餐**。

* 用于 worker 认证的[服务账号 API key](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)。个人登录和其他类型的 API key 无法启动池 worker。

  ```bash
  export CURSOR_API_KEY="<team service-account API key>"
  ```

* 团队管理员在 [Cloud Agents 仪表板](https://grok.com/dashboard/cloud-agents/machines)中配置的自托管设置：**Enable self-hosted machines** 允许用户选择启用，**Require self-hosted and personal machines** 会让每次 Cloud Agent 运行都在自托管或个人的机器上。

**Computer use**（可选）

* 带已登录桌面会话的 macOS worker。CLI 在首次启动时安装 **Cursor Computer Use** 辅助应用；请在系统设置中授予它 **Accessibility**（辅助功能）和 **Screen Recording**（屏幕录制）权限。
* 或带已登录桌面会话、从 PowerShell 启动的 x64 Windows worker。CLI 在首次启动时安装相同的辅助应用，无需授予权限。
* 或带桌面软件包的 Linux worker。worker 会创建自己的桌面或复用已有的 X11 显示：

  ```bash
  sudo apt-get install -y --no-install-recommends \
    dbus-x11 ffmpeg tigervnc-standalone-server \
    x11-utils x11-xserver-utils xdotool xfce4
  ```

  关于 macOS 权限步骤、[Windows 设置与要求](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use#windows)以及完整的 Linux 设置，见 [Computer use 与桌面共享](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use)。

## 后续步骤

* [选择 Cloud Agents 的运行位置](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/choose-runtime)：比较托管 Cloud Agents、My Machines 和池。
* [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)：几分钟内连接第一个 worker，然后配置个人 worker、工作区根目录和本地 MCP 服务器。
* [Pools](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)：把 worker 组织成池，并用 controller [扩缩 worker 容量](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#worker-controller)。
* [Integrations](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations)：适用于 AWS Lambda、Cloudflare、Namespace、Modal、Daytona、E2B、Vercel、Tensorlake、Coder、Superserve 和 Render 的合作指南，以及用于 AWS Lambda MicroVMs、Cloudflare Containers 和 Kubernetes（[anysphere/k8s-workers](https://github.com/anysphere/k8s-workers)）的参考模板。
* [Computer use](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use)：让 agent 在你的 worker 上驱动桌面和浏览器。
* [API 参考](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#workers-and-pools)：worker、池、待处理请求队列（列出、SSE 监视、认领和释放）以及 worker token 的端点。
* [Self-Hosted Machines](https://docs.grok.com/build/agents-window/help/ai-features/self-hosted-machines)：关于设置、池、集成和排查问题的简短解答。
