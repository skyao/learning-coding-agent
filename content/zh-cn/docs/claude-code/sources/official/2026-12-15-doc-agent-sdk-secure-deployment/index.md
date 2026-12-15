---
title: "文档：安全部署 AI 智能体"
linkTitle: "安全部署 AI 智能体"
date: 2026-12-15
originalTitle: "Securely deploying AI agents"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/secure-deployment"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档讨论如何通过隔离、凭据管理和网络控制来安全部署 Claude Code 与 Agent SDK，威胁模型聚焦于内容中嵌入指令造成的 prompt injection 和模型错误。内置安全措施包括权限系统、`default` 模式下删除工作目录等关键路径需审批、网页搜索结果摘要化以及沙箱模式。隔离技术按强度和开销对比 sandbox runtime、Docker 容器、gVisor 与 Firecracker/QEMU 虚拟机：sandbox-runtime 用 Linux `bubblewrap` 或 macOS `sandbox-exec` 并自带代理，但共享宿主内核且默认不检查 TLS；gVisor 通过 `runsc` 拦截系统调用，简单系统调用约慢 2 倍、文件 I/O 可达 10-200 倍；Firecracker 可在 125ms 内启动且内存开销低于 5 MiB。凭据管理推荐在安全边界外运行代理，通过 `ANTHROPIC_BASE_URL` 或 `HTTP_PROXY`/`HTTPS_PROXY` 路由，也可用自定义工具或 TLS 终止代理，并提到 Node.js `fetch()` 需 Node 24+ 的 `NODE_USE_ENV_PROXY=1`。最后给出只读挂载代码、排除敏感文件和可写位置等文件系统配置建议。

**保留理由**：汇总沙箱运行时、容器、gVisor 与微虚拟机等隔离方案的配置和性能数据，以及凭据代理和文件系统加固的具体做法。

---

安全部署 AI 智能体

> 一份通过隔离、凭据管理和网络控制来安全部署 Claude Code 与 Agent SDK 的指南

Claude Code 和 Agent SDK 可以代表你执行代码、访问文件并与外部服务交互。

与传统软件遵循预定的代码路径不同，这些工具会根据上下文和目标动态生成自己的操作。这种灵活性正是它们有用的原因，但也意味着它们的行为可能受到所处理内容的影响：文件、网页或用户输入。这有时被称为提示词注入（prompt injection）。例如，如果某个仓库的 README 中包含异常指令，Claude Code 可能会以操作者没有预料到的方式把这些指令纳入它的操作。本指南介绍降低这种风险的实用方法。

并非每种部署都需要最高级别的安全。在笔记本电脑上运行 Claude Code 的开发者，与在多租户环境中处理客户数据的公司，需求不同。本指南提供从 Claude Code 内置安全特性到加固的生产架构等多种选项，供你选择适合自身情况的做法。

## 威胁模型

智能体可能因提示词注入（嵌入在其处理内容中的指令）或模型错误而采取非预期的操作。Claude 模型在设计上会抵御这类情况；评估细节见[模型概览](https://platform.claude.com/docs/en/about-claude/models/overview)以及你所部署模型的系统卡。

纵深防御仍然是最佳实践。

## 内置安全特性

Claude Code 包含若干应对常见关切的安全特性。完整细节见[安全文档](https://code.claude.com/docs/en/security.md)。

* **权限系统**：权限规则决定一次工具调用是运行、被阻止，还是先请求批准。关于 Bash 规则会漏掉的形式以及规则如何与权限模式组合，见 [What a Bash rule doesn't match](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)和[配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。管理员还可以在[托管设置](https://code.claude.com/docs/en/permissions.md#managed-settings)中设置规则。
* **关键路径删除**：当权限模式设为 `default` 时，被识别为删除你的工作目录或其他[关键路径](https://code.claude.com/docs/en/permission-modes.md#critical-paths)的 `rm` 或 `rmdir` 命令需要批准。匹配的允许规则不会跳过该批准。这是一道权限闸门，不是沙箱。要控制智能体能写入什么，请使用[文件系统控制](#filesystem-configuration)。
* **网页搜索摘要化**：搜索结果会先被总结，而不是把原始内容直接传入上下文，从而降低恶意网页内容造成提示词注入的风险。
* **沙箱模式**：Bash 命令可以在限制文件系统和网络访问的沙箱环境中运行。详情见[沙箱文档](https://code.claude.com/docs/en/sandboxing.md)。

## 安全原则

对于需要超出 Claude Code 默认设置进一步加固的部署，以下原则指导可用的选项。

### 安全边界

安全边界把具有不同信任级别的组件分隔开。对于高安全性的部署，你可以把敏感资源（如凭据）放在包含智能体的边界之外。如果智能体环境中出了问题，边界之外的资源仍受保护。

例如，与其让智能体直接访问 API 密钥，你可以在智能体环境之外运行一个代理，把密钥注入请求。智能体可以发起 API 调用，但永远看不到凭据本身。这种模式适用于多租户部署或处理不受信任内容时。

### 最小权限

需要时，你可以把智能体限制为仅具有其特定任务所需的能力：

| 资源 | 限制选项 |
| - | - |
| 文件系统 | 只挂载需要的目录，优先只读 |
| 网络 | 通过代理限制为特定端点 |
| 凭据 | 通过代理注入，而不是直接暴露 |
| 系统能力 | 在容器中丢弃 Linux capabilities |

### 纵深防御

对于高安全性环境，叠加多层控制可提供额外保护。选项包括：

* 容器隔离
* 网络限制
* 文件系统控制
* 在代理处进行请求校验

正确的组合取决于你的威胁模型和运维需求。

## 隔离技术

不同的隔离技术在安全强度、性能和运维复杂度之间有不同的取舍。

> [!NOTE]
>
> 在所有这些配置中，Claude Code（或你的 Agent SDK 应用）都运行在隔离边界（沙箱、容器或虚拟机）之内。下述安全控制限制的是智能体从该边界内部可以访问什么。

| 技术 | 隔离强度 | 性能开销 | 复杂度 |
| - | - | - | - |
| 沙箱运行时 | 良好（安全默认值） | 极低 | 低 |
| 容器（Docker） | 取决于配置 | 低 | 中 |
| gVisor | 优秀（正确配置时） | 中/高 | 中 |
| 虚拟机（Firecracker、QEMU） | 优秀（正确配置时） | 高 | 中/高 |

### 沙箱运行时

对于不依赖容器的轻量隔离，[sandbox-runtime](https://github.com/anthropics/sandbox-runtime) 在操作系统层面强制实施文件系统和网络限制。

主要优点是简单：不需要 Docker 配置、容器镜像或网络设置。代理和文件系统限制都是内置的。

**工作原理：**

* **文件系统**：使用操作系统原语（Linux 上为 `bubblewrap`，macOS 上为 `sandbox-exec`）阻止写入允许路径之外以及读取被拒绝的路径
* **网络**：在独立的网络命名空间（Linux）中或 Seatbelt 配置（macOS）下运行命令，并让它们的流量经由内置代理路由，该代理允许配置的域名。绕过代理连接外部主机的尝试会失败。
* **配置**：基于 JSON 的域名和文件系统路径允许列表

**设置：**

安装、配置和启动步骤见[设置并启动运行时](https://code.claude.com/docs/en/sandbox-environments.md#set-up-and-launch-the-runtime)。

**安全注意事项：**

1. **同宿主内核**：与虚拟机不同，沙箱进程与宿主共享内核。理论上，内核漏洞可能导致逃逸。对某些威胁模型来说可以接受，但如果你需要内核级隔离，请使用 gVisor 或独立的虚拟机。

2. **无 TLS 检查**：默认情况下，代理依据客户端提供的域名强制实施允许列表，不终止也不检查加密流量。沙箱内运行的代码可能利用[域名前置（domain fronting）](https://en.wikipedia.org/wiki/Domain_fronting)或类似技术访问允许列表之外的主机。如果你的威胁模型需要更强的保证，请使用检查流量的 TLS 终止代理，如[流量转发](#traffic-forwarding)所述。更多信息见[沙箱的安全限制](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy)。

3. **允许域名的凭据**：如果智能体拥有某个允许域名的宽泛凭据，请确保它无法利用该域名触发其他网络请求或外泄数据。

对于许多单开发者和 CI/CD 用例，sandbox-runtime 以最小的配置显著提高了安全门槛。下面几节介绍需要更强隔离的部署所用的容器和虚拟机。

### 容器

容器通过 Linux namespaces 提供隔离。每个容器有自己的文件系统、进程树和网络栈视图，同时共享宿主内核。

经过安全加固的容器配置可能如下所示：

```bash
docker run \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --security-opt seccomp=/path/to/seccomp-profile.json \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=100m \
  --tmpfs /home/agent:rw,noexec,nosuid,size=500m \
  --network none \
  --memory 2g \
  --cpus 2 \
  --pids-limit 600 \
  --user 1000:1000 \
  -v /path/to/code:/workspace:ro \
  -v /var/run/proxy.sock:/var/run/proxy.sock:ro \
  agent-image
```

各选项的作用如下：

| 选项 | 用途 |
| - | - |
| `--cap-drop ALL` | 移除 `NET_ADMIN` 和 `SYS_ADMIN` 等可能被用于提权的 Linux capabilities |
| `--security-opt no-new-privileges` | 防止进程通过 setuid 二进制文件获得权限 |
| `--security-opt seccomp=...` | 限制可用的系统调用；Docker 的默认配置阻止约 44 个，自定义配置可以阻止更多 |
| `--read-only` | 使容器根文件系统不可变，防止智能体持久化更改 |
| `--tmpfs /tmp:...` | 提供可写的临时目录，容器停止时清空 |
| `--network none` | 切断容器与外部网络的连接 |
| `--memory 2g` | 限制内存使用，防止资源耗尽 |
| `--pids-limit 600` | 限制进程和线程数，防止 fork 炸弹 |
| `--user 1000:1000` | 以非 root 用户运行 |
| `-v ...:/workspace:ro` | 以只读方式挂载代码，使智能体可以分析但不能修改。**避免挂载 `~/.ssh`、`~/.aws` 或 `~/.config` 等敏感宿主目录** |
| `-v .../proxy.sock:...` | 挂载一个连接到容器外运行代理的 Unix socket（见下文） |

**Unix socket 架构：**

在 `--network none` 下，容器内的 DNS 查询或直接连接其他主机会失败。要让容器中的代码访问其他主机，请在宿主上运行代理，并把它的 Unix socket 挂载进容器。如果你像[配置 Claude Code 使用代理](#configuring-claude-code-to-use-a-proxy)所示，把 `ANTHROPIC_BASE_URL` 或 `HTTP_PROXY` 指向 `localhost` 上的某个端口，请在容器内把该端口中继到该 socket。

你可以设置这个代理来强制实施域名允许列表、注入凭据并记录所有流量。

> [!WARNING]
>
> 在代理的允许列表范围内，智能体可以向任何允许的域名发送数据。只允许智能体需要的域名。

**其他加固选项：**

| 选项 | 用途 |
| - | - |
| `--userns-remap` | 把容器 root 映射到非特权的宿主用户；需要守护进程配置，但能限制容器逃逸造成的损害 |
| `--ipc private` | 隔离进程间通信，防止跨容器攻击 |

### gVisor

标准容器共享宿主内核：当容器内的代码发起系统调用时，它直接进入运行宿主的同一个内核。这意味着内核漏洞可能允许容器逃逸。gVisor 通过先在用户空间拦截系统调用、再让其到达宿主内核来解决这个问题，它实现了自己的兼容层，在不涉及真实内核的情况下处理大多数系统调用。

如果智能体运行了恶意代码（可能是由于提示词注入），该代码在容器中运行，并可能尝试内核漏洞利用。使用 gVisor 时攻击面要小得多：恶意代码需要先利用 gVisor 的用户空间实现，并且对真实内核的访问受限。

要在 Docker 中使用 gVisor，安装 `runsc` 运行时并配置守护进程：

```json /etc/docker/daemon.json
{
  "runtimes": {
    "runsc": {
      "path": "/usr/local/bin/runsc"
    }
  }
}
```

然后用以下命令运行容器：

```bash
docker run --runtime=runsc agent-image
```

**性能注意事项：**

| 工作负载 | 开销 |
| - | - |
| CPU 密集型计算 | 约 0%（无系统调用拦截） |
| 简单系统调用 | 慢约 2 倍 |
| 文件 I/O 密集 | 大量 open/close 模式下最高慢 10-200 倍 |

对于多租户环境或处理不受信任内容时，额外的隔离通常值得这些开销。

### 虚拟机

虚拟机通过 CPU 虚拟化扩展提供硬件级隔离。每台 VM 运行自己的内核，形成强边界。客户机内核中的漏洞不会直接危害宿主。然而，虚拟机并不自动比 gVisor 等替代方案“更安全”。VM 的安全性很大程度上取决于 hypervisor 和设备模拟代码。

Firecracker 专为轻量 microVM 隔离而设计。它可以在不到 125ms 内启动 VM，内存开销低于 5 MiB，并剥离不必要的设备模拟以减小攻击面。

在这种方法中，智能体 VM 没有外部网络接口。它改为通过 `vsock`（虚拟 socket）通信。所有流量经由 vsock 路由到宿主上的代理，代理在转发请求前强制实施允许列表并注入凭据。

### 云部署

对于云部署，你可以把上述任一隔离技术与云原生网络控制相结合：

1. 把智能体容器运行在没有互联网网关的私有子网中
2. 配置云防火墙规则（AWS Security Groups、GCP VPC firewall），阻止除到你的代理之外的所有出站流量
3. 运行一个代理（例如带 `credential_injector` 过滤器的 [Envoy](https://www.envoyproxy.io/)），校验请求、强制实施域名允许列表、注入凭据并转发到外部 API
4. 为智能体的服务账号分配最小 IAM 权限，尽可能把敏感访问经由代理路由
5. 在代理处记录所有流量以便审计

## 凭据管理

智能体通常需要凭据来调用 API、访问仓库或与云服务交互。难点在于提供这种访问而不暴露凭据本身。

### 代理模式

推荐的方法是在智能体的安全边界之外运行一个代理，把凭据注入出站请求。智能体发送不带凭据的请求，代理添加凭据，然后把请求转发到目的地。

这种模式有几个好处：

1. 智能体永远看不到实际凭据
2. 代理可以强制实施允许端点的允许列表
3. 代理可以记录所有请求以便审计
4. 凭据存储在一个安全位置，而不是分发给每个智能体

### 配置 Claude Code 使用代理

Claude Code 支持两种通过代理路由采样请求的方法：

**选项 1：ANTHROPIC\_BASE\_URL（简单，但仅用于采样 API 请求）**

```bash
export ANTHROPIC_BASE_URL="http://localhost:8080"
```

这会告诉 Claude Code 和 Agent SDK 把采样请求发到你的代理，而不是直接发到 Claude API。你的代理接收明文 HTTP 请求，可以检查和修改它们（包括注入凭据），然后转发给真实 API。

**选项 2：HTTP\_PROXY / HTTPS\_PROXY（系统范围）**

```bash
export HTTP_PROXY="http://localhost:8080"
export HTTPS_PROXY="http://localhost:8080"
```

然后 Claude Code 和 Agent SDK 会通过代理路由 HTTP 流量。对于 HTTPS，代理创建一个加密的 CONNECT 隧道：如果不做 TLS 拦截，它无法看到或修改请求内容。

### 实现代理

你可以构建自己的代理，或使用现有代理：

* [Envoy Proxy](https://www.envoyproxy.io/)：生产级代理，带 `credential_injector` 过滤器，用于添加认证头
* [mitmproxy](https://mitmproxy.org/)：TLS 终止代理，用于检查和修改 HTTPS 流量
* [Squid](http://www.squid-cache.org/)：带访问控制列表的缓存代理
* [LiteLLM](https://github.com/BerriAI/litellm)：带凭据注入和速率限制的 LLM 网关

### 其他服务的凭据

除了从 Claude API 采样之外，智能体通常还需要对其他服务进行认证访问，例如 git 仓库、数据库和内部 API。主要有两种方法：

#### 自定义工具

通过一个 MCP 服务器或自定义工具提供访问，该工具把请求路由到智能体安全边界之外运行的服务。智能体调用该工具，但实际的认证请求发生在外部。工具调用一个注入凭据的代理。

例如，一个 git MCP 服务器可以接受来自智能体的命令，但把它们转发到宿主上运行的 git 代理，后者在联系远端仓库前添加认证。智能体永远看不到凭据。

优点：

* **无 TLS 拦截**：外部服务直接发起认证请求
* **凭据留在外部**：智能体只看到工具接口，看不到底层凭据

#### 流量转发

对于 Claude API 调用，`ANTHROPIC_BASE_URL` 让你可以把请求路由到一个能以明文检查和修改它们的代理。但对于其他 HTTPS 服务（GitHub、npm 仓库、内部 API），流量通常是端到端加密的。即使你通过 `HTTP_PROXY` 把它路由到代理，代理也只能看到一个不透明的 TLS 隧道，无法注入凭据。

要在不使用自定义工具的情况下修改发往任意服务的 HTTPS 流量，你需要一个 TLS 终止代理：它解密流量、检查或修改它，然后在转发前重新加密。这需要：

1. 在智能体容器之外运行代理
2. 把代理的 CA 证书安装到智能体的信任存储中（使智能体信任代理的证书）
3. 配置 `HTTP_PROXY`/`HTTPS_PROXY` 把流量路由到代理

这种方法无需编写自定义工具即可处理任何基于 HTTP 的服务，但会增加证书管理方面的复杂度。

注意，并非所有程序都遵守 `HTTP_PROXY`/`HTTPS_PROXY`。大多数工具（curl、pip、npm、git）会遵守，但有些可能绕过这些变量直接连接。例如，Node.js 的 `fetch()` 默认忽略这些变量；在 Node 24+ 中你可以设置 `NODE_USE_ENV_PROXY=1` 来启用支持。要覆盖那些忽略这些变量的工具，你可以使用 [proxychains](https://github.com/haad/proxychains) 拦截网络调用，或配置 iptables 把出站流量重定向到透明代理。

> [!NOTE]
>
> **透明代理（transparent proxy）**在网络层拦截流量，因此客户端无需配置为使用它。普通代理要求客户端显式连接并说 HTTP CONNECT 或 SOCKS。透明代理（例如处于透明模式的 Squid 或 mitmproxy）可以处理被重定向的原始 TCP 连接。

两种方法仍然都需要 TLS 终止代理和受信任的 CA 证书。它们只是确保流量真的到达代理。

## 文件系统配置

文件系统控制决定智能体可以读写哪些文件。

### 只读挂载代码

当智能体需要分析代码而不修改它时，以只读方式挂载该目录：

```bash
docker run -v /path/to/code:/workspace:ro agent-image
```

> [!WARNING]
>
> 即使是对代码目录的只读访问，也可能暴露凭据。挂载前需要排除或清理的常见文件：
>
> | 文件 | 风险 |
> | - | - |
> | `.env`、`.env.local` | API 密钥、数据库密码、机密信息 |
> | `~/.git-credentials` | 明文 Git 密码/token |
> | `~/.aws/credentials` | AWS 访问密钥 |
> | `~/.config/gcloud/application_default_credentials.json` | Google Cloud ADC token |
> | `~/.azure/` | Azure CLI 凭据 |
> | `~/.docker/config.json` | Docker 仓库认证 token |
> | `~/.kube/config` | Kubernetes 集群凭据 |
> | `.npmrc`、`.pypirc` | 包仓库 token |
> | `*-service-account.json` | GCP 服务账号密钥 |
> | `*.pem`、`*.key` | 私钥 |
>
> 考虑只复制所需的源文件，或使用 `.dockerignore` 风格的过滤。

### 可写位置

如果智能体需要写文件，根据你是否希望更改持久化，有几种选项：

对于容器中的临时工作区，使用只在内存中存在且容器停止时清空的 `tmpfs` 挂载：

```bash
docker run \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=100m \
  --tmpfs /workspace:rw,noexec,size=500m \
  agent-image
```

如果你想在持久化之前审查更改，overlay 文件系统允许智能体写入而不修改底层文件。更改存储在一个单独的层中，你可以检查、应用或丢弃。对于完全持久的输出，挂载一个专用卷，但让它与敏感目录分开。

## 延伸阅读

* [Claude Code 安全文档](https://code.claude.com/docs/en/security.md)
* [托管 Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting.md)
* [处理权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)
* [沙箱运行时](https://github.com/anthropics/sandbox-runtime)
* [The Lethal Trifecta for AI Agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
* [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [Docker 安全最佳实践](https://docs.docker.com/engine/security/)
* [gVisor 文档](https://gvisor.dev/docs/)
* [Firecracker 文档](https://firecracker-microvm.github.io/)
