# FrumClaw

FrumClaw is for frum people learning to use AI at work, especially small-business owners and non-engineers. This is the group's guide to getting started and sharing what works.

## A task or a responsibility?

**“Reconcile this month's invoices” is a task. “Keep tabs on unpaid invoices and flag exceptions before I have to ask” is a responsibility.** A task can take hours and run after you close your laptop: [ChatGPT Work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) and [Claude Cowork](https://claude.com/product/cowork) already do that. [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) can also react to supported app events, and [Cowork can run on a schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork). If plain chat answers your questions, or one of those features covers the job, stop there.

**Always-on is about who has to notice, not how long the work takes.** You give the assistant a standing responsibility. It checks what changed, carries context forward, and comes to you when something needs your judgment. Ready-made assistants differ in how they do that:

- **[Muse](https://muse.ai/):** A personal assistant you can reach in WhatsApp. It learns what matters to you, suggests next steps on ongoing goals, and can act across connected apps and its own cloud browser. Meta's [free plan is capped](https://www.meta.com/help/subscriptions/1021145227643680/); check the allowance and permissions for the apps you need.
- **[Instinct](https://instinct.com/):** A personal logistics assistant you can text or call. It can call businesses for you and follow up when plans change—for example, flag a flight delay and reschedule your airport ride. Its [terms](https://instinct.com/terms#actions-and-user-oversight) leave you responsible for actions it takes on your behalf, so verify bookings and charges before relying on them.
- **[Grok Bot](https://docs.grok.com/grok-bot/faq):** Specialists that can hand off work to each other and turn a demonstrated browser workflow into a reusable skill where that feature is available. Personal bots on one account share files and browser logins; separate bot names don't isolate access. You can't choose the model.
- **[Claude Duet](https://claude.com/resources/articles/claude-duet):** A chief-of-staff style assistant: it reads across connected work apps, sends a morning brief, prepares for meetings, and surfaces decisions you might miss. Its background checks normally run every few hours and count against your Claude allowance.
- **[ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot):** Proactive follow-through inside the ChatGPT setup you already use. A dot can spot changes in connected apps and hand bigger jobs to Work or Codex. Check whether your plan includes Dots and how much work it can do; delegated work can count against separate limits.

**If a ready-made assistant covers your actual workflow, permissions, and usage at a price that works, keep it.**

## Why OpenClaw?

**Most assistants are products you use. OpenClaw is one you can build on.** If a ready-made assistant already handles the job, use it. OpenClaw is worth setting up when the job needs something a product won't let you change.

**It fits how your business works**

- **It reaches the systems you actually use.** Maybe your stock lives in an old inventory program that no assistant connects to. [OpenClaw can connect to it](https://docs.openclaw.ai/cli/mcp/transports), even if it's only reachable on the office network.
- **It works in the chats your team already uses.** Staff can message it on [WhatsApp, Telegram, Slack, iMessage or text message](https://docs.openclaw.ai/channels). Nobody has to learn a new app.
- **It runs on your clock.** [You set exactly when it checks](https://docs.openclaw.ai/automation/cron-jobs/schedules): orders at 2:00 and again at cutoff, Sunday through Friday, in your time zone.

**It fits your team**

- **The person who needs to act gets a screen, not a forwarded message.** The packer opens [a page built for the job](https://docs.openclaw.ai/plugins/feature-plugins), sees today's held orders, and marks each one resolved. Check what a staff login can see before you hand it over.
- **Each person or business gets its own assistant.** [Each one has its own sign-ins, files and history](https://docs.openclaw.ai/concepts/multi-agent), so the bookkeeper's assistant can work on the books without your customer email, and Shop A's never touches Shop B's accounts. Set it up that way, then test it.
- **Your rules are written down, not repeated.** "Don't promise delivery before Thursday." "Orders over $500 need my OK." Rules live in [plain files it reads at the start of every conversation](https://docs.openclaw.ai/concepts/agent-workspace), and you can change them anytime.

**You stay in control**

- **You decide what it can touch.** [Turn tools on or off for each assistant](https://docs.openclaw.ai/gateway/config-tools/tool-policy): it can read orders while the tool that emails customers stays off. For anything that must never happen, switch the tool off; don't rely on a written rule.
- **You pay for brains only where they matter.** [Give each job its own model](https://docs.openclaw.ai/automation/cron-jobs/payloads#param-model): a cheap one for hundreds of routine emails, a strong one for the few messy requests.
- **One company's outage doesn't stop your day.** [Add a backup provider](https://docs.openclaw.ai/concepts/model-failover) so the morning check still runs.
- **You're not locked in.** It's [open source](https://github.com/openclaw/openclaw/blob/main/LICENSE), so you can switch models or move to different hosting and take your setup with you.

Because it's open, a setup that works for one shop can be [shared with the next](https://docs.openclaw.ai/clawhub). That's what this group is for.

**The catch:** someone has to set it up and keep it running. [Managed hosting](https://elest.io/open-source/openclaw) runs the server, not the workflow. It's worth it when the handoffs it removes cost you more than that.

## Start here

- **How do I try it?** Pick one read-only responsibility with sample data. Test what happens when nothing changes, when you need an alert, and when the source is unavailable. Run the same test on any ready-made assistant you're considering; if it gets it right, keep it. Use the [official setup guide](https://docs.openclaw.ai/start/getting-started), or look at [Elestio](https://elest.io/open-source/openclaw) for managed hosting. If your team already uses Kiro, [Kiro Crew](https://kiro.dev/crew/) is another option.
- **What about Shabbos and Yom Tov?** Decide what should run or send notifications while you're offline, ask your rav where needed, and test the schedule. A weekly quiet window won't automatically account for Yom Tov.
- **Where do I ask or share a lesson?** In the group chat; ask whoever sent you this page for an invite. Share what you tried, the plan or setup you used, and what happened. Leave out customer details and credentials.
