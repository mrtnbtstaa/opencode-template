# Feature Specification: FixFlow AI

**Feature Branch**: `001-fixflow-platform`
**Created**: 2026-12-03
**Status**: Draft
**Input**: User description: "FixFlow AI — an agentic issue and incident management platform that investigates reports, assembles evidence, proposes plans, coordinates approved work, monitors progress, and supports verification, with human-in-the-loop authority and tenant isolation."

**Spec-Kit Provenance**: This document follows the Spec Kit `spec-template.md`
structure (`github/spec-kit`) and integrates the test-list discipline from the
spec-kit-tdd extension (`d0whc3r/spec-kit-tdd`). It is the consolidated product
specification for the entire FixFlow platform. The detailed requirement catalog in
`02-product-requirements.md`, the architecture in `05-system-architecture.md`, the
agentic system in `06-agentic-system.md`, the testing strategy in
`11-testing-strategy.md`, and the SDD process in `12-sdd-process.md` are the source
documents this spec is derived from. Where this spec and a source document disagree,
this spec wins for product behavior; the source documents win for implementation
detail and are updated to match.

**Focus rule**: This specification focuses on WHAT users need and WHY. It avoids HOW
to implement (no tech stack, no code structure) except where a requirement is itself
about a non-functional constraint. Implementation detail lives in `plan.md`,
`design.md`, and per-feature specs under `specs/`.

## User Scenarios & Testing *(mandatory)*

FixFlow serves six primary actors and one public actor. Each user story below is
independently testable and traces to the requirement IDs in the catalog. Priorities
follow the rule that P1 stories are the MVP: without them FixFlow is not usable.

### User Story 1 — Report an issue (Priority: P1)

A reporter — a tenant member, a field worker, or a member of the public on a
policy-enabled tenant — submits a structured or conversational report about a
problem they observed. FixFlow accepts the report, preserves the reporter's original
content, asks targeted follow-up questions when information is missing, flags
safety-related reports for urgent human attention, and confirms to the reporter what
they can expect to see next. Core submission works even when AI providers are down.

**Why this priority**: Intake is the front door. Without reports there is nothing to
manage, investigate, or resolve.

**Requirement IDs**: INT-001 through INT-012; ISS-001, ISS-002, ISS-005.

**Independent Test**: A reporter can submit a report with a category, description,
location, and one attachment, receive a reference ID, and view permitted status
updates on that report — all with the LLM provider disabled.

**Acceptance Scenarios**:

1. **(AC-1-1)** **Given** a signed-in tenant member, **When** they submit a structured report with
   category, description, impact, and location, **Then** an issue is created with
   status `submitted`, a reference ID is returned, and an `issue.created` event is
   emitted.
2. **(AC-1-2)** **Given** a report missing a required field (e.g., location), **When** the report
   is submitted, **Then** FixFlow identifies the missing information and requests
   clarification without discarding the partial report.
3. **(AC-1-3)** **Given** a report whose content suggests a safety risk (e.g., gas leak,
   electrical hazard), **When** the report is submitted, **Then** it is flagged for
   urgent human attention, the reporter is told FixFlow does not replace emergency
   services, and the flag is visible to operators within the configured SLA.
4. **(AC-1-4)** **Given** a similar issue already exists in the tenant, **When** a new report is
   submitted, **Then** FixFlow suggests possible duplicates to the reporter or
   operator but does not silently discard the new report.
5. **(AC-1-5)** **Given** the LLM provider is unavailable, **When** a report is submitted, **Then**
   core intake succeeds, the report is stored, and conversational enrichment is
   deferred until the provider recovers.
6. **(AC-1-6)** **Given** an anonymous/public reporting policy is enabled for the tenant, **When**
   an unauthenticated reporter submits a report, **Then** it is accepted, scoped to
   the tenant, and subject to the tenant's public-reporting policy.
7. **(AC-1-7)** **Given** a report with an attachment, **When** the attachment is processed, **Then**
   its extracted content is stored separately from the reporter's original content and
   is treated as untrusted until validated.

### User Story 2 — Triage and manage issues (Priority: P1)

An operator searches, filters, sorts, and paginates issues; assigns, reassigns, and
escalates them; links them to incidents, assets, and work orders; reopens closed
issues with a reason; and maintains an activity timeline and status history. Internal
notes are separate from reporter-visible comments. Closure obeys verification policy.

**Why this priority**: Operators are the people who turn reports into resolved
problems. Without triage and management, intake produces an unreadable pile.

**Requirement IDs**: ISS-001 through ISS-012; INC-001 through INC-008; SCH-001
through SCH-006.

**Independent Test**: An operator can create an incident, link three issues to it,
assign the incident, post an internal note that reporters cannot see, and post a
public update that reporters can see — with every state transition recorded in the
timeline.

**Acceptance Scenarios**:

1. **(AC-2-1)** **Given** an operator with `issue:read` on the tenant, **When** they search and
   filter issues by category, priority, status, assignee, team, and location, **Then**
   only issues in their tenant and permitted scope are returned, paginated, and
   sortable.
2. **(AC-2-2)** **Given** an issue in `submitted` status, **When** an authorized operator assigns
   it to a team and sets priority, **Then** the issue moves to `assigned`, the
   assignment is recorded in the assignment history, and an `issue.assigned` event is
   emitted.
3. **(AC-2-3)** **Given** two related issues, **When** an authorized operator creates an incident
   and links both, **Then** each original report is preserved unchanged, the incident
   has its own severity, owner, status, and timeline, and linking is reversible.
4. **(AC-2-4)** **Given** an incident with linked issues, **When** the incident is closed, **Then**
   the linked issues are not silently closed; each obeys its own closure and
   verification policy.
5. **(AC-2-5)** **Given** an issue with both internal notes and reporter-visible comments, **When**
   a reporter views the issue, **Then** they see only the permitted comments and never
   the internal notes.
6. **(AC-2-6)** **Given** an issue in `resolved` status, **When** the reporter disputes the
   resolution, **Then** the issue returns to an appropriate active state with the
   dispute reason recorded.
7. **(AC-2-7)** **Given** an issue with mandatory verification checks unmet, **When** an operator
   attempts to close it, **Then** closure is blocked and the unmet checks are listed.

### User Story 3 — Investigate and resolve with agent assistance (Priority: P1)

A resolver — an operator or specialist — works with the FixFlow agent to investigate
an issue or incident. The agent retrieves authorized history, knowledge, incidents,
and asset records; distinguishes reported facts from retrieved evidence,
interpretation, hypotheses, and confirmed findings; identifies missing evidence and
proposes follow-up questions; and proposes one or more resolution plans. The resolver
accepts, rejects, or amends findings and plans. Approved plans are immutable and
versioned; supersession preserves prior plans and explains material changes.

**Why this priority**: Investigation-to-resolution is the core value loop. Without
it, FixFlow is a ticket tracker with an agent bolted on.

**Requirement IDs**: INV-001 through INV-008; RES-001 through RES-009; AGT-001
through AGT-010; KN-001 through KN-008.

**Independent Test**: A resolver can trigger an agent run on an issue, watch the run
move through intake/classification, investigation, risk, and planning nodes, pause at
an approval gate, approve a plan, and have the agent create work orders from the
approved plan steps — with every tool call audited and every finding either citing a
source or labeled a hypothesis.

**Acceptance Scenarios**:

1. **(AC-3-1)** **Given** an issue assigned to a resolver, **When** the resolver triggers an agent
   run with objective "investigate and propose plan", **Then** a durable run is
   created with run ID, tenant, triggering actor, objective, graph/prompt versions,
   autonomy policy snapshot, status, budget, and checkpoint reference.
2. **(AC-3-2)** **Given** an agent run in progress, **When** the agent retrieves knowledge or past
   incidents, **Then** tenant and resource authorization is enforced before any
   content reaches the model, and retrieval results include source references.
3. **(AC-3-3)** **Given** an agent that has produced a material finding, **When** the finding is
   persisted, **Then** it either cites its source or is labeled an unverified
   hypothesis, and a human can accept, reject, or amend it.
4. **(AC-3-4)** **Given** an agent that has proposed a resolution plan, **When** the resolver
   reviews it, **Then** the plan contains steps, dependencies, resources/roles,
   prerequisites, risks, and estimates where available, and the resolver can edit,
   approve, reject, or supersede it.
5. **(AC-3-5)** **Given** an approved plan, **When** the plan is stored, **Then** the approved
   version is immutable, a prior plan superseded by it is preserved, and the material
   change between them is explained.
6. **(AC-3-6)** **Given** an approved plan with steps that create work orders, **When** the
   resolver authorizes execution, **Then** work orders are created from the plan
   steps with assignee, team, location, asset, instructions, schedule, and checklist.
7. **(AC-3-7)** **Given** an agent run that hits an approval gate, **When** the approver is
   unavailable, **Then** the run pauses durably and resumes by revalidating current
   permissions and policy when the approver returns.
8. **(AC-3-8)** **Given** an agent run that fails (provider down, invalid output, tool validation
   error, permission denial, budget exhaustion, or graph failure), **When** the
   failure is classified, **Then** only retryable errors are retried with bounded
   backoff, and the failure does not corrupt the parent issue's state.
9. **(AC-3-9)** **Given** new evidence that invalidates an approved plan, **When** the agent
   detects it, **Then** a replan is proposed, the prior plan is preserved, and the
   material change is explained.

### User Story 4 — Approve consequential agent actions (Priority: P2)

An approver — a supervisor, a manager, or a finance owner — reviews agent-proposed
actions that policy classifies as requiring approval: external communication,
assignment or resource commitment, financial commitment, or safety/legal consequence.
Approval is bound to the exact action payload and version, expires after a configured
window, and cannot be overridden by the model. Material change requires a new
approval.

**Why this priority**: Human-in-the-loop authority is what makes autonomous action
safe. It is P2 rather than P1 because the MVP can run with deny-by-default on
consequential actions until the approval surface is built.

**Requirement IDs**: POL-001 through POL-010; AGT-004, AGT-005, AGT-010; RES-004;
WO-008; VEN-005.

**Independent Test**: An approver can receive an approval request for an agent
action, inspect the exact payload, approve it, and see the agent resume — and a
second approval request for the same action with a mutated payload is rejected as a
new action.

**Acceptance Scenarios**:

1. **(AC-4-1)** **Given** an agent action classified by policy as `require approval`, **When** the
   agent reaches the approval gate, **Then** an `approval.requested` event is emitted
   with the exact action payload, version, and expiry, and the run pauses durably.
2. **(AC-4-2)** **Given** a pending approval, **When** the approver inspects it, **Then** they see
   the action type, payload, risk class, requesting actor, and the policy that
   required approval.
3. **(AC-4-3)** **Given** a pending approval, **When** the approver approves it, **Then** an
   `approval.decided` event is emitted, the agent resumes, and the approval is bound
   to the exact payload and version.
4. **(AC-4-4)** **Given** an approval bound to payload version N, **When** the agent attempts to
   execute payload version N+1, **Then** the execution is denied and a new approval is
   required.
5. **(AC-4-5)** **Given** an approval whose expiry has passed, **When** the agent attempts to
   execute, **Then** the execution is denied.
6. **(AC-4-6)** **Given** a policy rule that denies an action class, **When** the agent proposes
   it, **Then** the model cannot override the deny; the action is not executed.
7. **(AC-4-7)** **Given** a financial commitment above the policy threshold, **When** the agent
   proposes it, **Then** approval flows to the configured finance owner and the
   commitment is not recorded until approved.

### User Story 5 — Administer organization, policy, and billing (Priority: P2)

An administrator invites and manages members, configures default and custom roles
with granular permissions, sets up teams, departments, locations, properties, and
assets, configures SLA, escalation, approval, autonomy, verification, assignment, and
notification policies, manages vendor directories, and reviews billing — subscription
state, usage metering, invoices, and entitlements.

**Why this priority**: Administration is what makes a tenant operable beyond the
first user. It is P2 because a single-tenant MVP can ship with hardcoded policy.

**Requirement IDs**: ORG-001 through ORG-009; POL-001 through POL-010;
VEN-001 through VEN-006; BIL-001 through BIL-007; SCH-004.

**Independent Test**: An admin can invite a member, assign them a custom role, set a
policy that requires approval for all external communication, and verify that the
policy is versioned, audited, and deterministically testable.

**Acceptance Scenarios**:

1. **(AC-5-1)** **Given** a tenant admin, **When** they invite a member by email, **Then** the
   invitation is recorded, the membership change is audited, and the member can
   operate only within an active organization context.
2. **(AC-5-2)** **Given** a tenant admin, **When** they create a custom role with granular
   permissions, **Then** the role is enforced server-side on every mutation and query.
3. **(AC-5-3)** **Given** a tenant admin, **When** they configure an SLA policy, **Then** the
   policy is versioned, audited, and its evaluation is deterministic and independently
   testable.
4. **(AC-5-4)** **Given** a tenant admin, **When** they configure an autonomy policy that exceeds
   platform safety limits, **Then** the policy is rejected.
5. **(AC-5-5)** **Given** a tenant with an active subscription, **When** AI usage is metered, **Then**
   usage is recorded by organization and category, metering is auditable and
   idempotent, and entitlements are enforced server-side.
6. **(AC-5-6)** **Given** a tenant in `past-due` or `suspended` state, **When** the admin views
   billing, **Then** the state is visible, suspension/cancellation follows export and
   retention policy, and platform support actions are audited.
7. **(AC-5-7)** **Given** a tenant admin, **When** they configure quiet hours for notifications,
   **Then** notifications are deferred accordingly and the deferral is observable.

### User Story 6 — Audit and observe (Priority: P3)

An auditor — internal or external — reviews organization and membership changes,
agent runs, tool calls, approvals, notification attempts, policy versions, and
analytics. AI summaries cite source records and label estimates. Exports and scheduled
reports are available. Agent run views expose objective, trigger, status, steps,
tools, approvals, failures, retries, usage, cost, and outcome — but not hidden
chain-of-thought.

**Why this priority**: Observability and audit are what make FixFlow trustworthy at
scale. They are P3 because the MVP can be operable with raw logs before polished
audit surfaces exist.

**Requirement IDs**: ORG-008; AGT-001, AGT-002, AGT-005, AGT-008; COM-006;
ANA-001 through ANA-005; BIL-002, BIL-006.

**Independent Test**: An auditor can open a completed agent run, see every step with
timing and status, every tool call with validated input and safe output, every
approval with decision and actor, the total usage and estimated cost, and the final
outcome with evidence — without ever seeing chain-of-thought.

**Acceptance Scenarios**:

1. **(AC-6-1)** **Given** an auditor with `audit:read` on the tenant, **When** they view an agent
   run, **Then** they see objective, trigger, status, step timeline, tool invocations,
   approvals, failures/retries, usage/cost, and outcome with evidence.
2. **(AC-6-2)** **Given** an agent run, **When** the auditor inspects tool calls, **Then** each
   tool call shows validated input, safe output references, permission used, tenant
   scope, risk class, and audit event — and never raw chain-of-thought.
3. **(AC-6-3)** **Given** a tenant's analytics, **When** the auditor requests issue, incident,
   response, resolution, SLA, and recurrence metrics, **Then** metric formulas and
   time windows are defined, tenant and role scope are enforced, and AI summaries cite
   source records and label estimates.
4. **(AC-6-4)** **Given** an audit request, **When** the auditor exports or schedules a report,
   **Then** the export is scoped to the tenant and role and is reproducible.
5. **(AC-6-5)** **Given** organization or membership changes, **When** the auditor reviews them,
   **Then** every change has an actor, time, before/after, and reason where required.

### User Story 7 — Receive public incident updates (Priority: P3)

A member of the public — including reporters and affected residents — receives
appropriate public updates on incidents that affect them, without exposure to
internal notes, investigator working hypotheses, or unverified findings.

**Why this priority**: Public communication is what makes FixFlow a civic-trustworthy
tool rather than a black box. It is P3 because the MVP can communicate 1:1 with
reporters before broadcasting incident updates.

**Requirement IDs**: INC-007; COM-001 through COM-007; INT-008, INT-009.

**Independent Test**: A reporter who reported into an incident can view a public
update that summarizes the incident status and next steps, while an internal note
discussing an unverified hypothesis about the cause is never visible to them.

**Acceptance Scenarios**:

1. **(AC-7-1)** **Given** an incident with public impact, **When** an authorized operator posts a
   public update, **Then** the update is shared with permitted reporters and public
   subscribers without exposing internal notes or unverified hypotheses.
2. **(AC-7-2)** **Given** a reporter who reported into an incident, **When** they view their
   report, **Then** they see permitted status updates and public incident updates,
   but not internal notes, investigator working hypotheses, or other reporters' data.
3. **(AC-7-3)** **Given** a notification attempt, **When** it is sent, **Then** the attempt and
   outcome are recorded, and retries avoid duplicate delivery where supported.

### Edge Cases

- **Concurrent state mutation**: two operators assign the same issue simultaneously.
  The second assignment is rejected as a stale-state conflict and the operator is
  shown the current state. (ISS-008)
- **Tenant boundary on search**: an operator in tenant A searches for an issue ID
  that exists only in tenant B. The query returns empty, not a 403, to avoid leaking
  existence. (ORG-007, ISS-001)
- **Agent budget exhaustion mid-run**: an agent run exhausts its budget between two
  steps. The run pauses or fails cleanly, the partial state is checkpointed, the
  parent issue is not corrupted, and the resolver can resume with a new budget.
  (AGT-006, AGT-007, AGT-010)
- **Approval payload mutation/replay**: an approver approves payload A; an
  integration replays the approval against a mutated payload A'. The replay is
  rejected as a new action. (AGT-005, POL-010)
- **LLM provider returns invalid output**: the agent receives malformed JSON from the
  model. The output is classified as invalid, not retried beyond the configured bound,
  and the run fails cleanly without corrupting state. (AGT-009, AGT-010)
- **Failed verification reopens work**: a verification check fails or is disputed.
  The work returns to an appropriate active state, the actor, time, evidence, and
  decision are recorded, and closure stays blocked until checks are met. (VER-004,
  VER-005)
- **Recurrence detection**: the same problem reappears within the configured window.
  FixFlow detects recurrence using configured criteria and surfaces it; it does not
  silently merge or close. (VER-006)
- **Scheduled job survives restart**: a recurring inspection is due while the worker
  is restarting. The job is durable, executes idempotently when the worker recovers,
  and a missed schedule is observable and recoverable. (SCH-002, SCH-003, SCH-005)
- **Knowledge access before retrieval**: a document is retrieved for an agent, but the
  triggering actor lacks access. Access is enforced before the content reaches the
  model; the agent receives nothing, not a redacted version. (KN-004)
- **Vendor financial commitment without approval**: an agent proposes a vendor
  quotation acceptance above the policy threshold. The proposal is held for approval;
  no financial commitment is recorded. (VEN-005, WO-008)
- **Webhook integration failure**: a signed webhook delivery fails repeatedly. The
  failure is observable, retried with bounded backoff, dead-lettered, and never
  corrupts core domain state. (INTG-003, INTG-004)

## Requirements *(mandatory)*

The FixFlow requirement catalog is organized by capability area. Each requirement
carries a stable ID (`AREA-NNN`) used in acceptance scenarios, the TDD test plan, and
traceability. The full text of each requirement is in `02-product-requirements.md`;
this section is the authoritative ID list with the behavior each ID mandates.

### Functional Requirements

#### Organization and SaaS

- **ORG-001**: Support multiple tenant organizations in one deployment.
- **ORG-002**: Users may belong to multiple organizations and must operate within an
  active organization context.
- **ORG-003**: Organization settings include name, timezone, locale, branding,
  notifications, and operational configuration.
- **ORG-004**: Support teams, departments, locations, properties, and assets as
  applicable.
- **ORG-005**: Administrators can invite, deactivate, and manage members.
- **ORG-006**: Support default and custom roles using granular permissions.
- **ORG-007**: Enforce tenant isolation for records, files, search, caches, jobs, and
  agent context.
- **ORG-008**: Audit organization and membership changes.
- **ORG-009**: Model trial, active, past-due, suspended, and cancelled subscription
  states.

#### Issue intake

- **INT-001**: Structured issue submission is available.
- **INT-002**: Conversational intake can ask targeted follow-up questions.
- **INT-003**: Reports support category, description, impact, location, and
  attachments.
- **INT-004**: Enforce configurable attachment types and size limits.
- **INT-005**: Support image/document/audio processing through replaceable adapters;
  extracted content is untrusted until validated.
- **INT-006**: Preserve original reporter content separately from AI-enriched fields.
- **INT-007**: Identify missing information and request clarification.
- **INT-008**: Reporters can view permitted status updates.
- **INT-009**: Anonymous/public reporting may be enabled by policy.
- **INT-010**: Safety-related reports are flagged for urgent human attention; FixFlow
  must not claim to replace emergency services.
- **INT-011**: Suggest possible duplicates without silently discarding reports.
- **INT-012**: Core submission works when LLM providers are unavailable.

#### Issue management

- **ISS-001**: Authorized users can search, filter, sort, and paginate issues.
- **ISS-002**: Issues support configurable category, priority, status, assignee,
  team, location, labels, and custom fields.
- **ISS-003**: Maintain an activity timeline and state history.
- **ISS-004**: Separate internal notes from reporter-visible comments.
- **ISS-005**: Support attachments and evidence references.
- **ISS-006**: Support assignment, reassignment, and escalation.
- **ISS-007**: Support reopening with a reason.
- **ISS-008**: Preserve assignment and status history.
- **ISS-009**: Link issues to incidents, assets, and work orders.
- **ISS-010**: Closure obeys verification policy.
- **ISS-011**: Reporters can dispute unsatisfactory resolutions.
- **ISS-012**: All mutations pass through domain services.

#### Incident management

- **INC-001**: Distinguish individual issue reports from broader incidents.
- **INC-002**: Authorized users/tools can create incidents and link multiple issues.
- **INC-003**: Preserve each original report when linked.
- **INC-004**: Incidents support severity, impact, affected locations/assets, owner,
  status, timeline, and summary.
- **INC-005**: Suggest correlations using time, location, category, symptoms, and
  permitted signals.
- **INC-006**: AI correlations are reviewable and reversible.
- **INC-007**: Share appropriate public updates without exposing internal notes.
- **INC-008**: Incident closure does not silently close every linked issue.

#### Investigation and resolution

- **INV-001**: Persist investigations against issues or incidents.
- **INV-002**: Track objective, scope, status, owner, findings, evidence, hypotheses,
  and timeline.
- **INV-003**: Retrieve authorized history, knowledge, incidents, and asset records.
- **INV-004**: Material findings identify sources or are labeled unverified
  hypotheses.
- **INV-005**: Distinguish reported facts, retrieved evidence, interpretation,
  hypotheses, and confirmed findings.
- **INV-006**: Humans can accept, reject, or amend findings.
- **INV-007**: Identify missing evidence and propose follow-up questions.
- **INV-008**: Investigation completion is not resolution.
- **RES-001**: Persist resolution plans.
- **RES-002**: Plans contain steps, dependencies, resources/roles, prerequisites,
  risks, and estimates where available.
- **RES-003**: Agent can propose one or more plans.
- **RES-004**: Authorized humans can edit, approve, reject, or supersede plans.
- **RES-005**: Preserve plan versions; approved versions are immutable.
- **RES-006**: Plan steps can create tasks/work orders.
- **RES-007**: Identify blocked steps and unresolved dependencies.
- **RES-008**: Replan when new evidence invalidates the plan.
- **RES-009**: Preserve prior plans and explain material changes.

#### Work orders and vendors

- **WO-001**: Create work orders from authorized users and permitted agent tools.
- **WO-002**: Work orders support assignee, team, location, asset, instructions,
  schedule, checklist, status, and evidence.
- **WO-003**: Support internal and external assignees with scoped access.
- **WO-004**: Record progress, blockers, time, and completion evidence.
- **WO-005**: Cancellation/reassignment requires a reason.
- **WO-006**: Support required skills, availability, and materials where configured.
- **WO-007**: Work-order completion does not verify parent issue resolution.
- **WO-008**: Costs may be recorded; expenditure commitments require policy approval.
- **VEN-001**: Organizations may maintain isolated vendor directories.
- **VEN-002**: Vendor profiles support service categories, contacts, status, and
  documents.
- **VEN-003**: Assign work to approved vendors.
- **VEN-004**: Support quotation requests/comparisons where enabled.
- **VEN-005**: Vendor selection and financial commitments obey approval policies.
- **VEN-006**: Vendor metrics use defined, traceable calculations.

#### Communication and knowledge

- **COM-001**: Separate internal and reporter-visible communication.
- **COM-002**: Preserve permitted communication history.
- **COM-003**: Support in-app/email notifications through adapters; other channels
  are extensible.
- **COM-004**: Agents may draft communications.
- **COM-005**: External sending obeys permissions and policy.
- **COM-006**: Record notification attempts and outcomes.
- **COM-007**: Retries avoid duplicate delivery where supported.
- **KN-001**: Each organization has isolated knowledge collections.
- **KN-002**: Documents have metadata, owner, access scope, status, and version.
- **KN-003**: Support draft, review, approved, archived, superseded states.
- **KN-004**: Enforce document access before retrieval content reaches a model.
- **KN-005**: Retrieval results include source references.
- **KN-006**: Agents may suggest articles from verified resolutions.
- **KN-007**: AI-generated knowledge remains draft until approved.
- **KN-008**: Document changes refresh derived search indexes.

#### Policies, scheduling, verification

- **POL-001**: Configure SLA policies.
- **POL-002**: Configure supported escalation rules.
- **POL-003**: Configure approval requirements for supported action categories.
- **POL-004**: Configure agent autonomy within platform safety limits.
- **POL-005**: Configure verification requirements.
- **POL-006**: Configure supported assignment rules.
- **POL-007**: Configure notification preferences and quiet hours.
- **POL-008**: Version and audit policy changes.
- **POL-009**: Reject policies that exceed platform constraints.
- **POL-010**: Policy evaluation is deterministic and independently testable.
- **SCH-001**: Support scheduled inspections, follow-ups, and recurring maintenance.
- **SCH-002**: Scheduled jobs survive restarts.
- **SCH-003**: Scheduled execution is idempotent.
- **SCH-004**: Interpret schedules using organization timezone and explicit DST
  behavior.
- **SCH-005**: Failed/missed schedules are observable and recoverable.
- **SCH-006**: Monitor SLA deadlines, overdue work, approvals, and recurrence.
- **VER-001**: Support configurable verification policies.
- **VER-002**: Verification may require evidence, reporter confirmation, supervisor
  approval, inspection, or monitoring.
- **VER-003**: Record actor, time, evidence, and decision.
- **VER-004**: Failed/disputed verification returns work to an appropriate active
  state.
- **VER-005**: Block closure while mandatory checks are unmet.
- **VER-006**: Detect recurrence using configured windows and criteria.
- **VER-007**: LLM alone cannot verify resolution.

#### Analytics, agent operations, billing, integrations

- **ANA-001**: Provide issue, incident, response, resolution, SLA, and recurrence
  metrics.
- **ANA-002**: Define metric formulas and time windows.
- **ANA-003**: Enforce tenant and role scope in analytics.
- **ANA-004**: AI summaries cite source records and label estimates.
- **ANA-005**: Support exports and scheduled reports.
- **AGT-001**: Authorized users can view organization-scoped agent runs.
- **AGT-002**: Runs expose objective, trigger, status, steps, tools, approvals, and
  outcome.
- **AGT-003**: Support pause/cancel where graph state permits.
- **AGT-004**: Support human takeover and resume where permitted.
- **AGT-005**: Audit tool calls with validated inputs and safe outputs.
- **AGT-006**: Enforce run budgets, timeouts, retry and step limits.
- **AGT-007**: Runs resume from durable checkpoints.
- **AGT-008**: Track model usage and estimated cost.
- **AGT-009**: Treat model output as untrusted until validated.
- **AGT-010**: Agent failure cannot corrupt issue state.
- **BIL-001**: Model plans, entitlements, usage, invoices, subscription state.
- **BIL-002**: Usage metering is auditable and idempotent.
- **BIL-003**: Meter AI usage by organization and category.
- **BIL-004**: Enforce entitlements server-side.
- **BIL-005**: Isolate billing provider behind adapter.
- **BIL-006**: Platform support actions are audited.
- **BIL-007**: Suspension/cancellation follows export and retention policy.
- **INTG-001**: Provide a versioned public API.
- **INTG-002**: Use scoped credentials or OAuth.
- **INTG-003**: Sign, retry, and observe webhooks.
- **INTG-004**: Integration failure cannot corrupt core domain state.
- **INTG-005**: Isolate external providers behind adapters.

### Non-Functional Requirements

- **NFR-001 (Tenant isolation)**: Every read and write path is scoped to exactly one
  tenant, enforced server-side at the data-access layer, and tested with explicit
  tenant-mismatch cases. (Constitution Article IV.)
- **NFR-002 (Resilience)**: Core intake and management work when all LLM providers are
  unavailable. Agent failure does not corrupt issue state. (Constitution Article VI;
  INT-012; AGT-010.)
- **NFR-003 (Safety)**: Safety-related reports are flagged for urgent human attention.
  FixFlow does not claim to replace emergency services. LLM alone cannot verify
  resolution. (INT-010; VER-007.)
- **NFR-004 (Auditability)**: Every organization, membership, policy, agent, tool,
  approval, notification, and billing change is auditable with actor, time, and
  before/after. (ORG-008; AGT-005; POL-008; COM-006; BIL-002, BIL-006.)
- **NFR-005 (Determinism)**: Policy evaluation is deterministic and independently
  testable. Scheduled execution is idempotent. Usage metering is idempotent.
  (POL-010; SCH-003; BIL-002.)
- **NFR-006 (Observability)**: Structured logs, metrics, and traces for every
  request, job, agent step, and tool call. Agent run views show rationale, sources,
  decisions, and action logs — not chain-of-thought. (AGT-002; 05-system-architecture
  Reliability.)
- **NFR-007 (Accessibility)**: The public report-a-problem surface and the internal
  console meet WCAG 2.1 AA. See `design.md`.
- **NFR-008 (Performance)**: API p95 latency targets and agent run step budgets are
  set per capability in `plan.md` once concrete scale assumptions are confirmed.

### Key Entities

- **Organization**: the tenant. Owns settings, members, teams, locations, properties,
  assets, policies, vendor directory, knowledge, billing subscription.
- **User / Membership**: a user may belong to multiple organizations; a membership
  binds a user to an organization with a role and permissions.
- **Role**: default or custom; granular permissions; enforced server-side.
- **Team / Department / Location / Property / Asset**: organizational structure and
  physical inventory that issues, incidents, and work orders reference.
- **Issue**: a single report with category, priority, status, assignee, team,
  location, labels, custom fields, activity timeline, state history, attachments,
  internal notes, and reporter-visible comments. Original reporter content is
  preserved separately from AI-enriched fields.
- **Incident**: a grouping of related issues with severity, impact, affected
  locations/assets, owner, status, timeline, and summary. Closure is independent of
  linked issues.
- **Investigation**: persisted against an issue or incident; tracks objective, scope,
  status, owner, findings, evidence, hypotheses, and timeline.
- **Finding**: a material finding either cites a source or is labeled an unverified
  hypothesis; distinguish reported facts, retrieved evidence, interpretation,
  hypotheses, and confirmed findings.
- **ResolutionPlan**: versioned; contains steps, dependencies, resources/roles,
  prerequisites, risks, estimates. Approved versions are immutable. Supersession
  preserves prior plans and explains material changes.
- **WorkOrder**: assignee, team, location, asset, instructions, schedule, checklist,
  status, evidence, progress, blockers, time, costs. Internal or external assignee
  with scoped access.
- **Vendor**: tenant-isolated profile with service categories, contacts, status,
  documents. Metrics use defined, traceable calculations.
- **Communication / Notification**: internal vs. reporter-visible; in-app/email via
  adapters; notification attempts and outcomes recorded; retries avoid duplicate
  delivery.
- **KnowledgeDocument**: tenant-isolated; metadata, owner, access scope, status, and
  version; draft, review, approved, archived, superseded. Access enforced before
  content reaches a model.
- **Policy**: SLA, escalation, approval, autonomy, verification, assignment,
  notification. Versioned and audited. Evaluation deterministic and testable.
- **Schedule**: inspections, follow-ups, recurring maintenance. Durable, idempotent,
  timezone-aware with explicit DST behavior.
- **Verification**: configurable; may require evidence, reporter confirmation,
  supervisor approval, inspection, or monitoring. Records actor, time, evidence,
  decision. LLM alone cannot verify.
- **AgentRun**: run ID, tenant, triggering actor/event, objective, graph/prompt
  versions, status, autonomy policy snapshot, current node, timestamps, correlation
  IDs, budget/usage, checkpoint reference, final outcome/failure. Steps record node,
  timing, status, safe input/output references, error metadata.
- **Tool**: stable name/version, description, Pydantic input/output, required
  permission, tenant/resource scope, risk class, approval policy, timeout/retry,
  idempotency, audit event, domain-service handler.
- **Approval**: bound to exact action payload/version and expiry; material change
  requires new approval; the model cannot override deny.
- **Subscription / Usage / Invoice**: subscription state machine (trial, active,
  past-due, suspended, cancelled); usage metered by organization and category;
  entitlements enforced server-side; billing provider behind adapter.
- **Event**: stable ID, tenant, schema version, occurrence time, correlation and
  causation IDs. Consumers are idempotent. Examples: `issue.created`,
  `issue.assigned`, `issue.reopened`, `incident.created`,
  `investigation.completed`, `plan.proposed`, `plan.approved`,
  `work_order.completed`, `approval.requested`, `approval.decided`,
  `verification.completed`, `issue.closed`, `schedule.due`.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A reporter can submit a report and receive a reference ID in under 60
  seconds p95 on the public report-a-problem surface, including attachment upload.
- **SC-002**: An operator can triage a new issue (assign, set priority, post an
  internal note, post a public update) in under 90 seconds p95.
- **SC-003**: An agent run for a single-issue investigation reaches the planning node
  or pauses for human input within the configured step and time budget on at least 90%
  of runs in the curated evaluation dataset.
- **SC-004**: Tenant isolation holds: across the full service and integration test
  suite, zero cross-tenant data leaks, including search, cache, jobs, agent context,
  and analytics.
- **SC-005**: Core intake and issue management remain functional with all LLM
  providers unavailable, verified by an integration test that disables the model
  adapter and exercises the critical paths.
- **SC-006**: Agent failure does not corrupt issue state: across the agent failure
  suite (provider down, invalid output, tool validation error, permission denial,
  budget exhaustion, graph failure), zero parent-issue state corruptions.
- **SC-007**: Every acceptance criterion in this spec has at least one `A` behavior in
  the TDD test list, and every `traces` value resolves to a real criterion or
  requirement ID. (spec-kit-tdd quality bar.)
- **SC-008**: Verification policy blocks closure of 100% of issues with unmet
  mandatory checks in the verification test suite.
- **SC-009**: Policy evaluation is deterministic and independently testable: the same
  policy inputs produce the same decision across 100% of policy test cases.
- **SC-010**: Reduction in median time-to-resolution for recurring issue categories
  where knowledge capture is enabled, measured against the tenant's pre-FixFlow
  baseline. [NEEDS CLARIFICATION: baseline measurement method and target percentage
  not specified by tenant; establish per-tenant at onboarding.]

## Assumptions

- **Multi-tenant from day one**: FixFlow is deployed as a single shared instance
  serving multiple tenant organizations, not single-tenant-per-deployment. Tenant
  isolation is a foundational constraint, not a future hardening pass.
- **Operators and field workers have stable connectivity**: the internal console
  assumes desktop or tablet connectivity. A separate offline-capable field-worker
  surface is out of scope for v1. [NEEDS CLARIFICATION: is a progressive-enhancement
  offline mode required for field workers on unstable connections?]
- **Mobile responsive, not native**: the public report-a-problem surface and the
  internal console are web applications, mobile-responsive. Native mobile apps are out
  of scope for v1.
- **LLM providers are external**: model providers are accessed through replaceable
  adapters. FixFlow does not host models. The core works without any specific
  provider.
- **Object storage is external**: file storage is accessed through replaceable
  adapters. The core works against any compliant object storage.
- **Email delivery is external**: notification channels are accessed through adapters.
  In-app notifications are first-class; email is the default external channel; other
  channels are extensible.
- **Identity is FixFlow-managed in v1**: FixFlow manages users, memberships, and
  roles. SSO/SAML/OIDC federation is planned but out of scope for v1. [NEEDS
  CLARIFICATION: is SSO a launch requirement for any specific tenant?]
- **Branding is configurable**: organization branding (name, locale, timezone,
  limited visual identity) is supported per ORG-003. Deep visual re-skinning per
  tenant is out of scope; the design system in `design.md` is the consistent baseline.
- **Audit retention follows tenant policy**: audit data is retained per the tenant's
  configured retention policy and the platform's support-action audit policy.
  [NEEDS CLARIFICATION: minimum platform retention period and per-tenant maximum.]
- **Public API is versioned from v1**: `INTG-001` requires a versioned public API.
  The v1 API surface is the subset needed for integrations and webhooks, not the full
  internal API.

## TDD Test Plan (spec-kit-tdd integration)

This section is the bridge from this specification to the spec-kit-tdd loop. It is
not the test list itself — the test list (`tdd/test-list.md`) is generated by
`/speckit.tdd.plan` from the acceptance criteria below. It defines how acceptance
criteria become behaviors, what evidence each cycle must record, and the quality bar
the audit enforces.

### Acceptance criteria → behaviors

Every acceptance scenario in the User Scenarios section above is an acceptance
criterion and receives a stable ID of the form `AC-<story>-<n>` (e.g., `AC-1-1` for
User Story 1, scenario 1). Each acceptance criterion maps to at least one outer-loop
`A` behavior in `tdd/test-list.md`. Each `A` behavior is traced to its criterion and,
where relevant, to the requirement IDs it exercises.

Example mapping (the full table is generated by `/speckit.tdd.plan`):

| id  | behavior                                                          | traces          | kind    | state   | test |
| --- | ----------------------------------------------------------------- | --------------- | ------- | ------- | ---- |
| A1  | A signed-in member submits a structured report and gets a ref ID | AC-1-1, INT-001 | example | PENDING |      |
| A2  | A missing-field report triggers clarification, not discard       | AC-1-2, INT-007 | example | PENDING |      |
| A3  | A safety report is flagged and the emergency-service caveat shows | AC-1-3, INT-010 | example | PENDING |      |
| A4  | Intake succeeds with the LLM provider disabled                   | AC-1-5, INT-012 | example | PENDING |      |
| A5  | A cross-tenant issue search returns empty, not 403               | EC, ORG-007    | example | PENDING |      |

`EC` denotes an edge-case behavior. Inner-loop `U` behaviors are grouped by the
component from `plan.md` that owns them and are traced to the requirement IDs they
exercise (e.g., `ORG-007`, `POL-010`, `VER-007`).

### Test layers (per `11-testing-strategy.md`)

- **Unit**: lifecycle transitions, policy evaluation, SLA math, approval validity,
  verification requirements, idempotency, dependency validation, permissions.
- **Service**: issue creation/event emission, approval/action execution, work-order
  creation, closure verification, tool authorization, tenant scoping.
- **Integration**: real test PostgreSQL, constraints, tenant filtering, transaction
  boundaries, outbox, job durability, checkpoints, object storage adapters, API
  contracts.
- **Agent**: deterministic fake models/tools for routing, pause/resume, approval
  interrupts, retries, budgets, malformed output, permission denial, restart
  recovery. Curated evaluations for model quality. Core CI must not depend on live
  model output.
- **Frontend**: component behavior/accessibility, form validation, query states,
  permission-aware rendering, table behavior, mutation feedback/invalidation, Route
  Handler contracts.
- **E2E**: onboarding, issue submission, investigation review, plan approval, work
  execution, verification/closure, failed verification/reopen, tenant isolation.

### Case coverage

For each requirement and acceptance criterion, Given/When/Then cases MUST cover, as
applicable: success, validation failure, permission denial, tenant mismatch, stale
state/concurrency, retry/idempotency, external dependency failure, and boundary
conditions. This is the acceptance rule from `02-product-requirements.md`.

### Agent quality gates

Tool schemas are tested independently of the LLM. Adversarial actor authorization is
tested. Approval payload mutation and replay are tested. Checkpoint recovery across
process restart is tested. Loop and budget limits are tested. Tenant-filtered
retrieval is tested. Model regression evaluation runs on curated datasets.
Deterministic high-impact policy tests remain authoritative.

### Artifacts

The TDD artifacts live in the feature directory:

```text
specs/001-fixflow-platform/
├── spec.md                 (this file)
├── plan.md                 (implementation plan)
├── tasks.md                (task list, reordered by /speckit.tdd.plan)
└── tdd/
    ├── test-list.md        the plan: behaviors, traces, states
    ├── cycle-log.md        append-only evidence, one entry per cycle
    └── verification.md     the audit report, written by /speckit.tdd.verify
```

The test list is rewritten as the plan evolves. The cycle log is append-only and is
what `/speckit.tdd.verify` audits. A list without a log is a wish; a log without a
list is a diary.

### Definition of done

A requirement or acceptance criterion is done when:

1. The requirement and acceptance criteria are documented (here or in a per-feature
   spec).
2. Tests are written first for core behavior and confirmed RED for the right reason.
3. Relevant tests pass GREEN and the full suite is green.
4. Tenant and authorization cases are tested.
5. Loading and error states are handled in the UI per `design.md`.
6. Audit events and side effects are verified.
7. Docs and contracts are updated.
8. Observability is adequate.
9. No unrelated refactor was introduced.
10. Traceability is updated: every acceptance criterion has at least one `A` behavior
    in `DONE` state, and every `traces` value resolves to a real criterion or
    requirement ID.

## Open Questions / Decisions

- **OQ-001**: Is SSO/SAML/OIDC federation a launch requirement for any specific
  tenant? (Affects Assumptions and the identity module scope in `plan.md`.)
- **OQ-002**: Is an offline-capable field-worker surface required for v1, or is
  mobile-responsive web sufficient? (Affects Assumptions and `design.md` surface
  inventory.)
- **OQ-003**: What is the minimum platform audit retention period and the per-tenant
  maximum? (Affects NFR-004 and the audit module.)
- **OQ-004**: What are the concrete p95 latency and agent step-budget targets per
  capability? (Affects NFR-008 and `plan.md` Performance Goals.)
- **OQ-005**: How is the time-to-resolution baseline (SC-010) measured per tenant at
  onboarding? (Affects analytics onboarding.)
- **OQ-006**: Which integration channels beyond email and webhook are required for
  v1 (SMS, push, third-party messaging)? (Affects COM-003 adapter scope.)

These open questions are resolved by editing this spec (and the relevant source
document) directly, not by rerunning a generation step. Resolution records the
decision, the affected requirement IDs, and the impact on domain/data/API/security/
UI/tests per the SDD change-management process.
