来源：https://cursor.com/changelog
取文：2026-12-15，直接下载各条目页并合并

## 2026-07-17· Improvements to Cursor in Slack

Cursor in Slack now shares a plan before it starts, runs in multi-repo environments, and can work across channels and threads.

### Interaction improvements

Cursor now responds with a plan before it begins, so you can jump in and redirect early. As it works, it updates its status so you can follow each step.

[视频：演示（Mux 播放 ID G7M029yluJu7VAA5xnlClj1JSkWqZTIytpGAWTBSFLlE）](https://stream.mux.com/G7M029yluJu7VAA5xnlClj1JSkWqZTIytpGAWTBSFLlE.m3u8)

We also refined how Cursor's responses look in Slack. In-message buttons are gone, replaced by compact footer links. Tables, PRs, and artifacts now render more cleanly.

### Multi-repo environment support

From Slack, Cursor can now start in a named multi-repo environment instead of a single default repository. If your frontend, backend, and shared code live in separate repos, Cursor reads your request and targets the environment that gives it access to all of them.

Mid-task, when Cursor needs a repo outside the current environment, it prompts you with a **Switch repository** button. Click it, choose the repo or environment, and Cursor picks up right where it left off.

### Cross-channel workflows

Cursor can now read from and send messages to other Slack channels and threads. During a task, it can pull context from elsewhere in the workspace and post updates back in the original thread or the relevant channel.

Learn more in our [Slack docs](https://cursor.com/docs/integrations/slack).

## 2026-07-10（3.11）· Side Chats and Conversation Search

This release makes it easier to stay in flow with side chats that run alongside your main chat, the ability to search agent transcripts, and simplified project and repo pickers.

### Side chats

Open a side chat to ask questions, explore ideas, and investigate tangents without interrupting your main agent conversation. Use `/side`, `/btw`, or the plus button at the top of the chat panel to create a new side chat that has context from the main chat.

[视频：演示（Mux 播放 ID 5IkbKCOVKY5RC64jxeoJA9up4GBrFzZyvNY9aU8DfUU）](https://stream.mux.com/5IkbKCOVKY5RC64jxeoJA9up4GBrFzZyvNY9aU8DfUU.m3u8)

Each side chat is a durable, full agent conversation that you can follow up on, revisit later, and at-mention to pull context back into the main thread.

By default, side chats focus on reading, searching, and answering. Use them to ask clarification questions, research alternatives without committing to a pivot, and sanity-check a decision while the main agent continues running.

### Conversation search

Find past agent chats faster with search results that go beyond names and PR numbers. In the [Agents Window](https://cursor.com/docs/agent/agents-window), you can search agent transcripts from the command palette (Cmd+K). Cursor builds a local search index that scales search to thousands of conversations with snappy performance.

[视频：演示（Mux 播放 ID PDpm5u01jR602rieY3iUTG80000i8r5bqtDLGIFRPq3vMOE）](https://stream.mux.com/PDpm5u01jR602rieY3iUTG80000i8r5bqtDLGIFRPq3vMOE.m3u8)

You can also search within an existing conversation using Cmd+F. Jump between matches, see a match counter, and keep searching as you scroll through long transcripts.

### Redesigned project and repo pickers

We've simplified the project and repo pickers and made them more powerful. You can now stay in the picker for workflows that used to send you elsewhere. For example, you can create a project and connect GitHub, GitLab, or Azure DevOps without leaving the picker.

![Redesigned project and repo pickers](images/img-01-4f2021.png)

Search is now scoped to where you're working—This Computer, Cloud, or a specific remote machine—instead of one global search box. You can also remove projects from Recents with one click.

### New cloud agent hooks

Cloud agents already support team hooks around tool execution and file/shell work. We've added new hooks that let you observe and control the agent conversation itself: prompts, responses, thinking, subagents, compaction, and turn completion. See all the supported hooks in our [docs](https://cursor.com/docs/hooks#cloud-agent-support).

New hooks like `beforeSubmitPrompt`, `afterAgentResponse`, `afterAgentThought`, `stop`, `subagentStart`, and more allow you to better observe output and reasoning, control subagents, and build self-correcting loops with cloud agents.

#### Picker Improvements↓↑

- Improved repo picker grouping with options under No Repo, On This Computer, and Cloud.
- Added the "Run on" picker that shows where your agent can run (Cloud, This Computer, or Remote Machines) and drills into the relevant choices (environments, local options, and so on) from there.
- The branch picker opens on your default branch and recently used branches instead of a long flat list, with search for everything else.
- Removed the Home concept so working without a repo is an explicit No Repo choice.
- Combined all remote options—your machines, team pools, and existing remote workspaces—into one searchable Remote Machines menu.
- Multi-repo and multi-root selection is a Select Multiple toggle inside the Cloud and This Computer flyouts, replacing the separate Set Up Workspace builder.
- Moved search to the top of the menu.
- Simplified the footer.
- Added the ability to find the No Repo option by typing `none` or `no repo`.
- If a repo exists only in the cloud, the picker suggests cloning it locally.
- Added clearer section dividers.
- Added folder icons with a small cloud badge for cloud repos.
- Removed redundant `Current` tag in the branch list.

## 2026-06-30（3.10）· MCPs and Organizations in Team Marketplaces

We've expanded [team marketplaces](https://cursor.com/docs/plugins#team-marketplaces) to support Team MCPs and organization groups.

### Team MCPs in team marketplaces

Admins can now configure Team MCP servers once and distribute them across cloud agents, the agents window, IDE, and CLI.

When an admin sets up Team MCP servers for cloud agents, they can make those same servers available in a team marketplace from **Dashboard -> Plugins & MCPs**. This allows members of the team to install approved integrations locally without configuring servers themselves.

Learn more in the docs on [migrating existing Team MCPs](https://cursor.com/docs/plugins#migrate-existing-team-mcps).

![Team MCP servers](images/img-02-5605b3.png)

### Marketplace access by organization group

Team marketplaces now support [organization groups](https://cursor.com/docs/enterprise/organization-groups), in addition to team-level SCIM directory groups.

![Marketplace organization groups](images/img-03-b1bdfb.png)

Under **Dashboard -> Plugins & MCPs -> Team Marketplaces**, restrict marketplace access to specific organization groups. Marketplaces that already use SCIM directory groups keep that configuration.

Get started in the [Cursor dashboard](https://cursor.com/dashboard/plugins#team-marketplaces).

## 2026-06-29（3.9）· Cursor Mobile App for iOS

[Cursor for iOS](https://cursor.com/blog/ios-mobile-app) is now available in public beta on all paid plans. Launch and manage always-on agents from anywhere.

### Cloud agents on mobile

Open the Cursor mobile app, choose a repo, and launch an agent the same way you would on the desktop app. Pick any frontier model, describe ideas out loud with voice input, and use slash commands to guide Cursor in the right direction.

[视频：演示（Mux 播放 ID k02evwO6uTUuoOpHEsBf1jXOKXVJjpMjwmEUNH73u4Ok）](https://stream.mux.com/k02evwO6uTUuoOpHEsBf1jXOKXVJjpMjwmEUNH73u4Ok.m3u8)

Cloud agents run in isolated virtual machines with full development environments to test, verify, and demo work. Move sessions from local to cloud to keep them running with your laptop closed.

### Remote Control

Use [Remote Control](https://cursor.com/docs/cloud-agent/mobile#remote-control) in the [Agents Window](https://cursor.com/docs/agent/agents-window) to take an agent you're running on your computer and keep directing it from your phone.

![Remote Control](images/img-04-5a2dbd.png)

You can also turn on a setting to keep your computer awake, so your machine stays reachable while you're away from your desk.

On Teams and Enterprise plans, admins must enable Remote Control from the [Cursor Dashboard](https://cursor.com/dashboard/cloud-agents#self-hosted).

### Live Activities and push notifications

Track the status of your agents with Live Activities on your lock screen. Get push notifications when an agent finishes, needs input, or is ready for review.

[视频：演示（Mux 播放 ID TMt8xmjagCV34mM2E6emVBIdej9rd21hx9SejUyOfc00）](https://stream.mux.com/TMt8xmjagCV34mM2E6emVBIdej9rd21hx9SejUyOfc00.m3u8)

### Artifacts and SCM

Review demos, screenshots, logs, and diffs from your phone. Leave follow-up instructions, or merge the PR directly from the app.

[视频：演示（Mux 播放 ID vyddUx02kZZ02ICVmUaO1J02RjmvSpUudh33OcvA6GKL4g）](https://stream.mux.com/vyddUx02kZZ02ICVmUaO1J02RjmvSpUudh33OcvA6GKL4g.m3u8)

[Download Cursor for iOS](https://apps.apple.com/app/cursor/id6767085653) to start building from your phone. Read our [announcement](https://cursor.com/blog/ios-mobile-app) or the [docs](https://cursor.com/docs/cloud-agent/mobile) to learn more.

## 2026-06-22（3.9）· Customize Cursor

Plugins, skills, and MCPs let you customize Cursor for your workflows. The new Customize page brings them into one place.

You can now add and manage plugins, skills, MCPs, subagents, rules, commands, and hooks at the user, team, or workspace level, and even bring your own custom MCPs.

### Marketplace leaderboard

Cursor now shows you a leaderboard of the most popular plugins, skills, and MCPs across your team.

Add any to your setup with one click from the new Customize page and extend Cursor for your workflow.

[视频：演示（Mux 播放 ID rj49SalEEl2ulJRGmTh49YBIwkzze6x003RiIl1tjX1M）](https://stream.mux.com/rj49SalEEl2ulJRGmTh49YBIwkzze6x003RiIl1tjX1M.m3u8)

### Plugin canvases

Plugins now support prebuilt canvases: shared setup templates your team can open and reuse.

Use the Hex Canvas to build data visualizations.

[视频：演示（Mux 播放 ID 7rqjJMDJpd602MAgostuzZn1nvokponLGkxNrw5W67aI）](https://stream.mux.com/7rqjJMDJpd602MAgostuzZn1nvokponLGkxNrw5W67aI.m3u8)

Use the Atlassian Canvas to see a realtime view of all our issues, projects, and documents.

[视频：演示（Mux 播放 ID I3GyngcFl8BbSlR4Uhr01hqpMiVvrGT2BXjsYZjos5PU）](https://stream.mux.com/I3GyngcFl8BbSlR4Uhr01hqpMiVvrGT2BXjsYZjos5PU.m3u8)

### New Team Marketplaces

[Team marketplaces](https://cursor.com/docs/plugins#team-marketplaces) now support imports of plugin repositories from GitLab, BitBucket, or Azure DevOps so you easily add plugins and distribute them to your team.

Learn more in our [docs](https://cursor.com/docs/customize-cursor).

## 2026-06-18（3.8）· Improvements to Cursor Automations

Cursor Automations save you time by automating repetitive tasks with always-on agents. This release introduces the **/automate** skill, new triggers for GitHub and Slack, and support for computer use.

### /automate skill

Use **/automate** to create an automation directly in your local agent session.

Describe the task you want to automate in plain language and Cursor will configure the triggers, instructions, and tools for you.

[视频：演示（Mux 播放 ID 3UhuvYSWyoretciRs529PNCPydthFi302c5yleSogNzk）](https://stream.mux.com/3UhuvYSWyoretciRs529PNCPydthFi302c5yleSogNzk.m3u8)

### An emoji trigger for Slack

React to any Slack message with a designated emoji to kick off an automation. At Cursor, we use this to trigger specific automations right from Slack.

[视频：演示（Mux 播放 ID XQXNrnlQJ39K68eP1xR1pg1HtLtiCeRQhK7bABThTV4）](https://stream.mux.com/XQXNrnlQJ39K68eP1xR1pg1HtLtiCeRQhK7bABThTV4.m3u8)

### New GitHub triggers

Automations now support five additional GitHub triggers:

- **Issue comment:** when a comment is made on a non-PR issue
- **PR review comment:** when an inline comment is left on a pull request diff
- **PR review submitted:** when a PR review is submitted
- **Review thread updated:** when a review thread on a pull request is marked resolved or unresolved
- **Workflow run completed:** when a GitHub Actions workflow run finishes on a pull request or branch

We've added new templates for [triaging failed GitHub actions](https://cursor.com/marketplace/automations/triage-github-workflow-failures) and [auto-fixing PR review comments](https://cursor.com/marketplace/automations/autofix-pr-review-comments) to the [Cursor Marketplace](https://cursor.com/marketplace) to help you get started.

### Computer use tool for automations

Cloud agents kicked off by automations can now use their own computers to produce demos or artifacts of their work.

The computer use tool is enabled by default for every automation, just tell the agent to include a demo of its work in your instructions.

To get started, update to the latest version of Cursor. Learn more in our [docs](https://cursor.com/docs/cloud-agent/automations).

#### Improvements (3)↓↑

- Automations can now be saved in an incomplete state, so you can navigate away to set up an MCP auth without losing your progress
- Automations can now open PRs by default; so you no longer have to specify that tool in the UI
- You can now delete memory files in the UI, or prompt your automation to delete outdated memories when it runs

## 2026-06-17（3.7）· Cloud Environment Setup and Cloud Subagents in Agents Window

This release introduces updates to [cloud agents](https://cursor.com/docs/cloud-agent) in the [Agents Window](https://cursor.com/docs/agent/agents-window) of the Cursor desktop app.

### Cloud environment setup

Cursor can now help you set up your dev environment in the cloud in less than 10 minutes. You can watch the agent's progress in a shared terminal session as it handles setup tasks like installing dependencies.

Your environment is captured in a reusable snapshot, so future cloud agents start up faster with the ability to test changes by running your software. It can iterate over long time horizons until outputs are verified. This benefits your entire team when committed to `.cursor/environment.json`.

![Cloud environment setup](images/img-05-c736b6.png)

### Cloud subagents with /in-cloud

Use `/in-cloud` to spin up a cloud subagent in its own VM to work on the next task you submit. It runs on its own VM and branch, so your local workspace stays clean and responsive.

This is especially useful for isolating long-running or parallel work like fixing CI, investigating an issue, or exploring a codebase while you keep working locally.

[视频：演示（Mux 播放 ID 4ZTyAo008b68KOgo6OijUvPmBHdHLN9d02n8wqlZMRekI）](https://stream.mux.com/4ZTyAo008b68KOgo6OijUvPmBHdHLN9d02n8wqlZMRekI.m3u8)

You can also ask a cloud subagent to babysit a PR by clicking on the quick-action pill or using `/babysit`. The cloud agent will iterate remotely to prepare your PR for merge without tying up the local session.

The cloud subagent can run in the background without interrupting the parent agent, which can continue to run locally or in the cloud.

### Handoff between local and cloud

Move agent sessions more reliably between your local computer and the cloud. You can offload long-running work from your machine and run as many cloud agents in parallel as you want. Pull a cloud agent back down to local to test changes yourself.

![Handoff between local and cloud](images/img-06-87d809.png)

## 2026-06-10· Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs

The average review time for Bugbot is now ~90 seconds, down from ~5 minutes. Bugbot also finds 10% more bugs per review on average — 0.62, up from 0.56 — and costs ~22% less per run.

![Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs per review.](images/img-07-ff1fcd.png)![Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs per review.](images/img-08-4b3a41.png)

These performance gains are made possible by progress we've made training Composer 2.5, which now powers Bugbot. Bugbot respects model block lists, and speed and performance can vary depending on your configuration.

### Run Bugbot before you push

You can now run [Bugbot](https://cursor.com/docs/bugbot#run-in-your-agent) and [Security Review](https://cursor.com/docs/security-review#run-in-your-agent) with `/review` before pushing code. `/review` prompts you to choose which agents to run, or use `/review-bugbot` and `/review-security` directly.

`/review` also syncs with Bugbot on GitHub and GitLab. If you run `/review` and then open a PR with the same diff, Bugbot recognizes it, skips the review, and leaves a comment noting it has already reviewed that diff.

Available in Cursor 3.7+ and on [cursor.com/agents](https://cursor.com/agents), with support in CLI coming soon.

[视频：演示（Mux 播放 ID pKigsAZyN4kUTQLa9fNtjvI39wrqWh00KpayOD4jrd8o）](https://stream.mux.com/pKigsAZyN4kUTQLa9fNtjvI39wrqWh00KpayOD4jrd8o.m3u8)

### Only review what's new in your PR

You can now configure Bugbot to only review what's new since the last review, keeping feedback focused on your latest updates.

Learn more in our [docs](https://cursor.com/docs/bugbot).

## 2026-06-05（3.7）· Design Mode Improvements

With Design Mode in the Cursor browser, you can click, draw, or describe changes by voice to help agents update your UI.

### Multi-select elements

Click on two or more elements together in the browser. Cursor sees the selected elements, their code, the surrounding layout, and the visual relationships on the page.

[视频：演示（Mux 播放 ID Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ）](https://stream.mux.com/Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ.m3u8)

Ask the agent to make one match the other, remove repeated content, or adjust a group of components at once.

### Voice input

Narrate changes through the Design Mode overlay. The mic stays available while an agent is mid-run, so you can queue the next change by voice without waiting for the previous one to finish.

[视频：演示（Mux 播放 ID rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo）](https://stream.mux.com/rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo.m3u8)

## 2026-06-04· Custom stores, custom tools, and auto-review for the Cursor SDK

We've shipped a batch of new functionality across the [TypeScript](https://cursor.com/docs/sdk/typescript) and [Python](https://cursor.com/docs/sdk/python) SDKs. You can now choose how agent and run metadata is persisted, expose your own functions to the agent as tools, route local tool calls through auto-review, and nest subagents to any depth. This release also brings a set of reliability, performance, and platform fixes that make local and cloud SDK agents easier to run in production scripts, CI, and custom integrations.

### Custom tools

You can now hand the local agent your own tools by passing function definitions through `local.customTools`, on `Agent.create()` or per `send()`. The SDK exposes them to the agent through a built-in MCP server called `custom-user-tools`, so the model calls your code through the same path and the same permission gate as any other MCP tool.

Before this, exposing a custom capability meant standing up your own stdio or remote HTTP MCP server and wiring it into the agent. Now a function definition is enough. Custom tools are also visible to every subagent of a parent agent, so a tool you define once is available throughout the whole run.

### Auto-review

By default, a local SDK agent runs tool calls without asking for approval, since there's no human in the loop in a headless run. Set `local.autoReview` to route those calls through [auto-review](https://cursor.com/docs/agent/security/run-modes) instead. A classifier decides which calls run automatically and which to hold back, rather than bypassing review entirely.

You steer that classifier with natural-language instructions in [`permissions.json`](https://cursor.com/docs/reference/permissions). The `autoRun.allow_instructions` field describes call shapes to lean toward allowing, and `autoRun.block_instructions` describes the ones to hold for review. For example, you can allow read-only inspections of build artifacts while always pausing on destructive operations like deletes.

```
{
  "autoRun": {
    "allow_instructions": [
      "Read-only inspections of build artifacts under ./dist are fine."
    ],
    "block_instructions": [
      "Always pause delete operations so I get a chance to review them."
    ]
  }
}
```

### JSONL and custom stores

Both SDKs persist agent and run metadata so you can resume an agent after a process restart. Until now, that store was SQLite. You can now opt into a JSONL store instead, which writes a plain, append-only file you can read, diff, and check into version control. Both `SqliteLocalAgentStore` and `JsonlLocalAgentStore` are exported directly.

If neither default fits your setup, implement the public `LocalAgentStore` interface and pass it through `local.store`. Build an in-memory store for ephemeral CI runs, or back persistence with Postgres when you want agent state to live next to the rest of your application data. The Python SDK exposes host, JSONL, and composed JSONL stores through the bridge.

### Nested subagents

Subagents can now spawn their own subagents, and so on. A reviewer subagent can delegate to a test-writer, which can delegate further, with each level keeping its own prompt and model. There's nothing to turn on; a subagent session registers the executor it needs to call `Task`, so nesting works automatically for any agent that defines subagents.

### Reliability, performance, and platform improvements

This release also includes a batch of quality-of-life fixes across both SDKs.

#### Reliability↓↑

- **Run correlation**: Every `send()` now carries a platform-generated `requestId`, exposed on `Run` and `RunResult` and persisted across the in-memory, SQLite, and JSONL stores. Tie a script or CI run to backend logs, analytics, and support threads without inferring it from `agentId`.
- **Reliable `wait()` on local runs**: Local runs no longer resolve `wait()` before the terminal result is written. Hydration keeps refreshing until the run reaches a final state, so automation reads a complete result.
- **Safe checkpoints on dispose**: Disposing a local agent no longer removes checkpoint data when a root reference is missing but checkpoint blobs still exist. The agent directory is only cleared when there's genuinely nothing left to keep.
- **Cloud streaming over HTTP/1.1**: Cloud agent sessions now stream correctly on HTTP/1.1 transports used by some proxies, older Node fetch stacks, and certain CI images. HTTP/2 behavior is unchanged.

#### Performance and packaging↓↑

- **Lighter import**: Importing `@cursor/sdk` no longer eagerly loads the full local agent stack. Cloud-only and type-only consumers skip the local runtime cost until the first local call, with no API change. The first local call pays a one-time import, then stays cached.
- **Self-contained TypeScript types**: Published `.d.ts` files no longer reference unpublished workspace packages. This fixes `TS2305` and `TS2307` errors under `skipLibCheck: false` and silent `any` on stream types like `TurnEndedUpdate`.
- **Bundled ripgrep**: Local shell runs use the bundled platform `rg` binary without modifying your global `PATH`. On Windows, prepending ripgrep no longer clobbers the `Path` variable.

#### Models↓↑

- **Composer 2 routes to Composer 2.5**: SDK clients still pinning retired `composer-2` slugs are routed to Composer 2.5 automatically, keeping fast variants intact, so older scripts keep running.

#### Python SDK↓↑

- **Workspace-scoped `list_runs`**: `Client`, `AsyncClient`, and `Agent.list_runs` take an optional `cwd`, and the bridge falls back to its launch workspace. This fixes spurious "agent not found" results when the bridge runs as a subprocess.
- **Clearer not-found errors**: Looking up an agent that isn't in the resolved workspace returns a clear not-found error instead of an opaque internal error.
- **0.1.6 release and analytics**: `cursor-sdk` 0.1.6 documents the Buildkite release path and labels SDK usage as `sdk-python-` for clearer analytics.

Run `npm install @cursor/sdk` or `pip install cursor-sdk` to upgrade. Scripts pinning `composer-2` move to Composer 2.5 automatically, and `requestId` is a safe addition to your run metadata schema. See the [TypeScript](https://cursor.com/docs/sdk/typescript) and [Python](https://cursor.com/docs/sdk/python) docs for full details.

## 2026-06-04（3.7）· Canvas Design Mode and Context Usage Report

With [canvases](https://cursor.com/docs/agent/tools/canvas), agents can create interactive artifacts like dashboards, reports, and internal tools that you can [share with your team](https://cursor.com/changelog/shared-canvases#shared-canvases).

This release introduces Design Mode for faster canvas editing, new ways to understand context usage, and other quality-of-life improvements.

### Design Mode in canvases

Design Mode is now available in canvases.

Select and annotate UI elements directly in a canvas to guide Cursor's edits, just as you would in the browser. Instead of describing the change in text, you can point to it, provide feedback, and iterate more quickly.

[视频：演示（Mux 播放 ID FS02MILQIBWsxh6E3lxAJnIYX36D7pSm00VFS24vpPXq00）](https://stream.mux.com/FS02MILQIBWsxh6E3lxAJnIYX36D7pSm00VFS24vpPXq00.m3u8)

### Context usage report in canvas

Cursor can now show your agent's [context usage](https://cursor.com/docs/agent/prompting#context-usage) as an interactive report in a canvas.

The context explorer breaks down where tokens go across the system prompt, tool definitions, rules, skills, and more. Because it's a canvas, you can ask the agent follow-up questions, and it can customize the report to answer your specific questions.

Click the Debug with Agent button embedded in the canvas to ask Cursor to identify opportunities to reduce context usage in a new conversation.

[视频：演示（Mux 播放 ID cGp5nxTz7gN00A4fCMT01a9GWfEh00W6jS9ayuYkAVN6aQ）](https://stream.mux.com/cGp5nxTz7gN00A4fCMT01a9GWfEh00W6jS9ayuYkAVN6aQ.m3u8)

#### Canvas Improvements (4)↓↑

- Shared canvases can now be opened full-screen in the browser, making them easier to present to others.
- Added the ability for agents to embed buttons in canvases that will run a specific prompt when clicked.
- Improved the agent's ability to fix canvas type errors.
- Improved component styling, and added more chart customization functionality.

## 2026-06-03· Organizations for Cursor Enterprise

Enterprise customers can now manage multiple Cursor teams from one place, with different security, governance, budget, and feature controls for each. These capabilities are now generally available to all Enterprise customers.

![Cursor Enterprise organization architecture with organizations, teams, and groups](images/img-09-11d543.png)![Cursor Enterprise organization architecture with organizations, teams, and groups](images/img-10-fe44ee.png)

### Organizations

An organization is the top-level container for your company's identity, administration, and membership. It gives admins one place to view and manage their entire Cursor setup, including a rollup of spend and token usage across every team.

[视频：演示（Mux 播放 ID bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00）](https://stream.mux.com/bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00.m3u8)

### Teams

Teams are the operating unit for a department, region, or subsidiary. This is what admins manage as their Cursor org today. We've moved that unit under an organization, so you can run multiple teams, each with its own security, governance, spend, and feature settings.

A user can belong to more than one team, with a different role in each. For current customers, your existing team is preserved and becomes the default home for login, routing, and creating new teams.

[视频：演示（Mux 播放 ID 8ZMdE1nKhXOOrJeJufcKM01shvKVyB6Fl01gG4651ZKjs）](https://stream.mux.com/8ZMdE1nKhXOOrJeJufcKM01shvKVyB6Fl01gG4651ZKjs.m3u8)

### Groups

Groups are a lightweight collection of users that can sit across or within teams. They give cohorts of users separate model access, spend limits, and agent permissions without standing up a whole new team. When a user belongs to more than one team or group, the most permissive setting wins.

[视频：演示（Mux 播放 ID km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM）](https://stream.mux.com/km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM.m3u8)

Learn more in our [announcement post](https://cursor.com/blog/organizations) or [docs](https://cursor.com/docs/enterprise/organizations).

#### Improvements (5)↓↑

- Multi-team support so users can be on multiple teams at once
- Organization-level IDP management
- Organization-level usage analytics, with drill downs to each team
- Admins can move users between teams through the dashboard, [API](https://cursor.com/docs/account/organizations/organization-admin-api), or CSV
- New users joining a team inherit settings and permissions automatically

## 2026-05-29（3.6）· Auto-review Run Mode

Auto-review is a new run mode that allows Cursor to work for longer with fewer approval prompts and safer execution.

[视频：演示（Mux 播放 ID 01lr3ATEC31L9TdV6zigvWnckI4wT01ox2tGqYbaX3Sao）](https://stream.mux.com/01lr3ATEC31L9TdV6zigvWnckI4wT01ox2tGqYbaX3Sao.m3u8)

Auto-review applies to Shell, MCP, and Fetch tool calls. Allowlisted calls run immediately, and calls that can be sandboxed run in the sandbox. All other agent actions go to a classifier subagent that decides whether to allow the call, try a different approach, or ask for your approval.

Configure your run mode in **Settings > Cursor Settings > Agents > Approvals & Execution**. You can also steer the classifier agent by giving it custom instructions.

Learn more in our [docs](https://cursor.com/docs/agent/security/run-modes).

## 2026-05-20（3.5）· Shared Canvases and /loop Skill

### Shared canvases

You can now share canvases from Cursor with your teammates.

Canvases are interactive artifacts created by agents, like reports, dashboards, and custom interfaces. Instead of sharing a full chat thread, you can share a link to a live snapshot of a canvas for teammates to open in the browser.

[视频：演示（Mux 播放 ID 002rY004FLBzwuAHKQp009IY021d02PtsRyB3zwyKrasDP2M）](https://stream.mux.com/002rY004FLBzwuAHKQp009IY021d02PtsRyB3zwyKrasDP2M.m3u8)

Teammates open a shared canvas from its link with read-only access. The Shared Canvases page in the Cursor Dashboard lists the canvases you've published, so you can manage your own shares. Shared canvases are available on Pro, Teams, and Enterprise plans.

Learn more in our [docs](https://cursor.com/docs/agent/tools/canvas#sharing-canvases).

### /loop skill

With /loop, Cursor can run a prompt repeatedly on a local schedule, until a certain outcome is achieved, or until you stop it. If you don't specify a fixed interval, the agent decides when or what event should wake it.

Use the /loop skill for local long-running agents. For example, you can ask it to “check deploy status every 5 minutes” or “work on this feature until tests pass.”

## 2026-05-20（3.5）· Improvements to Cursor Automations

This release brings [Cursor Automations](https://cursor.com/docs/cloud-agent/automations) to the Agents Window and introduces the ability to configure automations with multiple attached repos or no repos at all.

For the next 7 days, all agent runs for newly created automations are 50% off.

### Automations in the Agents Window

Cursor Automations are now available in the [Agents Window](https://cursor.com/blog/cursor-3), in addition to cursor.com/automations. Create and manage your automations in the same workspace as your agents.

[视频：演示（Mux 播放 ID cI680291WMJi457Yi024NjTnnMITuhfa3QV7H9kyM8P68）](https://stream.mux.com/cI680291WMJi457Yi024NjTnnMITuhfa3QV7H9kyM8P68.m3u8)

### Multi-repo automations

A lot of engineering work spans more than one codebase. You can now attach multiple repos to an automation so agents reason across all required context and work across repos to deliver, test, and verify tasks.

[视频：演示（Mux 播放 ID qISBtpEpp7QWkbids3IlPTmLA8Ft4xs5026PdOPI26TI）](https://stream.mux.com/qISBtpEpp7QWkbids3IlPTmLA8Ft4xs5026PdOPI26TI.m3u8)

### No-repo automations

Many useful automations exist apart from code, where agents monitor your tools and act on key signals. You can now create automations without an attached repository.

[视频：演示（Mux 播放 ID Q5DSOMETpMO11u4Ik01Bi008WRUsVHW7GEMJH19HIxvOE）](https://stream.mux.com/Q5DSOMETpMO11u4Ik01Bi008WRUsVHW7GEMJH19HIxvOE.m3u8)

We've added five new templates for no-repo automations to the [Cursor Marketplace](https://cursor.com/marketplace) to help you get started:

- [**Slack digest agent**](https://cursor.com/marketplace/automations/slack-digest-agent): Summarizes unread DMs and key Slack channels every morning and prioritizes them by importance
- [**Product analytics agent**](https://cursor.com/marketplace/automations/product-analytics-agent): Delivers a weekly digest of key metrics from your data warehouse like Databricks
- [**Product FAQ agent**](https://cursor.com/marketplace/automations/product-faq-agent): Watches a Slack channel for questions and writes a first response based on docs, codebase context, and past threads
- [**Product finance agent**](https://cursor.com/marketplace/automations/product-finance-agent): Pulls financial data from a billing provider like Stripe for recurring revenue reports
- [**Customer health agent**](https://cursor.com/marketplace/automations/customer-health-monitoring-agent): Monitors key systems like Granola, Slack, and Databricks and flags accounts where health signals are shifting

Read our [docs](https://cursor.com/docs/cloud-agent/automations) to learn more.

## 2026-05-19· Cursor in Jira

Cursor is now available in Jira.

Assign work items to Cursor, or mention `@Cursor` in a comment to kick off a [cloud agent](https://cursor.com/docs/cloud-agent). Cursor uses the work item title, description, comments, and your team's repository settings to scope the task.

[视频：演示（Mux 播放 ID 9iixca73KMiQrMpHuFHwwBQAqGjBl0002NPoN4jSUJ2oo）](https://stream.mux.com/9iixca73KMiQrMpHuFHwwBQAqGjBl0002NPoN4jSUJ2oo.m3u8)

You can ask Cursor to fix bugs, add features, update tests, or investigate something described in the ticket. When the agent finishes, Jira shows completion updates and includes a link to the pull request.

Install the integration from [Cursor integrations](https://cursor.com/dashboard/integrations#integrations). You need Cursor admin access and Jira Commercial Cloud with Rovo enabled. Learn more in our [docs](https://cursor.com/docs/integrations/jira).

## 2026-05-18· Composer 2.5

[Composer 2.5](https://cursor.com/blog/composer-2-5) is now available in Cursor.

It's a substantial improvement in intelligence and behavior over [Composer 2](https://cursor.com/blog/composer-2). It is better at sustained work on long-running tasks, follows complex instructions more reliably, and is more pleasant to collaborate with.

![Composer 2.5 benchmark results](images/img-11-2e3f1d.png)![Composer 2.5 benchmark results](images/img-12-c101d5.png)

- **Standard:** $0.50/M input, $2.50/M output tokens
- **Fast** (default): $3.00/M input, $15.00/M output tokens

Composer 2.5 includes double usage for the first week. See our [model docs](https://cursor.com/docs/models/cursor-composer-2-5) for full details.

Read more in our [announcement](https://cursor.com/blog/composer-2-5).
