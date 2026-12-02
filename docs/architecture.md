# Architecture

## Two pipelines

**Onboarding (once per client).** A full scan runs only when the operator starts it, never on Google sign-in.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    S1["Scan Gmail +<br/>Calendar"] --> S3["Save + check<br/>addresses"]
    S3 --> S4["Find + check<br/>LinkedIn<br/>profile"]
    S4 --> S5["Add role +<br/>company<br/>(RapidAPI)"]
    S5 --> S6["Merge<br/>duplicates"]
    S6 --> S7["Read the<br/>relationship<br/>(Claude)"]
    S7 --> S8["Sort into<br/>tiers A-E"]
    S8 --> S9["Find a<br/>working<br/>email"]
    S9 --> S10["Rank<br/>everyone"]
    S10 --> S11["Spot job<br/>changes"]
    S11 --> S12["Score with<br/>selection<br/>agent"]
    S12 --> S13["Suggest<br/>clusters"]
    S13 --> S14["Build the<br/>dashboard"]
```

**Daily operations.** A nightly maintenance package refreshes the data the operator reads first thing in the morning; digests are sent only when the operator schedules them.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    M["Nightly<br/>refresh"] --> M1["Bring back<br/>rested<br/>contacts"]
    M --> M2["Log what the<br/>client sent"]
    M --> M3["Learn voice<br/>from new<br/>emails"]
    M --> MB["Flag bad<br/>contacts"]
    M --> M4["Track<br/>replies +<br/>meetings"]
    M --> M5["Double-check<br/>momentum<br/>numbers"]
    M --> M6["Weekly:<br/>refresh<br/>signals"]
    M --> M7["Weekly:<br/>re-rank<br/>everyone"]
    M --> M8["Rebuild<br/>client<br/>dashboard"]
    D["Operator<br/>picks 3 +<br/>edits drafts"] --> D1["Schedule<br/>the send"]
    D1 --> D2["Re-check<br/>email +<br/>cooldown"]
    D2 --> D3["Send<br/>(Postmark)"]
    D3 --> O["Track +<br/>report, sync<br/>CRM"]
```

## Design principles that run through every repo

- **Rules in code, models for judgement.** Anything that must always hold (cooldowns, banned phrases, who counts as reached out) is enforced in code, not left to a prompt.
- **Never invent a fact.** A field the evidence does not support stays empty; an unreachable contact is labelled unreachable.
- **Fail soft on bookkeeping, fail closed on client trust.** A logging error never breaks a run; an unreadable cooldown blocks a send.
- **Append-only history.** Momentum events and reconnection journeys are only ever added to, so the momentum numbers shown to a client can be traced and audited.
- **One source per number.** A chart and the stat beside it are built from the same counts, so they cannot disagree.
