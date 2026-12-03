# ShopLite Project Context Documents

This directory contains the structured project context for the **ShopLite** 4-application e-commerce platform (`demo-inventory`, `demo-api`, `demo-web`, and `demo-worker`). Files are organized by document type so both humans and AI agents can quickly locate business requirements, technical specifications, decision history, and canonical project knowledge.

---

## Folder Overview

| Folder | Purpose |
| :--- | :--- |
| [`Project Knowledge/`](./Project%20Knowledge) | Canonical, machine- and human-readable source-of-truth files (glossary, feature registry, requirements log, system map, domain rules, conventions, and repo scan state). |
| [`BRD/`](./BRD) | Business Requirements Documents defining goals, stakeholders, scope, workflows, business rules, and acceptance criteria. |
| [`Specs/`](./Specs) | Technical specifications detailing system architecture, API/integration contracts, and designs for planned/in-progress features. |
| [`Meeting Notes/`](./Meeting%20Notes) | Chronological stakeholder and engineering meeting records capturing decisions, requirement triage, and open questions. |
| [`Other/`](./Other) | Other types of documents, like supporting architecture decision records (ADRs) and high-level delivery roadmap. |

---

## File Guide

### `BRD/` — Business Requirements Documents
High-level business intent, governance, and testable acceptance criteria across all four applications.

- **`brd-01-platform-overview.md`** — Executive summary, business goals, stakeholder/persona definitions, 4-app platform scope, full requirements traceability matrix (`REQ-001`–`REQ-020`), non-functional requirements (NFRs), and out-of-scope items.
- **`brd-02-core-workflows.md`** — End-to-end cross-app workflow diagrams, business rules reference (`BR-001`–`BR-014`), and detailed user journeys with Given/When/Then acceptance criteria.

### `Specs/` — Technical Specifications
Engineering-level architecture, wire contracts, and implementation designs.

- **`spec-01-system-architecture.md`** — Application topology, runtime sequence diagrams (checkout, payment, cancellation, expiration, notifications), data ownership boundaries, CORS/security posture, timeouts/retries, timestamp handling, and environment configuration.
- **`spec-02-api-and-integrations.md`** — Global wire conventions (`camelCase`, `PascalCase` enums, VND currency), HTTP endpoint tables, request/response schemas, error envelopes, `localStorage` keys, and `outbox.jsonl` record schema.
- **`spec-03-planned-features-spec.md`** — Technical designs, proposed schemas, migration strategies, and open design questions (`OQ-1`–`OQ-6`) for `in-progress` and `planned` features (`1.4`, `4.3`, `5.2`).

### `Project Knowledge/` — Canonical Reference & Registry Files
Structured reference files that anchor terminology, feature IDs, requirements, and codebase citations across all other documents.

- **`glossary.yaml`** — Canonical domain terms, definitions, aliases, owning repos, and `path:line` codebase citations.
- **`features.yaml`** — Feature registry (`1.1`–`5.2`) grouped by domain area with status (`done`, `in-progress`, `planned`), summaries, participating repos, and source citations.
- **`requirements.yaml`** — Stakeholder requirement log (`REQ-001`–`REQ-020`) tracking origin, status (`accepted`, `needs-clarification`, `new`, `merged`, `rejected`), linked feature IDs, and implementation notes.
- **`system-map.yaml`** — Inventory of the 4 repositories and all 8 runtime integrations (HTTP/JSON, `localStorage`, JSONL outbox, and in-memory stores) with source citations.
- **`domain.md`** — Core domain model, invariants, and numbered business rules (`BR-001`–`BR-014`) grounded in codebase citations.
- **`conventions.md`** — Cross-language coding, naming, API payload, enum, and error-handling conventions across TypeScript, C#, and Python.
- **`state.yaml`** — Snapshot of the exact git commit SHA and scan timestamp for each of the 4 repositories when this context was generated.

### `Meeting Notes/` — Chronological Decision & Alignment History
Dated notes showing how requirements evolved, why items were accepted/merged/rejected, and what remains open.

- **`notes-2026-10-15-kickoff.md`** — Project kickoff, initial 4-app scope, baseline requirements (`REQ-001`–`REQ-007`), and early architectural decisions (`DEC-001`–`DEC-004`).
- **`notes-2026-10-22-requirements-workshop.md`** — Deep dive into post-checkout workflows (`REQ-008`–`REQ-013`), order lifecycle transitions, and early edge-case questions (`REQ-014`, `REQ-015`).
- **`notes-2026-11-02-scope-alignment.md`** — Formal acceptance of `REQ-006`–`REQ-010`, merging `REQ-019` into `REQ-002`, rejecting multi-currency `REQ-020`, and debating `needs-clarification` items (`REQ-014`–`REQ-016`).
- **`notes-2026-11-18-architecture-sync.md`** — Engineering sync locking inter-app contracts, error envelopes, 30-minute timestamp boundary analysis, retry/idempotency guarantees, and DB migration planning (`5.2`).
- **`notes-2026-11-28-sprint-review.md`** — End-to-end sprint demo of the 14 completed MVP features, status of `5.2`/`1.4`/`4.3`, stakeholder feedback review, and next-sprint priorities.

### `Other/` — ADRs & Roadmap
- **`adr-001-service-boundaries.md`** — Architecture Decision Record explaining the rationale and trade-offs behind splitting ShopLite into four distinct services/repositories.
- **`roadmap.md`** — High-level delivery roadmap summarizing completed MVP capabilities, active work (`5.2`), and upcoming planned work (`1.4`, `4.3`).
