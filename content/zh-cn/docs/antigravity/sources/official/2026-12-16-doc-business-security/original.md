来源：https://antigravity.google/docs/business/security/
取文：2026-12-16，直接下载（页面地址加 .md 取 Markdown）

Google Cloud console

In Google Cloud–managed Gemini Enterprise, administrators centrally govern agent permissions, external network/MCP access, multi-agent capabilities, and compliance logging under **Gemini Enterprise > Settings > AI developer tools** ([Google Cloud settings reference](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings)).

Managing Antigravity in the Gemini Admin Console?

*   **Gemini Team plans, Workspace, and Google-hosted Gemini Enterprise**: Configure permission presets, browser/MCP allowlists, remote features, and allowed models in the **[Gemini Admin Console guide](https://antigravity.google/docs/business/gemini-admin-console)**.
*   **Google Cloud–only governance**: **VPC Service Controls**, self-serve **Cloud Audit Logs** (with CMEK on Cloud Logging buckets), and [Google Cloud compliance offerings](https://cloud.google.com/security/compliance) such as **HIPAA** require Google Cloud–managed [Gemini Enterprise](https://antigravity.google/docs/enterprise). _(Compliance logging for Gemini Enterprise in the Gemini Admin Console is enabled on request.)_
*   **Block personal accounts on your network** _(Gemini Enterprise and Google Cloud project deployments only)_: See [Prevent sign-in with personal Google Accounts](https://antigravity.google/docs/business/networking#prevent-sign-in-with-personal-accounts).

## Centralized Gemini Enterprise policies

Each administrator control in **Settings > AI developer tools**, its initial default, and the corresponding feature guide:

| Policy area | Google Cloud console setting | Default | Behavior and linked feature guide |
| --- | --- | --- | --- |
| **Workspace file boundary** | **Outside of file access policy** | `Deny` | Controls access to files outside the active workspace (`Deny`, `Always ask`, or `Allow`). _Switch to `Always ask` for approval prompts on external paths._ See [Permissions](https://antigravity.google/docs/permissions). |
| **Terminal & sandboxing** | **Terminal auto-execution mode** & **Sandbox mode** | `Require review` / `Disabled` | Require approval (`Require review`), isolate commands in the OS container (`Proceed in sandbox`), or enforce **Sandbox mode**. See [Terminal sandbox](https://antigravity.google/docs/sandbox). |
| **Browser agent** | **Browser access**, **Allowed URLs**, and **Browser JavaScript auto-execution mode** | `Disabled` | Enables [`/browser`](https://antigravity.google/docs/browser), restricts navigation to an explicit URL allowlist, and governs JavaScript execution (`Disabled`, `Request review`, `Allowed`). |
| **MCP servers** | **MCP servers** and **Allowed server configuration** | `Disabled` | Enables [Model Context Protocol (MCP)](https://antigravity.google/docs/mcp) and optionally enforces a JSON allowlist of `local_servers` and `remote_servers`. _(Required for ACP-based IDE extensions such as JetBrains IDEs and Android Studio)._ |
| **Plugins** | **Enable agent plugins** and **Enable the plugin marketplace** | `Enabled` | Governs [agent plugins](https://antigravity.google/docs/plugins) and the [plugin marketplace](https://antigravity.google/docs/marketplace) (App `v2.36.0+`, CLI `v1.5.16+`, plus MDM `admin_settings.json`). See [Configure plugin settings](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#configure-plugin-settings). |
| **Multi-agent commands** | **`/boost` command** and **`/teamwork` command** | `Enabled` | Governs [`/boost`](https://antigravity.google/docs/boost) (App `v2.18.0+`, CLI `v1.2.10+`) and [`/teamwork`](https://antigravity.google/docs/teamwork) + [`/swarm`](https://antigravity.google/docs/swarm) (`/swarm` requires App `v2.32.0+`, CLI `v1.5.7+`) to manage token usage. |
| **Audit and usage logging** | **Prompts and responses logging** and **Metadata logging** | `Disabled` | Records developer prompts/responses and third-party model token metadata in your Google Cloud project. Google never uses these logs for model training or human review. |

## Cloud Audit Logs and VPC Service Controls

Request and response audit logging

Store prompt, response, and token consumption logs directly inside your organization’s Google Cloud project for security and compliance reviews. [Configure logging](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/request-response-logging)

VPC Service Controls (VPC-SC)

Protect against data exfiltration by adding the Business AI Code API (`businessaicode.googleapis.com`), Discovery Engine API (`discoveryengine.googleapis.com`), and Gemini Platform API (`aiplatform.googleapis.com`) to your VPC-SC perimeter. [Configure VPC-SC](https://docs.cloud.google.com/gemini/enterprise/docs/use-vpc-service-controls)

## Developer-side permissions and human-in-the-loop controls

Within the boundaries set by your administrator, developers can layer local `Deny > Ask > Allow` rules across first-party Gemini and (where enabled) Anthropic Claude models.

### How admin ceilings map to client settings

| Management surface | How developer permissions work |
| --- | --- |
| **Google Cloud console** (`Settings > AI developer tools`) | Developers see individual file access, terminal auto-execution, and sandbox controls clamped to the administrator’s limits (rather than a bundled **Permission preset** or **Auto** mode). |
| **[Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console)** _(Gemini Team plans, Workspace, Google-hosted Enterprise)_ | The admin’s **Permission preset** (**Request Review**, **Auto** \[default\], or **Turbo**) acts as a ceiling in the Antigravity App (`v2.37.0+`); developers can pick that preset or a stricter one, and wildcard allow rules are stripped below **Turbo**. In Antigravity CLI (`agy`), `auto` mode isn’t available on org-managed accounts yet, so **Request Review** and **Auto** enforce sandboxed execution with prompts outside the sandbox and workspace. |
| **Unmanaged [Google Cloud pay-as-you-go](https://antigravity.google/docs/gemini-api)** | Developers can select any preset, including **Auto**, in the App (`v2.30.0+`) and CLI (`v1.5.6+`) when the [Terminal sandbox](https://antigravity.google/docs/sandbox) is available. |

### Local client configuration

*   **Antigravity App and IDE extensions**: Configure fine-grained `read_file`, `write_file`, `command`, `unsandboxed`, `read_url`, `execute_url`, and `mcp` rules under **Settings > General > Global Permissions** (or your extension’s permission settings).
*   **Antigravity CLI (`agy`)**: Run with `--sandbox` (`seatbelt` on macOS, `bubblewrap` on Linux, `AppContainer` on Windows), inspect plans first with [`/plan`](https://antigravity.google/docs/plan) (`--mode plan`), and manage rules via `/permissions` or `~/.gemini/antigravity-cli/settings.json`.

[Agent permissions](https://antigravity.google/docs/permissions)Full syntax and precedence rules for allow, ask, and deny access lists in the App and CLI.

[Terminal sandbox](https://antigravity.google/docs/sandbox)How OS-level sandboxing isolates shell commands, filesystem paths, and outbound network traffic.

[Workspace trust](https://antigravity.google/docs/workspace-trust)How Restricted Mode blocks untrusted repository customizations in the Antigravity App while keeping organization-managed customizations active.