# Job Description: Agent Owner

**Status:** Draft v0.1 for pilot testing · **Author:** Deborah S. Shifflett · **Date:** December 2026
**Classification:** Booz Allen Hamilton Internal
**Companion documents:** Job Description: Agent Supervisor [repository link] · Enterprise Agent Registry and Execution Model [repository link] · Registration Scope and Triggers [repository link] · Digital Labor Scorecard [repository link]

---

## Role summary

The Agent Owner is the person accountable for an agent, or a group of related agents, across its whole life: why it exists, what it may do, how well it performs, what it costs, and when it is retired. Every agent in the Enterprise Agent Registry has a named Agent Owner. This role puts into practice CIO 2028's commitment to manage digital labor "as a governed workforce capability with defined roles, accountability, performance expectations, and continuous improvement" (p. 4).

Where the Agent Supervisor oversees the agent's daily work, the Agent Owner is accountable for its results.

## How the role is staffed

| Situation | Staffing |
|---|---|
| Level 2 agents (risk Tier 1, autonomy A1–A2) | An added responsibility for the business or team lead who sponsors the agent |
| Level 3 agents (risk Tier 2–4, or autonomy A3–A4) | A named owner with dedicated time; for a portfolio of agents, a part-time or full-time role |
| An enterprise-wide agent portfolio | A full-time digital workforce manager role in the Digital Labor organization |

**Reports to:** the business owner of the work the agent performs · **Works closely with:** Agent Supervisors, the Digital Labor organization, Cyber Risk Owner, platform and data teams · **Grade/band:** *[to be set by HR]*

## Key responsibilities

1. **Define the agent's purpose and scope.** Set out what it does, what counts as one completed outcome, and what it must not do.
2. **Register and keep the record current.** Complete the Registry record (purpose, data access, risk tier, autonomy level, cost center, performance measures, review date) and update it whenever the agent changes.
3. **Secure approval.** Take the agent through the approval path for its risk tier, including the safety case and identity requirements.
4. **Build the baseline and set thresholds.** Use the Baselining Wizard before launch and propose error and performance thresholds for approval.
5. **Own performance and cost.** Review the scorecard monthly; act on alerts; make the 90-day decision to scale, fix or stop.
6. **Manage the knowledge the agent relies on.** Make sure each knowledge source has an owner and is within its review cycle under the Enterprise Knowledge Freshness Standard.
7. **Manage change.** Approve changes to the agent's permissions, data, tools or autonomy, and re-check the registration triggers when capabilities grow.
8. **Support the Agent Supervisors.** Act on their exception logs and improvement suggestions; make sure they are trained and have the decision rights they need.
9. **Retire the agent.** Retire it when it is no longer needed or no longer earns its place, and confirm its access is revoked.

## Decision rights

| May decide | Must take to the decision authority for the agent's risk tier |
|---|---|
| Changes to prompts, rules and knowledge sources within the approved scope | Raising the agent's risk tier or autonomy level |
| Fix or stop decisions at the 90-day review | Scaling the agent to new teams, data or systems |
| Restarting the agent after a supervisor's safety suspension, once the cause is fixed | Any new access to sensitive data or systems of record |
| Retiring the agent | Exceptions to the identity or registration rules |

## Measures of success

Drawn from the Digital Labor Scorecard:
- Cost per completed outcome below baseline
- Cycle time and error rate meeting agreed thresholds
- Capacity freed, and evidence of how it was used
- Registry record complete and within its review date
- Clear, timely 90-day decisions, including stop decisions where warranted

## Skills and knowledge

- **Business and outcome focus:** able to judge whether the agent's work actually creates value.
- **Program and product management:** scope, change control, lifecycle and stakeholder management.
- **Risk and governance:** working knowledge of the Registry Model's risk tiers, autonomy levels, decision authorities and identity rules.
- **Data literacy:** reading the scorecard, questioning numbers, and spotting when a baseline is weak.
- **AI literacy:** what agents can and can't do reliably, and where they fail.
- **Change leadership:** helping teams adopt agents and redesign their work. Structured change methods such as Prosci ADKAR are an advantage.

## Experience

- Experience owning a service, product, program or business process
- Experience with risk, compliance or governance processes
- No programming background required; technical depth comes from the platform and engineering teams

## Career path

Agent Owner → digital workforce manager or digital labor portfolio lead → product leadership and enterprise architecture roles (CIO 2028, p. 12)

---

## Pilot validation: synthetic test

During the pilot, walk the owner, the supervisor and the business sponsor through these simulated scenarios. For each one, ask: **Was this responsibility in the description? Did the owner have the decision right they needed, or did they have to escalate? Were the right people involved? Was any duty missing or unnecessary?**

| # | Scenario | What it tests |
|---|---|---|
| 1 | Token costs double in one month with no change in volume. | Responsibility 5; cost alerts; diagnosis with platform teams |
| 2 | A team asks to connect the agent to a new system holding client data. | Responsibility 7; decision rights; re-checking registration triggers and risk tier |
| 3 | At the 90-day review, cycle time has improved but the error rate is above threshold. | Responsibility 5; the scale, fix or stop decision |
| 4 | An agent error is traced to an outdated knowledge article. | Responsibility 6; link to the freshness standard |
| 5 | The owner changes roles and no one is named to replace them. | Registry hygiene; the owner-change rule (agent suspended until a new owner is named) |
| 6 | The business no longer needs the agent, but its service account is still active. | Responsibility 9; access revocation |

Record the answers, revise the description, and repeat with a second pilot before the role is formalized.

---

*Change log*
- **v0.1, 10 Dec 2026:** First draft.
