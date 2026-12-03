# Domain Model

**Status:** [P] Stub — write before the first feature that touches schema.
Accepted schema deltas fold into this document at Freeze; this file, not the
spec folders, is the canonical home for what the schema *is*.

## How to write this doc

One section per model. For each: purpose in one sentence, key fields,
relationships, invariants (rules the code enforces), and state machines
where they exist. Tag claims [D]/[P]/[O]. When a spec's `02-schema-delta.md`
is accepted, its tables and fields land here at Freeze and the spec links
back rather than duplicating.

## Models

### <Model>

- **Purpose:** <one sentence>
- **Key fields:** <field — meaning, constraints>
- **Relationships:** <belongsTo / hasMany / ...>
- **Invariants:** <rules that must always hold; name the test that enforces
  each>
- **State machine:** <states and allowed transitions, if any>

### <Model>

- **Purpose:** <...>

## Cross-model invariants

- <Rules spanning models, each with its enforcing test.>

## Conventions

- <Naming, soft deletes, UUIDs vs integers, timestamp policy, enum policy —
  decided once, applied everywhere.>
