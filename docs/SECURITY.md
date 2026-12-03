# Security

**Status:** [P] Stub — write before the first feature that touches restricted
data. This document finalizes the doors and the authorization matrix; the
architecture tests then lock them.

## Actors

| Actor | Who they are | How they authenticate |
|---|---|---|
| guest | <unauthenticated visitor> | — |
| <user> | <...> | <...> |
| <admin> | <...> | <...> |

## Doors

One section per door (see `BUILD_PROTOCOL.md` §1). For each: the owning
layer, what may call it, what must never bypass it, and the architecture
test that enforces it.

### Authorization

- **Owning layer:** policies/gates, server-side only.
- **Rule:** every operation on restricted content names its rule in the
  feature contract. Denied behavior never leaks existence.
- **Enforced by:** authorization matrix test + architecture test.

### Money (if applicable)

- **Owning layer:** the payment service.
- **Rule:** controllers and components never call the provider directly.
  Money movement is idempotent (idempotency keys per operation) and auditable
  (every movement writes a record).
- **Enforced by:** architecture test + service tests for state transitions
  and webhook handling.

### Secrets and PII

- **Rule:** no log, queue payload, broadcast, or error message carries
  secrets, tokens, or sensitive user data unless a contract explicitly
  permits it. Sensitive data exposure contracts state what enters, what is
  derived, and what may leave.
- **Enforced by:** architecture test + restricted-string leak checks in
  feature tests.

### <Your next door>

- **Owning layer:** <...>
- **Rule:** <...>
- **Enforced by:** <...>

## Authorization matrix

The matrix is a dataset-driven test: actor × membership/role × resource
state × action → allow/deny, expected behavior without existence leakage,
absence of restricted strings in output. New rules from feature contracts
become matrix cells at Freeze. The skeleton lives in `laravel/README.md`.

| Actor | Resource state | Action | Verdict | Notes |
|---|---|---|---|---|
| <...> | <...> | <...> | allow / deny | <...> |

## Data classes

| Class | Examples | Handling |
|---|---|---|
| public | <...> | <...> |
| user-private | <...> | <...> |
| sensitive | <...> | <never logged; exposure per contract> |
| secret | <tokens, keys> | <vault only; never in code, logs, or payloads> |

## Routes

Authenticated-by-default, with explicit public exceptions listed here:

- <public route> — <why it is public>
