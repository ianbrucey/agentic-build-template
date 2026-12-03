# Dev journal

Durable working memory that is not standing law. Formal decisions live in
`docs/` and the spec folders; the journal links to them rather than replacing
them. Scan this directory before starting work on a feature.

## Structure

```text
dev-journal/
  bug-fixes/          symptom → root cause → fix → guard
  domain-knowledge/   topic-named durable findings
  progress/           done / in progress / next / decisions
```

## Bug fixes

One file per significant bug: `bug-fixes/<YYYY-MM-DD>-<slug>.md`.

```markdown
# <Bug title>

**Symptom:** <what was observed, where>
**Root cause:** <the actual cause, not the first guess>
**Fix:** <what changed, with the commit or PR>
**Guard:** <the regression test, architecture test, or recorded rule that
prevents recurrence — no guard, no completed fix>
```

## Domain knowledge

Topic-named files: `domain-knowledge/<topic>.md`. Findings that outlive the
feature that produced them — framework behavior, provider quirks, data
shapes, operational lessons. If a finding becomes a rule, promote it to the
relevant doc in `docs/` and link back.

## Progress

One running file per workstream or a dated entry per session:
`progress/<YYYY-MM-DD>-<slug>.md` with four headings — Done, In progress,
Next, Decisions and open threads. Freeze leaves a progress entry for every
feature.
