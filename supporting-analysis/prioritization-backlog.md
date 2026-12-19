# Supporting Analysis: Requirement Prioritization & Risk Register

## Domain scoring model (used in Week 3 to select one bottleneck)

Each candidate bottleneck, once identified within a domain, is scored 1–5 on three axes. This is the mechanism referenced in `REVIEW.md` §4 — it exists specifically so domain selection is defensible evidence, not whichever executive or manager spoke most persuasively.

| Axis | Definition | Example scoring question |
|---|---|---|
| **Value** | Time, cost, error, or satisfaction impact if solved | How many hours/dollars/errors does this bottleneck cost per month? |
| **Measurability** | Can success be verified against real historical data? | Does labeled or reconstructable historical data already exist? |
| **Feasibility** | Compatible with IT/Security/Compliance constraints surfaced in week 1? | Does the likely solution shape require new data storage, write access, or regulated-data handling? |

A domain's top candidate bottleneck advances only if it scores at least 3/5 on all three axes — a high-value but low-feasibility candidate (e.g., something requiring write access to a regulated system) is documented but not selected for the first engagement.

## Illustrative backlog (populated with representative candidates —

final version depends on actual week 1–2 findings)

### Must have

| Item | Domain | Rationale |
|---|---|---|
| One scoped, measurable bottleneck selected via the scoring model | Whichever domain wins | This is the single non-negotiable output of discovery |
| Evaluation dataset seeded from real historical examples in the selected domain | Selected domain | Prevents shipping against synthetic-only, "too clean" test cases |
| IT/Security and Compliance constraints honored in the initial design | All (checked across all four in week 1) | A constraint discovered after build begins is far costlier than one discovered during discovery |
| Engagement contract with defined exit criteria | Selected domain | Prevents "no one defined done" turning a pilot into indefinite maintenance |

### Should have

| Item | Domain | Rationale |
|---|---|---|
| Rationale/audit trail on AI output | Compliance-adjacent domains especially, but valuable everywhere per end-user trust findings | Directly addresses the "how would you know to trust it" interview finding |
| Reusable retrieval/knowledge component | Knowledge Management, but shareable with Support | A knowledge-base improvement in one domain often has direct reuse value in another — should be evaluated once the selected domain is known |
| New-hire ramp-time tracking | Support, Operations | Secondary evidence of whether the tool reduces institutional-knowledge dependency, not just speeds up an existing expert |

### Could have (explicitly deferred, not rejected)

| Item | Domain | Rationale for deferral |
|---|---|---|
| Expansion into the three non-selected domains | All | Sequenced as future engagements once the first is proven — see Exit Criteria in `REVIEW.md` §7 |
| Shared infrastructure across domains (e.g., one knowledge base serving both Support and Knowledge Management) | Cross-domain | Premature to build shared infrastructure before any single domain's requirements are validated |
| Any regulated-filing or legal-output generation | Compliance | Requires a dedicated compliance review before even entering discovery scope, per General Counsel's high-power position |

---

## Risk Register

Expanded version of `REVIEW.md` §6, with likelihood and impact scored Low/Medium/High.

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| Executive pre-selects a domain based on preference, not evidence | Poor scoping | Medium | High | Week-0 agreement that selection happens in week 3 via the scoring model; documented explicitly in the engagement contract |
| Shallow findings from splitting interview time across four domains | Poor discovery | Medium | Medium | Weeks 1–2 are explicitly shallow-but-broad by design, not an accidental compromise; depth is reserved for the selected domain from week 3 onward |
| Compliance/legal risk surfaces after domain selection | Poor discovery | Low-Medium | High | Compliance and Legal interviewed in week 1 across all four domains specifically to catch this before, not after, selection |
| Scope creep after early pilot success in the selected domain | Poor scoping | Medium-High | Medium | Must/should/could-have list and change-management process established in week 4, before build begins |
| No shared definition of "done" | Poor scoping | Medium | High | Exit criteria defined in week 4, tied only to the selected domain, before build begins |
| Deferred domains perceived as "rejected" rather than "sequenced," damaging stakeholder trust for future engagements | Poor discovery communication | Medium | Medium | Selection rationale explicitly shared with all four department managers, not only the winning one, per `REVIEW.md` §7 exit criteria |
| Access-provisioning lead time (IT/Security) not accounted for in the build timeline | Poor scoping | Low-Medium | Medium | Access requests for the selected domain submitted at week 4/engagement kickoff, not after build begins |
