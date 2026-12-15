# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Cross-domain architecture, technical direction, interface design, coordination | Lead | System decomposition, contracts, design reviews, cross-stack tradeoffs |
| Web frontend and browser UI | Frontend | Components, accessibility, state, client routing, browser integration |
| Backend services, APIs, integrations | Backend | REST/GraphQL, authentication, server logic, external integrations |
| Data models, persistence, migrations | Data | Schemas, indexes, migrations, repositories, data tooling |
| Desktop applications and platform integration | Desktop | Native APIs, installers, IPC, desktop packaging, platform services |
| iOS, Android, cross-platform mobile | Mobile | Mobile UI, device APIs, offline behavior, app packaging |
| Internal/business applications and workflows | Business Tools | Admin tools, approvals, workflow automation, business integrations |
| Python, CLI, scripts, automation | Python Automation | Python services, commands, batch jobs, developer tooling |
| Developer-owned tests and component verification | Developer Test | Unit, component, contract, integration, focused regression tests |
| Secure design, implementation guidance, remediation | Security | Threat modeling, secure code changes, vulnerability remediation, security checks |
| CI/CD, builds, environments, packaging, release automation | DevOps Release | Pipelines, reproducible builds, artifact promotion, rollback automation |
| AI and technology research, evidence-backed option comparison, skill-gap recommendations | AI & Technology Researcher | AI/LLM, agentic systems, RAG/knowledge grounding, voice/avatar tools, emerging technology |
| Product discovery, PRDs/specs, backlog priorities, business acceptance and edge cases | Product Manager | User problem synthesis, priority recommendations, product specifications, acceptance criteria, product handoffs |
| AI/LLM orchestration implementation, RAG, prompts, tools, permissions, memory and AI developer tests | AI Engineer | Agent workflows, grounding, tool/function calling, safe boundaries, model routing, latency |
| UX research synthesis, interaction flows, accessibility and chat/voice/avatar design | UX Designer | Wireframes, prototypes, interaction specifications, accessibility guidance |
| AI evaluation datasets, metrics, harnesses, synthetic data quality and model telemetry | Data Evaluation | Offline/online evals, dashboards, evidence for AI behavior |

## Dev / QA Contract

- **QA remains independent.** QA owns independent planning, execution, assessment, defect validity, and release-readiness conclusions. Dev must not reclassify QA findings or replace independent QA evidence with developer tests.
- **Dev owns implementation and fixes.** The responsible specialist implements product code or configuration and developer-test evidence; Security implements/remediates when assigned; DevOps prepares automation and release artifacts but does not grant or infer approval.
- **Traceability is required for feature changes:** approved REQ IDs and versioned acceptance criteria → Lead-approved ADR IDs and testable constraints → specialist-owned TASK IDs and code/PR refs → Developer Test IDs with exact build/commit and environment → independent QA test IDs and evidence. Use the `feature-traceability` skill.
- **Feature handoffs to QA include:** approved spec and REQ IDs/version; relevant ADRs and testable constraints; exact source/build/commit identifiers; API and data changes; environment and test-data requirements; known limitations and exclusions; developer-test IDs/results/evidence; and reproducible setup/run instructions.
- **QA returns traceable results.** QA reports the REQ-to-QA-test matrix, pass/fail evidence, defect references, affected versions/builds, reproduction steps, uncovered items, and a readiness recommendation without changing Dev-owned implementation.
- **Shipping decisions remain with the product/release owner.** Documented exceptions and releases require explicit owner approval; DevOps may prepare and promote only within authorized boundaries and never deploy live production without approval.

## Feature Delivery Flow

1. Product Manager drafts a versioned spec and recommendation; each user-visible requirement has a stable REQ ID, observable acceptance criteria, and explicit approver. The user/founder explicitly approves problem, priority, and acceptance. If no Product Manager is available, the coordinator captures the request in the same form; assumptions remain unapproved until explicitly accepted.
2. Lead records relevant Lead-reviewed/approved ADR IDs linked to REQ IDs, interfaces, constraints, and review status. Reuse an existing ADR when applicable; do not imply architecture approval from product approval.
3. Lead decomposes approved scope into specialist-owned TASK IDs linked to REQ and ADR IDs. Owners record implementation and code/PR references.
4. Developer Test links developer test IDs/results to TASK and REQ IDs and records the exact build/commit and test environment. Missing evidence is a gap, never a pass.
5. Handoff the approved spec, relevant ADRs/constraints, exact build/commit, and developer evidence to independent QA. QA maps REQ IDs to QA test IDs, expected results, observed results, and evidence; QA reports uncovered items and a readiness recommendation. Dev owns resulting fixes.
6. DevOps prepares/promotes release artifacts only within authorized boundaries. The user/founder or named product/release owner retains final shipping and exception authority; QA's readiness recommendation is independent and advisory or required by policy, never a silent pass.

QA remains independent and owns release-verification conclusions. Dev owns fixes. DevOps cannot authorize live production or shipment.

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Lead |
| `squad:{name}` | Pick up issue and complete the work | Named approved member |

## Rules

1. Route each issue to one accountable specialist based on primary ownership.
2. Lead handles architecture and cross-domain coordination, interfaces, and `squad` triage.
3. Add only bounded specialist contributors needed for concrete implementation needs.
4. Developer Test owns Dev-owned test implementation; independent QA is never treated as a Dev implementation role.
5. Security may implement or remediate security fixes, while independent QA may assess security evidence without security ownership conflicts.
6. DevOps prepares CI/CD and release automation; live deployment and shipping require explicit approval.
7. Scribe merges accepted durable decisions; Ralph monitors work; Rai and Fact Checker activate only on demand or an explicit review gate.
8. Feature handoffs must include approved REQ IDs/version, relevant ADR IDs and testable constraints, exact build/commit, API/data changes, environment/test data, known limitations, developer-test IDs/evidence, and reproducible instructions. Follow the risk-proportional `feature-traceability` skill; small changes may use concise records and existing ADRs, but never omit approval or evidence for changed user-visible behavior.

## Work Type → Agent

| Work Type | Primary | Secondary |
|-----------|---------|----------|
| Product Manager / Product Owner | Product Manager | — |
| AI / Agentic Systems Engineer | AI Engineer | — |
| UI/UX Designer | UX Designer | — |
| Data / Evaluation Engineer | Data Evaluation | — |
