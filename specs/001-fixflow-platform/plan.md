# Implementation Plan: FixFlow AI

**Branch**: `001-fixflow-platform` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-fixflow-platform/spec.md`
**Note**: This is the skeleton produced to seed `/speckit.plan`. The Technical Context
and Project Structure are filled from `05-system-architecture.md` and `AGENTS.md`. The
Constitution Check gates reference `constitution.md`. Concrete performance goals,
scale assumptions, and the open questions from `spec.md` are marked
`[NEEDS CLARIFICATION]` and must be resolved before Phase 0 research completes.

## Summary

FixFlow AI is a modular monolith: a FastAPI backend with domain/application services
that own all mutations, a Next.js App Router frontend, and a LangGraph agentic layer
that orchestrates typed, permission-checked, tenant-scoped tools against those
services. Background work runs on durable workers with a transactional outbox, a
scheduler, and notification/document/agent workers. PostgreSQL is the durable record
for transactional data and full-text search; pgvector is introduced when justified;
object storage and external providers sit behind adapters. The whole system is
multi-tenant from day one, with tenant isolation enforced at the data-access layer.

The plan is deliberately conservative: no microservices, no Kafka, no separate vector
DB, no generic workflow engine, no customer-facing visual workflow builder. Customers
configure supported policies; FixFlow owns LangGraph orchestration.

## Technical Context

**Language/Version**: Python 3.11+ (backend), TypeScript / Node.js 20 LTS (frontend).

**Primary Dependencies**:
- Backend: FastAPI, Pydantic, the chosen ORM/persistence layer, LangGraph, model/
  provider adapters.
- Frontend: Next.js App Router, Tailwind CSS, shadcn/ui, Lucide React, Axios, Zod,
  Zustand, TanStack Query, TanStack Table.
- Background: durable queue, worker processes, scheduler, transactional outbox
  dispatcher. Redis may support broker/cache/coordination but is not the sole durable
  record.
- Storage/retrieval: PostgreSQL (transactional + full-text), pgvector when justified,
  object storage, retrieval adapters.

**Storage**: PostgreSQL as the durable system of record; object storage for files
behind an adapter; retrieval behind an adapter; Redis optionally for broker/cache/
coordination only.

**Testing**:
- Backend: pytest, HTTPX test client, coverage; real test PostgreSQL; deterministic
  fake models/tools for agent suites.
- Frontend: Vitest/Jest, React Testing Library, Playwright; component and E2E.
- Static: Ruff, mypy/pyright where adopted, ESLint, TypeScript strict.
- API: OpenAPI contract checks. Security: dependency, secret, SAST, authorization
  tests.
- TDD: spec-kit-tdd loop (`/speckit.tdd.plan`, `/speckit.tdd.run`,
  `/speckit.tdd.verify`) with `tdd/test-list.md`, `tdd/cycle-log.md`,
  `tdd/verification.md`.
- Pinned versions per the actual project lockfiles when they exist.

**Target Platform**: server-side Linux deployment for API and workers; any modern
browser for the web frontend (public surface and internal console). Mobile-responsive
web, not native.

**Project Type**: web-service (API + workers) with a web-app frontend.

**Performance Goals**: [NEEDS CLARIFICATION — OQ-004] Concrete p95 latency targets
per capability and agent step/time budgets to be set before Phase 0 research
completes. Provisional targets to validate: issue list query p95 < 300ms; issue
detail load p95 < 250ms; agent run step budget and timeout per the autonomy policy;
public report submission p95 < 60s including attachment upload (per SC-001).

**Constraints**:
- Multi-tenant isolation enforced server-side at the data-access layer (Constitution
  Article IV).
- Core intake and management work with all LLM providers unavailable (Constitution
  Article VI; INT-012; AGT-010).
- Agent failure must not corrupt issue state (AGT-010).
- WCAG 2.1 AA on both surfaces; higher standard on the public report surface
  (`design.md`).
- No customer-facing visual workflow builder; customers configure supported policies.

**Scale/Scope**: [NEEDS CLARIFICATION] Provisional scale to validate before Phase 0:
tens of tenant organizations at launch, growing to hundreds; thousands of issues per
tenant per year; concurrent operator count in the low hundreds per tenant. Agent runs:
durable and resumable, with bounded concurrency per tenant. Confirm against actual
tenant projections.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

The gates below reference `constitution.md`. Each must pass or be recorded in
Complexity Tracking with justification.

### Article I — Specification as source of truth
- [ ] Every behavior in this plan traces to a requirement ID or acceptance criterion
      in `spec.md`.
- [ ] No behavior is invented that is not in `spec.md` or a per-feature spec.

### Article II — Domain services own mutations
- [ ] Every mutation passes through a backend domain/application service.
- [ ] No tool, agent, integration, or the Next.js BFF writes to the DB directly or
      issues arbitrary SQL/HTTP/shell.

### Article III — Test-first imperative
- [ ] The TDD loop (`/speckit.tdd.plan` → `/speckit.tdd.run` → `/speckit.tdd.verify`)
      is the implementation path for domain logic, policies, state transitions,
      authorization, and agent tool contracts.
- [ ] Core CI does not depend on live model output.

### Article IV — Tenant isolation is absolute
- [ ] Every read/write path is scoped to exactly one tenant at the data-access layer.
- [ ] Service and integration suites include explicit tenant-mismatch cases for every
      read and write path.

### Article V — Untrusted content stays untrusted
- [ ] Reporter input, attachments, retrieved documents, model output, integration
      payloads, and webhook bodies are parsed with strict schemas and kept separate
      from trusted fields.
- [ ] Material findings cite sources or are labeled hypotheses.

### Article VI — The core works without the model
- [ ] Core intake, management, investigation, plans, work orders, communications,
      knowledge, policies, scheduling, verification, analytics, and billing function
      with all LLM providers unavailable.
- [ ] Agent failure suites cover provider down, invalid output, tool validation error,
      permission denial, approval rejection/expiry, domain conflict, unavailable
      resource, budget exhaustion, graph failure.

### Article VII — Simplicity and minimal structure
- [ ] Modular monolith with separately runnable API and worker processes. No
      microservices.
- [ ] No separate vector DB until justified; PostgreSQL full-text and pgvector first.
- [ ] No Kafka without demonstrated need; transactional outbox and durable job records
      default.
- [ ] No generic workflow engine; no customer-facing visual workflow builder.

### Article VIII — Framework trust and anti-abstraction
- [ ] FastAPI, Pydantic, the ORM, LangGraph, Next.js App Router, TanStack Query/Table,
      Zustand, Zod, shadcn/ui used directly and idiomatically.
- [ ] One canonical model per domain concept; no parallel "agent" and "API"
      representations.
- [ ] External providers behind adapters; own frameworks not wrapped.

### Article IX — Integration-first testing
- [ ] Real test PostgreSQL for persistence and tenant-isolation behavior.
- [ ] Contract tests mandatory before implementation of any API surface.
- [ ] Deterministic fake models/tools for agent suites; curated evaluations for model
      quality.

## Project Structure

### Documentation (this feature)

```text
specs/001-fixflow-platform/
├── spec.md                 # Feature specification (source of WHAT/WHY)
├── design.md               # UI and visual design system (read before UI work)
├── constitution.md         # Foundational principles (this plan's gates)
├── plan.md                 # This file
├── tasks.md                # Task list, reordered by /speckit.tdd.plan
├── research.md             # Phase 0 output (adapter comparisons, eval datasets)
├── data-model.md           # Phase 1 output (entities, relationships, migrations)
├── quickstart.md           # Phase 1 output (key validation scenarios)
├── contracts/              # Phase 1 output (OpenAPI, events, tool schemas)
└── tdd/
    ├── test-list.md        # Behaviors, traces, states (spec-kit-tdd)
    ├── cycle-log.md        # Append-only red/green/refactor evidence
    └── verification.md     # Audit report from /speckit.tdd.verify
```

### Source Code (repository root) — Web application structure

```text
backend/
├── src/
│   ├── identity/            # users, sessions, memberships, roles, permissions
│   ├── organizations/       # tenants, settings, branding
│   ├── teams/               # teams, departments, locations, properties, assets
│   ├── issues/              # issue intake, management, state, timeline
│   ├── incidents/           # incident grouping, correlation suggestions
│   ├── investigations/     # investigations, findings, evidence, hypotheses
│   ├── resolution_plans/    # plan versions, approval, supersession
│   ├── work_orders/         # work orders, checklists, evidence, costs
│   ├── vendors/             # tenant-isolated vendor directory, quotations
│   ├── communications/      # internal vs. reporter-visible, notifications
│   ├── notifications/       # adapters, attempts, outcomes, quiet hours
│   ├── knowledge/           # documents, versions, access scope, search index
│   ├── policies/            # SLA, escalation, approval, autonomy, verification,
│   │                        # assignment, notification; versioned, audited
│   ├── approvals/           # approval requests, payload binding, expiry
│   ├── scheduling/          # durable, idempotent, timezone-aware jobs
│   ├── agent_operations/    # runs, steps, checkpoints, budgets, usage
│   ├── analytics/           # metrics, formulas, exports, scheduled reports
│   ├── integrations/        # versioned public API, OAuth, webhooks
│   ├── billing/             # subscription, usage metering, invoices, entitlements
│   └── audit/               # org/membership/policy/agent/tool/approval/billing
├── agents/                  # LangGraph coordinator, graphs, nodes, tools, prompts,
│                            # memory, checkpoints, observability, evaluators
├── workers/                 # queue consumers, scheduler, outbox dispatcher,
│                            # notification/document/agent workers
├── adapters/                # llm, email, object storage, billing provider,
│                            # retrieval
└── tests/
    ├── contract/
    ├── integration/
    ├── agent/
    └── unit/

frontend/
├── src/
│   ├── app/                 # Next.js App Router (public surface + internal console)
│   ├── components/          # shadcn/ui-based components, FixFlow patterns
│   ├── features/            # issue, incident, investigation, plan, work_order,
│   │                        # approval, agent_run, knowledge, admin, analytics
│   ├── lib/                 # axios client, zod schemas, query hooks
│   └── state/               # zustand ephemeral client state
└── tests/
    ├── component/
    └── e2e/
```

**Structure Decision**: web-application structure (backend + frontend) because the
product is a web service with a web frontend, per `05-system-architecture.md`. The
backend modules map one-to-one to the module list in the architecture decision;
each module owns its domain logic and public application interfaces and does not
reach into another module's private internals. The `agents/` package mirrors the
agentic-system specification (`06-agentic-system.md`): coordinator, graphs, nodes,
tools, policies, prompts, memory, checkpoints, observability, evaluators.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified.** Empty at
> skeleton time; entries are added when a gate cannot pass and the simpler alternative
> is rejected for a documented reason.

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --- | --- | --- |
| _None at skeleton time._ | _—_ | _—_ |

## Open questions to resolve before Phase 0

These are carried forward from `spec.md` (Open Questions) and the Technical Context
`[NEEDS CLARIFICATION]` markers. Each blocks a Phase 0 research output.

- **OQ-001**: Is SSO/SAML/OIDC federation a launch requirement? (Affects identity
  module scope.)
- **OQ-002**: Is an offline-capable field-worker surface required, or is
  mobile-responsive web sufficient? (Affects frontend scope and `design.md` surface
  inventory.)
- **OQ-003**: Minimum platform audit retention period and per-tenant maximum?
  (Affects audit module and storage planning.)
- **OQ-004**: Concrete p95 latency targets per capability and agent step/time budgets.
  (Affects Performance Goals and agent run budgets.)
- **OQ-005**: How is the time-to-resolution baseline measured per tenant at
  onboarding? (Affects analytics onboarding.)
- **OQ-006**: Which notification channels beyond email and webhook are required for
  v1? (Affects notification adapter scope.)

## Phase plan (placeholder for `/speckit.tasks`)

The task breakdown is generated into `tasks.md` by `/speckit.tasks` (and reordered by
`/speckit.tdd.plan`). The intended phase shape, carried from `spec.md` user stories
and the architecture, is:

1. **Setup** — repository, tooling, CI, lockfiles.
2. **Foundational (blocking)** — identity, organizations, memberships, permissions,
   tenant isolation at the data-access layer, transactional outbox, durable jobs,
   audit, the adapter boundaries (llm, email, object storage, billing), and the
   LangGraph coordinator skeleton with durable checkpoints.
3. **User Story 1 (P1)** — intake, issue creation, public report surface.
4. **User Story 2 (P1)** — issue management, incidents, scheduling.
5. **User Story 3 (P1)** — investigations, resolution plans, agent run, work orders,
   knowledge.
6. **User Story 4 (P2)** — approvals, autonomy policy enforcement.
7. **User Story 5 (P2)** — org/membership admin, policy admin, vendors, billing.
8. **User Story 6 (P3)** — audit, analytics, exports.
9. **User Story 7 (P3)** — public incident updates.
10. **Polish & cross-cutting** — accessibility pass against `design.md`, performance
    against the resolved Performance Goals, security hardening, observability review,
    quickstart validation.

Foundational is critical: no user-story work begins until tenant isolation, the
outbox, durable jobs, the adapter boundaries, and the coordinator skeleton are in
place and tested, because every story depends on them.
