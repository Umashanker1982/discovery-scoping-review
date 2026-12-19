# Supporting Analysis: Stakeholder Analysis

Full power-interest grid across all four candidate domains (Customer Support, Operations, Compliance, Internal Knowledge Management). The summary table in `REVIEW.md` §1 condenses this; this document preserves the per-domain detail needed to actually run the week-1 interviews.

## High power, high interest

| Stakeholder | Domain(s) | Priority | Definition of success | Concern |
|---|---|---|---|---|
| Executive Sponsor | All | Board-reportable win within a defined window | A measurable metric, not a demo | Discovery taking "too long" before visible progress |
| Support Operations Manager | Customer Support | Reduce ticket volume/time without hurting CSAT | Faster resolution, stable or better satisfaction scores | A tool that looks fast but increases wrong answers or escalations |
| Operations Director | Operations | Reduce manual process time, fewer errors | Time and error reduction, verifiable against current baselines | Being asked to change process before the AI is proven |
| Compliance Officer | Compliance | No new regulatory exposure; ideally, less manual audit burden | Full auditability of any AI-assisted decision | AI making or influencing compliance decisions without a human-reviewable trail |
| Knowledge Management Lead | Internal Knowledge Mgmt | Reduce time employees spend searching for information | Measurable drop in "I can't find X" complaints/tickets | A tool that returns confidently wrong answers from stale documents |

## High power, low interest (until engaged directly)

| Stakeholder | Domain(s) | Priority | Definition of success | Concern |
|---|---|---|---|---|
| VP of IT/Security | All | No new attack surface; controlled access | Read-only or scoped access, standard approval workflow followed | Being asked for access after a project is already underway |
| General Counsel | Compliance (primarily), but relevant wherever regulated data may appear | No engagement creates legal exposure | Explicit compliance sign-off before any regulated-data-adjacent build | Scope quietly expanding into legal-adjacent territory without review |
| CFO/Finance leadership | All (cost owner) | ROI clarity before broad investment | A believable cost-benefit case from the first scoped pilot | Four domains turning into four simultaneous budgets |

## Low power, high interest

| Stakeholder | Domain(s) | Priority | Definition of success | Concern |
|---|---|---|---|---|
| Support agents | Customer Support | Less time on repetitive lookup/cross-referencing | The tool saves time on the task they find most tedious | A tool designed without asking them first |
| Operations/process staff | Operations | Fewer manual steps, less error-prone handoffs | Process actually gets easier, not just "monitored more" | Increased oversight framed as "help" |
| Compliance analysts | Compliance | Less manual document review/checking | Faster review without losing defensibility | Being blamed if an AI-assisted review misses something |
| General employees | Internal Knowledge Mgmt | Find answers without asking a person or searching five systems | Fast, trustworthy answers to common internal questions | A search tool that's confidently wrong |

## Low power, low interest

| Stakeholder | Domain(s) | Priority | Concern |
|---|---|---|---|
| Adjacent departments not yet targeted | All | Curious, informally requesting "can it also do X" | Being told "not yet" — low risk given low interest, but a common source of scope-creep requests (see Risk Assessment) |

## How this grid shapes the discovery plan

- **End users across all four domains are interviewed in weeks 1–2** specifically because they are consistently the highest-interest, lowest-power group — exactly the population whose findings are most likely to be overridden by louder executive or manager voices if not captured directly and early.
- **IT/Security and Legal are interviewed in week 1 across all four domains**, not only the eventually-selected one, because their high-power/low-interest position means they will not proactively raise a blocking constraint unless asked — and a constraint discovered after domain selection is far more costly than one discovered before.
- **Executive sponsorship is treated as a high-power/variable-interest relationship** — sustained specifically through the discovery plan's weekly cadence (README §2), because sponsor interest measurably drops once initial excitement fades and delivery takes longer than a demo.
