# <NNN> — <Feature name> — Contract

**Status:** DRAFT (→ APPROVED)
**Date:** <YYYY-MM-DD>

> The contract is the buildable truth. Views and components may request only
> what this contract exposes. If implementation reveals a contract error,
> stop: update and reapprove this artifact before continuing.

---

## Domain services

| Method | Inputs | Outputs | Errors |
|---|---|---|---|
| <e.g. `<Service>::<method>(...)`> | <...> | <...> | <e.g. `<Exception>` → 422> |

## Routes

| Method | Path | Component/Controller | Auth |
|---|---|---|---|
| <e.g. GET> | </path> | <...> | <auth> |

## Components

| Component | Properties | Actions | Events emitted/listened |
|---|---|---|---|
| <...> | <...> | <...> | <...> |

## Validation

Every input lists its rules and the exact error for each invalid input.

| Input | Rules | Invalid → error |
|---|---|---|
| <...> | <...> | <...> |

## Authorization

**Every operation names its rule.** No operation without one.

| Operation | Actor | Rule (policy/gate) | Denied behavior |
|---|---|---|---|
| <e.g. delete record> | <owner> | <Policy::delete> | <403, no existence leak> |

## Doors touched

For each door this feature uses (see `docs/SECURITY.md`), state the
contract. Delete the rows that do not apply; keep the section.

| Door | Operations | Idempotency / state transitions | Failure / rollback | Exposure (what enters, what leaves) |
|---|---|---|---|---|
| <payments> | <...> | <idempotency key per operation> | <...> | <...> |
| <real-time> | <events> | <channels> | <degrade behavior> | <payload fields only> |
| <sensitive data> | <...> | <...> | <...> | <derived/rounded/never> |

## External integrations

| Integration | Failure behavior |
|---|---|
| <e.g. payment provider> | <...> |
| <e.g. search> | <degrade to fallback, log, alert> |
