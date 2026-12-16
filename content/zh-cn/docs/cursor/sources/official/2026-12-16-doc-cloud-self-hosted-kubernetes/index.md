---
title: "在 Kubernetes 上部署 pools（operator，已弃用）"
linkTitle: "K8s 部署 pools"
date: 2026-12-16
originalTitle: "Deploy pools on Kubernetes (operator, deprecated)"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/kubernetes"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：页面记录已弃用的 Grok Build Kubernetes operator、`WorkerDeployment` CRD 和 `worker-set-controller` Helm chart，并建议新部署改用 `anysphere/k8s-workers` Helm 示例。operator 路径要求 Kubernetes v1.24+、helm v3 和 Enterprise 计划，集群需能出站 HTTPS 访问列出的 `cursor.sh` 域名、`downloads.cursor.com` 和 S3 地址。控制器通过标签绑定的 Kubernetes secret 鉴权，将服务账号 API key 换成短期 token 挂载到 `/var/run/cursor/token`，chart 默认监听所有命名空间，可设 `rbac.singleNamespace=true` 仅在发布命名空间运行。worker 以 `--pool`、`--idle-release-timeout 600` 和 `--auth-token-file` 启动，扩缩容依据 `readyReplicas`，滚动更新和缩容都不会终止忙碌的 worker；健康检查通过 `--management-addr` 暴露 `/readyz` 和 `/healthz`。

**保留理由**：记录了已弃用 operator 的安装前置条件、鉴权挂载、扩缩容与滚动更新以及健康检查机制。

---

在 Kubernetes 上部署 pools（operator，已弃用）

> [!WARNING]
> 已弃用
>
> Grok Build Kubernetes operator、它的 `WorkerDeployment` CRD 和
> `worker-set-controller` Helm chart 已弃用。新部署应
> 使用 [anysphere/k8s-workers](https://github.com/anysphere/k8s-workers)：一个
> Helm 示例，在你的集群中运行 `cursor-agent worker controller --spawn`，
> 为每次认领（claim）创建一个 worker Pod，或用 `--warm-idle` 保持热 Pod，
> 无需 CRD。现有的 `WorkerDeployment` 集群可继续运行。本页
> 作为 operator 参考继续保留。

本页说明用于 [池（pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool) worker 的 operator 路径：一个管理 `WorkerDeployment` 资源的 Kubernetes operator，具备扩缩容、滚动更新和生命周期管理能力。对于当前的 Kubernetes 路径，请从 [k8s-workers 模板](https://github.com/anysphere/k8s-workers) 及其运行的 [worker 控制器（worker controller）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#worker-controller) 开始。

\[图：用 Kubernetes 部署的自托管 Cloud Agents（自托管云端智能体）\]

Grok Build 的 Web 应用、桌面应用和集成（Slack、GitHub、Linear）提供智能体体验。在你的基础设施中，worker 控制平面运行一组自动扩缩容的 worker，每个 worker 都有一个终端、一个文件系统和一个浏览器。这些 worker 向外连接到 Grok Build。

## 前置条件

* 一个 Kubernetes 集群（v1.24+），可以是云集群（EKS、GKE、AKS），也可以是用于测试的、通过 [OrbStack](https://orbstack.dev) 搭建的本地集群
* 已配置好、可与集群通信的 `kubectl`
* 已安装 `helm` v3
* 一个 Grok Build Enterprise 计划，并由团队管理员在 [Cloud Agents 仪表盘](https://grok.com/dashboard/cloud-agents/machines) 中启用 Self-Hosted Machines（自托管机器）
* 一个用于 worker 鉴权的 [服务账号 API 密钥](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)

如果在本地使用 OrbStack，先切换到它的上下文：

```bash
kubectl config use-context orbstack
```

你的集群需要**出站 HTTPS** 访问以下地址：

* `api2.cursor.sh`
* `api2direct.cursor.sh`
* `api3.cursor.sh`
* `downloads.cursor.com`
* `agent-stores.s3.us-east-1.amazonaws.com`
* `cloud-agent-artifacts.s3.us-east-1.amazonaws.com`

各主机的用途见[网络（Networking）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#networking)。

不需要入站端口或防火墙规则。

## 步骤 1：安装控制器

```bash
helm upgrade --install worker-set-controller \
  oci://public.ecr.aws/j6w0t2f5/cursor/worker-set-controller-chart \
  --namespace cursord --create-namespace \
  --version 0.1.0-6c804a0 \
  --set imageTag=6c804a0 \
  --set env.enableAuthManagement=true
```

`spec.auth` 仅在控制器以 `--enable-auth-management=true` 启动时生效，该参数启用控制器对 secret 的管理。在 Helm 中，设置 `env.enableAuthManagement=true`。

默认情况下，控制器会监视所有命名空间中的 `WorkerDeployment` 资源，并且 chart 会创建集群范围的控制器 RBAC。若要让控制器仅在发布所在的命名空间中运行，添加 `--set rbac.singleNamespace=true`：

```bash
helm upgrade --install worker-set-controller \
  oci://public.ecr.aws/j6w0t2f5/cursor/worker-set-controller-chart \
  --namespace cursord --create-namespace \
  --version 0.1.0-6c804a0 \
  --set imageTag=6c804a0 \
  --set env.enableAuthManagement=true \
  --set rbac.singleNamespace=true
```

在单命名空间模式下，chart 会渲染命名空间范围的 `Role` 和 `RoleBinding`，而不是控制器的 `ClusterRole` 和 `ClusterRoleBinding`，然后以 `--watch-namespace=<release namespace>` 启动控制器。`WorkerDeployment` CRD 仍为集群范围。如果安装程序不应管理集群范围的资源，请单独安装 CRD 并设置 `crd.install=false`。

验证控制器正在运行：

```bash
kubectl -n cursord rollout status deployment/worker-set-controller
```

## 步骤 2：创建鉴权 secret

创建一个 Kubernetes secret，并通过标签将其绑定到 `WorkerDeployment`：

```bash
kubectl create secret generic my-workers-api-key \
  --from-literal=api-key='YOUR_SERVICE_ACCOUNT_API_KEY' \
  -n cursord
kubectl label secret my-workers-api-key -n cursord \
  workers.cursor.com/worker-deployment=my-workers
```

标签值必须与 `WorkerDeployment` 上的 `metadata.name` 完全匹配。控制器拒绝读取未绑定的 secret。

Kubernetes worker 通过控制器管理的鉴权方式使用此 secret。控制器将密钥换成短期 token，并将其挂载到：

```text
/var/run/cursor/token
```

worker 使用 `--auth-token-file /var/run/cursor/token` 进行鉴权。当 token 过期或连接断开时，CLI 会在重新连接前再次读取此文件。这样控制器无需重启 Pod 即可轮换 token。

## 步骤 3：创建 worker 池

你的 worker 镜像必须包含：

* 从 `https://cursor.com/install` 安装的 `cursor-agent`
* 已安装且在 `PATH` 中可用的 `git`
* 一个已克隆的仓库，配置好远程地址并作为工作目录

安装 CLI：

```bash
curl https://cursor.com/install -fsS | bash
```

在 `WorkerDeployment` Pod 内，使用 `--pool`、`--idle-release-timeout` 和控制器管理的 token 文件启动 worker：

```bash
cursor-agent worker \
  --pool \
  --idle-release-timeout 600 \
  --auth-token-file /var/run/cursor/token \
  start
```

`--pool` 会将每个 worker 注册到池分配中，每个 Cloud Agent 会话一次认领一个 worker。`--idle-release-timeout`（单位为秒）会在会话结束后让 worker 短暂保持存活以接收后续消息，然后以退出码 0 退出，以便 Pod 被替换。

> [!NOTE]
>
> 部署在 Kubernetes 上的 worker 支持与 [Team
> Pools](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#hooks) 相同的 hooks 模型。它们运行
> `.cursor/hooks.json` 中的项目 hook，在 Enterprise 计划下还支持团队 hook 和
> 企业管理的 hook。

`WorkerDeployment` 示例（按你自己的环境调整）：

下面的示例资源请求只是占位符。`1` CPU 和 `2Gi` 内存足以启动智能体进程，但你应根据预期运行的仓库、构建和测试工作负载来确定 worker 的规格。

```yaml
apiVersion: workers.cursor.com/v1
kind: WorkerDeployment
metadata:
  name: my-workers
  namespace: cursord
spec:
  auth:
    apiKeySecretRef:
      name: my-workers-api-key
      key: api-key
    workerContainerName: worker
  readyReplicas: 5
  template:
    metadata:
      labels:
        app: my-worker
    spec:
      containers:
        - name: worker
          image: YOUR_IMAGE
          command: ["cursor-agent"]
          args:
            - "worker"
            - "--pool"
            - "--idle-release-timeout"
            - "600"
            - "--worker-dir"
            - "/path/to/your/repo"
            - "--auth-token-file"
            - "/var/run/cursor/token"
            - "--management-addr"
            - "0.0.0.0:8080"
            - "start"
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 10
          resources:
            requests:
              cpu: "1"
              memory: 2Gi
```

应用该 WorkerDeployment：

```bash
kubectl apply -f workers.yaml
```

## 步骤 4：验证 worker 正在运行

检查 worker 池状态：

```bash
kubectl get wd -n cursord
```

```bash
NAME         READY   DESIRED   TOTAL   AVAILABLE   REVISION           AGE
my-workers   3       3         3       True        a1b2c3d4e5f6g7h8   2m
```

你的 worker 还应出现在 [Cloud Agents 仪表盘](https://grok.com/dashboard/cloud-agents) 的**自托管（Self-Hosted）**部分。

## 扩缩容

要更改 worker 数量，请更新 `WorkerDeployment` 中的 `readyReplicas`：

```bash
kubectl patch wd my-workers -n cursord --type merge \
  -p '{"spec":{"readyReplicas": 20}}'
```

控制器会分批扩缩容，并且**绝不会终止忙碌的 worker**。正在处理智能体工作的 Pod 会一直保留到其完成工作。

`readyReplicas` 是已弃用 operator 的热备规模控制项。当前的热备路径是 `cursor-agent worker controller --warm-idle`，它通过 `--spawn` hook 为每个缺失的空闲 worker 生成一个新 Pod，并且从不修补 `WorkerDeployment`。参见 [worker 控制器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#worker-controller) 和 [k8s-workers 模板](https://github.com/anysphere/k8s-workers)。

## 滚动更新

当你更改 Pod 模板（例如更新镜像、环境变量或资源限制）时，控制器会执行安全的滚动更新：

1. 分批创建新修订版本的 Pod
2. 等待它们就绪
3. 排空处于空闲状态的旧修订版本 Pod
4. 保留忙碌中的旧修订版本 Pod，直到它们完成工作

智能体会话绝不会被部署操作中断。

## Worker 标签

使用 [Grok Build worker 标签](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#labels) 让 worker 可按特定团队、仓库或环境选择。这些标签与 Kubernetes Pod 标签相互独立。它们通过 `--label` 标志传给 `agent` CLI，并控制哪些 worker 有资格处理给定的会话。

在 `WorkerDeployment` Pod 内，通过 worker 参数传入标签：

```bash
cursor-agent worker \
  --pool \
  --idle-release-timeout 600 \
  --auth-token-file /var/run/cursor/token \
  --label team=backend \
  --label env=production \
  start
```

用户在 Grok Build 的 Cloud Agents 下拉列表中选择要使用哪个 worker 池。

## 健康检查

`WorkerDeployment` 中的 `--management-addr` 标志会暴露健康检查端点，供 Kubernetes 的就绪探针和存活探针使用：

| 端点 | 200 | 503 |
|---|---|---|
| `/healthz` | 进程正在运行 | 从不 |
| `/readyz` | 已连接且空闲 | 正在启动，或正在运行会话 |

`/readyz` 端点是关键的集成点：

1. worker 启动并连接。`/readyz` 返回 200。
2. 会话认领该 worker。`/readyz` 翻转为 503。Kubernetes 将其从就绪池中移除并启动一个替代实例。
3. 会话结束。worker 以退出码 0 退出。控制器替换该 Pod 以维持 `readyReplicas`。

忙碌的 worker 绝不会被终止，即使在缩容或滚动更新期间也是如此。

## 相关

* [anysphere/k8s-workers](https://github.com/anysphere/k8s-workers)：当前的 Kubernetes 模板，基于 `cursor-agent worker controller --spawn` 构建
* [worker 控制器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#worker-controller)：先认领后生成（claim-then-spawn）与 `--warm-idle` 模式
* [池（Pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)
* [集成（Integrations）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/integrations)
* [Cloud Agents 概览](https://docs.grok.com/build/agents-window/cloud-agent)
* [服务账号](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)
