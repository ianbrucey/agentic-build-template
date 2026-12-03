## Spec

<!-- Link the spec folder and the ticket(s) this PR completes. -->

- Spec: `specs/<NNN>-<slug>/`
- Ticket(s): <...>
- Claims closed: <C-01, C-02, ...>

## Verdicts

<!-- Paste the verdict output for each claim this PR closes. A claim is done
     when its named test is green, not when the code runs. -->

- [ ] Every claim in scope has its named test green
- [ ] No assertion was weakened to obtain green (or: the governing decision
      was updated first — link it)

## Gates

- [ ] `php artisan test` green
- [ ] `vendor/bin/pint --test` clean
- [ ] `vendor/bin/phpstan analyse` clean (level 7)
- [ ] `npm run build` succeeds (if assets touched)
- [ ] Architecture tests green (doors intact)

## Production

- [ ] Migration compatibility stated in `02-schema-delta.md`
      (additive / backfilled / breaking-with-plan; pre-launch mode noted)
- [ ] Rollback plan stated in the brief
- [ ] Post-merge smoke test will be run: <your critical path>
- [ ] If the smoke test fails: revert first, diagnose second

## Freeze (final PR of the feature)

- [ ] Schema deltas folded into `docs/DOMAIN_MODEL.md`
- [ ] New UI primitives in `docs/UI_STANDARDS.md` + pattern library
- [ ] New security rules as matrix/architecture tests
- [ ] `decisions.md`, `07-evidence/`, `08-retrospective.md` written
- [ ] Dev journal entries left (bug fixes with guards, domain knowledge,
      progress)

## Review

- [ ] Builder is not the approver of this merge
- [ ] UI matches the approved mockup (or deviation re-approved in `05-ui.md`)
