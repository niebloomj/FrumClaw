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

**OpenClaw is worth it when you can hand off a whole piece of work, not just get a better answer.**

Say your shop takes orders by email, but stock lives in a separate system. Every afternoon, someone checks tomorrow’s orders, chases missing items, and tells the packing team what to hold. A ready-made assistant might already do enough. But if someone still has to export stock, copy problems into a spreadsheet, and chase the team, you haven’t handed off the job.

With [OpenClaw](https://openclaw.ai/), you can [connect the stock system](https://docs.openclaw.ai/cli/mcp/transports), give staff [one list of orders to fix](https://docs.openclaw.ai/plugins/feature-plugins) without giving them access to your inbox, and [alert you](https://docs.openclaw.ai/automation/cron-jobs) only when an order is still at risk at cutoff. Use a [low-cost model](https://docs.openclaw.ai/concepts/models) to sort routine emails and a stronger one for messy customer requests. If the model gets too expensive, you can switch providers without starting the workflow over.

**The payoff:** fewer missed orders and no one copying the same information between apps every day. It’s worth the setup only if that saves more than it costs to build and maintain. Managed hosting can run OpenClaw for you; someone still has to own the workflow.

[Compare the options by what they can do for your business](docs/assistant-comparison.md).

## Start here

- **How do I try it?** Pick one read-only responsibility with sample data. Test what happens when nothing changes, when you need an alert, and when the source is unavailable. Use the [official setup guide](https://docs.openclaw.ai/start/getting-started), or look at [Elestio](https://elest.io/open-source/openclaw) for managed hosting. If your team already uses Kiro, [Kiro Crew](https://kiro.dev/crew/) is another option.
- **What about Shabbos and Yom Tov?** Decide what should run or send notifications while you're offline, ask your rav where needed, and test the schedule. A weekly quiet window won't automatically account for Yom Tov.
- **Where do I ask or share a lesson?** In the group chat; ask whoever sent you this page for an invite. Share what you tried, the plan or setup you used, and what happened. Leave out customer details and credentials.
