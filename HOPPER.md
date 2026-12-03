# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [ ] **Conv 064 — `/library/` page's OWN copy is PROVISIONAL, VOICE-review + em-dash-surface before the `LIBRARY_LIVE` flip.** Covers the hero H1 ("Everything in one place") + lede + meta `description`, AND the two new cross-link microcopy strings (`/library`: "New here? Start with the cornerstone guides."; `/guides`: "Browse the full library"). All CC-drafted, kept em-dash-free. Distinct from the existing launch-gate note on *graduated-post* title/description — this is the index/hub page copy. Part of the pre-flip VOICE pass.
- [ ] **Conv 064 — model-A route cleanup (follow-on to the content-model decision).** Model A retires the `/writing` hub, but this turn only did the header/footer + cross-links. Remaining: (a) retire `src/pages/writing/index.astro` (the hub) and decide the per-article `/writing/<slug>/` URL home; (b) re-point the `/guides` "Latest writing" block's "All posts" link (currently → `/writing/`) to `/library` filtered to Articles; (c) the "Writing"→(new word) eyebrow fix atop `/guides` (operator to rule the replacement copy).
- [ ] **Conv 064 — full-lint pass needed (pre-existing, NOT from this change):** `npm run typecheck` surfaces a deprecation hint `ts(6387)` in `eslint.config.js` (`tseslint.config(...)` signature deprecated). Out of scope for the library build; recorded per the lint-hygiene rule.
- [ ] **WATCH — not fixing yet (operator, Conv 063): dropped the 👉👉👉 anchor on a casual, turn-ending answer-expecting question** ("Want me to `/r-commit`, or keep going?"). Root cause: I gated the anchor on *stakes* (the line felt trivial) instead of the rule's real trigger — *any* answer-expecting line that ends the turn. The `check-ab-options.sh` hook can't catch this: it's anchor-gated (exits when no 👉👉👉 appears), and `fps-docs` is just a port with the same gap. **Decision: watch for recurrence, don't change the hook.** If it recurs, the pre-analyzed fix is ready — a conservative trailing-line detector (final line ends with `?` + unquoted `or` fork + no anchor anywhere → nudge; residual risk = rhetorical trailing "or" questions).





