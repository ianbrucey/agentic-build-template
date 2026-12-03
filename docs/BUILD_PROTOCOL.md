# Build protocol

**Status:** [D] Decided <YYYY-MM-DD> — the standing build protocol for
<PROJECT>.
**Purpose:** Agent-first build discipline: requirements become approved,
testable, conflict-resistant work without breaking production.

## Decision summary

<PROJECT> adopts this sequence:

> system decisions → approved feature brief → repository archaeology →
> schema/contract/fixtures/UI artifacts → atomic tickets → isolated execution →
> independent review → green gates → merge (production deploy) → smoke test →
> freeze and record lessons

The most important rule is: **agents do not begin from a conversation or a
feature name. They begin from an approved contract with binary verdicts.**

Once the product is live, every state carries one extra question the
greenfield version of this protocol never needed: *"what happens to
production and its data if this ships?"*

---

## 1. Protocol foundations

### Adopt unchanged

- **No brief, no work.** Every meaningful feature starts with an approved
  strategic brief.
- **Claims have binary verdicts.** Each capability is paired with a named
  test or other yes/no proof.
- **Archaeology before design.** Agents classify existing code as REUSE,
  EXTEND, NEW, or CONFLICT before proposing implementation.
- **Contracts before code.** Routes, service interfaces, data fields,
  authorization requirements, error behavior, events, and outputs are settled
  before tickets.
- **Fixtures before logic.** Test scenarios exist before implementation so
  agents build against the same facts.
- **Backend-out tickets.** Schema and domain seams precede transport, UI, and
  integration work.
- **Tests ship with each ticket.** A feature is not complete because it runs;
  it is complete when its verdicts are green.
- **Architecture laws are executable.** Critical boundaries are enforced by
  tests, not prose alone.
- **One home per fact.** Decisions, schema, contracts, and lessons each have a
  canonical location.
- **Complex bug fixes require a guard.** Every significant fix ends with a
  regression test, architecture test, or recorded rule.
- **Parallel work requires disjoint ownership.** Shared files and integration
  points belong to an orchestrator.

### The launch switch (greenfield → brownfield)

A new repo has no users and no data to protect, so it starts in **pre-launch
mode**. The switch flips on launch day and never flips back.

**Pre-launch mode** (until first real users):

- Migrations may be breaking; no backfill plan required.
- Hot-path refactors may ship as atomic cutovers without a flag/percentage
  rollout.
- Still in force: migrations run cleanly on deploy, contract changes update
  every consumer in the same change, and the post-merge smoke test.

**Brownfield rules** (from launch day — record the date here: <launch date>):

- **Migrations are backward-compatible.** Additive first; renames and drops
  ship with a data/backfill plan in the brief. No migration may orphan
  production data.
- **No breaking contract changes without a migration path.** If an API,
  event, or broadcast payload changes shape, the brief states who consumes
  the old shape and how the cutover happens.
- **Hot-path refactors ship behind a rollout plan.** Critical-path refactors
  state their rollout (flag, percentage, or atomic cutover) in the brief —
  never as drive-by rewrites.
- **Production data is never a fixture.** Fixtures are synthetic. If a bug
  only reproduces with production-shaped data, the archaeology doc describes
  the shape and the fixture synthesizes it.
- **Merge = production deploy.** Post-merge smoke test is mandatory (the
  critical path in `AGENTS.md`). If the smoke test fails, the merge is
  reverted, not patched forward under pressure.

### Doors: name your non-negotiable seams

Every project has seams that must never be bypassed. Declare yours in
`AGENTS.md` and `docs/SECURITY.md`, route all traffic through one layer each,
and enforce each door with an architecture test (§4). Three doors apply to
almost every app; adopt them verbatim, then add your own:

1. **Authorization:** one policy layer decides, server-side only. Components
   never gate data client-side.
2. **Money:** application code calls the payment provider only through the
   payment service; money movement is idempotent and auditable.
3. **Secrets and PII:** no log, queue payload, broadcast, or error message
   carries secrets, tokens, or sensitive user data unless the contract
   explicitly permits it.

Project-specific doors follow the same shape: <e.g. location queries only
through the spatial layer; file uploads only through the storage service;
search only through the search service; broadcasts only through authorized
channels>. For each door, the contract states what enters, what is derived,
and what may leave (the exposure contract).

### Do not copy

- entities, roles, fixtures, UI branding, or roadmaps from other projects;
- assumptions that the theme can be dropped for a "cleaner" look — the theme
  is standing law;
- a package or pattern merely because another project uses it;
- any feature-specific decision without confirming it against
  `docs/PRODUCT_BLUEPRINT.md` and the architecture decisions.

---

## 2. Two planning layers

### System layer: standing law

The repository holds a small set of authoritative documents under `docs/`:

```text
docs/
  PRODUCT_BLUEPRINT.md   [D] — the contract
  DOMAIN_MODEL.md        [D] — models, relationships, invariants
  SECURITY.md            [D] — actors, doors, authorization matrix
  UI_STANDARDS.md        [D] — theme, mobile-first, mockup discipline
  BUILD_PROTOCOL.md      [D] — this document
  PLANNING_PROTOCOL.md   [D] — per-feature lifecycle
  (roadmap)              [D] — lives in §7 of this document
```

Each decision is tagged:

- **[D] Decided** — agents may build against it.
- **[P] Proposed** — available for review, not implementation authority.
- **[O] Open** — work that depends on it stops or explicitly defers it.

### Feature layer: one folder per capability

```text
specs/<NNN>-<feature-slug>/
  00-brief.md
  01-archaeology.md
  02-schema-delta.md
  03-contract.md
  04-fixtures.json
  05-ui-mockup.html
  05-ui.md
  06-plan.md
  decisions.md
  07-evidence/
  08-retrospective.md
```

Not every feature changes every layer. A no-schema feature marks the schema
delta "none" with reasons. A backend-only feature marks UI artifacts "not
applicable." Files remain present so omissions are explicit rather than
accidental.

---

## 3. Feature lifecycle

### State 1 — Strategic brief

The orchestrator drafts `00-brief.md`. The builder reviews it and adds risks;
the product owner approves it.

Required sections:

1. **Goal:** one sentence describing the user outcome.
2. **Claims:** capability, verdict, and blueprint anchor.
3. **Governing decisions:** links to system documents and relevant
   [D]/[P]/[O] items.
4. **Production impact:** what changes for live users and their data;
   rollback plan. (Pre-launch: state "pre-launch mode" and the rollback is
   the revert.)
5. **Security classification:** affected actors, data classes, and required
   audit points.
6. **Evidence:** fixtures, known examples, and source requirements.
7. **Pre-mortem:** likely failure, assumption, unknown, and mitigation.
8. **Non-goals:** explicit exclusions.
9. **Approval:** status, approver, and date.

A builder never writes the verdict that will judge its own work. The planner
owns verdicts; the builder may challenge them before approval.

### State 2 — Repository archaeology

`01-archaeology.md` answers:

- What already exists?
- What is reusable, extendable, new, or conflicting?
- Which architectural doors must the feature use?
- Which files will change, and who owns them?
- What is the baseline test, style, static-analysis, and build status?
- Which version-matched framework documentation was checked?
- **What does production do here today?** (routes, jobs, and queues the
  feature touches — no surprises at deploy time. Pre-launch: "no production
  yet.")

The artifact ends with a **files-to-touch table** and a list of protected
files the feature must not edit.

### State 3 — Council artifacts

These are produced in order because each constrains the next.

#### Schema delta

`02-schema-delta.md` states tables, fields, indexes, foreign keys,
constraints, and migration order against the domain model. Every change
states its compatibility story: additive, backfilled, or breaking (with plan;
breaking is free only in pre-launch mode).

#### Contract

`03-contract.md` defines:

- domain service methods and DTOs;
- routes, requests, component properties/actions, events, and jobs;
- input validation and the expected error for every invalid input;
- authorization rule for every operation;
- for each door the feature touches: idempotency and state transitions
  (money), channel names and payload shape (real-time), what enters and what
  may leave (sensitive data);
- data returned to each actor and data that must never appear;
- external integration failure behavior.

Views and components may request only what the contract exposes.

#### Fixtures

`04-fixtures.json` contains one canonical scenario for normal operation plus
adversarial cases. Fixtures must include unauthorized users, malformed
inputs, and the domain's adversarial states (expired, sold-out, failed,
out-of-scope) when relevant.

Use one definition only: either the JSON is loaded by test helpers/seeders or
the code fixture is canonical and the spec points to it. Do not maintain two
hand-written copies.

#### UI mockup and UI specification

A feature that adds or changes a screen requires a self-contained
`05-ui-mockup.html` showing:

- each permitted actor's view;
- empty, loading, validation, denied, conflict, and success states;
- realistic data volume (a full list, not three rows);
- destructive-action confirmation;
- **390px mobile layout first**, then desktop;
- the theme — the mockup must look like the product, not a wireframe;
- synthetic data only.

`05-ui.md` maps mockup sections to components and records any approved
deviation. The product owner approves the mockup before ticket planning.
After approval, UI changes require an updated mockup and renewed approval.

### State 4 — Implementation plan

`06-plan.md` divides the work into atomic, backend-out tickets:

> baseline → migration → model/policy/service → routes/components/events →
> views → integration → evidence/freeze

Each ticket names files, inputs, dependencies, acceptance tests, and
forbidden edits. A ticket is complete only when its own verdict and the
standing architecture/style gates are green.

Prefer a few independently testable tickets over many tiny tickets that
cannot stand alone.

### State 5 — Execution

Builders execute tickets in order. Each agent prompt must be self-contained
and include:

- the ticket text;
- relevant contract and fixture sections;
- applicable standards;
- file ownership and forbidden files;
- required tests and commands;
- the production reminders for touched data (impact, rollback);
- the instruction to stop on an unresolved [O] item.

Agents do not receive vague assignments such as "make it faster."

### State 6 — Review, merge, and production deploy

- Work occurs in `feat/<slug>` branches.
- The builder does not approve its own merge.
- Gates run green: tests, style, static analysis, asset build.
- Merge occurs only after required checks and review are green.
- Merge to `main` deploys to production.
- **Post-merge smoke test is mandatory:** <your critical path>. On failure:
  revert first, diagnose second.
- Human review checks layout, workflow, and anything whose quality is not
  reducible to assertions (the theme has to *feel* right).

### State 7 — Freeze

At Freeze:

- accepted schema changes move into `DOMAIN_MODEL.md`;
- new UI primitives move into `UI_STANDARDS.md` (and the pattern library);
- new security rules become architecture or matrix tests;
- decisions made during execution go into `decisions.md`;
- complex lessons go into the dev journal;
- `07-evidence/` contains verdict output and approved mockups;
- `08-retrospective.md` records what should change before the next feature.

One fact must have one canonical home. Freeze should link rather than
duplicate.

---

## 4. Standing gates

### Authorization matrix

Authorization coverage is a dataset-driven test over:

> actor × membership/role × resource state × action

Each cell asserts allow or deny, the expected HTTP/component behavior without
existence leakage, and the absence of restricted strings in rendered output.
`laravel/README.md` carries a skeleton.

### Architecture laws (executable)

Each door (§1) gets an architecture test that fails when code bypasses it.
Standing set:

1. **Server-side authorization:** one policy layer decides; components never
   gate data client-side.
2. **Money:** application code calls the payment provider only through the
   payment service; money movement is idempotent.
3. **Storage:** file uploads go through the storage service; no local disk
   paths in production code.
4. **Real-time:** broadcasts go through authorized channels only; payloads
   contain no more than the contract allows.
5. **Routes:** authenticated-by-default, with explicit public exceptions.
6. **Secrets and PII:** no log, queue payload, broadcast, or error message
   carries secrets, tokens, or sensitive user data unless the contract
   explicitly permits it.
7. **<Project doors: add yours here, each with its test.>**

Names and interfaces are finalized in `docs/SECURITY.md` before tests lock
them.

### Quality gates

For every ticket:

```bash
php artisan test
vendor/bin/pint --test
```

For every feature and before merge:

```bash
php artisan test
vendor/bin/pint --test
vendor/bin/phpstan analyse
npm run build
```

CI runs the same gates on every pull request. A failing test is fixed at the
cause. An assertion is never weakened merely to obtain green status; if a
governing decision changed, update the decision first and then the test.

---

## 5. Testing strategy

### Layer 1 — Pure unit tests

Policy decisions, date/expiry math, state transitions, threshold and window
calculations, pricing math.

### Layer 2 — Service and integration tests

Payment intents and webhooks, storage uploads, broadcast delivery, search
indexing, notifications, scheduled jobs.

### Layer 3 — HTTP feature tests

Every route: happy path, validation, guest behavior, authorization denial,
cross-user denial, expired/invalid-state behavior, and restricted-string
leak checks.

### Layer 4 — Component tests

Stateful forms, feeds, multi-step flows, permission-sensitive rendering,
theme layout presence.

### Layer 5 — Browser journeys

Keep a small stable set covering the critical path end to end (the smoke
path, automated where practical).

### Layer 6 — Architecture tests

Executable enforcement of the doors listed above.

### Layer 7 — Schema tests

Indexes, foreign keys, unique constraints, and migration compatibility —
every migration must run cleanly against a production-shaped schema (in
pre-launch mode: against a fresh schema).

---

## 6. Agent swarm protocol

Parallel execution is allowed only when file ownership and contracts are
disjoint.

### Required controls

1. **One orchestrator:** owns planning, shared interfaces, integration, and
   final verdicts.
2. **One branch per feature:** never place two builders in the same working
   tree.
3. **Approved contracts first:** parallel work starts only after shared
   interfaces are frozen.
4. **Ownership map:** every wave lists agent-owned directories and
   orchestrator-owned files.
5. **Shared files are protected:** route registration, service-provider
   bindings, shared layouts, core enums, and migration ordering belong to the
   orchestrator unless explicitly delegated.
6. **Integration tickets are explicit:** a "droppable" component is not
   silently wired into another agent's page.
7. **Independent review:** the builder does not certify its own merge.
8. **Gates are the referee:** local success does not override merged-branch
   gates.
9. **No opportunistic cleanup:** baseline debt is either scoped into the brief
   or left alone.
10. **Stop on contract drift:** if implementation reveals a contract error,
    update and reapprove the relevant artifact before continuing.
11. **Live app, live caution:** parallel waves never touch the same migration
    sequence or the same hot path in one wave.

### Example ownership map

| Worker | Owns | Must not edit |
|---|---|---|
| <Domain A> | <its models, services, components> | <other domains> |
| <Domain B> | <...> | <...> |
| Infrastructure | CI, deploy scripts, tooling | domain behavior |
| Orchestrator | shared routes, bindings, integration | feature internals |

The actual first wave should remain smaller than this example until the base
repository, namespaces, and architecture tests are stable.

---

## 7. Roadmap

### Phase 0 — Foundation and tooling

Protocol docs, spec template, dev journal, CI green on a trivial branch,
`DOMAIN_MODEL.md` and `SECURITY.md` written from the stubs, smoke path
confirmed against the deploy target.

**Exit verdict:** a trivial branch passes all gates and the smoke test.

### Roadmap — [D] approved by the owner <YYYY-MM-DD>

One spec per workstream, one at a time, each with its own discussion and
decisions before its brief.

| Order | Spec | Workstream | Notes |
|---|---|---|---|
| 1 | 001 | <first workstream> | <before launch / after launch> |
| 2 | 002 | <...> | <...> |

**Exit verdict (each spec):** its claims' verdicts are green and the
post-merge smoke test passes.

---

## 8. Approval checklist before the build program starts

- [ ] Product blueprint v0.1 reviewed.
- [ ] PHPStan level 7 baseline generated and green.
- [ ] CI workflow operational (Pint → PHPStan → Pest).
- [ ] `DOMAIN_MODEL.md` and `SECURITY.md` written and approved.
- [ ] Smoke-test procedure confirmed against the deploy target.
- [ ] First feature brief has verdicts written by the orchestrator and
      approved by the product owner.

## 9. Development journal

Use this journal structure:

```text
dev-journal/
  bug-fixes/
  domain-knowledge/
  progress/
```

- **Bug fixes:** symptom → root cause → fix → guard. No guard, no completed
  fix.
- **Domain knowledge:** topic-named, durable findings not already in formal
  docs.
- **Progress:** done → in progress → next → decisions and open threads.

Formal decisions stay in the system and feature documents; the journal links
to them rather than replacing them.
