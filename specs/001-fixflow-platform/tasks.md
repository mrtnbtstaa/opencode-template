---
description: "Task list skeleton for FixFlow platform implementation, seeded from spec.md and plan.md. Reordered and made test-first by /speckit.tdd.plan."
---
# Tasks: FixFlow AI

**Input**: Design documents from `/specs/001-fixflow-platform/`
**Prerequisites**: plan.md (required), spec.md (required for user stories and acceptance criteria), design.md (required for UI work), constitution.md (required for gates), research.md, data-model.md, contracts/
**Tests**: Tests are mandatory for FixFlow (Constitution Article III; `11-testing-strategy.md`). Every behavioral task is driven test-first via the spec-kit-tdd loop. The `[TDD]` marker on a task means it is a behavior task that the loop drives red → green → refactor before `/speckit.implement` touches the rest.
**Organization**: Tasks are grouped by user story to enable independent implementation and testing. User stories map to the spec's US1–US7. Requirement IDs in brackets trace each task to `spec.md`.

## Format: `[ID] [P?] [TDD?] [Story] Description [Req IDs]`

- **[P]**: Can run in parallel (different files, no dependencies).
- **[TDD]**: A behavior task driven by the spec-kit-tdd loop. The loop writes the failing test, proves red, implements smallest green, refactors, and ticks the task. `/speckit.implement` covers only what is left.
- **[Story]**: Which user story this task belongs to (US1–US7, or FOUND for foundational, or X for cross-cutting).
- Include exact file paths in descriptions where known; otherwise name the module.

## Path Conventions

- **Web app**: `backend/src/`, `backend/agents/`, `backend/workers/`, `backend/adapters/`, `backend/tests/`, `frontend/src/`, `frontend/tests/`. See `plan.md` Project Structure.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Repository, tooling, CI, and lockfiles.

- [ ] T001 Create repository structure per `plan.md` Project Structure
- [ ] T002 [P] Initialize backend (Python 3.11+, FastAPI, Pydantic, ORM) with pinned dependencies
- [ ] T003 [P] Initialize frontend (Next.js App Router, TypeScript, Tailwind, shadcn/ui, Lucide React, Axios, Zod, Zustand, TanStack Query, TanStack Table) with pinned dependencies
- [ ] T004 [P] Configure linting and formatting (Ruff, mypy/pyright; ESLint, TypeScript strict; Prettier)
- [ ] T005 [P] Configure CI: backend pytest + HTTPX, frontend Vitest + React Testing Library + Playwright, OpenAPI checks, SAST, dependency/secret scans
- [ ] T006 [P] Configure spec-kit + spec-kit-tdd: `/speckit.tdd.setup` writes `.specify/memory/tdd-profile.md` proving each test command runs

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete and tested before ANY user story can be implemented.

**⚠️ CRITICAL**: No user-story work can begin until this phase is complete and green. This is where tenant isolation, the mutation boundary, the outbox, durable jobs, the adapter boundaries, and the coordinator skeleton are established — everything else depends on them.

- [ ] T010 [P] [FOUND] Set up PostgreSQL with migrations framework; real test PostgreSQL in CI [NFR-001]
- [ ] T011 [P] [TDD] [FOUND] Implement tenant-scoping at the data-access layer: every query and mutation is bound to a tenant context [ORG-007, NFR-001]
- [ ] T012 [TDD] [FOUND] Implement identity: users, sessions, memberships, roles, permissions [ORG-002, ORG-005, ORG-006]
- [ ] T013 [P] [TDD] [FOUND] Implement organizations: settings (name, timezone, locale, branding, notifications, operational config) [ORG-001, ORG-003]
- [ ] T014 [P] [TDD] [FOUND] Implement teams, departments, locations, properties, assets [ORG-004]
- [ ] T015 [TDD] [FOUND] Implement audit log: actor, time, before/after, reason; org and membership changes [ORG-008, NFR-004]
- [ ] T016 [P] [TDD] [FOUND] Implement transactional outbox with idempotent consumers and stable event schema (ID, tenant, schema version, occurrence time, correlation/causation IDs) [05 Reliability]
- [ ] T017 [P] [TDD] [FOUND] Implement durable job records, bounded retry/backoff, dead-letter handling, timeouts [05 Reliability, SCH-002, SCH-003]
- [ ] T018 [P] [TDD] [FOUND] Implement adapter boundaries behind interfaces: LLM provider, email, object storage, billing, retrieval [INTG-005, BIL-005, COM-003, INT-005]
- [ ] T019 [TDD] [FOUND] Implement policy engine: versioned, audited, deterministic and independently testable evaluation; reject policies exceeding platform constraints [POL-008, POL-009, POL-010]
- [ ] T020 [TDD] [FOUND] Implement LangGraph coordinator skeleton: durable checkpoints, budget/timeout/step limits, resume revalidates permissions and policy [AGT-006, AGT-007, 06 Run contract]
- [ ] T021 [TDD] [FOUND] Implement typed tool registry: stable name/version, Pydantic I/O, required permission, tenant/resource scope, risk class, approval policy, timeout/retry, idempotency, audit event, domain-service handler [06 Tool registry]
- [ ] T022 [P] [TDD] [FOUND] Implement frontend app shell: active organization context switcher, persistent left navigation, top bar, global search, `Cmd/Ctrl+K` command palette [ORG-002, design.md §4.2]
- [ ] T023 [P] [TDD] [FOUND] Implement public report-a-problem shell: narrow centered column, single primary action per screen [design.md §4.1]

**Checkpoint**: Foundation ready — tenant isolation holds, the mutation boundary is enforced, events are durable, the coordinator can run and checkpoint, and the design system shell exists. User-story implementation can now begin.

---

## Phase 3: User Story 1 — Report an issue (Priority: P1) 🎯 MVP

**Goal**: A reporter submits a structured or conversational report, gets a reference ID, and can follow permitted status updates — with the LLM provider disabled.
**Independent Test**: Submit a report with category, description, location, and one attachment; receive a reference ID; view permitted status updates — all with the LLM provider disabled.
**Requirement IDs**: INT-001–INT-012; ISS-001, ISS-002, ISS-005.

### Tests for User Story 1 (TDD-driven)

- [ ] T030 [P] [TDD] [US1] Acceptance test: signed-in member submits a structured report and gets a reference ID; `issue.created` emitted [AC-1-1, INT-001, INT-003]
- [ ] T031 [P] [TDD] [US1] Acceptance test: missing-field report triggers clarification, not discard [AC-1-2, INT-007]
- [ ] T032 [P] [TDD] [US1] Acceptance test: safety report flagged; emergency-service caveat shown [AC-1-3, INT-010]
- [ ] T033 [P] [TDD] [US1] Acceptance test: duplicate suggestion shown; report not discarded [AC-1-4, INT-011]
- [ ] T034 [P] [TDD] [US1] Acceptance test: intake succeeds with LLM provider disabled [AC-1-5, INT-012, NFR-002]
- [ ] T035 [P] [TDD] [US1] Acceptance test: anonymous/public reporting accepted and scoped [AC-1-6, INT-009]
- [ ] T036 [P] [TDD] [US1] Acceptance test: attachment content stored separately from reporter content; untrusted until validated [AC-1-7, INT-005, INT-006]

### Implementation for User Story 1

- [ ] T040 [TDD] [US1] Implement issue intake domain service: structured submission, category/description/impact/location, attachments [INT-001, INT-003]
- [ ] T041 [TDD] [US1] Implement attachment validation: configurable types and size limits; extracted content quarantined [INT-004, INT-005]
- [ ] T042 [TDD] [US1] Implement original-content preservation: reporter content separate from AI-enriched fields [INT-006]
- [ ] T043 [TDD] [US1] Implement missing-information detection and clarification requests [INT-007]
- [ ] T044 [TDD] [US1] Implement safety flagging with emergency-service caveat [INT-010, NFR-003]
- [ ] T045 [TDD] [US1] Implement duplicate suggestion (no silent discard) [INT-011]
- [ ] T046 [TDD] [US1] Implement core-without-model path for intake [INT-012, NFR-002]
- [ ] T047 [P] [US1] Implement conversational intake adapter behind the LLM adapter [INT-002]
- [ ] T048 [TDD] [US1] Implement permitted status updates for reporters [INT-008]
- [ ] T049 [P] [US1] Implement public report-a-problem form, confirmation screen, follow-status screen [design.md §4.1]

**Checkpoint**: A reporter can submit, get a reference, and follow status — end to end, with the model disabled.

---

## Phase 4: User Story 2 — Triage and manage issues (Priority: P1)

**Goal**: Operators search, filter, assign, escalate, reopen, link to incidents/assets/work orders; internal notes separate from reporter comments; closure obeys verification.
**Independent Test**: Create an incident, link three issues, assign, post an internal note reporters cannot see, post a public update reporters can see — every transition in the timeline.
**Requirement IDs**: ISS-001–ISS-012; INC-001–INC-008; SCH-001–SCH-006.

### Tests for User Story 2 (TDD-driven)

- [ ] T060 [P] [TDD] [US2] Acceptance test: operator searches/filters/sorts/paginates within tenant and scope [AC-2-1, ISS-001, ORG-007]
- [ ] T061 [P] [TDD] [US2] Acceptance test: assign/reassign/escalate with history and `issue.assigned` event [AC-2-2, ISS-006, ISS-008]
- [ ] T062 [P] [TDD] [US2] Acceptance test: create incident, link issues, originals preserved, reversible [AC-2-3, INC-002, INC-003, INC-006]
- [ ] T063 [P] [TDD] [US2] Acceptance test: incident closure does not silently close linked issues [AC-2-4, INC-008]
- [ ] T064 [P] [TDD] [US2] Acceptance test: reporter sees only permitted comments, never internal notes [AC-2-5, ISS-004, COM-001]
- [ ] T065 [P] [TDD] [US2] Acceptance test: disputed resolution returns to active state with reason [AC-2-6, ISS-011]
- [ ] T066 [P] [TDD] [US2] Acceptance test: closure blocked while mandatory verification unmet [AC-2-7, ISS-010, VER-005]

### Implementation for User Story 2

- [ ] T070 [TDD] [US2] Implement issue management domain service: search/filter/sort/paginate, tenant-scoped [ISS-001, ISS-002, ORG-007]
- [ ] T071 [TDD] [US2] Implement activity timeline and state history [ISS-003, ISS-008]
- [ ] T072 [TDD] [US2] Implement internal notes vs. reporter-visible comments [ISS-004, COM-001]
- [ ] T073 [TDD] [US2] Implement attachments and evidence references [ISS-005]
- [ ] T074 [TDD] [US2] Implement assignment, reassignment, escalation with reason/history [ISS-006, ISS-008]
- [ ] T075 [TDD] [US2] Implement reopening with reason [ISS-007]
- [ ] T076 [TDD] [US2] Implement links to incidents, assets, work orders [ISS-009]
- [ ] T077 [TDD] [US2] Implement dispute flow [ISS-011]
- [ ] T078 [TDD] [US2] Implement closure-gated-by-verification [ISS-010, VER-005]
- [ ] T079 [TDD] [US2] Implement incidents: create, link, severity/impact/owner/status/timeline/summary [INC-001, INC-002, INC-004]
- [ ] T080 [TDD] [US2] Implement correlation suggestions (reviewable, reversible) [INC-005, INC-006]
- [ ] T081 [TDD] [US2] Implement incident closure independent of linked issues [INC-008]
- [ ] T082 [P] [TDD] [US2] Implement scheduling: inspections, follow-ups, recurring maintenance; durable, idempotent, timezone/DST-aware [SCH-001–SCH-006]
- [ ] T083 [P] [US2] Implement issue list, issue detail, incident list/detail surfaces [design.md §5]

**Checkpoint**: Issues and incidents are managed end to end with isolation and history intact.

---

## Phase 5: User Story 3 — Investigate and resolve with agent assistance (Priority: P1)

**Goal**: Resolver + agent investigate, produce sourced findings or labeled hypotheses, propose/approve/supersede versioned plans, create work orders from approved plans — every tool call audited.
**Independent Test**: Trigger an agent run, watch it move through nodes, pause at approval, approve a plan, have work orders created from plan steps — every tool call audited, every finding sourced or labeled.
**Requirement IDs**: INV-001–INV-008; RES-001–RES-009; AGT-001–AGT-010; KN-001–KN-008.

### Tests for User Story 3 (TDD-driven)

- [ ] T100 [P] [TDD] [US3] Acceptance test: durable run created with full run contract [AC-3-1, AGT run contract]
- [ ] T101 [P] [TDD] [US3] Acceptance test: retrieval authorized before content reaches model; sources included [AC-3-2, KN-004, KN-005, INV-003]
- [ ] T102 [P] [TDD] [US3] Acceptance test: finding cites source or labeled hypothesis; human accept/reject/amend [AC-3-3, INV-004, INV-005, INV-006]
- [ ] T103 [P] [TDD] [US3] Acceptance test: plan has steps/dependencies/resources/prerequisites/risks/estimates; edit/approve/reject/supersede [AC-3-4, RES-002, RES-003, RES-004]
- [ ] T104 [P] [TDD] [US3] Acceptance test: approved version immutable; prior preserved; material change explained [AC-3-5, RES-005, RES-009]
- [ ] T105 [P] [TDD] [US3] Acceptance test: approved plan steps create work orders [AC-3-6, RES-006, WO-001]
- [ ] T106 [P] [TDD] [US3] Acceptance test: approval gate pauses durably; resume revalidates [AC-3-7, AGT-004, AGT-007]
- [ ] T107 [P] [TDD] [US3] Acceptance test: agent failure classified; only retryable retried; no state corruption [AC-3-8, AGT-010, NFR-002]
- [ ] T108 [P] [TDD] [US3] Acceptance test: replan on new evidence; prior preserved; change explained [AC-3-9, RES-008, RES-009]

### Implementation for User Story 3

- [ ] T110 [TDD] [US3] Implement investigations: objective/scope/status/owner/findings/evidence/hypotheses/timeline [INV-001, INV-002]
- [ ] T111 [TDD] [US3] Implement finding typing: reported fact / retrieved evidence / interpretation / hypothesis / confirmed [INV-005]
- [ ] T112 [TDD] [US3] Implement missing-evidence detection and follow-up questions [INV-007]
- [ ] T113 [TDD] [US3] Implement resolution plans: versioned, immutable approved versions, supersession with explanation [RES-001, RES-005, RES-009]
- [ ] T114 [TDD] [US3] Implement plan step → work order creation [RES-006, WO-001]
- [ ] T115 [TDD] [US3] Implement blocked-step and unresolved-dependency detection [RES-007]
- [ ] T116 [TDD] [US3] Implement agent run persistence: full run contract; step records [AGT run contract, AGT-002]
- [ ] T117 [TDD] [US3] Implement tool registry handlers bound to domain services; no direct DB/SQL/HTTP/shell [Article II, 06 Tool registry]
- [ ] T118 [TDD] [US3] Implement approval interrupts (pause/resume) durable; revalidate on resume [AGT-004, AGT-007]
- [ ] T119 [TDD] [US3] Implement failure classification and bounded retry [AGT-010, 06 Failure handling]
- [ ] T120 [TDD] [US3] Implement budget/timeout/step limits; usage and cost tracking [AGT-006, AGT-008]
- [ ] T121 [TDD] [US3] Implement model-output validation (untrusted until validated) [AGT-009, Article V]
- [ ] T122 [P] [TDD] [US3] Implement knowledge: documents, versions, access scope, status states, search-index refresh [KN-001–KN-008]
- [ ] T123 [P] [TDD] [US3] Implement work orders: assignee/team/location/asset/instructions/schedule/checklist/status/evidence/progress/costs [WO-001–WO-008]
- [ ] T124 [P] [US3] Implement investigation, plan review, agent run view, work order surfaces [design.md §5]

**Checkpoint**: The investigate-to-resolve loop runs end to end with sourced findings, versioned plans, and audited tool calls.

---

## Phase 6: User Story 4 — Approve consequential agent actions (Priority: P2)

**Goal**: Approvers review consequential actions bound to exact payload/version with expiry; model cannot override deny; material change requires new approval.
**Independent Test**: Approve an action; a second request for the same action with a mutated payload is rejected as a new action.
**Requirement IDs**: POL-001–POL-010; AGT-004, AGT-005, AGT-010; RES-004; WO-008; VEN-005.

### Tests for User Story 4 (TDD-driven)

- [ ] T140 [P] [TDD] [US4] Acceptance test: `approval.requested` with exact payload/version/expiry; durable pause [AC-4-1]
- [ ] T141 [P] [TDD] [US4] Acceptance test: approver sees type/payload/risk/actor/policy [AC-4-2, AGT-005]
- [ ] T142 [P] [TDD] [US4] Acceptance test: approve emits `approval.decided`; resume; bound to payload/version [AC-4-3]
- [ ] T143 [P] [TDD] [US4] Acceptance test: payload version N+1 denied; new approval required [AC-4-4, AGT-005]
- [ ] T144 [P] [TDD] [US4] Acceptance test: expired approval denied [AC-4-5]
- [ ] T145 [P] [TDD] [US4] Acceptance test: deny cannot be overridden by model [AC-4-6, POL-004]
- [ ] T146 [P] [TDD] [US4] Acceptance test: financial commitment above threshold routed to finance owner; not recorded until approved [AC-4-7, WO-008, VEN-005]

### Implementation for User Story 4

- [ ] T150 [TDD] [US4] Implement approval requests bound to exact payload/version/expiry [06 Autonomy, AGT-005]
- [ ] T151 [TDD] [US4] Implement autonomy policy: read-only / reversible internal / external communication / assignment-resource / financial / safety-legal; allow/require-approval/deny [POL-004, 06 Autonomy]
- [ ] T152 [TDD] [US4] Implement approval decision audit and resume [AGT-005, AGT-007]
- [ ] T153 [TDD] [US4] Implement financial-commitment approval routing [WO-008, VEN-005]
- [ ] T154 [US4] Implement approval inbox surface [design.md §5]

**Checkpoint**: Consequential actions are gated by payload-bound approvals with expiry.

---

## Phase 7: User Story 5 — Administer organization, policy, and billing (Priority: P2)

**Goal**: Admins invite/manage members, configure roles and policies, manage vendors, review billing.
**Independent Test**: Invite a member, assign a custom role, set a policy requiring approval for external communication; verify versioned, audited, deterministic.
**Requirement IDs**: ORG-001–ORG-009; POL-001–POL-010; VEN-001–VEN-006; BIL-001–BIL-007; SCH-004.

### Tests for User Story 5 (TDD-driven)

- [ ] T170 [P] [TDD] [US5] Acceptance test: invite member; membership audited; operates within active org context [AC-5-1, ORG-002, ORG-005, ORG-008]
- [ ] T171 [P] [TDD] [US5] Acceptance test: custom role enforced server-side on every mutation/query [AC-5-2, ORG-006]
- [ ] T172 [P] [TDD] [US5] Acceptance test: SLA policy versioned/audited/deterministic [AC-5-3, POL-001, POL-008, POL-010]
- [ ] T173 [P] [TDD] [US5] Acceptance test: autonomy policy exceeding platform limits rejected [AC-5-4, POL-009]
- [ ] T174 [P] [TDD] [US5] Acceptance test: usage metered by org/category; auditable; idempotent; entitlements enforced [AC-5-5, BIL-002, BIL-003, BIL-004]
- [ ] T175 [P] [TDD] [US5] Acceptance test: past-due/suspended visible; suspension follows export/retention; support actions audited [AC-5-6, BIL-006, BIL-007]
- [ ] T176 [P] [TDD] [US5] Acceptance test: quiet hours defer notifications; observable [AC-5-7, POL-007]

### Implementation for User Story 5

- [ ] T180 [TDD] [US5] Implement member invite/deactivate with audit [ORG-005, ORG-008]
- [ ] T181 [TDD] [US5] Implement roles and granular permissions, server-side enforced [ORG-006]
- [ ] T182 [TDD] [US5] Implement policy admin: SLA/escalation/approval/autonomy/verification/assignment/notification [POL-001–POL-007]
- [ ] T183 [TDD] [US5] Implement subscription state machine [ORG-009, BIL-001]
- [ ] T184 [TDD] [US5] Implement usage metering and entitlements [BIL-002, BIL-003, BIL-004]
- [ ] T185 [P] [TDD] [US5] Implement vendor directory and quotations [VEN-001–VEN-006]
- [ ] T186 [P] [US5] Implement org/members, policy, vendor, billing surfaces [design.md §5]

**Checkpoint**: Administration is operational and policy is deterministic.

---

## Phase 8: User Story 6 — Audit and observe (Priority: P3)

**Goal**: Auditors review agent runs, tool calls, approvals, notifications, policy versions, analytics; AI summaries cite sources and label estimates.
**Independent Test**: Open a completed run; see steps, tool calls, approvals, usage/cost, outcome/evidence — never chain-of-thought.
**Requirement IDs**: ORG-008; AGT-001, AGT-002, AGT-005, AGT-008; COM-006; ANA-001–ANA-005; BIL-002, BIL-006.

### Tests for User Story 6 (TDD-driven)

- [ ] T200 [P] [TDD] [US6] Acceptance test: run view exposes objective/trigger/status/steps/tools/approvals/failures/usage/cost/outcome; no chain-of-thought [AC-6-1, AGT-001, AGT-002]
- [ ] T201 [P] [TDD] [US6] Acceptance test: tool calls show validated input, safe output, permission, scope, risk, audit event [AC-6-2, AGT-005]
- [ ] T202 [P] [TDD] [US6] Acceptance test: analytics scoped; formulas defined; AI summaries cite sources/label estimates [AC-6-3, ANA-001–ANA-004]
- [ ] T203 [P] [TDD] [US6] Acceptance test: exports/scheduled reports scoped and reproducible [AC-6-4, ANA-005]
- [ ] T204 [P] [TDD] [US6] Acceptance test: org/membership changes auditable with actor/time/before-after [AC-6-5, ORG-008]

### Implementation for User Story 6

- [ ] T210 [TDD] [US6] Implement audit read model across org/policy/agent/tool/approval/notification/billing [ORG-008, AGT-005, POL-008, COM-006, BIL-002, BIL-006]
- [ ] T211 [TDD] [US6] Implement analytics with defined formulas and time windows; tenant/role scoped [ANA-001–ANA-003]
- [ ] T212 [TDD] [US6] Implement AI summaries that cite sources and label estimates [ANA-004]
- [ ] T213 [TDD] [US6] Implement exports and scheduled reports [ANA-005]
- [ ] T214 [US6] Implement audit and analytics surfaces [design.md §5]

**Checkpoint**: Observability and audit are trustworthy and complete.

---

## Phase 9: User Story 7 — Receive public incident updates (Priority: P3)

**Goal**: Public updates on incidents without exposing internal notes or unverified hypotheses.
**Independent Test**: A reporter into an incident sees a public update; an internal note about an unverified hypothesis is never visible.
**Requirement IDs**: INC-007; COM-001–COM-007; INT-008, INT-009.

### Tests for User Story 7 (TDD-driven)

- [ ] T230 [P] [TDD] [US7] Acceptance test: public update shared without internal notes or hypotheses [AC-7-1, INC-007, COM-001]
- [ ] T231 [P] [TDD] [US7] Acceptance test: reporter sees permitted updates and public incident updates; not others' data or hypotheses [AC-7-2, INT-008, COM-001]
- [ ] T232 [P] [TDD] [US7] Acceptance test: notification attempts/outcomes recorded; no duplicate delivery on retry [AC-7-3, COM-006, COM-007]

### Implementation for User Story 7

- [ ] T240 [TDD] [US7] Implement public-update authoring scoped from internal notes [INC-007, COM-001]
- [ ] T241 [TDD] [US7] Implement notification adapters and attempt/outcome recording [COM-003, COM-006, COM-007]
- [ ] T242 [US7] Implement public incident update surface [design.md §4.1, §5]

**Checkpoint**: Public communication is distinct from internal work.

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories.

- [ ] T300 [P] [X] Accessibility pass against `design.md` §8 (WCAG 2.1 AA; higher on public surface) [NFR-007]
- [ ] T301 [X] Performance pass against resolved Performance Goals (OQ-004) [NFR-008]
- [ ] T302 [P] [X] Security hardening: SAST, dependency/secret scans, authorization tests [INTG-002, NFR-001]
- [ ] T303 [P] [X] Observability review: structured logs/metrics/traces; agent run view adequacy [NFR-006, AGT-002]
- [ ] T304 [X] Run `quickstart.md` validation scenarios end to end
- [ ] T305 [P] [X] Documentation: README, API reference, operator guide, admin guide
- [ ] T306 [X] Traceability matrix: every acceptance criterion has at least one `A` behavior in DONE; every `traces` resolves [SC-007, spec-kit-tdd quality bar]

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies — can start immediately.
- **Foundational (Phase 2)**: depends on Setup; BLOCKS all user stories.
- **User Stories (Phases 3–9)**: each depends on Foundational. Within a story, tests (TDD) before implementation; models/services before endpoints; core before integration.
- **Polish (Phase N)**: depends on the user stories being complete.

### Story Dependencies

- **US1 (P1)**: starts after Foundational. No dependencies on other stories.
- **US2 (P1)**: starts after Foundational. May reference US1 issues; independently testable.
- **US3 (P1)**: starts after Foundational. Depends on US2 issue/incident entities and US1 intake for realistic inputs.
- **US4 (P2)**: starts after Foundational. Integrates with US3 agent runs and US5 policy admin.
- **US5 (P2)**: starts after Foundational. Independently testable; US4 policy admin may reuse US5 policy engine.
- **US6 (P3)**: starts after Foundational. Reads across US2/US3/US5 data.
- **US7 (P3)**: starts after Foundational. Reads US2 incident data.

### Within Each User Story

- TDD acceptance tests (`A` behaviors) are written and confirmed RED before the implementation tasks they trace to.
- Inner-loop unit behaviors (`U` behaviors) are driven by `/speckit.tdd.run` before the code they specify.
- Models before services; services before endpoints; core before integration.
- Story complete before moving to the next priority.

### Parallel Opportunities

- All Setup tasks marked `[P]` can run in parallel.
- All Foundational tasks marked `[P]` can run in parallel within Phase 2, after their non-`[P]` prerequisites.
- Within a user story, acceptance tests marked `[P]` can run in parallel; independent implementation tasks marked `[P]` can run in parallel.
- Different user stories can be worked on in parallel by different team members once Foundational is complete and their inter-story dependencies are respected.

## Implementation Strategy

### MVP First (User Stories 1–3)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational (CRITICAL — blocks all stories).
3. Complete Phase 3: US1 — report an issue.
4. Complete Phase 4: US2 — triage and manage.
5. Complete Phase 5: US3 — investigate and resolve.
6. **STOP and VALIDATE**: the investigate-to-resolve loop runs end to end, tenant isolation holds, the core works with the model disabled.
7. Deploy/demo if ready.

### Incremental Delivery

1. Setup + Foundational → foundation ready.
2. Add US1 → test independently → demo.
3. Add US2 → test independently → demo.
4. Add US3 → test independently → demo (MVP complete).
5. Add US4 → approvals live.
6. Add US5 → administration live.
7. Add US6 → audit/analytics live.
8. Add US7 → public incident updates live.
9. Polish pass.

## Notes

- `[P]` tasks = different files, no dependencies.
- `[TDD]` tasks are driven by the spec-kit-tdd loop before `/speckit.implement` touches the rest.
- `[Story]` label maps a task to its user story for traceability.
- Each user story should be independently completable and testable.
- Verify tests fail before implementing; commit after each cycle.
- Stop at any checkpoint to validate a story independently.
- Avoid: vague tasks, same-file conflicts, cross-story dependencies that break independence, behavior tasks without a traced acceptance criterion.
