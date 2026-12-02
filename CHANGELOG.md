# Changelog

Selected changes to the production system, with why they were made. Client names are left out.

## 2026-12
- Rebuilt the email waterfall around three finders and one independent deliverability check, after a provider marked a former employer's address as verified. See email-enrichment-waterfall.

## 2026-11
- Required real evidence before marking a deal as a proposal, and dated proposals by the email they were sent in, so pipeline value lands in the right month.
- Added a check that a contact was not already in conversation at the time of the suggestion, so live threads are never counted as reconnections.

## 2026-10
- Rebuilt the LinkedIn identity check with a tenure gate: an address can only belong to someone who worked at that company when the address was used.
- Made every scheduled digest send the exact copy the operator reviewed, instead of re-rendering at send time.

## 2026-09
- Added a buyer-fit gate to the selection agent so suppliers and rival agencies can never reach the top of the list.
- Started learning from client behaviour: who they reached out to and who they rejected, with minimum sample sizes.

## 2026-08
- Replaced derived momentum numbers with an append-only event log and a nightly audit that checks every total adds up.
- Added cost tracking for every paid API call, per client, per day and per stage.

## 2026-06
- Launched the relationship cleaning game: clients review AI-tiered contacts in a paced, pre-filled list instead of a spreadsheet. See relationship-cleaning-game.

## 2025-2026
- Moved the system from n8n to Python on DigitalOcean as the workflows outgrew no-code.
