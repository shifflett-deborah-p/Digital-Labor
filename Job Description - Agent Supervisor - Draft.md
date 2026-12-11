# Job Description: Agent Supervisor

**Status:** Draft v0.1 for pilot testing · **Author:** Deborah S. Shifflett · **Date:** December 2026
**Classification:** Booz Allen Hamilton Internal
**Companion documents:** Job Description: Agent Owner [repository link] · Enterprise Agent Registry and Execution Model [repository link] · Digital Labor Scorecard [repository link]

---

## Role summary

The Agent Supervisor oversees AI agents in the day-to-day work of a team, the way a team lead oversees the work of staff. They review what agents produce, handle exceptions and escalations, approve actions where the agent's autonomy level requires it, and step in when something goes wrong. They are the human in the loop for agents operating in their team's work.

CIO 2028 describes a workforce that shifts "from executing tasks to designing solutions, orchestrating digital workforces, governing intelligent systems" (p. 12). This role is where that shift happens first.

## How the role is staffed

| Situation | Staffing |
|---|---|
| A team with one or two low-risk agents (risk Tier 1, autonomy A1–A2) | An added responsibility for an existing team member, typically 10–20% of their time |
| A team with several agents, or agents at autonomy A3 or higher | A designated part-time or full-time role |
| A shared service run largely by agents (for example, a high-volume service desk queue) | A full-time role, possibly leading a small supervision team |

**Reports to:** the team's line manager · **Works closely with:** the Agent Owner, the team, and the service desk or platform team that runs the agent · **Grade/band:** *[to be set by HR]*

## Key responsibilities

1. **Review agent work.** Check agent output at the level the agent's autonomy requires: every action for A2 agents, exceptions and samples for A3, monitoring for A4.
2. **Handle exceptions and escalations.** Take over work the agent can't complete, resolve it, and record why so the agent can be improved.
3. **Approve or reject actions.** For agents at autonomy A2, approve or reject each proposed action within the limits set for the role.
4. **Stop an agent when needed.** Use the agent's kill switch or suspension procedure when output is unsafe, wrong or out of policy, and notify the Agent Owner.
5. **Report issues and improvements.** Log errors, near misses and recurring exceptions; suggest changes to prompts, rules, knowledge sources or workflow to the Agent Owner.
6. **Keep the work honest.** Confirm that "completed outcomes" really are complete, so scorecard figures reflect real results.
7. **Support the team.** Help colleagues work alongside agents, and capture where freed time is being used for the monthly capacity check-in.

## Decision rights

| May decide alone | Must escalate to the Agent Owner |
|---|---|
| Approve or reject individual agent actions within defined limits | Any change to the agent's permissions, data access or autonomy level |
| Take over or reroute a task | Repeated errors of the same type |
| Suspend an agent immediately for safety or policy reasons | Restarting an agent after a safety suspension |
| Correct and close an individual outcome | Any incident involving sensitive data or security |

## Measures of success

Drawn from the Digital Labor Scorecard:
- Exceptions and escalations handled within the agreed time
- Error rate of supervised agents at or below threshold
- Human intervention rate falling over time as issues are fixed at the root
- Accurate, complete exception logs that lead to agent improvements
- No unsafe or out-of-policy actions left unaddressed

## Skills and knowledge

- **Subject-matter expertise** in the work the agents perform. This matters more than technical skill.
- **Judgment** about when output is good enough, when to intervene and when to stop.
- **AI literacy:** how agents work, where they fail (for example, confident but wrong answers), and what autonomy levels mean.
- **Clear written communication** for exception logs and improvement suggestions.
- **Familiarity** with the Registry Model's risk tiers and autonomy levels, and with the team's escalation procedures.

## Experience

- Experience doing the work being supervised, ideally at a senior or lead level
- No programming background required
- Completion of the firm's foundational AI literacy training *[course to be confirmed]*

## Career path

Agent Supervisor → Agent Owner → digital workforce management or AI orchestration roles (CIO 2028, p. 12)

---

## Pilot validation: synthetic test

During the pilot, walk the supervisor and team through these simulated scenarios. For each one, ask: **Was this duty in the description? Did the person have the decision right they needed? Was any skill missing? Did any listed duty turn out to be unnecessary?**

| # | Scenario | What it tests |
|---|---|---|
| 1 | The agent resolves a request but the requester reports the next day that the problem isn't fixed. | Responsibilities 1, 2 and 6; whether "completed" is defined well |
| 2 | The agent proposes an action the supervisor isn't sure is within policy. | Decision rights; escalation path; time pressure |
| 3 | The same error appears five times in one week. | Responsibility 5; escalation threshold; root-cause handoff to the Agent Owner |
| 4 | The agent starts producing output that could expose sensitive data. | Responsibility 4; the kill switch; incident escalation |
| 5 | The agent is down for a day, and the team has to do the work by hand. | Whether the role covers fallback operations, and whether the team still has the skills |
| 6 | A colleague asks the supervisor to let the agent approve its own actions to save time. | Decision rights; understanding of autonomy levels |

Record the answers, revise the description, and repeat with a second team before the role is formalized.

---

*Change log*
- **v0.1, 10 Dec 2026:** First draft.
