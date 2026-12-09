# FixFlow Design Specification

**Version**: 1.0.0 | **Created**: 2026-12-03 | **Status**: Draft
**Audience**: Product and leadership. Frontend engineers implement against the
component contracts in `plan.md` and the shadcn/ui + Tailwind baseline in
`AGENTS.md`; this document is the reviewable visual and voice identity they implement
toward.

**Reading order**: read this before any frontend UI work (per `AGENTS.md`). It is
the counterpart to `spec.md` (the WHAT and WHY) and `constitution.md` (the
non-negotiables). It does not duplicate the tech stack; it defines the experience.

## 1. Purpose

FixFlow is a civic-trustworthy operations platform: a public report-a-problem surface
that any resident can use without training, and an internal console that operators,
approvers, and administrators live in all day. The design's job is to make the product
read as a considered public service, not as a generic AI-generated dashboard.

The aesthetic reference is the GOV.UK Design System and North American municipal 311
tools: accessible high-contrast, plain-language tone, a clear typographic hierarchy, a
report-a-problem public surface that is visually distinct from the internal console,
and evidence-and-source as a first-class visual element. The product should feel like
something a city would deploy and a resident would trust, while remaining dense and
usable enough for an operator working through sixty issues a shift.

### Anti-slop principles

These principles are the negative space of the design — the things that make a UI read
as "AI-generated slop" and that FixFlow therefore avoids.

1. **No gradient mush.** No indigo-to-violet hero gradients, no aurora blobs behind
   text, no glassmorphism cards floating over blurred color. Backgrounds are flat
   surfaces with real borders. Color carries meaning (status, severity), never mood.
2. **No emoji-as-icon.** Icons are Lucide React line icons (per the tech stack), one
   stroke weight, semantic. No rocket ships, no sparkles, no 🚀⚡✨ in headings or
   buttons. The only place a non-Lucide glyph appears is an organization's configured
   branding mark.
3. **No lorem-ipsum marketing voice.** Copy is plain, specific, and operational. A
   button says "Submit report", not "Let's get this sorted ✨". An empty state says
   "No issues match these filters", not "Nothing here yet — why not create one?".
4. **No fake data in screenshots.** Wireframes and designs use realistic domain data
   (realistic issue titles, real severity values, real SLA times). Placeholder text is
   labeled as placeholder.
5. **No decorative motion.** Motion communicates state change (a row updating, an
   approval resolving, a run stepping) or it does not exist. No fade-in-up on scroll,
   no count-up animations on numbers, no hover scale on cards.
6. **No dashboards-of-everything.** A screen has one primary job. Analytics is a
   surface, not a sidebar widget on every page. The operator's home is a work queue,
   not a KPI wall.
7. **No hidden AI theater.** When the agent did something, the UI says what it did,
   which tool it called, what source it cited, and where a human can override it. No
   "AI is thinking..." spinners without a cancel. No "Smart suggestions" panels with
   unlabeled provenance.
8. **No anonymous rounded-everything.** Corner radii are deliberate: sharp on data
   tables and timelines, small radius on buttons and inputs, larger only on the public
   report surface's primary card. A system where everything is `rounded-2xl` reads as
   generated.

## 2. Brand voice and tone

FixFlow speaks plainly. The voice is the one a competent public-service desk uses:
specific, calm, and respectful of the reader's time.

- **Plain language over jargon.** "Report a problem", not "Initiate issue intake".
  "Status", not "Lifecycle state". "We sent this to the team", not "Notification
  dispatched".
- **Active voice and present tense.** "The team is reviewing your report", not "Your
  report is being reviewed by the team".
- **Specific over generic.** "Reassigned to Plumbing — East on Tue 3 Dec, 09:14 by
  Maya Chen", not "Reassigned".
- **Honest about uncertainty and limits.** When the agent proposes a hypothesis, the
  UI says "Unverified hypothesis — source: agent inference from 3 similar past
  incidents", not "Likely cause". When FixFlow cannot do something (verify resolution
  on its own, replace emergency services), the UI says so in the place the user would
  expect the capability, not buried in a help page.
- **Respectful of safety.** A safety-related report gets a clear, non-alarming
  instruction: "This looks like it may be a safety risk. If anyone is in danger, call
  your local emergency services first. FixFlow is not an emergency service."
- **Operator-appropriate density inside, public-appropriate calm outside.** The
  internal console can say "12 issues, 3 overdue, 1 approval pending" in a header. The
  public surface says "We received your report. Reference #FF-4821. The team will
  review it."

Tone does not change between success and error states. Errors state what happened,
what the user can do, and what FixFlow did about it. "We could not upload that file.
It is 18 MB; the limit is 10 MB. Your report was not submitted. Try a smaller file or
continue without the attachment."

## 3. Visual identity

### 3.1 Palette concept

The palette is a civic-slate base with one authoritative action color and a small set
of semantic status colors. The base is cool, neutral, and high-contrast; the action
color is a single deliberate blue; the status colors are the only place saturated
color appears at volume.

The intent is that a screenshot of FixFlow should be recognizable as one product
across every screen, and the only visual variety should come from status and
severity — never from decorative theming. Organization branding (per ORG-003) is
limited to a logo mark, a locale, and a timezone; tenants do not re-skin the chrome.

| Role | Concept | Used for |
| --- | --- | --- |
| Base canvas | A near-white, slightly cool surface that reads as paper, not as a dark-mode dashboard. | Default page background on both surfaces. |
| Ink | A very dark slate, not pure black, for body and heading text. | All primary text. |
| Muted ink | A mid-slate for secondary text, labels, and metadata. | Timestamps, IDs, secondary labels. |
| Hairline | A light slate border. | Card edges, table rows, dividers. Sharp, 1px, no shadows. |
| Action | One authoritative blue. | Primary buttons, links, focus rings, active selection. The only "brand" color. |
| Status: open / new | A clear blue. | New and open issues. Distinct from Action blue by usage, not hue. |
| Status: in progress | An amber. | Active work, pending approval, running agent steps. |
| Status: resolved / success | A green. | Verified resolution, approved plans, successful delivery. |
| Status: blocked / overdue / critical | A red. | Overdue SLA, failed verification, blocked steps, critical severity, denied actions. |
| Safety | A distinct high-visibility treatment (icon + color) reserved for safety-flagged reports. | Safety-related reports only. Never used decoratively. |

Color is never the only signal. Every status color is paired with a text label and a
Lucide icon, so colorblind users and screenshot readers get the same information.

### 3.2 Typography

Typography is the primary design element. The hierarchy is explicit and unfashionable
on purpose: a clear sans-serif system at a generous base size, with a monospaced face
for IDs, codes, and data that must align.

- **Headings**: a neutral grotesque sans-serif at a restrained scale. One family for
  all headings; size and weight carry the hierarchy. No display fonts, no serif
  flourishes except optionally on the public report surface's primary heading.
- **Body**: the same sans-serif at a base size that meets WCAG 2.1 AA at the default
  zoom. Line length is capped for readability on the public surface; the internal
  console may use wider lines for data density.
- **Monospace**: used for reference IDs (`FF-4821`), issue keys, schedule expressions,
  tool names, and any data that must align in tables. Never used for prose.
- **Numerals**: tabular figures in tables and metrics so columns align without
  padding hacks.

Type scale is a fixed ladder (e.g., xs / sm / base / lg / xl / 2xl), not a free
choice per screen. The same data field renders at the same size wherever it appears.

### 3.3 Layout and spacing

- **Spacing scale**: a single 4px-based scale. Every padding, margin, and gap is a
  multiple of 4. No one-off `13px` or `22px` gaps.
- **Container widths**: the public surface uses a narrow, centered column (readable
  line length). The internal console uses a wider app shell with a persistent
  left-hand navigation and a primary content region that can host data tables.
- **Density**: the internal console is dense by default — tables show many rows,
  timelines show many entries — with a comfortable density toggle for users who
  prefer fewer rows. Density is a user setting, not a per-page decision.
- **Borders over shadows**: surfaces are separated by 1px hairline borders, not
  elevation shadows. A shadow appears only on transient layered UI (a dialog, a
  popover, a command menu), never on persistent cards.
- **Alignment**: left-aligned text by default. Numeric columns are right-aligned with
  tabular figures. Centered text only for transient empty states and the public
  surface's primary heading.

### 3.4 Iconography

- **Lucide React** line icons throughout (per the tech stack). One stroke weight.
- Icons are semantic, not decorative. An icon next to a label clarifies the label; an
  icon alone is allowed only where the meaning is unambiguous and the icon has a text
  `aria-label`.
- Status icons are fixed pairs: each status has one icon and one color, used
  consistently everywhere that status appears.
- No emoji. No custom illustration set. No flat-people illustrations.

## 4. The two surfaces

FixFlow has two visually distinct surfaces. They share the design system but differ in
density, voice, and chrome. A resident should never feel they have wandered into an
operator's tool, and an operator should never feel they are using a resident's form.

### 4.1 Public report-a-problem surface

The resident-facing surface for reporting a problem and following a report's status.

- **Calm, narrow, centered.** One column, readable line length, generous vertical
  spacing. No left navigation. No operator density.
- **A single primary action per screen.** "Report a problem" on the landing; "Submit"
  on the form; "Done" on the confirmation. Secondary actions ("Save and continue
  later", "Add another attachment") are text links, not competing buttons.
- **Plain-language form.** Fields are labeled in plain language: "What's the problem?",
  "Where is it?", "How bad is it?". Required fields are marked with text ("required")
  in addition to any symbol. Help text is under the field, not in a tooltip.
- **Safety-first intake.** If a report suggests a safety risk, the UI surfaces a clear,
  non-alarming message before submission: "This may be a safety risk. If anyone is in
  danger, call your local emergency services first. FixFlow is not an emergency
  service." The report can still be submitted.
- **Confirmation with a reference.** On submit, the resident sees a confirmation
  screen with a reference ID (`FF-4821`), a plain-language summary of what happens
  next, and a link to follow status. The reference ID is the resident's handle into
  the system.
- **Follow status.** A resident can enter a reference ID and see permitted status
  updates and public incident updates — never internal notes, never other residents'
  data, never investigator hypotheses.

### 4.2 Internal console

The operator, approver, resolver, administrator, and auditor surface.

- **App shell.** Persistent left navigation organized by work, not by data model:
  "My queue", "Issues", "Incidents", "Investigations", "Plans", "Work orders",
  "Approvals", "Knowledge", "Admin", "Analytics". The top bar carries the active
  organization context switcher (per ORG-002), the user, and a global search.
- **Work-first home.** The operator's home is a prioritized work queue, not a KPI
  dashboard. Overdue and approval-pending items are surfaced at the top with their
  status color; the rest is a filterable, sortable table.
- **Master-detail.** Lists and detail live side by side or in a stacked drill-down.
  Selecting an issue in the list opens its detail without losing the list context.
- **Density and keyboard.** The console is keyboard-navigable: arrow keys move through
  lists, Enter opens detail, `Cmd/Ctrl+K` opens a command palette for navigation and
  quick actions. Operators who live in this tool all day must not need the mouse for
  routine work.
- **Contextual chrome.** The active organization context is always visible. Switching
  it is an explicit act with a visible change, because tenant context is a safety
  boundary (Constitution Article IV).

## 5. Surface inventory

Each surface below maps to a user story in `spec.md` and to the requirement IDs it
serves. A surface is a coherent screen or screen family, not a single page.

### Public surface

| Surface | Purpose | User story | Requirement IDs |
| --- | --- | --- | --- |
| Report a problem | Submit a structured or conversational report. | US1 | INT-001–INT-006, INT-009, INT-010 |
| Report confirmation | Show reference ID and next steps. | US1 | INT-008 |
| Follow a report | View permitted status updates and public incident updates. | US1, US7 | INT-008, INC-007, COM-001 |
| Public incident update | Read public updates on incidents that affect the reporter. | US7 | INC-007, COM-001, COM-005 |

### Internal console

| Surface | Purpose | User story | Requirement IDs |
| --- | --- | --- | --- |
| My queue / Operator home | Prioritized work list with overdue and approval-pending surfacing. | US2 | ISS-001, SCH-006, POL-001 |
| Issue list | Search, filter, sort, paginate issues. | US2 | ISS-001, ISS-002, ORG-007 |
| Issue detail | Activity timeline, state history, internal notes vs. reporter comments, attachments, links. | US2 | ISS-003–ISS-012 |
| Incident list & detail | Group issues into incidents; severity, impact, owner, timeline, public updates. | US2 | INC-001–INC-008 |
| Investigation | Objective, scope, findings (with sources or hypothesis label), evidence, hypotheses, timeline. | US3 | INV-001–INV-008 |
| Resolution plan review | Propose / edit / approve / reject / supersede plans; version diff. | US3 | RES-001–RES-009 |
| Approval inbox | Pending approvals with exact payload, risk class, expiry; approve/reject. | US4 | POL-003, AGT-005, RES-004 |
| Agent run view | Run status, step timeline, tool calls, approvals, failures/retries, usage/cost, outcome; no chain-of-thought. | US3, US6 | AGT-001–AGT-010 |
| Work orders | Assignee, team, location, asset, schedule, checklist, progress, evidence, costs. | US3 | WO-001–WO-008 |
| Vendor directory | Tenant-isolated vendor profiles; quotations and selection. | US5 | VEN-001–VEN-006 |
| Communications & notifications | Internal vs. reporter-visible; notification attempts and outcomes; quiet hours. | US2, US5 | COM-001–COM-007, POL-007 |
| Knowledge | Documents with status (draft/review/approved/archived/superseded), access scope, versions. | US3, US5 | KN-001–KN-008 |
| Policy admin | SLA, escalation, approval, autonomy, verification, assignment, notification; versioned and audited. | US5 | POL-001–POL-010 |
| Scheduling | Inspections, follow-ups, recurring maintenance; timezone and DST. | US2, US5 | SCH-001–SCH-006 |
| Verification | Evidence, reporter confirmation, supervisor approval, inspection, monitoring; block closure. | US3, US4 | VER-001–VER-007 |
| Org & members admin | Invite, deactivate, roles, teams, locations, properties, assets. | US5 | ORG-001–ORG-008 |
| Billing & subscription | Subscription state, usage metering, invoices, entitlements. | US5 | BIL-001–BIL-007 |
| Analytics | Issue, incident, response, resolution, SLA, recurrence metrics; exports and scheduled reports. | US6 | ANA-001–ANA-005 |
| Audit | Org/membership/policy/agent/tool/approval/notification/billing audit log. | US6 | ORG-008, AGT-005, POL-008, COM-006, BIL-002, BIL-006 |
| Integrations & API | Versioned API, scoped credentials/OAuth, webhooks. | US5 | INTG-001–INTG-005 |

## 6. Information design

These are the patterns that make FixFlow's data legible without ornament.

### 6.1 Status as the primary visual signal

Every stateful object (issue, incident, investigation, plan, work order, approval,
agent run, verification) has a status that renders as a fixed `label + icon + color`
triplet, used identically in lists, detail headers, and timelines. The triplet is the
single source of truth for that object's state; the UI never shows a state in prose
that contradicts the triplet.

### 6.2 Timelines as first-class

Activity timelines are a primary navigation element, especially for issues and agent
runs. A timeline entry shows actor, time, the action taken, and the source (human,
agent, tool, system). For agent runs, the timeline is the step graph: each node shows
its status, timing, the tools it called, and any approval it paused for. Timelines use
the monospace face for timestamps and IDs and the sans face for prose.

### 6.3 Evidence and provenance

Material findings, AI summaries, and agent-proposed actions always show their source.
A finding either cites its source record (linked) or carries an "Unverified
hypothesis" label with the inference basis. An AI summary in analytics cites the
source records it summarizes and labels any estimate. An agent-proposed action shows
the tool that produced it and the permission scope it ran under. Provenance is a
visual element (a small "source" tag with a link), not a hidden metadata field.

### 6.4 Severity and SLA

Severity is rendered with the status-color system and a label. SLA deadlines render as
a countdown that turns amber before breach and red at breach, with the absolute
deadline available on hover. Overdue items surface at the top of work queues. SLA is
never just a color; the number and the deadline are visible.

### 6.5 Empty, loading, and error states

- **Empty states** say what is empty and what the user can do: "No issues match these
  filters. Clear filters or create a new issue." No illustrations of empty boxes.
- **Loading states** show what is loading and allow cancel where the operation is
  long-running. Skeletons match the final layout shape. No full-screen spinners.
- **Error states** say what happened, what the user can do, and what FixFlow did. A
  failed mutation does not silently leave the form in a half-submitted state; the form
  stays populated and the error is shown inline.
- **Permission states** are explicit. A user who cannot take an action sees the
  control disabled with a one-line reason ("Requires `issue:assign` on this team"), not
  a hidden control they cannot find.

### 6.6 Tables and lists

TanStack Table (per the tech stack) is the data grid. Columns are sticky where
useful; the primary column (issue key, title) stays visible on horizontal scroll.
Filters are visible, not hidden behind a "Filters" popover that defaults closed.
Sorting is indicated with an icon and a direction. Pagination is at the bottom with a
page-size control. Bulk actions are available where policy permits and always confirm
destructive bulk actions.

## 7. Interaction and motion

- **Motion communicates state change or is absent.** A row that updates slides
  briefly to signal the change. An approval that resolves animates from "pending" to
  "approved". A run that steps animates the step's status change. Nothing animates on
  initial page load except a brief skeleton-to-content transition.
- **No decorative motion.** No fade-in-up on scroll, no count-up on numbers, no hover
  scale on cards, no parallax.
- **Feedback is immediate and local.** A mutation shows its pending state on the
  control that triggered it, not in a global toast that the user has already stopped
  looking at. A global toast is used only for system-wide or async completion
  ("Background export ready").
- **Destructive actions confirm inline.** Closing an issue with unmet verification,
  cancelling a work order, superseding an approved plan, and deactivating a member all
  confirm inline with the reason field visible (these actions require a reason per
  ISS-007, WO-005, RES-009).
- **Keyboard-first in the console.** `Cmd/Ctrl+K` command palette. Arrow-key
  navigation in lists. `Enter` to open. `Esc` to close. `?` for keyboard help.

## 8. Accessibility

FixFlow targets WCAG 2.1 AA on both surfaces. The public report-a-problem surface
targets the higher standard expected of public services.

- **Color is never the only signal.** Every status color is paired with a text label
  and an icon.
- **Contrast.** Body text, labels, and status colors meet AA contrast against their
  backgrounds. The palette is chosen so that status colors remain distinguishable for
  the common color-vision deficiencies.
- **Keyboard.** Every interactive element is reachable and operable by keyboard with a
  visible focus ring (the Action blue). Focus order follows visual order.
- **Forms.** Every field has a visible text label. Required fields are marked with
  text. Error messages are associated with their field and announced. Help text is
  near the field, not in a tooltip that disappears.
- **Assistive tech.** Status triplets, timelines, and agent run steps use appropriate
  ARIA roles so that a screen reader user gets the same state information a sighted
  user gets.
- **Motion sensitivity.** The product respects `prefers-reduced-motion`; the small
  state-change animations are suppressed and content appears immediately.
- **Plain language.** The public surface is written at a plain-language standard
  suitable for a general audience. Operators get operational shorthand; residents do
  not.

## 9. Organization branding (per ORG-003)

Organization branding is supported but bounded, so that the design system stays
consistent across tenants.

- **Configurable**: organization name, locale, timezone, a logo mark (used in the
  header and on the public surface), and a primary contact for the tenant.
- **Not configurable**: the layout, the type system, the color system, the component
  library, the icon set. A tenant cannot re-skin the chrome, swap the font, or change
  the status colors. This keeps FixFlow recognizable, auditable, and accessible across
  tenants, and prevents the design from drifting into tenant-specific AI-slop.
- **Locale and timezone** affect language and time display, not layout. Date and time
  render in the organization's timezone with explicit DST behavior (per SCH-004).

## 10. What we avoid (anti-slop checklist)

Before a screen ships, it is checked against this list. A screen that fails any item
goes back to design.

- [ ] No indigo/violet/pink gradients, aurora blobs, or glassmorphism.
- [ ] No emoji as icons. Only Lucide line icons.
- [ ] No "Smart" or "AI" labels without provenance. Every agent output shows its
      source or hypothesis label.
- [ ] No fake data in designs or screenshots.
- [ ] No decorative motion. Motion only for state change.
- [ ] No KPI wall as a home screen. Operator home is a work queue.
- [ ] No `rounded-2xl` on everything. Radii are deliberate.
- [ ] No shadows on persistent cards. Hairline borders separate surfaces.
- [ ] No centered text in dense data layouts. Left-aligned prose, right-aligned
      numerals.
- [ ] No status conveyed by color alone. Label + icon + color.
- [ ] No hidden controls for permission-denied actions. Disable with a reason.
- [ ] No "Lorem ipsum" marketing copy in product UI. Plain, specific, operational.
- [ ] No chain-of-thought in the agent run view. Rationale, sources, decisions, logs.
- [ ] No claim that FixFlow replaces emergency services. Safety caveat where expected.

## 11. Relationship to other documents

- **`spec.md`** — defines the WHAT and WHY; the user stories and acceptance criteria
  this design serves.
- **`constitution.md`** — Articles IV (tenant isolation), V (untrusted content), and
  VI (core works without model) directly shape this design: tenant context is always
  visible, agent output is always provenance-labeled, and the UI never implies the
  agent is the system.
- **`plan.md`** — the component contracts, the Tailwind/shadcn implementation, and the
  exact token values that realize this design.
- **`tasks.md`** — the per-surface implementation tasks, ordered test-first.
- **`AGENTS.md`** — the tech stack baseline (Next.js App Router, TypeScript, Tailwind,
  shadcn/ui, Lucide React, Axios, Zod, Zustand, TanStack Query, TanStack Table) this
  design assumes.
