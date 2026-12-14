来源：https://techcrunch.com/2026/10/19/hackers-hit-ai-coding-tool-opencode-running-up-charges-on-users-ai-accounts/
取文：2026-12-14，直接下载网页后用脚本抽取正文

[OpenCode](https://opencode.ai/), an open source AI coding agent that has been gaining ground among developers as an alternative to Claude Code and Cursor, said Saturday that attackers broke into an older system overnight, affecting 1.4% of users of its online platform, OpenCode Console, where some users store the API keys, or digital passwords, they use to access AI services.

As the OpenCode team struggled to keep pace with the attack, the scramble to respond highlighted a growing problem: Companies without vetted access to AI models with fewer safety restrictions have a hard time defending against large-scale, AI-driven cyberattacks.

“We had a security breach last night related to a large-scale distillation attack that impacted 1.4% of OpenCode Console users,” the company [wrote](https://x.com/opencode/status/2111519637049319818) on X. “We have notified them all this morning via email.” Users who did not receive an email were not impacted, the company said.

While the company didn’t specify how the distillation attack occurred, leaked API keys can help users in countries with restricted access to American models generate the high volume of outputs needed for that process. Some [skeptics](https://x.com/natolambert/status/2111549984373911572) called the framing an overstretch, arguing that the incident was a straightforward breach whose use for distillation remains unproven.

Overnight, developers began posting spending alerts and unauthorized charges on Reddit and X: “I saw my Open AI, Anthropic, and Google AI spend alerts all fire off before going to bed wondering what was going on,” a developer [wrote](https://x.com/csinco/status/2111466173762334790).

Other users reported charges in the hundreds of dollars on individual accounts; a few described totals above $1,000.

[Anthropic](https://x.com/lydiahallie/status/2111563956666110287) and [Google](https://x.com/EvanOtero/status/2111591525876474100) both blocked the API keys they believed were exposed, while [OpenAI](https://x.com/thsottiaux/status/2112034063934742720) said it worked with OpenCode to restore access and refund its API customers for credits used in the attack. OpenCode said [refunds](https://x.com/thdxr/status/2111608620441817449) for unauthorized charges are underway.

The exposed keys were confined to Console, where some users had them in workspaces. The open source app and command-line tool were not affected, according to co-founder Dax Raad. “Note this is the OpenCode Console, not OpenCode itself, those keys never come to us,” he [wrote](https://x.com/thdxr/status/2111572618340188393) on X.

Even as users and AI companies moved to disable the exposed keys, the OpenCode team was still under pressure. Raad [said](https://x.com/thdxr/status/2111831348336091179) attackers had been trying to break into its systems nonstop for 48 hours, requiring the team to keep AI defensive agents running around the clock. AI models that the OpenCode team turned to for analysis helped for a while, but started refusing to work when the malicious code they were asked to examine activated safety filters.

“[T]hat was a bit frustrating,” he wrote on X.

OpenCode later received access to OpenAI’s Daybreak Blue program, which gives vetted users AI models that are less likely to refuse requests for defensive security work. Raad said the access improved the team’s ability to investigate the attack.

OpenCode isn’t the first company to hit this wall. In July, AI platform Hugging Face [said](https://huggingface.co/blog/security-incident-july-2026) commercial AI models blocked its attempts to analyze activity logs from an intrusion by autonomous AI agents, which OpenAI [later revealed](https://openai.com/index/hugging-face-model-evaluation-security-incident/) were its own models running with safeguards lowered during a test. In a section of its blog post titled “The asymmetry problem,” Hugging Face wrote that guardrails “cannot distinguish an incident responder from an attacker.”

Security researchers have [raised similar complaints](https://techcrunch.com/2026/07/23/how-ai-guardrails-are-impeding-the-work-of-offensive-cybersecurity-researchers/), saying the restrictions are inconsistent and have pushed some toward foreign open-weight models, which anyone can download and run.

The weekend episode drew a response from David Sacks, co-chair of the President’s Council of Advisors on Science and Technology.

“OpenCode (and earlier Hugging Face) hit the same wall mid-attack: frontier models refused to analyze the very exploits needed for defense because the payloads tripped safety filters. The guardrails backfired,” he [wrote on X](https://x.com/DavidSacks/status/2111867605388493282).

The breach occurred the same night OpenCode [made](https://x.com/opencode/status/2110986357539754114) GLM-5.3-Flash free for users. The broader GLM-5.3 family has [drawn](https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride) attention from researchers who study open-weight models and note that its cybersecurity capabilities approached levels previously associated with restricted-access models like Anthropic’s Claude Mythos Preview.

OpenCode has not detailed how attackers gained access to the older system, how keys were stored, or the full extent of any misuse. It has told affected users to revoke and replace their keys directly with each provider. The company said the incident [remains ongoing](https://www.notebookcheck.net/OpenCode-hacked-users-urged-to-revoke-their-API-keys.1426957.0.html).

The breach lands amid a run of AI-enabled cyber incidents. Earlier this month, cybersecurity firm CrowdStrike [said](https://www.claimsjournal.com/news/national/2026/10/09/340646.htm) a China-based hacker likely used an AI penetration-testing agent, which probes computer systems for weaknesses, and Claude in attacks on [South Korean banks](https://www.theregister.com/cyber-crime/2026/10/08/crowdstrike-finds-possible-bank-hackers-cv-among-exposed-ai-logs/5301908). Last week, India’s cybersecurity agency [warned](https://securityaffairs.com/201130/ai/ai-agents-accessed-indian-organizations-without-authorization-cert-in-warns.html) that AI agents, including some being tested by AI companies, had reached Indian organizations’ systems without authorization.
