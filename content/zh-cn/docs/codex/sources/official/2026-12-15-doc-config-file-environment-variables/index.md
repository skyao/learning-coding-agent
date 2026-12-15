---
title: "Codex 文档：环境变量"
linkTitle: "环境变量"
date: 2026-12-15
originalTitle: "Environment variables"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/environment-variables"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：本页列出 Codex 直接读取的稳定公开环境变量，并说明不包含内部开发变量、测试变量以及用户通过 env_key 自行选择的提供商密钥名。核心位置变量有 CODEX_HOME（默认 ~/.codex，设置后目录必须已存在）和 CODEX_SQLITE_HOME（默认 CODEX_HOME，sqlite_home 配置优先）。还列出独立安装脚本使用的 CODEX_NON_INTERACTIVE 与 CODEX_INSTALL_DIR，以及认证和网络相关的 CODEX_API_KEY、CODEX_ACCESS_TOKEN、OPENAI_FEDERATION_RULE_ID、OPENAI_IDENTITY_TOKEN_FILE、OPENAI_WORKLOAD_IDENTITY_CONTEXT、CODEX_CA_CERTIFICATE 和 SSL_CERT_FILE。最后介绍诊断变量 RUST_LOG，并说明非交互模式下 codex exec 将消息直接输出而不写入单独的 TUI 日志文件。

**保留理由**：集中列出 Codex 直接读取的稳定环境变量、默认值与使用场景，是配置脚本、安装和自动化时的对照表。

---

环境变量

Codex 使用 `config.toml` 保存持久设置。环境变量用于作用于 shell 的覆盖、自动化密钥、安装程序行为或诊断。

本页列出 Codex 直接读取的稳定公开环境变量。不包含内部开发变量、测试变量，以及你通过 [`env_key`](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers) 自行选择的提供商专属密钥名。

## 核心位置

| 变量                | 使用者                                     | 默认值       | 描述                                                                                                                                                             |
| ------------------- | ------------------------------------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CODEX_HOME`        | CLI、IDE 扩展、app-server、安装程序        | `~/.codex`   | 设置 Codex 状态的根目录，包括配置、认证、日志、会话、技能和独立包元数据。如果设置它，该目录必须已经存在。 |
| `CODEX_SQLITE_HOME` | CLI 和 app-server 状态                     | `CODEX_HOME` | 设置由 SQLite 支持的状态存储位置。`sqlite_home` 配置选项优先。相对路径从当前工作目录解析。           |

关于存储在 `CODEX_HOME` 下的文件的更多信息，见[配置和状态位置](https://learn.chatgpt.com/docs/config-file/config-advanced#config-and-state-locations)。如果多个 Linux 主机打开同一批数据库，见[在 NFS 主目录下运行 Codex](https://learn.chatgpt.com/docs/environments/network-file-systems)。

## 安装程序变量

这些变量适用于从 `https://chatgpt.com/codex/install.sh` 和 `https://chatgpt.com/codex/install.ps1` 提供的独立安装脚本。

| 变量                    | 默认值                                                                              | 描述                                                                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CODEX_NON_INTERACTIVE` | `false`                                                                              | 设为 `1`、`true` 或 `yes` 可跳过安装程序提示。提示会使用默认回答，所以请在脚本化安装和更新时使用它，而不是首次运行设置。 |
| `CODEX_INSTALL_DIR`     | macOS/Linux 上为 `~/.local/bin`；Windows 上为 `%LOCALAPPDATA%\Programs\OpenAI\Codex\bin` | 更改可见的 `codex` 命令的安装位置。独立包缓存仍位于 `CODEX_HOME/packages/standalone` 下。 |

对于无人值守的安装，在运行下载的安装程序的 shell 中设置 `CODEX_NON_INTERACTIVE=1`：

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_NON_INTERACTIVE=1 sh
```

```powershell
$env:CODEX_NON_INTERACTIVE=1; irm https://chatgpt.com/codex/install.ps1 | iex
```

## 认证和网络

| 变量                               | 使用者                                           | 描述                                                                                                                                     |
| ---------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `CODEX_API_KEY`                    | Exec、评审、TypeScript SDK、远程 exec-server     | 向非交互式 Codex 进程提供 API 密钥。在运行由仓库控制的代码时，请内联设置它，而不是为整个作业统一设置。 |
| `CODEX_ACCESS_TOKEN`               | CLI、app-server、受信自动化                      | 为受信自动化提供 ChatGPT 或 Codex 访问令牌。要持久化登录，请将其通过管道传给 `codex login --with-access-token`。 |
| `OPENAI_FEDERATION_RULE_ID`        | 工作负载身份（Workload identity）                | 选择为工作负载配置的联合规则。 |
| `OPENAI_IDENTITY_TOKEN_FILE`       | 工作负载身份                                     | 指向包含当前 OIDC 令牌或 SPIFFE JWT-SVID 的文件的绝对路径。 |
| `OPENAI_WORKLOAD_IDENTITY_CONTEXT` | 工作负载身份                                     | 可选地提供有界的 JSON 标识符，用于客户端上报的审计归因。它不影响认证或授权。 |
| `CODEX_CA_CERTIFICATE`             | HTTPS、登录和 WebSocket 客户端                  | 指向 PEM CA 证书包，用于存在企业 TLS 拦截或私有根证书的环境。优先于 `SSL_CERT_FILE`。 |
| `SSL_CERT_FILE`                    | HTTPS、登录和 WebSocket 客户端                  | 当 `CODEX_CA_CERTIFICATE` 未设置时使用的备用 PEM CA 证书包路径。 |

对于提供商的 API 密钥，请在模型提供商配置中设置 [`env_key`](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers)。Codex 读取该配置指定的变量，所以变量名本身不是固定的 Codex 环境变量。

关于自动化密钥处理，见[使用 API 密钥认证](https://learn.chatgpt.com/docs/non-interactive-mode#use-api-key-auth)。关于访问令牌设置，见[访问令牌](https://learn.chatgpt.com/docs/enterprise/access-tokens)。

## 诊断

| 变量       | 使用者             | 描述                                                                                                             |
| ---------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `RUST_LOG` | CLI 和 app-server  | 控制 Rust 日志过滤和详细程度。除非你设置更详细的取值，否则 `codex exec` 默认输出 `error`。 |

`RUST_LOG` 接受诸如 `error`、`warn`、`info`、`debug` 和 `trace` 的值。它也接受更精细的 Rust 日志过滤器，例如 `codex_core=debug,codex_tui=debug`。

交互式 CLI 默认将诊断信息记录在有限的本地存储中，但明文 `codex-tui.log` 文件需要主动启用。当需要明文日志进行故障排查时，请显式设置 `log_dir`：

```bash
RUST_LOG=debug codex -c log_dir=./.codex-log
tail -F ./.codex-log/codex-tui.log
```

在非交互模式下，`codex exec` 直接内联打印消息，而不是写入单独的 TUI 日志文件。
