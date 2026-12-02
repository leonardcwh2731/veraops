# Relationship Digest: turning dormant relationships into pipeline

> I designed, built and run this system end to end as the founder of VeraOps. This repo is the map. Each box below links to a standalone repo that shows one process, with a demo that runs in two minutes on synthetic data.

## The problem

Creative and marketing agencies win most of their work through relationships: past clients, old collaborators, people who moved to a new company. That network sits in the founder's inbox, not in a CRM, and most of it goes quiet. Nobody has time to read ten years of email to work out who is worth a message today, what to say, and whether it worked.

## What the system does

Each weekday digest gives an agency founder three people worth reconnecting with, a reason to reach out today, and a drafted email in their own voice. Digests go out only when the operator has reviewed and scheduled them. Behind it:

1. **Mine** the founder's Gmail and Calendar for real two-way relationships.
2. **Resolve** each address to a person, a LinkedIn profile and a company.
3. **Enrich** with a current, deliverable email address.
4. **Watch** for buying signals: job changes, posts, company news, hiring.
5. **Select** the three best contacts for today.
6. **Write** a draft that sounds like the founder, with guardrails in code.
7. **Measure** what the founder kept, what came back (replies, meetings, proposals, deals) and report it.

## Architecture

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["Gmail +<br/>Calendar"] --> B["Find real<br/>connections"]
    B --> C["Match each<br/>to LinkedIn"]
    C --> D["Add role +<br/>company"]
    D --> T["Sort into<br/>tiers A to E"]
    T --> E["Find a<br/>working<br/>email"]
    E --> F["Watch for<br/>buying<br/>signals"]
    F --> G["Pick today's<br/>3 contacts"]
    G --> H["Draft in the<br/>founder's<br/>voice"]
    H --> I(("Daily<br/>digest"))
    I --> J["Score the<br/>drafts"]
    I --> K["Track<br/>replies +<br/>meetings"]
    K --> L["Report<br/>results"]
    G -.-> M["Warm intros<br/>(stopped)"]
    K -.-> N["CRM app<br/>(Attio)"]
    K -.-> P["Ask Claude<br/>(MCP)"]
    K -.-> Q["HubSpot app<br/>(stopped)"]
    G -.-> O["Founder<br/>sorts<br/>(replaced)"]
```

Each box is one process repo, listed in the table below in the same order: find connections, match, add role and company, sort into tiers, find email, watch signals, pick, draft, score drafts, track replies, report, then the side processes (warm intros, the Attio app, the MCP server, the HubSpot app, founder review). The three dashed side boxes marked stopped or replaced are the experiments described below.

More detail in [docs/architecture.md](docs/architecture.md).

## The process repos

| Repo | Problem it solves |
|---|---|
| [inbox-relationship-mining](https://github.com/leonardcwh2731/inbox-relationship-mining) | The network is buried under newsletters, role mailboxes, mass invites and blasts; access must be read-only and operator-started |
| [linkedin-identity-resolution](https://github.com/leonardcwh2731/linkedin-identity-resolution) | Search returns the wrong person confidently; one person appears under several URLs; old addresses match new hires |
| [profile-and-company-enrichment](https://github.com/leonardcwh2731/profile-and-company-enrichment) | A name and email say nothing about seniority, employer or company type; "job change" gets claimed from a stale email domain |
| [contact-tiering](https://github.com/leonardcwh2731/contact-tiering) | Not every contact is worth a message: some must never be contacted, some can't be reached, and the rest need ranking by how close the relationship is |
| [email-enrichment-waterfall](https://github.com/leonardcwh2731/email-enrichment-waterfall) | Addresses go stale; providers differ in coverage and cost; "verified" can mean a former employer |
| [buying-signal-detection](https://github.com/leonardcwh2731/buying-signal-detection) | A dormant contact needs a believable reason to reach out today; most signals are stale, duplicated or irrelevant |
| [contact-selection-agent](https://github.com/leonardcwh2731/contact-selection-agent) | Picking 3 of 600 by hand is slow; keyword ICP promotes suppliers and rivals; ranking should learn from what the client does |
| [outreach-voice-and-guardrails](https://github.com/leonardcwh2731/outreach-voice-and-guardrails) | AI outreach sounds generic; learning from all sent mail copies the campaign voice; prompt-only rules drift |
| [llm-draft-evaluation](https://github.com/leonardcwh2731/llm-draft-evaluation) | You can't improve AI copy you don't measure; one edit should not become a permanent rule |
| [outcome-attribution-and-journeys](https://github.com/leonardcwh2731/outcome-attribution-and-journeys) | Naive mailbox detection inflates wins; one label hides how a relationship unfolded |
| [pipeline-reporting](https://github.com/leonardcwh2731/pipeline-reporting) | Raw counts don't say what to scale or stop; rates need the right denominators and a fair baseline |
| [warm-intro-discovery](https://github.com/leonardcwh2731/warm-intro-discovery) | Finding who can introduce you to a new account is manual. **Experiment that did not work** (see below), stopped with nothing replacing it. Tracking referrals made inside email threads still runs in production |
| [attio-app-development](https://github.com/leonardcwh2731/attio-app-development) | CRM and relationship data drift apart; operators want enrichment and drafts inside the CRM they already use |
| [mcp-server-development](https://github.com/leonardcwh2731/mcp-server-development) | Answering questions about clients meant writing new queries each time; an AI assistant needs read-only, signed-in, logged access to client data |
| [hubspot-app-development](https://github.com/leonardcwh2731/hubspot-app-development) | Agencies on HubSpot wanted Relationship Digest inside their CRM. **Experiment that did not work** (see below): not enough traction, so we stopped it |
| [relationship-cleaning-game](https://github.com/leonardcwh2731/relationship-cleaning-game) | Only the founder knows who was really a client, prospect or connector; reviewing 2,000+ contacts in a spreadsheet fails. **Experiment that did not work** (used with one client, see below), replaced by the contact selection agent |

## Three experiments that did not work

Not everything we built stayed. These three were tested with real clients and dropped, and what we learned shaped the system that runs today.

**1. Finding who can introduce you** ([warm-intro-discovery](https://github.com/leonardcwh2731/warm-intro-discovery)). We used Prospeo and LinkedIn data to find people who could introduce a founder to a new account: ex-colleagues, people who recommended the contact, people who engage with their posts. The Prospeo ex-colleague search ran with clients for one to two weeks before we switched it off. It worked technically, but not commercially:
- Agencies don't ask for introductions this way. A name alone is not a natural reason to ask a contact for a big favour.
- An introduction request can take weeks or months, so nobody could tell whether a suggestion was worth it.
- The people we found were not always the people the contact really knows. The ties that lead to an introduction are mostly invisible in public data, so better search could not fix it. We stopped the feature altogether, with nothing replacing it. One part survives: tracking referrals that contacts make inside email threads, which still runs in production.

**2. The relationship cleaning game** ([relationship-cleaning-game](https://github.com/leonardcwh2731/relationship-cleaning-game)). We used it with one client and stopped after that client. After onboarding, the founder reviewed their AI-tiered contacts in a fast, pre-filled list. It still took too long: a roster of 2,000 to 3,000 contacts is hours of review, and it added work to the plate of a founder who signed up to have that work taken away.

**What replaced the cleaning game.** We put the effort into the [contact selection agent](https://github.com/leonardcwh2731/contact-selection-agent). It ranks each client's own network automatically, on fit, relationship history, network and fresh signals, and learns from who the founder actually reaches out to. The founder gets better people to reconnect with, without doing any extra work.

**3. The HubSpot app** ([hubspot-app-development](https://github.com/leonardcwh2731/hubspot-app-development)). We built a HubSpot app so agencies on HubSpot could see relationship context, signals, suggested outreach and tiers on their own contact records. We did not get enough traction for that service, so we stopped it.

## Results in production

Across US and Canadian agencies: **$350K+ in proposals and $160K+ in closed-won revenue.**

- **$116,649 closed won** for a NY video production agency: 371 reached, 45 replies (12.1%), 20 unique / 32 total meetings (8.6%).
- **$100,000 in proposals** for a NY creative studio: 390 reached, 40 replies (10.3%), 17 total meetings (4.4%).
- **$17,700 closed won** for a Vancouver marketing agency: 107 reached, 18 replies (16.8%), 2 meetings (1.9%).
- **$27,000 closed won** for a Washington DC video production agency.
- Founders kept outreach streaks of 90, 43, 34 and 33 workdays.

Scale: 138,000+ inbox addresses scanned, signals tracked across 25,000 contacts, 5,500+ contacts delivered with drafts across 500+ daily digests, 290+ real sends compared against their AI drafts.

## How it is built

- **Python** on DigitalOcean (an always-on service plus scheduled jobs), moved from n8n as the workflows outgrew no-code.
- **Postgres (Supabase)** as one data layer linking inbox, calendar, enrichment, CRM and outcomes.
- **Claude** for extraction, classification, ranking support and drafting, with rules enforced in code around every model call.
- **Google:** Gmail API and Calendar API through Google OAuth, verified for restricted scopes (read-only Gmail and Calendar), plus an Apps Script ping on the shared inbox for near-real-time alerts.
- **People and company data:** RapidAPI (LinkedIn profiles, posts, companies, jobs), FindyMail (reverse email lookup, the first LinkedIn discovery step), Serper.dev (Google search), Apify (Google News).
- **Email finding and verification:** Reverse Contact, then Hunter, every address (including one already on file) checked by BounceBan, all through the Monid gateway.
- **Delivery and ops:** Postmark (email), Slack (alerts and account updates), Attio (CRM app), a read-only MCP server for Claude, Playwright (headless site snapshots).

## What's private and why

Client data, tuned scoring weights, production prompts and per-client playbooks stay in a private repository to protect the agencies I work with. The public repos show the same processes with simplified rules, example weights and synthetic data. See [docs/whats-private.md](docs/whats-private.md).

## Recent work

See [CHANGELOG.md](CHANGELOG.md).

## Contact

Leonard Chin, GTM Engineer (Revenue Data & AI Campaigns), Singapore. [LinkedIn](https://www.linkedin.com/in/leonard-chin/) · [VeraOps](https://veraops.com)
