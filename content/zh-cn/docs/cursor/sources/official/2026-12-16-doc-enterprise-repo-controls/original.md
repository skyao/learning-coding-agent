来源：https://docs.grok.com/build/agents-window/enterprise/per-repository-controls
取文：2026-12-16，直接下载（页面地址加 .md 取 Markdown）

Per-repository controls

Some Grok Build controls live in a repository, some in a saved environment that covers a group of repositories, and some apply to the whole team. This page maps each control to its scope and links to the page that configures it. For controls by product surface, see [Controls by surface](https://docs.grok.com/build/agents-window/enterprise/controls-by-surface).

## Scopes

* **Repository.** A file committed to the repository, or a dashboard setting for one repository. It applies to everyone who works in that repository.
* **Repository group.** A [saved environment](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-resolution-order) for Cloud Agents. One environment covers one repository or a [group of repositories](https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments).
* **Team.** A dashboard setting that applies across the team's repositories.
* **Device.** A file your MDM tool places on each machine.
* **Organization.** A setting that covers every team in your Grok Build organization.

## Repository

| Control | Where it's set | Applies to |
| :--- | :--- | :--- |
| [Project rules](https://docs.grok.com/build/agents-window/rules#project-rules) | `.cursor/rules/` | The agent, in that repository |
| [Project hooks](https://docs.grok.com/build/agents-window/hooks#project-hooks-version-control) | `.cursor/hooks.json` | The editor in a trusted workspace, Cloud Agents, and Self-Hosted Machines |
| [Sandbox settings](https://docs.grok.com/build/agents-window/reference/sandbox#file-locations) | `.cursor/sandbox.json` | The sandbox for agent commands in that workspace |
| [Auto-review instructions](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review) | `autoRun` in `.cursor/permissions.json` | Auto-review in that project |
| [Environment configuration](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-resolution-order) | `.cursor/environment.json` | Cloud Agents on single-repository runs with no saved environment, and saved environments that point at the file |
| [Bugbot repository settings](https://docs.grok.com/build/agents-window/bugbot#configuration) | Bugbot dashboard, per repository | Whether Bugbot reviews the repository, reviewer allow and deny lists, and run once per PR |
| [Bugbot config file](https://docs.grok.com/build/agents-window/bugbot#repository-config-file) | `.cursor/config/bugbot.yaml`, read from the PR's base branch | Bugbot triggers, effort, PR summaries, and Autofix mode for that repository |
| [Bugbot project rules](https://docs.grok.com/build/agents-window/bugbot#project-rules) | `.cursor/BUGBOT.md`, at the root and in subdirectories | Bugbot reviews of that repository |

## Repository group

| Control | Where it's set | Applies to |
| :--- | :--- | :--- |
| [Environment network access](https://docs.grok.com/build/agents-window/cloud-agent/security-network#environment-level-settings) | The saved environment's network access mode and allowlist | Cloud Agents that use the environment |
| [Environment secrets](https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-scoped-secrets) | The saved environment's secrets | Every repository in the environment, and no other environment. They never reach Self-Hosted Machines |

## Team

| Control | Where it's set | Applies to |
| :--- | :--- | :--- |
| [Repository blocklist and allowlist](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#repository-blocklist-and-allowlist) | **Blocklist / allowlist** on the team's **Security** page, with file patterns for each listed repository | The editor and the CLI. Not Cloud Agents, automations, or Bugbot |
| [Team network policy](https://docs.grok.com/build/agents-window/security/network-controls#agent-network-access) | The team's **Network access control** lists on the **Security** page, and its Cloud Agent **Network access policy** | The sandbox, and Grok Build-hosted Cloud Agents |
| [Team and personal secrets](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#secrets) | The **Secrets** tab of the Cloud Agents dashboard, or the Cloud Agents API. A secret version can be limited to named repositories | Cloud Agents, in every repository or only the named ones |
| [Team rules](https://docs.grok.com/build/agents-window/rules#team-rules) | [Rules](https://grok.com/dashboard/rules) in the dashboard. A glob pattern can limit a rule to matching files | The agent, across all the team's repositories |
| [Team hooks](https://docs.grok.com/build/agents-window/hooks#cloud-distribution-enterprise-only) | [Hooks](https://grok.com/dashboard/rules/hooks) in the dashboard, on Enterprise | Team members' desktop apps, and Cloud Agents |
| [Team Auto-review configuration](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review) | The team dashboard | Auto-review for every member |
| [Bugbot team rules](https://docs.grok.com/build/agents-window/bugbot#team-rules) | Bugbot Automations | Bugbot reviews of every enabled repository |

## Device and organization

| Control | Where it's set | Applies to |
| :--- | :--- | :--- |
| [MDM hooks](https://docs.grok.com/build/agents-window/hooks#mdm-distribution) | `/etc/cursor/hooks.json` on Linux and WSL, `/Library/Application Support/Cursor/hooks.json` on macOS, `C:\ProgramData\Cursor\hooks.json` on Windows | Grok Build on that machine |
| [Protected Git Scopes](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#protected-git-scopes) | The [Integrations](https://grok.com/dashboard/integrations) tab, for one Git organization, group, or namespace | Cloud Agents, automations, and Bugbot on that scope's repositories. Only your organization's teams can use them |

## How scopes combine

When a control is set at more than one scope, these rules decide what applies:

* **Rules.** Team rules, project rules, and user rules all apply. When guidance conflicts, team rules win, then project rules. See [Team rules](https://docs.grok.com/build/agents-window/rules#team-rules).
* **Hooks.** Hooks from every source run. Any `deny` wins over `ask`, and `ask` wins over `allow`. See [Configuration](https://docs.grok.com/build/agents-window/hooks#configuration).
* **Sandbox settings.** The repository's `sandbox.json` takes priority over the per-user file. Team admin policies layer on top, and neither file can weaken them. See [File locations](https://docs.grok.com/build/agents-window/reference/sandbox#file-locations).
* **Auto-review instructions.** The user and project files merge. A team Auto-review configuration replaces both. See [Configuring auto-review](https://docs.grok.com/build/agents-window/agent/security/run-modes#configuring-auto-review).
* **Bugbot settings.** The PR author's personal overrides come first, then `.cursor/config/bugbot.yaml`, then the dashboard. The file can lower the Autofix mode but can't raise it. See [Repository config file](https://docs.grok.com/build/agents-window/bugbot#repository-config-file).
* **Cloud Agent network access.** A locked team policy applies to every member and every saved environment. Without a lock, an environment's own mode applies, then the member's setting, then the team default. See [Network access](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access).
* **Secrets.** An agent gets the most specific value: values passed when the agent starts, then environment secrets, then personal secrets, then team secrets. See [Which value an agent gets](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#which-value-an-agent-gets).
* **Repository list.** The team keeps one list at a time, a blocklist or an allowlist. See [Choose a mode](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#choose-a-mode).

## Related

* [Controls by surface](https://docs.grok.com/build/agents-window/enterprise/controls-by-surface)
* [Security and privacy hardening](https://docs.grok.com/build/agents-window/enterprise/security-hardening)
* [Models and integrations](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management)
* [Network controls](https://docs.grok.com/build/agents-window/security/network-controls)
