# Agency AI software with rebilling: how much can you mark up, whose Stripe collects the money, and can you white-label the client portal? (CloseBot, HighLevel, Myna and Assistable compared)

Four things decide whether reselling AI to clients makes money or just moves it around: what the platform meters, how much markup it lets you add, whose Stripe account the client pays into, and whose brand the client sees at login.

The verified answers differ sharply across the tools agencies ask about most. HighLevel only unlocks AI usage rebilling on its **$497 Founders plan**. Myna caps markup at **100%** on AI, SMS, phone and email. Assistable's client wallet does not refill the agency wallet that pays the platform, so you fund the wholesale side yourself. CloseBot rebills message responses, user seats and storage through your own Stripe account, at **$0.012 per message** wholesale.

What follows is how CloseBot's rebilling actually runs, where its published numbers stop, and how its cost model sits next to the three alternatives.

> **Short version:** if you sell done-for-you lead qualification and booking on top of HubSpot or HighLevel, CloseBot's Agency plan is built for that business shape: a published per-message wholesale cost, markup you set yourself, and seats plus storage that cost you nothing and can be billed to clients. It fits badly if you need voice or a full multi-channel stack, or if you cannot take payments through Stripe.
>
> 👉 [See CloseBot's agency plans and current rebilling setup](https://closebot.com/plans?fpr=li87)

## CloseBot's plans at a glance

| Plan | Who it's for | How usage is metered | Subscription | Start |
| --- | --- | --- | --- | --- |
| **Free** | Testing the builder, or one small business with low lead volume | 100 message responses a month included, then $0.08 per message | $0 | [Open the free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | A single business running its own agents; no client rebilling or white label | 500 messages included per plan, ceiling can be raised for bulk pricing, overage billed at 2x per message from your wallet | Paid, figure shown on the live pricing page | [Check Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies and done-for-you operators reselling agents | $0.012 per message from your wallet, seats and storage free to you, rebill rates set per client | Paid, figure shown on the live pricing page | [Check Agency pricing](https://closebot.com/plans?fpr=li87) |
| **Growth** | SLAs, compliance, quarterly audits, high volume | Quoted | Custom | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

Two things to notice in that table. The metering is published and specific; the Business and Agency subscription fees are not in CloseBot's docs, so get the current figure before you build a client price on top of it. And the jump that matters commercially is Free to Agency: the Business plan does not include the rebilling or white-label views at all, which is the single most common wrong turn for an agency that starts cheap.

## How the money actually moves in CloseBot

There are two wallets, funded separately. Clients top up theirs, and that payment lands in your Stripe account, not CloseBot's. You top up your own wallet, and CloseBot deducts the $0.012 wholesale rate per message from it. Your margin is the gap between the two rates, and it stays with you.

The setup order is: connect Stripe under Account Settings → Agency → Rebilling, set your account-level rates, then enable rebilling per client under Sources. You can create a new Stripe customer there or attach an existing one. If you don't want to hand the client a login at all, generate a payment method link instead, which gives them a hosted card form and nothing else.

Rates are set per line item, and you can override them per client. CloseBot's worked example bills message responses at $0.02, user seats at $100 and storage at $0.05. Seats and storage are the ones agencies leave on the table. CloseBot charges you nothing for either, seats are billed to the client hourly and prorated if they add or remove someone mid-month, and storage is charged on the text size of what they upload, where 1MB of text is roughly 1,000 pages. Both are pure margin, and both are easy to forget for months at a time.

Stripe is the only payment rail. If you can't use it, CloseBot's documentation tells you to track usage in the dashboard and invoice outside the platform, which turns an automated margin into a monthly admin task.

One unresolved point worth asking support about: whether AI provider token costs land on you. CloseBot's rebilling docs say you can pass token usage through as token markup, message markup or both, but the plans page states that bring-your-own-key is not allowed for security reasons, while the older plans doc says V2 requires your own OpenAI or Anthropic keys. That single answer changes whether token markup is extra margin or just cost recovery.

👉 [See how CloseBot's Stripe-connected rebilling is configured](https://app.closebot.com/a?fpr=li87)

## Three ways to price rebilled usage, and what each does to your margin

**Pass-through at cost.** HighLevel's External AI Models pass OpenAI pricing through with no commission: GPT-4o at $2.50 input and $10.00 output per million tokens, GPT-4o-mini at $0.15 and $0.60, with 100 free executions for each existing and new sub-account. Your invoice matches the provider's. Good for clients who audit every line, useless for margin.

**Percentage markup.** Assistable's worked example adds 20% (Cost × 1.2) across voice calls, TTS, AI messages, knowledge bases, QA checks and phone numbers. Because the markup is calculated per charge, the client price moves with usage and model choice, so your dollar margin fluctuates even when the percentage holds. Myna allows up to 100% on AI, SMS, phone and email.

**Fixed rate per unit.** This is CloseBot's model: you pay $0.012 and set whatever per-message rate you want, so margin per message is known before the client sends anything. HighLevel supports fixed-rate pricing too, per message or per Voice AI minute, and a fixed rate does not change what the platform charges you. The risk sits on your side. If the wholesale rate moves, or one client message turns into several billed segments, your fixed price quietly shrinks. CloseBot's own FAQ notes that one message equals one segment unless you use the Agent Node with many tools or long instructions, in which case token billing applies instead.

For most agencies the fixed rate is the easiest to sell and the easiest to explain on an invoice. Percentage markup is fairer to you when model costs swing. Pass-through only makes sense when the client demands raw provider pricing and you are charging for the build and management separately.

## How CloseBot compares with Myna, Assistable, HighLevel and SpendGuard

| Platform | Rebilling model | Rate and markup | Prerequisites and catches |
| --- | --- | --- | --- |
| **CloseBot** | Per-item rebill rates on messages, seats and storage, enabled per client | $0.012 per message wholesale; markup set by you | Stripe only; Agency plan required; token policy needs confirming |
| **Myna** | Flat monthly price per workspace plus markup on usage | Agency $199/mo, annual billing charges 10 months for 12; markup up to 100% on AI, SMS, phone, email | Own Stripe, 195+ countries, unlimited workspaces; usage billed to you at cost in credits |
| **Assistable** | Fixed price per unit or percentage markup; prepaid client wallet plus a separate agency wallet | Example markup +20% across voice, TTS, messages, knowledge bases, QA, phone numbers | White label and rebilling only on Startup, Growth and Agency; Solopreneur excluded; client collections do not replenish the agency wallet |
| **HighLevel** | Usage rebilling at markup or fixed rate, plus reselling of Starter, Growth and Unlimited subscriptions | AI Employee usage rebilling only on the $497 Founders plan; External AI Models at OpenAI list price with no commission | Existing sub-accounts need SaaS mode plus a manual toggle each; Conversation AI and Voice AI now billed separately; phone system charges stay separate even on Unlimited |
| **SpendGuard** | Cost attribution and rebilling reports for AI API spend; not an agent platform | Free €0 for 3 people, Team €29/mo, Agency €79/mo with rebilling reports and CSV export | EUR excluding VAT, monthly, 14-day trial; clients never log in; you keep your existing tools |

Myna suits agencies that want a white-label product with its own domain and a hard ceiling on markup. Assistable suits teams selling voice and multi-channel packages who can live with two wallets. HighLevel suits agencies already running client CRM sub-accounts, provided they are on the Founders tier. SpendGuard solves a different problem: you keep your stack and just need to know which client caused which API bill.

## The line items agencies forget to bill

Seats and storage on CloseBot cost you nothing and are billable to clients, which makes them the cheapest margin in the stack. Token and API costs are the opposite: they are real money and easy to leave inside your own overhead.

Telephony hides in several places. HighLevel keeps phone system charges separate from Voice AI usage even on the Unlimited plan, and Assistable bills phone numbers per 30 days as their own line.

Overage and ceilings catch people too. CloseBot's Business plan bills messages above the ceiling at 2x, drawn from your wallet. HighLevel's Growth tier includes 100 AI agent minutes shared across inbound, outbound and widget, and Unlimited is subject to fair use.

Per-client activation is the operational trap. HighLevel requires switching each existing sub-account to SaaS mode and toggling resale individually, and CloseBot enables rebilling one source at a time. Skip either and the usage is yours to absorb.

## Questions agencies ask before switching rebilling on

**What is the difference between rebilling and reselling?** HighLevel's documentation draws the line clearly. Rebilling passes supported usage charges to the client at a rate you configure. Reselling sells Starter, Growth or Unlimited as a recurring subscription at a client-facing price you set. They are separate settings, and one client can be on both.

**Do client payments refill the wallet that pays the platform?** No, on both CloseBot and Assistable. On CloseBot the client wallet pays you and your wallet pays CloseBot. Assistable states outright that client collections do not replenish the agency wallet. Fund the wholesale side yourself and treat client prepayments as revenue, not working capital.

**Is there a cap on markup?** Myna caps at 100%. CloseBot's docs say you can set whatever markup you want on the per-message rate. HighLevel uses a slider and gates the feature by plan tier.

**Will my client see the platform brand?** CloseBot's Agency plan includes a white-label client portal. If you would rather they never log in, the payment method link gives them a card form and nothing more.

**Is there a trial or a refund?** CloseBot offers a free plan and a 7-day trial on any paid plan, with no refunds once you are billed. Use the trial to run one real client source end to end rather than to click around the builder.

## Which one fits, and what to confirm before you pay

Selling lead qualification and booking over SMS or web chat, on top of HubSpot or HighLevel, with per-message margin you control: CloseBot's Agency plan. Needing voice plus SMS plus email under your own domain, with clients who never see the vendor: Myna. Already running client sub-accounts inside the CRM and on the Founders tier: HighLevel. Only needing to attribute and invoice AI API spend without changing tools: SpendGuard.

Before you enter card details anywhere, confirm six things: the current wholesale per-message rate, since CloseBot's rebilling doc shows $0.012 while an older plans doc still lists $0.006; the Business and Agency subscription fees; whether bring-your-own-key applies to your account and who therefore carries token costs; the refund policy; whether each client source needs individual activation; and whether Stripe is acceptable to your business at all.

👉 [Check CloseBot's current agency plans and rebilling terms](https://closebot.com/plans?fpr=li87)
