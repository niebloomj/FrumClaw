# FrumClaw

A guide for the frum community, especially small-business owners and anyone getting started without a technical background.

**Start with one thing you keep forgetting to check.** If you already have an assistant, try the [practice exercise](#try-it-with-three-fake-invoices) there first. If you're choosing one, [see the feature matrix](AGENTS-COMPARED.md). If you're ready for OpenClaw, [start with managed hosting](#get-openclaw-running).

## A task or a responsibility?

“Which invoices are overdue?” is a task. “Every weekday morning, tell me which invoices just became overdue and flag anything you couldn't check” is a responsibility. The useful part is that someone remembers to look.

For focused work, use what you like, whether that's Codex for a code change, [ChatGPT Work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) for a report or [Claude Cowork](https://claude.com/product/cowork) for a pile of files. Even recurring work may already be covered by [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) or [Cowork schedules](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork).

## Ready-made agents

[Muse](https://muse.ai/), [Instinct](https://instinct.com/), [Grok Bot](https://docs.grok.com/grok-bot/overview), [Claude Duet](https://claude.com/resources/articles/claude-duet) and [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) handle the hosting for you. Try the one that works with your apps. If it catches the right things and you're comfortable with its access, stick with it.

[OpenClaw](https://docs.openclaw.ai/start/getting-started) and [Hermes Agent](https://hermesagent.com/docs) are worth exploring when you want to choose models, build custom tools or give different jobs different permissions. You can have either one hosted for you. The [feature matrix](AGENTS-COMPARED.md) covers all seven, including what each lets you control.

## What could I hand off?

- **Between projects:** “Every morning, tell me which projects are waiting on me. For each, link to the request and suggest the smallest next step. Skip projects where nothing changed.”
- **After meetings:** “Read these notes. Separate what I promised from what I'm waiting for. Quote the deadline if there is one. Leave it blank if there isn't. Draft a follow-up for me to review.”
- **Before a delivery:** “Check tomorrow's orders against the packing list. Show missing items and duplicate orders. Leave the orders untouched.”

For more ideas, listen to [The OpenClaw Podcast](https://pocketcasts.com/podcast/the-openclaw-podcast/0ff550b0-6ed4-013f-6ed7-0ed4f3033223).

## Get OpenClaw running

**For an always-on assistant, we recommend managed cloud hosting for both OpenClaw and Hermes.** A local setup can work, but when your laptop sleeps, so does a virtual machine running on it. A hosted assistant can check for changes while your laptop is closed, provided its data is also reachable. It can work without access to your everyday computer, saved logins or personal files. Leave local access disconnected unless you have a specific need.

A managed host looks after the server. A one-click installer on a rented server (VPS) may still leave updates, backups and troubleshooting to you. You still choose who can talk to the assistant and which accounts it can use.

1. **Choose the managed option.** Follow [Option A in OpenClaw's Hostinger guide](https://docs.openclaw.ai/install/hostinger). Check the recurring hosting price and AI costs before paying. [Elestio](https://elest.io/open-source/openclaw/resources/installation-guide) is another managed OpenClaw option. For Hermes, start with [Hermes Cloud](https://hermesagent.com/cloud).
2. **Choose how to pay for AI.** On Hostinger, prepaid AI credits let you start without opening another account. If you already have a supported provider key, you can enter it privately in setup.
3. **Start privately.** Follow the wizard for one messaging channel, finish deployment and open the dashboard from **hPanel → OpenClaw Overview**. Restrict access to yourself. For [WhatsApp](https://docs.openclaw.ai/channels/whatsapp), use a dedicated number if possible and keep groups disabled for now. Leave business apps disconnected.
4. **Try the exercise below in a private chat.** Use the [official getting-started guide](https://docs.openclaw.ai/start/getting-started) for the first chat and dashboard basics. With a managed installation you can skip installing OpenClaw on your laptop.

### Try it with three fake invoices

Paste this into chat. You don't need a spreadsheet or a connection to your books.

> Pretend today is June 10. Invoice A was due June 8 and is paid. B was due June 9 and is unpaid. C is due June 11 and is unpaid. Which unpaid invoices are past due? Use only these records. If you can't see the records, say “Couldn't check.” Don't contact anyone or change anything.

You should get **B only**. Now mark B paid and ask again. Expect **none overdue**. Then try “Check a different shop using only its current report. The report is unavailable. Say ‘Couldn't check’ if you can't see it.” Expect **couldn't check**. A missing report should never look like a clean bill of health.

Next, schedule the original invoice check to run once in five minutes, including the fake records in the task. Specify your time zone, close your laptop and check that the answer reaches your phone. If it doesn't, check the run history, time zone and delivery chat before adding more permissions.

For a real trial, give it read-only access to one report and check its answers against your own for a few runs. Keep sending and editing disabled in the connected account or tool settings. A request in a chat is easy to misunderstand.

**Shabbos and Yom Tov:** Decide what should run and when notifications should arrive. Ask your rav where needed and test the schedule. A weekly quiet window won't cover every Yom Tov.

### Stuck? Help improve this guide

We're starting with the official walkthroughs. As people in the WhatsApp group try the new setup, we'll add fixes here for the steps that trip people up. Ask whoever shared this page for an invite.

> I used ___ (host and plan). At step ___ I expected ___ but saw ___. I tried ___.

Share the fix too, once it works. Remove customer details, credentials, access links and QR codes from screenshots.

## Why OpenClaw?

### Give each job only the access it needs

One reason we'd choose OpenClaw is that you can enforce different rules for the assistant you chat with and the helpers it calls. Imagine you want a daily invoice summary that needs a small calculation.

- **Main assistant:** Give it only the tools to read the report and ask a named helper for the calculation. Leave out command-line access, code execution, file changes, sending and tools that could change its own permissions.
- **Calculation helper:** Allow only this designated worker to run the required command in an isolated container. Give it a copy of the input, no email login, no access to the host computer and no unnecessary network access. Return the totals for review.
- **You:** Check the totals and decide whom to contact. Neither assistant needs permission to send a payment reminder.

This is an advanced setup. **OpenClaw sandboxing is off by default.** Check that your host supports these controls before relying on them. A container limits where commands run. Tool rules limit which actions an agent can take. An account with permission to send email can still send from inside a container.

For whoever sets it up, use [per-agent tool policies](https://docs.openclaw.ai/tools/multi-agent-sandbox-tools), [named delegation targets](https://docs.openclaw.ai/tools/subagents) and [sandboxing](https://docs.openclaw.ai/gateway/sandboxing). Restrict the main agent at the agent level. A [sub-agent can't undo a global denial](https://docs.openclaw.ai/tools/subagents/tool-policy). Disable elevated execution and check the effective policy with `openclaw sandbox explain` for each agent. Test that the main assistant cannot run a harmless command directly and that the worker can calculate only inside its sandbox. Check the tool logs.

A helper can still act on a bad request from the main assistant. Keep the helper's authority narrow. For unrelated businesses or people who shouldn't share access, use [separate gateways and credentials](https://docs.openclaw.ai/gateway/security). Separate chats alone don't provide that protection.

### Other reasons to switch

- **Choose a model for each job.** Use an inexpensive model for routine sorting and a stronger one for tricky cases. You can [choose a provider](https://docs.openclaw.ai/concepts/model-providers), [set a model for a scheduled job](https://docs.openclaw.ai/automation/cron-jobs/payloads#param-model) and switch later while keeping your [memory](https://docs.openclaw.ai/concepts/memory) and tools. Options include [OpenRouter pay-as-you-go](https://docs.openclaw.ai/providers/openrouter) and eligible [ChatGPT](https://docs.openclaw.ai/providers/openai#codex-subscription) or [Claude](https://docs.openclaw.ai/providers/anthropic) plans.
- **Work in a team WhatsApp group.** Set up a [specific group and mention rules](https://docs.openclaw.ai/channels/whatsapp#:~:text=Group%20membership%20allowlist) with the group's consent. Give that agent access only to information everyone there may see.
- **Choose research sources.** Ask [Deep Research](https://docs.openclaw.ai/tools/deep-research) to check suppliers' published prices and return policies, cite the relevant text and flag missing information.
- **Build something specific to your shop.** A [custom add-on](https://docs.openclaw.ai/plugins/feature-plugins) could calculate quotes from your price list or show the packer today's held orders. Check staff access before sharing. If something breaks, a developer can inspect the [source](https://github.com/openclaw/openclaw) and propose a fix.
- **Share what works.** Explore [templates](https://clawhub.ai/templates) and [ClawHub](https://docs.openclaw.ai/clawhub). Review code and permissions before installing anything, and remove private data before sharing your own setup.
