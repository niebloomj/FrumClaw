# FrumClaw

FrumClaw is for frum people learning to use AI, especially small-business owners and non-engineers. This is the group's guide to [getting started with OpenClaw](#start-here) and sharing what works.

Listen to [The OpenClaw Podcast](https://pocketcasts.com/podcast/the-openclaw-podcast/0ff550b0-6ed4-013f-6ed7-0ed4f3033223) to hear how others use OpenClaw.

## A task or a responsibility?

**“Reconcile this month's invoices” is a task. “Keep tabs on unpaid invoices and flag exceptions before I have to ask” is a responsibility.** A task can take hours and run after you close your laptop: [ChatGPT Work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) and [Claude Cowork](https://claude.com/product/cowork) already do that. [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) can also react to supported app events, and [Cowork can run on a schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork). If plain chat answers your questions, or one of those features covers the job, stop there.

## Ready-made agents

**Always-on is about who has to notice, not how long the work takes.** You give the assistant a standing responsibility. It checks what changed, carries context forward, and comes to you when something needs your judgment. Ready-made assistants such as [Muse](https://muse.ai/), [Instinct](https://instinct.com/), [Grok Bot](https://docs.grok.com/grok-bot/overview), [Claude Duet](https://claude.com/resources/articles/claude-duet) and [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) can do this. Try the one that already works with your apps, and see whether it catches what you'd want caught.

If the reasons below are not real unlocks for you or your business, seriously, stick with something simple like Muse or GrokBot. It's not worth it.

[See how the agents differ](AGENTS-COMPARED.md).

## Why OpenClaw?

**Ready-made assistants are products you use. OpenClaw is one you can change.** For us, that makes it the most powerful option. You can choose the AI for each job, decide which tools each agent can use, and build a missing feature yourself. If Muse already does everything you need, use Muse.

- **You're not tied to one AI company.** Bring your existing AI subscriptions or choose [which AI to use](https://docs.openclaw.ai/concepts/model-providers). [OpenRouter](https://docs.openclaw.ai/providers/openrouter) lets you switch between models from different companies with one account instead of signing up with each one.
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
- **It can join your WhatsApp group.** Add it to the [group your team already uses](https://docs.openclaw.ai/channels/whatsapp) and it can answer questions and post updates there or just keep track of context. Of the five ready-made assistants above, [Muse](https://muse.ai/#:~:text=directly%20in%20WhatsApp) and [Instinct](https://instinct.com/status#:~:text=WhatsApp) also offer WhatsApp chat. For a team, the key question is whether you can choose [which groups and senders the agent listens to](https://docs.openclaw.ai/channels/whatsapp#:~:text=Group%20membership%20allowlist). OpenClaw lets you do both and [requires a mention by default](https://docs.openclaw.ai/channels/whatsapp#:~:text=Group%20replies%20require%20a%20mention).
- **It can reach things that aren't on the internet.** If your inventory program or shared drive is only accessible in the office, you can [pair an office computer](https://docs.openclaw.ai/help/faq/remote-gateways-and-nodes#:~:text=Pair%20your%20computer%20as%20a%20node) with your hosted OpenClaw. Limit what it can run there. The office computer needs to be online for those jobs.
- **Give each agent only the tools it needs.** Your main assistant can read an invoice report without permission to run commands. It can ask a designated sub-agent to calculate totals in a container without access to email. Configure [tool permissions per agent](https://docs.openclaw.ai/tools/multi-agent-sandbox-tools) and [sandboxing](https://docs.openclaw.ai/gateway/sandboxing/modes-scope-and-backend), which is off by default. Check that your host supports this and test both agents.
- **Keep accounts separate.** Give the bookkeeper's assistant [its own sign-ins, files and history](https://docs.openclaw.ai/concepts/multi-agent). For businesses that shouldn't share access, use [separate gateways and credentials](https://docs.openclaw.ai/gateway/security).

Because it's open, a setup that works for one shop can be [shared with the next](https://docs.openclaw.ai/clawhub). That's what this group is for.

There is even a store for downloadable agent [templates](https://clawhub.ai/templates)

**We recommend [managed cloud hosting](https://elest.io/open-source/openclaw).** OpenClaw can keep checking on things while your laptop is closed, without access to your everyday computer. The host maintains the server. You decide what OpenClaw can access.

## What if I write code?

Say Codex has spent an hour tracking down a duplicate charge. You want Claude to challenge the proposed fix. In a fresh chat, you're back to explaining how to reproduce the bug, what you already ruled out and why the first fix failed.

- **Keep the investigation in one place.** Ask OpenClaw to keep the failing test, the diff and the dead ends in the main conversation. When you [switch models](https://docs.openclaw.ai/concepts/model-failover#:~:text=one%20bounded%20view), a direct API model can pick up the relevant history. You can also [coordinate Codex and Claude Code](https://docs.openclaw.ai/tools/acp-agents#:~:text=Bind%20or%20control%20Codex) from chat. They have separate sessions, so ask OpenClaw to pass the evidence along. That saves you writing a handoff document every time you switch.
- **Give the second model a chance to disagree.** Ask one [sub-agent](https://docs.openclaw.ai/concepts/session-tool#:~:text=overrides%20for%20the%20child%20session) to fix the duplicate charge. Give a different model the failing test and the patch, without the first model's explanation. Ask it to find a case the fix misses. Send any counterexample back to the first agent and have both run the test.
- **Try two approaches without mixing up the changes.** Have one agent fix the retry logic and another try a database constraint. Give each a [separate Git worktree](https://docs.openclaw.ai/concepts/managed-worktrees) and compare the results against the same tests before choosing a patch.
- **Plan for subscription limits.** You can put a paid [OpenRouter model](https://docs.openclaw.ai/providers/openrouter) in OpenClaw's [fallback list](https://docs.openclaw.ai/concepts/model-failover#:~:text=Build%20the%20model%20candidate%20chain) for eligible runs. Set a spending limit first. A model you [pin with `/model`](https://docs.openclaw.ai/concepts/models#:~:text=ref%20is%20strict) won't switch automatically. A standalone Codex or Claude Code session won't transfer to OpenRouter.

## Start here

- **How do I set it up?** Follow [Option A in OpenClaw's managed setup guide](https://docs.openclaw.ai/install/hostinger) or use [Elestio](https://elest.io/open-source/openclaw/resources/installation-guide). Open the dashboard and [start a private chat](https://docs.openclaw.ai/start/getting-started). You can skip the local installation steps.
- **What should I try first?** In a private chat on your phone, send the prompt below and close your laptop. You should get back **A only**. Before connecting your books, test two more cases. If both invoices are paid, expect **none overdue**. If you remove the report, expect **couldn't check**.

  > In five minutes, reply here with the overdue, unpaid invoices from this message only. If the report is missing, say “Couldn't check.” Don't contact customers or change anything. Report: Invoice A is overdue and unpaid. Invoice B is paid.

- **What about Shabbos and Yom Tov?** Decide what should run or send notifications while you're offline, ask your rav where needed, and test the schedule. A weekly quiet window won't automatically account for Yom Tov.
- **Where do I ask or share a lesson?** Ask whoever sent you this page for a WhatsApp group invite. Tell us which host you used, where you got stuck and what you saw. Leave out customer details, passwords and QR codes. As we solve problems together, we'll add the fixes here.
