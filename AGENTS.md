# AGENTS.md — <PROJECT>

Agent handoff for this repository. Read this first, then the docs in the table
below. This file and `CLAUDE.md` are exact mirrors — update both or neither.

> Template note: replace every `<...>` placeholder during adoption (see
> `README.md` → Adoption checklist), then delete this note.

## What <PROJECT> is

<One paragraph: the product, who it serves, and the central objects. Name the
objects everything else attaches to. Example shape: "X is a <kind> app:
<primary object> and <secondary object> are the central objects; every
<reaction/record/transaction> attaches to one of them. There is no orphaned
<content>.">

<Deployment facts: where production runs, what a merge to `main` does, and
which checkouts/environments are NOT production.>

## Read these first (all in `docs/`)

| Doc | Why |
|---|---|
| `PRODUCT_BLUEPRINT.md` | **The contract.** The product definition; system-level standing law. |
| `BUILD_PROTOCOL.md` | Build discipline: planning layers, feature lifecycle, gates, swarm controls. [D] is law; [O] stops work. |
| `PLANNING_PROTOCOL.md` | How features move: brief → archaeology → council artifacts → plan → execution → freeze. |
| `UI_STANDARDS.md` | UI/UX standards: theme, mobile-first gate, mockup discipline. Law for every screen. |
| `DOMAIN_MODEL.md` | Models, relationships, invariants. Schema deltas fold in at Freeze. |
| `SECURITY.md` | Actors, doors, authorization matrix, data classes. |

## Non-negotiables (get these wrong and nothing else matters)

- **<Central objects> are the central objects.** <Everything attaches to
  them; no orphaned records/content.>
- **Authorization is enforced ONLY server-side.** Policies and gates decide;
  nothing client-side ever gates data. Every operation on restricted content
  names its authorization rule.
- **<Door 2 — e.g. Money moves through the payment service layer only.>
  Controllers and components never call the provider directly. Money movement
  is auditable and idempotent.>
- **<Door 3 — your next seam: storage, location, search, real-time. One layer
  owns it; no hand-rolled equivalents; exposure contracts are law.>
- **Every page wears the theme.** <One shell component; no exceptions. See
  `UI_STANDARDS.md`.>
- **Mobile-first is a gate, not a suggestion.** Every screen is designed and
  verified at 390px width first; desktop is the enhancement.
- **<The critical surface> must feel instant.** <Name the surface users hit
  first. Bulky, slow rendering there is a defect, not a style choice.>

## Decision tags

Every standing doc tags claims **[D]** decided / **[P]** proposed / **[O]**
open.

- **[D]** is law — buildable.
- **[P]** is reviewable, not implementation authority.
- **[O]** is an open question. **Never guess on [O]** — record it as an open
  question; work depending on it stops or explicitly defers it.
- Record every decision with its date.

## Stack (decided)

Laravel 12 · PHP 8.2+ · PostgreSQL · Livewire v3 · Blade + Tailwind · Pest ·
Pint · PHPStan level 7. <Add or strike: admin surface, real-time, search,
queues, storage, payments — each as a [D] with a date.>

## Quality gates

For every ticket: `php artisan test` green · `vendor/bin/pint --test` clean.

For every feature and before merge: full `php artisan test` · Pint ·
PHPStan level 7 · `npm run build` · the architecture test suite green.
CI (`.github/workflows/tests.yml`) runs the same gates on every PR.

A failing test is fixed at the cause. **An assertion is never weakened merely
to obtain green** — if a governing decision changed, update the decision doc
first, then the test.

## Working rules

- **Features follow `docs/PLANNING_PROTOCOL.md`.** No code before the brief is
  approved.
- **UI changes need an approved mockup first.** Mockups are raw single-file
  HTML (`05-ui-mockup.html` in the spec folder), theme baked in, 390px and
  desktop layouts, synthetic data only. The product owner approves before
  tickets are planned; post-approval UI changes need a mockup update +
  re-approval.
- **Tests ship with every feature.** `php artisan test` green before a task
  is done.
- **Search official version-matched docs before building complex framework
  features.** For anything beyond plain CRUD (policies, queues, broadcasting,
  payments, search), read the version-matched docs first and cite the URL.
  Never code framework APIs from memory.
- **Production rules follow the launch switch** (`docs/BUILD_PROTOCOL.md`):
  pre-launch mode allows breaking migrations and atomic cutovers; from launch
  day, migrations are backward-compatible, breaking contract changes ship
  with a migration path, and hot-path refactors ship behind a rollout plan.
- **Roadmap is decided** (`docs/BUILD_PROTOCOL.md` §7): <ordered spec list>.
  One spec at a time.
- **Keep the dev journal** (`dev-journal/`): `bug-fixes/` (symptom → root
  cause → fix → the recurrence guard), `domain-knowledge/` (topic-named),
  `progress/` (done / in progress / next / decisions). Scan it before
  starting work.
- Work happens in `feat/<slug>` branches. The builder never approves its own
  merge. `main` deploys to production — treat every merge as a production
  deploy: run the smoke test (<your critical path>) after merge. On failure:
  revert first, diagnose second.
