来源：https://cursor.com/blog/marketplace
取文：2026-12-15，直接下载

Extend Cursor with plugins

Cursor now supports plugins, allowing agents to connect to external tools and learn new knowledge. Plugins bundle capabilities like MCP servers, skills, subagents, rules, and hooks that extend agents with custom functionality.

We’re starting with a highly curated set from partners such as Amplitude, AWS, Figma, Linear, and Stripe. These plugins span the product development lifecycle, allowing Cursor to deploy services, implement payments, run advanced testing, and more.

You can discover and install prebuilt plugins on the [Cursor Marketplace](https://cursor.com/marketplace) or create your own and [share them](https://cursor.com/marketplace/publish) with the community.

![Plugins spanning the full development lifecycle](images/img-01-98cabc.png)![Plugins spanning the full development lifecycle](images/img-02-00c4f7.png)

### Plugins for the full development lifecycle

Plugins allow Cursor to more effectively use the tools your team already relies on. This lets you orchestrate the entire product development lifecycle in the same place you generate code.

#### **Plan and design**

Access issues, projects, and documents with the [Linear plugin](https://cursor.com/marketplace/linear).

[视频：演示（Mux 播放 ID llBTFuPgMZqBIeT701J2ZDaEuL7BB8AgHfUFijQiBnQo）](https://stream.mux.com/llBTFuPgMZqBIeT701J2ZDaEuL7BB8AgHfUFijQiBnQo.m3u8)

Translate designs into code with the [Figma plugin](https://cursor.com/marketplace/figma).

[视频：演示（Mux 播放 ID a9n7P8X5zSi3UvUATisn01QwcaKvgiESgWp1eQo1Urf4）](https://stream.mux.com/a9n7P8X5zSi3UvUATisn01QwcaKvgiESgWp1eQo1Urf4.m3u8)

#### **Subscriptions and payments**

Build payment integrations with the [Stripe plugin](https://cursor.com/marketplace/stripe).

[视频：演示（Mux 播放 ID hgGPQA02l68UgX9RyeMABJ00HYEniaPaR02QMijVf9vepE）](https://stream.mux.com/hgGPQA02l68UgX9RyeMABJ00HYEniaPaR02QMijVf9vepE.m3u8)

> The Stripe plugin lets Cursor understand how Stripe integrations should be built. It created the products, prices, and payment link using Stripe's APIs, then shipped a working app almost immediately. It's a much faster way to build and test Stripe integrations.

Gus Nguyen

Senior Software Engineer, Stripe

#### **Services and infrastructure**

Deploy and manage infrastructure in Cursor with the [AWS](https://cursor.com/marketplace/aws), [Cloudflare](https://cursor.com/marketplace/cloudflare), and [Vercel](https://cursor.com/marketplace/vercel) plugins.

[视频：演示（Mux 播放 ID p902zXSj2QRoMQuOz88SyBDU01o00gt9cSoM1d82JNqGho）](https://stream.mux.com/p902zXSj2QRoMQuOz88SyBDU01o00gt9cSoM1d82JNqGho.m3u8)

> Cursor now knows our React best practices and can deploy to preview or production directly from the editor.

Elliot Dauber

Software Engineer, Vercel

#### **Data and analytics**

Query production data and surface insights with the [Databricks](https://cursor.com/marketplace/databricks), [Snowflake](https://cursor.com/marketplace/snowflake), [Amplitude](https://cursor.com/marketplace/amplitude), and [Hex](https://cursor.com/marketplace/hex) plugins.

[视频：演示（Mux 播放 ID 81st8nCdZSQ00ppu9AhKAX33W00pjslP4NwIAJ4S6yEe00）](https://stream.mux.com/81st8nCdZSQ00ppu9AhKAX33W00pjslP4NwIAJ4S6yEe00.m3u8)

> With the Amplitude plugin, Cursor can pull in rich behavioral context, analyze growth dashboards, synthesize customer feedback, and turn those insights into concrete recommendations. I can even have Cursor draft a PR immediately.

Frank Lee

Principal Product Manager, Amplitude

### Build and share your own plugins

You can also build your own plugins and share them on the Cursor Marketplace. A plugin combines one or more primitives that agents use to execute tasks:

- [Skills](https://cursor.com/docs/skills): domain-specific prompts and code that agents can discover and run
- [Subagents](https://cursor.com/docs/subagents): specialized agents that allow Cursor to complete tasks in parallel
- [MCP servers](https://cursor.com/docs/mcp): services that connect Cursor to external tools or data sources
- [Hooks](https://cursor.com/docs/hooks): custom scripts that let you observe and control agent behavior
- [Rules](https://cursor.com/docs/rules): system-level instructions to uphold coding standards and preferences

We’re accepting [plugin submissions](https://cursor.com/marketplace/publish) and look forward to seeing what the community builds. We’ve also published some Cursor-built plugins. Check out the [Cursor Team Kit](https://cursor.com/marketplace/cursor/cursor-team-kit) to install our favorite internal workflows for CI, code review, and testing.

### Coming soon

We're working on private team marketplaces so organizations can share plugins internally with central governance and security controls.

Learn more about plugins in our [docs](https://cursor.com/docs/plugins).
