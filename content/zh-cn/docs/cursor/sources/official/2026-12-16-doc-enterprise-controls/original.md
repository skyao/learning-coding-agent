来源：https://docs.grok.com/build/agents-window/enterprise/controls-by-surface
取文：2026-12-16，直接下载（页面地址加 .md 取 Markdown）

Controls by surface

Grok Build has two surfaces: the Agents Window (the desktop app, cloud agents, and the Grok Dashboard) and the Grok Build TUI (`grok`). Each has its own sign-in, policy file, and network hosts. This table lists where each control lives on each surface. To deploy the Grok Build TUI, see [Enterprise Deployments](https://docs.grok.com/build/enterprise).

| Control | Agents Window | Grok Build TUI |
| --- | --- | --- |
| Sign-in | Grok Build account, with [SSO (SAML or OIDC)](https://docs.grok.com/build/agents-window/account/teams/sso) | [`grok login`](https://docs.grok.com/build/enterprise#authentication): browser OIDC, device code, enterprise OIDC, external auth provider, or API key |
| User provisioning | [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim) and [organization groups](https://docs.grok.com/build/agents-window/enterprise/organization-groups) | Through your identity provider |
| Keep sign-in on your team | MDM `AllowedTeamId` policy ([identity and access](https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management#mdm-policies)) | [`force_login_team_uuid`](https://docs.grok.com/build/enterprise#restricting-login-methods) in `requirements.toml` |
| Managed policy | [MDM policies and `permissions.json`](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns) | [`/etc/grok/requirements.toml`](https://docs.grok.com/build/enterprise#system-level-policy-for-mdm-and-managed-deployments) |
| Data guarantee | [Privacy Mode](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance#privacy-mode-enforcement) | [Zero Data Retention](https://docs.grok.com/build/enterprise#zero-data-retention) |
| Sandbox and approvals | [Run modes and sandboxing](https://docs.grok.com/build/agents-window/enterprise/llm-safety-and-controls), enforced from the dashboard | [Sandbox](https://docs.grok.com/build/features/sandbox) and [permissions](https://docs.grok.com/build/features/permissions), pinned in `requirements.toml` |
| Audit and telemetry | [Audit logs](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs) and [OpenTelemetry export](https://docs.grok.com/build/agents-window/enterprise/opentelemetry-export) | Local session history in `~/.grok/` |
| Network hosts | [Combined network allowlist](https://docs.grok.com/build/agents-window/enterprise/network-configuration#combined-network-allowlist) | [Network requirements](https://docs.grok.com/build/enterprise#network-requirements), and the same combined allowlist |
