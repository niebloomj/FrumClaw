# FrumClaw

FrumClaw is for frum people learning to use AI at work, especially small-business owners and non-engineers. This is the group's guide to getting started and sharing what works.

## A task or a responsibility?

**“Reconcile this month's invoices” is a task. “Keep tabs on unpaid invoices and flag exceptions before I have to ask” is a responsibility.** A task can take hours and run after you close your laptop: [ChatGPT Work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) and [Claude Cowork](https://claude.com/product/cowork) already do that. [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) can also react to supported app events, and [Cowork can run on a schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork). If plain chat answers your questions, or one of those features covers the job, stop there.

**Always-on is about who has to notice, not how long the work takes.** You give the assistant a standing responsibility. It checks what changed, carries context forward, and comes to you when something needs your judgment. [Muse](https://muse.ai/), [Instinct](https://instinct.com/), [Grok Bot](https://docs.grok.com/grok-bot/overview), [Claude Duet](https://claude.com/resources/articles/claude-duet) and [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) all do this. Treat them as one kind of product: try the one that already works with your apps, and see whether it catches what you'd want caught.

## Why OpenClaw?

**Ready-made assistants are products you use. OpenClaw is one you can change.** By ready-made assistants, we mean the ones above: Muse, Instinct, Grok Bot, Claude Duet and ChatGPT Dots. **If one of them already does what you need, use it.** It's less work. OpenClaw is worth setting up when you hit something those products can't do:

- **You're not tied to one AI company.** Each ready-made assistant runs on the AI its own company chose, at that company's prices. OpenClaw works with [models from many companies](https://docs.openclaw.ai/concepts/model-providers).
  - **Pay top dollar only where it matters.** Use a cheap model for hundreds of routine emails and the strongest one only for the few messy requests. You can [pick the model for each job](https://docs.openclaw.ai/automation/cron-jobs/payloads#param-model).
  - **Switch when prices change.** If one company raises prices, or another releases a better or cheaper model, point OpenClaw at it. Your setup stays the same.
  - **Your assistant's memory stays yours.** What it learns about your business (customers, rules, past decisions) is [kept in files on your own setup](https://docs.openclaw.ai/concepts/memory). With a ready-made assistant, it lives in that company's account, and if you switch, you start teaching from scratch.
- **When something breaks, it can fix itself.** OpenClaw is [open source](https://github.com/openclaw/openclaw), so it can read its own code. If something goes wrong, ask it to find out why. It can track down the cause and send a fix to the OpenClaw team. With a ready-made assistant, you report the problem and wait.
- **It can build what's missing.** Ask OpenClaw for a tool and it [adds it to itself](https://docs.openclaw.ai/plugins/feature-plugins). No new software to buy, and no copying between the AI and a spreadsheet. For example:
  - **For you:** a page of overdue invoices, sorted by who to call first, with a button that drafts each reminder.
  - **For you:** a morning screen with today's orders and anything waiting on your OK.
  - **For you:** a quote calculator that uses your own price list and margins.
  - **For your team:** a page for the packer with today's held orders and a "resolved" button, so they don't have to read your chats with the AI. Check what a staff login can see before you hand it over.
- **It can join your WhatsApp group.** Add it to the [group your team already uses](https://docs.openclaw.ai/channels/whatsapp) and it can answer questions and post updates there. Of the assistants above, only Muse works in WhatsApp, and only as a one-on-one chat.
- **It can reach things that aren't on the internet.** Run it on a computer in your office and it can [connect to the old inventory program](https://docs.openclaw.ai/cli/mcp/transports) or shared drive that an assistant in someone else's cloud can't see.
- **Each person or business gets its own assistant.** [Each one has its own sign-ins, files and history](https://docs.openclaw.ai/concepts/multi-agent), so the bookkeeper's assistant can work on the books without your customer email, and Shop A's never touches Shop B's accounts. Set it up that way, then test it.

Because it's open, a setup that works for one shop can be [shared with the next](https://docs.openclaw.ai/clawhub). That's what this group is for.

**The catch:** someone has to set it up and keep it running. [Managed hosting](https://elest.io/open-source/openclaw) runs the server, not the workflow. It's worth it when the handoffs it removes cost you more than that.

## Start here

- **How do I try it?** Pick one read-only responsibility with sample data. Test what happens when nothing changes, when you need an alert, and when the source is unavailable. Run the same test on any ready-made assistant you're considering; if it gets it right, keep it. Use the [official setup guide](https://docs.openclaw.ai/start/getting-started), or look at [Elestio](https://elest.io/open-source/openclaw) for managed hosting.
- **What about Shabbos and Yom Tov?** Decide what should run or send notifications while you're offline, ask your rav where needed, and test the schedule. A weekly quiet window won't automatically account for Yom Tov.
- **Where do I ask or share a lesson?** In the group chat; ask whoever sent you this page for an invite. Share what you tried, the plan or setup you used, and what happened. Leave out customer details and credentials.
