来源：https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html
取文：2026-12-15，Wayback 快照 20261214201810（原站返回 Cloudflare 验证页）

![](images/img-01-f89504.webp)

Threat actors are exploiting a recently patched security flaw impacting Vite to deliver a new implant designed to steal credentials and tokens associated with artificial intelligence (AI) coding tools like Anthropic Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI.

The [activity](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity) has been found to weaponize [CVE-2026-140097](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html) (CVSS score: 9.1), a critical improper escaping vulnerability that could be exploited to read sensitive data or execute arbitrary code. Successful exploitation requires Vite dev servers reachable from the network using the --host or server.host config option.

The implant "listens on a hidden path, /\_sw\_rpc, inside the developer's own dev server, and it goes after the credentials of AI coding tools before anything else: the Claude Code login, including the copy macOS keeps in the Keychain, OpenAI Codex tokens, and Google OAuth tokens held by Antigravity and the Gemini CLI," Lupovis said.

Specifically, the payload patches Node.js's "http.Server.prototype.emit" and "https.Server.prototype.emit" methods and parses any HTTPS POST request to a path ending in "/\_sw\_rpc" and then extracts and runs its as JavaScript inside the dev server.

It also aims to extract credentials and tokens associated with the following AI coding tools -

- Anthropic Claude (~/.claude/.credentials.json, ~/.claude.json, and "Claude Code-credentials" item from the iCloud Keychain on macOS systems)
- OpenAI Codex (~/.codex/auth.json and searches for the OAuth client ID via a grep command)
- Google Antigravity (acp\_token.json and state.vscdb)
- Files related to Gemini CLI (oauth\_creds.json), OpenCode (antigravity-accounts.json), OpenClaw, Hermes
- Configurations for API relays such as cli-proxy-api, 9router and sub2api
- Environment variable (.env\*)
- Amazon Web Services (~/.aws)
- Docker Compose
- Kubernetes (~/.kube/config)
- n8n (~/.n8n/config)
- Supabase
- Firebase
- Cloudflare Workers configurations

In addition, the malware abuses the user's privileges to achieve privilege escalation and obtain root-level access. If the user has passwordless sudo (i.e., the ability to run commands without providing a password), it leverages it.

If that's not the case, but the user can reach the Docker socket ("/var/run/docker.sock"), the toolkit starts a privileged container from a local image, mounts "/etc," and modifies the host's sudo configuration to grant passwordless sudo privileges.

![](images/img-02-f2ca7d.webp)

"It hides a /\_sw\_rpc endpoint inside the dev server, escalates to root through the Docker socket, plants an SSH key and takes the victim's own private key," Xavier Bellekens, CEO and co-founder of Lupovis, said in a statement shared with The Hacker News. "There is no C2: results come back inside the attacker's own requests."

The threat intelligence company said it discovered three different versions of the implant that were used within a span of seven hours on December 12, 2026, adding that the activity is different from a different family called LILITH\_VITE\_V3 that targeted its sensors as early as November 15, 2026, which is two weeks earlier than the campaign that VulnCheck reported late last week.

The attackers behind the activity have been found to employ five different methods to get the malicious payload into a Vite development server and exploit CVE-2026-140097 to retrieve information or execute code -

- Hiding code inside "[import.meta.glob](https://vite.dev/guide/features#glob-import)" that causes attacker-controlled JavaScript to be evaluated (used by versions 1 and 2 of the payload)
- Using the \_\_vite-optional-peer-dep virtual module to inject the payload and return the results without making a separate outbound connection by modifying the Node.js's HTTP response handling mechanism to include the results as a JavaScript comment beginning with "//"
- Serving files like /proc/self/environ, /root/.claude/.credentials.json, and /root/.openclaw/openclaw.json to harvest sensitive data without executing a payload
- Splitting the malicious payload into smaller chunks to bypass restrictions on servers that impose limits on URL length
- Using a two-step loading process that introduces a stripped-down Base64-encoded stub that serves as conduit to decompress and execute the actual payload that's passed as a Base64URL argument (used by version 3 of the payload)

Both the families -- /\_sw\_rpc and LILITH\_VITE\_V3 -- make use of the import.meta.glob technique and have a proclivity for going after AI coding tool credentials. According to Lupovis, 48 addresses located across 39 networks in 20 countries have been found to carry the former.

Because the attacks target Vite dev servers reachable from the internet, the end goal appears to single out developer environments with an aim to harvest their credentials, particularly focusing on AI tools.

"That user's home directory is where Claude Code, Codex, the Gemini CLI and Antigravity keep their logins," Lupovis said. "Those logins are subscriptions and API quota that can be resold through the very relay tools the payload also targets. They often carry access to company repositories and cloud accounts as well."

Users who have dev servers exposed are advised to check for signs of compromise, and if detected, terminate the servers, remove the attacker's SSH key from the authorized\_keys file, replace the public keys, revoke AI tool sessions, and rotate every secret accessible via an environment variable or configuration file.

The active exploitation of CVE-2026-140097 has prompted the U.S. Cybersecurity and Infrastructure Security Agency (CISA) to add the flaw to its Known Exploited Vulnerabilities (KEV) catalog, requiring federal agencies to apply the fixes by December 14, 2026.
