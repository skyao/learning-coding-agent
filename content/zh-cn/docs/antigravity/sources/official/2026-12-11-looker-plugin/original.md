来源：https://cloud.google.com/blog/products/business-intelligence/build-and-query-looker-from-antigravity-with-new-plugin
取文：2026-12-16，直接下载网页，extract.py 抽取，删去页首作者栏与推广块、页尾分类与相关文章

# Build and query Looker from Antigravity with new plugin

Many data teams want to use AI agents to answer business questions, build dashboards, and maintain LookML projects. Without a connection to Looker's semantic layer, an agent has to guess table schemas and write raw SQL directly against the warehouse. That approach bypasses governed LookML metrics, joins, and row-level access controls. Two prompts asking for the same metric can easily return two different numbers.

Connecting an agent to Looker solved the governance problem, but setting it up on every user’s machine was still too much work. Previously, wiring an agent to Looker required four separate manual steps:

1. Download and run a local MCP server binary on your machine.
2. Configure Looker credentials (often a static API Client ID and Client Secret) in local configuration files.
3. Clone the looker-skills repository and register the skill paths in your local agent configuration.
4. Keep the local binary and skill files updated by hand as new tools and skills shipped.

The Looker plugin is now generally available in the Antigravity Marketplace. With a single install, the plugin connects Antigravity to your managed [Looker MCP server](https://cloud.google.com/looker/docs/mcp) over browser-based OAuth and loads specialized Looker skills from the open-source [looker-skills](https://github.com/looker-open-source/looker-skills) repository.

### **Zero-binary setup with managed MCP and OAuth**

The Looker plugin removes the overhead of local setup and credential management by combining three capabilities across Looker and Antigravity.

First, Looker-hosted instances now provide a managed MCP server endpoint at https://<your-looker-domain>/mcp. Because the MCP server runs directly on the Looker instance over HTTPS, there is no local server binary to install and maintain on your laptop.

Second, the plugin uses browser-based OAuth instead of static API keys. Users authenticate in the browser with their own Looker credentials, and every query or LookML operation executes under their existing Looker roles and permissions.

Third, the plugin bundles the MCP-compatible skills from the open-source looker-skills repository with the MCP server configuration. An MCP tool schema tells the agent what parameters an API call accepts, e.g., query or update\_project\_file. The bundled skills teach the agent how to use those tools together: how to structure LookML views and explores, when to use refinements instead of extending a view, how to validate a model in dev mode before you commit and deploy changes in Looker, and how to diagnose slow queries.

### **What you can do with the Looker plugin**

Once the plugin is enabled and authenticated against your Looker instance, Antigravity combines [Looker MCP server tools](https://cloud.google.com/looker/docs/admin-panel-platform-mcp) with bundled domain skills to handle five core workflows:

1. Explore governed data by discovering models, explores, dimensions, measures, filters, and parameters, then querying the semantic model instead of writing unvalidated SQL.
2. Run and build user-defined content by executing saved Looks, creating new Looks, and assembling or updating dashboards and dashboard filters.
3. Author and validate LookML by switching into development mode, inspecting and editing project files, validating models, and running LookML data tests.
4. Tune query and LookML performance using the bundled looker-performance-optimizer skill to audit slow explores, join relationships, caching policies, datagroups, and persistent derived tables (PDTs).
5. Check instance health by running built-in MCP diagnostics for pulse checks, usage analysis, and unused content cleanup.

For example, you can ask Antigravity:

- "List the models and explores available in my Looker instance, then show monthly revenue by region for the last two quarters."
- "Switch to dev mode, add a gross margin measure to the orders view, and validate the LookML project before I commit."
- "Review why the executive sales dashboard is slow and suggest caching datagroup or PDT updates for the underlying explore."

### **Configure OAuth and install the plugin**

Connecting your Looker instance to Antigravity takes three steps: two one-time tasks by a Looker administrator (enabling managed MCP tools and registering the OAuth client), followed by installing the plugin in Antigravity.

First, enable managed MCP tools on your instance. By default, all tools on the Looker-managed MCP server are disabled. In the Looker **Admin** panel, go to **Platform > MCP** and enable the tools you want Antigravity users to access (see the [MCP admin settings guide](https://cloud.google.com/looker/docs/admin-panel-platform-mcp)).

Second, if your Looker instance has not yet registered Antigravity as an OAuth client application, a Looker admin can register it using the Looker API Explorer:

1. In your Looker instance, open **Admin > API > Use API Explorer** (or navigate to `https://<your-looker-domain>/extensions/marketplace_extension_api_explorer::api-explorer/4.0/methods/Auth/register_oauth_client_app`).
2. Select the **Run It** tab for `register_oauth_client_app` (`POST /api/4.0/oauth_client_apps/{client_guid}`).
3. Enter `antigravity` in the `client_guid` field, paste the following JSON payload into the body field, check the confirmation box, and click Run:

{
"redirect\_uri": "https://antigravity.google/oauth-callback",
"display\_name": "antigravity",
"description": "antigravity",
"enabled": true
}

Once the OAuth client is registered on your instance, any authorized Looker user can install the plugin in Antigravity:

1. Open Antigravity and navigate to **Customizations > Plugins** (or run `/plugin` in the CLI).
2. Search for **Looker** in the Agent Marketplace and click **Add**.
3. When prompted for **Looker Instance FQDN**, enter the fully qualified domain name of your Looker instance (for example, `mycompany.cloud.looker.com`, without `https://`).
4. Complete the browser OAuth login prompt to authorize Antigravity with your Looker credentials.

![https://storage.googleapis.com/gweb-cloudblog-publish/images/1_-_Looker_Plugin_in_Antigravity_Marketpla.max-2000x2000.png](images/img-01-f66b6b.png)

The Looker plugin in the Antigravity Marketplace bundles a pre-configured connection to the managed Looker MCP server and specialized skills for LookML development, querying, dashboard building, and performance optimization.

### Getting started

To start building and querying Looker from Antigravity, use the instructions above and try any of the following:

1. Try a first-run prompt right after signing in to verify your connection, such as "Show the Looker projects and models I have access to" or "Run a pulse check on my Looker instance."
2. Explore the open-source [looker-skills repository on GitHub](https://github.com/looker-open-source/looker-skills) to review the bundled skills along with additional Looker skills (such as architecture, custom visualizations, and CLI workflows), or to file feedback and issues.
3. Read the [Looker-managed MCP server documentation](https://cloud.google.com/looker/docs/mcp) for Looker-hosted instances. If you run a customer-hosted Looker instance (which cannot use the Looker-managed MCP server), follow the [MCP Toolbox for Databases Looker guide](https://cloud.google.com/looker/docs/connect-ide-to-looker-using-mcp-toolbox) instead.