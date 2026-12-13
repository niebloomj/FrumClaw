# FrumClaw

A practical guide for frum people who want to put AI to work, especially small-business owners and people who don't write code. We started the group so that instead of everybody figuring this out one-on-one, we could show each other what works, ask basic questions, and keep the useful answers here.

[Which tool should I use?](#which-tool-should-i-use) · [Why OpenClaw?](#why-openclaw) · [Get started](#get-started) · [Lessons from the group](#lessons-from-the-group) · [FAQ](#faq)

## Which tool should I use?

**Use the simplest tool that reliably does the job.** The question isn't which AI is smartest. It's what you want it to do when you're *not* in the chat, and how much control you need over how it does it.

1. **“I ask, it answers.” → Start with ChatGPT or Claude.** If you're drafting a letter, understanding a spreadsheet, or getting a second opinion, and your current plan comfortably covers your usage, there's no reason to run another system. Some chat plans also have scheduled features; if those cover your one reminder or digest, stop there.
2. **“Do this in the background and tell me when I need to step in.” → Try a hosted agent.** Muse, Grok Bot, Claude Duet, and ChatGPT Dots already do real background work. Try one with your actual apps and a normal week's workload. If the usage allowance, integrations, approval controls, and cost work for you, **stick with it**. It's less work to run than OpenClaw.
3. **“The hosted agent works, except for this thing my business actually needs.” → Consider OpenClaw.** Maybe the tool you need isn't supported, a sensitive workflow needs credentials the inbox agent must never see, or you want a dashboard and automations built around how you actually work. Name the specific limitation before you take on the extra setup.

### Hosted agents: what to check

Vendor documentation checked December 2026; plans and rollouts change. These are documented constraints, not hands-on benchmarks or an exhaustive feature list.

| Product | Good first test | What might make it a poor fit |
| --- | --- | --- |
| **Meta Muse** ([announcement](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/), [subscription help](https://www.meta.com/help/subscriptions/1021145227643680/)) | Give it an ongoing personal goal or a web task, such as researching a purchase and coming back for approval. | Meta's free tier has a usage limit. Check paid allowances and regional availability in your account rather than assuming the launch rollout still applies. Test the exact login, app, or checkout flow you need. |
| **Grok Bot** ([product FAQ](https://docs.x.ai/grok-bot/faq)) | Hand a bot a recurring task that crosses websites or apps and let it work on its cloud computer. | Bots on the same account share one persistent cloud computer; don't assume they're separate security environments. There's no model picker. Some sites block cloud browsers. Usage pools and paid overages depend on how you subscribe; check billing before enabling recurring work. |
| **Claude Duet** ([Anthropic's guide and rollout update](https://claude.com/resources/articles/claude-duet)) | Ask it to review connected work accounts and surface what needs attention. | Background checks share your Claude plan allowance and normally run every few hours, not continuously. It can't move money between accounts or trade securities, even with approval. Check regional eligibility and when scheduled actions do or don't ask for review. |
| **ChatGPT Dots** ([OpenAI rollout](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/), [setup and limits](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)) | Have your dot follow up on an ongoing project, or prepare a meeting brief from connected apps. | OpenAI documents a daily work cap on Plus: you can still chat after hitting it, but the dot can't start new tasks in other threads until it resets. Work it hands to Codex or ChatGPT Work counts against those allowances. App access depends on your plan and workspace; texting isn't generally available. Tasks that need your computer require it to be online with the desktop app open. |

One more option from the group: [Kiro Crew](https://kiro.dev/crew/) offers long-running specialized bots, schedules, and shared workspaces. It's worth a look for engineering workflows or if your organization already supports Kiro. Check your employer's approved tools rather than trying to work around a restriction.

## Why OpenClaw?

**Not because it's the only thing that's always on. Because you can choose what stays on, what it can touch, and how it fits into your business.** [OpenClaw](https://openclaw.ai/) is an open-source system for running an assistant. It connects your chosen AI model to your tools and chat channels, and can keep doing work when you aren't prompting it, as long as its host is running.

- **Set the rules for recurring work.** Run a weekly cash-flow digest or check a shared task list and notify someone only when a deadline is slipping. Decide when it runs, what it reads, and where the result goes. See [automations](https://docs.openclaw.ai/automation/cron-jobs).
- **Give access by job, not by personality.** An accounting agent that reads QuickBooks doesn't also need your email. An inbox agent can draft replies without having accounting credentials or permission to send. Use separate credentials with narrow permissions, verify what each agent can reach (including shared files and other agents), and require human approval for consequential actions. [Multi-agent routing](https://docs.openclaw.ai/concepts/multi-agent) and [sandboxing](https://docs.openclaw.ai/gateway/sandboxing) give you ways to set those boundaries; they don't make a setup secure by default.
- **Fit the tool to your workflow.** Baruch's frum.finance prioritization app is an example: a custom interface he used separately can live alongside his assistant. That matters if your team needs a screen it can review and use, not another chat transcript. You can also select supported models and integrations for your setup rather than taking one product's defaults.

### Who shouldn't use OpenClaw?

Don't switch just because you run a business, want to experiment with AI, or like the idea of owning the setup. Stay where you are if simpler tools cover the job, or if nobody can own updates, costs, backups, permissions, and failures. Don't connect live customer or financial data until you've checked where it goes, what the model provider sees, and who can act on it. Self-hosting the assistant doesn't necessarily mean the model runs locally.

## Get started

1. **Pick one low-risk task.** For example: “Every Friday morning, summarize what changed in this demo project and flag anything overdue. Don't change tasks or message anyone.”
2. **Choose where to run it.** Use the [official getting-started guide](https://docs.openclaw.ai/start/getting-started) for a local trial. For always-on use, the machine running OpenClaw has to stay online. [Elestio's managed OpenClaw](https://elest.io/open-source/openclaw) is an option the group surfaced, not a group-tested recommendation. Ask what hosting includes, what model usage costs separately, and who handles recovery. Baruch runs his setup on AWS with CDK; you do not need that setup to start.
3. **Test it before scheduling it.** Start in the browser [Control UI](https://docs.openclaw.ai/web/control-ui) with sample data or one read-only connection. Run it manually and check the result against the source. Schedule it only once it works, and test what happens if the connection breaks or you miss a run.
4. **Ask in the group.** If you aren't in the chat yet, ask whoever sent you this page for an invite. If you're stuck, post what you're trying to do, what you've tried, and what happened. “I'm not following” is a perfectly good first question. Remove credentials, invite links, and customer details from screenshots and logs.

## Lessons from the group

- **Share the workflow, not just the win.** Tell us what you wanted, what started the task, which app it needed, what still required a human, and what didn't work. Bring repeated questions and verified fixes back to this README.
- **Try changing hats before creating a new agent.** The same assistant can often switch projects or load a relevant skill when needed. A skill is a reusable manual for doing a job. Give an agent a separate workspace when its context really needs to stay separate, and a separate identity and credentials when its *access* needs to stay separate. Loading a different skill is not a security boundary.
- **Keep humans in charge of irreversible work.** Start with read-only reports or drafts. Add write access only for a specific need, with review before sending messages, changing records, or spending money. Test with accounts and data you can afford to get wrong.

## FAQ

**Do I have to be an engineer?** No. You can start with the browser UI or get help with a managed setup. Advanced integrations and a business-critical deployment still need someone who can own the setup and fix it when it breaks.

**Does OpenClaw remove AI usage limits?** No. Your model provider, plan, integrations, and hosting still have limits or costs. Compare the cost of one normal week of actual work, including time spent maintaining it.

**What about Shabbos and Yom Tov?** Decide what should pause, what may run in the background, and whether anything should send messages while you're offline. Ask your rav about workflows that raise a halachic question, then test the schedule and its time zone. Don't assume a weekly schedule automatically accounts for Yom Tov.

**Can I share a lesson or suggest a change without knowing GitHub?** Yes. Bring it to the group. If you use GitHub, open an issue or suggest an edit to this README. Please share only details you have permission to make public.
