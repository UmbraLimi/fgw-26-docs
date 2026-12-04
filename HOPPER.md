# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [ ] **Conv 064 — PROVISIONAL on-site copy, VOICE-review + em-dash-surface before the `LIBRARY_LIVE` flip.** The pre-flip VOICE pass covers: (a) the `/library/` hero H1 ("Everything in one place") + lede + meta `description`; (b) the two cross-link microcopy strings (`/library`: "New here? Start with the cornerstone guides."; `/guides`: "Browse the full library"); (c) every **graduated post's** new on-site `title`/`description` — `guides-launch` (LinkedIn) + `x-judgement-throughline` (X, added Conv 064). All CC-drafted, kept em-dash-free.
- [ ] **Conv 064 — model-A route cleanup: (c) eyebrow word still open.** DONE this turn: (a) retired `src/pages/writing/index.astro`; kept per-article URLs at `/writing/<slug>/` as the zero-churn default (revisit the URL home in [WRITING-BUILDOUT]); re-pointed the article back-link + JSON-LD `section` to `/library`. (b) `/guides` "Latest writing" "All posts" → "Browse the library" → `/library/`. **Remaining (c):** the "WRITING" eyebrow atop `/guides` → a new word (operator to rule; CC proposed "Guides").
- [ ] **Conv 064 — SEQUENCING FOOTGUN (model A): `LIBRARY_LIVE` must flip with or BEFORE `WRITING_LIVE`.** Under model A, live articles (`/writing/<slug>/`, gated `WRITING_LIVE`) back-link to `/library` and carry a JSON-LD `section` = `/library`; the `/guides` "Latest writing" "All posts" also points there. If `WRITING_LIVE` flips while `LIBRARY_LIVE` is still dark, those become live links to a noindex/dark page. Gate: never flip `WRITING_LIVE` ahead of `LIBRARY_LIVE`. (Belongs on the [WRITING-BUILDOUT] / [CONTENT-LIBRARY] launch checklist.)
- [ ] **Conv 064 — Library Articles facet has no deep-link URL** (option-B, search deferred): the "Browse the library" / back-links land on the full library ("All"), not a pre-filtered Articles view. A URL-state facet (e.g. `/library/?type=article`) arrives with the deferred library search; until then these entry points can't deep-link to Articles.
- [ ] **Conv 064 — full-lint pass needed (pre-existing, NOT from this change):** `npm run typecheck` surfaces a deprecation hint `ts(6387)` in `eslint.config.js` (`tseslint.config(...)` signature deprecated). Out of scope for the library build; recorded per the lint-hygiene rule.
- [ ] **WATCH — not fixing yet (operator, Conv 063): dropped the 👉👉👉 anchor on a casual, turn-ending answer-expecting question** ("Want me to `/r-commit`, or keep going?"). Root cause: I gated the anchor on *stakes* (the line felt trivial) instead of the rule's real trigger — *any* answer-expecting line that ends the turn. The `check-ab-options.sh` hook can't catch this: it's anchor-gated (exits when no 👉👉👉 appears), and `fps-docs` is just a port with the same gap. **Decision: watch for recurrence, don't change the hook.** If it recurs, the pre-analyzed fix is ready — a conservative trailing-line detector (final line ends with `?` + unquoted `or` fork + no anchor anywhere → nudge; residual risk = rhetorical trailing "or" questions).





