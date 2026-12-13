# FrumClaw

A community guide for frum people learning to use AI at work, especially small-business owners and people who don't write code. Start with the simplest tool that does the job.

## Start with the job, not the tool

- **You need an answer or a draft:** Start with ordinary chat.
- **You want to hand off a project or a recurring responsibility:** Try a ready-made assistant. “Reconcile this month's invoices” is a project. “Tell me when an invoice is overdue and the customer hasn't replied” is a standing responsibility. ChatGPT Work and Claude can run long jobs in the background, and several assistants can notice changes and follow up without a new prompt.
- **You need the assistant to follow rules the product won't let you set:** That's when to look at OpenClaw. The distinction is **what you can configure, not who hosts it**. Run OpenClaw yourself or use [managed hosting such as Elestio](https://elest.io/open-source/openclaw), which advertises installation, backups, monitoring, and updates. You still decide which accounts, tools, and actions the assistant gets.

## What makes OpenClaw worth the setup?

Imagine your business has two company inboxes, a private order system, and a bookkeeper who should see overdue invoices but not your email. You want a private alert only when an order needs a decision, plus a page where staff can review exceptions without digging through a chat.

With OpenClaw, you can put those requirements together on one installation:

- **Keep sign-ins and jobs separate.** Give the inbox and accounting agents different credentials and tools. Route messages for different channel accounts or conversations to the right agent. Don't assume that a second agent name separates access: configure and test what each agent can actually see.
- **Connect your own systems.** MCP is a standard way to give an assistant tools. OpenClaw can use a remote MCP server or launch a local MCP program where its runtime runs. If you deploy it inside a private network, it can reach tools on that network without needing a vendor tunnel. “Local” means local to that runtime—not automatically your laptop if your Gateway is in the cloud.
- **Choose the model and provider.** Use a lower-cost model for routine checks and a stronger model for harder work. Pick models per agent or session and configure fallbacks, including across providers where supported. You can also connect a model you run yourself.
- **Build the interface around the work.** An interactive card inside chat is useful, but sometimes people need a page they can return to. OpenClaw plugins can add their own pages, panels, dashboard widgets, and actions. For example, frum.finance uses a custom prioritization dashboard alongside its assistant.

**None of this makes OpenClaw automatically safer or cheaper.** Sandboxing is off by default; scope the credentials and test what each agent can and cannot do before connecting real accounts. Hosting, model usage, and maintenance can cost money. If a simpler assistant handles your exact workflow under the right permissions, use it.

[See the product-by-product comparison: sign-ins, private integrations, models, and custom screens →](docs/assistant-comparison.md)

## Try one small responsibility

- Start read-only with sample data. Test what happens when nothing changes, when an exception needs attention, when the wrong account is requested, and when a connection fails. [OpenClaw setup guide](https://docs.openclaw.ai/start/getting-started)
- **Shabbos and Yom Tov:** Decide what should run or send notifications while you're offline, ask your rav where needed, and test it. A weekly quiet window doesn't automatically cover Yom Tov.
- **Questions and lessons:** Ask in the group chat (ask whoever sent you this page for an invite). Tell us what you tried, which setup you used, and what happened. Leave out customer details and credentials.
