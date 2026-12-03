# Product Blueprint

**Status:** [D] v0.1 — <YYYY-MM-DD>. Derived from <the codebase / founding
decisions>. Claims are tagged **[D]** verified, **[P]** inherited or
intended but not yet verified, **[O]** open.

> Template note: this is the contract doc. Every feature brief anchors its
> claims here. Keep it short enough to read in one sitting; detail lives in
> the domain model, security doc, and spec folders. Update it at Freeze when
> a feature changes the product's shape — one home per fact.

## What <PROJECT> is

**[D]** <Two or three sentences: the product, who it serves, the core loop.
Name the central objects.>

## Core domains

### <Domain 1 — the central object>

- **[D]** <Verified facts: models, routes, behaviors.>
- **[P]** <Intended behaviors not yet verified against code.>
- **[O]** <Open questions this domain carries.>

### <Domain 2>

- **[D]** <...>

### <Domain 3>

- **[D]** <...>

## Non-negotiables

- <Central objects: everything attaches to them; no orphaned records.>
- Authorization is server-side only (policies/gates).
- <Door 2: e.g. payments go through the payment service layer only.>
- <Door 3: your next seam and its exposure contract.>
- Every page wears the theme; mobile-first is a gate.
- <The critical surface> must feel instant.

## Stack [D]

Laravel 12 · PHP 8.2+ · PostgreSQL · Livewire v3 · Blade + Tailwind · Pest ·
Pint · PHPStan level 7. <Add decided pieces with dates: admin, real-time,
search, queues, storage, payments.>

## Open questions [O]

- <Each open question, with the spec or decision that will answer it.>

## Resolved [D]

- <YYYY-MM-DD> — <decision, one line, with where it is recorded in full.>
