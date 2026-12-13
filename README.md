# FrumClaw

FrumClaw is for frum people learning to use AI, especially small-business owners and non-engineers. This is the group's guide to getting started and sharing what works.

Listen to [The OpenClaw Podcast](https://pocketcasts.com/podcast/the-openclaw-podcast/0ff550b0-6ed4-013f-6ed7-0ed4f3033223) to hear how others use OpenClaw.

## A task or a responsibility?

**“Reconcile this month's invoices” is a task. “Keep tabs on unpaid invoices and flag exceptions before I have to ask” is a responsibility.** A task can take hours and run after you close your laptop: [ChatGPT Work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) and [Claude Cowork](https://claude.com/product/cowork) already do that. [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) can also react to supported app events, and [Cowork can run on a schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork). If plain chat answers your questions, or one of those features covers the job, stop there.

## Ready-made agents

**Always-on is about who has to notice, not how long the work takes.** You give the assistant a standing responsibility. It checks what changed, carries context forward, and comes to you when something needs your judgment. Ready-made assistants such as [Muse](https://muse.ai/), [Instinct](https://instinct.com/), [Grok Bot](https://docs.grok.com/grok-bot/overview), [Claude Duet](https://claude.com/resources/articles/claude-duet) and [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) can do this. Try the one that already works with your apps, and see whether it catches what you'd want caught.

**What about research?** [Claude Duet](https://claude.com/product/claude-duet) explicitly documents deep research. [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) documents background research, but not ChatGPT's dedicated Deep Research report workflow inside Dots. [Grok Bot can browse](https://docs.grok.com/grok-bot/computer-and-apps) and has a [marketplace example for sourced fact-checks](https://grok.com/marketplace/bots/researchy), not built-in DeepSearch. [Muse](https://muse.ai/blog/how-we-designed-muse) documents web browsing and working with documents; [Instinct](https://instinct.com/privacy-policy) documents browsing and travel research. Neither of those sources describes a dedicated cited research workflow, which doesn't mean the products lack one.

If the reasons below are not real unlocks for you or your business, seriously, stick with something simple like Muse or GrokBot. It's not worth it.

## Why OpenClaw?

**Ready-made assistants are products you use. OpenClaw is one you can change.** **If one of them already does what you need, use it.** It's less work. OpenClaw is worth setting up when you hit something those products can't do:

- **You're not tied to one AI company.** Bring you existing AI subscriptions or choose [which AI to use](https://docs.openclaw.ai/concepts/model-providers). [OpenRouter](https://docs.openclaw.ai/providers/openrouter) lets you switch between models from different companies with one account instead of signing up with each one.
  - **Pay top dollar only where it matters.** Use a cheap model for hundreds of routine emails and the strongest one only for the few messy requests. You can [pick the model for each job](https://docs.openclaw.ai/automation/cron-jobs/payloads#param-model).
  - **Pay for what you use.** With [OpenRouter](https://openrouter.ai/pricing) there's no monthly subscription: you pay for what you use, so a quiet month costs less. You can also use the limits on an eligible [ChatGPT subscription](https://docs.openclaw.ai/providers/openai#codex-subscription) or [Claude subscription through Claude Code](https://docs.openclaw.ai/providers/anthropic) and many other plans.
  - **Switch models without starting over.** AI companies can cut your plan's [usage limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits) when they like, and if your monthly bill stays the same, you might not notice you're getting less. Everything the assistant has learned about your business and every tool you've built is locked inside their product, and that's the point: it makes leaving harder. With OpenClaw, your [memory](https://docs.openclaw.ai/concepts/memory) and [tools](https://docs.openclaw.ai/plugins/feature-plugins) stay in your setup, so if a plan gets worse, you can [switch models](https://docs.openclaw.ai/concepts/models) and keep going.
- **Get a cited comparison from the sources you choose.** If your current agent can't use the specific sources you require, OpenClaw's bundled [Deep Research](https://docs.openclaw.ai/tools/deep-research) can use chosen sites or supplied files and show supporting quotes and gaps in the evidence. For example, compare suppliers using their published prices and return policies. If your current agent already does that, there's no reason to switch for research.
- **When something breaks, it can fix itself.** OpenClaw is [open source](https://github.com/openclaw/openclaw), so it can read its own code. If something goes wrong, ask it to find out why. It can track down the cause and send a fix to the OpenClaw team. With a ready-made assistant, you report the problem and wait.
- **Make it work the way you want.** Ask OpenClaw to build a [custom add-on](https://docs.openclaw.ai/plugins/feature-plugins) to add a tool or change a screen you don't like. For example:
  - **For you:** a page of overdue invoices, sorted by who to call first, with a button that drafts each reminder.
  - **For you:** a morning screen with today's orders and anything waiting on your OK.
  - **For you:** a quote calculator that uses your own price list and margins.
  - **For your team:** a page for the packer with today's held orders and a "resolved" button, so they don't have to read your chats with the AI. Check what a staff login can see before you hand it over.
- **It can join your WhatsApp group.** Add it to the [group your team already uses](https://docs.openclaw.ai/channels/whatsapp) and it can answer questions and post updates there or just keep track of context. Of the assistants above, only Muse and Instinct work in WhatsApp, and only as a one-on-one chat.
- **It can reach things that aren't on the internet.** Run it on a computer in your office and it can [connect to the old inventory program](https://docs.openclaw.ai/cli/mcp/transports) or shared drive that an assistant in someone else's cloud can't see.
- **Each person or business gets its own assistant.** [Each one has its own sign-ins, files and history](https://docs.openclaw.ai/concepts/multi-agent), so the bookkeeper's assistant can work on the books without your customer email, and Shop A's never touches Shop B's accounts. Set it up that way, then test it.

Because it's open, a setup that works for one shop can be [shared with the next](https://docs.openclaw.ai/clawhub). That's what this group is for.

There is even a store for downloadable agent [templates](https://clawhub.ai/templates)

**The catch:** someone has to set it up and keep it running. [Managed hosting](https://elest.io/open-source/openclaw) runs the server, not the workflow. It's worth it when the handoffs it removes cost you more than that.

## Start here

- **How do I try it?** Pick one read-only responsibility with sample data. Test what happens when nothing changes, when you need an alert, and when the source is unavailable. Run the same test on any ready-made assistant you're considering; if it gets it right, keep it. Use the [official setup guide](https://docs.openclaw.ai/start/getting-started), choose [Elestio](https://elest.io/open-source/openclaw) for managed hosting, or [run it on your own server](https://docs.openclaw.ai/install/docker) if you’re comfortable managing it.
- **What about Shabbos and Yom Tov?** Decide what should run or send notifications while you're offline, ask your rav where needed, and test the schedule. A weekly quiet window won't automatically account for Yom Tov.
- **Where do I ask or share a lesson?** In the group chat; ask whoever sent you this page for an invite. Share what you tried, the plan or setup you used, and what happened. Leave out customer details and credentials.
