# Supporting Analysis: Interview Question Bank

Used in weeks 1–2 of the discovery plan ([REVIEW.md](../REVIEW.md) §2–3).

**Format:**
- 45-minute interviews (30 minutes for executives), with one interviewer and one note-taker.
- Questions are open-ended and workflow-first. Ask for **examples and numbers**, not opinions.
- Every interview ends with: "Who else should we talk to?"
- Notes are tagged by domain (Support / Operations / Compliance / Knowledge Management) so findings can be compared in week 3.

## 1. Executives (sponsor, COO/CFO, domain VPs)
1. What does success look like in board terms 12 months from now? Which number would you put on a slide?
2. What would make this initiative a failure even if the technology works?
3. Of the four areas (support, operations, compliance, knowledge), where do you *believe* the biggest productivity loss is? What evidence do you have? *(This records the hypothesis, so discovery can test it rather than inherit it.)*
4. What budget and timeline are realistic for a first proof of value?
5. What risks are unacceptable, e.g. customer-facing errors or regulatory findings?
6. Who has to say yes for this to reach production? Who could stop it?
7. How will you judge us at the end of 4 weeks?

## 2. Managers (Support, Operations, Compliance, Knowledge Management leads)
1. Walk me through your team's typical week. Where do things break or get stuck?
2. Which three tasks take the most team hours? Roughly how many hours a week each?
3. Which metrics are you measured on today? Where do you get the numbers, and how reliable are they?
4. Where do errors or rework come from? What does one error cost (time, money, customer impact)?
5. What have you already tried (tools, scripts, process changes)? Why didn't it stick?
6. If AI handled part of a task, what would your team need to see to trust it?
7. What would you *not* want automated, and why?
8. Who on your team is the best person for us to shadow for a day?

**Domain probes:**
- *Support:* top ticket categories by volume; average handle time; escalation rate; repeat contacts.
- *Operations:* manual hand-offs between systems; exception queues; peak-season backlog.
- *Compliance:* review volumes; evidence collection effort; time to answer an audit request; which checks are rule-based vs. judgement.
- *Knowledge management:* how people find answers today; stale or duplicate documents; time to onboard a new hire.

## 3. End users (agents, analysts, ops staff)
1. What's the most annoying five-minute task you do every day?
2. Show me how you do it now (screen share or observation). Where do you copy and paste between systems?
3. What workaround have you built that nobody else knows about?
4. When you need an answer you don't know, where do you look first? How long does it usually take?
5. What happens when you get it wrong? Who notices, and how?
6. If a tool drafted this for you, what would you check before trusting it?
7. What would make you stop using a new tool after one week?

## 4. Technical teams (IT, Security, Data, Legal/Compliance as a constraint owner)
1. Which systems hold the data for each candidate workflow? Is there API access, or only screens and exports?
2. What data classifications are involved (PII, financial, regulated records)? Where may that data be processed?
3. Which AI providers and hosting options are already approved, e.g. a model inside our cloud account?
4. Identity and access: SSO, role models, service accounts. How do we scope least privilege?
5. Logging and audit requirements: what must be retained, and for how long?
6. Security review process and lead time. What would block approval?
7. Who supports this after the engagement? What's the team's capacity?

## 5. Synthesis template (filled in after each interview)

| Field | Notes |
|---|---|
| Interviewee / role / domain | |
| Top pain points (with numbers) | |
| Current workaround | |
| Candidate AI opportunity | |
| Data and access constraints | |
| Success metric they'd accept | |
| Risks / objections | |
| Follow-ups and referrals | |
