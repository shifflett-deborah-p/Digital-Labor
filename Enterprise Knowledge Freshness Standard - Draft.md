# Enterprise Knowledge Freshness Standard

**Status:** Draft v0.1 for discussion · **Author:** Deborah S. Shifflett · **Date:** December 2026
**Classification:** Booz Allen Hamilton Internal
**Companion documents:** *Making CIO 2028 Executable* [repository link] · Digital Labor Scorecard [repository link] · Job Description: Agent Owner [repository link]

---

## 1. Purpose

AI agents act on whatever knowledge they are given. When a person reads an outdated procedure, they often notice something is off. An agent usually doesn't: it carries out the old procedure confidently, quickly and repeatedly. Stale knowledge becomes incorrect actions at machine speed.

CIO 2028 commits to "enterprise memory and trusted knowledge capabilities that provide AI and employees with timely, accurate, and contextual information" (p. 11). This standard sets out how knowledge sources used by agents are kept timely and accurate: who owns them, how often they are reviewed, and what happens when a review is missed.

## 2. Scope

This standard applies to any knowledge source an agent at registration Level 2 or 3 retrieves from or relies on: knowledge base articles, procedures and runbooks, policies, reference data, service catalogs, templates and FAQs. It is recommended, not required, for content used only by Level 1 personal assistants.

## 3. Principles

- **Every source has an owner.** No owner, no use by agents.
- **Review cycles match how fast the content changes.** Volatile content is reviewed often or expires on its own; stable content less often.
- **Events trigger reviews, not just the calendar.** A system change or an agent error traced to content prompts an immediate review.
- **Expired means excluded.** Content past its review date is flagged, and after a short grace period it is removed from what agents can use until it is reviewed.
- **Provenance is visible.** Agents and people can see where content came from and when it was last confirmed.

## 4. Review cycles by content type

| Content type | Examples | Review cycle | Also review when… |
|---|---|---|---|
| **Live operational information** | Known issues, outage notices, temporary workarounds | Expires automatically after *[7–14 days]* unless renewed | The issue is resolved |
| **Procedures and runbooks** | Password reset steps, access request procedures, incident playbooks | Every 6 months | The underlying system, tool or process changes |
| **Knowledge base articles** | How-to articles, troubleshooting guides, FAQs | Every 6–12 months, based on use | An agent error or user complaint is traced to the article |
| **Policies and standards** | Acceptable use, security policies, the Registry Model | Every 12 months | The policy is revised, or a regulation or contract requirement changes |
| **Reference data** | Org structure, contact lists, application inventory, service catalog | Synchronized automatically from the system of record (daily or on change) | The sync fails |
| **Project and program content** | Project plans, decisions, status reports | Expires at project close unless reclassified | The project changes scope or closes |
| **Templates and forms** | Request forms, document templates | Every 12 months | The process they support changes |

Cycles in brackets are placeholders to confirm with content owners.

## 5. Required information for each source

Each knowledge source an agent uses carries six pieces of information, ideally as fields in the knowledge platform:

| Field | Purpose |
|---|---|
| **Owner** | The person accountable for accuracy |
| **Last reviewed** | When the owner last confirmed it |
| **Next review due** | Set automatically from the content type |
| **Source of truth** | Where the authoritative version lives, if this is a copy |
| **Sensitivity** | Classification, so agents only use what they're permitted to |
| **Agents using it** | Registry IDs of the agents that rely on it, so owners know the impact of a change |

## 6. What happens when a review is missed

| Timing | Action |
|---|---|
| 30 days before due | Owner reminded |
| On the due date | Content flagged as overdue; Agent Owners of affected agents notified |
| *[14 days]* after due | Content excluded from agent use until reviewed; Agent Owners notified |
| Owner has left or changed roles | Content suspended for agent use until a new owner is named |

## 7. Unscheduled review triggers

Review a source immediately when:
- An agent error, escalation or user complaint is traced to it
- The system, process or policy it describes changes
- Two sources give conflicting answers to the same question
- An agent or supervisor flags it as possibly outdated

## 8. Roles

- **Content owner:** keeps the source accurate and reviews it on schedule.
- **Agent Owner:** confirms that every source their agent relies on has an owner and is in date; acts when a source is excluded.
- **Agent Supervisor:** flags content that seems wrong or outdated when handling exceptions.
- **Knowledge management lead:** maintains this standard, the content types and the reporting.
- **Platform team:** automates reminders, flags, exclusion and synchronization.

## 9. Measures

These feed the Digital Labor Scorecard:
- **Share of agent-used sources within their review date** (target *[95%]*)
- **Share of agent-used sources with a named, active owner** (target 100%)
- **Agent errors traced to stale or conflicting content**, per month
- **Average days overdue** for content past its review date

## 10. Automating it

Most of this standard can run without manual tracking:
- Review dates are set automatically from the content type when content is published.
- The knowledge platform sends reminders and flags overdue content.
- Overdue content is automatically excluded from the sources agents can search after the grace period.
- Reference data is synchronized from systems of record rather than copied.
- The "agents using it" field is filled in from agent retrieval logs, keyed by Registry ID.

## 11. Getting started in the pilot

1. List every knowledge source the first IT operations agents will use.
2. Assign an owner and content type to each.
3. Review anything older than its cycle before the pilot begins.
4. Turn on reminders and overdue flags; add exclusion once the process is working.
5. Track errors traced to content from day one.

## 12. Open questions

- Which knowledge platform(s) hold the content the pilots will use, and can they store these fields?
- Who is the knowledge management lead for the CIO organization?
- Should review cycles differ by the risk tier of the agents that use the content?
- How should content from outside the CIO organization (for example, HR or legal policies) be handled?

---

*Change log*
- **v0.1, 10 Dec 2026:** First draft.
