<div align="center">

# Kay Kwon

### Founder, IREO Trading

I build AI operations systems and growth software for food and beverage businesses.

`Multi-agent orchestration` | `Serverless edge infrastructure` | `F&B growth SaaS`

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![LLM tooling](https://img.shields.io/badge/LLM%20tooling-1F2937?style=flat-square&logo=openai&logoColor=white)

</div>

---

## About

Sixteen years in food, retail and distribution operations showed me where the work actually leaks: quotes that go unanswered, follow-up that depends on memory, review replies written at midnight, replenishment decided by gut, and reporting nobody has time to build. I now build the systems that absorb that work.

IREO Trading is a small product studio built the same way. I set the architecture, write the code alongside an AI engineering team of specialist agents, and ship narrow products that pay for themselves inside the first month of use. The interesting engineering problem is not the model call. It is everything around it: scheduling, state, approval, cost, and the audit trail that makes an automated decision defensible.

## What I am building

| Product | What it does | Stage | Core stack |
| --- | --- | --- | --- |
| **AI Automation OS** | Multi-agent operations platform: a deterministic scheduler dispatches typed task contracts to specialist agents (research, build, QA, content, ops), with approval gates, budget ceilings and a full task ledger. | Private, running in daily production | TypeScript, Cloudflare Workers, Durable state, event queue, SQL state store |
| **F&B Growth SaaS** | Revenue workspace for independent restaurants: reputation management, AI-drafted review replies, one-page revenue diagnostics, and retention campaigns priced for single-store operators. | Private beta | React, serverless API, PostgreSQL, LLM tooling |
| **Commerce Content Engine** | Generates, localizes and schedules short-form content and product pages for Korean consumer goods sold into US marketplaces. | Internal tooling | Python, TypeScript, image pipelines, queue workers |
| **Static storefront demo** | One-page, zero-JavaScript product catalogue for a niche retail channel, served from GitHub Pages. | Public demo | HTML, CSS, GitHub Pages |

## Featured projects

Two of these are public and readable without a build step:

- **[ai-ops-blueprint](https://github.com/azteccu/ai-ops-blueprint)** - the architecture note behind the AI Automation OS: scheduling, task contracts, approval gates, state and failure handling, drawn as three Mermaid diagrams, with a static operator console preview that opens offline.
- **[fnb-margin-toolkit](https://github.com/azteccu/fnb-margin-toolkit)** - a zero dependency Node.js library and CLI that puts food cost, delivery platform commission, payment fees, VAT and break-even units on one line, so a single store operator can price a menu without a spreadsheet.

Both are MIT licensed and contain no credentials, customer data or production hostnames.

## How the systems are shaped

```mermaid
flowchart TB
    UI["Operator console"] --> API["Edge API"]
    SCH["Scheduler engine"] --> ORC["Orchestrator"]
    API --> ORC
    ORC --> Q["Event queue"]
    ORC --> GATE["Human approval gate"]
    Q --> WK["Specialist agents and workers"]
    WK --> VER["Verifier"]
    VER --> ST["State ledger"]
    GATE -.->|"decision"| UI
```

**Architecture highlights**

- **Deterministic scheduling over polling.** A scheduler engine owns every recurring job as an explicit slot with an idempotency key, so a retry never double-publishes or double-charges.
- **Typed task contracts.** Every unit of work carries its goal, inputs, acceptance checks, deadline and budget. An agent that cannot meet the contract fails loudly instead of returning plausible text.
- **Human approval as a first-class state.** Anything that reaches another person in the owner's name, or spends money, parks in a gate and waits. Automation moves fast only where the consequences are reversible.
- **Queue and worker isolation.** Long jobs leave the request path immediately; workers are stateless and every side effect is recorded before it is acknowledged.
- **Cost and rate ceilings per run.** Token, request and spend budgets are attached to the contract, not to the agent, so one runaway loop cannot exhaust the month.
- **Everything readable offline.** Dashboards and reports are static HTML and CSS with no external fonts, CDNs or trackers, so an audit copy opens on a plane and on an air-gapped laptop.

## Engineering principles

1. Ship the smallest version that produces a number the owner can act on.
2. A generated artifact is a draft until a check proves it; text that looks right is not evidence.
3. Keep the audit trail first. If a decision cannot be replayed from the ledger, it did not happen.
4. Separate reading from writing. Agents that analyze never hold write credentials.
5. Design for the operator's ten seconds: one screen, current state, next action.
6. Prefer boring infrastructure with clear failure modes over clever infrastructure with interesting ones.

## Currently

- Hardening the scheduler and task-contract layer of the AI Automation OS for multi-tenant use.
- Productizing the F&B growth workspace beyond the beta cohort.
- Writing the public architecture notes and offline dashboard preview that ship with this profile.

## Elsewhere

- Business inquiries: [kay@ireo.kr](mailto:kay@ireo.kr)
- Seoul, South Korea (KST)

---

<sub>English is the working language for this profile. A longer architecture write-up, Mermaid diagrams and a static operations dashboard preview are packaged separately as the IREO Ops Blueprint.</sub>
