# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [ ] **Conv 064 — `/library/` page's OWN copy is PROVISIONAL, VOICE-review + em-dash-surface before the `LIBRARY_LIVE` flip.** The hero H1 ("Everything in one place") + lede + meta `description` are CC-drafted, kept em-dash-free (removed one em-dash this build, matching the guides-launch precedent). Distinct from the existing launch-gate note on *graduated-post* title/description — this is the index page's own copy. Part of the pre-flip VOICE pass.
- [ ] **Conv 064 — "Library" PRIMARY-NAV placement is PROVISIONAL (operator to confirm at the library-launch review).** Added the gated link to both Nav.astro + Footer.astro to make the flip one switch (house pattern); invisible until the flip, so no live change. The primary-nav slot is a placement call the operator may veto (footer-only is the alternative).
- [ ] **Conv 064 — full-lint pass needed (pre-existing, NOT from this change):** `npm run typecheck` surfaces a deprecation hint `ts(6387)` in `eslint.config.js` (`tseslint.config(...)` signature deprecated). Out of scope for the library build; recorded per the lint-hygiene rule.
- [ ] **WATCH — not fixing yet (operator, Conv 063): dropped the 👉👉👉 anchor on a casual, turn-ending answer-expecting question** ("Want me to `/r-commit`, or keep going?"). Root cause: I gated the anchor on *stakes* (the line felt trivial) instead of the rule's real trigger — *any* answer-expecting line that ends the turn. The `check-ab-options.sh` hook can't catch this: it's anchor-gated (exits when no 👉👉👉 appears), and `fps-docs` is just a port with the same gap. **Decision: watch for recurrence, don't change the hook.** If it recurs, the pre-analyzed fix is ready — a conservative trailing-line detector (final line ends with `?` + unquoted `or` fork + no anchor anywhere → nudge; residual risk = rhetorical trailing "or" questions).





