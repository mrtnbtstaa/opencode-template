# FixFlow AI Constitution

**Version**: 1.0.0 | **Ratified**: 2026-12-03 | **Last Amended**: 2026-12-03

This constitution is the architectural DNA of FixFlow AI. Every specification, plan,
task, and line of generated code is evaluated against the articles below. Principles
are immutable; their application evolves only through the amendment process in
Governance. Coding agents MUST read this file before implementation and report which
articles a change touches.

The structure follows Spec Kit's nine-article model. Articles I, II, III, VII, VIII,
and IX are fixed Spec Kit articles adapted to FixFlow. Articles IV, V, and VI are
project-defined, as Spec Kit prescribes, and encode the non-negotiable standards that
make FixFlow safe to run an agentic system on top of.

## Core Principles

### Article I — Specification as Source of Truth

Specifications are the primary artifact; code is their expression. The FixFlow spec
set (`spec.md`, `plan.md`, `tasks.md`, `design.md`, `constitution.md`, and the
per-feature specs under `specs/`) is the authoritative description of product
behavior. Code serves the specification, not the reverse.

Maintaining FixFlow means evolving specifications first, then regenerating affected
plans, tasks, and code. A pull request that changes behavior without changing the
relevant spec is incomplete. A spec change that changes contracts, schemas,
permissions, or payloads MUST record the reason, affected requirement IDs, and
migration impact per the SDD change-management process in `12-sdd-process.md`.

### Article II — Domain Services Own Mutations

All business state mutations pass through backend domain and application services.
LLM agents, tools, integrations, and the Next.js BFF never write to the database
directly, never issue arbitrary SQL, never touch the filesystem or shell, and never
make unrestricted HTTP calls. Agents orchestrate capability; they do not own data and
do not have unrestricted authority.

This is the load-bearing boundary that makes the rest of the agentic system safe. It
is non-negotiable. A tool that bypasses a domain service is a defect, regardless of
how convenient it appears.

### Article III — Test-First Imperative

All implementation MUST follow strict Test-Driven Development for domain logic,
policies, state transitions, authorization, and agent tool contracts. No
implementation code shall be written before:

1. A failing test is written for the behavior.
2. The test is confirmed to FAIL for the right reason (Red phase), with the failure
   output recorded.
3. The smallest correct implementation makes it pass (Green phase).
4. The code is refactored on green, with the suite staying green.

Tests are never weakened to reach green: no loosened assertion, widened tolerance,
skip, narrowed filter, or lowered threshold. When code and test disagree, `spec.md`
decides which is wrong. This is enforced by the spec-kit-tdd loop
(`/speckit.tdd.plan`, `/speckit.tdd.run`, `/speckit.tdd.verify`) and the TDD
strategy in `11-testing-strategy.md`.

Core CI MUST NOT depend on nondeterministic live model output. Agent quality is
measured with curated evaluation datasets; deterministic security and business tests
remain authoritative.

### Article IV — Tenant Isolation Is Absolute (project-defined)

FixFlow is multi-tenant SaaS. Every record, file, search result, cache entry,
background job, agent run, knowledge document, and analytics query is scoped to
exactly one tenant organization, enforced server-side at the data-access layer, not
at the API edge. A query that can cross tenant boundaries by construction is a
critical defect.

Tenant isolation is tested as a first-class behavior: service and integration suites
include explicit tenant-mismatch cases for every read and write path. Identity,
memberships, permissions, and policies are tested together because isolation that
depends on a correct join is isolation that breaks silently.

### Article V — Untrusted Content Stays Untrusted (project-defined)

All content that originates outside the trusted backend — reporter input, uploaded
attachments, retrieved knowledge documents, model output, integration payloads, and
webhook bodies — is untrusted until validated. Untrusted content is parsed with
strict schemas, kept separate from trusted fields, and never executed as
instructions.

Specifically: model output is data, not authority. Retrieved documents are data fed
to a model, not instructions the model follows. Extracted attachment content is
quarantined until validated. Reporter content is preserved separately from
AI-enriched fields so the original report cannot be silently rewritten. Material
findings cite evidence or remain labeled hypotheses.

### Article VI — The Core Works Without the Model (project-defined)

The core application — issue intake, issue management, incident management,
investigations, resolution plans, work orders, communications, knowledge, policies,
scheduling, verification, analytics, and billing — functions correctly when every
LLM provider is unavailable. Agent features degrade gracefully; they do not corrupt
issue state on failure, and they do not block core intake when down.

This is tested explicitly: agent suites cover provider/network failure, invalid model
output, tool validation errors, permission denial, approval rejection and expiry,
domain conflict, unavailable resource, budget exhaustion, and graph failure. Agent
failure MUST NOT corrupt issue state. LLM alone cannot verify resolution.

### Article VII — Simplicity and Minimal Structure

Start with the smallest correct structure and add complexity only when proven
necessary.

- FixFlow is a **modular monolith** with separately runnable API and worker
  processes. Do not start with microservices.
- A separate vector database is not introduced until justified; PostgreSQL full-text
  search and pgvector cover retrieval until they demonstrably cannot.
- Kafka (or equivalent) is not introduced without a demonstrated need; the
  transactional outbox and durable job records are the default.
- No generic workflow engine. No customer-facing visual workflow builder. Customers
  configure supported policies; FixFlow owns LangGraph orchestration.
- No speculative abstraction layers. Reuse existing modules and code before
  introducing new ones.

Additional services, databases, or abstraction layers require documented
justification recorded in the plan's Complexity Tracking table.

### Article VIII — Framework Trust and Anti-Abstraction

Use framework features directly rather than wrapping them in speculative layers.

- Use FastAPI, Pydantic, the chosen ORM, LangGraph, Next.js App Router, TanStack
  Query/Table, Zustand, Zod, and shadcn/ui directly and idiomatically.
- A single canonical model represents each domain concept. Do not maintain parallel
  representations "for the agent" and "for the API".
- Domain modules own their logic and public application interfaces. Do not reach into
  another module's private internals.
- Wrap external providers (LLM, email, object storage, billing) behind adapters, but
  do not wrap the application's own frameworks.

### Article IX — Integration-First Testing

Tests MUST use realistic environments.

- Prefer a real test PostgreSQL over mocks for persistence and tenant-isolation
  behavior.
- Prefer real service instances (object storage adapters, retrieval adapters) over
  stubs where the contract is non-trivial.
- Contract tests are mandatory before implementation of any API surface.
- Agent tests use deterministic fake models and tools for routing, pause/resume,
  approval interrupts, retries, budgets, malformed output, permission denial, and
  restart recovery.
- E2E covers onboarding, issue submission, investigation review, plan approval, work
  execution, verification/closure, failed verification/reopen, and tenant isolation.

## Governance

### Amendment Process

Modifications to this constitution require:

1. Explicit documentation of the rationale for the change, including which spec,
   plan, or code is affected.
2. Review and approval by project maintainers.
3. Backwards compatibility assessment: existing tests, tenant-isolation guarantees,
   and the core-works-without-model guarantee MUST remain valid.
4. A dated amendment entry below.

### Amendment History

| Date | Version | Change | Rationale |
| --- | --- | --- | --- |
| 2026-12-03 | 1.0.0 | Initial ratification | Establish FixFlow architectural DNA aligned with `02-product-requirements.md`, `05-system-architecture.md`, `06-agentic-system.md`, `11-testing-strategy.md`, `12-sdd-process.md`, and `AGENTS.md`. |

### Scope of Enforcement

This constitution is evaluated by the SDD review step (`12-sdd-process.md` workflow
step C) and by `/speckit.analyze` where Spec Kit is installed. The plan.md
Constitution Check gate MUST pass before Phase 0 research and be re-checked after
Phase 1 design. A violation that cannot be resolved is recorded in the plan's
Complexity Tracking table with the simpler alternative that was rejected and why.

### Relationship to Other Documents

- `spec.md` — product feature specification; the WHAT and WHY.
- `plan.md` — implementation plan; the HOW, constrained by this constitution.
- `tasks.md` — executable task list derived from the plan.
- `design.md` — UI and visual design system; read before any frontend UI work.
- `constitution.md` (this file) — the non-negotiable principles all of the above obey.
