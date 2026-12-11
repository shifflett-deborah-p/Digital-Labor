<!--
  ADDING THE REPOSITORY LINKS: replace each LINK-... token below with the full link (https://...).
  Tokens: LINK-REGISTRY-RECORD, LINK-SCOPE-TRIGGERS, LINK-RISK-AUTHORITY, LINK-SCORECARD, LINK-WIZARD,
  LINK-JD-SUPERVISOR, LINK-JD-OWNER, LINK-FRESHNESS, LINK-SOURCES
-->

*Booz Allen Hamilton Internal*

**From:** Deborah S. Shifflett · December 2026

# From North Star to Operating Rhythm: Making CIO 2028 Executable

> **Bottom line.** CIO 2028 rightly names the operating model, not the technology, as the hard problem. Its decisive commitment is on page 18: translating each pillar into roadmaps, decision rights and KPIs. That step is where agentic programs most often fail: Gartner expects more than 40% of agentic AI projects to be canceled by the end of 2027 because of cost, unclear value or weak risk controls.<sup>1</sup> Digital labor is where that risk is highest. The moves below would turn the strategy's "governed workforce capability" into mechanisms we can run, measure and show clients before the 2027 pilots begin.

## Six implementation moves

### 1. Stand up an Enterprise Agent Registry: onboard agents as we onboard staff. *(p. 4)*

Each agent gets a position description: accountable owner, purpose, data access, risk tier, autonomy level, cost center, performance measures and review date. Only 18% of organizations keep a complete agent inventory.<sup>2</sup> Treat agents as a new class of configuration item in the existing Asset & CMDB process rather than creating a separate registration body, and federate the registries Microsoft, AWS and Google now ship.<sup>3</sup> **Scope by capability, not by builder:** personal assistants in approved platforms are covered by platform inventory; an agent "graduates" to the Registry when it acts on its own, serves others, holds its own access or touches sensitive data.

**90-day proof point:** Every agent in the CIO organization and one line of business has a named owner.

Registry Model – Registry Record Design: [view section](LINK-REGISTRY-RECORD) · Scope and Triggers: [view document](LINK-SCOPE-TRIGGERS)

### 2. Set risk tiers and autonomy levels, and govern the workflow, not just the agent. *(pp. 9, 18)*

Two scales give the governing boards a common language: **risk tier** (Low to Critical) describes consequence, and **autonomy level** (Suggest, Approval, Constrained, Autonomous) describes operational freedom. The stricter of the two governs. Assess at the workflow level: low-risk agents can chain into a high-risk workflow, much as facts become classified by compilation, and a mixed workflow inherits the highest autonomy present. Tier 1 agents on approved patterns get a same-week delegated path, making the compliant path literally the fastest.

**90-day proof point:** Risk tiers and autonomy levels adopted by the governing boards; Tier 1 patterns approved in days.

Registry Model – Risk and Decision Authority: [view section](LINK-RISK-AUTHORITY)

### 3. Give higher-risk agents their own identity, never exceeding their sponsor's authority. *(p. 8)*

A unique credential, least privilege, a full action log and instant revocation. NIST's NCCoE is writing the practice guide by extending existing identity standards.<sup>4</sup> With federal clients, aligning with NIST's direction now is cheap; retrofitting later is not. Until NIST publishes its guide, apply our existing non-human identity controls (unique accounts, short-lived credentials, a secrets vault) and review them when the guide lands.

**90-day proof point:** No shared credentials or stored human logins; Tier 2+ and A3+ agents have their own identity.

### 4. Publish a digital labor scorecard before scaling. *(pp. 18–19)*

Measure what each agent costs and what measurable value it returns: cost per completed outcome (model and token usage, licensing *and* the human time spent overseeing it), intervention and error rates, cycle time, time to approve a new agent, and capacity freed, along with how that capacity is used. Each of the 2027 digital labor pilots in IT operations and service management should start with agreed criteria for a 90-day decision to scale, fix or stop. That way weak pilots end early and cheaply, by design, rather than late and expensively, which is the pattern behind Gartner's cancellation forecast.<sup>1</sup>

**90-day proof point:** Scorecard defined, and a baseline built for each pilot, before the 2027 pilots begin.

Digital Labor Scorecard: [view document](LINK-SCORECARD) · Baselining Wizard (proof of concept): [open wizard](LINK-WIZARD)

### 5. Design the human roles before the agents arrive. *(pp. 5, 12)*

"Leading and directing digital workforces" needs job descriptions, performance plans and career paths. Two roles come first: the **agent supervisor**, who oversees agents in the daily work, and the **agent owner**, who is accountable for an agent's results, cost and lifecycle. Draft both with the first teams affected, then test them during the pilot through synthetic scenarios, such as an agent error, an escalation or a cost spike, to confirm that each duty, decision right and skill fits the real work. Apply structured change (Prosci ADKAR) team by team. Workforce transition is the most under-resourced part of agentic programs.

**90-day proof point:** Agent supervisor and agent owner roles drafted, tested against pilot scenarios and revised with the first pilot team.

Job description – Agent Supervisor: [view document](LINK-JD-SUPERVISOR) · Job description – Agent Owner: [view document](LINK-JD-OWNER)

### 6. Treat enterprise knowledge as infrastructure with named owners. *(pp. 11, 16)*

Agents amplify whatever they are grounded in; stale content turns into confident, incorrect actions at machine speed. Every source an agent uses needs an owner, freshness standard and provenance.

**90-day proof point:** Sources feeding the first IT operations assistants have owners and review cycles.

Enterprise Knowledge Freshness Standard: [view document](LINK-FRESHNESS)

## Shifts arriving in the next 12–18 months, and what to decide now

Gartner projects 150,000+ agents per Fortune 500 company by 2028; only 13% of firms think their governance is ready.<sup>2</sup>

| Shift | What to decide now |
|---|---|
| **Open protocols are settling the integration layer.** MCP (Model Context Protocol, which connects agents to tools and data) and A2A (Agent2Agent, which connects agents to each other) now both sit under the Agentic AI Foundation.<sup>5</sup> | One gateway for policy, logging and cost. |
| **Agent estates will be multi-vendor by default.** Every hyperscaler and SaaS vendor brings its own agents and registry.<sup>3</sup> | An Enterprise Agent Registry that federates the platform registries, mirroring our federated technology model. |
| **Agent identity is becoming a client expectation.** NIST's work and OMB M-25-22 and M-26-04 raise expectations for documenting AI use.<sup>4,6</sup> | Controls that double as client evidence. |
| **The CIO as "client zero" for VoLT.** Procurement favors proven, productized solutions (p. 2). | Document our practice as a client reference. |
| **Run cost becomes a managed line item.** Agent consumption scales with usage, not seats. | Cost tracked per agent and per outcome from day one. |
| **Third-party agents will operate inside our walls.** Vendor and partner agents will talk to ours. | Review vendor agents against the Registry Model before purchase. |

---

Full sources: [view sources](LINK-SOURCES). Page references are to *CIO 2028* (2026).
