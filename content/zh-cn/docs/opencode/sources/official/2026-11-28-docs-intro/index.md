---
title: "OpenCode 简介（Intro）"
linkTitle: "简介"
date: 2026-11-28
sourceUrl: "https://opencode.ai/zh/docs/"
altUrls: ["https://opencode.ai/zh/docs/.md", "https://opencode.ai/docs/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-14
tags: [产品形态, 运行环境]
products: [opencode]
updatedAt: "67cef7e6af"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/`，Markdown 版为 `/zh/docs/.md`），正文为官方中文原文，未翻译；标题取自页面原标题，个别英文标题加了中文括注。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），除此之外未改动正文。

**内容摘要**：OpenCode 是开源的编程智能体，提供终端界面、桌面应用和 Web 应用三种形态。CLI 支持 curl 脚本、Homebrew、npm、bun、pnpm、yarn、Vite+、AUR、mise 等安装方式，npm 包通过 postinstall 脚本选择对应平台的原生二进制，可执行脚本的包管理器要显式允许，mise 要求 2026.10.9 或更高版本；不支持 Windows 包管理器，桌面版单独提供 dmg、exe、deb、rpm 与 AppImage。运行环境为 macOS、Linux、Windows 的 ARM64 与 x64，x64 需要 SSE4.2 与 POPCNT，Intel Mac 还需要 AVX，并提供不带 AVX2 的 baseline 构建。Web 界面通过 `opencode pair` 生成一次性链接，5 分钟后过期；Docker 镜像使用 `ghcr.io/anomalyco/opencode:2.0.0` 这类带版本号的标签。模型可在 TUI 中用 `/connect` 接入，OpenCode Go 是每月 10 美元的订阅。

**保留理由**：明确了终端、桌面、Web 三种客户端形态的分工与各自的分发渠道，以及 x64 指令集、mise 版本这类硬性前提；Web 访问靠一次性短期配对链接而非常驻服务，是理解产品形态边界的一手材料。

---

OpenCode is an open source coding agent. It’s available as a terminal-based interface, desktop app, or web app.

## CLI

<CodeTabs
  id="install"
  label="Install method"
  tabs={[
    { label: "curl", code: "curl -fsSL https://opencode.ai/v2/install | bash" },
    { label: "homebrew", code: "brew install anomalyco/tap/opencode-v2" },
    { label: "npm", code: "npm install -g @opencode/cli" },
    { label: "bun", code: "bun install -g --trust @opencode/cli" },
    { label: "pnpm", code: "pnpm add -g --allow-build=@opencode/cli @opencode/cli" },
    { label: "yarn", code: "yarn global add @opencode/cli" },
    { label: "vite+", code: "vp install -g @opencode/cli" },
    { label: "aur", code: "paru -S opencode-beta" },
    { label: "mise", code: "mise use -g opencode" },
  ]}
/>

The npm package uses a postinstall script to select the native `opencode` binary for your platform. The Bun and pnpm commands
explicitly allow the required script; Vite+ requires no additional flag. The mise command requires mise 2026.10.9 or later;
older versions install OpenCode 1.

Windows package managers are not supported.

Download a standalone CLI binary for your platform.

- **macOS:** [Apple silicon](https://opencode.ai/update/api/latest/cli/opencode/opencode-darwin-arm64.zip) · [Intel](https://opencode.ai/update/api/latest/cli/opencode/opencode-darwin-x64.zip) · [Intel (baseline)](https://opencode.ai/update/api/latest/cli/opencode/opencode-darwin-x64-baseline.zip)
- **Windows:** [ARM64](https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-arm64.zip) · [x64](https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-x64.zip) · [x64 (baseline)](https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-x64-baseline.zip)
- **Linux (glibc):** [ARM64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-arm64.tar.gz) · [x64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64.tar.gz) · [x64 (baseline)](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64-baseline.tar.gz)
- **Linux (musl):** [ARM64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-arm64-musl.tar.gz) · [x64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64-musl.tar.gz) · [x64 (baseline)](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64-baseline-musl.tar.gz)

## Desktop

Download the latest OpenCode Desktop build for your platform.

- **macOS:** [Apple silicon](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-mac-arm64.dmg) · [Intel](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-mac-x64.dmg)
- **Windows:** [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-win-x64.exe) · [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-win-arm64.exe)
- **Linux (.deb):** [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-amd64.deb) · [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-arm64.deb)
- **Linux (.rpm):** [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-x86_64.rpm) · [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-aarch64.rpm)
- **Linux (AppImage):** [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-x86_64.AppImage) · [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-arm64.AppImage)

## Web

Access the OpenCode web interface with the `opencode pair` command.

```bash
$ opencode pair

  Open a link to connect. Links work once and expire in 5 minutes.

  http://127.0.0.1:49374/auth/connect/...
```

## Docker

Docker images use versioned tags, for example `ghcr.io/anomalyco/opencode:2.0.0`. See [Docker](https://opencode.ai/docs/cli/web#docker) to run
the server in a container.

## System requirements

OpenCode runs on macOS, Linux, and Windows, on ARM64 and x64 CPUs.

On x64, the CPU must support SSE4.2 and POPCNT: Intel Nehalem (first-generation Core i3, i5, and i7) or AMD Bulldozer
or newer. Intel Macs also need AVX (Sandy Bridge or newer). OpenCode does not run on older CPUs, such as Intel Core 2 or
AMD Athlon II and Phenom II, and there is no build for them. The install script and npm package stop with an error on
these CPUs.

The `baseline` downloads are for x64 CPUs without AVX2. The install script and npm package choose them automatically.

---

## Connect

OpenCode has built-in support for many LLM providers. You can connect to them
directly [in the TUI](https://opencode.ai/docs/cli/providers) with `/connect`.

See [Providers](https://opencode.ai/docs/providers) to configure custom providers.

If you'd like easy access to the best coding models, you can try out
[OpenCode Console](https://opencode.ai/docs/console).

You can also try [OpenCode Go](https://opencode.ai/docs/console/go), a $10/month subscription
plan that grants you access to the best coding models.

---

## Customize

Make OpenCode your own by editing the [OpenCode config](https://opencode.ai/docs/config), [loading plugins](https://opencode.ai/docs/plugins), [connecting MCP
servers](https://opencode.ai/docs/mcp-servers), or [creating commands](https://opencode.ai/docs/commands). For terminal interface themes and keybindings, see [CLI
settings](https://opencode.ai/docs/cli/config).

---

## Learn

If you are interested in an in-depth course on OpenCode, Boot.dev has created an excellent [AI Coding with
OpenCode](https://www.boot.dev/courses/learn-ai-coding) course in consultation with our team. All the information in the course is
free to read and watch, though some interactive features may require payment.
