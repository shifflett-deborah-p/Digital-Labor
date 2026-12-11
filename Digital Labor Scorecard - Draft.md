# Digital Labor Scorecard

**Status:** Draft v0.5 for discussion · **Author:** Deborah S. Shifflett · **Date:** December 2026
**Classification:** Booz Allen Hamilton Internal
**Companion documents:** Enterprise Agent Registry and Execution Model [repository link] · Registration Scope and Triggers [repository link] · Digital Labor Baselining Wizard (proof of concept) [repository link] · *Making CIO 2028 Executable* [repository link]

---

## At a glance

CIO 2028 commits to managing digital labor with "defined roles, accountability, performance expectations, and continuous improvement" (p. 4). This scorecard is how we would know whether it's working. It asks three questions, answered by eight headline measures.

| Question | Headline measure | What good looks like |
|---|---|---|
| **Is it worth it?** | 1. Cost per completed outcome, compared with the old way | Lower than baseline* |
| | 2. Cycle time, compared with the old way | Faster than baseline* |
| | 3. Capacity freed, and how it was used | Freed time reported as reused for higher-value work |
| **Is it safe and reliable?** | 4. Human intervention rate | Falling over time |
| | 5. Error rate | Below the pilot's threshold |
| | 6. Security and policy events | None unresolved |
| **Is governance helping?** | 7. Time to approve a new agent | Days, not weeks, for Tier 1 |
| | 8. Registry and identity compliance | Every agent registered, owned and on the right identity |

\*Most baselines don't exist yet. Each pilot builds one before launch (see "Building the baseline"), and every comparison shows the baseline's confidence grade: High, Medium or Low.

**How it's used:** every pilot sets its targets before launch and makes a decision at 90 days.
- **Scale** if it's cheaper or faster than baseline, with errors under threshold.
- **Fix** if the value is clear but cost or quality is off; run one more 90-day cycle.
- **Stop** if it still costs more than baseline after a fix cycle, or nobody uses it. Stopping is a planned outcome, not a failure.

## Building the baseline

Few baselines exist today, so building them is part of every pilot. The **Digital Labor Baselining Wizard** [repository link] is a single-page proof of concept that walks a team lead through five steps and produces a baseline card:

1. Define the work and what counts as one completed outcome.
2. Choose a method based on the data available:
   - **System data** from reports (High confidence with 6+ months of history; Medium with less)
   - **Timed sample** of real tasks (Medium with 20 or more; Low with fewer)
   - **Structured estimate** from the people who do the work (Low)
3. Enter volume, hands-on time, time from request to done, rework rate and labor rate.
4. Review the inputs.
5. Get the baseline: cost per outcome, cycle time, error rate, staff hours and FTEs, a confidence grade with how to raise it, a proposed error threshold, and what the agent has to beat.

The 6–12 months of history is a target, not a requirement. An honest Low-confidence baseline is better than none and can be upgraded as data accumulates. The same wizard includes the **monthly capacity check-in** used for measure 3.

**Digital Labor Baselining Wizard (proof of concept):** [repository link]

## Setting thresholds

- **The agent owner proposes** each threshold, starting from today's human performance. The default for error rate is "no worse than the human baseline."
- **Thresholds tighten with risk tier.** The proof of concept proposes the human baseline for Tiers 1–2, half of it for Tier 3, and a quarter of it for Tier 4. Some errors, such as granting the wrong access, are zero-tolerance at any tier.
- **The decision authority for the agent's risk tier approves** the threshold, as set out in the Registry Model's Risk and Decision Authority table. For Tier 1, that's the business owner plus technical and cyber review.
- **The governing boards set the default thresholds** for each tier, so pilots don't start from scratch.

## How the scorecard updates itself

No one should compile this by hand. Four steps make it automatic:

1. **Tag everything with the agent's Registry ID.** The ID goes on the agent's identity, on every call through the AI gateway, on every cloud resource it uses, and on every work record it touches (for example, a service desk ticket or a Jira issue). From then on, each system already records which agent did what.
2. **Feed existing systems into one data product.** The Registry, AI gateway, work-tracking systems, cloud billing and security tools feed a governed "digital labor" data product, built with the Data & AI group.
3. **Use history where it exists.** Ideally the "before" numbers come from 6–12 months of existing work records. Where that history isn't available, the Baselining Wizard falls back to a timed sample or a structured estimate (see "Building the baseline").
4. **Show it as a dashboard with alerts.** Owners are alerted when a measure crosses its threshold, such as a cost spike, a rising error rate or a lapsed review.

Only three inputs stay manual: how freed capacity was used (the two-minute monthly check-in in the Baselining Wizard), user satisfaction, and labor-rate assumptions.

**Why this matters:** the Registry, agent identity and the gateway (moves 1 and 3 of the paper) aren't just controls. Without them, the value of digital labor can't be measured.

## Rollout

| Stage | Timing | What's automated |
|---|---|---|
| **1. Pilot launch** | First 90 days | Baselines built with the Baselining Wizard; Registry and work-record data; token cost exported weekly; monthly check-in |
| **2. Connected** | 6–9 months | All measures flowing automatically; dashboard live |
| **3. Self-managing** | 12–18 months | Threshold alerts open review tasks; portfolio roll-up feeds a CIO-wide view of business enablement |

---

## Appendix A: Measure definitions

Reported per agent, per pilot and for the whole portfolio. Level 3 agents report all measures; Level 2 agents report 1, 4, 5 and 8; Level 1 personal assistants are measured at the platform level only.

| # | Measure | How it's calculated | Data source | Refresh |
|---|---|---|---|---|
| 1 | Cost per completed outcome | (Token and model cost + licensing + infrastructure + human oversight hours × loaded labor rate) ÷ completed outcomes, compared with baseline | AI gateway, cloud billing, work-tracking system, finance rates | Weekly |
| 2 | Cycle time | Average time from request to completed outcome, compared with baseline | Work-tracking system | Weekly |
| 3 | Capacity freed, and how it was used | Capacity freed = (baseline hands-on time − current human hands-on time) × volume, calculated automatically. How it was used = shares reported in a two-minute monthly check-in, backed by team signals (backlog, output on the same project, overtime, contractor hours). No accounting codes needed | Work-tracking system; monthly check-in | Monthly |
| 4 | Human intervention rate | Tasks needing human correction, override or escalation ÷ tasks attempted | Agent platform logs | Weekly |
| 5 | Error rate | Outcomes reopened, reversed or corrected ÷ outcomes completed | Work-tracking system; change logs | Weekly |
| 6 | Security and policy events | Actions blocked by the gateway or policy engine, and security events tied to the agent's identity | Gateway logs; security monitoring | Daily |
| 7 | Time to approve a new agent | Days from registration submitted to approved, by risk tier | Registry workflow | Weekly |
| 8 | Registry and identity compliance | Share of discovered agents registered with a current owner and review date; Level 3 agents on their own identity; shared or stored credentials found | Registry; platform inventories; identity system | Weekly |

**Supporting measures** (tracked, not headline): token consumption against budget, volume of work handled, and user satisfaction.

## Appendix B: Data sources and standards

| Source | Provides |
|---|---|
| Enterprise Agent Registry (CMDB) | Agent list, owner, tiers, cost center, approval dates |
| AI / MCP gateway | Token use, model, tool calls, blocked actions |
| Agent platform logs | Agent runs, handoffs, human approvals and overrides |
| Work-tracking systems (e.g., the IT service desk tool for the 2027 pilots; Jira for engineering work) | Timestamps, handling time, reopens, which agent was involved |
| Baselining Wizard exports | Baselines with confidence grade; monthly capacity check-in results |
| Cloud billing | Infrastructure and model costs, tagged by Registry ID |
| Identity and security systems | Agent identities, credential findings, security events |
| Finance and HR | Loaded labor rates; owner employment status |

Two open standards reduce the integration work:
- **OpenTelemetry GenAI semantic conventions** give agent activity (runs, tool calls, token use) standard names that major monitoring tools already read. They are still marked "in development," so map them through a thin translation layer.
- **FinOps FOCUS** standardizes cloud billing data. Version 1.5, planned for ratification around December 2026, is set to add model, token and requester attribution, which would make per-agent cost largely automatic.

**Roles:** Digital Labor organization owns the measures and the 90-day decisions; Data & AI builds and runs the data product; source-system owners provide the feeds and tagging; agent owners keep records current and respond to alerts.

## Appendix C: Open questions

- Which work-tracking, monitoring and dashboard tools are in scope, and do they capture these fields today?
- Who sets loaded labor rates, and at what level of detail?
- How long a baseline period suits each type of work?
- Should thresholds differ by risk tier?
- When should business-outcome measures beyond IT operations be added, and how do they connect to a CIO-wide measure of business enablement?

## References

- OpenTelemetry, Semantic Conventions for Generative AI. https://opentelemetry.io/docs/specs/semconv/gen-ai/
- Dash0, "OpenTelemetry GenAI Semantic Conventions Explained" (September 2026). https://www.dash0.com/knowledge/opentelemetry-genai-semantic-conventions-explained
- FinOps Foundation, FOCUS specification. https://focus.finops.org/
- FinOps Foundation, FinOps for AI (FOCUS 1.5 plans). https://www.finops.org/?p=19266
- *CIO 2028: Transforming IT into an AI-Native Enterprise Engine*, Booz Allen Hamilton, 2026 (pp. 4, 7, 9, 18, 19).

---

*Change log*
- **v0.5, 10 Dec 2026:** Added a link placeholder for the Baselining Wizard at the end of "Building the baseline."
- **v0.4, 10 Dec 2026:** "Baselining Tool" renamed "Baselining Wizard." Cycle time now defined as the average (not median) time from request to completed outcome, to match the wizard.
- **v0.3, 10 Dec 2026:** Baselines treated as built during each pilot, with a new "Building the baseline" section and link to the Baselining Wizard; 6–12 months of history is now a target with fallbacks. Measure 3 renamed "Capacity freed, and how it was used," measured through a monthly check-in rather than accounting codes. Added "Setting thresholds." "Ticketing system" replaced with "work-tracking system."
- **v0.2, 10 Dec 2026:** Restructured for readability: eight headline measures on one page, with plain-language automation and rollout; full definitions, data sources and standards moved to appendices. Merged 16 measures into 8 headline measures plus 3 supporting measures.
- **v0.1, 10 Dec 2026:** First draft.
