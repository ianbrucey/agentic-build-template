# Opinionated Build Template

The development conventions from FunLynk (`ianbrucey/Funlynk-final`), ported
into a template so every new repo starts with the same discipline: brief-first
features, binary verdicts, archaeology before design, contracts before code,
fixtures before logic, backend-out tickets, gates that referee merges, and a
smoke test after every production deploy.

This is an opinionated template. It does not try to be neutral. It encodes one
way of building, proven on a live app, and it expects you to argue with it in
writing (decision tags, below) rather than drift from it silently.

## The one-paragraph version

Agents do not begin from a conversation or a feature name. They begin from an
approved contract with binary verdicts. Every meaningful feature moves through
brief → archaeology → schema/contract/fixtures/UI artifacts → atomic tickets →
isolated execution → independent review → green gates → merge → smoke test →
freeze. Claims carry named yes/no tests. Decisions are tagged **[D]** decided
(law), **[P]** proposed (reviewable, not authority), **[O]** open (work
depending on it stops). A builder never approves its own merge and never
writes the verdict that judges its own work. A failing test is fixed at the
cause; an assertion is never weakened merely to obtain green.

## How to adopt this template

**New repo:** use GitHub's "Use this template" button (or copy this tree into
a fresh repo), then work the adoption checklist below.

**Existing repo:** copy `AGENTS.md`, `docs/`, `specs/_template/`,
`dev-journal/`, and `.github/` in, then work the same checklist. Do not copy
the protocol halfway: a brief requirement without the gates, or gates without
verdicts, decays into ceremony.

### Adoption checklist (do these in order)

1. **Name the product in `AGENTS.md`.** Replace every `<PROJECT>` and
   `<...>` placeholder. Write the non-negotiables: the central objects, and
   your **doors** (see below).
2. **Write `docs/PRODUCT_BLUEPRINT.md` v0.1.** The contract doc: what the
   product is, its core domains, its non-negotiables, its stack. Tag claims
   [D]/[P]/[O]. Verify [D] claims against code or mark them [P].
3. **Declare your doors.** A door is a non-negotiable seam: authorization,
   money movement, file storage, location, real-time, secrets. For each door:
   one service layer owns it, everything else goes through that layer, and an
   architecture test enforces it. `docs/SECURITY.md` and `laravel/README.md`
   show the shape with worked examples.
4. **Set the launch switch.** New repos start in **pre-launch mode**:
   breaking migrations and atomic cutovers are allowed because there is no
   user data to protect. Record the launch date in `docs/BUILD_PROTOCOL.md`
   when it happens; the brownfield rules switch on that day and stay on.
5. **Write your smoke path.** Replace the placeholder critical path in
   `AGENTS.md` and `laravel/smoke-test-checklist.md` with your product's
   login-to-value journey. Every merge to `main` runs it.
6. **Make the gates real.** CI (`.github/workflows/tests.yml`) runs Pint →
   PHPStan level 7 → Pest, plus the asset build. On day one, run the gates on
   a trivial branch and paste the output into `specs/000-foundation/` as the
   exit verdict: a trivial branch passes all gates and the smoke test.
7. **Write `docs/DOMAIN_MODEL.md` and `docs/SECURITY.md`** from the stubs
   before the first feature that touches schema or restricted data.
8. **First feature:** copy `specs/_template/` to `specs/001-<slug>/` and run
   the lifecycle in `docs/PLANNING_PROTOCOL.md`. One spec at a time.

## What's in here

| Path | What it is |
|---|---|
| `AGENTS.md` / `CLAUDE.md` | Agent handoff: product summary, non-negotiables, decision tags, gates, working rules. Exact mirrors; update both or neither. |
| `docs/PRODUCT_BLUEPRINT.md` | The contract. Product definition and standing law, decision-tagged. |
| `docs/BUILD_PROTOCOL.md` | Build discipline: foundations, lifecycle, gates, testing strategy, swarm protocol, launch switch. |
| `docs/PLANNING_PROTOCOL.md` | Per-feature lifecycle: brief → archaeology → council artifacts → plan → execution → freeze. |
| `docs/UI_STANDARDS.md` | UI law: one shell, theme discipline, mobile-first gate, mockup rules, states, performance, accessibility. |
| `docs/DOMAIN_MODEL.md` | Stub: models, relationships, invariants. Schema deltas fold in at Freeze. |
| `docs/SECURITY.md` | Stub: actors, doors, authorization matrix, data classes. |
| `specs/_template/` | The per-feature artifact templates (00-brief through 08-retrospective). |
| `dev-journal/` | Bug fixes (symptom → root cause → fix → guard), domain knowledge, progress. |
| `.github/workflows/tests.yml` | CI: Pint → PHPStan 7 → Pest on PostgreSQL, plus asset build. |
| `.github/pull_request_template.md` | Merge checklist: verdicts, gates, smoke test, freeze items. |
| `pint.json`, `phpstan.neon`, `.editorconfig` | Style and static-analysis configuration, explicit rather than default. |
| `laravel/` | Laravel wiring: composer scripts, architecture-test examples, authorization-matrix skeleton, smoke-test checklist. |

## What ported, what generalized, what stayed behind

**Ported as-is** (the discipline): decision tags; no brief, no work; claims
with binary verdicts; archaeology REUSE/EXTEND/NEW/CONFLICT; contracts before
code; fixtures before logic; backend-out atomic tickets; gates per ticket and
per feature; never weaken an assertion; builder never approves its own merge;
merge = deploy + mandatory smoke test, revert before patching forward; the
agent swarm protocol; the dev journal; the Commandments.

**Generalized** (same rule, project fills in the specifics):

- FunLynk's galaxy theme → **theme discipline**: one shell component, the
  theme is law, mockups must look like the product. Your theme goes in
  `docs/UI_STANDARDS.md` §1.
- FunLynk's spatial/payment layers → **the doors pattern**: name your seams,
  route everything through one layer each, enforce with architecture tests.
  The template ships three doors that apply to almost every app (server-side
  authorization, money through one idempotent service, no secrets or precise
  locations in logs/payloads) plus the shape for adding your own.
- FunLynk's radius contracts → **data-exposure contracts**: whatever your
  sensitive data is, the contract states what enters, what is derived, and
  what may leave.
- The smoke path (login → feed → post → event → checkout) → a checklist
  template; each product writes its own critical path.
- The pre-pilot relaxation ([D] 2026-10-11 in FunLynk) → **the launch
  switch**: pre-launch mode until first real users, brownfield rules after.

**Stayed behind** (FunLynk-specific): posts/events/groups domain model, the
galaxy visual identity, PostGIS radius numbers, the roadmap, Stripe Connect
host onboarding specifics, legacy directories. The template mentions payments
and location only as worked examples of doors.

**One deliberate upgrade:** FunLynk runs Pint on defaults (no `pint.json`) and
its docs still tag PHPStan/CI as [P] even though CI runs them. The template
ships an explicit `pint.json` (Laravel preset) and treats PHPStan level 7 +
CI as standing gates from day one. Style and static analysis are decisions,
not accidents.

## The stack assumption

The protocol core (`docs/`, `specs/`, `dev-journal/`) is stack-agnostic. The
wiring layer assumes Ian's stack: Laravel 12, PHP 8.2+, PostgreSQL, Livewire
v3, Blade + Tailwind, Pest, Pint, PHPStan. On another stack, keep the docs
and swap the gate commands and CI steps for equivalents; the lifecycle does
not change.

## Living rule

Refinements are recorded in the relevant doc with a date and a decision tag.
If a rule here ever conflicts with a non-negotiable in `AGENTS.md`, `AGENTS.md`
wins. When a project outgrows a rule, change the rule in writing; do not let
practice drift away from the docs, because the docs are what the next agent
reads.
