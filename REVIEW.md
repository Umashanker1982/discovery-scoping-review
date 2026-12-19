# Discovery and Scoping Strategy Review

### AI Deployment Across Customer Support, Operations, Compliance & Knowledge Management

**Context:** Leadership believes AI will improve productivity across four domains but has not defined priorities. This review designs the discovery and scoping strategy needed before any build begins — not a recommendation for which domain to build in first, but the *process* for reaching that decision defensibly. Deeper detail behind each section lives in [`supporting-analysis/`](supporting-analysis/). ---

## 1. Stakeholder Analysis

| Group | Priority | Power / Interest |
|---|---|---|
| **Executives (Sponsor)** | A board-reportable productivity win, fast | High power / variable interest — often high initially, drops once delivery takes longer than a demo |
| **Department Managers** (Support, Ops, Compliance, Knowledge Mgmt) | Solve *their* team's specific pain, resist scope that doesn't serve it | High power over their domain / high interest |
| **End Users** (agents, analysts, ops staff) | Tools that reduce their actual daily friction, not add oversight | Low formal power / highest interest — best source of real requirements and workarounds |
| **Technical Teams (IT/Security/Data)** | Feasibility, access control, no new attack surface | High power to block / often low interest until asked |
| **Compliance/Legal** | No new regulatory exposure, auditability | High power to block, especially in this engagement given the compliance domain is explicitly in scope / interest scales with how close a candidate project sits to regulated data |

Four domains means four sets of department priorities competing for the same discovery time and the same initial build slot — this tension is the central risk this strategy is designed to manage (see §6). Full grid: [`supporting-analysis/stakeholder-analysis.md`](supporting-analysis/stakeholder-analysis.md).

## 2. Discovery Plan (First Four Weeks)

| Week | Focus |
|---|---|
| **0** | Stakeholder mapping across all four domains; agree on an evaluation-vs-build split; confirm no domain is pre-selected by leadership before discovery completes |
| **1–2** | Structured interviews and workflow observation in *all four* domains in parallel (shallow-but-broad), not deep in one — premature depth in one domain before comparison risks anchoring on whichever team was interviewed first |
| **3** | Cross-domain bottleneck comparison: score each domain's candidate problems against value, measurability, and feasibility (see §4); narrow to one scoped bottleneck |
| **4** | Co-design success metrics and evaluation approach with the selected domain's stakeholders; validate requirements; draft the scope document and engagement contract |

Discovery does not end at week four — it continues through feedback loops post-deployment, and the three unselected domains remain documented candidates for the next engagement cycle rather than abandoned.

## 3. Interview Strategy

Open-ended, workflow-first questions, not yes/no checklists — see the full question bank in [`supporting-analysis/interview-question-bank.md`](supporting-analysis/interview-question-bank.md). Representative questions by group:

- **Executives:** "What does success look like in board terms? What would make this initiative a failure even if the tool works technically?"
- **Managers:** "Walk me through your team's week. Where do things break or get stuck?"
- **End Users:** "What's the most annoying five-minute task you do every day? What workaround have you built that nobody else knows about?"
- **Technical Teams:** "What access, data, or compliance constraints would block this before it even starts?"

## 4. Requirement Prioritization

| Bucket | Examples surfaced across the four domains |
|---|---|
| **Must have** | One scoped, measurable bottleneck from whichever domain scores highest on value × measurability × feasibility; an evaluation dataset seeded from real historical examples; explicit constraints from IT/Compliance honored from day one |
| **Should have** | Cross-domain reusability of any retrieval/knowledge component (e.g., a knowledge-management improvement may quietly benefit support); a rationale/audit trail for any compliance-adjacent output |
| **Could have** | Expansion into the other three domains as separate, later-scoped engagements; shared infrastructure (e.g., a common knowledge base) built once requirements from two domains converge naturally |

Full backlog with scoring rationale: [`supporting-analysis/prioritization-backlog.md`](supporting-analysis/prioritization-backlog.md).

## 5. Success Metrics

Metrics are defined *after* domain selection, not before — a cross-domain metric agreed in the abstract ("improve productivity 20%") invites exactly the vague-goal failure discovery is meant to prevent. The discovery plan instead commits to a **process**:

- Every candidate bottleneck gets one time, one cost/error, and one satisfaction metric, specific and time-bound, before it's eligible for selection in week 3.
- The selected domain's metrics are co-designed with its stakeholders in week 4, paired one-to-one with an evaluation method (the eval-customer split), not decided unilaterally by the delivery team.

## 6. Risk Assessment

| Risk | From | Mitigation |
|---|---|---|
| **Executive picks a domain before discovery finishes**, based on the loudest request rather than evidence | Poor scoping | Week-0 agreement that domain selection happens in week 3, based on the scoring model, not on pre-discovery preference |
| **Four domains dilute interview time**, producing shallow findings everywhere | Poor discovery | Weeks 1–2 explicitly scoped as shallow-but-broad, with depth reserved for the selected domain in later weeks |
| **Compliance risk surfaces only after a domain is already selected** (e.g., a chosen support/knowledge-management tool touches regulated data) | Poor discovery | Compliance/Legal interviewed in week 1 across *all* domains, not only the winning one, specifically to catch this before selection |
| **Scope creep after a successful pilot** in the selected domain (other departments asking "can it also...") | Poor scoping | Engagement contract and must/should/could-have list established in week 4, with a documented change-management process for new requests |
| **No shared definition of "done"** turns a scoped pilot into indefinite expansion across all four domains | Poor scoping | Exit criteria (§7) defined before build begins, tied to the single selected domain only |

Full risk register with likelihood/impact: [`supporting-analysis/prioritization-backlog.md`](supporting-analysis/prioritization-backlog.md#risk-register).

## 7. Exit Criteria

The discovery-and-scoping engagement (not the eventual build) is complete when:

- [ ] All four domains have been interviewed at the shallow-but-broad level (week 1–2 standard met for each).
- [ ] One bottleneck is selected via the documented scoring model, with the selection rationale recorded and shared with all four department managers — including the three not selected, so their input is visibly acknowledged rather than silently dropped.
- [ ] A scope document, success metrics, eval-customer split, and engagement contract exist for the selected domain and are signed off by its stakeholders, IT/Security, and the executive sponsor.
- [ ] A documented, time-stamped backlog of the three deferred domains exists for future engagement planning — discovery findings are not discarded, only sequenced. Meeting these criteria hands off a scoped, evidence-based build engagement — it does not itself constitute the AI deployment.
