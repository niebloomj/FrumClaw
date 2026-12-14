| Documented feature · Dec 14, 2026<br>? = unverified, availability may vary by plan or host | [Muse](https://muse.ai/) | [Instinct](https://instinct.com/) | [Grok Bot](https://docs.grok.com/grok-bot/overview) | [Claude Duet](https://claude.com/resources/articles/claude-duet) | [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) | [OpenClaw](https://docs.openclaw.ai/start/getting-started) | [Hermes Agent](https://hermesagent.com/docs) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hosted execution environment | [Dedicated Linux VM][product0] | ? | [Persistent computer shared by your Bots][product2] | [Virtual machine][product3] | [Cloud computer][product4] | [Hostinger managed Docker deployment][host] | [Hermes Cloud dedicated instance][hc] |
| Self-hosted deployment documented | ? | ? | ? | ? | ? | [Docker][doc] | [VPS or serverless][product6] |
| WhatsApp messaging | [Yes][product0] | [Yes][is] | ? | ? | ? | [Yes][wa] | [Yes][product6] |
| WhatsApp group access rules | ? | ? | ? | ? | ? | [Group allowlist and mentions][wg] | [Group and sender policies][hw] |
| Telegram messaging | ? | [Yes][product1] | ? | ? | ? | [Yes][occh] | [Yes][product6] |
| Signal messaging | ? | [Yes][product1] | ? | ? | ? | [Plugin][occh] | [Yes][product6] |
| Slack integration | ? | ? | [Bot in Slack][product2] | [Connected app][da] | [Connect from desktop][product4] | [Channel plugin][occh] | [Messaging gateway][product6] |
| Voice input | [Voice mode][product0] | [Calls][product1] | [Calls and voice notes][product2] | [Voice input][product3] | ? | [Voice call plugin][call] | [Voice mode][hv] |
| Email integration | [Connected email][product0] | [Connected email][product1] | [Gmail triggers][gr] | [Gmail][da] | [Connected inbox or eligible dot address][product4] | [IMAP trigger and Gmail push][audit] | [Email channel][product6] |
| Calendar integration | [Connected calendar][product0] | [Connected calendar][product1] | [Schedule syncing][product2] | [Google Calendar][da] | [Connected calendar checks][product4] | ? | ? |
| Browser capability | [Cloud browser][product0] | [Web browsing][is] | [Yes][product2] | [Dedicated browser VM][ds] | [Yes][product4] | [Browser on gateway host][ocbro] | [Browser tools][product6] |
| User takeover of agent browser | [Yes][product0] | ? | ? | [Yes][ds] | [Yes][product4] | ? | ? |
| Access to user's own computer | ? | ? | ? | ? | [Off by default, revocable][product4] | [Optional signed-in Chrome profile][ocbro] | [Local terminal backend][product6] |
| Recurring tasks | [Business scheduled tasks][mb] | ? | [Scheduled routines][product2] | [Scheduled tasks][product3] | [Recurring checks][product4] | [Cron jobs][cron] | [Cron jobs][hct] |
| Inbound webhook triggers | ? | ? | [Yes][gr] | ? | ? | [Yes][oche] | [Yes][hmcp] |
| Background updates | [Goal suggestions][product0] | [Flight delay alerts][product1] | [Routine results][gr] | [Morning brief and app alerts][product3] | [Background research and updates][product4] | [Periodic heartbeat][heart] | [Scheduled delivery][hct] |
| Memory across conversations | [Learns preferences][product0] | ? | [Remembers preferences][product2] | [Uses Claude memory][product3] | [Reads and creates memories][product4] | [Workspace memory][mem] | [Persistent memory and session search][product6] |
| Reusable skills | ? | ? | [Saves demonstrated steps][product2] | [Uses Claude skills][product3] | [Local skills with computer access][product4] | [Skills][skills] | [Creates and updates skills][product6] |
| MCP server connections | ? | ? | [Yes][gmc] | ? | ? | [Yes][om] | [Yes][product6] |
| Multiple model providers | ? | ? | ? | ? | ? | [Yes][models] | [Yes][product6] |
| OpenRouter integration | ? | ? | ? | ? | ? | [Yes][router] | [Yes][product6] |
| Model override for a job or agent | ? | ? | ? | ? | ? | [Per scheduled job][job] | [Per named agent][ha] |
| Agent-to-agent delegation | ? | ? | [Bot handoffs][product2] | ? | ? | [Named targets][sub] | [Delegated subtasks][hd] |
| Tool permissions by named agent | ? | ? | ? | ? | ? | [Allow and deny lists][tools] | [Individual toolsets][ha] |
| Tool permissions for spawned sub-agents | ? | ? | ? | ? | ? | [Parent or target policy, then child restrictions][child] | [Built-in delegation inherits parent toolsets][hd] |
| Shared or separate worker environments | ? | ? | [Bots share one computer][product2] | ? | ? | [Sandbox scope by session, agent or shared][ocu] | [Separate terminal sessions for children][hd] |
| Configurable command execution backends | ? | ? | ? | ? | ? | [Docker, Podman, SSH and others][ocu] | [Docker, SSH, Modal, Daytona and others][product6] |
| Command approval mechanism | ? | ? | [Auto Review and Ask first rules][ga] | ? | ? | [Host policy, allowlist and optional confirmation][ocap] | [Backend-dependent command checks][hp] |
| Approval for external actions | [Email and purchase prompts][product0] | [Purchase confirmation][product1] | [Rules can require review][ga] | [Sensitive action prompts, scheduled exceptions][product3] | [Auto-review for replies from dot address][product4] | ? | ? |
| App and tool access controls | [Per-connector permissions][ms] | [Revoke connected accounts][product1] | [Connector removal][ga] | [Disconnect shared Claude apps][ds] | [Plugin permissions][product4] | [Agent-specific tool rules][tools] | [Agent-specific toolsets][ha] |
| Activity records | [Action history][product0] | ? | ? | ? | [Activity and scheduled runs][product4] | [Metadata-only ledger][oaud] | [Session search][hmm] |
| Credential handling | ? | ? | [Vault and secure forms][ga] | [Sign-in tokens kept outside work VM][ds] | [Eligible accounts can use 1Password][product4] | [Secret references][osec] | [Optional isolated login copy][hcre] |
| Default agent sandbox mode | ? | ? | ? | ? | ? | [Off at agent level][ocu] | ? |
| Command checks inside containers | ? | ? | ? | ? | ? | ? | [Docker skips dangerous-command checks][hp] |
| Group chat approval rights | ? | ? | [Only the requester can approve][ga] | ? | ? | ? | ? |
| Separation of agent context | ? | ? | ? | ? | ? | [Separate workspaces and sessions][multi] | [Named agents have individual memories][product6] |
| Minimum interval between scheduled runs | ? | ? | [5 minutes][gr] | ? | ? | ? | ? |
| Email sending without manual confirmation | ? | ? | [After Auto Review clearance][ga] | ? | [Eligible dot address can reply to owner and included recipients after auto-review][product4] | ? | ? |

[audit]: https://docs.openclaw.ai/start/why-openclaw/openclaw-and-hermes-agent
[call]: https://docs.openclaw.ai/plugins/voice-call
[child]: https://docs.openclaw.ai/tools/subagents/tool-policy
[cron]: https://docs.openclaw.ai/automation/cron-jobs
[da]: https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
[doc]: https://docs.openclaw.ai/install/docker
[ds]: https://claude.com/resources/articles/claude-duet-safety-privacy-and-security
[ga]: https://docs.grok.com/grok-bot/approvals-security-and-privacy
[gmc]: https://docs.grok.com/grok-bot/mcp
[gr]: https://docs.grok.com/grok-bot/routine-triggers
[ha]: https://hermesagent.com/docs/user-guide/bot-mode
[hc]: https://hermesagent.com/cloud
[hcre]: https://hermesagent.com/docs/user-guide/profiles
[hct]: https://hermesagent.com/docs/user-guide/features/cron
[hd]: https://hermesagent.com/docs/user-guide/features/delegation
[heart]: https://docs.openclaw.ai/gateway/heartbeat
[hmcp]: https://hermesagent.com/docs/user-guide/messaging/webhooks
[hmm]: https://hermesagent.com/docs/guides/troubleshooting-agent-quality
[host]: https://docs.openclaw.ai/install/hostinger
[hp]: https://hermesagent.com/docs/user-guide/security
[hv]: https://hermesagent.com/docs/user-guide/features/voice-mode
[hw]: https://hermesagent.com/docs/reference/environment-variables
[is]: https://instinct.com/status
[job]: https://docs.openclaw.ai/automation/cron-jobs/payloads#param-model
[mb]: https://muse.ai/business
[mem]: https://docs.openclaw.ai/concepts/memory
[models]: https://docs.openclaw.ai/concepts/model-providers
[ms]: https://muse.ai/security-and-privacy
[multi]: https://docs.openclaw.ai/concepts/multi-agent
[oaud]: https://docs.openclaw.ai/gateway/audit
[ocap]: https://docs.openclaw.ai/tools/exec-approvals
[ocbro]: https://docs.openclaw.ai/tools/browser
[occh]: https://docs.openclaw.ai/gateway/config-channels
[oche]: https://docs.openclaw.ai/automation/hooks
[ocu]: https://docs.openclaw.ai/gateway/sandboxing/modes-scope-and-backend
[om]: https://docs.openclaw.ai/tools/mcp
[osec]: https://docs.openclaw.ai/start/why-openclaw/secrets
[product0]: https://muse.ai/
[product1]: https://instinct.com/
[product2]: https://docs.grok.com/grok-bot/overview
[product3]: https://claude.com/resources/articles/claude-duet
[product4]: https://help.openai.com/en/articles/20001530-getting-started-with-your-dot
[product6]: https://hermesagent.com/docs
[router]: https://docs.openclaw.ai/providers/openrouter
[skills]: https://docs.openclaw.ai/tools/skills
[sub]: https://docs.openclaw.ai/tools/subagents
[tools]: https://docs.openclaw.ai/tools/multi-agent-sandbox-tools
[wa]: https://docs.openclaw.ai/channels/whatsapp
[wg]: https://docs.openclaw.ai/group-messages
