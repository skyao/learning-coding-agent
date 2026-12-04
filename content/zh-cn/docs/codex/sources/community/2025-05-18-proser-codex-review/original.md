来源：https://zackproser.com/blog/openai-codex-review
取文：2026-12-04，直接下载

![I got hands-on with OpenAI's Codex research preview. Here's what I thought...](images/img-01-eec51f.webp)

The interface I want and the performance I'll have to wait for...

## Table of contents

- [Codex: How it works](#codex-how-it-works)
- [Things I like about Codex](#things-i-like-about-codex)
  - [Consciousness and desire are multi-threaded](#consciousness-and-desire-are-multi-threaded)
  - [I think this will eventually support my dream untethered workflow](#i-think-this-will-eventually-support-my-dream-untethered-workflow)
  - [Follow ups via chat](#follow-ups-via-chat)
  - [Looks good - ship it!](#looks-good---ship-it)
  - [Monitor logs and progress of tasks](#monitor-logs-and-progress-of-tasks)
- [Things I'm waiting on to improve](#things-im-waiting-on-to-improve)
  - [Poor error handling](#poor-error-handling)
  - [Code quality and one-shot task execution](#code-quality-and-one-shot-task-execution)
  - [Multi-turn updates on a branch](#multi-turn-updates-on-a-branch)
  - [Lack of network connectivity in execution sandboxes](#lack-of-network-connectivity-in-execution-sandboxes)
- [Did it unlock insane productivity gains for me?](#did-it-unlock-insane-productivity-gains-for-me)

## Codex: How it works

Codex is currently a chat-first experience. You gain access by being invited or by paying for the Pro ($200/per month) subscription.

![Codex is a chat-first experience now](images/img-02-809cc5.webp)

Once you've got access, you start by enabling multi-factor authentication, which is required to use Codex. Next, you authorize the Codex GitHub app for each organization you want it to work with.

Codex then clones your repositories into its own sandboxes so it can run commands and create branches on your behalf.

If you maintain dozens of public and private repositories, this setup is fantastic because you can jump between projects and queue up tasks for each of them without leaving the interface.

If you only keep a single repo or two, the overhead may feel heavier than just asking an LLM for help or working in an AI-powered editor like Cursor.

Try Wispr Flow in the apps where you already write. You can start free, and I may earn a commission if you subscribe.[See Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## Things I like about Codex

### Consciousness and desire are multi-threaded

Codex feels like it was designed for me.

This GitHub connection allows you to specify which repository and which branch your current instructions are for, because the primary chat interface is contemplated as a place for you to
rapid-fire a day's worth of tasks into the interface to spin up multiple tasks in parallel.

![A real Codex task](images/img-03-a58654.webp)

I took a swing through the Codex best practices guide, which encourages you to spin up as many tasks as you need. The current rate limits support you doing this.

This is one of the things I like most about Codex and that I'm most excited for as the platform improves, because this gels with the way I work.

![Asking Codex to resolve a merge issue](images/img-04-bce11e.webp)

By the time I start work, I tend to have a laundry list of items I want to complete, so initiating a ton of them in parallel via natural language feels like a reasonable interface.

### I think this will eventually support my dream untethered workflow

As I wrote about in [Walking and talking with AI in the woods](https://zackproser.com/blog/walking-and-talking-with-ai), ideally I'd like to start my morning in an office, launch a bunch of tasks,
get some planning out of the way, and then step out for a long walk in nature.

Codex is usable from my phone even today:

![Codex is even usable on mobile](images/img-05-5a2be1.webp)

I think, ultimately, once some of the sharp edges are polished, Codex will support me and others in performing our work effectively away from our desks.

![Codex and similar tools will ultimately support workers who want to be effective away from their desks](images/img-06-e5c832.webp)

If you want to see how I use Codex completely end-to-end as an agentic system that fits in with the rest of my development workflow, watch my DevSecCon 2025 keynote:

### Follow ups via chat

Once your initial task has had some time to bake, you can click into it to view its progress, see the logs and make follow-up requests via a very familiar chat interface.

![Codex exposes a familiar chat interface](images/img-07-59453e.webp)

### Looks good - ship it!

![Once you're satisfied, Codex can open your PRs](images/img-08-a82614.webp)

Once you're satisfied with the changes on a given branch, you can tell Codex to open a PR for you, and it will automatically
fill in the description.

![Codex hard at working opening your pull request](images/img-09-6838bf.webp)

### Monitor logs and progress of tasks

You can step into any tasks to see the chat pane but also the raw logs, which show you the commands and shells that Codex is spawning
in order to make changes.

![Launching a new environment via Codex](images/img-10-130d1d.webp)
If Granola fits your meetings, my link gives new users the first three months free. I may earn a commission when someone signs up.[See Granola](https://go.granola.ai/zack-proser)

## Things I'm waiting on to improve

### Poor error handling

Starting tasks fails. Opening pull requests fails.

Why?

![Codex currently shows evidence of poor or incomplete error handling](images/img-11-419a2b.webp)

Who knows.

### Code quality and one-shot task execution

I've been experimenting with Codex for about 3 days at the time of writing. I haven't yet noticed a marked difference in the performance of the Codex model, which OpenAI explains is a descendant of GPT-3 and is proficient in more
than 12 programming languages.

Right now, it feels like I can spin up multiple tasks in parallel with a 40-60% chance that I'll be content enough with the result to hit the Open PR button instead of requesting changes.

So far Codex has been perfect for firing off a bunch of maintenance-level updates: minor copy tweaks, style changes and other small chores. I've tried asking it to tackle larger refactors and the experience quickly becomes cumbersome. The current workflow wants to open a fresh pull request for every iteration, which means pushing follow-up commits to an existing branch is awkward at best.

### Multi-turn updates on a branch

Updating existing PRs is rough.

It's not clear when or if changes will be pushed on an existing branch, and right now the app encourages you to create more pull requests.
That makes multi-step refactors tricky because you can't reliably iterate on the same branch within Codex. Until this becomes smoother, I plan to use it mainly for the quick wins that can ship in a single pass.

### Lack of network connectivity in execution sandboxes

To be clear, I understand this is an intentional design choice. It mitigates remote code execution vulnerabilities amongst others.

This currently blocks the use of Codex for a lot of the tasks that working developers are going to want to use it for, namely
resolving annoying dependency issues by installing a more recent version of a package and regenerating the relevant lockfiles in the process.

Codex can't reach the internet right now, but it does have your repo freshly cloned and made available to its execution environment.

This means it can't `pnpm add @tar-fs@latest` even if you ask it to. So, for now, I'll still be pulling down these branches and fixing them locally or
commenting `@dependabot rebase` on PRs that support it.

Try Wispr Flow in the apps where you already write. You can start free, and I may earn a commission if you subscribe.[See Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## Did it unlock insane productivity gains for me?

Not yet, but I can see how it will once:

- More tasks become one-shottable via additional refinements or model training or perhaps even the ability to multipex between different models for different tasks
- The dev ex around opening and pushing to existing branches to update an already open pull request is improved
- Codex enables more integrations with additional OpenAI platform capabilities such as generating images.
- Codex (potentially) becomes more of the high-level orchestration and signaling layer that humans primarily work out of

At the moment, Codex is useful for flushing the low priority yet numerous and tedious maintenance tasks and small updates at the beginning of the day.

For significant refactoring or feature-building, I'm still better served doing that myself in an IDE with optional LLM support.

![I'm sure that imminent improvements will make Codex even more usable soon](images/img-12-00d5f7.webp)

I'm confident that shortly I'll be able to use Codex as an indeal interface for starting a day of work and for keeping tabs on what needs attention and what is up next.
