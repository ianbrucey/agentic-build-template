# specs/ — how features are built

One folder per feature, numbered in build order: `specs/<NNN>-<slug>/`.
Copy `_template/` to start a new spec and run the lifecycle in
`docs/PLANNING_PROTOCOL.md`:

```text
00-brief.md → 01-archaeology.md → 02-schema-delta.md → 03-contract.md
→ 04-fixtures.json → 05-ui-mockup.html → 05-ui.md → 06-plan.md → decisions.md
→ 07-evidence/ + 08-retrospective.md (at Freeze)
```

Rules that govern this directory:

- **One spec at a time**, in roadmap order (`docs/BUILD_PROTOCOL.md` §7).
- **No implementation work** until `00-brief.md` is APPROVED by the product
  owner; **no tickets** until `05-ui-mockup.html` is approved (features with
  UI).
- **Do not delete sections** from the templates. If a section does not
  apply, write "N/A — <reason>" so the omission is explicit.
- A completed spec is **frozen**: its artifacts are the record of what was
  decided and proven. Changes after Freeze are new specs or recorded
  decisions, not silent edits.
- Spec `000` is reserved for foundation work (Phase 0 exit verdicts).
