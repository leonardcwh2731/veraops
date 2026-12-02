# Architecture

## Two pipelines

**Onboarding (once per client).** A full scan runs only when the operator starts it, never on Google sign-in.

```mermaid
flowchart TD
    S1[Gmail scan] --> S2[Calendar scan] --> S3[Store + validate addresses]
    S3 --> S4[LinkedIn discovery + identity check]
    S4 --> S5[Profile + company enrichment]
    S5 --> S6[Dedupe]
    S6 --> S7[Relationship extraction with an LLM]
    S7 --> S8[Tiering A-E]
    S8 --> S9[Email waterfall]
    S9 --> S10[Gapless ranking]
    S10 --> S11[Profile change detection]
```

**Daily operations.** A nightly maintenance package refreshes the data the operator reads first thing in the morning; digests are sent only when the operator schedules them.

```mermaid
flowchart TD
    M[Nightly maintenance] --> M1[Recover contacts past their cooldown]
    M --> M2[Outreach ledger: what the client actually sent]
    M --> M3[Voice learning from new sends]
    M --> M4[Outcome tracking + journeys]
    M --> M5[Momentum audit]
    M --> M6[Signal refresh]
    M --> M7[Weekly: re-rank the whole pool]
    D[Operator builds + schedules digest] --> D1[Selection] --> D2[Re-verify email + QC] --> D3[Send]
    D3 --> O[Outcomes, reports, CRM sync]
```

## Design principles that run through every repo

- **Rules in code, models for judgement.** Anything that must always hold (cooldowns, banned phrases, who counts as reached out) is enforced in code, not left to a prompt.
- **Never invent a fact.** A field the evidence does not support stays empty; an unreachable contact is labelled unreachable.
- **Fail soft on bookkeeping, fail closed on client trust.** A logging error never breaks a run; an unreadable cooldown blocks a send.
- **Append-only history.** Outcomes and momentum are event logs, so every number shown to a client can be traced and audited.
- **One source per number.** A chart and the stat beside it are built from the same counts, so they cannot disagree.
