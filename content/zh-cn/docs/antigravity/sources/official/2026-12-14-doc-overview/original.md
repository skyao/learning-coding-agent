来源：https://antigravity.google/docs/overview/
取文：2026-12-14，直接下载（页面地址加 .md 取 Markdown）

Choose your Antigravity

Antigravity delivers native agentic assistance across purpose-built product surfaces, with dynamic reasoning controls, multi-agent orchestration, and enterprise-grade security. Evolved from the Agent Manager into a standalone desktop command center (Antigravity App) and web app ([Antigravity Web](https://antigravity.google.com)) alongside native terminal, editor, and programmatic SDK interfaces, Antigravity supports both synchronous interactive pair-programming and asynchronous cloud or background agent workflows independent of a single IDE. Select any surface below to explore live interface previews, core workflows, and quickstart paths:

## Antigravity App

### Overview

![Antigravity App workspace showing the left project sidebar, agent conversation with browser verification, message box with Gemini 4 Neon Medium, and the right-hand built-in browser displaying antigravity.google](images/img-01-b950de.png)

Main workspace: collapsible project rail on the left, chronological agent verification stream in the center, and the live built-in browser side panel on the right.

* **Sidebar and projects:** Switch repositories, start parallel threads, and manage Automations or Customizations. ([Projects guide](https://antigravity.google/docs/projects/))
* **Agent stream and browser verifier:** Follow file edits, test runs, and live /browser verification results chronologically in one stream. ([Browser guide](https://antigravity.google/docs/browser/))
* **Message box and Orchestrator:** Reference files with @, trigger / workflows, select Gemini 4 or Orchestrator, and set permissions. ([Models and routing](https://antigravity.google/docs/models/))
* **Built-in browser and side panel:** Preview live websites in the built-in browser, or switch tabs to inspect diffs, artifacts, and terminal output side by side. ([Side panel docs](https://antigravity.google/docs/side-panel/))

### Side panel and plans

![Antigravity App workspace showing Gemini 4 Neon (Medium) in the message box alongside the right-hand Overview panel with Review, Files, Terminal, Plugins, and Artifacts](images/img-02-09ce95.png)

Inspect Review diffs, Files, Terminal, Plugins, and generated Walkthrough or Implementation Plan artifacts in the unified Overview side panel.

* **Overview side panel and plugins:** Switch between Review, Files, Terminal, Plugins, and generated Artifacts in one right-hand rail. ([Side panel docs](https://antigravity.google/docs/side-panel/))
* **Implementation plans and walkthroughs:** Review structured Implementation Plans and Walkthrough artifacts directly beside the conversation stream. ([Artifacts guide](https://antigravity.google/docs/artifacts/))

### Implementation plans

![Antigravity App showing an Implementation Plan artifact with proposed code diff beside the conversation stream and Proceed approval button](images/img-03-b4820e.png)

Review proposed changes and inline code diffs in a structured Implementation Plan before clicking Proceed.

* **Review before execution:** Approve the plan with Proceed or leave inline comments to refine the approach before code changes run. ([Artifacts guide](https://antigravity.google/docs/artifacts/))
* **Proposed file diff:** Inspect exact route, test, and documentation changes side by side in the artifact viewer. ([Reviewing changes](https://antigravity.google/docs/review-changes/))

### Swarm board

![Antigravity App multi-agent Swarm board with parallel worker roster and shared feed](images/img-04-9740b0.png)

Coordinate specialist workers on a shared board while reviewing their workspace edits in real time.

* **Coordinator and task stream:** Fan out isolated package slices across specialist subagents and verifiers. ([Agent swarms](https://antigravity.google/docs/swarm/))
* **Shared Swarm board:** Audit live worker handoffs, verification gates, and completion status in real time. ([Swarm board docs](https://antigravity.google/docs/swarm/))

A standalone desktop application for launching, orchestrating, and inspecting autonomous agent teams with visual diff and plan inspection.

[Get started with Antigravity App](https://antigravity.google/docs/getting-started/) · [Desktop features guide](https://antigravity.google/docs/features/)

## Antigravity Web

### Cloud workspace

![Antigravity Web workspace showing the left navigation rail, cloud project selector, Set up my environment shortcut, and Gemini 4 Neon Medium in the message box](images/img-05-e66ccb.png)

Launch Remote Agents in an isolated, Google-managed cloud workspace from any desktop or mobile browser with Automations, Plugins, and Gemini 4 models.

* **Web workspace rail:** Start new cloud conversations, manage scheduled Automations, and browse Plugins directly in your browser. ([Remote Agents guide](https://antigravity.google/docs/remote-agents/))
* **Cloud project and message box:** Pick a cloud project, run /env-setup, choose Gemini 4 Neon, and adjust permissions in the browser. ([Remote Agents setup](https://antigravity.google/docs/remote-agents/#getting-started))
* **Settings and desktop handoff:** Manage cloud environment settings, install the desktop App anytime, or switch to connected local machines via Remote Control. ([Remote Control](https://antigravity.google/docs/remote-control/))

### Cloud projects

![Antigravity Web Create Project dialog with Add Resource open showing Google Drive, Upload Files, and GitHub connections](images/img-06-aaad5f.png)

Attach GitHub repositories, Google Drive files, or local file uploads to mount directly inside your cloud workspace.

* **Attach cloud resources:** Connect GitHub repositories, Google Drive files, or uploaded files that persist across conversations in your cloud project. ([Projects and resources](https://antigravity.google/docs/remote-agents/#projects-and-resources))
* **Model and permission controls:** Choose Gemini 4 models and permission presets per conversation directly from the browser message box. ([Permissions guide](https://antigravity.google/docs/permissions/))

### Plugins and Marketplace

![Antigravity Web Customizations Marketplace showing Featured Firebase alongside Google Workspace and Build with Google plugins](images/img-07-bbd0e1.png)

Browse and add Google Workspace and Build with Google plugins directly in Antigravity Web for immediate use in new cloud conversations.

* **Curated Marketplace plugins:** Install curated integrations with one click and switch between Marketplace and Installed customizations in the browser. ([Plugin Marketplace](https://antigravity.google/docs/marketplace/))
* **Google Workspace and Build with Google:** Connect Docs, Sheets, Slides, Drive, Calendar, Gmail, Gemini API, Firebase, and Android CLI directly inside Remote Agents. ([Build with Google](https://antigravity.google/docs/build-with-google/))

Run cloud Remote Agents directly at antigravity.google.com with no local installation, or connect to your desktop App and CLI sessions with Remote Control.

[Get started with Antigravity Web](https://antigravity.google/docs/getting-started?tab=web) · [Open web app](https://antigravity.google.com)

## Antigravity CLI

### Interactive session

![Antigravity CLI session showing the full Antigravity pixel logo, live tool stream, inline /btw side question, and Gemini 4 Argon status bar](images/img-08-1cdc75.png)

Run end-to-end tasks from your terminal with live file exploration, test output, and non-blocking /btw side questions.

* **Live agent tool stream:** Watch file reads, git history checks, and test runs execute chronologically inside your terminal. ([CLI commands](https://antigravity.google/docs/cli/reference/))
* **Mid-turn /btw side question:** Ask quick codebase questions mid-run without interrupting active commands or edits. ([/btw command](https://antigravity.google/docs/commands/btw/))
* **Execution mode and model:** Switch between accept-edits, auto, plan, and default modes alongside Gemini 4 reasoning effort. ([Execution modes](https://antigravity.google/docs/cli/modes/))

### Swarm TUI

![Antigravity CLI Swarm board inside the terminal showing multi-agent status and board posts](images/img-09-2cdb24.png)

Multi-agent Swarm coordination directly in your terminal with live member roster and message stream.

* **Terminal worker roster:** Track waiting and active workers directly inside SSH, tmux, or cloud shells. ([CLI agents](https://antigravity.google/docs/cli/commands/agents/))
* **Board feed and diff summary:** Inspect branch commits, exported APIs, and verifier sign-offs in the TUI. ([Swarm guide](https://antigravity.google/docs/swarm/))

A keyboard-first terminal client that runs Antigravity workflows in local shells, remote cloud environments, and SSH sessions.

[Get started with Antigravity CLI](https://antigravity.google/docs/getting-started?tab=cli) · [CLI reference manual](https://antigravity.google/docs/cli/reference/)

## For IDEs

### Agent panel

![Antigravity IDE editor tab alongside the right Agent conversation panel and model selector](images/img-10-c78c1d.png)

Chat with workspace context in the docked right Agent panel while keeping active source tabs open on the left.

* **Docked agent panel and prompt box:** Chat beside your code with active repository, Git branch, and Gemini 4 model controls. ([Agent side panel](https://antigravity.google/docs/ide/agent-side-panel/))
* **Open editor context:** Shares active editor tabs, cursor selections, and workspace diagnostics automatically. ([IDE extensions](https://antigravity.google/docs/ide/extensions/))

### Inline diff and review

![Antigravity IDE displaying inline diff changes with Accept/Reject controls, inline comment composer, and Agent summary panel](images/img-11-9c87b5.png)

Line-by-line Accept/Reject diff controls and anchored comment threads synchronized with the Agent side panel.

* **Inline change and comment thread:** Accept or reject individual changes inline or attach a targeted revision comment. ([Editor diff review](https://antigravity.google/docs/ide/review-changes-editor/))
* **Docked change summary:** Review aggregated file deltas (+81 -8) and accept all changes from the side panel. ([Agent side panel](https://antigravity.google/docs/ide/agent-side-panel/))

### Android Studio and ACP

![Android Studio showing Google Antigravity installed under Tools > AI > Agents alongside the right-hand Agent tool window with Gemini 4 Neon selected](images/img-12-3d04b7.png)

Run Antigravity natively inside Android Studio, JetBrains IDEs, Zed, and Xcode via Agent Client Protocol (ACP).

* **Native Android Studio setup:** Install Google Antigravity directly from Tools > AI > Agents beside your Gradle builds and Android emulators. ([Android Studio setup](https://antigravity.google/docs/ide/extensions/android-studio/))
* **ACP Agents tool window:** Connect Antigravity as an ACP agent inside Android Studio and JetBrains with explicit tool approvals. ([ACP integration](https://antigravity.google/docs/ide/extensions/acp/))

Editor extensions that embed agentic capabilities, inline completions, and side-panel interactions directly in your IDE.

[Get started with IDE extensions](https://antigravity.google/docs/getting-started?tab=ide) · [Supported extensions guide](https://antigravity.google/docs/ide/extensions/)

## Antigravity SDK

**`hello_agent.py`** (Python SDK · Least-privilege policy)

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy
 
async def main():
    config = LocalAgentConfig(
        policies=[policy.deny_all(), policy.allow("view_file")],
    )
    async with Agent(config) as agent:
        response = await agent.chat(
            "Summarize README.md and highlight the main entry points."
        )
        print(await response.text())
 
if __name__ == "__main__":
    asyncio.run(main())
```

Sample run output

$ python3 hello\_agent.py

\[policy\] policy.allow("view\_file") active • policy.deny\_all() enforcing read-only workspace access

src/server.py — HTTP API entrypoint and route handlers

tests/test\_api.py — Unit and integration suite for endpoint contracts

Actual quickstart code from the SDK guide: enforce explicit tool policies around an async workspace agent.

* **Explicit policy guardrails:** Combine policy.deny_all() with policy.allow("view_file") for least-privilege execution. ([SDK policies](https://antigravity.google/docs/sdk/policies/))
* **Async lifecycle context:** Manage startup, session state, and teardown cleanly via async with Agent(config). ([Agent lifecycle](https://antigravity.google/docs/sdk/lifecycle/))
* **Typed response streaming:** Await response.text() or stream structured tool events in CI pipelines. ([Structured output](https://antigravity.google/docs/sdk/structured-output/))

A programmatic Python SDK for building, customizing, and deploying autonomous AI agents and harnesses in your own applications and CI/CD pipelines.

[Get started with Antigravity SDK](https://antigravity.google/docs/getting-started?tab=sdk) · [Tools and skills API](https://antigravity.google/docs/sdk/tools/)

* * *

## Core agent capabilities

Every Antigravity surface runs on a shared, highly optimized agent harness co-trained with Gemini models, combining synchronous turn-by-turn code editing and tool execution with asynchronous background subagents, scheduled cron sidecars, and automated verification loops:

Frontier Gemini models

Gemini 4

Co-trained with Google DeepMind. Powering all local agents with frontier speed, configurable reasoning levels, and large context capacity across Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Argon, and Gemini 4 Hydrogen.

[Model specifications](https://antigravity.google/docs/models/)

Asynchronous subagents

Parallel execution

Delegate complex background tasks to concurrent subagents working across isolated Git worktrees without blocking your active terminal or editor session.

[Subagents guide](https://antigravity.google/docs/subagents/)

Visual artifacts

Verification loops

Track and verify agent output with structured visual reports, including interactive implementation plans, unified multi-file diffs, and browser session recordings.

[Artifact inspection](https://antigravity.google/docs/artifacts/)

Security by design

Bounded access

Enforce local execution safeguards with granular tool approval gates, workspace directory scoping, local proxying, and corporate VPC Service Controls.

[Permissions and security](https://antigravity.google/docs/permissions/)

Google platform integrations

Curated bundles of skills, MCP servers, and extensions engineered with product teams across Google—including Firebase, Android, Modern Web, Chrome DevTools, Flutter, Google Cloud Data, Maps, Science, and the Antigravity SDK.

[View all bundles](https://antigravity.google/docs/build-with-google/)[Plugin Marketplace](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)

* * *

## Frontier models and dynamic reasoning

Antigravity leverages Google DeepMind’s frontier Gemini models with dynamic reasoning controls. Adjust reasoning effort per conversation turn or delegate long-running tasks to autonomous [agent swarms](https://antigravity.google/docs/swarm):

### Interactive model and thinking level selector

Experience the model selector directly below. Antigravity lets you adjust reasoning depth and model speed dynamically per conversation turn.

[Model specs and limits](https://antigravity.google/docs/models/)

† Available with paid Google AI Pro plans or on trial with eligible premium devices. To switch to a paid Google AI Pro plan, [submit a request](https://one.google.com/support).

‡ In [Gemini Enterprise](https://antigravity.google/docs/enterprise/#supported-models-in-gemini-enterprise), Orchestrator only runs Gemini 4 Carbon (High) as the planner paired with Gemini 4 Hydrogen (High) as the executor; custom planner and executor selection is available on Google AI Pro and Google AI Ultra only.

Greyed-out models are shown for reference and require a paid Google AI Pro or Google AI Ultra plan. See [Plans](https://antigravity.google/docs/plans/) for details.

* * *

## Product comparison

Compare primary capabilities and execution environments across Antigravity surfaces:

AllCore workflowExtensibilitySecurity & enterprise

| Capability | 
App

 | 

Web

 | 

CLI

 | 

IDE Ext.

 | 

SDK

 |
| --- | --- | --- | --- | --- | --- |
| Desktop application |  |  |  |  |  |
| [Web application (antigravity.google.com)](https://antigravity.google/docs/remote-agents/) |  |  |  |  |  |
| [Remote Agents (cloud environment)](https://antigravity.google/docs/remote-agents/) |  |  |  |  |  |
| Terminal user interface (TUI) |  |  |  |  |  |
| [Editor extensions (VS Code, JetBrains, Android Studio, VS, Zed, Xcode, Eclipse)](https://antigravity.google/docs/ide/extensions/) |  |  |  |  |  |
| [Programmatic Python SDK](https://antigravity.google/docs/sdk/overview/) |  |  |  |  |  |
| [Remote control & headless execution](https://antigravity.google/docs/remote-control/) |  |  |  |  |  |
| [Workspace & Git worktree isolation](https://antigravity.google/docs/projects/) |  |  |  |  |  |
| [Agent swarms (/swarm)](https://antigravity.google/docs/swarm/) |  |  |  |  |  |
| [Teamwork orchestration (/teamwork)](https://antigravity.google/docs/teamwork/) |  |  |  |  |  |
| [Deep reasoning mode (/boost)](https://antigravity.google/docs/boost/) |  |  |  |  |  |
| [Interactive visual artifacts & diffs](https://antigravity.google/docs/artifacts/) |  |  |  |  |  |
| [Sandboxed Chromium browser automation](https://antigravity.google/docs/browser/) |  |  |  |  |  |
| [Custom skills (SKILL.md) & rule files](https://antigravity.google/docs/skills/) |  |  |  |  |  |
| [Model Context Protocol (MCP) clients](https://antigravity.google/docs/mcp/) |  |  |  |  |  |
| [Scheduled tasks & cron sidecars](https://antigravity.google/docs/sidecars/) |  |  |  |  |  |
| [Corporate SSO & BYOID (Workforce Identity)](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [Regional data residency (US & EU)](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [VPC Service Controls (VPC-SC)](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [Request, response & telemetry logging](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |

Capabilities are tailored to each surface's execution target. Remote Agents on Antigravity Web requires a personal Google Account on Google AI Pro or Google AI Ultra and supports cloud Automations (/automation), /swarm, and curated Marketplace plugins (local MCP client configs, local cron sidecars, and /teamwork apply to local surfaces). Enterprise features under IDE Ext. apply to Antigravity IDE extensions (GA in VS Code, Visual Studio, JetBrains, Zed, Xcode, and Eclipse; Preview in Android Studio).

[Features guide](https://antigravity.google/docs/features/)

* * *

## Documentation pillars

Explore the documentation across six core architectural pillars:

[

Start here

Get started

Install the Antigravity App, set up the CLI, integrate the SDK, and configure IDE extensions.

](https://antigravity.google/docs/getting-started/)[

Concepts and guides

Learn

Build AI engineering fundamentals (prompting, context, and agents), then follow step-by-step build guides.

](https://antigravity.google/docs/learn/)[

Extensibility

Extend

Author custom skills (`SKILL.md`), connect MCP servers, and define lifecycle hooks.

](https://antigravity.google/docs/skills/)[

Security

Enterprise

Corporate SSO and BYOID, regional data residency, VPC Service Controls, and Cloud Logging.

](https://antigravity.google/docs/enterprise/)[

Ecosystem

Build with Google

Firebase, Chrome DevTools, Android CLI, Dart and Flutter, Science, and Data Agent Kit skills.

](https://antigravity.google/docs/build-with-google/)[

Specs

Reference

CLI command manuals, models specifications, settings schemas, and API references.

](https://antigravity.google/docs/cli/reference/)

## Explore by use case

Jump from setup into end-to-end engineering, research, and team workflows across Antigravity App, CLI, IDE, and SDK.

[All 21 use cases→](https://antigravity.google/use-cases/)

*   *   App
    *   CLI
    *   IDE
    
    ### Frontend and live browser QA
    
    Build responsive UIs, then have the browser subagent click through flows, capture screenshots, and report console errors.
    
    Uses
    
    *   Browser subagent
    
    [View use case→](https://antigravity.google/use-cases/frontend/)[Browser use guide](https://antigravity.google/docs/browser/)
    
*   *   App
    *   CLI
    *   IDE
    *   SDK
    
    ### Full-stack and implementation plans
    
    Coordinate multi-file backend and frontend changes with reviewable implementation plans and inline diff reviews.
    
    Uses
    
    *   Implementation plan
    
    [View use case→](https://antigravity.google/use-cases/fullstack/)[Implementation plan guide](https://antigravity.google/docs/implementation-plan/)
    
*   *   App
    *   CLI
    *   SDK
    
    ### Legacy migrations and agent swarms
    
    Split framework upgrades and multi-module refactors across named swarm workers, with a verifier that runs your tests.
    
    Uses
    
    *   /swarm
    
    [View use case→](https://antigravity.google/use-cases/legacy-migrations/)[Swarm guide](https://antigravity.google/docs/swarm/)
    
*   *   App
    *   CLI
    *   IDE
    
    ### Automated testing and sandboxing
    
    Run test suites in an OS-level terminal sandbox that keeps agent commands away from your sensitive files.
    
    Uses
    
    *   Terminal sandbox
    *   /goal
    
    [View use case→](https://antigravity.google/use-cases/automated-testing/)[Terminal sandbox guide](https://antigravity.google/docs/sandbox/)
    
*   *   App
    *   CLI
    *   SDK
    
    ### Data pipelines and SQL engineering
    
    Write BigQuery SQL and dbt transformations with the Data Agent Kit bundle, then analyze results in Jupyter notebooks.
    
    Uses
    
    *   Notebooks
    *   MCP
    
    [View use case→](https://antigravity.google/use-cases/data-pipelines/)[Build with Google guide](https://antigravity.google/docs/build-with-google/)
    
*   *   App
    *   CLI
    *   IDE
    *   SDK
    
    ### Enterprise governance and team workflows
    
    Roll out across teams with a Gemini Enterprise license, centralized admin controls, and VPC Service Controls on Google Cloud.
    
    Uses
    
    *   Google Cloud
    
    [View use case→](https://antigravity.google/use-cases/enterprise/)[Enterprise guide](https://antigravity.google/docs/enterprise/)
