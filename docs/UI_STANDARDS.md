# UI Standards

**Status:** [D] Decided <YYYY-MM-DD> — the UI/UX standing law for <PROJECT>.
Every screen and component obeys this document. New patterns are proposed
here first ([P]), decided ([D]), then built — never invented mid-ticket.

> Template note: §1 is yours to write — the visual identity does not port
> between products. The discipline in §§2–7 does. Keep the rule shape in §1
> (one shell, named surfaces, button/form/motion rules) and fill in your
> theme.

## 1. The theme (non-negotiable)

<PROJECT>'s identity is <describe it in one sentence: palette, surfaces,
type, motion character>.

- **Every page** renders inside the `<x-<shell>-layout>` shell. No
  exceptions.
- **Content lives in <your surface treatment>** — <e.g. cards with subtle
  borders over the base background>.
- **Buttons:** primary actions use <...>; secondary actions use <...>.
- **Forms:** <focus treatment>; <readable text colors>.
- **Motion:** <hover/transition rules>; keep it smooth and cheap — animation
  must never jank on a mid-range phone.

The full theme specification (colors, gradients, type scale, card styles)
lives <here or in a linked design doc — name the canonical home>. New visual
primitives are decided here first, then added to the pattern library at
Freeze.

## 2. Mobile-first (a gate, not a suggestion)

- Design and verify at **390px width first**; desktop is the enhancement.
- Every mockup shows the 390px layout **before** the desktop layout.
- Touch targets ≥ 44px. No hover-only interactions. <Mobile wayfinding:
  bottom navigation or your equivalent> is the primary wayfinding on phones.
- Assume some users are phone-only. A feature that doesn't work well at
  390px doesn't ship.

## 3. Mockups: raw single-file HTML

UI changes require an approved mockup before tickets are planned
(`specs/<NNN>/05-ui-mockup.html`):

- **One self-contained `.html` file** — HTML, CSS, and JS baked in. No
  external assets, no build step, no screenshots.
- **Theme baked in** — the mockup must look like the product, not a
  wireframe.
- **390px layout first, then desktop**, in the same file.
- **Every state:** empty, loading, validation error, denied, conflict,
  success — plus destructive-action confirmation.
- **Realistic data volume** — a full list, not three rows.
- **Synthetic data only** — never real user content, names, or locations.
- Approval is recorded in `05-ui.md`. Post-approval UI changes need a mockup
  update + re-approval.

## 4. Components

- **Reuse before inventing.** The pattern library and
  `resources/views/components/` are the canonical component homes. Check both
  before creating a new component.
- **New primitives** are proposed in the spec's `05-ui.md`, decided here, and
  added to the pattern library at Freeze — with the mockup section that
  proved them.
- **Livewire v3** for interactive components; follow the existing component
  structure patterns. No Livewire API from memory — check the version-matched
  docs.
- **Admin surfaces** (if any) never leak into the user-facing theme.

## 5. States and feedback

Every interactive surface handles: empty, loading, validation error, denied,
conflict, success. Destructive actions require explicit confirmation.
Real-time updates (if any) degrade gracefully when the socket drops.

**Skeleton loading for lazy list components.** Any component whose initial
query is non-trivial (a feed, a list, a search result set) loads lazily with
a placeholder that renders a pulsing skeleton matching the final content's
card/row shape — never a spinner over a blank page, and never a query
running during initial render that blocks first paint. The skeleton uses the
same spacing and corner radius as the real card, with a pulse fill instead
of content.

## 6. Performance is a UI property

- The critical surface must feel **instant**. Bulky, slow page rendering is a
  defect.
- Lists paginate or virtualize; never render unbounded collections.
- Images lazy-load with placeholders; no layout shift.
- [O] Exact performance budgets (time-to-interactive, image weight caps) are
  set by the first performance spec — <date>.

## 7. Accessibility basics

Semantic HTML, visible focus states, sufficient contrast on all surfaces,
meaningful alt text, and no information conveyed by color alone.
