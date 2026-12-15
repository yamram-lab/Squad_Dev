# Squad Decisions

## Active Decisions

- Initial development squad established for Yossi_Amram on 2026-12-13T23:54:51.682+02:00.
- QA remains independent; Dev owns implementation and developer tests; DevOps requires explicit approval for live deployment.
- Added Product Manager, AI Engineer, UX Designer, and Data Evaluation specialists.
- Product Manager advises/drafts; the user/founder retains final product direction, priority, and acceptance unless explicitly delegated.
- Feature delivery proceeds: user/founder approval → Product Manager spec → Lead decomposition → specialist implementation → Developer Test → DevOps staging/release artifacts → independent QA validation → authorized owner shipment decision.
- Feature work must maintain risk-proportional traceability: approved/versioned REQ and acceptance criteria → Lead-reviewed ADRs and testable constraints → owned TASKs and code/PR refs → Developer Test IDs/results on an exact build and environment → independent QA test IDs/results/evidence and readiness recommendation. The user/founder or explicitly delegated product/release owner approves product scope and shipping; QA does not implement fixes or silently pass missing evidence. Follow the shared `feature-traceability` skill.

## Governance

- All meaningful changes require team consensus where applicable.
- Durable direction belongs in this file; specialist histories remain append-only operational context.
