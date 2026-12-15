来源：https://cursor.com/changelog
取文：2026-12-15，直接下载各条目页并合并

## 2026-12-07· Multiplayer Agents Everywhere you Work

[视频：演示（Mux 播放 ID vB0165sW98mqjoT9X37VDU8KB7r1OtnBCAy2FZEcrvf4）](https://stream.mux.com/vB0165sW98mqjoT9X37VDU8KB7r1OtnBCAy2FZEcrvf4.m3u8)

Cloud Agents are now built for multiplayer teamwork and steering by default. Mention `@Build` in any Slack or Microsoft Teams channel or thread, or `@cursor` on GitHub PRs, and teammates can jump in, add context, or steer the agent as it works.

Across shared surfaces like Slack, Microsoft Teams, Linear, GitHub, and Jira, agents run under team-owned service accounts and use each user's auth, attribution, and billing for the work. Personal credentials and resources are not exposed, allowing safe multiplayer steering by default.

### Faster, cleaner collaboration

Working with Grok Build in Slack and other shared surfaces is now purpose-built for multiplayer collaboration.

- **Multiplayer steering:** Teammates can add context or steer a running agent in the thread instead of interrupting it.
- **Instant replies and live progress:** `@Build` confirms what it's working on right away and posts live status updates as it goes.
- **Concise replies and better channel etiquette:** Responses are shorter and easier to parse. Agents only wake on relevant messages.
- **In-thread permissions:** When an agent needs clarification or permission, it asks the right person in the thread for auth or guidance while notifying the channel what it's waiting on. Agents resume when they get an appropriate answer or permissions.

### Running as team-owned service accounts

Agents started on shared surfaces run under a team-owned service account rather than the creator's account, so personal secrets, files, and other resources never attach onto the cloud agent VM. This allows for safe, secure multiplayer steering by default.

Note that Automation and API service accounts still run on their own using the team credentials and MCP connections configured for that service account.

### Per-user auth, attribution, and billing

Agents run as the teammate who is steering their work, not the person who initially started the agent. Agents use the steering individual's auth, route approval prompts privately to them, open pull requests and credit commits under their name, and bill usage to them. Teammates can view or steer an agent only if they belong to the same Cursor team and have their own access to its repository.

### Behavior changes to keep in mind

Check that shared follow-ups are turned on under **Team Followups** in [Cloud Agents settings](https://cursor.com/dashboard/cloud-agents), or ask a team admin to enable them.

Multiplayer agents no longer load personal secrets, personal files, or personal skills. Move any workflow that depends on them to team-level or environment-level configuration.

Agents fall back to running under a personal account when launched on a personal self-hosted machine, a personal environment, or in a team that restricts Cloud Agent access to individual users.

### Get started

Mention `@Build` in a channel or thread to try it out, or review your settings in the [Cloud Agents dashboard](https://cursor.com/dashboard/cloud-agents). Learn more in the [Cloud Agents docs](https://cursor.com/docs/cloud-agent), [Slack integration docs](https://cursor.com/docs/integrations/slack), and [Team Followups settings docs](https://cursor.com/docs/cloud-agent/settings#team-follow-ups).

## 2026-11-06· Voice Chat with Agents

You can now talk with your agents in a realtime voice call. Describe a change out loud, ask what an agent is working on, and hear updates as the work moves forward.

Voice chat works in the Agents Window, the IDE, on web, and in Cursor for iOS.

### Start a call

When the agent is idle and the chat input is empty, click the waveform button labeled **Start voice chat**. It sits where Send usually is, next to the microphone button for dictation.

On iOS, you can also say "Hey Siri, call Cursor" to start a call with a new agent, and mute or hang up from the Lock Screen with a Live Activity.

### Talk while the agent works

The voice agent listens, replies, and hands coding work to the agent in your chat. While that agent runs, you can keep the conversation going. Ask what changed in a diff, check on a run, search earlier messages and calls with this agent, or switch between workers in a Project that has them.

The coding agent speaks for itself too. It shares short progress notes while it works and a brief answer when it's done, so you usually hear a short update instead of the full written reply.

### Powered by Grok Voice

Voice chat runs on Grok Voice. Pick from many voices in Voice settings, including Ara, Eve, Leo, Rex, and Sal. With Privacy Mode on, voice chat runs with zero data retention.

### Voice chat and dictation

Voice chat is separate from dictation, which earlier releases called Voice Mode. Dictation still turns your speech into text in the chat input, and Cmd+Shift+Space still toggles it in the IDE. Voice chat is a two-way conversation where the agent answers out loud.

Update Cursor to try voice chat. Learn more in our [docs](https://cursor.com/docs/agent/voice-chat).

## 2026-11-05· Build Live Apps in Cursor

Agents have lowered the cost of writing code, but most apps and tools that users build never make it off of localhost.

Now, you can build live apps directly in Cursor and share them with a link. Describe what you want to create and Cursor will handle the rest: build the app, set up a database, configure auth, and deploy it.

With this release, anyone in your org can now build useful tools for their work and share them with teammates. Update Cursor to try it out.

### How it works

To get started, kick off a [cloud agent](https://cursor.com/docs/cloud-agent) and tell it explicitly that you want to build an app.

Cursor will scaffold the web app, spin up a Postgres database if needed, set up authentication behind Cursor SSO, and provision hosting. If the app needs to connect to your systems, like a data warehouse, Cursor will ask for the secrets it needs.

When you go to publish your app, you pick a unique domain and Cursor gets you back a live link.

At Cursor, users across sales, operations, legal, finance, and engineering are building internal apps. Some of the most useful ones are:

- Internal ops tools for event registration, account assignments, and desk seating
- Multimedia presentations for customers that combine slides, videos, and interactive demos
- Training, enablement, and onboarding experiences for new hires
- Live dashboards and tools for sales teams to understand their pipeline and opportunities
- Portals to manage engineering services

Cursor can deploy apps from new or existing repos across Cursor Origin and GitHub. Support for other git providers like GitLab is coming soon.

### Controls and guardrails

When you publish an app, Cursor will run deterministic and agentic security checks to catch common issues, like secrets written in app files or exposed credentials. If a check fails, the agent tells you what it needs to fix. Nothing goes live until the checks pass and you explicitly publish the app.

Team admins can see every app and secret on the team. They can also add their own rules to the security review, approve publishes the review blocked, and unpublish any app.

### Share with your team

Once the checks pass, Cursor deploys the app to the URL you chose. You can then share your app with specific people, groups, or your entire team, all behind Cursor sign-in. On individual plans, you can also share apps publicly.

You can also provision a Cursor API key if you want a script or Grok Bot to use your app.

### Get started

This capability is now available on all paid plans with cloud agents enabled. Learn more by reading our [docs](https://cursor.com/docs/cloud-agent/apps).

## 2026-10-20· Agent SDK

[视频：演示（Mux 播放 ID oU5xjcW00Macdup2JMvwi2c701xHwUs6ZB22Wm018NgKnA）](https://stream.mux.com/oU5xjcW00Macdup2JMvwi2c701xHwUs6ZB22Wm018NgKnA.m3u8)

The Agent SDK is available today. It allows you to define an agent as a folder of code, test it with evals, and deploy it to Cursor or your own infrastructure.

Run `npx @cursor/agent-sdk init ./my-bot`, then `agent-sdk dev` to start the bot locally with a playground. Pass `--template` to start from a security reviewer, an owners-policy approver, a PR autofixer, or a Linear or Jira triager.

### Deploy agents wherever you need them

When you're ready to put an agent into use, you can deploy it to Cursor by running `agent-sdk deploy` from the project directory. The command builds the agent, gives it a URL, and starts it on our infrastructure. You can manage secrets and integrations from the dashboard, while continuing to use the same logs, evals, and playground available locally.

[视频：演示（Mux 播放 ID wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk）](https://stream.mux.com/wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk.m3u8)

### Agents as code

An agent is a project. `instructions.md` is the prompt. Each file in `tools/` is one typed action the model can call. `skills/` holds procedures the model loads on demand, `mcp-connections/` adds tools from MCP servers, and `channels/` defines where the bot receives and answers messages. `agent-sdk validate` checks the project and `agent-sdk info` prints what was discovered.

### Channels

Agents wake on pull request, comment, and CI events from GitHub, GitLab, and Bitbucket; on mentions and DMs in Slack; on webhooks from any provider; and on a cron schedule. GitHub events pull through your Cursor account, so no public webhook URL is required. Slack is well-supported out of the box.

Each conversation keeps its own session and a complete record of every message and tool call. Follow-ups on a pull request or Slack thread resume the same session.

### Evals

An eval sends a fixed message to the bot and asserts on what it did: which tools ran, with what input, and the shape of the reply. Run `agent-sdk eval` locally or in CI.

`agent-sdk github replay <pr-url>` turns a real pull request into signed webhook payloads and sends them to the bot, so GitHub-driven bots can be tested without waiting for a push. Add `--dry-run --fixtures-dir fixtures/` to save the payloads as eval fixtures.

### Get started

The Agent SDK is generally available today. Read the [docs](https://cursor.com/docs) and get started.

## 2026-10-16· Cloud Agent Canvases and Environment Improvements

### Canvases from cloud agents

[Cloud agents](https://cursor.com/docs/cloud-agent) can now build interactive [canvases](https://cursor.com/docs/agent/tools/canvas) as part of their work. Share a finished canvas with your team by sending its link.

Learn more about [sharing canvases](https://cursor.com/docs/agent/tools/canvas#sharing-canvases).

### Environments API

The [Environments API](https://cursor.com/docs/cloud-agent/api/endpoints#environments) is now available in beta. Use it to programmatically create and manage the cloud environments your agents run in.

### Larger, faster environments

[Cloud agent environments](https://cursor.com/docs/cloud-agent/setup) now support up to 300 repositories. Large environments also load 5x faster.

## 2026-10-13· Origin App Marketplace

Origin now integrates with over 20 apps for deployments, CI, code review, security, monitoring, and project management, from partners including Cloudflare, Linear, Sentry, and Socket Security.

Starting today, the marketplace is also open to public submissions, so any team building developer tools can publish an app for Origin.

### Apps for your stack

The marketplace now includes apps for:

- **Deployments:** [Cloudflare](https://cursor.com/codebase/apps/public/cloudflare), [Netlify](https://cursor.com/codebase/apps/public/netlify), [Render](https://cursor.com/codebase/apps/public/render), [Spacelift](https://cursor.com/codebase/apps/public/spacelift-deploy-us), and [Vercel](https://cursor.com/codebase/apps/public/vercel)
- **CI:** [Buildkite](https://cursor.com/codebase/apps/public/buildkite), [CircleCI](https://cursor.com/codebase/apps/public/circleci), [CloudBees](https://www.cloudbees.com/blog/enterprise-jenkins-now-builds-from-cursor-origin), [Depot](https://cursor.com/codebase/apps/public/depot), [EngFlow](https://cursor.com/codebase/apps/public/engflow), [Namespace](https://cursor.com/codebase/apps/public/namespacelabs), and [RWX](https://cursor.com/codebase/apps/public/rwx)
- **Code review:** [CodeRabbit](https://cursor.com/codebase/apps/public/coderabbitai), [Greptile](https://cursor.com/codebase/apps/public/greptile), and [Tenki](https://cursor.com/codebase/apps/public/tenki)
- **Security:** [Artemis Security](https://cursor.com/codebase/apps/public/artemis-security), [Semgrep](https://cursor.com/codebase/apps/public/semgrep), [Socket Security](https://cursor.com/codebase/apps/public/socket-security), and [Upwind](https://cursor.com/codebase/apps/public/upwind-security)
- **Monitoring:** [Sentry](https://cursor.com/codebase/apps/public/sentry)
- **Project management:** [Linear](https://cursor.com/codebase/apps/public/linear)

![Origin App Marketplace listing apps across deployments, CI, code review, security, monitoring, and project management](images/img-01-54f33a.png)

### Publish to Marketplace

To submit an app:

1. [Create an app](https://cursor.com/codebase/settings/apps) in your namespace. It stays private to your namespace while you build.
2. Build against the [Origin API](https://cursor.com/docs/api/origin). Apps authenticate with an app JWT and installation access tokens, receive webhook events, and write back check runs, pull request comments, and reviews.
3. Make the app public, then submit it from the app's page with a slug, suggested tags, and a demo video. The video should show install, uninstall, and your core product flows.
4. We review the submission and list the app once it's approved.

![Submitting an app to the Origin App Marketplace](images/img-02-ec37df.png)

### Get started

[Try the apps](https://cursor.com/codebase/apps) in the Origin App Marketplace today.

Want to build an Origin app? Start with the [publishing guide](https://cursor.com/docs/origin/apps/publish) and the [Origin API reference](https://cursor.com/docs/api/origin).

The [Origin Apps plugin](https://github.com/cursor/plugins/tree/main/origin-apps) can also answer questions from the live Origin API docs and plan a port to Origin for an app you already run.

## 2026-10-06· Remote control for local agents

You can now see and reply to the local agents running on your computer from the Cursor iOS app.

### Get started

Remote Control is on by default for everyone except Enterprise organizations.

Download the Cursor iOS app and sign in. Computers on your account appear in the app automatically. Tap your computer in the app and approve your pairing request in the Cursor desktop app. Your local agents appear in a list. Tap one to see what it's doing or send it a message.

![Remote Control for local agents in the Cursor iOS app](images/img-03-ac7a15.png)

### Agents keep running on your computer

Remote control doesn't move your agents anywhere. It keeps running on your computer, and the app connects to it. Your computer needs to stay on and online for remote control to work.

### Keep your computer awake

To stop your computer from sleeping while you're away, turn on "Keep this computer awake" under Remote Control in Cursor's desktop settings. Your computer needs to be plugged in with the lid open.

### For Enterprise teams

Remote control is on by default, except for Enterprise organizations. Enterprise admins can turn it on in Org settings > Security and identity > Remote control.

Remote control doesn't require cloud agents to work.

Remote control is available today in the [Cursor iOS app](https://cursor.com/mobile).

## 2026-09-23· Rollouts and Security Review

Today we're launching two Cursor bots for the last mile of shipping code. Rollouts watches every change as it deploys and reports its health per environment. Security Review reports exploitable bugs on every pull request.

Both are available today on Teams and Enterprise plans.

### Rollouts

Rollouts attaches a monitor to every pull request and watches the change as it deploys, reporting change health per environment: verified healthy, regression detected, or inconclusive. It's the Cursor version of [Firetiger](https://cursor.com/blog/firetiger) Change Monitors, rebuilt with the Bot Development Kit.

[视频：演示（Mux 播放 ID 5Tb5ctSIPf90200no008q8EIiacgKGmFjxrFLk1tAmRmjI）](https://stream.mux.com/5Tb5ctSIPf90200no008q8EIiacgKGmFjxrFLk1tAmRmjI.m3u8)

Enable it from the dashboard and connect source control, your deploy system, and your telemetry provider. Rollouts starts watching on the next pull request.

##### Monitoring plans

When a pull request opens, Rollouts reads the diff and the systems it touches, then writes a monitoring plan as a PR comment. The plan lists the risks it identified, the effect the change is meant to have, the signals it will check, and any gaps in instrumentation that would make the change hard to verify. Edit the plan in the PR and Rollouts uses your version.

##### Deploy tracking

Rollouts wakes on deploy events for the change's commit and runs the plan against your logs, metrics, and traces. It tracks each environment separately, so a change can be verified in staging and still flagged in production. Rollouts checks the change's intended effect alongside error and latency signals, and reports back on the PR when it reaches a verdict.

##### Regressions

When Rollouts detects a regression, it names the change it suspects and notifies the author. Depending on configuration, it can also open a revert PR for review or hand the finding to a cloud agent for a fix. Rollouts does not merge or roll back on its own today.

##### Integrations

Rollouts connects to Origin or GitHub for source control, to your continuous delivery system for deploy events, and to Datadog and other telemetry providers for signals. Feature flag integration is coming soon.

### Security Review

Security Review is available today. It reads every pull request in the context of the codebase and posts one review comment reporting exploitable bugs. Style and quality stay with Bugbot.

![Security Review comment on a pull request reporting an exploitable bug with a severity and proposed fix](images/img-04-830137.png)

Enable it from the dashboard for the repositories you want reviewed. Draft PRs are skipped.

##### What it reports

Security Review looks for injection across SQL, command, and template surfaces, along with authentication and authorization bypasses, including checks that a refactor stopped running. It also flags secrets and credentials committed to source, SSRF and unvalidated redirects, unsafe deserialization, and dependency changes that introduce known vulnerabilities. It traces where user input enters and what it passes through.

##### Findings

Each finding carries a severity, the attack path, and a proposed fix. Dismiss one with a reason and Security Review won't raise it again on that PR.

##### Team rules

Add rules for your codebase, such as which client external calls must go through or which tables are never queried from a request handler, and Security Review enforces them on every PR.

### Get started

Rollouts and Security Reviewer are available today on Teams and Enterprise plans. Enable either bot from the [automations](https://cursor.com/automations) tab.

For the next 10 days, we're including usage credits so teams can try Rollouts on real changes. Teams and Enterprise customers receive credits for roughly 50 and 500 changes, respectively.

## 2026-09-10· Cursor Projects

[视频：演示（Mux 播放 ID 7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY）](https://stream.mux.com/7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY.m3u8)

Today we're launching Projects in Cursor. Projects lets you take on larger bodies of work, such as a feature, a migration, or a full app. It maintains context over months of work, delegates tasks to thousands of subagents, and performs recurring work without being prompted.

Access Projects from the left-hand nav. The coordinator agent in a project doesn't write code itself; it plans the work, delegates it to agents that implement it, and brings the finished work back to you to check. Coordinators create and manage agents on your behalf, running as many in parallel as the work needs.

[视频：演示（Mux 播放 ID guK4iheYZylsctjoMBOuaqStvXVcqvHC7KfB022wD9g00）](https://stream.mux.com/guK4iheYZylsctjoMBOuaqStvXVcqvHC7KfB022wD9g00.m3u8)

### Powered by Cloud Agents

A Project runs on its own computer in the cloud, so closing your laptop doesn't stop it. When something needs testing on your machine, the coordinator spins up a local agent to run it there.

### Shared context

[视频：演示（Mux 播放 ID pVrq015he7aaw7HqmbsMMYrOMMVmhkOZQn01hqLBhHqSE）](https://stream.mux.com/pVrq015he7aaw7HqmbsMMYrOMMVmhkOZQn01hqLBhHqSE.m3u8)

You shouldn't have to onboard an agent every time you start a task. Each Project maintains a set of files that sync across every cloud and local machine its agents use. Agents add research and artifacts, along with what they learn about the codebase and how you prefer work to be done. If one agent figures out how to test a service, for example, every future agent can use those instructions. The shared context grows with the Project, making the coordinator more effective over time.

### Subscriptions

[视频：演示（Mux 播放 ID F02pXSeJF6CAeEE39x6AM6EHptkXadTzcHwoJ8yNd88o）](https://stream.mux.com/F02pXSeJF6CAeEE39x6AM6EHptkXadTzcHwoJ8yNd88o.m3u8)

Tell the coordinator agent to watch a Slack channel, run on a schedule, or follow all your PRs. This way it can take action based on signals it detects, without waiting for your prompt.

Connect Slack and point it at a bug-report channel, and it starts delegating each time a bug comes in.

Projects are available in beta and rolling out to all users starting today.

## 2026-09-02· Self-hosted machines

Cursor supports **self-hosted machines**, which let you keep tool execution entirely in your own network.

Your codebase, build outputs, and secrets all stay on internal machines running in your infrastructure, while the agent handles tool calls locally.

![Run on menu showing Remote Machines with self-hosted options lambda-test, cloud-demo, and jacks-desktop](images/img-05-5dab9a.png)

### Dynamic pool scheduling

**My Machines** connects a single laptop or VM to your account for personal workflows.

**Team pools** are named queues of workers for a team or enterprise. Capacity can grow as requests arrive and shrink when workers disconnect, so your self-hosted machines can scale with demand. Pools are not tied to one repository: name the pool, and any available worker can claim the request.

Pools can also hibernate idle machines, then restore within a reconnect window when a follow-up arrives, so you don't keep expensive capacity warm just for the next prompt.

![Cloud Agents dashboard listing Self-hosted Machines pools with active and idle worker counts](images/img-06-9f1f88.png)

### Run on your sandboxes

Cloud agents can now execute on [infrastructure you already use](https://cursor.com/docs/cloud-agent/self-hosted/integrations), including from AWS Lambda, Coder, Cloudflare, Daytona, Modal, Namespace, Vercel, and E2B.

### Computer use on Linux and Mac

Self-hosted workers now support computer use on Linux and Mac. With the right desktop packages, an agent can click, type, take screenshots, and drive the browser. You can watch its desktop or take control from Cursor.

## 2026-08-27· Start from scratch, without a repo

Cloud Agents no longer require a connected GitHub or other third-party SCM provider to get started. Prompt from the get-go, then save your work to a Cursor Origin repo.

### Get started

Select **Start from scratch** in the repo picker, then prompt the agent. In the background, Cursor creates an Origin repo for you.

![Start from scratch in the repo picker](images/img-07-f42e4e.png)

### Turn it into a real repo, whenever you want

Once the agent's build is to your liking, click the **Create repo** button to save your work in an Origin repo. Choose a custom name or pick one of the suggested ones, then set the visibility to private or internal. You'll get a fully scaffolded Origin repo, ready to share or keep building on. Navigate to the Codebase tab to find your repo and access your project.

[视频：演示（Mux 播放 ID yEdl83bhgp2jxRDt2FWFXUEiz4cheJgy64qFPxSqNRI）](https://stream.mux.com/yEdl83bhgp2jxRDt2FWFXUEiz4cheJgy64qFPxSqNRI.m3u8)

### A live preview, right in the browser

Cursor now port-forwards your cloud agent's live environment straight to your browser, so you can preview it and use tools like design mode.

### Publish your work

Connect a Vercel account and hit publish to get a live URL for what you built.

[视频：演示（Mux 播放 ID 3oSuYfWwhu5oxtFIWtolOleAS02gGKQX1g00vVR4p02UfE）](https://stream.mux.com/3oSuYfWwhu5oxtFIWtolOleAS02gGKQX1g00vVR4p02UfE.m3u8)

A Vercel account is required to use the publish feature.

[Get started today](https://cursor.com/agents).

## 2026-08-19· Cloud Agents and Cursor Harness Improvements

We're continuing to improve cloud agents and the Cursor harness so always-on agents can operate as a system, building and shipping software on their own without the need for intervention at each loop.

With this release, cloud agents can automatically pick up work in response to events, hold a goal until it's met, and stay on course through long-running sessions.

### Subscriptions

Cursor can now monitor your PRs, watch a Slack thread, or run scheduled tasks. Cursor Agent subscribes to an event source (a thread or conversation) and wakes when something happens. Subscriptions are available for cloud agents only, for now.

Cloud agents automatically subscribe to PRs they create and drive them to completion, fixing CI and addressing bot comments. In Slack, ask `@cursor check back in an hour and keep going until that feedback is in`.

### Custom modes

Use any skill as a Custom Mode: a skill that stays pinned in the chat. Custom modes keep agents focused on a skill - you can think about it like "always on" skills.

From `/`, pick a skill and press ⌥⏎ (Mac) or Alt+Enter (Windows), or choose **Use as Mode**.

### Subagents on their own machines

Subagents can now run on their own virtual machines. Each gets an isolated copy of the project with clean context in its own cloud environment.

Have subagents test the parent agent's changes in fresh environments or swarm independent fixes without collisions. Try `run a swarm of subagents to test my app for bugs, each in its own environment`.

### /goal

Use `/goal` to give the agent a long-lived objective to work towards until it's fully complete.

Try `/goal fix all flaky tests and make CI green` in a new chat. Pair it with a custom mode to follow a playbook, or `/loop` for recurring check-ins.

### Steering improvements

You can now send a message to steer the agent while it's working without interruption. Follow-ups wait for the next tool call instead of cutting the agent off mid-action.

Type a follow-up and hit Send now, or press ⏎ twice.

## 2026-08-17· Origin Code Hosting

Cursor can now host your code.

Origin begins rolling out today in early beta on all paid plans. We're starting with the essentials, designed for agent scale: repos, pull requests, code browsing, and GitHub sync. Agent-native features ship soon.

[视频：演示（Mux 播放 ID 77mdVzn4etNKg8d1jf5lxNv5jM9pskqlMx2UFl3bMxU）](https://stream.mux.com/77mdVzn4etNKg8d1jf5lxNv5jM9pskqlMx2UFl3bMxU.m3u8)

### Origin Repos

The new **Codebase** tab is home for Origin repos.

Click **+New** to create a new repo and name it. Once you do, a page shows you how to install the CLI, with commands for how to clone a repo or push a local project. Push, and your code is hosted on Origin.

For Origin-hosted repos, Origin is the source of truth. Pushes land on Origin, and GitHub is not in the path.

[视频：演示（Mux 播放 ID nyet53wYAxz6cwoy3XA52GMM02nbmnDVIL9gxLlrlnO00）](https://stream.mux.com/nyet53wYAxz6cwoy3XA52GMM02nbmnDVIL9gxLlrlnO00.m3u8)

Name your codebase when you create your first repo. That name becomes part of every repo's URL: cursor.com/codebase/`acme-corp`.

### Bring your GitHub repos

Your GitHub repos can sit alongside the ones Cursor hosts. Connect GitHub to Cursor, pick your org, and you'll see the repos you can sync. Select one and Cursor pulls it in. You choose what gets synced and can disconnect a repo at any time. Anyone with read or write access to a synced repo can view it in Cursor too.

Synced repos update in real time. Browse, search, and pull from the copy in Origin. For synced repos, GitHub stays the source of truth: pushes keep going to GitHub, and Origin mirrors the result. Icons next to each repo name tell you which ones Cursor hosts and which came from GitHub.

[视频：演示（Mux 播放 ID ZfBbwlFeOEygTrSvx7Z5P2xaDc7nVDAb5f00zwDoHRYo）](https://stream.mux.com/ZfBbwlFeOEygTrSvx7Z5P2xaDc7nVDAb5f00zwDoHRYo.m3u8)

### Pull requests

Every repo has pull requests. Open one to see the timeline, commits, checks, and files changed. Review the diff, leave comments, and merge.

[视频：演示（Mux 播放 ID 01kV6uQe602ZFmKiy9k3HrZYrbL7VEEI9jQ95llkYzRKg）](https://stream.mux.com/01kV6uQe602ZFmKiy9k3HrZYrbL7VEEI9jQ95llkYzRKg.m3u8)

Pull requests on synced repos sync both ways: comment in Cursor and it posts to GitHub, react or reply on GitHub and it shows up in Cursor within seconds. Got a review assigned to you on GitHub? Review and merge it from Cursor.

[视频：演示（Mux 播放 ID pXPC02zZSXlgtjckYmNsO6HdTteFSN6NY8NBf00wEXyso）](https://stream.mux.com/pXPC02zZSXlgtjckYmNsO6HdTteFSN6NY8NBf00wEXyso.m3u8)

### Agents in every repo

Your code, PRs, and agents are now in the same place. Ask Cursor questions about code you're browsing. It can answer, make changes, update PRs, or push a branch.

[视频：演示（Mux 播放 ID bZTgDTCIiQ5kcK201GStxQ00hVKyxFbZegPi2RYznQTb00）](https://stream.mux.com/bZTgDTCIiQ5kcK201GStxQ00hVKyxFbZegPi2RYznQTb00.m3u8)

### App extensions for Cursor repos

We're building an app ecosystem so your whole stack works seamlessly with Origin. Integrations with Vercel, Depot, and Buildkite are already available, with more coming soon.

Connect Vercel from a repo's **Apps** tab and every PR gets a preview deployment where you can test and make comments. Merge, and it ships to production. For CI, connect Depot or Buildkite. Both run your existing GitHub Actions workflows and Buildkite also runs its native pipelines.

![Vercel, Depot, and Buildkite apps connected to an Origin repo](images/img-08-cf34a3.png)

### Settings

Every repo has settings. Check sync status for GitHub repos, manage who has access, and see which apps are connected.

![Origin repo settings showing sync status, access, and connected apps](images/img-09-89c263.png)

Origin is rolling out in early beta to all paid plan users starting today, except enterprise orgs whose admins opt out. Name your codebase and create your first repo.

Learn more in our [docs](https://cursor.com/docs/origin) or [get started](https://cursor.com/codebase) today.

## 2026-08-13· Cloud Agents Start 3x Faster with Builds

Agents do their best work when they start in a ready environment: repos cloned, dependencies installed, and your install script already run.

This release introduces **builds**: ready-to-use copies of your development environment that Cursor prepares in the background. Agents boot into a ready environment instead of setting up from scratch each session. Builds are included with Cloud Agents at no additional cost.

[视频：演示（Mux 播放 ID ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s）](https://stream.mux.com/ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s.m3u8)

### Faster starts

Cursor runs a new build of your environment regularly. When a build succeeds, it becomes the environment future agents start from. Cursor keeps warm copies ready so the next agent does not wait. Internally, our environments now boot 10x faster, with 3x faster time to first token.

Use your [install command](https://cursor.com/docs/cloud-agent/builds#what-runs-during-a-build-and-an-agent-start) for anything that can be prepared ahead of time. The start command still runs when you first prompt an agent and should focus on services that need to be fresh in the session.

### More resilient agent runs

When a bad commit or dependency update breaks your environment, agents keep using the last successful build. The broken build never becomes active, you are notified of the issue, and your agents keep working while you debug in the background.

### Build history and debugging

Each environment has a **Builds** tab in the Cloud Agents dashboard. You can inspect build status, logs, commit SHAs, and which build each agent run used. Agents can also inspect and manage builds using built-in tools.

![Build details in the Cloud Agents dashboard, including logs and commit SHAs](images/img-10-a99405.png)

### Getting started

New environments use Builds automatically. For an existing environment, open it in the [Cloud Agents dashboard](https://cursor.com/dashboard/cloud-agents#environments), go to the **Builds** tab, and click **Enable Builds**. Or click **Run setup agent** first to test the migration and review any proposed config changes.

You can also trigger a Build manually, debug a failing Build with an agent, and control how stale Builds refresh with a configurable threshold.

Learn more in our [announcement post](https://cursor.com/blog/builds) and [docs](https://cursor.com/docs/cloud-agent/builds).

## 2026-08-03· Google Workspace Plugins

Cursor can now read, write, and act across your Google Workspace.

New plugins give coding agents direct access to Gmail, Google Drive, and Calendar, so you can pull context, draft and update files, and manage your inbox and calendar without leaving Cursor.

Install plugins to connect:

- **[Google Drive](https://cursor.com/marketplace/cursor/google-drive):** search files and folders, open and download content, create and organize files
- **[Gmail](https://cursor.com/marketplace/cursor/gmail):** search and read mail, draft and send messages, apply labels and manage threads
- **[Google Calendar](https://cursor.com/marketplace/cursor/google-calendar):** read schedules, create and update events, find free time

Browse the new plugins in the [Cursor Marketplace](https://cursor.com/marketplace) or install them from the Customize page in Cursor. Learn more in our [docs](https://cursor.com/docs/plugins).

## 2026-07-29· Cursor, now on iPad

Cursor for iPad is now available on all paid plans.

New to both iPhone and iPad: an inbox to stay organized, and a review experience that covers the full PR. Create, review, and merge from anywhere.

### Built for the bigger screen

[视频：演示（Mux 播放 ID EWno4va5z7TyVPPA5ApJ01QSyr6PeiFSqkbyZavOxN600）](https://stream.mux.com/EWno4va5z7TyVPPA5ApJ01QSyr6PeiFSqkbyZavOxN600.m3u8)

The iPad layout is rebuilt around the extra space. Sidebar chats stay pinned so you can watch several agents run at once. Split screen keeps a review open next to a chat, and file diffs render in full.

Markup gets more room to work too. Attach a screenshot, then tap to drop a comment at a specific point, or draw directly on the image with Apple Pencil.

### A full review surface

On iPhone and iPad, the review screen now covers the full PR: comments, checks, and approvals. Add or change reviewers, read comments, and prompt the agent to resolve them. The whole path from agent output to merged PR now travels with you.

[视频：演示（Mux 播放 ID hBsywc3W502eCHkwFuWDUFmE6pQzelcgIYam4k02hQx1Y）](https://stream.mux.com/hBsywc3W502eCHkwFuWDUFmE6pQzelcgIYam4k02hQx1Y.m3u8)

### Inbox

An Inbox helps you and your agents stay organized. See what's in progress, what needs your attention, and which PRs are in review.

![Inbox on Cursor for iPad](images/img-11-9abdc5.png)

### Additional improvements for Cursor on iPhone and iPad

- Bitbucket and Azure DevOps SCM support
- Multi-PR sessions: when one chat creates multiple PRs, you can now open every one of them, not just the last.
- Switch between teams that you belong to directly in the app

[Download the Cursor App](https://apps.apple.com/app/cursor/id6767085653) or read our [docs](https://cursor.com/docs/cloud-agent/mobile) to learn more.

## 2026-07-28· Cursor Start

We're introducing [Cursor Start](https://cursor.com/blog/cursor-start-india), a new ₹649 monthly plan for developers in India, making daily agentic development accessible and payment easy with local pricing and UPI.

Existing Free users in India can upgrade their plan from the [dashboard](https://cursor.com/dashboard?modal=plan-selection). New users in India can visit [cursor.com/signup](https://cursor.com/signup) and select the Start plan during onboarding.

Start bills monthly with auto-renewal and is available from July 28, 2026.

Cursor Start includes:

- **Generous access to Cursor models:** Grok and Composer, with enough usage to build with agents every day.
- **Always-on cloud agents** that build, test, and ship code while you keep working.
- **Cursor for iOS** with remote control, so you can launch and steer agents from your phone.
- **Plugins, MCP servers, hooks, and skills** to extend Cursor across your workflows.
- **Local pricing** at ₹649 per month, tax inclusive, billed in INR with UPI or card.

Learn more in our [announcement](https://cursor.com/blog/cursor-start-india) and [docs](https://cursor.com/docs/models-and-pricing).

## 2026-07-22· Cursor Router

Auto mode is now powered by Cursor Router.

[Cursor Router](https://cursor.com/blog/router) is our intelligent model router. It analyzes each request and sends it to the right model for the job. Frontier models handle work that demands them. Price-efficient models handle the rest.

### Optimization modes

[视频：演示（Mux 播放 ID AC024YXVlowL4Il401J53YRrYDr7ycm4XAe01bRcBZSEyo）](https://stream.mux.com/AC024YXVlowL4Il401J53YRrYDr7ycm4XAe01bRcBZSEyo.m3u8)

Select Auto, then choose how the router optimizes:

- **Intelligence:** Frontier quality, matching the most expensive and powerful models that might be out of reach for daily use.
- **Balance:** Strong quality, matching the frontier models that most people like to daily drive.
- **Cost:** Good quality, reaching the highest available intelligence while optimizing token spend.

Balance and Intelligence bill at the routed model’s rate. Each mode moves you along the cost-intelligence pareto frontier.

### Admin controls

[视频：演示（Mux 播放 ID DGBWaIvClPyn78KuqYqlGXLYpP5zD5nUSIayseGcp6I）](https://stream.mux.com/DGBWaIvClPyn78KuqYqlGXLYpP5zD5nUSIayseGcp6I.m3u8)

Admins can enable the router per team or group, restrict which optimization modes members can use, set the default mode, and allow or block underlying models.

Cursor Router is available across desktop, web, iOS, CLI, and our SDK. It is on by default for Teams plans. Enterprise admins can enable it from the dashboard.

Learn more in our [announcement](https://cursor.com/blog/router) and [docs](https://cursor.com/docs/cursor-router).

#### Improvements↓↑

- Per-request classification by task type and complexity
- Optimization modes: Cost, Balance, and Intelligence
- Admin controls: per-team and per-group enablement, mode restrictions, default mode, and model allow and block lists
- Routed model can be displayed or hidden (hidden by default)
- Soft and hard enforcement options for standardizing on Auto
- Grok 4.5 required as a price-efficient routing option
