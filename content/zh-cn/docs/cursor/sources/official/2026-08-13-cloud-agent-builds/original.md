来源：https://cursor.com/blog/builds
取文：2026-12-15，直接下载

Cloud agents start 3x faster with builds

Agents are only as capable as the environments they run in. Fast, reliable development environments allow agents to take ambitious, long-running tasks from start to finish.

Until now, every cloud session began with extensive setup: boot a machine, clone the repositories, and run the install script. On a large, complex repo, this just-in-time boot could take several minutes before the agent started executing.

Today we're introducing builds: ready-to-use copies of your development environment that Cursor prepares continuously in the background, at no additional cost. When you kick off an agent, it starts in a ready environment so you get a response up to 3x faster.

And when a bad commit or dependency update breaks your environment, agents keep using the last successful build. Your work continues uninterrupted while you debug in the background.

[视频：演示（Mux 播放 ID ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s）](https://stream.mux.com/ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s.m3u8)

## Faster boot times

A build is a copy of your development environment that Cursor prepares in the background. By default, Cursor runs a new build every hour. Instead of setting up the environment from scratch each session, agents boot into a ready version: repos cloned, dependencies installed, and the install script fully executed.

When a build succeeds, it becomes the environment that future agents start from. Cursor keeps warm copies ready with new agents forking a live machine instead of restoring one from disk. This allows sessions to start almost instantly instead of keeping the next agent waiting.

With environment setup already complete, agents get to real work much faster. At Cursor, our internal environments now boot 10x faster and time to first token is 3x faster.

Our customers are seeing the same:

FaireHeadwayDescript

We kick off more than 2,000 automated agent runs a week without any manual prompting. With builds, every run boots quickly into an environment we know is good and broken builds never take down the agent fleet. Our largest, most complex repos now start in just a few seconds.

That combination of speed and reliability is what lets us hand more of our engineering work to agents that run entirely on their own.

Blair McAlpine

Senior Engineer, Faire

## More resilient agents

Cloud agents always start from the latest successful build. If a dependency bump breaks your install script or a Docker build fails, that build never becomes active and you're notified of the issue. New and existing sessions keep running safely while you debug the environment in the background, either manually or with an agent.

## Better observability and easier debugging

You can now inspect each build directly in your Cloud Agents dashboard, with:

- A **Builds** tab for each environment, with type, status, start time, and versioning
- Build details with logs and the exact commit SHAs the build captured
- A record that ties each agent run to exactly the build it used
- A configurable threshold for a build's git state so agents don't start too far behind your default branch

Agents can also inspect and manage builds using the built-in Cursor Cloud MCP.

![Build details in the Cloud Agents dashboard, including logs and commit SHAs](images/img-01-a99405.png)

## Get started with builds today

For an existing environment, open it in the [Cloud Agents dashboard](https://cursor.com/dashboard/cloud-agents#environments), go to the **Builds** tab, and click **Enable Builds**. Or click **Run setup agent** first to test the migration and review any proposed config changes.

Because builds work by using filesystem snapshots, there are a few things worth checking at this stage:

- Update your install command to cover anything that can be prepared ahead of time, like dependencies
- If install needs credentials for private registries, use team or environment secrets. User secrets stay out of builds and are added when the agent starts.
- The start command still runs when you first prompt an agent. Use it for services that must be fresh when the session begins, like bringing up Docker containers or other long-running processes

On August 17th, all new and existing environments will use builds by default, with no additional cost to you.

Learn more in our [docs](https://cursor.com/docs/cloud-agent/builds).
