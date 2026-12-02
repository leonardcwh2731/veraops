# What's private and why

The production system serves real agencies and reads their inboxes, so its repository stays private. The public repos keep the engineering and leave out anything that could identify a client or that took client data to learn.

| Public | Private |
|---|---|
| Pipeline structure, phases and data flow | Client and contact data of any kind |
| Waterfall order and fallback logic | Vendor pricing and per-client provider choices |
| Matching, dedupe and verification algorithms | Scoring weights and thresholds tuned on client data (public repos use example values) |
| Guardrail patterns: JSON validation, evidence checks, code-enforced bans | Full production prompts (public repos use short example prompts) |
| Evaluation method for AI drafts | Per-client voice rules, personas and learned rules |
| Read-only MCP and CRM webhook patterns | Internal tool roster, client-facing templates and dashboards |

Every public repo is new code with fresh git history, runs on synthetic data, and is scanned for secrets and identifying strings before every commit.
