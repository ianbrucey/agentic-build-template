# Post-merge smoke test

Run after **every** merge to `main`. Merge = production deploy. On failure:
**revert first, diagnose second** — do not patch forward under pressure.

> Template note: replace the placeholder path with your product's critical
> path during adoption: the shortest journey from arrival to delivered
> value, touching every door (auth, money, storage, real-time) the product
> has. Keep it under five minutes by hand.

**Environment:** <production URL>
**Run by:** <name/agent> · **Date:** <YYYY-MM-DD HH:MM>
**Merge:** <PR # / commit>

## Critical path

- [ ] <Step 1 — e.g. load the home page logged out; it renders, no errors>
- [ ] <Step 2 — e.g. log in as the smoke-test user>
- [ ] <Step 3 — e.g. perform the core create action>
- [ ] <Step 4 — e.g. perform the core read/consume action>
- [ ] <Step 5 — e.g. complete the money path in test mode, if any>
- [ ] <Step 6 — e.g. log out; protected pages deny cleanly>

## Doors spot-check

- [ ] Authorization: a restricted page denies a guest/stranger without
      leaking content
- [ ] <Door 2 spot-check>
- [ ] <Door 3 spot-check>

## Result

- [ ] **PASS** — record in the spec's `08-retrospective.md`
- [ ] **FAIL** — revert the merge, then diagnose. Record the failure, the
      revert, and the guard (test or rule) that now prevents recurrence in
      `dev-journal/bug-fixes/`
