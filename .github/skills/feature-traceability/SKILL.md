---
name: feature-traceability
description: Maintain an auditable, risk-proportional chain from approved product requirements through architecture, implementation, developer tests, and independent QA evidence.
---

# Feature Traceability

Use for user-visible feature work and changes to existing behavior. Keep the chain explicit:

**approved requirement → reviewed architecture decision → owned implementation task → developer test/evidence → independent QA test/evidence → readiness recommendation**

## Record the chain

1. **Requirement — Product Manager.** Draft a versioned product spec and recommendation. Give every user-visible requirement a stable `REQ-###` ID, observable acceptance criteria, and an explicit approver (`user/founder` or a named delegated owner). The user/founder explicitly approves the problem, priority, and acceptance before the requirement is treated as approved. A recommendation, silence, or unstated assumption is not approval. If no Product Manager is available, the coordinator captures the request in this same form and obtains explicit approval.
2. **Architecture — Lead.** For relevant technical decisions, create `ADR-###` records linked to affected REQ IDs. Record interfaces, constraints that can be tested, tradeoffs, and Lead review/approval. Product approval does not imply architecture approval. Reuse applicable decisions rather than creating duplicate records.
3. **Implementation — accountable specialist.** Create `TASK-###` items owned by named implementation specialists, each mapped to REQ and relevant ADR IDs. Record implementation outcome and code/PR references. Dev owns product fixes.
4. **Developer verification — Developer Test.** Assign developer test IDs (for example `DEVTEST-###`) and link each test/result to TASK and REQ IDs. Record expected and actual results, evidence, exact build/commit, and test environment. Missing or non-reproducible evidence is a gap, not a pass.
5. **Independent QA — QA squad.** Handoff the approved spec/version and REQ IDs, relevant ADRs and testable constraints, exact build/commit, developer-test evidence, environment/test-data/setup instructions, and known limitations/exclusions. Niobe maps each REQ to QA test IDs and expected results. Tank implements or updates tests; Trinity supplies shared framework changes as routed; Neo executes tests and Mouse performs applicable exploratory testing; Link classifies failures; Oracle independently reviews QA test quality; Morpheus assesses test strategy and the QA quality gate. QA reports the traceability matrix, results/evidence, uncovered items, defects/risks, and a readiness recommendation.

QA does not implement product fixes, redefine product acceptance, or claim product-architecture conformance unless a concrete, testable architecture constraint is included in its scope. Dev owns fixes. QA readiness is an independent assessment, advisory or required according to policy, never a silent pass. The user/founder or named product/release owner retains final shipping and exception authority. DevOps may prepare or promote only within authorized boundaries; there is no implied production authority.

## Status and evidence

- **Draft:** proposed; approval outstanding.
- **Approved:** approver, approval, and version are recorded; eligible for implementation.
- **In progress:** mapped implementation or verification is underway.
- **Evidence pending:** expected verification evidence is absent or incomplete; not a pass.
- **Passed / Failed:** a named test has reproducible evidence for the recorded build/commit and environment; failure includes observed result and defect or classification reference.
- **Blocked:** a named dependency, ambiguity, or risk prevents progress; record owner and next action.
- **Superseded / Stale:** replaced by a version/change; prior affected evidence is not current.

Use a compact matrix with at least `REQ`, approved criteria/version and approver, `ADR`, `TASK`/owner/code ref, developer test/result/build/environment, QA test/expected and actual result/evidence, status, and gaps. Link to evidence rather than copying large logs, but ensure each reference is accessible and identifies the exact run.

## Change control and proportionality

When acceptance criteria change, version the spec and record who approved the change; remap affected tasks/tests. When architecture or constraints change, version or supersede the ADR and record Lead review. Mark affected earlier passes/evidence stale and rerun the impacted developer and QA tests before claiming current readiness. Unaffected evidence may remain valid only when its scope and build/decision dependencies are demonstrably unchanged.

Scale documentation and test depth to risk. A small, low-risk change may use a concise REQ/task/test matrix and an existing ADR; do not create an ADR when no architecture decision changes. For internal maintenance that cannot change user-observable behavior, a task and proportionate developer evidence may suffice without a new REQ. Do not waive explicit product approval, trace links, exact-build evidence, or independent QA scope when user-visible behavior, data, security, or material risk changes.
