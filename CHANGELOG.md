# Changelog

This is the month-by-month record of how Relationship Digest changed after it moved from n8n to Python and Claude Code. It covers March to December 2026. Each entry says what changed and why: the problem it fixed or the result it made possible. Many small commits are merged into one entry. Client names, contact names, companies, addresses and per-client targeting are removed; where a change was made for one account it is described as "one client".

## Highlights

- **Moved the pipeline from n8n to Python on DigitalOcean (March).** The workflows had outgrown no-code; code gave tests, version control and room for the rules that came later.
- **Made tiering deterministic and ICP-driven (May).** Every contact lands in one of five tiers by fixed rules, so the same roster always tiers the same way and the daily pick is explainable. See [contact-tiering](https://github.com/leonardcwh2731/contact-tiering).
- **Built the shared email-enrichment waterfall (April to December).** One ordered chain of finders and verifiers serves every phase, so a contact is either reachable at a current address or honestly marked unreachable. See [email-enrichment-waterfall](https://github.com/leonardcwh2731/email-enrichment-waterfall).
- **Added hard client-trust guards on the digest (June).** A contact is never re-suggested inside its cooldown, and a card with no real reason to reach out is dropped and replaced instead of sent.
- **Replaced the six-state outcome model with a nine-stage progress model (July to August).** Replies, meetings, referrals, proposals and closed deals are each dated to when they happened, so each result is counted in the period it actually happened. See [outcome-attribution-and-journeys](https://github.com/leonardcwh2731/outcome-attribution-and-journeys).
- **Turned the momentum numbers into an append-only event log with a nightly audit (August to September).** Every arrow in the client's banner now adds up day to day, and a wrong number is caught the night before a client reads it.
- **Shipped the Contact Selection Agent (August to September).** It ranks each client's pool so the best contacts sit on page one, demotes vendors, and learns from who the client actually emails. It replaced the relationship cleaning game. See [contact-selection-agent](https://github.com/leonardcwh2731/contact-selection-agent).
- **Measured how much of each AI draft was really used (August to October).** 290+ sends were compared word by word against the suggested copy, which turned voice tuning from guesswork into a number. See [llm-draft-evaluation](https://github.com/leonardcwh2731/llm-draft-evaluation).
- **Made delivery scheduled-only (September).** Nothing reaches a client unless the operator scheduled it, which removed a class of unwanted automatic sends.
- **Added per-call cost tracking (June to October).** Every paid API call is logged per client, per day and per stage, so each digest, snapshot and maintenance run has a real cost.
- **Shipped a read-only MCP connector and a pattern engine (October).** An AI assistant can answer questions about clients and outcomes from live data but can never change anything. See [mcp-server-development](https://github.com/leonardcwh2731/mcp-server-development).
- **Built the client dashboard and weekly key-account report (November).** Clients see their accounts, clusters, outreach analysis and reconnection journeys, and nothing goes live until the operator deploys it. See [pipeline-reporting](https://github.com/leonardcwh2731/pipeline-reporting).

## December 2026

**Contact data and enrichment**
- Rebuilt the email waterfall as two finders (Reverse Contact, then Hunter) with every address, including one already on file, checked by an independent deliverability verifier (BounceBan), all through one gateway (Monid). A third finder was trialled and dropped after it rescued no contacts in a live test. See [email-enrichment-waterfall](https://github.com/leonardcwh2731/email-enrichment-waterfall).
- Took the two previous providers out of the email waterfall and archived that code instead of deleting it, so the old path can be read if a past result needs explaining.

**Reliability and cost**
- Briefly raised the always-on service's memory after snapshot preview builds ran out of memory, then returned it to the smaller size the same day; the app spec records the live size.

## November 2026

**Selection and ranking**
- Added a week plan: the operator picks the whole week's contacts on Monday, one build list per weekday, so the rest of the week is review and schedule only.
- Blocked a contact from being planned on two days at once, so the same person can never appear in two digests in one week.
- Hid contacts with no job title and no company from the pickable pool, and moved people with no current job to a monitoring view.
- Moved a pre-digest contact the client did not reject into the following week's main contacts, never the next day, so each strip question gets a fair answer window.

**Contact data and enrichment**
- Added a tenure gate to LinkedIn discovery: a profile is rejected when the person did not work at the email's company while that address was in use. See [linkedin-identity-resolution](https://github.com/leonardcwh2731/linkedin-identity-resolution).
- Saved the display name from each email header and used it to check discovered profiles, which caught matches that were the right company but the wrong person.

**Signals**
- Added a custom feed for the client: recent LinkedIn posts from people they reached out to, with a saved comment box to copy from and a way to skip a post or a person, so they can stay visible without cold outreach.
- Let the client save people who engage with those posts into a network list, enriched on save, while never offering anyone they already emailed.
- Found meetings booked through a contact's own scheduling tool, which carry no attendee address and were being missed.
- Withheld any signal the client switched off in digest settings from the draft prompt, so the email never opens on a hook the card hides.

**Outcomes and attribution**
- Required that a contact was not already in conversation with the client when suggested; a live thread is no longer counted as a reconnection. See [outcome-attribution-and-journeys](https://github.com/leonardcwh2731/outcome-attribution-and-journeys).
- Treated a failed mailbox lookup as "unknown" with retries, instead of as "not talking", after a lookup failure let a mid-conversation email count as new outreach.
- Locked a deal once it reached proposal: only a win, a loss or a meeting before the close can follow, so later chatter does not move a closed deal backwards.
- Required a referral to be a business opportunity, so an assistant looped in to book a meeting no longer counts as a referral.
- Paired each send with its own suggestion round, so a contact suggested twice is compared against the right draft.

**Reporting and dashboards**
- Built the weekly key-account report: strategy notes, in-depth statistics generated from the analysis data, dormant and new relationships, inbox health and security, with preview and scheduled send of a frozen copy.
- Made the client dashboard a draft the operator edits in place and deploys, so nothing reaches the client page until it is approved.
- Added an account review that reads every relationship's conversations and invoice mail per company to decide current client, open opportunity or former, with recency computed in code rather than by the model.
- Added Meeting Transcripts and Website Visitors tabs to the client dashboard, showing only visitors the operator approved.
- Pulled inbox health live from the warm-up provider, with the dashboard as the master copy and the weekly report following it.
- Added a "visited your website" step to reconnection journeys when a contacted person later visited the client's site.
- Rebuilt the client dashboard's stage sections whenever a manual outcome scan runs, so the dashboard and the momentum numbers never disagree.

**Digest delivery**
- Moved the daily digest to the same fixed hour as the weekly snapshot all year, so the two no longer drift apart with daylight saving.
- Let weekly, monthly and quarterly snapshots be scheduled side by side, and made each scheduled snapshot send its stored copy.
- Added a per-contact relevant-link box to the digest, with tracked copy buttons that show whether the link was clicked and later used in the client's email.
- Added a momentum hold for clients who are away, so their banner keeps the last section instead of reporting an empty stretch.

**Integrations (CRM, MCP, Slack)**
- Added a security monitor that logs wrong-secret calls, forged pushes and foreign-origin requests, and reports anomalies on the weekly report.

**Reliability and cost**
- Removed the weekly cluster-refresh step and ran the weekly maintenance package earlier, after the weekly run had failed to finish on several Sundays.
- Made the public route probe alert only after two failed runs in a row, after every past alert turned out to be a single blip.
- Retired the nightly relationship conversations email, since the same events now appear in the Control Tower.

## October 2026

**Selection and ranking**
- Rebuilt the pickable pool into six cluster sections (general, unique, signal-led, ICP-led, relationship-led, recovery-led), so contacts are picked one cluster at a time and every contact sits in a cluster.
- Added a cluster engine that finds unique clusters from mailbox headers, career patterns and shared ties, and saves them as recommendations the operator adds with one click.
- Made clusters start empty for new clients: onboarding recommends, and nothing is added to the checklist or the client dashboard until the operator chooses it.
- Added a selection strategy list (default, recent job change, promotion, hiring, company news, oldest interaction) so the operator can switch how the pool is ordered.
- Added "Push to bottom" for obvious no's, and a "Suggested before" filter, so repeat scanning is faster.
- Stopped Recommend Contacts re-offering someone already sent, for a client who asked for that.

**Contact data and enrichment**
- Added a stale-address check: an address at a former employer triggers a search for the new one, or the contact moves to the unreachable tier.
- Required a found address to name the person and sit at their current company, after providers returned another person's address or an old employer's.
- Anchored the company link on the current company name, so a stored domain from an old job no longer opens the wrong site.
- Added an "incorrect position" fix: the operator picks the right current role from a live LinkedIn read and the choice survives later refreshes.
- Decided vendors from the first email in a relationship (a cold pitch, or the client booking them), which caught many vendors the narrative classifier missed.
- Added company podcast enrichment, so whether a company runs an active podcast can be used as a reconnection hook.
- Labelled old role changes as "moved since you spoke" instead of "job change", so a move from years ago is never presented as news.

**Signals**
- Added LinkedIn connection acceptances and website visits after outreach to the momentum section, each said once and only when its link was in the email actually sent.

**Drafting and voice**
- Sent a full report on every client send (sent copy, suggested copy, kept and added words, time taken) and added real-time voice learning, gated by a bias check against the client's recent sends. See [outreach-voice-and-guardrails](https://github.com/leonardcwh2731/outreach-voice-and-guardrails).
- Stripped stock lines such as "I've been meaning to reach out" from every client's drafts, and self-introductions from one client's drafts.
- Made "Why reach out today" follow the operator's edited email, so the stated reason matches the hook the email actually uses.
- Turned one client's recurring operator edits into drafting rules and banned lines, so the operator stops making the same fixes.

**Digest delivery**
- Added per-client digest section switches, applied in code on every send path, and froze the settings onto a scheduled digest at schedule time.
- Made a scheduled digest send the exact copy its card showed, with links re-issued, instead of re-rendering with fresh model output at send time.
- Removed the preview requirement before sending or scheduling a digest, and later a snapshot.
- Added "Reach out later" as a twin of "Bad contact" in the digest, so a client can park a contact with a reason without excluding them.
- Added a work timer on the delivery page that records time per client and step, so the cost of producing each digest and snapshot is measured.

**Outcomes and attribution**
- Counted every suggestion in its own window, so a contact suggested twice appears in both periods, and restored older suggestions from the n8n era that had been lost.
- Added referral discovery: people a contact refers the client to become contacts and count as referrals, credited to the person referred, not the referrer.
- Added the address a meeting was booked from when it was not on record, then rescanned, so a meeting booked from a personal address is still found.
- Extracted proposal and closed-deal values from the documents and emails in the thread, and flagged deals with no value found for manual entry.
- Posted each first reply, meeting and proposal to a client-wins Slack channel, once per win.
- Dated a proposal by the email that sent it, and counted a closed deal as a proposal too, so pipeline value lands in the right month.

**Reporting and dashboards**
- Added a "progressing or stalling" verdict per client, month to date against the same days last month, with an operator override.
- Added an outreach streak calendar and leaderboard across clients.
- Added a digest upgrades view showing a client's latest digest rendered at every past version.

**Integrations (CRM, MCP, Slack)**
- Shipped a read-only MCP connector with Google sign-in limited to allowed users, so an AI assistant can answer questions about clients, outcomes, costs and live inbox data but can never write. See [mcp-server-development](https://github.com/leonardcwh2731/mcp-server-development).
- Added a pattern engine that finds patterns across clients each night, compares each client to its own baseline, and labels small samples as early.
- Added an inbox script on the shared relationships inbox so bad-contact emails and client sends copied to it are seen within minutes instead of overnight, with a Gmail push webhook built alongside.
- Added a Slack account-management agent: requests from client emails are posted to a channel, and an operator reply in the thread carries out the change.
- Added a Slack-style editor for account updates with preview, send and scheduled send to each client's channel.

**Reliability and cost**
- Scoped report costs by stage, so a digest report no longer absorbs spend from a maintenance run that crossed midnight.
- Stopped cost stages bleeding between threads, so concurrent work is billed to the right stage.
- Made each bad-contact report keyed by message and every client notice recorded and retried, after some reports were half-applied.

## September 2026

**Onboarding**
- Ended onboarding with ranking and a dashboard build, and removed the last human review step, so a new client goes from connected inbox to ready pool in one pass.
- Asked newly verified clients to book their first digest call before anything else.
- Built a short-lived trial scan to find a handful of good contacts live on a sales call, then retired it: before enrichment it could only order candidates by mailbox volume, which surfaced the wrong people.

**Contact data and enrichment**
- Made the email waterfall start with a provider that charges only on a match, so a miss costs nothing and a hit skips the paid steps.
- Added per-client provider routing, so a client can run on a different set of providers without changing any guard on what is accepted.
- Required a LinkedIn substitution to be the same person (same member, matching name), not just someone at the same company, before replacing a stored profile.
- Treated mobile carrier and ISP mailboxes as free-mail, so a carrier no longer appears as a client's account.

**Selection and ranking**
- Added a buyer-fit gate to the selection agent so suppliers and rival agencies can never reach the top of the list. See [contact-selection-agent](https://github.com/leonardcwh2731/contact-selection-agent).
- Started learning from client behaviour: who they reached out to and who they rejected, with minimum sample sizes so thin histories stay neutral.
- Pointed Recommend Contacts at the selection agent's ranking, after the button was still ordering on a legacy rank.
- Set three contacts as the standard for every client, and gave the backfill enough attempts and a wide enough pool to reach three.
- Added an "already suggested accounts" box and filter, so the same company is not suggested twice within a week.
- Enforced the suggestion cooldown on the dashboard and scheduled send paths before sending, after a contact reached one client twice in a week.

**Drafting and voice**
- Banned "not looking to sell anything" and its variants in every draft, in the prompt and in code, because naming the objection invites it.
- Replaced a long rule list with a short per-email checklist the operator actually runs.
- Added a pre-digest question strip asking the client about one ambiguous contact before the main cards.

**Digest delivery**
- Made delivery scheduled-only: a digest or snapshot reaches a client only if the operator scheduled it, and never while the client is marked away.
- Retired the automatic recovery sender, which would have read every unscheduled client as a failure under the new model.
- Built a delivery page that brings every client's digest and snapshot work into one daily workflow.

**Outcomes and attribution**
- Added a nightly momentum audit that rebuilds the next banner and checks every tile and arrow against the event log, repairing only facts it can prove. See [outcome-attribution-and-journeys](https://github.com/leonardcwh2731/outcome-attribution-and-journeys).
- Stopped a weaker re-suggestion from overwriting a contact's real outcome stage.
- Recovered a missed meeting on the next scan instead of losing it.

**Reporting and dashboards**
- Added outreach analysis per digest: time taken per contact, timing bands, and suggested versus sent copy side by side.
- Merged the per-client conversations emails into one numbered email in sidebar order.

**Reliability and cost**
- Raised trigger-enrichment concurrency and capped concurrent news fetches to the provider's run limit, after excess calls silently returned nothing.
- Cached the system prompt on model calls and measured cache health from the provider's counters.
- Treated Gmail quota errors as transient with a backoff long enough to outlast the limit.

**Experiments**
- Removed the cleaning game's remaining review tooling and tables, and folded its "important" flag into the live ranking. See [relationship-cleaning-game](https://github.com/leonardcwh2731/relationship-cleaning-game).

## August 2026

**Contact data and enrichment**
- Added contact discovery for people with no findable LinkedIn profile: verify the address, read the real threads, and import them only when a full name, title and company can be quoted from the mail. See [inbox-relationship-mining](https://github.com/leonardcwh2731/inbox-relationship-mining).
- Gave contacts without a profile a stable key that is neither a URL nor an address, and showed "No LinkedIn" instead of building fake links.
- Fixed company domain lookups for contacts whose domain was blank, which had kept a share of contacts in the unreachable tier.

**Signals**
- Burned each signal once it opened an email to a contact, so a follow-up never repeats the first email's hook. See [buying-signal-detection](https://github.com/leonardcwh2731/buying-signal-detection).
- Screened hook signals for relevance to the contact's job, and tightened job-posting matches that were triggered by rank words and employer names.
- Capped headless browser use in the website-change scan, after uncapped launches ran the service out of memory.

**Selection and ranking**
- Launched the Contact Selection Agent: a deterministic score on ICP fit, relationship history, network and signals that orders each client's pool for the operator. See [contact-selection-agent](https://github.com/leonardcwh2731/contact-selection-agent).
- Added a short picking checklist beside the pool, so the selection rules are on screen while scanning.

**Drafting and voice**
- Rotated draft length and shape in code across one-liner, two-liner, standard and fuller formats, after the model kept writing every email the same way. See [outreach-voice-and-guardrails](https://github.com/leonardcwh2731/outreach-voice-and-guardrails).
- Rebuilt one client's voice from their hand-written sends only, excluding mail-merges, which had taught the wrong greeting, sign-off and length.
- Added a total word ceiling and per-client length limits where a client kept rewriting drafts to a different length.
- Stopped drafts from apologising, using em dashes, or presenting old work as recent.
- Parsed model replies by decoding the last complete JSON object, after a model that answered twice silently erased a contact's journey.

**Digest delivery**
- Added digest click tracking of our own, because the email provider's open numbers are inflated by privacy proxies.
- Reduced the digest's markup so email clients stop clipping it.
- Verified the email before every dashboard digest send.

**Outcomes and attribution**
- Moved momentum arrows to an append-only event log written when each send, reply and meeting is detected, replacing a daily re-derivation that kept drifting.
- Retired the six-state outcome model and its stored column; every surface now reads one nine-stage progress field.
- Counted a meeting when it is booked, not when it is held, and only when the meeting came from the digest's outreach.

**Reporting and dashboards**
- Turned the weekly recap into a snapshot like the monthly and quarterly ones, and moved "what to do next" into a separate follow-up digest.
- Added a coaching-style analysis box above each snapshot's statistics, with its shape and verdict enforced in code rather than by the prompt.
- Added a usage view that audits suggested copy by how fast clients send it and how much they rewrite. See [llm-draft-evaluation](https://github.com/leonardcwh2731/llm-draft-evaluation).
- Added a report ledger to the Control Tower showing when each operator report last went out.
- Added a monthly feedback portal where a client marks up three of their own digests and answers questions on the rest of the service, with answers autosaved.
- Added a client dashboard reached by request, not by a shared link.

**Reliability and cost**
- Metered every paid API call by client, day and stage, with a guard test that fails when a new call site has no meter. Cost history before this date is indicative only.
- Gave every maintenance step its own pause flag, completion stamp and re-run route, so a night that dies partway can be finished instead of restarted.
- Raised the per-client time budget and lock lifetime together, after the all-time outcome scan no longer fit the old budget.
- Added a check that every sent digest was also captured, since a missing capture has no other symptom.

**Experiments**
- Built warm-intro discovery: split into named playbooks (ex-colleague, recommendations, post engagement), each recording which process found each person. The Prospeo ex-colleague search ran with clients for one to two weeks before it was switched off, and the whole feature was later stopped: agencies don't ask for introductions this way, requests take too long, and the people found were not always people the contact really knows. See [warm-intro-discovery](https://github.com/leonardcwh2731/warm-intro-discovery).
- Archived a company-roster data provider after it stopped being used.

## July 2026

**Onboarding**
- Reordered onboarding so extraction comes before tiering and ranking comes after the email waterfall, because tiering needs the billing evidence extraction finds and ranking must close the gaps left by unreachable contacts.
- Added a re-verify route for existing rosters and a re-tier route that does not touch the operator's do-not-contact list.
- Added a three-stage relationship history (first seen, last touch, current) to each contact card.

**Contact data and enrichment**
- Replaced the single "previous email" with a five-column email model: three rotating addresses plus fixed first-seen and last-touch anchors.
- Kept still-at-company contacts out of the unreachable tier on every path.
- Merged duplicate contacts stored under two spellings of the same profile.

**Signals**
- Added hiring and website-change signals, showing a website change only when it was actually observed. See [buying-signal-detection](https://github.com/leonardcwh2731/buying-signal-detection).
- Cut the job-posting recency window so stale postings stop being used as hooks.

**Selection and ranking**
- Made buyers-first an ordering in trigger enrichment, so thin rosters fill the top window with their best connectors instead of stalling.
- Loosened eligibility for a small set of low-activity accounts so their digests stop running short.

**Drafting and voice**
- Changed voice learning to read the client's newest sends first, then sampled sends, then their own sent mail, so thin corpora still produce a voice.
- Stripped the model's reasoning text when it appeared before the greeting.

**Digest delivery**
- Added the "Your momentum" banner with a streak, tiles and named activity bullets, and froze it at preview so the sent banner matches the reviewed one.
- Added scheduling for digests and snapshots, with the snapshot window frozen at schedule time.

**Outcomes and attribution**
- Added per-contact reconnection journeys: a flow chart of each conversation's phases, built once and then only appended to, so operator edits are never overwritten. See [outcome-attribution-and-journeys](https://github.com/leonardcwh2731/outcome-attribution-and-journeys).
- Merged calendar-detected meetings into journeys, since many meetings produce no follow-up email.
- Attributed each reply to the outreach stage that broke the silence, and tracked a three-stage follow-up cadence from real send dates.
- Moved recap stats to an activity model, so replies and meetings count in the period they happened, not the period the contact was suggested.
- Added deal stages to journeys, so proposals, opportunity value and closed won come from the conversation itself.

**Reporting and dashboards**
- Replaced the Sankey diagram with a horizontal funnel drawn from the same counts as the stat tiles, so the picture and the numbers cannot disagree. See [pipeline-reporting](https://github.com/leonardcwh2731/pipeline-reporting).
- Added a stacked bar showing where suggested contacts went: reached out, still pending, or set aside by the client.
- Added the Control Tower: an account-management page with digest, recap and maintenance reports, a weekly grid, and side-by-side client statistics.

**Reliability and cost**
- Moved the maintenance package to the evening in GMT so it finishes before the operator starts work in Singapore.
- Added hard timeouts on Gmail, Calendar and model calls, a per-client watchdog, and detection of a dead maintenance run, not just a hung one.
- Added a stall monitor that also watches batch locks, after a run died with no owner and no report.
- Added per-model cost reporting to the maintenance report.

## June 2026

**Onboarding**
- Moved LinkedIn identity verification into the discovery waterfall, checking each candidate per stage, and moved all deduplication into one phase. See [linkedin-identity-resolution](https://github.com/leonardcwh2731/linkedin-identity-resolution).
- Added a Full Scan button so connecting Google and starting a scan are separate, operator-controlled steps.
- Added a client onboarding landing page, branded verification emails, and an "Onboard Client" flow that starts new clients paused.
- Added an activity log for everything the system runs per client, with anomaly flags for unexpected Google-token use.

**Contact data and enrichment**
- Made job-change detection position-first, using the real role start date instead of an email-domain difference, after old roles were framed as recent moves. See [profile-and-company-enrichment](https://github.com/leonardcwh2731/profile-and-company-enrichment).
- Gave the drafting model dated role tenure for each contact and forbade invented dates.
- Classified B2B versus B2C on every single-contact enrichment path, and captured profile images.
- Added billing evidence and account-level propagation to tiering, so everyone at a paying account is treated as a client.

**Selection and ranking**
- Made buyers-first a hard structural gate in the daily pick: connectors are only considered when no buyer survives the filters.
- Refreshed the full ranked window on every run instead of a per-tier cadence, after the cadence silently shrank the pool.
- Moved the re-suggestion cooldown to a per-client window enforced in code and in the database.

**Drafting and voice**
- Consolidated four overlapping voice fields into three with separate jobs: feel, writing mechanics and targeting.
- Removed URLs from suggested emails and made the previewed draft the sent draft.
- Wrote relationship narratives from the client's point of view.

**Digest delivery**
- Dropped and replaced any card with no real reason to reach out, with one shared guard at selection, swap and render, after a placeholder card reached a client.
- Added digest after-actions so a client can mark a contact important, do-not-contact or wrong LinkedIn from the email, with a boot check that the routes behind those buttons exist.
- Added a build tab where the operator assembles the three contacts and previews before sending.

**Outcomes and attribution**
- Introduced a six-state outcome model with a QC gate that re-verifies every claimed outcome against the live mailbox before a scan runs.
- Excluded unsent drafts from outcome evidence, and required a client-sent email addressed to the contact before counting outreach, after copied contacts were counted as contacted.

**Reporting and dashboards**
- Built the client relationships page with per-client views for profile, relationships, digest and recap.
- Added the quarterly recap next to the weekly and monthly ones, and a hard preview gate before any recap reaches the client.

**Integrations (CRM, MCP, Slack)**
- Added a weekly reconciliation between the CRM and the database that fixes tracking drift without deleting anything.
- Posted client after-actions to each client's Slack channel.

**Reliability and cost**
- Logged every external API call with its cost per client.
- Capped the number of cards baked into the dashboard page, after a page grew too large to render.

**Experiments**
- Launched the relationship cleaning game with one client: the founder reviewed AI-tiered contacts in a paced, pre-filled list instead of a spreadsheet. We stopped after that client, at the end of the month, because the review took too long and added work to the founder's plate; the contact selection agent later replaced it. See [relationship-cleaning-game](https://github.com/leonardcwh2731/relationship-cleaning-game).

## May 2026

**Onboarding**
- Moved the Google sign-in callback off n8n onto the Python service.

**Contact data and enrichment**
- Added a guard against URL-shortener domains and implausible company domains in the email waterfall, and bootstrapped a missing domain from search.
- Added a data quality agent that checks relationship fields after extraction, before CRM updates, and before each digest send.

**Selection and ranking**
- Redesigned tiering as deterministic and ICP-driven, with five tiers and one continuous rank, after rolling back a first attempt that broke the daily pipeline. See [contact-tiering](https://github.com/leonardcwh2731/contact-tiering).
- Added a hard recency gate that excludes contacts emailed in the recent past, and a competitor screen.
- Added a buyers-only guard on the digest across all clients.

**Drafting and voice**
- Gave the model an anchor priority order and a function-fit check, so the hook chosen matches the contact's role.
- Grounded time references in drafts in today's date.

**Integrations (CRM, MCP, Slack)**
- Merged the CRM backend into the main repository as a sibling service with OAuth and native webhooks. See [attio-app-development](https://github.com/leonardcwh2731/attio-app-development).
- Synced new, updated, deleted and merged CRM records back to the database, with operator edits locked against later AI extraction.
- Added two CRM actions an operator can click: enrich an email, and compose an outreach draft.
- Added website-visitor tracking with Slack visitor cards.

**Experiments**
- Built a HubSpot app so agencies on HubSpot could see relationship context, signals, suggested outreach and tiers on their own contact records. It did not get enough traction, so the service was stopped. See [hubspot-app-development](https://github.com/leonardcwh2731/hubspot-app-development).

**Reliability and cost**
- Fixed a pagination bug that dropped and duplicated rows on large reads.
- Sharded the weekly backup per table so it stopped failing the storage limit.
- Added pause flags with an auto versus ad-hoc override on every runner, so a manual run always works even when automation is paused.

## April 2026

**Onboarding**
- Added Google sign-in and email verification for new clients.
- Hardened the pipeline for new client onboarding, with a stop point between phases.

**Contact data and enrichment**
- Added a second email provider as a fallback and renamed the email columns to be provider-neutral.
- Added a search-based company domain fallback and a domain-match check on found addresses.

**Selection and ranking**
- Ranked candidates by deal likelihood, and filled the top tier with clients and prospects first.
- Added a contact cooldown, a company-level cooldown, and a filter for recently contacted people.

**Digest delivery**
- Added a digest queue so a second run waits instead of failing, and an ad-hoc send route.
- Hardened the pipeline for unattended operation: retries on model overload, safe parsing, and fixes for crashes on missing data.

**Reporting and dashboards**
- Added a weekly recap email and a monthly snapshot that counts only real client actions.

**Reliability and cost**
- Reorganised scripts into onboarding, ongoing, runner and admin folders, with matching SOPs.
- Added a safeguard so a deployment spec update cannot wipe environment variables.
- Pinned the Python version after a platform upgrade broke environment loading.

## March 2026

**Onboarding**
- Moved the pipeline from n8n to Python on DigitalOcean, built with Claude Code, because the workflows had outgrown no-code: branching rules, retries and data checks were hard to test and change in a visual editor.
- Added a full account scrape that reads Gmail and Calendar, validates addresses, and enriches contacts, with progress logged to the database.
- Added an internal-company filter so the client's own colleagues are never suggested.

**Contact data and enrichment**
- Added job-change detection from role start dates and email rotation.
- Switched to a verify-first email flow, spending cheaper verification calls before search calls.

**Signals**
- Deduplicated news signals by URL and by topic.

**Selection and ranking**
- Guaranteed three contacts per digest with weekly email pre-verification and tier demotion for unreachable contacts.
- Stopped reusing the same outreach angle for a repeat contact.

**Digest delivery**
- Split trigger enrichment and the digest into separate scheduled jobs with manual run routes.
- Added a per-client pause flag that skips the digest but keeps enrichment running.
- Enforced short lowercase subject lines and clean line breaks in drafts.

**Outcomes and attribution**
- Upgraded outcome tracking with a causal chain from suggestion to reply, filtering of privacy-proxy opens, and bounce detection.

**Reliability and cost**
- Added a paginated read helper to get past the database's default row limit.
- Added shared HTTP sessions with retries, gunicorn, and distributed locks, after socket exhaustion, health-check kills and duplicate sends on a small instance.
