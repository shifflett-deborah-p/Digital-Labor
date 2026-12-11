# Enterprise Agent Registry: Registration Scope and Triggers

**Status:** Draft v0.4 for discussion · **Author:** Deborah S. Shifflett · **Date:** December 2026
**Classification:** Booz Allen Hamilton Internal
**Companion documents:** Enterprise Agent Registry and Execution Model [repository link] · *From North Star to Operating Rhythm: Making CIO 2028 Executable* [repository link]

---

## 1. Purpose

AI agents are spreading fast across the enterprise. Many of them are personal assistants that people build for their own work. Others act inside business systems, serve whole teams, or handle client data. Registering every agent would bury the Registry in noise and slow people down. Registering too few would leave the firm unable to answer basic questions: what agents do we run, who owns them, and what can they touch?

This document sets out which agents belong in the Enterprise Agent Registry and how much registration each needs. It is a fast screen: an agent's final controls and approval path come from its risk tier and autonomy level, as defined in the Registry Model's Risk and Decision Authority section. It is meant to be simple enough for any employee to apply in under a minute.

## 2. Guiding principle

> **Scope by capability, not by builder.** Personal assistants inside approved platforms are covered by platform inventory. An agent "graduates" to the Registry when it acts on its own, serves others, holds its own access, or touches sensitive data.

Who built an agent, and which tool it was built in, do not decide whether it is registered. What the agent can do, and who depends on it, decide that.

**Rule of thumb:** *If it can act when you're not watching, act for someone other than you, or touch data you wouldn't share firm-wide, register it.*

## 3. Key terms

| Term | Meaning in this document |
|---|---|
| **Agent** | Software that uses AI to pursue a goal by planning and carrying out steps: calling tools, reading or writing data, or working with other agents. It has some degree of independence. |
| **Personal assistant** | An agent one person uses for their own work, starts themselves, and whose output they review before anyone relies on it. Personal assistants are not registered individually. |
| **Personal-scope action** | An action an agent takes only on its owner's own items (their own inbox, calendar, files or tasks), using only the owner's own permissions, that the owner can easily reverse. Examples: filing or flagging the owner's email, sorting their files, adding holds to their own calendar. Personal-scope actions do not by themselves make an agent A3 (Constrained). |
| **Approved platform** | An enterprise-sanctioned AI platform whose agents can be inventoried automatically. *[List to be confirmed, e.g., the firm's enterprise copilot and approved agent-building environments.]* |
| **Registry** | The Enterprise Agent Registry: the system of record for digital labor, kept as a new class of configuration item within the existing Asset & CMDB process. |
| **Risk tier** | Tier 1 Low to Tier 4 Critical. Describes the consequence if the agent is wrong (Registry Model). |
| **Autonomy level** | A1 Suggest, A2 Approval, A3 Constrained, A4 Autonomous. Describes operational freedom (Registry Model). The stricter of risk tier and autonomy level governs. |
| **Owner** | The named person accountable for an agent's purpose, access, behavior and retirement. |
| **Sensitive data** | Client data, controlled unclassified information (CUI), personal information, financial data, or any data above *[firm data-classification threshold, to be confirmed]*. |

## 4. Registration triggers

An agent must be registered if **any** of the following is true. Each trigger also points to the registration level it requires (see Section 5).

| # | Trigger | Ask yourself | Examples | Level |
|---|---|---|---|---|
| T1 | **It runs without you** | Does it run on a schedule, react to events, or keep working in the background? | A daily digest agent; an agent that watches a mailbox and flags messages | 2 (3 if it also acts without per-action approval or in shared systems) |
| T2 | **It serves other people** | Do colleagues use it, or rely on what it produces? | A team Q&A agent; an agent that drafts the weekly status report for a program | 2 (3 if client-facing or external) |
| T3 | **It acts, not just assists** | Does it send, write, approve, update records or change settings, rather than give you a draft? | Auto-filing your own email; updating shared tickets; sending email to others; changing configurations | 2 for personal-scope actions, with or without per-action approval; 3 for actions beyond your own items (shared systems, systems of record, messages to others) taken without per-action approval (A3–A4) |
| T4 | **It has its own access** | Does it use a service account, a stored token, or a connector beyond the platform defaults? | An agent connected to a project database through an API key | 2 for non-sensitive internal sources; 3 for its own identity or service account |
| T5 | **It touches sensitive data** | Can it read or write client, CUI, personal or financial data? | An agent that summarizes client deliverables or HR records | 3 |
| T6 | **It is chained to other agents or tools** | Does it hand work to, or take work from, other agents as part of a workflow? | An intake agent that triggers a provisioning agent | 3 (assess the whole workflow, not just this agent) |
| T7 | **People make consequential decisions on its output** | Do decisions about people, money, security, clients or delivery rest on what it produces? | An agent that scores vendor proposals or flags security incidents | 3 |

When more than one trigger applies, **the highest level wins.** The triggers screen for registration; once registered, the agent's risk tier and autonomy level set its controls, and the stricter of the two governs.

## 5. Three levels of registration

| | **Level 1: Covered by platform** | **Level 2: Light self-registration** | **Level 3: Full registration and review** |
|---|---|---|---|
| **Applies to** | Personal assistants that meet none of the triggers. They are left out of individual registration; the platform is registered and risk-tiered as a whole. | Agents meeting only Level 2 triggers, at risk Tier 1 (Low) and autonomy A1–A2. Agents limited to personal-scope actions stay at Level 2 even without per-action approval. | Agents meeting any Level 3 trigger, or at risk Tier 2–4, or at autonomy A3–A4 |
| **What's required** | Nothing from the individual. The platform is registered once, and its admin inventory discovers individual agents automatically. | Core fields: owner, purpose, users, data and connectors, risk tier, autonomy level (plus platform and review date, filled in automatically where possible) | The full Registry record, as set out in the Registry Model's Registry Record Design, including a safety case |
| **Approval** | None | The approved delegated path for Tier 1: business owner plus technical and cyber review. Approved patterns can clear within days. | The minimum decision authority for the agent's risk tier, per the Registry Model's Risk and Decision Authority table |
| **Related controls** | Platform-level policies | Tier 1 controls: named owner, basic safety case, approved sources, human review, logging, rapid disablement | Controls for the agent's risk tier and autonomy level, plus agent identity, workflow-level risk assessment and scorecard measures |
| **Effort for the owner** | None | Minutes | Proportionate to risk |
| **Review cadence** | Platform owner's cycle | Annual, or when the agent changes | Set at approval, at least every six months *[to be confirmed]* |

## 6. Identity requirements by level

Every agent's actions must be traceable to an accountable owner. How it gets its access depends on its level.

| Applies to | Identity requirement |
|---|---|
| **All agents** | No shared credentials (one account used by several people or agents). No stored human logins (an agent holding a person's password or a long-lived token and using it with no one present). |
| **Level 1 and Level 2** (personal assistants, personal-scope actions, risk Tier 1 at autonomy A1–A2) | Delegated access through an approved platform is acceptable: the agent acts on its owner's behalf, within the owner's permissions, with access that is scoped, logged as the agent acting for the owner, and revocable. |
| **Level 3** (risk Tier 2–4, or autonomy A3–A4) | The agent has its own distinct identity, with least-privilege access, delegated authority that never exceeds its human sponsor's, a full action log, and instant revocation. |

This aligns with the direction of NIST's National Cybersecurity Center of Excellence project on software and AI agent identity, which applies existing identity standards to agents rather than creating a separate identity stack.

## 7. Quick decision guide

Work through these questions in order and stop at the first "yes."

1. Does it touch sensitive data, use its own identity or service account, act in shared systems or systems of record, act beyond your own items without per-action human approval, face clients or outside parties, chain with other agents, or inform consequential decisions? → **Level 3**
2. Does it run without you, serve other people, take personal-scope actions on your own items, or use a connector beyond the platform defaults? → **Level 2**
3. None of the above, and it runs in an approved platform? → **Level 1**: no action needed.
4. None of the above, but it runs **outside** an approved platform? → **Level 2** at minimum, so that it is visible.

## 8. Graduation, change and retirement

- **Graduation:** when an agent gains a new capability (a new connector, more users, the ability to act, a schedule), its owner re-checks the triggers. If the level rises, the owner updates the registration before the new capability goes live.
- **Change of owner:** if the owner leaves or changes roles, a new owner must be named, or the agent is suspended.
- **Retirement:** agents that are no longer used are retired in the Registry and their access is revoked. Unused credentials are one of the largest sources of agent risk.

## 9. Worked examples

| Scenario | Triggers | Level |
|---|---|---|
| An analyst uses the enterprise copilot to draft emails and summarize documents they already have access to | None | 1 |
| The same analyst schedules the assistant to produce a Monday summary of their own inbox | T1 | 2 |
| The analyst lets the assistant file and flag their own email automatically | T1, T3 (personal scope) | 2 |
| A program manager shares a status-report agent with the program team | T2 | 2 |
| A team builds an agent that reads a client's deliverables and drafts responses | T2, T5 | 3 |
| IT operations deploys an agent that resets passwords using a service account | T3, T4 | 3 (A3 Constrained; privileged access) |
| An intake agent passes requests to a separate provisioning agent | T3, T6 | 3, assessed at the workflow level |

## 10. Roles

- **Agent owner:** applies the triggers, completes the registration, keeps it current, and retires the agent when it is no longer needed.
- **Platform owner:** keeps the platform registered, provides automated inventory of agents built on it, and enforces platform-level policies.
- **Registry (Asset & CMDB) owner:** maintains the Registry as a class of configuration item, its data quality, and its links to the identity and cost systems.
- **Governing board:** owns this scope policy, sets the approved patterns for the Tier 1 delegated path, and oversees Level 3 decisions according to the Registry Model's decision authorities.

## 11. Open questions for refinement

- Which platforms are designated "approved," and can each provide automated agent inventory?
- Which firm data-classification level marks the line for "sensitive data"?
- Is a cost threshold needed as an additional Level 3 trigger?
- How are agents embedded in third-party SaaS products, which the firm did not build, registered and owned?

---

*Change log*
- **v0.4, 10 Dec 2026:** Added Section 6, Identity requirements by level: a baseline for all agents (no shared credentials or stored human logins), delegated platform access for Levels 1–2, and a distinct agent identity for Level 3. Later sections renumbered.
- **v0.3, 10 Dec 2026:** Confirmed that personal assistants are left out of individual registration. Added the "personal-scope action" definition: agents acting only on the owner's own items, with the owner's permissions, reversibly, stay at Level 2 and are not treated as A3 on that basis. The Registry Model will be updated to match.
- **v0.2, 10 Dec 2026:** Aligned with the Enterprise Agent Registry and Execution Model: renamed Register to Registry; tied the registration levels to risk tiers (1–4) and autonomy levels (A1–A4); Level 2 approval now uses the Tier 1 delegated path; "AI governance board" is now "governing board."
- **v0.1, 10 Dec 2026:** First draft.
