来源：https://grok.com/news/cursor-is-now-grok-build
取文：2026-12-13，直接下载

![](images/img-01-953fb3.png)

[视频：发布短片（页面播放器，封面图见下）]

Today, we’re bringing SpaceXSI’s and Cursor’s AI coding products together under one name: Grok Build.

Cursor becomes the Grok Build desktop app, with improved performance and new features to help teams collaborate. The Grok Build TUI becomes its companion terminal product, now with Cursor’s agent harness and third-party models built in. The core app experience is unchanged: the IDE, your agent sessions, and third-party models all work as they did before.

In August, SpaceX completed its acquisition of Cursor, bringing the SpaceXSI and Cursor teams under one roof. We’ve brought our product and ML teams together, and as one team, we’re unifying our brand under Grok:

- **Grok:** general chat assistant
- **Grok Build:** coding app, built for developers and enterprise teams
- **Grok Bot:** AI teammates for general knowledge work
- **Grok API:** products for voice, image, and more
- **Grok Origin:** agent-first code repository

## The new Grok Build

For this release, we completely rewrote the Agents Window, the primary interface for coding with agents in Grok Build. The new Agents Window loads faster, uses less memory, and is 3x more responsive.

Switching between long agent chats, which used to take up to a few seconds, now feels instant.

To achieve this, we rearchitected the app, moving heavy work into separate worker threads, freeing up the renderer to respond to user actions as quickly as possible. The Agents Window is also no longer built on top of the IDE’s VS Code internals. It’s designed from the ground up for managing dozens or hundreds of agents in parallel.

We did the rewrite itself using Grok Build Projects. A small team of engineers, PMs, and designers worked in one team project, with shared context and multi-agent coordination across team members. The rewrite was completed in weeks instead of the months initially planned.

We’ve also added many new features to Grok Build in recent weeks, including:

- **Projects, rebuilt for multiplayer.** Multiple team members now work with agents in a shared space, with shared context, to ship complex features or migrations.
- **Apps.** Deploy what you build as a hosted app, and share it with a URL.
- **Agents SDK.** Build your own agents and apps on the same harness that powers Grok Build.
- **Computer use, local and in the cloud.** Grok Build agents can drive desktop apps and check UI work, on your machine or on cloud VMs.
- **Agents over SSH** now keep working, even with your laptop closed.

## Grok Build TUI

The terminal is where many developers building with agents prefer to work. The new Grok Build TUI keeps the original Grok Build TUI interface that developers love, and runs a new, improved version of Cursor’s agent harness underneath. Users coming from the Cursor CLI get a range of new capabilities, including agent-to-agent coordination, workflows, and memory.

### What’s new in this release

- **Third-party model support.** Use the latest models from Anthropic, Google, and open models right in the terminal.
- **Code mode and workflows.** Automatically break down large tasks, run them across hundreds of agents in parallel, verify the work, and summarize the results in one report.
- **Dynamic memory.** Agents learn from your sessions and carry that knowledge forward, so each session starts where the last one left off.
- **Agent-to-agent messaging.** Subagents in a session can talk to each other directly, coordinating and unblocking one another, and you can step in and steer any of them at any level.
- **Remote control.** Start a session on your laptop and keep steering it from the Grok Build mobile app. Commands, file edits, and tests still run on your machine.

## Starting December 7, use @Build in place of @Cursor

If you currently tag `@Cursor` in Slack, GitHub, Linear, Jira, or other apps, switch to `@Build` starting December 7. Command-line and API automations calling `agent` will keep working as written.

## Looking ahead

The new Grok Build is the most complete and powerful set of coding tools we’ve ever built, bringing the best agent, desktop app, terminal interface, and models together in one place. Looking ahead to 2027, we plan to bring online an additional 10 GW of compute capacity and launch our first Starmind satellite, making space-based compute a reality. That means much smarter models and much more capable agents for everyone who builds with Grok Build.
